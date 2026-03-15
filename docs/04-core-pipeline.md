# 04 - コアパイプライン設計

## 1. パイプライン全体フロー

```
brain tick
  │
  ├── 1. Orchestrator.selectNextJob(mode)  → JobSpec | null
  │
  ├── 2. ContextBuilder.build(jobSpec)     → BuiltContext
  │       ├── buildLayer0(jobType)         → ポリシー+予算テキスト
  │       ├── buildLayer1()                → SyncState JSON
  │       ├── buildLayer2(job)             → エンティティ+タスク指示
  │       └── renderTemplate()             → systemPrompt + userPrompt
  │
  ├── 3. Runner.run(systemPrompt, userPrompt) → RunnerResult
  │       └── child_process.execFile("claude", [...])
  │
  ├── 4. Validator.validate(result, jobType, syncState) → ValidationResult
  │       ├── JSON パース
  │       ├── Zod スキーマ検証
  │       ├── ポリシー適合検査
  │       └── 予算チェック
  │
  └── 5. Committer.commit(output, job, context, meta) → CommitResult
          ├── ULID 付与 + タイムスタンプ
          ├── events/ 追記
          ├── run_record 保存
          ├── context pack 保存
          ├── スナップショット増分更新
          └── queue_state 更新
```

---

## 2. Orchestrator（ジョブ選定）

### 2.1 責務

- QueueState と SyncState を読み取り、次に実行すべきジョブ1つを選定する
- LLM を使わない。完全にルールベースの優先度判定

### 2.2 クラス設計

```typescript
class Orchestrator {
  constructor(private snapshots: SnapshotStore) {}

  async selectNextJob(mode: "tick" | "daily" | "weekly"): Promise<JobSpec | null>;
  createForcedJob(jobType: JobType, targetId: string): JobSpec;
}
```

### 2.3 ジョブ選定アルゴリズム [必須]

#### tick モード（軽量ジョブ優先）

```
1. pending_summarize が非空 → summarize_thread (先頭)
2. pending_link が非空      → link_pass (先頭)
3. pending_inbox が非空     → triage_inbox (先頭)
4. pending_extract が非空   → extract_claims (先頭)
5. last_projection_at が 24h 以上前 → projection_update
6. いずれにも該当しない     → null (何もしない)
```

**根拠**: summarize と link は既存データの整理であり、新規データ流入（triage/extract）より優先。
これにより未整理データが溜まりにくくなる。

#### daily モード

```
tick モードの判定を最大5回繰り返した後:
  - attentionTopics が非空 AND last_research_at が 24h 以上前
    → research_digest (attentionTopics 先頭)
```

#### weekly モード

```
1. 全 pending キューを tick で消化 (最大10回)
2. policy_propose 条件チェック:
   - 矛盾する Claim ペアが存在 → policy_propose
3. projection_update (weekly review 特化)
   - Reviews/YYYY-Www.md 生成
```

### 2.4 強制実行

```typescript
// CLI: brain tick --job extract_claims --target 01JBK...
const job = orchestrator.createForcedJob("extract_claims", "01JBK...");
```

キュー状態に関係なく指定ジョブを実行。デバッグ・テスト用。

---

## 3. Runner（Claude Code CLI 統合）

### 3.1 責務

- Claude Code CLI を非対話モードで起動
- stdin にプロンプトを書き込み、stdout から JSON を取得
- タイムアウト・プロセスエラーのハンドリング

### 3.2 クラス設計

```typescript
interface RunnerConfig {
  model: "sonnet" | "opus";
  maxTurns: number;           // デフォルト 3
  timeoutMs: number;          // デフォルト 120_000
  mcpConfigPath: string;      // config/mcp-drive.json
  claudeBinaryPath?: string;  // デフォルト "claude"
}

interface RunnerResult {
  stdout: string;
  envelope: ClaudeCodeJsonOutput;
  costUsd: number;
  durationMs: number;
  numTurns: number;
}

class Runner {
  constructor(private config: RunnerConfig) {}

  async run(systemPrompt: string, userPrompt: string): Promise<RunnerResult>;
}
```

### 3.3 CLI 引数構成

```bash
claude \
  -p \                                    # 非対話モード (stdin → stdout)
  --output-format json \                  # JSON出力
  --model sonnet \                        # モデル指定
  --max-turns 3 \                         # 最大ターン数
  --system-prompt "<L0+L1テキスト>" \     # システムプロンプト
  --mcp-config "config/mcp-drive.json"    # MCP設定
```

**stdin**: `userPrompt` (L2 + タスク指示 + 出力形式)
**stdout**: `ClaudeCodeJsonOutput` JSON

### 3.4 実装詳細

```typescript
async run(systemPrompt: string, userPrompt: string): Promise<RunnerResult> {
  const args = [
    "-p",
    "--output-format", "json",
    "--model", this.config.model,
    "--max-turns", String(this.config.maxTurns),
    "--system-prompt", systemPrompt,
  ];

  // MCP が必要なジョブのみ設定追加
  if (this.config.mcpConfigPath) {
    args.push("--mcp-config", this.config.mcpConfigPath);
  }

  const binary = this.config.claudeBinaryPath ?? "claude";

  return new Promise((resolve, reject) => {
    const proc = execFile(binary, args, {
      timeout: this.config.timeoutMs,
      maxBuffer: 10 * 1024 * 1024,  // 10MB
    });

    let stdout = "";
    let stderr = "";

    proc.stdout?.on("data", (chunk) => { stdout += chunk; });
    proc.stderr?.on("data", (chunk) => { stderr += chunk; });

    // userPrompt を stdin に書き込み
    proc.stdin?.write(userPrompt);
    proc.stdin?.end();

    proc.on("close", (code) => {
      if (code !== 0) {
        reject(new RunnerProcessError(code, stderr));
        return;
      }

      try {
        const envelope = JSON.parse(stdout) as ClaudeCodeJsonOutput;
        resolve({
          stdout,
          envelope,
          costUsd: envelope.cost_usd ?? 0,
          durationMs: envelope.duration_ms,
          numTurns: envelope.num_turns,
        });
      } catch (e) {
        reject(new RunnerParseError("Failed to parse Claude Code JSON output", stdout));
      }
    });

    proc.on("error", (err) => {
      reject(new RunnerProcessError(-1, err.message));
    });
  });
}
```

### 3.5 エラークラス

```typescript
class RunnerTimeoutError extends Error {
  constructor(public timeoutMs: number) {
    super(`Runner timed out after ${timeoutMs}ms`);
  }
}

class RunnerProcessError extends Error {
  constructor(public exitCode: number | null, public stderr: string) {
    super(`Runner process exited with code ${exitCode}: ${stderr}`);
  }
}

class RunnerParseError extends Error {
  constructor(message: string, public rawOutput: string) {
    super(message);
  }
}
```

---

## 4. Validator（検証）

### 4.1 責務

Runner 出力が以下の全条件を満たすことを検証:

1. **JSON パース可能** — envelope.result が valid JSON
2. **Zod スキーマ適合** — RunnerOutput 型に適合
3. **イベントタイプ許可** — ジョブ種別に許可された emit_events.type のみ
4. **ポリシー適合** — approval 禁止、fact 出典必須、禁止領域除外
5. **予算チェック** — emit_events 数が max_events 以内

### 4.2 クラス設計

```typescript
interface ValidationResult {
  valid: boolean;
  output?: RunnerOutput;
  errors?: ValidationError[];
}

interface ValidationError {
  code: "PARSE_ERROR" | "SCHEMA_ERROR" | "POLICY_VIOLATION" | "BUDGET_EXCEEDED";
  message: string;
  details?: unknown;
}

class Validator {
  constructor(private policyConfig: PolicyConfig) {}

  validate(
    runnerResult: RunnerResult,
    jobType: JobType,
    syncState: SyncState
  ): ValidationResult;
}
```

### 4.3 検証パイプライン

```
validate(runnerResult, jobType, syncState)
  │
  ├── Step 1: JSON パース
  │   envelope.result → JSON.parse() → rawOutput
  │   失敗 → { valid: false, errors: [PARSE_ERROR] }
  │
  ├── Step 2: Zod スキーマ検証
  │   RunnerOutputSchema.safeParse(rawOutput)
  │   失敗 → { valid: false, errors: [SCHEMA_ERROR × N] }
  │
  ├── Step 3: イベントタイプ許可チェック
  │   emit_events.forEach(e => allowedTypes[jobType].includes(e.type))
  │   失敗 → { valid: false, errors: [POLICY_VIOLATION] }
  │
  ├── Step 4: ペイロード個別検証
  │   emit_events.forEach(e => validatePayload(e.type, e.payload))
  │   ├── extract: fact claim に source_id があるか
  │   ├── approval: actor が agent なら拒否
  │   └── 各 type の Zod スキーマで payload を検証
  │   失敗 → { valid: false, errors: [POLICY_VIOLATION × N] }
  │
  ├── Step 5: 禁止領域チェック
  │   syncState.constraints.doNotTouchDomains に該当するコンテンツ検出
  │   失敗 → { valid: false, errors: [POLICY_VIOLATION] }
  │
  ├── Step 6: 予算チェック
  │   emit_events.length <= budgets[jobType].max_events
  │   失敗 → { valid: false, errors: [BUDGET_EXCEEDED] }
  │
  └── 全パス → { valid: true, output: parsedOutput }
```

### 4.4 ジョブ → 許可イベントタイプ対応表

```typescript
const ALLOWED_EVENT_TYPES: Record<JobType, EventType[]> = {
  triage_inbox:      ["signal"],
  extract_claims:    ["extract", "link_suggestion"],
  link_pass:         ["link", "link_suggestion"],
  summarize_thread:  ["summarize", "summarize_suggestion"],
  research_digest:   ["extract", "link_suggestion"],
  policy_propose:    ["proposal"],
  projection_update: [],  // emit_events なし
  apply_corrections: ["extract", "link", "summarize"],
};
```

---

## 5. Committer（永続化）

### 5.1 責務

検証済み RunnerOutput を Google Drive に永続化する。

### 5.2 クラス設計

```typescript
interface CommitResult {
  runId: string;
  eventCount: number;
  eventIds: string[];
  runRecord: RunRecord;
}

class Committer {
  constructor(
    private eventStore: EventStore,
    private snapshots: SnapshotStore,
    private blobStore: BlobStore,
  ) {}

  async commit(
    output: RunnerOutput,
    job: JobSpec,
    context: BuiltContext,
    runnerMeta: { costUsd: number; durationMs: number }
  ): Promise<CommitResult>;
}
```

### 5.3 コミット手順 [必須]

```
commit(output, job, context, runnerMeta)
  │
  ├── 1. run_id 生成 (ULID)
  │
  ├── 2. emit_events を BrainEvent に変換
  │   各イベントに以下を付与:
  │   ├── id: 新 ULID
  │   ├── ts: 現在時刻 (ISO8601)
  │   ├── actor: `agent_${job.jobType}`
  │   └── run_id: 生成した run_id
  │
  ├── 3. step_log イベントを生成
  │   output.step_logs → BrainEvent(type: "step_log")
  │
  ├── 4. run_record イベントを生成
  │   RunRecordPayload に全メタデータ詰め込み
  │
  ├── 5. 全イベントを events/YYYY-MM-DD.jsonl に追記
  │   eventStore.append([...emitEvents, ...stepLogs, runRecordEvent])
  │
  ├── 6. run_record を snapshots/runs/ に保存
  │   snapshots.writeRunRecord(runRecord)
  │
  ├── 7. context pack を blobs/ に保存
  │   blobStore.saveContextPack(runId, context.rawContextPack)
  │
  ├── 8. スナップショット増分更新
  │   SnapshotBuilder.patch(currentEntities, currentEdges, currentQueue, newEvents)
  │   → snapshots.writeEntities(patched.entities)
  │   → snapshots.appendEdges(patched.newEdges)
  │   → snapshots.writeQueueState(patched.queueState)
  │
  └── 9. CommitResult 返却
```

### 5.4 Runner 仮 ID → 正式 ULID 差し替え

Runner が生成した仮 ID（`"__new_1"`, `"__new_2"` 等）を正式 ULID に差し替える。
emit_events 内の refs や payload 内の ID 参照も更新する。

```typescript
function replaceTemporaryIds(events: EmitEvent[]): {
  events: EmitEvent[];
  idMap: Map<string, string>;  // 仮ID → 正式ULID
} {
  const idMap = new Map<string, string>();

  // 1. 仮IDを収集し正式ULIDを生成
  for (const event of events) {
    collectTemporaryIds(event).forEach(tempId => {
      if (!idMap.has(tempId)) {
        idMap.set(tempId, ulid());
      }
    });
  }

  // 2. 全参照を差し替え
  const replaced = JSON.parse(
    JSON.stringify(events, (key, value) => {
      if (typeof value === "string" && idMap.has(value)) {
        return idMap.get(value);
      }
      return value;
    })
  );

  return { events: replaced, idMap };
}
```

---

## 6. SnapshotBuilder（状態再構築・増分更新）

### 6.1 責務

- **rebuild**: 全イベントからスナップショットを再構築
- **patch**: 新規イベントによる増分更新

### 6.2 イベント → スナップショット変換ルール [必須]

| イベント type | entities への影響 | edges への影響 | queue への影響 |
|---|---|---|---|
| capture | ThoughtUnit 追加、InboxItem 追加 | - | pending_inbox に追加 |
| signal | ThoughtUnit.hooks 更新 | - | - |
| extract | Claim 追加、ThoughtUnit.tier 更新 | - | pending_link に Claim ID 追加 |
| link | - | Link 追加 (status: confirmed) | - |
| link_suggestion | - | Link 追加 (status: suggested) | - |
| summarize | Thread.summary 更新 | - | pending_summarize から除去 |
| summarize_suggestion | - | - | - |
| proposal | PrincipleChangeProposal 追加 | - | - |
| approval(approve) | Principle 新版追加、旧版 superseded | - | - |
| approval(reject) | Proposal.status = rejected | - | - |
| approval(defer) | Proposal.status = deferred | - | - |
| sync_snapshot | - | - | - (SyncState は別管理) |
| gc | 対象エンティティの status 更新 | - | キューから除去 |

### 6.3 InboxItem のキュー遷移詳細

triage_inbox ジョブの signal イベントに基づく:

```
signal(hook_type=attention, detail含む "keep") →
  InboxItem.status = "keep"
  ThoughtUnit.tier = "scratch"
  pending_inbox から除去
  pending_extract に ThoughtUnit ID 追加

signal(hook_type=attention, detail含む "promote") →
  InboxItem.status = "promoted"
  ThoughtUnit.tier = "knowledge"
  pending_inbox から除去
  pending_extract に ThoughtUnit ID 追加

signal(hook_type=attention, detail含む "discard") →
  InboxItem.status = "discard"
  pending_inbox から除去
  (pending_extract には追加しない)

signal(hook_type=attention, detail含む "snooze") →
  InboxItem.status = "snoozed"
  pending_inbox から除去
  (pending_inbox の末尾に再追加 — 次回 triage で再評価)
```

**レビュー判断ポイント**: signal イベントの detail フィールドで遷移を判定する設計。
代替案: signal の payload に明示的な `triage_decision` フィールドを追加する方法もある。

---

## 7. ProjectionBuilder（Obsidian MD 生成）

### 7.1 責務

スナップショットから Obsidian 互換 Markdown を生成し、`projections/vault/` に保存。

### 7.2 出力ディレクトリ構造

```
projections/vault/
├── Principles/
│   └── <Principle名>.md
├── Threads/
│   └── <Thread名>.md
├── Decisions/
│   └── <Decision名>.md
└── Reviews/
    └── YYYY-Www.md
```

### 7.3 Markdown テンプレート

#### Principle

```markdown
# {{principle.text}}

- **Version**: {{principle.version}}
- **Status**: {{principle.status}}
- **Created**: {{principle.created_at}}

## Rationale

{{principle.rationale}}

## History

{{#each principle.history}}
- v{{version}} ({{changed_at}}): {{diff}}
{{/each}}

## Related Claims

{{#each relatedClaims}}
- {{text}} ({{claim_type}}, confidence: {{confidence}})
{{/each}}
```

#### Thread

```markdown
# {{thread.title}}

- **Status**: {{thread.status}}
- **Project**: {{thread.project_id}}
- **Updated**: {{thread.updated_at}}

## Summary

{{thread.summary}}

## Thoughts

{{#each thoughts}}
### {{created_at}}
{{content}}
{{/each}}

## Claims

{{#each claims}}
- **{{claim_type}}**: {{text}} (confidence: {{confidence}})
{{/each}}

## Links

{{#each links}}
- {{relation}} → {{target_text}} (strength: {{strength}})
{{/each}}
```

#### Weekly Review

```markdown
# Weekly Review: {{weekLabel}}

## Pending Proposals

{{#each proposals}}
### {{principle_id}}
- **Diff**: {{diff}}
- **Why**: {{why_now}}
- **Risk**: {{risk}}
{{/each}}

## Open Questions (Top 10)

{{#each openQuestions}}
{{@index}}. {{question}} (priority: {{priority}})
{{/each}}

## Contradictions Detected

{{#each contradictions}}
- {{claim1.text}} ⟷ {{claim2.text}} ({{rationale}})
{{/each}}

## Attention Profile

{{#each attentionTopics}}
- {{topic}}: {{weight}}
{{/each}}

## GC Candidates

{{#each gcCandidates}}
- {{id}}: {{reason}}
{{/each}}

## Stats

- New thoughts: {{stats.newThoughts}}
- New claims: {{stats.newClaims}}
- New links: {{stats.newLinks}}
- Total cost: ${{stats.totalCost}}
```
