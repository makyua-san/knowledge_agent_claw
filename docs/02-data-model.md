# 02 - データモデル設計

## 1. イベント共通構造

全ての状態変化はイベントとして記録される。JSONL 形式で `events/YYYY-MM-DD.jsonl` に追記。

```typescript
// BrainEvent — 全イベントの共通エンベロープ
interface BrainEvent {
  id: string;              // ULID (例: "01JBK5P3R0EXAMPLE")
  ts: string;              // ISO8601 TZ付き (例: "2026-03-16T14:30:00+09:00")
  type: EventType;         // イベント種別
  actor: Actor;            // 生成者
  payload: EventPayload;   // type に応じた判別共用体
  refs?: string[];         // 関連エンティティ/イベントID
  run_id?: string;         // 生成元 Run ID (agent生成時)
}

type Actor = "user" | `agent_${string}` | "system";

type EventType =
  | "capture"            // ユーザー思考取り込み
  | "signal"             // フック発火シグナル
  | "extract"            // Claim 抽出
  | "link"               // リンク確定
  | "link_suggestion"    // リンク提案（未確定）
  | "summarize"          // 要約確定
  | "summarize_suggestion" // 要約提案
  | "proposal"           // 原則変更提案
  | "approval"           // 原則変更承認/却下 (ユーザーのみ)
  | "sync_snapshot"      // SyncState 更新
  | "gc"                 // ガベージコレクション
  | "step_log"           // Runner 処理ステップログ
  | "run_record"         // 実行記録メタデータ
  | "policy_violation"   // ポリシー違反記録
  | "run_failed";        // 実行失敗記録
```

### ULID 仕様

- ライブラリ: `ulid` (npm)
- タイムスタンプ部: ミリ秒精度
- ランダム部: 暗号学的乱数
- ソート可能: 生成順で辞書順ソート可

### タイムスタンプ仕様

- フォーマット: ISO 8601 拡張形式
- タイムゾーン: ローカルTZ付き（例: `+09:00`）
- 生成: Committer が ULID 生成と同時に付与（Runner は ts を生成しない）

---

## 2. イベントペイロード全定義

### 2.1 capture

ユーザーが `brain capture` で思考を取り込んだ時に生成。

```typescript
interface CapturePayload {
  content: string;                                    // 思考テキスト本文
  source_type: "user_input" | "external_memo" | "ui_action";
  hooks: HookType[];                                   // 検出されたフック
  tier: "ephemeral";                                   // 初期階層は常に ephemeral
  thread_id?: string;                                  // 関連Thread（指定時）
  project_id?: string;                                 // 関連Project（指定時）
}
```

**Zod スキーマ**:
```typescript
const CapturePayloadSchema = z.object({
  content: z.string().min(1).max(10000),
  source_type: z.enum(["user_input", "external_memo", "ui_action"]),
  hooks: z.array(HookTypeSchema),
  tier: z.literal("ephemeral"),
  thread_id: z.string().optional(),
  project_id: z.string().optional(),
});
```

### 2.2 signal

triage_inbox ジョブでフックが発火した時に生成。

```typescript
interface SignalPayload {
  thought_id: string;     // 対象 ThoughtUnit ID
  hook_type: HookType;    // 発火したフック種別
  detail: string;         // フック発火理由テキスト
}
```

**Zod スキーマ**:
```typescript
const SignalPayloadSchema = z.object({
  thought_id: z.string().min(1),
  hook_type: HookTypeSchema,
  detail: z.string().min(1).max(500),
});
```

### 2.3 extract

extract_claims ジョブで Claim を抽出した時に生成。

```typescript
interface ExtractPayload {
  source_thought_id: string;
  claims: Array<{
    id: string;            // 新 ULID（Runner が仮 ID を生成、Committer が正式 ULID に差し替え）
    text: string;
    claim_type: ClaimType;
    source_id?: string;    // fact 時必須（Validator が検査）
    confidence: number;    // 0.0-1.0
    tags: string[];
  }>;
}

type ClaimType = "fact" | "hypothesis" | "inference" | "opinion" | "procedure";
```

**Zod スキーマ**:
```typescript
const ExtractPayloadSchema = z.object({
  source_thought_id: z.string().min(1),
  claims: z.array(z.object({
    id: z.string().min(1),
    text: z.string().min(1).max(2000),
    claim_type: ClaimTypeSchema,
    source_id: z.string().optional(),
    confidence: z.number().min(0).max(1),
    tags: z.array(z.string()),
  })).min(1).max(20),
});
```

**ポリシー制約**: `claim_type === "fact"` の場合 `source_id` が必須。Validator で検査。

### 2.4 link / link_suggestion

```typescript
interface LinkPayload {
  from_id: string;
  to_id: string;
  relation: LinkRelation;
  strength: number;        // 0.0-1.0
  rationale: string;       // リンク理由
}

type LinkRelation =
  | "supports" | "contradicts" | "refines" | "derived_from"
  | "impacts" | "duplicate" | "related";
```

**Zod スキーマ**:
```typescript
const LinkPayloadSchema = z.object({
  from_id: z.string().min(1),
  to_id: z.string().min(1),
  relation: LinkRelationSchema,
  strength: z.number().min(0).max(1),
  rationale: z.string().min(1).max(500),
});
```

- `link`: 確定リンク（ユーザー確認済みまたは高信頼度）
- `link_suggestion`: 提案リンク（Runner が提案、後で確認可能）

### 2.5 summarize / summarize_suggestion

```typescript
interface SummarizePayload {
  target_id: string;       // Thread / Project ID
  target_type: "thread" | "project";
  summary: string;         // 新しい要約テキスト
  previous_summary?: string; // 差分比較用
}
```

**Zod スキーマ**:
```typescript
const SummarizePayloadSchema = z.object({
  target_id: z.string().min(1),
  target_type: z.enum(["thread", "project"]),
  summary: z.string().min(1).max(5000),
  previous_summary: z.string().optional(),
});
```

### 2.6 proposal

```typescript
interface ProposalPayload {
  proposal_id: string;           // 提案 ID (ULID)
  principle_id: string;          // 対象 Principle ID
  current_version: number;
  proposed_version: number;
  diff: string;                  // unified diff 形式 "-旧文\n+新文"
  why_now: string;               // 提案理由
  risk: string;                  // リスク説明
  mitigation: string;            // リスク軽減策
  affected_ids: string[];        // 影響を受けるエンティティ ID
  rollback_instruction: string;  // ロールバック手順
}
```

**Zod スキーマ**:
```typescript
const ProposalPayloadSchema = z.object({
  proposal_id: z.string().min(1),
  principle_id: z.string().min(1),
  current_version: z.number().int().min(1),
  proposed_version: z.number().int().min(2),
  diff: z.string().min(1),
  why_now: z.string().min(1).max(1000),
  risk: z.string().min(1).max(1000),
  mitigation: z.string().min(1).max(1000),
  affected_ids: z.array(z.string()),
  rollback_instruction: z.string().min(1).max(1000),
});
```

### 2.7 approval（ユーザー専用）

```typescript
interface ApprovalPayload {
  proposal_id: string;
  decision: "approve" | "reject" | "defer";
  comment?: string;
}
```

**Zod スキーマ**:
```typescript
const ApprovalPayloadSchema = z.object({
  proposal_id: z.string().min(1),
  decision: z.enum(["approve", "reject", "defer"]),
  comment: z.string().max(2000).optional(),
});
```

**ポリシー制約**: `actor` が `"user"` の場合のみ許可。Runner 出力に含まれていれば Validator が拒否。

### 2.8 sync_snapshot

```typescript
interface SyncSnapshotPayload {
  sync_state: SyncState;      // 更新後の完全な SyncState
  changed_fields: string[];   // 変更されたフィールドパス
}
```

### 2.9 gc

```typescript
interface GcPayload {
  target_ids: string[];
  reason: "ttl_expired" | "user_discard" | "tier_demotion";
}
```

### 2.10 step_log

Runner の処理ステップをトレースするためのログ。Runner 出力の `step_logs` から生成。

```typescript
interface StepLogPayload {
  step: number;        // ステップ番号 (1-indexed)
  action: string;      // 実行した処理の名前
  notes: string;       // 詳細メモ
  new_info?: string;   // 発見した新情報（あれば）
}
```

**Zod スキーマ**:
```typescript
const StepLogPayloadSchema = z.object({
  step: z.number().int().min(1),
  action: z.string().min(1).max(200),
  notes: z.string().max(1000),
  new_info: z.string().max(2000).optional(),
});
```

### 2.11 run_record

```typescript
interface RunRecordPayload {
  run_id: string;
  job_type: JobType;
  job_target_id: string;
  model: string;
  context_pack_hash: string;   // SHA-256
  response_hash: string;       // SHA-256
  validation_result: "pass" | "fail";
  validation_errors?: string[];
  output_event_ids: string[];
  cost_usd?: number;
  duration_ms: number;
  tokens_in?: number;
  tokens_out?: number;
}
```

### 2.12 policy_violation

```typescript
interface PolicyViolationPayload {
  run_id: string;
  violation_type: string;
  details: string;
  blocked_events: unknown[];
}
```

### 2.13 run_failed

```typescript
interface RunFailedPayload {
  run_id: string;
  job_type: JobType;
  error_type: "timeout" | "process_error" | "parse_error" | "validation_failed";
  error_message: string;
}
```

---

## 3. コアエンティティ定義

スナップショット（`snapshots/entities.json`）に保存される正規化済みエンティティ。

### 3.1 EntitiesSnapshot 構造

```typescript
interface EntitiesSnapshot {
  thoughts: Record<string, ThoughtUnit>;
  claims: Record<string, Claim>;
  sources: Record<string, Source>;
  threads: Record<string, Thread>;
  projects: Record<string, Project>;
  decisions: Record<string, Decision>;
  principles: Record<string, Principle>;
  inbox: Record<string, InboxItem>;
  proposals: Record<string, PrincipleChangeProposal>;
}
```

**設計判断**: `Record<id, entity>` 形式で O(1) ルックアップ。配列ではなくマップ。

### 3.2 ThoughtUnit

```typescript
interface ThoughtUnit {
  id: string;
  created_at: string;
  content: string;
  hooks: HookType[];
  tier: StorageTier;
  thread_id?: string;
  project_id?: string;
  status: "active" | "archived" | "discarded";
}

type HookType =
  | "attention"            // 現在の関心事に関連
  | "openLoop"             // 未解決の問い
  | "why"                  // 理由・根拠を求める
  | "decision"             // 意思決定に関連
  | "contradiction"        // 矛盾を含む
  | "reusableProcedure";   // 再利用可能な手順

type StorageTier = "ephemeral" | "scratch" | "knowledge" | "principles";
```

**Zod スキーマ**:
```typescript
const HookTypeSchema = z.enum([
  "attention", "openLoop", "why", "decision",
  "contradiction", "reusableProcedure",
]);

const StorageTierSchema = z.enum(["ephemeral", "scratch", "knowledge", "principles"]);

const ThoughtUnitSchema = z.object({
  id: z.string().min(1),
  created_at: z.string().datetime({ offset: true }),
  content: z.string().min(1).max(10000),
  hooks: z.array(HookTypeSchema),
  tier: StorageTierSchema,
  thread_id: z.string().optional(),
  project_id: z.string().optional(),
  status: z.enum(["active", "archived", "discarded"]),
});
```

### 3.3 Claim

```typescript
interface Claim {
  id: string;
  text: string;
  claim_type: ClaimType;
  source_id?: string;          // fact 時必須
  source_thought_id: string;   // 抽出元 ThoughtUnit
  confidence: number;          // 0.0-1.0
  tier: StorageTier;
  tags: string[];
  created_at: string;
  updated_at: string;
  status: "active" | "superseded" | "retracted";
}

type ClaimType = "fact" | "hypothesis" | "inference" | "opinion" | "procedure";
```

### 3.4 Source

```typescript
interface Source {
  id: string;
  url?: string;
  title: string;
  content_hash?: string;      // SHA-256 of content
  retrieved_at: string;
  reliability: "primary" | "secondary" | "tertiary";
  blob_path?: string;         // blobs/ 内のスナップショットパス
}
```

### 3.5 Link (Edge)

`snapshots/edges.jsonl` に保存。エンティティ間のグラフ構造。

```typescript
interface Link {
  id: string;
  from_id: string;
  to_id: string;
  relation: LinkRelation;
  strength: number;            // 0.0-1.0
  rationale: string;
  status: "confirmed" | "suggested" | "retracted";
  created_at: string;
}

type LinkRelation =
  | "supports" | "contradicts" | "refines" | "derived_from"
  | "impacts" | "duplicate" | "related";
```

### 3.6 Thread

```typescript
interface Thread {
  id: string;
  title: string;
  project_id?: string;
  summary: string;
  thought_ids: string[];
  status: "open" | "paused" | "closed";
  created_at: string;
  updated_at: string;
}
```

### 3.7 Project

```typescript
interface Project {
  id: string;
  name: string;
  description: string;
  thread_ids: string[];
  decision_ids: string[];
  status: "active" | "paused" | "completed";
  created_at: string;
}
```

### 3.8 Decision

```typescript
interface Decision {
  id: string;
  project_id: string;
  thread_id?: string;
  statement: string;
  rationale: string;
  supporting_claim_ids: string[];
  created_at: string;
  status: "active" | "revised" | "revoked";
}
```

### 3.9 Principle

```typescript
interface Principle {
  id: string;
  version: number;
  text: string;
  rationale: string;
  created_at: string;
  status: "active" | "superseded" | "draft";
  superseded_by?: string;
  history: Array<{
    version: number;
    proposal_id: string;
    approval_id: string;
    diff: string;
    changed_at: string;
  }>;
}
```

### 3.10 InboxItem

```typescript
interface InboxItem {
  id: string;
  thought_id: string;
  status: "pending" | "keep" | "discard" | "snoozed" | "promoted";
  tier_target?: StorageTier;
  triage_notes?: string;
  created_at: string;
}
```

### 3.11 PrincipleChangeProposal

```typescript
interface PrincipleChangeProposal {
  id: string;
  principle_id: string;
  current_version: number;
  proposed_version: number;
  diff: string;
  why_now: string;
  risk: string;
  mitigation: string;
  affected_ids: string[];
  rollback_instruction: string;
  status: "pending" | "approved" | "rejected" | "deferred";
  created_at: string;
  resolved_at?: string;
}
```

---

## 4. システム状態エンティティ

### 4.1 SyncState

ユーザーの現在の関心・制約を表す。`brain sync` で更新。

```typescript
interface SyncState {
  activeProjects: string[];
  activeThreads: string[];
  topQuestions: Array<{
    question: string;
    priority: number;      // 1-10
  }>;
  attentionTopics: Array<{
    topic: string;
    weight: number;        // 0.0-1.0
  }>;
  openLoops: Array<{
    id: string;
    question: string;
    priority: number;
    created_at: string;
  }>;
  constraints: {
    dailyTimeBudgetMin: number;
    captureFrictionTolerance: "low" | "medium" | "high";
    doNotTouchDomains: string[];
  };
  principlePointer: string;  // 現在有効な Principle ID
  updated_at: string;
}
```

### 4.2 QueueState

未処理ジョブのキュー。Orchestrator が参照。

```typescript
interface QueueState {
  pending_inbox: string[];       // InboxItem IDs
  pending_extract: string[];     // ThoughtUnit IDs
  pending_link: string[];        // Claim IDs
  pending_summarize: string[];   // Thread IDs
  last_research_at: string;      // ISO8601
  last_projection_at: string;    // ISO8601
}
```

### 4.3 RunRecord

実行記録。`snapshots/runs/RUN_ID.json` に個別保存。

```typescript
interface RunRecord {
  run_id: string;
  job_type: JobType;
  job_target_id: string;
  started_at: string;
  finished_at: string;
  model: string;
  context_pack_hash: string;
  response_hash: string;
  validation_result: "pass" | "fail";
  validation_errors?: string[];
  output_event_ids: string[];
  cost_usd?: number;
  duration_ms: number;
  tokens_in?: number;
  tokens_out?: number;
}
```

---

## 5. Runner 出力スキーマ

Claude Code が stdout に返す JSON の内部構造。

```typescript
// Claude Code CLI の --output-format json エンベロープ
interface ClaudeCodeJsonOutput {
  type: "result";
  subtype: "success" | "error_max_turns";
  is_error: boolean;
  duration_ms: number;
  num_turns: number;
  result: string;         // ← この中に RunnerOutput が JSON 文字列で入る
  cost_usd: number;
}

// Runner が result フィールドに入れる JSON
interface RunnerOutput {
  step_logs: StepLogPayload[];
  emit_events: Array<{
    type: EventType;
    payload: EventPayload;
    refs?: string[];
  }>;
  self_check: {
    used_tool_calls: number;
    stopped_reason: "complete" | "budget" | "diminishing_returns" | "error";
    policy_violations: string[];
  };
}
```

**Zod スキーマ**:
```typescript
const RunnerOutputSchema = z.object({
  step_logs: z.array(StepLogPayloadSchema),
  emit_events: z.array(z.object({
    type: EventTypeSchema,
    payload: z.unknown(),   // type に応じて動的検証
    refs: z.array(z.string()).optional(),
  })),
  self_check: z.object({
    used_tool_calls: z.number().int().min(0),
    stopped_reason: z.enum(["complete", "budget", "diminishing_returns", "error"]),
    policy_violations: z.array(z.string()),
  }),
});
```

---

## 6. 状態遷移図

### 6.1 InboxItem ライフサイクル

```
                    capture
                      │
                      ▼
              ┌──────────────┐
              │   pending    │
              └──────┬───────┘
                     │
              triage_inbox ジョブ
                     │
          ┌──────────┼──────────┬──────────┐
          ▼          ▼          ▼          ▼
   ┌──────────┐ ┌────────┐ ┌────────┐ ┌──────────┐
   │ discard  │ │  keep  │ │snoozed │ │ promoted │
   │(GC対象)  │ │(scratch)│ │ (後で) │ │(knowledge)│
   └──────────┘ └────────┘ └───┬────┘ └──────────┘
                               │
                          次回 triage
                               │
                    ┌──────────┼──────────┐
                    ▼          ▼          ▼
              ┌──────────┐ ┌────────┐ ┌──────────┐
              │ discard  │ │  keep  │ │ promoted │
              └──────────┘ └────────┘ └──────────┘
```

### 6.2 ThoughtUnit 保存階層遷移

```
  capture
    │
    ▼
┌───────────┐  triage:keep  ┌─────────┐  triage:promote  ┌───────────┐
│ ephemeral │──────────────▶│ scratch │─────────────────▶│ knowledge │
│ (GC対象)  │               │ (作業用) │                  │ (再利用)  │
└───────────┘               └─────────┘                  └───────────┘
    │                           │
    │ triage:discard            │ gc
    ▼                           ▼
┌───────────┐              ┌─────────┐
│ discarded │              │archived │
└───────────┘              └─────────┘
```

### 6.3 Principle バージョン管理

```
Principle v1 (active)
    │
    │ policy_propose ジョブ → Proposal (pending)
    │
    ├── user reject  → Proposal (rejected) → 終了
    ├── user defer   → Proposal (deferred) → 保留
    └── user approve → Principle v1 (superseded)
                       Principle v2 (active)
                       principlePointer を v2.id に更新

ロールバック:
    v2 (superseded) → v1 (active) に復帰
    principlePointer を v1.id に戻す
```

### 6.4 Claim ステータス遷移

```
extract → active
    │
    ├── 新 Claim が refines → superseded
    ├── user correct       → retracted
    └── gc (tier_demotion) → retracted
```

---

## 7. ジョブ種別定義

```typescript
type JobType =
  | "triage_inbox"
  | "extract_claims"
  | "link_pass"
  | "summarize_thread"
  | "research_digest"
  | "policy_propose"
  | "projection_update"
  | "apply_corrections";

interface JobSpec {
  jobType: JobType;
  targetId: string;            // 処理対象エンティティ ID
  metadata?: Record<string, unknown>;
}
```

### ジョブ → 許可イベント対応表 [必須]

| ジョブ種別 | 許可 emit_events.type |
|---|---|
| triage_inbox | signal |
| extract_claims | extract, link_suggestion |
| link_pass | link, link_suggestion |
| summarize_thread | summarize, summarize_suggestion |
| research_digest | extract, link_suggestion |
| policy_propose | proposal |
| projection_update | (emit_events なし、MD 出力のみ) |
| apply_corrections | extract, link, summarize |

Validator はこの対応表を使って、ジョブ種別に対して許可されていないイベントタイプをブロックする。

---

## 8. ファイルフォーマット仕様

### 8.1 events/YYYY-MM-DD.jsonl

- 1行 = 1 BrainEvent の JSON
- 改行区切り（末尾改行あり）
- 追記のみ。上書き・削除禁止
- ファイル名は JST 日付基準

```
{"id":"01JBK...","ts":"2026-03-16T14:30:00+09:00","type":"capture","actor":"user","payload":{...}}
{"id":"01JBK...","ts":"2026-03-16T14:30:01+09:00","type":"step_log","actor":"system","payload":{...},"run_id":"RUN01"}
```

### 8.2 snapshots/entities.json

- EntitiesSnapshot 全体を JSON 格納
- commit 時に全体上書き
- 壊れても events から rebuild 可能

### 8.3 snapshots/edges.jsonl

- 1行 = 1 Link の JSON
- commit 時に追記
- rebuild 時は全体再構築

### 8.4 snapshots/runs/RUN_ID.json

- RunRecord 1件を JSON 格納
- ファイル名 = run_id

### 8.5 blobs/ctx_RUN_ID.json

- ContextBuilder の rawContextPack を保存
- 監査・デバッグ用
