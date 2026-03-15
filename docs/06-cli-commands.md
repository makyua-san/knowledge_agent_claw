# 06 - CLI コマンド仕様

## 1. 概要

CLI は `brain` コマンドとして提供。`packages/cli/` で実装。
内部的には `@brain/core` と `@brain/drive` の関数を呼び出す薄いラッパー。

```
brain <command> [options]
```

ライブラリ: `commander.js`

---

## 2. コマンド一覧

| コマンド | カテゴリ | 説明 |
|---|---|---|
| `brain init` | セットアップ | BrainDB 初期化 |
| `brain tick` | 実行 | 1 tick サイクル |
| `brain daily` | 実行 | 日次メンテナンス |
| `brain weekly` | 実行 | 週次レビュー |
| `brain capture` | 入力 | 思考取り込み |
| `brain sync` | 設定 | SyncState 更新 |
| `brain approve` | 判断 | 原則変更承認 |
| `brain reject` | 判断 | 原則変更却下 |
| `brain decide` | 判断 | 意思決定記録 |
| `brain correct` | 修正 | エンティティ訂正 |
| `brain status` | 表示 | システム状態 |
| `brain rebuild` | 保守 | スナップショット再構築 |
| `brain project` | 出力 | Obsidian 投影生成 |

---

## 3. 各コマンド詳細

### 3.1 brain init

BrainDB の Google Drive フォルダ構造と初期ファイルを作成する。

```
brain init [--folder-name <name>]
```

**引数**:
| オプション | デフォルト | 説明 |
|---|---|---|
| `--folder-name` | `"BrainDB"` | Drive 上のルートフォルダ名 |

**実行手順**:
1. Google Drive API で認証テスト
2. ルートフォルダ作成（既存なら再利用）
3. サブフォルダ作成: events/, snapshots/, snapshots/runs/, blobs/, projections/vault/ 等
4. 初期ファイル作成: entities.json, edges.jsonl, sync_state.json, queue_state.json
5. ルートフォルダ ID を `.env` の `BRAINDB_ROOT_FOLDER_ID` に書き込み

**出力**:
```
BrainDB initialized at Drive folder: BrainDB (ID: 1abc...)
Folder structure created:
  events/
  snapshots/
  snapshots/runs/
  blobs/
  projections/vault/Principles/
  projections/vault/Threads/
  projections/vault/Decisions/
  projections/vault/Reviews/
Initial files created: 4
Root folder ID saved to .env
```

**エラー時**:
```
Error: Google Drive authentication failed. Run `npm run setup-oauth` first.
```

---

### 3.2 brain tick

メインパイプライン。ジョブを1つ選定・実行。

```
brain tick [--dry-run] [--job <type>] [--target <id>] [--verbose]
```

**引数**:
| オプション | デフォルト | 説明 |
|---|---|---|
| `--dry-run` | false | ジョブ選定のみ表示、実行しない |
| `--job <type>` | (auto) | ジョブ種別を強制指定 |
| `--target <id>` | (auto) | ターゲット ID を強制指定 |
| `--verbose` | false | 詳細ログ出力 |

**通常出力**:
```
Job: extract_claims (target: 01JBK5P3R0...)
Runner: sonnet, 1 turn, 2.3s, $0.02
Committed: 3 events (1 extract, 2 link_suggestion)
Run ID: 01JBK5P3R1...
```

**--dry-run 出力**:
```
[DRY RUN] Selected job: triage_inbox
  Target: 01JBK5P3R0...
  Budget: max_steps=4, max_events=5, model=sonnet
  Reason: pending_inbox has 3 items
```

**何もない場合**:
```
No pending jobs. All queues empty.
```

**--verbose 出力**: 上記に加えて systemPrompt/userPrompt のサマリ、Runner raw output を表示。

---

### 3.3 brain daily

日次メンテナンス。バックログ消化 + 調査。

```
brain daily [--max-ticks <n>] [--skip-research] [--verbose]
```

**引数**:
| オプション | デフォルト | 説明 |
|---|---|---|
| `--max-ticks` | 5 | 最大 tick 回数 |
| `--skip-research` | false | research_digest をスキップ |
| `--verbose` | false | 詳細ログ出力 |

**出力**:
```
Daily maintenance started.
Tick 1/5: triage_inbox (01JBK...) → 2 events
Tick 2/5: extract_claims (01JBK...) → 4 events
Tick 3/5: link_pass (01JBK...) → 3 events
Tick 4/5: No pending jobs.
Research digest: "AI alignment" → 5 events, $0.15
Daily complete. Total: 14 events, $0.25
```

---

### 3.4 brain weekly

週次レビューパック生成。

```
brain weekly [--verbose]
```

**出力**:
```
Weekly review started (2026-W12).
Backlog: 2 ticks processed.
Policy review: no changes proposed.
Review generated: projections/vault/Reviews/2026-W12.md
Weekly complete.
```

---

### 3.5 brain capture

思考断片を取り込む。

```
brain capture <text> [--stdin] [--thread <id>] [--project <id>] [--hooks <types>]
```

**引数**:
| オプション | デフォルト | 説明 |
|---|---|---|
| `<text>` | (必須*) | 思考テキスト。--stdin と排他 |
| `--stdin` | false | stdin からテキスト読み取り |
| `--thread <id>` | (none) | 関連 Thread ID |
| `--project <id>` | (none) | 関連 Project ID |
| `--hooks <types>` | (auto) | カンマ区切り hook 指定。省略時は自動検出 |

**hook 自動検出ルール**:
- テキストに `?` が含まれる → `openLoop`
- テキストに「なぜ」「理由」が含まれる → `why`
- テキストに「決めた」「決定」が含まれる → `decision`
- テキストに「矛盾」「おかしい」が含まれる → `contradiction`
- テキストに「手順」「やり方」が含まれる → `reusableProcedure`
- 上記いずれか + SyncState.attentionTopics に部分一致 → `attention` 追加

**出力**:
```
Captured: 01JBK5P3R0...
Hooks: attention, openLoop
Queued for triage.
```

**stdin 使用例**:
```bash
echo "AIのアライメント問題について考えた" | brain capture --stdin --thread THR01
cat notes.txt | brain capture --stdin
```

---

### 3.6 brain sync

SyncState を更新する。

```
brain sync [--set <field=value>] [--editor]
```

**引数**:
| オプション | デフォルト | 説明 |
|---|---|---|
| `--set <field=value>` | - | 非対話的フィールド更新 |
| `--editor` | false | $EDITOR で JSON 編集 |

**--set 使用例**:
```bash
brain sync --set "attentionTopics[0].topic=Rust"
brain sync --set "attentionTopics[0].weight=0.8"
brain sync --set "constraints.dailyTimeBudgetMin=60"
brain sync --set "activeProjects[+]=PRJ_NEW"   # 配列に追加
```

**--editor 使用例**:
```bash
brain sync --editor  # $EDITOR で sync_state.json を開く
```

**出力**:
```
SyncState updated.
Changed fields: attentionTopics[0].topic, attentionTopics[0].weight
Event: sync_snapshot (01JBK...)
```

---

### 3.7 brain approve / brain reject

原則変更提案に対する判断。

```
brain approve <proposal-id> [--comment <text>]
brain reject <proposal-id> [--comment <text>]
```

**approve 出力**:
```
Proposal PROP_01 approved.
Principle P_01: v2 → v3 (active)
Previous version v2 marked as superseded.
Triggering apply_corrections...
  → 5 affected entities updated.
Triggering projection_update...
  → Principles/原則名.md updated.
```

**reject 出力**:
```
Proposal PROP_01 rejected.
Comment: "根拠が不十分"
No further actions needed.
```

---

### 3.8 brain decide

意思決定を記録する。

```
brain decide <statement> --project <id> [--thread <id>] --rationale <text> [--claims <ids>]
```

**引数**:
| オプション | デフォルト | 説明 |
|---|---|---|
| `<statement>` | (必須) | 決定内容 |
| `--project <id>` | (必須) | 関連 Project |
| `--thread <id>` | (none) | 関連 Thread |
| `--rationale <text>` | (必須) | 根拠 |
| `--claims <ids>` | [] | 根拠 Claim ID（カンマ区切り） |

**出力**:
```
Decision recorded: 01JBK...
Project: PRJ_01
Supporting claims: 3
```

---

### 3.9 brain correct

エンティティの訂正を投入する。

```
brain correct <entity-id> --field <name> --value <text>
```

**出力**:
```
Correction applied to 01JBK... (field: text)
Triggering apply_corrections...
  → 2 related entities updated.
```

---

### 3.10 brain status

システム状態を表示する。

```
brain status [--detail] [--json]
```

**通常出力**:
```
=== Brain Status ===

Queue:
  Inbox:     3 pending
  Extract:   1 pending
  Link:      5 pending
  Summarize: 0 pending

Recent runs (last 5):
  01JBK... triage_inbox     pass  0.8s  $0.02
  01JBK... extract_claims   pass  2.1s  $0.04
  01JBK... link_pass        pass  1.5s  $0.03
  01JBK... triage_inbox     fail  0.3s  $0.01  (parse_error)
  01JBK... extract_claims   pass  1.9s  $0.04

Failures (last 24h): 1
Proposals pending: 0
Open loops: 4
```

**--json 出力**: 上記データの JSON 表現

---

### 3.11 brain rebuild

全イベントからスナップショットを再構築する。

```
brain rebuild [--confirm]
```

**実行前確認**:
```
This will rebuild all snapshots from events.
Current snapshots will be overwritten.
Proceed? [y/N]
```

`--confirm` で確認スキップ。

**出力**:
```
Reading all events... 156 events found.
Rebuilding snapshots...
  Thoughts: 42
  Claims: 87
  Links: 63
  Threads: 5
  Projects: 2
  Decisions: 8
  Principles: 1 (v3)
  Inbox: 3 pending
Snapshots written to Drive.
Rebuild complete.
```

---

### 3.12 brain project

Obsidian 投影を全再生成する。

```
brain project [--target <type>] [--download <path>]
```

**引数**:
| オプション | デフォルト | 説明 |
|---|---|---|
| `--target <type>` | (all) | 特定種別のみ: principles, threads, decisions, reviews |
| `--download <path>` | (none) | ローカルディレクトリにも保存 |

**出力**:
```
Generating projections...
  Principles: 1 file
  Threads: 5 files
  Decisions: 8 files
  Reviews: 1 file
Written to projections/vault/ on Drive.
```

---

## 4. 終了コード

| コード | 意味 |
|--------|------|
| 0 | 正常終了 |
| 1 | 一般エラー（認証失敗、Drive アクセスエラー等） |
| 2 | 引数エラー |
| 3 | Runner エラー（タイムアウト、プロセスエラー） |
| 4 | Validation エラー |

---

## 5. 環境変数

| 変数 | 必須 | 説明 |
|------|------|------|
| `GOOGLE_CLIENT_ID` | yes | OAuth Client ID |
| `GOOGLE_CLIENT_SECRET` | yes | OAuth Client Secret |
| `GOOGLE_REFRESH_TOKEN` | yes | OAuth Refresh Token |
| `BRAINDB_ROOT_FOLDER_ID` | yes | Drive ルートフォルダ ID |
| `CLAUDE_BINARY_PATH` | no | Claude Code バイナリパス (default: `"claude"`) |
| `BRAIN_VERBOSE` | no | `"1"` で全コマンド verbose 化 |

---

## 6. ログ出力方針

- **通常**: 結果サマリのみ (1-5行)
- **--verbose**: 各ステップの詳細 + Runner I/O サマリ
- **stderr**: エラーメッセージ（終了コード != 0 時）
- **ログファイル**: なし（Drive の events/ と runs/ が監査ログを兼ねる）
