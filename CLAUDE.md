# Knowledge Agent Claw - CLAUDE.md

## プロジェクト概要

ユーザーの思考・研究活動を支援する「外部脳」システム。
Google Drive上のイベントソーシング基盤をベースに、Claude Code非対話モードをLLMランナーとして使う。

## 技術スタック

- **言語**: TypeScript (npm workspaces モノレポ)
- **LLMランナー**: Claude Code CLI 非対話モード (`--output-format json`)
- **DB（正本）**: Google Drive (events/ JSONL追記)
- **Drive連携**: Orchestrator側=googleapis SDK、Runner側=MCP
- **テンプレート**: Handlebars (.hbs)
- **バリデーション**: Zod
- **CLI**: commander.js

## パッケージ構成

```
packages/
  types/   → 型定義のみ。外部依存なし
  drive/   → Google Drive データ層 (googleapis)
  core/    → Orchestrator, ContextBuilder, Validator, Committer, Runner
  cli/     → ユーザー向けCLIコマンド (commander.js)
```

依存方向: `types ← drive ← core ← cli`（逆方向の依存禁止）

## ビルド・実行

```bash
npm install              # ルートで全パッケージインストール
npm run build            # 全パッケージビルド
npm run build -w packages/types   # 個別ビルド

# CLI実行
npx brain init           # BrainDB初期化
npx brain tick           # 1 tickサイクル実行
npx brain capture "テキスト"  # 思考取り込み
npx brain status         # システム状態表示
```

## 設計原則

1. **全てはイベント** — 状態変化は追記専用JSONLとして記録。スナップショットは派生物
2. **1ジョブ = 1 Claude Code呼び出し** — 呼び出し間に状態を持たない
3. **コンテキストは決定論的** — Context BuilderはLLM呼び出しなしでL0+L1+L2を組み立て
4. **コミット前に検証** — Validatorがスキーマ正確性とポリシー遵守を強制
5. **CLI-first、ライブラリコア** — ビジネスロジックは core/drive に。CLIは薄いラッパー
6. **Driveが唯一の正本** — ローカルDBなし。インメモリキャッシュは実行単位のみ

## コーディング規約

- イベントIDには ULID を使用
- 日付は ISO8601 TZ付き (`2026-03-16T14:30:00+09:00`)
- Drive上のパスは BrainDB ルートからの相対パス (`events/2026-03-16.jsonl`)
- エラーハンドリング: 無限リトライしない。3回連続失敗時はジョブをskip
- イベントJSONLファイルは追記のみ。上書き・削除禁止

## Google Drive BrainDB構造

```
BrainDB/
  events/          YYYY-MM-DD.jsonl (正本:追記のみ)
  snapshots/       entities.json, edges.jsonl, sync_state.json, queue_state.json, runs/
  blobs/           ctx_*.json (コンテキストパック保存)
  projections/vault/   Obsidian互換 MD (Principles/, Threads/, Decisions/, Reviews/)
```

## ジョブ種別

| ジョブ | 説明 |
|--------|------|
| triage_inbox | InboxItem の振り分け |
| extract_claims | ThoughtUnit から Claim 抽出 |
| link_pass | Claim 間のリンク発見 |
| summarize_thread | Thread 要約更新 |
| research_digest | Web調査によるダイジェスト生成 |
| policy_propose | 原則変更提案 |
| projection_update | Obsidian MD 投影更新 |
| apply_corrections | 訂正の波及適用 |

## 重要な制約

- Runner (Claude Code) は **approval イベントを生成してはならない**（ユーザーのみ）
- fact 型の Claim には必ず source_id が必要
- SyncState.constraints.doNotTouchDomains に該当するコンテンツは処理対象外
- スナップショットが壊れても events/ から `brain rebuild` で再構築可能
