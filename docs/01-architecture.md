# 01 - システムアーキテクチャ設計

## 1. 全体構成

```
┌─────────────────────────────────────────────────────────────────┐
│                        User Layer                               │
│                                                                 │
│   CLI (commander.js)          Next.js UI (後フェーズ)           │
│   brain tick/capture/sync     管理画面/同期画面/対話画面         │
│           │                          │                          │
└───────────┼──────────────────────────┼──────────────────────────┘
            │                          │
            ▼                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Application Layer                           │
│                                                                 │
│  ┌──────────────┐  ┌─────────────────┐  ┌──────────────────┐   │
│  │ Orchestrator  │─▶│ Context Builder  │  │ Snapshot Builder │   │
│  │ (ジョブ選定)  │  │ (L0+L1+L2組立)  │  │ (イベント→状態) │   │
│  └──────┬───────┘  └────────┬────────┘  └──────────────────┘   │
│         │                   │                                   │
│         ▼                   ▼                                   │
│  ┌──────────────┐  ┌─────────────────┐  ┌──────────────────┐   │
│  │    Runner     │  │    Validator     │  │ Projection       │   │
│  │ (Claude Code) │  │ (Zod+Policy)    │  │ Builder          │   │
│  └──────┬───────┘  └────────┬────────┘  │ (Obsidian MD)    │   │
│         │                   │           └──────────────────┘   │
│         ▼                   ▼                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                     Committer                             │   │
│  │        (イベント追記 + スナップショット増分更新)           │   │
│  └──────────────────────────┬───────────────────────────────┘   │
│                              │                                   │
└──────────────────────────────┼───────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Data Layer                                  │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │              Google Drive (BrainDB)                       │    │
│  │                                                           │    │
│  │  events/        snapshots/       blobs/      projections/ │    │
│  │  YYYY-MM-DD     entities.json    ctx_*.json  vault/       │    │
│  │  .jsonl         edges.jsonl                  ├Principles/ │    │
│  │  (正本:追記)    sync_state.json              ├Threads/    │    │
│  │                 queue_state.json              ├Decisions/  │    │
│  │                 runs/                         └Reviews/    │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

## 2. 設計原則

| # | 原則 | 根拠 | 実装への影響 |
|---|------|------|-------------|
| 1 | 全てはイベント | 監査性・再構築可能性 | 状態変更は必ず events/ に JSONL 追記 → スナップショットは派生物 |
| 2 | 1ジョブ = 1 CLI呼び出し | 状態管理の単純化 | Runner は呼び出し間に状態を持たない。冪等性重視 |
| 3 | コンテキストは決定論的 | 再現性・デバッグ容易性 | Context Builder は LLM 呼び出しなし。同一入力 → 同一出力 |
| 4 | コミット前に検証 | データ品質保証 | Validator が Zod + Policy を強制。不合格ならイベント記録しない |
| 5 | CLI-first、ライブラリコア | 再利用性 | ビジネスロジックは core/drive に。CLI/API は薄いラッパー |
| 6 | Drive が唯一の正本 | 単一情報源 | ローカル DB なし。インメモリキャッシュは実行単位限定 |

## 3. パッケージ依存関係

```
@brain/types          ← 型定義のみ。外部依存なし
    ▲
    │
@brain/drive          ← googleapis, @brain/types
    ▲
    │
@brain/core           ← @brain/drive, @brain/types, handlebars, zod
    ▲
    │
@brain/cli            ← @brain/core, @brain/drive, @brain/types, commander
```

### 依存ルール [必須]

- **上位→下位の参照禁止**: types が drive を import することはない
- **循環依存禁止**: パッケージ間の循環参照を作らない
- **types は外部依存なし**: zod を types に入れず、core の validator 側で定義
  - ただし型定義の近くにスキーマがあった方が便利なため、`zod` のみ types に含める判断もあり得る → **レビュー判断ポイント**

## 4. 通信パターン

### 4.1 同期呼び出し（メイン）

全てのコンポーネント間通信は TypeScript 関数呼び出し（同一プロセス内）。

```
CLI command handler
  → Orchestrator.selectNextJob()
  → ContextBuilder.build()
  → Runner.run()              ← ここだけ child_process (Claude Code CLI)
  → Validator.validate()
  → Committer.commit()
  → console.log(result)
```

### 4.2 外部プロセス呼び出し（Runner のみ）

```
Runner
  └── child_process.execFile("claude", [...args])
        ├── stdin  ← userPrompt (テキスト)
        ├── stdout → JSON (--output-format json)
        └── stderr → ログ（無視 or デバッグ用保存）
```

### 4.3 Google Drive API 呼び出し

```
DriveClient (googleapis SDK)
  ├── files.list()    → ファイル検索
  ├── files.get()     → ファイル内容ダウンロード
  ├── files.create()  → ファイル作成
  └── files.update()  → ファイル更新（内容上書き）
```

**重要**: Drive API には「追記」がないため、JSONL追記は `download → concat → upload` で実現。

## 5. データフロー概要

### 5.1 書き込みフロー（tick/capture）

```
入力 → イベント生成 → Validator → EventStore.append() → SnapshotStore.patch()
                                        │                       │
                                        ▼                       ▼
                                events/YYYY-MM-DD.jsonl   snapshots/*.json
```

### 5.2 読み取りフロー（コンテキスト構築）

```
ContextBuilder
  ├── SnapshotStore.readSyncState()    → Layer 1 データ
  ├── SnapshotStore.readEntities()     → Layer 2 データ
  ├── SnapshotStore.readEdges()        → Layer 2 データ (link_pass用)
  └── Handlebars.compile(template)     → プロンプト文字列
```

### 5.3 再構築フロー（rebuild）

```
EventStore.readAll()
  → SnapshotBuilder.rebuild(events)
  → SnapshotStore.writeEntities()
  → SnapshotStore.writeEdges()
  → SnapshotStore.writeQueueState()
```

## 6. セキュリティ考慮事項

| リスク | 対策 |
|--------|------|
| OAuth トークン漏洩 | `.env` を `.gitignore` に含める。refresh_token のみ保存 |
| Runner によるデータ改ざん | Validator が全出力を検証。approval イベントをブロック |
| Drive API レート制限 | CachedDriveClient で読み取りキャッシュ。flush() で一括書き込み |
| LLM の幻覚 | fact Claim に source_id 必須。confidence スコア付与 |
| コスト暴走 | budgets.json で max_budget_usd, max_seconds, max_events を制限 |

## 7. 将来拡張との互換性

| 拡張 | 現設計での対応 |
|------|---------------|
| Cloud Run 移行 | core/drive は HTTP 非依存。api パッケージ追加で対応 |
| スケジューラ | CLI コマンドは実行間に状態を持たない → 任意のスケジューラから呼び出し可能 |
| Next.js UI | core/drive をそのまま import。CLI と同じ関数を呼ぶ |
| ベクトル検索 | vector パッケージ追加。ContextBuilder の L2 取得ロジック拡張 |
