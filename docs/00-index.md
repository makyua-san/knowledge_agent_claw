# Knowledge Agent Claw - 設計書一覧

## ドキュメント構成

| # | ドキュメント | 内容 | 対象フェーズ |
|---|---|---|---|
| 01 | [システムアーキテクチャ](./01-architecture.md) | 全体構成、パッケージ依存、設計原則、通信パターン | 全フェーズ |
| 02 | [データモデル](./02-data-model.md) | イベント型、エンティティ型、Zodスキーマ定義、状態遷移 | Phase 1 |
| 03 | [Google Drive連携](./03-google-drive.md) | 認証フロー、DriveClient API、ファイル構造、制約 | Phase 1 |
| 04 | [コアパイプライン](./04-core-pipeline.md) | Orchestrator、Runner、Validator、Committer、SnapshotBuilder | Phase 2 |
| 05 | [コンテキストビルダー & プロンプト](./05-context-and-prompts.md) | L0/L1/L2層構築、Handlebarsテンプレート全文 | Phase 2-3 |
| 06 | [CLIコマンド仕様](./06-cli-commands.md) | 全コマンドの引数、動作、出力形式、エラー | Phase 3-4 |
| 07 | [エラーハンドリング & リカバリ](./07-error-handling.md) | エラー分類、リトライ戦略、障害復旧手順 | Phase 2-3 |
| 08 | [テスト戦略](./08-testing-strategy.md) | テスト分類、モック戦略、検証シナリオ | 全フェーズ |
| 09 | [プロジェクト構成 & ビルド](./09-project-setup.md) | package.json、tsconfig、npm workspaces、依存関係 | Phase 1 |
| 10 | [実装計画 & タスク分解](./10-implementation-plan.md) | フェーズ別タスク一覧、依存関係、完了基準 | 全フェーズ |

## レビュー手順

1. **02-data-model.md** を最初にレビュー（全コンポーネントの基盤）
2. **03-google-drive.md** + **09-project-setup.md** （技術基盤）
3. **04-core-pipeline.md** + **05-context-and-prompts.md** （ビジネスロジック中核）
4. **06-cli-commands.md** （ユーザーインターフェース）
5. **07-error-handling.md** + **08-testing-strategy.md** （品質保証）
6. **10-implementation-plan.md** （実装順序の最終確認）

## 凡例

- `[必須]` — コーディング開始前に合意が必要
- `[推奨]` — 実装中に調整可能
- `[後回し]` — 後フェーズで詳細化
