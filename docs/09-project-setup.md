# 09 - プロジェクト構成 & ビルド設計

## 1. npm workspaces 構成

### 1.1 ルート package.json

```json
{
  "name": "knowledge-agent-claw",
  "private": true,
  "workspaces": [
    "packages/types",
    "packages/drive",
    "packages/core",
    "packages/cli"
  ],
  "scripts": {
    "build": "npm run build --workspaces",
    "test": "vitest run",
    "test:watch": "vitest",
    "lint": "eslint packages/*/src/**/*.ts",
    "clean": "rm -rf packages/*/dist packages/*/*.tsbuildinfo",
    "setup-oauth": "npx tsx scripts/setup-oauth.ts"
  },
  "devDependencies": {
    "typescript": "^5.5.0",
    "vitest": "^2.0.0",
    "eslint": "^9.0.0",
    "@typescript-eslint/eslint-plugin": "^8.0.0",
    "@typescript-eslint/parser": "^8.0.0",
    "tsx": "^4.0.0"
  },
  "engines": {
    "node": ">=20.0.0"
  }
}
```

### 1.2 packages/types/package.json

```json
{
  "name": "@brain/types",
  "version": "0.1.0",
  "private": true,
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "scripts": {
    "build": "tsc -b"
  },
  "dependencies": {
    "zod": "^3.23.0"
  }
}
```

### 1.3 packages/drive/package.json

```json
{
  "name": "@brain/drive",
  "version": "0.1.0",
  "private": true,
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "scripts": {
    "build": "tsc -b"
  },
  "dependencies": {
    "@brain/types": "*",
    "googleapis": "^140.0.0"
  }
}
```

### 1.4 packages/core/package.json

```json
{
  "name": "@brain/core",
  "version": "0.1.0",
  "private": true,
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "scripts": {
    "build": "tsc -b"
  },
  "dependencies": {
    "@brain/types": "*",
    "@brain/drive": "*",
    "handlebars": "^4.7.0",
    "ulid": "^2.3.0"
  }
}
```

### 1.5 packages/cli/package.json

```json
{
  "name": "@brain/cli",
  "version": "0.1.0",
  "private": true,
  "bin": {
    "brain": "./dist/index.js"
  },
  "scripts": {
    "build": "tsc -b"
  },
  "dependencies": {
    "@brain/types": "*",
    "@brain/drive": "*",
    "@brain/core": "*",
    "commander": "^12.0.0",
    "dotenv": "^16.4.0"
  }
}
```

---

## 2. TypeScript 設定

### 2.1 tsconfig.base.json（共通設定）

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "Node16",
    "moduleResolution": "Node16",
    "lib": ["ES2022"],
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "composite": true
  }
}
```

### 2.2 tsconfig.json（ルート — プロジェクト参照）

```json
{
  "files": [],
  "references": [
    { "path": "packages/types" },
    { "path": "packages/drive" },
    { "path": "packages/core" },
    { "path": "packages/cli" }
  ]
}
```

### 2.3 packages/types/tsconfig.json

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src/**/*"]
}
```

### 2.4 packages/drive/tsconfig.json

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src/**/*"],
  "references": [
    { "path": "../types" }
  ]
}
```

### 2.5 packages/core/tsconfig.json

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src/**/*"],
  "references": [
    { "path": "../types" },
    { "path": "../drive" }
  ]
}
```

### 2.6 packages/cli/tsconfig.json

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src/**/*"],
  "references": [
    { "path": "../types" },
    { "path": "../drive" },
    { "path": "../core" }
  ]
}
```

---

## 3. vitest 設定

### 3.1 vitest.config.ts（ルート）

```typescript
import { defineConfig } from "vitest/config";
import path from "path";

export default defineConfig({
  test: {
    globals: true,
    include: ["packages/*/src/__tests__/**/*.test.ts"],
    coverage: {
      provider: "v8",
      include: ["packages/*/src/**/*.ts"],
      exclude: [
        "packages/*/src/__tests__/**",
        "packages/*/src/index.ts",
      ],
    },
  },
  resolve: {
    alias: {
      "@brain/types": path.resolve(__dirname, "packages/types/src"),
      "@brain/drive": path.resolve(__dirname, "packages/drive/src"),
      "@brain/core": path.resolve(__dirname, "packages/core/src"),
    },
  },
});
```

---

## 4. 依存関係一覧

### 4.1 本番依存

| パッケージ | バージョン | 使用箇所 | 用途 |
|---|---|---|---|
| zod | ^3.23 | types | スキーマ定義・バリデーション |
| googleapis | ^140 | drive | Google Drive API クライアント |
| handlebars | ^4.7 | core | プロンプトテンプレート |
| ulid | ^2.3 | core | イベント ID 生成 |
| commander | ^12 | cli | CLI フレームワーク |
| dotenv | ^16.4 | cli | 環境変数読み込み |

### 4.2 開発依存

| パッケージ | バージョン | 用途 |
|---|---|---|
| typescript | ^5.5 | コンパイラ |
| vitest | ^2.0 | テストランナー |
| eslint | ^9.0 | リンター |
| @typescript-eslint/* | ^8.0 | TS用ESLintプラグイン |
| tsx | ^4.0 | TS直接実行（スクリプト用） |

---

## 5. ビルド手順

### 5.1 初回セットアップ

```bash
# 1. 依存インストール
npm install

# 2. 全パッケージビルド (依存順に自動解決)
npm run build

# 3. OAuth セットアップ
npm run setup-oauth

# 4. BrainDB 初期化
npx brain init
```

### 5.2 開発フロー

```bash
# テスト実行
npm test

# ウォッチモード
npm run test:watch

# 個別パッケージビルド
npm run build -w packages/types
npm run build -w packages/core

# CLI 実行 (ビルド後)
npx brain status

# CLI 実行 (tsx で直接)
npx tsx packages/cli/src/index.ts status
```

### 5.3 ビルド順序

npm workspaces + TypeScript プロジェクト参照により自動解決:

```
types → drive → core → cli
```

`tsc -b` が参照グラフを辿り、必要なパッケージから順にビルド。

---

## 6. ディレクトリ構成（最終形）

```
knowledge_agent_claw/
├── package.json
├── tsconfig.base.json
├── tsconfig.json
├── vitest.config.ts
├── .env.example
├── .env                    # (gitignore)
├── .gitignore
├── CLAUDE.md
│
├── docs/                   # 設計書
│   ├── 00-index.md
│   ├── 01-architecture.md
│   ├── ...
│   └── 10-implementation-plan.md
│
├── packages/
│   ├── types/
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   └── src/
│   │       ├── index.ts
│   │       ├── events.ts
│   │       ├── entities.ts
│   │       ├── jobs.ts
│   │       ├── sync-state.ts
│   │       ├── context.ts
│   │       ├── policy.ts
│   │       ├── runner-output.ts
│   │       └── __tests__/
│   │           ├── events.test.ts
│   │           └── entities.test.ts
│   │
│   ├── drive/
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   └── src/
│   │       ├── index.ts
│   │       ├── client.ts
│   │       ├── cached-client.ts
│   │       ├── events.ts
│   │       ├── snapshots.ts
│   │       ├── blobs.ts
│   │       ├── projections.ts
│   │       ├── locks.ts
│   │       ├── init.ts
│   │       └── __tests__/
│   │           ├── client.test.ts
│   │           ├── events.test.ts
│   │           └── snapshots.test.ts
│   │
│   ├── core/
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   └── src/
│   │       ├── index.ts
│   │       ├── orchestrator.ts
│   │       ├── context-builder/
│   │       │   ├── index.ts
│   │       │   ├── layer0-policy.ts
│   │       │   ├── layer1-sync.ts
│   │       │   ├── layer2-job-core.ts
│   │       │   └── templates/
│   │       │       ├── triage-inbox.ts
│   │       │       ├── extract-claims.ts
│   │       │       ├── link-pass.ts
│   │       │       ├── summarize-thread.ts
│   │       │       ├── research-digest.ts
│   │       │       ├── policy-propose.ts
│   │       │       ├── projection-update.ts
│   │       │       └── apply-corrections.ts
│   │       ├── runner.ts
│   │       ├── validator.ts
│   │       ├── committer.ts
│   │       ├── snapshot-builder.ts
│   │       ├── projection-builder.ts
│   │       └── __tests__/
│   │           ├── orchestrator.test.ts
│   │           ├── context-builder.test.ts
│   │           ├── runner.test.ts
│   │           ├── validator.test.ts
│   │           ├── committer.test.ts
│   │           └── snapshot-builder.test.ts
│   │
│   └── cli/
│       ├── package.json
│       ├── tsconfig.json
│       └── src/
│           ├── index.ts
│           └── commands/
│               ├── init.ts
│               ├── tick.ts
│               ├── daily.ts
│               ├── weekly.ts
│               ├── capture.ts
│               ├── sync.ts
│               ├── approve.ts
│               ├── decide.ts
│               ├── correct.ts
│               ├── status.ts
│               ├── rebuild.ts
│               └── project.ts
│
├── prompts/
│   ├── _partials/
│   │   ├── policy-header.hbs
│   │   ├── sync-state.hbs
│   │   └── output-format.hbs
│   ├── triage-inbox.hbs
│   ├── extract-claims.hbs
│   ├── link-pass.hbs
│   ├── summarize-thread.hbs
│   ├── research-digest.hbs
│   ├── policy-propose.hbs
│   ├── projection-update.hbs
│   └── apply-corrections.hbs
│
├── config/
│   ├── mcp-drive.json
│   ├── budgets.json
│   └── policy.json
│
└── scripts/
    ├── setup-oauth.ts
    └── rebuild-snapshots.ts
```

---

## 7. レビュー判断ポイント

### 7.1 zod を types に含めるか core に含めるか

**選択肢A (現設計)**: types に zod を含める
- メリット: 型定義とスキーマが同じ場所
- デメリット: types の「外部依存なし」原則に違反

**選択肢B**: core に zod スキーマを配置
- メリット: types が純粋な型定義のまま
- デメリット: 型とスキーマが分離、整合性管理が必要

**推奨**: 選択肢A。zod は型推論とスキーマが一体であり、分離するメリットが小さい。

### 7.2 module 形式

**選択肢A (現設計)**: `"module": "Node16"` (CJS)
- メリット: Node.js エコシステムとの互換性が高い
- デメリット: ESM が主流になりつつある

**選択肢B**: `"module": "ESNext"` + `"type": "module"` (ESM)
- メリット: モダン
- デメリット: googleapis 等の CJS 依存との互換性問題

**推奨**: 選択肢A。googleapis が CJS 中心のため。
