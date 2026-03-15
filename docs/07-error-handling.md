# 07 - エラーハンドリング & リカバリ設計

## 1. エラー分類

```
┌─────────────────────────────────────────────────────────────┐
│                    エラー発生箇所                             │
│                                                             │
│  Layer 1: 環境・認証                                         │
│  ├── OAuth 認証失敗                                          │
│  ├── Drive API 接続エラー                                    │
│  └── Claude Code バイナリ未発見                               │
│                                                             │
│  Layer 2: Drive 操作                                         │
│  ├── ファイル読み取り失敗                                     │
│  ├── ファイル書き込み失敗                                     │
│  ├── レート制限 (429)                                        │
│  └── サーバーエラー (500/503)                                │
│                                                             │
│  Layer 3: Runner (Claude Code)                               │
│  ├── タイムアウト                                            │
│  ├── プロセス異常終了                                         │
│  └── 不正 JSON 出力                                          │
│                                                             │
│  Layer 4: Validation                                         │
│  ├── スキーマ不適合                                          │
│  ├── ポリシー違反                                            │
│  └── 予算超過                                                │
│                                                             │
│  Layer 5: Commit                                             │
│  ├── イベント追記失敗                                         │
│  ├── スナップショット更新失敗                                  │
│  └── Blob 保存失敗                                           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. エラー処理方針

### 2.1 基本原則

| 原則 | 説明 |
|------|------|
| **無限リトライしない** | 最大3回で打ち切り |
| **障害を記録する** | run_failed / policy_violation イベントとして Drive に記録 |
| **データを失わない** | パースエラー時は生レスポンスを blobs/ に保存 |
| **キューを壊さない** | 失敗時は pending のまま（次回再試行可能） |
| **スナップショット破損に耐える** | events/ から rebuild で復旧可能 |

### 2.2 リトライ不要・即時失敗

以下のエラーはリトライせず即座に失敗扱い:
- 認証エラー (401/403) — 設定の問題
- 引数エラー — ユーザーミス
- Validation 失敗 — LLM 出力の問題（同じプロンプトで再実行しても改善しにくい）

---

## 3. Layer 別エラーハンドリング

### 3.1 環境・認証エラー

| エラー | 検出方法 | 対処 | ユーザーへの表示 |
|--------|----------|------|------------------|
| OAuth 認証失敗 | googleapis 401 | 即時終了 | `Error: Authentication failed. Run 'npm run setup-oauth'` |
| Drive 権限エラー | googleapis 403 | 即時終了 | `Error: Permission denied. Check Drive folder sharing.` |
| Claude CLI 未発見 | execFile ENOENT | 即時終了 | `Error: 'claude' not found. Install Claude Code or set CLAUDE_BINARY_PATH.` |
| .env 未設定 | process.env check | 即時終了 | `Error: Missing environment variable: GOOGLE_CLIENT_ID` |
| BrainDB 未初期化 | readQueueState null | 即時終了 | `Error: BrainDB not initialized. Run 'brain init' first.` |

### 3.2 Drive 操作エラー

```typescript
// リトライ対象判定
function isRetryableDriveError(error: GaxiosError): boolean {
  const status = error.response?.status;
  return status === 429 || status === 500 || status === 503;
}

// リトライ設定
const DRIVE_RETRY_CONFIG = {
  maxRetries: 3,
  baseDelayMs: 1000,    // 1s, 2s, 4s (exponential backoff)
  maxDelayMs: 10000,
};
```

| エラー | HTTP | リトライ | 対処 |
|--------|------|----------|------|
| Not Found | 404 | No | readFile → null 返却 / appendJsonl → ファイル作成 |
| Rate Limited | 429 | Yes (3回) | exponential backoff |
| Server Error | 500 | Yes (3回) | exponential backoff |
| Unavailable | 503 | Yes (3回) | exponential backoff |
| Network Error | - | Yes (3回) | exponential backoff |

### 3.3 Runner エラー

```
Runner.run()
  │
  ├── タイムアウト (timeoutMs 超過)
  │   └── RunnerTimeoutError
  │       ├── run_failed イベント記録 (error_type: "timeout")
  │       ├── queue 上の target は pending のまま
  │       └── 次回 tick で再試行対象
  │
  ├── プロセスエラー (exit code != 0)
  │   └── RunnerProcessError
  │       ├── run_failed イベント記録 (error_type: "process_error")
  │       ├── stderr を blobs/ に保存
  │       └── queue 上の target は pending のまま
  │
  └── JSON パースエラー (stdout が valid JSON でない)
      └── RunnerParseError
          ├── run_failed イベント記録 (error_type: "parse_error")
          ├── 生 stdout を blobs/ に保存 (デバッグ用)
          └── queue 上の target は pending のまま
```

### 3.4 Validation エラー

```
Validator.validate()
  │
  ├── PARSE_ERROR (envelope.result が JSON でない)
  │   └── run_failed (error_type: "parse_error")
  │
  ├── SCHEMA_ERROR (Zod 検証失敗)
  │   └── run_failed (error_type: "validation_failed")
  │       validation_errors に Zod エラーメッセージを記録
  │
  ├── POLICY_VIOLATION (禁止イベント、出典なし fact 等)
  │   └── policy_violation イベント記録
  │       run_failed (error_type: "validation_failed")
  │       blocked_events に違反イベントを保存
  │
  └── BUDGET_EXCEEDED (emit_events 数超過)
      └── run_failed (error_type: "validation_failed")
```

### 3.5 Commit エラー

Commit 中のエラーは部分的なデータ不整合を生む可能性がある。

```
Committer.commit()
  │
  ├── events/ 追記失敗
  │   └── CommitError
  │       ├── イベントは Drive に書かれていない → データロスなし
  │       ├── queue は変更されていない → 次回再試行可能
  │       └── エラーメッセージ表示
  │
  ├── snapshots/ 更新失敗 (events は追記済み)
  │   └── 部分的不整合
  │       ├── events/ にはイベントがある
  │       ├── snapshots/ は古い状態
  │       ├── → brain rebuild で復旧可能
  │       └── 警告メッセージ: "Snapshot update failed. Run 'brain rebuild' to recover."
  │
  └── blobs/ 保存失敗
      └── 非致命的エラー
          ├── events/ と snapshots/ は正常
          ├── 監査用データが欠損するだけ
          └── 警告表示して続行
```

---

## 4. 連続失敗の検出とスキップ

### 4.1 スキップロジック

同一ターゲットに対して3回連続失敗した場合、そのジョブをスキップする。

```typescript
class FailureTracker {
  // 直近の RunRecord から連続失敗をカウント
  async getConsecutiveFailures(targetId: string): Promise<number> {
    const records = await this.snapshots.listRunRecords(10);
    let count = 0;
    for (const record of records) {
      if (record.job_target_id !== targetId) continue;
      if (record.validation_result === "fail") {
        count++;
      } else {
        break; // 成功があったらリセット
      }
    }
    return count;
  }
}

// Orchestrator 内
async selectNextJob(mode: "tick"): Promise<JobSpec | null> {
  for (const candidate of candidates) {
    const failures = await this.failureTracker.getConsecutiveFailures(candidate.targetId);
    if (failures >= 3) {
      // スキップして次の候補へ
      continue;
    }
    return candidate;
  }
  return null;
}
```

### 4.2 status コマンドでの警告表示

```
=== Brain Status ===

⚠ Skipped targets (3+ consecutive failures):
  01JBK... (triage_inbox) - last error: parse_error
  01JBK... (link_pass) - last error: validation_failed

Use 'brain tick --job <type> --target <id>' to force retry.
```

---

## 5. リカバリ手順

### 5.1 スナップショット破損

**症状**: `brain status` がエラー、entities.json が不正 JSON

**手順**:
```bash
brain rebuild --confirm
brain status       # 復旧確認
```

### 5.2 events/ と snapshots/ の不整合

**症状**: `brain status` のカウントが実際と合わない

**手順**:
```bash
brain rebuild --confirm
```

### 5.3 OAuth トークン期限切れ

**症状**: 全コマンドが `Authentication failed` で失敗

**手順**:
```bash
npm run setup-oauth
brain status       # 復旧確認
```

### 5.4 Claude Code 応答品質低下

**症状**: validation_failed が連続する

**手順**:
1. `brain status --detail` で失敗詳細確認
2. blobs/ から生レスポンスを確認
3. プロンプトテンプレートを調整
4. `brain tick --job <type> --target <id> --verbose` で再試行

### 5.5 Drive レート制限に達した場合

**症状**: 429 エラーが3回リトライ後も解消しない

**手順**:
1. 数分待機
2. `brain tick` を再実行
3. daily で大量 tick を避ける (`--max-ticks` を下げる)

---

## 6. エラーイベントのライフサイクル

```
エラー発生
  │
  ├── run_failed イベント生成
  │   ├── events/YYYY-MM-DD.jsonl に追記
  │   └── run_record (validation_result: "fail") を保存
  │
  ├── (該当する場合) policy_violation イベント生成
  │   └── events/ に追記
  │
  ├── (パースエラーの場合) 生レスポンスを blobs/ に保存
  │
  └── queue_state: target は pending のまま維持
      └── 次回 tick でリトライ候補
          └── 3回連続失敗でスキップ対象化
```

---

## 7. 監視指標（将来のダッシュボード用）

| 指標 | 計算方法 | 閾値 |
|------|----------|------|
| 失敗率 | run_failed / 全 run_record | > 20% で警告 |
| 平均コスト | cost_usd の移動平均 | > $0.10/tick で警告 |
| キュー滞留 | pending_* の合計 | > 50 で警告 |
| スキップ数 | 3+ 連続失敗ターゲット数 | > 3 で警告 |
| 最終成功 | 最新 pass の run_record.ts | > 24h で警告 |
