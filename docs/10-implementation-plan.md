# 10 - 実装計画 & タスク分解

## 1. フェーズ概要

```
Phase 1: 基盤          Phase 2: パイプライン    Phase 3: CLI+ジョブ
(型・Drive・構成)       (Runner・検証・永続化)    (コマンド・テンプレート)
     │                      │                      │
     ▼                      ▼                      ▼
 ┌─────────┐          ┌──────────┐           ┌──────────┐
 │ types   │────────▶ │ runner   │──────────▶│ CLI      │
 │ drive   │          │ ctx-build│           │ prompts  │
 │ config  │          │ validator│           │ budgets  │
 │ project │          │ committer│           │ E2E test │
 └─────────┘          │ snapshot │           └──────────┘
                      └──────────┘
                                              Phase 4: 同期・原則
                                              Phase 5: 投影・レビュー
                                              Phase 6: UI・自動化
```

---

## 2. Phase 1: 基盤（見積り: 最初に実装）

### 2.1 プロジェクト初期化

| # | タスク | 成果物 | 完了基準 |
|---|--------|--------|----------|
| 1.1.1 | npm workspaces 初期化 | package.json (root + 4 packages) | `npm install` 成功 |
| 1.1.2 | TypeScript 設定 | tsconfig.base.json, tsconfig.json, 各パッケージ tsconfig.json | `npm run build` 成功（空ソース） |
| 1.1.3 | vitest 設定 | vitest.config.ts | `npm test` 実行可能 |
| 1.1.4 | ESLint 設定 | eslint.config.js | `npm run lint` 実行可能 |

### 2.2 packages/types

| # | タスク | 成果物 | 完了基準 |
|---|--------|--------|----------|
| 1.2.1 | 共通型定義 | events.ts: BrainEvent, EventType, EventPayload | 型定義がビルド可能 |
| 1.2.2 | 全イベントペイロード型 + Zod | events.ts: 全 Payload + Schema | Zod parse テスト通過 |
| 1.2.3 | エンティティ型 + Zod | entities.ts: ThoughtUnit, Claim, Link, etc. | Zod parse テスト通過 |
| 1.2.4 | ジョブ型定義 | jobs.ts: JobType, JobSpec | 型チェック通過 |
| 1.2.5 | SyncState / QueueState 型 | sync-state.ts | Zod parse テスト通過 |
| 1.2.6 | RunnerOutput 型 + Zod | runner-output.ts | Zod parse テスト通過 |
| 1.2.7 | コンテキスト型 | context.ts: BuiltContext, Layer2Data | 型チェック通過 |
| 1.2.8 | ポリシー型 | policy.ts: PolicyConfig, BudgetConfig | 型チェック通過 |
| 1.2.9 | index.ts エクスポート | index.ts | 全型が @brain/types からインポート可能 |
| 1.2.10 | ユニットテスト | __tests__/events.test.ts, entities.test.ts | 全テスト通過 |

### 2.3 packages/drive

| # | タスク | 成果物 | 完了基準 |
|---|--------|--------|----------|
| 1.3.1 | DriveClient 基本実装 | client.ts | resolveFile, readFile, writeFile, appendJsonl, listFolder |
| 1.3.2 | CachedDriveClient | cached-client.ts | キャッシュヒット/ミス + flush テスト通過 |
| 1.3.3 | EventStore | events.ts | append, readRange, readAll テスト通過 |
| 1.3.4 | SnapshotStore | snapshots.ts | 全メソッドテスト通過 |
| 1.3.5 | BlobStore | blobs.ts | saveContextPack, saveRawResponse テスト通過 |
| 1.3.6 | init (フォルダ初期化) | init.ts | Drive フォルダ構造作成 |
| 1.3.7 | リトライロジック | client.ts 内 | 429/500/503 でリトライ、他は即時失敗 |
| 1.3.8 | DriveClient インターフェース抽出 | client.ts | MockDriveClient 作成可能 |
| 1.3.9 | ユニットテスト | __tests__/*.test.ts | MockDriveClient で全テスト通過 |

---

## 3. Phase 2: コアパイプライン

### 依存: Phase 1 完了

| # | タスク | 成果物 | 完了基準 |
|---|--------|--------|----------|
| 2.1 | Runner 実装 | runner.ts | Claude Code CLI 呼び出し、stdout JSON パース |
| 2.2 | Runner エラークラス | runner.ts | Timeout, ProcessError, ParseError |
| 2.3 | Runner テスト | runner.test.ts | モック child_process でテスト通過 |
| 2.4 | ContextBuilder 骨格 | context-builder/index.ts | build() が systemPrompt + userPrompt を返す |
| 2.5 | Layer 0 構築 | layer0-policy.ts | ポリシーヘッダー生成 |
| 2.6 | Layer 1 構築 | layer1-sync.ts | SyncState テキスト生成 |
| 2.7 | Layer 2 構築（共通） | layer2-job-core.ts | extractLayer2 ディスパッチ |
| 2.8 | ContextBuilder テスト | context-builder.test.ts | 決定論性テスト通過 |
| 2.9 | Validator 実装 | validator.ts | 5段階検証パイプライン |
| 2.10 | Validator テスト | validator.test.ts | 全検証ケース通過 |
| 2.11 | SnapshotBuilder 実装 | snapshot-builder.ts | rebuild + patch |
| 2.12 | SnapshotBuilder テスト | snapshot-builder.test.ts | rebuild == patch 一致性テスト通過 |
| 2.13 | Committer 実装 | committer.ts | ULID付与、イベント追記、スナップショット更新 |
| 2.14 | 仮ID差し替えロジック | committer.ts 内 | refs 内の仮 ID も正しく差し替え |
| 2.15 | Committer テスト | committer.test.ts | MockDriveClient で全テスト通過 |
| 2.16 | Orchestrator 実装 | orchestrator.ts | selectNextJob (tick/daily/weekly) |
| 2.17 | FailureTracker | orchestrator.ts 内 | 3回連続失敗スキップ |
| 2.18 | Orchestrator テスト | orchestrator.test.ts | 優先度テスト通過 |
| 2.19 | 統合テスト | integration.test.ts | パイプライン一気通貫テスト（モック） |

---

## 4. Phase 3: CLI + 基本ジョブ

### 依存: Phase 2 完了

| # | タスク | 成果物 | 完了基準 |
|---|--------|--------|----------|
| 3.1 | CLI エントリポイント | cli/src/index.ts | commander.js セットアップ |
| 3.2 | brain init コマンド | commands/init.ts | Drive フォルダ作成 + .env 書き込み |
| 3.3 | brain tick コマンド | commands/tick.ts | --dry-run, --job, --target, --verbose |
| 3.4 | brain capture コマンド | commands/capture.ts | テキスト / --stdin / --hooks |
| 3.5 | brain status コマンド | commands/status.ts | --detail, --json |
| 3.6 | brain rebuild コマンド | commands/rebuild.ts | --confirm |
| 3.7 | triage_inbox テンプレート | prompts/triage-inbox.hbs | Handlebars レンダリング成功 |
| 3.8 | triage_inbox L2 抽出 | templates/triage-inbox.ts | 正しいデータ選択 |
| 3.9 | extract_claims テンプレート | prompts/extract-claims.hbs | Handlebars レンダリング成功 |
| 3.10 | extract_claims L2 抽出 | templates/extract-claims.ts | 正しいデータ選択 |
| 3.11 | link_pass テンプレート + L2 | prompts/link-pass.hbs + templates/link-pass.ts | |
| 3.12 | summarize_thread テンプレート + L2 | prompts/summarize-thread.hbs + templates/summarize-thread.ts | |
| 3.13 | 共通パーシャル | _partials/*.hbs | policy-header, sync-state, output-format |
| 3.14 | Handlebars ヘルパー登録 | context-builder/index.ts | add, truncate, json |
| 3.15 | CLI テスト | commands.test.ts | 引数パーステスト通過 |
| 3.16 | E2E: capture → tick | 手動テスト | capture → triage → extract 連鎖動作 |

---

## 5. Phase 4: 同期・原則管理

### 依存: Phase 3 完了

| # | タスク | 成果物 | 完了基準 |
|---|--------|--------|----------|
| 4.1 | brain sync コマンド | commands/sync.ts | --set, --editor |
| 4.2 | SyncState 部分更新ロジック | sync.ts 内 | パス式 "attentionTopics[0].topic=X" パース |
| 4.3 | brain approve コマンド | commands/approve.ts | --comment |
| 4.4 | brain reject コマンド | approve.ts 内 (reject サブ) | |
| 4.5 | Principle バージョン管理 | committer.ts 拡張 | 旧版 superseded, 新版 active |
| 4.6 | 自動 apply_corrections トリガー | approve.ts 内 | approve → corrections → projection |
| 4.7 | brain decide コマンド | commands/decide.ts | --project, --rationale, --claims |
| 4.8 | brain correct コマンド | commands/correct.ts | --field, --value |
| 4.9 | policy_propose テンプレート + L2 | prompts/policy-propose.hbs | |
| 4.10 | apply_corrections テンプレート + L2 | prompts/apply-corrections.hbs | |
| 4.11 | 統合テスト: propose → approve | テスト | 原則変更フロー一気通貫 |

---

## 6. Phase 5: 投影・レビュー

### 依存: Phase 4 完了

| # | タスク | 成果物 | 完了基準 |
|---|--------|--------|----------|
| 5.1 | ProjectionBuilder | projection-builder.ts | Thread/Principle/Decision MD 生成 |
| 5.2 | brain project コマンド | commands/project.ts | --target, --download |
| 5.3 | projection_update テンプレート + L2 | prompts/projection-update.hbs | |
| 5.4 | brain weekly コマンド | commands/weekly.ts | レビューパック生成 |
| 5.5 | Weekly Review MD テンプレート | projection-builder.ts 内 | |
| 5.6 | brain daily コマンド | commands/daily.ts | --max-ticks, --skip-research |
| 5.7 | research_digest テンプレート + L2 | prompts/research-digest.hbs | |
| 5.8 | MCP ツール使用の Runner 対応 | runner.ts 拡張 | mcpConfigPath 有効時の挙動 |
| 5.9 | E2E: weekly review | 手動テスト | Reviews/YYYY-Www.md 生成 |

---

## 7. Phase 6: UI・自動化（後フェーズ）

| # | タスク | 説明 |
|---|--------|------|
| 6.1 | Next.js プロジェクト | packages/web/ |
| 6.2 | 管理画面 | ダッシュボード、status 表示 |
| 6.3 | 同期画面 | SyncState 編集 UI |
| 6.4 | 受信箱 | InboxItem 一覧、手動 triage |
| 6.5 | 知識対話 | エンティティ検索、グラフ表示 |
| 6.6 | 原則レビュー | Proposal diff 表示、approve/reject |
| 6.7 | HTTP API | packages/api/ (Express/Hono) |
| 6.8 | スケジューラ | node-cron or Cloud Scheduler |
| 6.9 | Cloud Run デプロイ | Dockerfile + deploy script |

---

## 8. タスク依存関係図

```
Phase 1                Phase 2                Phase 3              Phase 4-5
────────               ────────               ────────              ────────

1.1 project setup
  │
  ├──▶ 1.2 types ──────▶ 2.4-2.8 ctx-build ──▶ 3.7-3.14 prompts
  │                    │
  │                    ├──▶ 2.9-2.10 validator
  │                    │
  │                    ├──▶ 2.11-2.12 snap-build
  │                    │
  └──▶ 1.3 drive ──────┤
                       ├──▶ 2.1-2.3 runner
                       │
                       ├──▶ 2.13-2.15 committer
                       │
                       ├──▶ 2.16-2.18 orchestrator
                       │
                       └──▶ 2.19 integration ──▶ 3.1-3.6 CLI ──▶ 4.x sync/principle
                                                    │              │
                                                    └──▶ 3.16 E2E  └──▶ 5.x projection
```

---

## 9. 各フェーズの完了基準

### Phase 1 完了基準
- [ ] `npm install` が成功する
- [ ] `npm run build` が全パッケージでエラーなし
- [ ] `npm test` で types と drive のユニットテストが全通過
- [ ] MockDriveClient が正しく動作する

### Phase 2 完了基準
- [ ] モック環境でパイプライン全体が動作する（selectJob → build → run → validate → commit）
- [ ] SnapshotBuilder.rebuild と .patch の一致性テスト通過
- [ ] Validator が全ポリシー違反を検出する

### Phase 3 完了基準
- [ ] `brain init` が Drive にフォルダ構造を作成する
- [ ] `brain capture "テスト"` が events/ にイベントを追記する
- [ ] `brain tick` が Claude Code を呼び出し、イベントを生成する
- [ ] `brain status` がキュー状態を正しく表示する

### Phase 4 完了基準
- [ ] `brain sync --set` が SyncState を更新する
- [ ] `brain approve` が Principle 新バージョンを作成する
- [ ] approve 後に apply_corrections が自動実行される

### Phase 5 完了基準
- [ ] `brain project` が Obsidian MD を生成する
- [ ] `brain weekly` がレビューパックを生成する
- [ ] `brain daily` が research_digest を条件付きで実行する

---

## 10. リスクと対策

| リスク | 影響 | 対策 |
|--------|------|------|
| Claude Code CLI の出力形式変更 | Runner パース失敗 | Runner にバージョンチェック追加。エンベロープスキーマを Zod で検証 |
| Drive API レート制限 | daily/weekly で制限到達 | CachedDriveClient + flush()。max-ticks 調整 |
| プロンプト品質 | Validation 失敗率増加 | blobs/ に生レスポンス保存。テンプレート反復改善 |
| JSONL ファイル肥大化 | download+upload 遅延 | 日別分割で軽減。月次アーカイブ検討 |
| Zod を types に含める判断 | パッケージ設計の一貫性 | レビューで最終決定 |
