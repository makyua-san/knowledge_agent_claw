# 08 - テスト戦略

## 1. テスト方針

### 1.1 テスト種別

| 種別 | 対象 | ツール | 実行頻度 |
|------|------|--------|----------|
| ユニットテスト | 個別関数・クラス | vitest | コミット毎 |
| 統合テスト | パイプライン全体 | vitest | 手動 |
| E2Eテスト | CLI → Drive 一気通貫 | vitest + 実 Drive | 手動 |

### 1.2 テストライブラリ

- **vitest**: テストランナー + アサーション
- **vitest の mock 機能**: Drive API / Claude Code CLI のモック
- カバレッジ目標: core パッケージ 80%以上

### 1.3 テストファイル配置

```
packages/
  types/src/__tests__/
    events.test.ts        # Zod スキーマのバリデーションテスト
    entities.test.ts      # エンティティ型テスト
  drive/src/__tests__/
    client.test.ts        # DriveClient モックテスト
    events.test.ts        # EventStore テスト
    snapshots.test.ts     # SnapshotStore テスト
  core/src/__tests__/
    orchestrator.test.ts  # ジョブ選定ロジック
    context-builder.test.ts # コンテキスト構築
    runner.test.ts        # Runner モックテスト
    validator.test.ts     # Validation テスト
    committer.test.ts     # Committer テスト
    snapshot-builder.test.ts # 状態再構築テスト
  cli/src/__tests__/
    commands.test.ts      # コマンド引数パース
```

---

## 2. モック戦略

### 2.1 DriveClient モック

Google Drive API を直接呼ばないインメモリ実装。

```typescript
class MockDriveClient implements DriveClientInterface {
  private files: Map<string, string> = new Map();

  async readFile(path: string): Promise<string | null> {
    return this.files.get(path) ?? null;
  }

  async writeFile(path: string, content: string): Promise<void> {
    this.files.set(path, content);
  }

  async appendJsonl(path: string, lines: string[]): Promise<void> {
    const existing = this.files.get(path) ?? "";
    const appended = existing + (existing ? "\n" : "") + lines.join("\n") + "\n";
    this.files.set(path, appended);
  }

  async listFolder(path: string): Promise<string[]> {
    const prefix = path.endsWith("/") ? path : path + "/";
    return Array.from(this.files.keys())
      .filter(k => k.startsWith(prefix))
      .map(k => k.slice(prefix.length).split("/")[0])
      .filter((v, i, a) => a.indexOf(v) === i);
  }

  // テストヘルパー
  seed(path: string, content: string): void {
    this.files.set(path, content);
  }

  getAll(): Map<string, string> {
    return new Map(this.files);
  }
}
```

### 2.2 Runner モック

Claude Code CLI を呼ばず、事前定義のレスポンスを返す。

```typescript
class MockRunner implements RunnerInterface {
  private responses: Map<string, RunnerResult> = new Map();

  // テスト前にレスポンスを登録
  setResponse(jobType: string, result: RunnerResult): void {
    this.responses.set(jobType, result);
  }

  async run(systemPrompt: string, userPrompt: string): Promise<RunnerResult> {
    // userPrompt からジョブ種別を推定、または固定レスポンス返却
    const response = this.responses.values().next().value;
    if (!response) throw new Error("No mock response configured");
    return response;
  }
}
```

### 2.3 テストフィクスチャ

```typescript
// テスト用のサンプルデータ生成ヘルパー
const fixtures = {
  thought: (overrides?: Partial<ThoughtUnit>): ThoughtUnit => ({
    id: "thought_01",
    created_at: "2026-03-16T10:00:00+09:00",
    content: "テスト思考",
    hooks: ["attention"],
    tier: "ephemeral",
    status: "active",
    ...overrides,
  }),

  claim: (overrides?: Partial<Claim>): Claim => ({
    id: "claim_01",
    text: "テストClaim",
    claim_type: "hypothesis",
    source_thought_id: "thought_01",
    confidence: 0.7,
    tier: "scratch",
    tags: ["test"],
    created_at: "2026-03-16T10:00:00+09:00",
    updated_at: "2026-03-16T10:00:00+09:00",
    status: "active",
    ...overrides,
  }),

  inboxItem: (overrides?: Partial<InboxItem>): InboxItem => ({
    id: "inbox_01",
    thought_id: "thought_01",
    status: "pending",
    created_at: "2026-03-16T10:00:00+09:00",
    ...overrides,
  }),

  syncState: (overrides?: Partial<SyncState>): SyncState => ({
    activeProjects: [],
    activeThreads: [],
    topQuestions: [],
    attentionTopics: [{ topic: "AI", weight: 0.8 }],
    openLoops: [],
    constraints: {
      dailyTimeBudgetMin: 30,
      captureFrictionTolerance: "medium",
      doNotTouchDomains: [],
    },
    principlePointer: "",
    updated_at: "2026-03-16T10:00:00+09:00",
    ...overrides,
  }),

  queueState: (overrides?: Partial<QueueState>): QueueState => ({
    pending_inbox: [],
    pending_extract: [],
    pending_link: [],
    pending_summarize: [],
    last_research_at: "",
    last_projection_at: "",
    ...overrides,
  }),

  runnerOutput: (overrides?: Partial<RunnerOutput>): RunnerOutput => ({
    step_logs: [{ step: 1, action: "test", notes: "test" }],
    emit_events: [],
    self_check: {
      used_tool_calls: 0,
      stopped_reason: "complete",
      policy_violations: [],
    },
    ...overrides,
  }),
};
```

---

## 3. テストケース一覧

### 3.1 packages/types — Zod スキーマ検証

| テスト | 説明 | 期待結果 |
|--------|------|----------|
| valid capture payload | 全フィールド正常 | parse 成功 |
| capture empty content | content: "" | parse 失敗 (min 1) |
| extract fact without source | claim_type=fact, source_id 無し | parse 成功 (Zod 段階では通る) |
| confidence out of range | confidence: 1.5 | parse 失敗 (max 1) |
| unknown event type | type: "unknown" | parse 失敗 |
| valid runner output | 全フィールド正常 | parse 成功 |
| runner output no step_logs | step_logs: [] | ジョブにより異なる（要検討） |

### 3.2 packages/drive — EventStore

| テスト | 説明 | 期待結果 |
|--------|------|----------|
| append single event | 1イベント追記 | JSONL 1行追加 |
| append multiple events | 3イベント追記 | JSONL 3行追加 |
| readRange single day | 1日分読み取り | 該当日のイベントのみ |
| readRange multi day | 3日分読み取り | 3日分のイベント時系列順 |
| readRange no events | 存在しない日付範囲 | 空配列 |
| readAll empty | イベントなし | 空配列 |
| readAll sorted | 複数日 | 日付順 |

### 3.3 packages/core — Orchestrator

| テスト | 説明 | 期待結果 |
|--------|------|----------|
| empty queue | 全キュー空 | null |
| only inbox | pending_inbox のみ | triage_inbox |
| summarize priority | summarize + inbox 両方 | summarize_thread |
| link priority | link + inbox 両方 | link_pass |
| forced job | createForcedJob 呼び出し | 指定ジョブ返却 |
| skip failed 3x | 3回連続失敗ターゲット | スキップして次候補 |
| daily research | daily mode + 24h 経過 | research_digest |
| daily research recent | daily mode + 12h 経過 | スキップ |

### 3.4 packages/core — ContextBuilder

| テスト | 説明 | 期待結果 |
|--------|------|----------|
| triage context | triage_inbox ジョブ | InboxItem + ThoughtUnit 含む |
| extract context | extract_claims ジョブ | ThoughtUnit + Thread context 含む |
| link context | link_pass ジョブ | 候補 Claim + 既存 Edge 含む |
| policy header | 全ジョブ | 予算・許可イベント含む |
| sync state | 全ジョブ | SyncState 含む |
| output format | 全ジョブ | RunnerOutput スキーマ含む |
| deterministic | 同一入力 × 2回 | 同一出力（hash 一致） |

### 3.5 packages/core — Validator

| テスト | 説明 | 期待結果 |
|--------|------|----------|
| valid output | 正常 RunnerOutput | valid: true |
| invalid json | result が JSON でない | PARSE_ERROR |
| missing step_logs | step_logs 欠如 | SCHEMA_ERROR |
| wrong event type | triage が extract を emit | POLICY_VIOLATION |
| approval by agent | emit_events に approval | POLICY_VIOLATION |
| fact no source | fact claim に source_id なし | POLICY_VIOLATION |
| too many events | max_events 超過 | BUDGET_EXCEEDED |
| do not touch | 禁止ドメインコンテンツ | POLICY_VIOLATION |
| empty emit_events | projection_update | valid: true |

### 3.6 packages/core — Committer

| テスト | 説明 | 期待結果 |
|--------|------|----------|
| basic commit | 3 emit_events | events に 3+ 行追記 |
| ulid assignment | 仮 ID あり | 正式 ULID に差し替え |
| temp id replacement | refs 内の仮 ID | 正式 ULID に差し替え |
| run record created | 任意ジョブ | runs/ にファイル作成 |
| context pack saved | 任意ジョブ | blobs/ にファイル作成 |
| snapshot patched | extract events | entities に Claim 追加 |
| queue updated | triage keep | pending_inbox から除去、pending_extract に追加 |

### 3.7 packages/core — SnapshotBuilder

| テスト | 説明 | 期待結果 |
|--------|------|----------|
| rebuild empty | イベントなし | 空スナップショット |
| rebuild capture | capture 1件 | ThoughtUnit + InboxItem 各1 |
| rebuild full | capture → triage → extract → link | 全エンティティ正しく構築 |
| patch capture | 既存 + capture | ThoughtUnit 追加 |
| patch extract | 既存 + extract | Claim 追加、queue 更新 |
| rebuild == patch | 同一イベント列 | rebuild 結果と patch 結果が一致 |

### 3.8 packages/cli — コマンド解析

| テスト | 説明 | 期待結果 |
|--------|------|----------|
| tick default | `brain tick` | mode=tick, dryRun=false |
| tick dry-run | `brain tick --dry-run` | dryRun=true |
| tick forced | `brain tick --job extract_claims --target X` | job + target 設定 |
| capture text | `brain capture "test"` | content="test" |
| capture stdin | `brain capture --stdin` | stdin=true |
| capture hooks | `brain capture "x" --hooks attention,why` | hooks 配列 |
| status json | `brain status --json` | json=true |

---

## 4. 統合テストシナリオ

### 4.1 capture → triage → extract 連鎖

```typescript
test("capture-triage-extract chain", async () => {
  const drive = new MockDriveClient();
  const runner = new MockRunner();

  // 1. capture
  // brain capture "AIのアライメント問題について考えた"
  // → ThoughtUnit + InboxItem 作成、queue に追加

  // 2. tick (triage)
  // runner が signal (keep) を返す
  runner.setResponse("triage", createTriageKeepResponse());
  // → InboxItem.status = keep, ThoughtUnit.tier = scratch
  // → pending_extract に追加

  // 3. tick (extract)
  // runner が extract (2 claims) + link_suggestion を返す
  runner.setResponse("extract", createExtractResponse());
  // → Claim 2件追加、Link 1件追加
  // → pending_link に追加

  // 検証: entities, edges, queue が期待通り
});
```

### 4.2 principle proposal → approval 連鎖

```typescript
test("principle proposal and approval", async () => {
  // 1. policy_propose ジョブ → Proposal 作成
  // 2. brain approve → Principle 新版作成、旧版 superseded
  // 3. 自動 apply_corrections → 影響エンティティ更新
  // 4. 自動 projection_update → MD 再生成
});
```

### 4.3 rebuild 一致性検証

```typescript
test("rebuild produces same result as incremental patches", async () => {
  // 1. 複数イベントを段階的に commit (patch)
  // 2. 全イベントから rebuild
  // 3. patch 結果と rebuild 結果が一致することを検証
});
```

---

## 5. E2E テスト（手動実行）

E2E テストは実際の Google Drive と Claude Code CLI を使用する。CI では実行しない。

### 5.1 前提条件

- `.env` に有効な OAuth 認証情報
- Claude Code CLI がインストール済み
- テスト用の BrainDB フォルダを使用（本番と分離）

### 5.2 テスト手順

```bash
# テスト用 BrainDB 初期化
BRAINDB_ROOT_FOLDER_ID="" brain init --folder-name "BrainDB_Test"

# キャプチャ
brain capture "E2Eテスト用の思考"

# 状態確認
brain status

# tick 実行
brain tick --verbose

# 再構築テスト
brain rebuild --confirm

# クリーンアップ: Google Drive から BrainDB_Test フォルダを手動削除
```

---

## 6. テスト実行コマンド

```bash
# 全テスト
npm test

# パッケージ別
npm test -w packages/types
npm test -w packages/drive
npm test -w packages/core
npm test -w packages/cli

# ウォッチモード
npm test -- --watch

# カバレッジ
npm test -- --coverage
```
