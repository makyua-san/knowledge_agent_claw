# 03 - Google Drive 連携設計

## 1. 認証方式

### 1.1 OAuth 2.0 フロー

```
ユーザー                    setup-oauth.ts              Google API
   │                             │                          │
   │ npm run setup-oauth         │                          │
   │────────────────────────────▶│                          │
   │                             │ consent URL 生成          │
   │                             │─────────────────────────▶│
   │ ブラウザで URL を開く       │◀─────────────────────────│
   │◀────────────────────────────│                          │
   │                             │                          │
   │ Google ログイン + 権限承認  │                          │
   │────────────────────────────────────────────────────▶  │
   │                             │                          │
   │ リダイレクト (auth code)    │                          │
   │────────────────────────────▶│                          │
   │                             │ code → tokens 交換       │
   │                             │─────────────────────────▶│
   │                             │◀─────────────────────────│
   │                             │ access + refresh token   │
   │                             │                          │
   │                             │ .env に保存              │
   │◀────────────────────────────│                          │
   │ "認証完了"                  │                          │
```

### 1.2 必要なスコープ

```
https://www.googleapis.com/auth/drive.file
```

`drive.file` スコープ: このアプリが作成したファイルのみアクセス可能。
ユーザーの全 Drive ファイルにはアクセスしない（最小権限原則）。

### 1.3 トークン管理

| 項目 | 保存先 | 説明 |
|------|--------|------|
| Client ID | `.env` | Google Cloud Console で取得 |
| Client Secret | `.env` | Google Cloud Console で取得 |
| Refresh Token | `.env` | setup-oauth.ts で取得。有効期限なし（revoke まで） |
| Access Token | メモリ | googleapis SDK が自動更新。保存不要 |

### 1.4 環境変数

```
GOOGLE_CLIENT_ID=xxx.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=xxx
GOOGLE_REFRESH_TOKEN=xxx
BRAINDB_ROOT_FOLDER_ID=xxx    # brain init で取得・設定
```

---

## 2. BrainDB フォルダ構造

`brain init` で以下のフォルダ構造を Google Drive 上に作成する。

```
BrainDB/                        ← ルートフォルダ (ID を BRAINDB_ROOT_FOLDER_ID に保存)
├── events/                     ← JSONL イベントファイル
├── snapshots/                  ← 状態スナップショット
│   └── runs/                   ← 実行記録
├── blobs/                      ← コンテキストパック、生レスポンス
└── projections/                ← Obsidian 互換 MD
    └── vault/
        ├── Principles/
        ├── Threads/
        ├── Decisions/
        └── Reviews/
```

### 初期ファイル

`brain init` で以下の初期ファイルも作成する:

| ファイル | 内容 |
|----------|------|
| `snapshots/entities.json` | 空の EntitiesSnapshot |
| `snapshots/edges.jsonl` | 空ファイル |
| `snapshots/sync_state.json` | デフォルト SyncState |
| `snapshots/queue_state.json` | 空キュー QueueState |

**デフォルト SyncState**:
```json
{
  "activeProjects": [],
  "activeThreads": [],
  "topQuestions": [],
  "attentionTopics": [],
  "openLoops": [],
  "constraints": {
    "dailyTimeBudgetMin": 30,
    "captureFrictionTolerance": "medium",
    "doNotTouchDomains": []
  },
  "principlePointer": "",
  "updated_at": ""
}
```

**デフォルト QueueState**:
```json
{
  "pending_inbox": [],
  "pending_extract": [],
  "pending_link": [],
  "pending_summarize": [],
  "last_research_at": "",
  "last_projection_at": ""
}
```

---

## 3. DriveClient API

### 3.1 クラス設計

```typescript
class DriveClient {
  private drive: drive_v3.Drive;
  private rootFolderId: string;
  private pathCache: Map<string, string>;  // relativePath → fileId

  static async create(options?: {
    credentialsPath?: string;
    rootFolderId?: string;
  }): Promise<DriveClient>;
}
```

### 3.2 パス解決メカニズム

BrainDB 相対パスを Drive File ID に解決する。中間フォルダが存在しない場合は自動作成。

```
resolveFile("events/2026-03-16.jsonl")
  │
  ├── pathCache にヒット → file ID 返却
  │
  └── キャッシュミス
      ├── "events" フォルダ ID を rootFolderId 内で検索
      │   └── なければ作成
      ├── "2026-03-16.jsonl" を events フォルダ内で検索
      │   └── なければ作成（空ファイル）
      ├── pathCache に登録
      └── file ID 返却
```

### 3.3 JSONL 追記の制約と実装

Google Drive API にはファイルへの「追記」操作がない。そのため以下の手順で実現:

```
appendJsonl("events/2026-03-16.jsonl", newLines)
  │
  ├── 1. resolveFile() → fileId
  ├── 2. files.get(fileId, { alt: "media" }) → 現在の内容をダウンロード
  ├── 3. 現在内容 + "\n" + newLines.join("\n") + "\n" を連結
  └── 4. files.update(fileId, { media: concatenated }) → アップロード
```

**制約事項**:
- 同時書き込み時にデータ競合の可能性がある → シングルユーザー前提で問題なし
- ファイルサイズが大きくなると download+upload が遅くなる → 日別分割で軽減
- Drive API の rate limit: 1000 req/100sec/user → 1 tick で 10-20 リクエスト程度なので問題なし

### 3.4 CachedDriveClient

実行単位でのメモリキャッシュ。1 tick 実行中に同じファイルを何度も読まないようにする。

```typescript
class CachedDriveClient extends DriveClient {
  private cache: Map<string, { content: string; dirty: boolean }>;

  // 読み取り: キャッシュヒットならDrive APIを呼ばない
  async readFile(path: string): Promise<string | null>;

  // 書き込み: キャッシュにdirtyマーク。Drive APIは呼ばない
  async writeFile(path: string, content: string): Promise<void>;

  // 全dirtyエントリをDriveに一括アップロード
  async flush(): Promise<void>;

  // キャッシュクリア（次回実行のため）
  clear(): void;
}
```

**使用パターン**:
```
tick 開始
  └── CachedDriveClient 生成
      ├── ContextBuilder で readFile() × N → キャッシュに蓄積
      ├── Committer で writeFile() × N → dirty マーク
      ├── flush() → dirty 分だけ Drive API 呼び出し
      └── clear() → メモリ解放
```

---

## 4. EventStore 設計

```typescript
class EventStore {
  constructor(private drive: DriveClient) {}

  // 今日の JSONL に追記
  async append(events: BrainEvent[]): Promise<void> {
    const today = formatDate(new Date()); // "YYYY-MM-DD"
    const lines = events.map(e => JSON.stringify(e));
    await this.drive.appendJsonl(`events/${today}.jsonl`, lines);
  }

  // 日付範囲で読み取り
  async readRange(from: string, to: string): Promise<BrainEvent[]> {
    const dates = generateDateRange(from, to);
    const events: BrainEvent[] = [];
    for (const date of dates) {
      const content = await this.drive.readFile(`events/${date}.jsonl`);
      if (content) {
        const lines = content.trim().split("\n").filter(Boolean);
        events.push(...lines.map(line => JSON.parse(line)));
      }
    }
    return events;
  }

  // 全イベント読み取り (rebuild用)
  async readAll(): Promise<BrainEvent[]> {
    const files = await this.drive.listFolder("events");
    const sorted = files.filter(f => f.endsWith(".jsonl")).sort();
    const events: BrainEvent[] = [];
    for (const file of sorted) {
      const content = await this.drive.readFile(`events/${file}`);
      if (content) {
        const lines = content.trim().split("\n").filter(Boolean);
        events.push(...lines.map(line => JSON.parse(line)));
      }
    }
    return events;
  }
}
```

---

## 5. SnapshotStore 設計

```typescript
class SnapshotStore {
  constructor(private drive: DriveClient) {}

  async readEntities(): Promise<EntitiesSnapshot> {
    const content = await this.drive.readFile("snapshots/entities.json");
    return content ? JSON.parse(content) : createEmptyEntitiesSnapshot();
  }

  async writeEntities(snap: EntitiesSnapshot): Promise<void> {
    await this.drive.writeFile("snapshots/entities.json", JSON.stringify(snap, null, 2));
  }

  async readEdges(): Promise<Link[]> {
    const content = await this.drive.readFile("snapshots/edges.jsonl");
    if (!content) return [];
    return content.trim().split("\n").filter(Boolean).map(line => JSON.parse(line));
  }

  async appendEdges(edges: Link[]): Promise<void> {
    const lines = edges.map(e => JSON.stringify(e));
    await this.drive.appendJsonl("snapshots/edges.jsonl", lines);
  }

  async readSyncState(): Promise<SyncState> {
    const content = await this.drive.readFile("snapshots/sync_state.json");
    return content ? JSON.parse(content) : createDefaultSyncState();
  }

  async writeSyncState(state: SyncState): Promise<void> {
    await this.drive.writeFile("snapshots/sync_state.json", JSON.stringify(state, null, 2));
  }

  async readQueueState(): Promise<QueueState> {
    const content = await this.drive.readFile("snapshots/queue_state.json");
    return content ? JSON.parse(content) : createDefaultQueueState();
  }

  async writeQueueState(state: QueueState): Promise<void> {
    await this.drive.writeFile("snapshots/queue_state.json", JSON.stringify(state, null, 2));
  }

  async writeRunRecord(record: RunRecord): Promise<void> {
    await this.drive.writeFile(
      `snapshots/runs/${record.run_id}.json`,
      JSON.stringify(record, null, 2)
    );
  }

  async listRunRecords(limit = 20): Promise<RunRecord[]> {
    const files = await this.drive.listFolder("snapshots/runs");
    const sorted = files.sort().reverse().slice(0, limit);
    const records: RunRecord[] = [];
    for (const file of sorted) {
      const content = await this.drive.readFile(`snapshots/runs/${file}`);
      if (content) records.push(JSON.parse(content));
    }
    return records;
  }
}
```

---

## 6. BlobStore 設計

```typescript
class BlobStore {
  constructor(private drive: DriveClient) {}

  // コンテキストパック保存 (監査用)
  async saveContextPack(runId: string, pack: object): Promise<string> {
    const path = `blobs/ctx_${runId}.json`;
    await this.drive.writeFile(path, JSON.stringify(pack, null, 2));
    return path;
  }

  // 生レスポンス保存 (パースエラー時のデバッグ用)
  async saveRawResponse(runId: string, raw: string): Promise<string> {
    const path = `blobs/raw_${runId}.txt`;
    await this.drive.writeFile(path, raw);
    return path;
  }

  // Source コンテンツ保存 (research_digest 用)
  async saveSourceContent(sourceId: string, content: string): Promise<string> {
    const path = `blobs/src_${sourceId}.txt`;
    await this.drive.writeFile(path, content);
    return path;
  }
}
```

---

## 7. Drive 操作のエラーハンドリング

| エラー | HTTP Status | 対処 |
|--------|-------------|------|
| 認証エラー | 401 | refresh token で再取得。失敗ならエラー終了 |
| 権限エラー | 403 | エラーメッセージ表示。setup-oauth 再実行を案内 |
| ファイル未発見 | 404 | readFile は null 返却。appendJsonl は自動作成 |
| レート制限 | 429 | exponential backoff (1s, 2s, 4s) で最大3回リトライ |
| サーバーエラー | 500/503 | exponential backoff で最大3回リトライ |
| ネットワークエラー | - | エラーメッセージ表示。手動リトライを案内 |

### リトライ実装

```typescript
async function withRetry<T>(
  fn: () => Promise<T>,
  maxRetries = 3,
  baseDelayMs = 1000
): Promise<T> {
  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      return await fn();
    } catch (error) {
      if (attempt === maxRetries) throw error;
      if (!isRetryable(error)) throw error;
      const delay = baseDelayMs * Math.pow(2, attempt);
      await sleep(delay);
    }
  }
  throw new Error("unreachable");
}

function isRetryable(error: unknown): boolean {
  if (error instanceof GaxiosError) {
    return [429, 500, 503].includes(error.response?.status ?? 0);
  }
  return false;
}
```

---

## 8. Runner 側の Drive アクセス（MCP）

Runner (Claude Code) は MCP Server 経由で Drive にアクセスする。
ただし MVP 段階では L2 コンテキストが事前構築されるため、MCP 使用は限定的。

### MCP が必要なジョブ

| ジョブ | MCP 用途 |
|--------|----------|
| research_digest | Web 上のソースを取得後、Source として Drive に保存 |
| apply_corrections | 影響範囲のエンティティを追加読み取り |

### MCP 設定 (config/mcp-drive.json)

```json
{
  "mcpServers": {
    "gdrive": {
      "command": "npx",
      "args": ["-y", "@anthropic/gdrive-mcp-server"],
      "env": {
        "GOOGLE_CLIENT_ID": "${GOOGLE_CLIENT_ID}",
        "GOOGLE_CLIENT_SECRET": "${GOOGLE_CLIENT_SECRET}",
        "GOOGLE_REFRESH_TOKEN": "${GOOGLE_REFRESH_TOKEN}"
      }
    }
  }
}
```

**注意**: MCP Server は Runner プロセスの子プロセスとして起動される。
Runner 終了時に自動的にクリーンアップされる。
