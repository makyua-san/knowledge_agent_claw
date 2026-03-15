# 05 - コンテキストビルダー & プロンプト設計

## 1. レイヤ構造

```
┌─────────────────────────────────────────┐
│ --system-prompt (CLI引数)               │
│                                         │
│  Layer 0: POLICY (予算・許可・禁止)     │
│  Layer 1: SYNC STATE (ユーザー状態)     │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ stdin (プロンプト本文)                  │
│                                         │
│  Layer 2: JOB CORE (エンティティ)       │
│  タスク指示 (ジョブ固有手順)            │
│  出力形式 (RunnerOutput JSONスキーマ)   │
└─────────────────────────────────────────┘

(Layer 3: Claude Code が実行時に自力取得)
```

### 設計意図

- **systemPrompt** にはセッション不変の情報（ポリシー、ユーザー状態）を配置
- **userPrompt (stdin)** にはジョブ固有の可変情報を配置
- Layer 0-2 は完全に決定論的（LLM 呼び出しなし）

---

## 2. ContextBuilder API

```typescript
interface BuiltContext {
  systemPrompt: string;
  userPrompt: string;
  contextPackHash: string;   // SHA-256
  rawContextPack: object;    // blobs 保存用
}

class ContextBuilder {
  constructor(
    private snapshots: SnapshotStore,
    private promptsDir: string,  // prompts/ ディレクトリパス
  ) {}

  async build(job: JobSpec): Promise<BuiltContext> {
    const syncState = await this.snapshots.readSyncState();
    const entities = await this.snapshots.readEntities();
    const edges = await this.snapshots.readEdges();
    const budget = loadBudget(job.jobType);

    // Layer 0 + Layer 1 → systemPrompt
    const layer0 = buildLayer0(job.jobType, budget);
    const layer1 = buildLayer1(syncState);
    const systemPrompt = layer0 + "\n\n" + layer1;

    // Layer 2 + タスク指示 + 出力形式 → userPrompt
    const layer2Data = extractLayer2(job, entities, edges);
    const userPrompt = renderTemplate(job.jobType, layer2Data);

    const rawContextPack = { layer0, layer1, layer2Data, job };
    const contextPackHash = sha256(JSON.stringify(rawContextPack));

    return { systemPrompt, userPrompt, contextPackHash, rawContextPack };
  }
}
```

---

## 3. Layer 0: POLICY

### 3.1 テンプレート (prompts/_partials/policy-header.hbs)

```handlebars
# SYSTEM POLICY

You are a knowledge processing agent for the "Brain" external memory system.
You MUST follow these rules strictly.

## Budget
- Maximum steps: {{budget.max_steps}}
- Maximum tool calls: {{budget.max_tool_calls}}
- You MUST complete within these limits.

## Allowed Output Event Types
{{#each allowedEventTypes}}
- {{this}}
{{/each}}

## Forbidden Actions
- You MUST NOT emit "approval" events. Only the human user can approve or reject proposals.
- You MUST NOT fabricate sources. If claim_type is "fact", source_id is REQUIRED.
- You MUST NOT process content in these restricted domains: {{#each doNotTouchDomains}}{{this}}{{#unless @last}}, {{/unless}}{{/each}}

## Output Format
- Respond with ONLY a single JSON object matching the RunnerOutput schema.
- Do NOT include any text before or after the JSON.
- Do NOT use markdown code fences.
```

### 3.2 buildLayer0 実装ロジック

```typescript
function buildLayer0(jobType: JobType, budget: BudgetConfig): string {
  const template = Handlebars.compile(readFile("prompts/_partials/policy-header.hbs"));
  return template({
    budget,
    allowedEventTypes: ALLOWED_EVENT_TYPES[jobType],
    doNotTouchDomains: [], // SyncState から注入（buildLayer1側で統合も可）
  });
}
```

---

## 4. Layer 1: SYNC STATE

### 4.1 テンプレート (prompts/_partials/sync-state.hbs)

```handlebars
# USER CONTEXT (SyncState)

## Active Projects
{{#each syncState.activeProjects}}
- {{this}}
{{/each}}
{{#unless syncState.activeProjects.length}}
(none)
{{/unless}}

## Active Threads
{{#each syncState.activeThreads}}
- {{this}}
{{/each}}
{{#unless syncState.activeThreads.length}}
(none)
{{/unless}}

## Top Questions
{{#each syncState.topQuestions}}
{{add @index 1}}. [priority={{priority}}] {{question}}
{{/each}}

## Attention Topics
{{#each syncState.attentionTopics}}
- {{topic}} (weight: {{weight}})
{{/each}}

## Open Loops
{{#each syncState.openLoops}}
- [{{priority}}] {{question}} (since {{created_at}})
{{/each}}

## Constraints
- Daily time budget: {{syncState.constraints.dailyTimeBudgetMin}} min
- Do not touch domains: {{#each syncState.constraints.doNotTouchDomains}}{{this}}{{#unless @last}}, {{/unless}}{{/each}}
- Active principle: {{syncState.principlePointer}}
```

---

## 5. Layer 2: JOB CORE（ジョブ別データ選択）

### 5.1 データ選択ルール [必須]

| ジョブ種別 | target | thread_recent | principle | decision | inbox | 追加データ |
|---|---|---|---|---|---|---|
| triage_inbox | InboxItem | 最大2 | 1 | - | - | ThoughtUnit本文 |
| extract_claims | ThoughtUnit | 最大2 | 1 | 最大1 | - | - |
| link_pass | Claim | - | 1 | - | - | 関連Claim上位5, 関連Edge上位10 |
| summarize_thread | Thread | 全Thought | 1 | 最大1 | - | 現在要約 |
| research_digest | attentionTopic | - | 1 | - | - | openQuestions上位 |
| policy_propose | Principle(active) | - | - | - | - | 矛盾Claim一覧, 関連Thread |
| projection_update | Thread/Project | 全Thought | 1 | 全Decision | - | Claim一覧, Link一覧 |
| apply_corrections | 訂正対象Entity | 最大2 | 1 | - | - | 関連Link, 要約 |

### 5.2 extractLayer2 実装ロジック

```typescript
function extractLayer2(
  job: JobSpec,
  entities: EntitiesSnapshot,
  edges: Link[]
): Layer2Data {
  switch (job.jobType) {
    case "triage_inbox":
      return extractTriageInbox(job, entities);
    case "extract_claims":
      return extractExtractClaims(job, entities);
    case "link_pass":
      return extractLinkPass(job, entities, edges);
    // ... 以下同様
  }
}

function extractTriageInbox(job: JobSpec, entities: EntitiesSnapshot): Layer2Data {
  const inbox = entities.inbox[job.targetId];
  const thought = entities.thoughts[inbox.thought_id];
  const thread = thought.thread_id ? entities.threads[thought.thread_id] : null;

  // thread_recent: 同一Thread の直近2つの ThoughtUnit
  const recentThoughts = thread
    ? thread.thought_ids
        .map(id => entities.thoughts[id])
        .filter(Boolean)
        .sort((a, b) => b.created_at.localeCompare(a.created_at))
        .slice(0, 2)
    : [];

  // principle: 現在有効な Principle
  const principle = Object.values(entities.principles)
    .find(p => p.status === "active");

  return {
    target: { inbox, thought },
    threadRecent: recentThoughts,
    principle,
    decision: null,
    extra: {},
  };
}
```

---

## 6. 出力形式テンプレート

### 6.1 共通出力フォーマット (prompts/_partials/output-format.hbs)

```handlebars
# OUTPUT FORMAT

Respond with a single JSON object with this exact structure:

```json
{
  "step_logs": [
    {
      "step": 1,
      "action": "what you did",
      "notes": "details",
      "new_info": "optional new information discovered"
    }
  ],
  "emit_events": [
    {
      "type": "<event_type>",
      "payload": { ... },
      "refs": ["optional_related_ids"]
    }
  ],
  "self_check": {
    "used_tool_calls": 0,
    "stopped_reason": "complete",
    "policy_violations": []
  }
}
```

Rules:
- emit_events.type MUST be one of: {{#each allowedEventTypes}}{{this}}{{#unless @last}}, {{/unless}}{{/each}}
- step_logs MUST have at least 1 entry
- self_check.policy_violations should list any policy rules you were unable to follow (ideally empty)
- If you used MCP tools, increment used_tool_calls accordingly
```

---

## 7. ジョブ別プロンプトテンプレート全文

### 7.1 triage_inbox (prompts/triage-inbox.hbs)

```handlebars
{{> policy-header}}
{{> sync-state}}

---

# TASK: Triage Inbox Item

You are triaging a new thought captured by the user. Decide what to do with it.

## Target InboxItem

- ID: {{target.inbox.id}}
- Created: {{target.inbox.created_at}}
- Status: {{target.inbox.status}}

## ThoughtUnit Content

{{target.thought.content}}

- Hooks detected: {{#each target.thought.hooks}}{{this}}{{#unless @last}}, {{/unless}}{{/each}}
- Thread: {{#if target.thought.thread_id}}{{target.thought.thread_id}}{{else}}(none){{/if}}

{{#if threadRecent.length}}
## Recent Thoughts in Same Thread

{{#each threadRecent}}
### {{created_at}}
{{content}}

{{/each}}
{{/if}}

{{#if principle}}
## Active Principle

{{principle.text}}
{{/if}}

## Instructions

Analyze this thought and decide:
1. **keep** — worth saving as scratch-tier (working material)
2. **promote** — high value, save as knowledge-tier (reusable insight)
3. **discard** — noise, no value
4. **snooze** — can't decide now, revisit later

For each hook detected in the thought, emit a "signal" event with:
- thought_id: "{{target.thought.id}}"
- hook_type: the hook type
- detail: your reasoning, MUST include one of: "keep", "promote", "discard", "snooze" as the triage decision

{{> output-format}}
```

### 7.2 extract_claims (prompts/extract-claims.hbs)

```handlebars
{{> policy-header}}
{{> sync-state}}

---

# TASK: Extract Claims

Extract structured claims from the following thought.

## Target ThoughtUnit

- ID: {{target.id}}
- Created: {{target.created_at}}
- Tier: {{target.tier}}

### Content

{{target.content}}

{{#if threadRecent.length}}
## Recent Context (Same Thread)

{{#each threadRecent}}
### {{created_at}}
{{content}}

{{/each}}
{{/if}}

{{#if principle}}
## Active Principle

{{principle.text}}
{{/if}}

{{#if decision}}
## Latest Decision

{{decision.statement}} — {{decision.rationale}}
{{/if}}

## Instructions

1. Read the thought carefully.
2. Extract distinct claims. Each claim should be:
   - **fact**: objectively verifiable statement. REQUIRES source_id.
   - **hypothesis**: testable conjecture
   - **inference**: logical derivation from other claims
   - **opinion**: subjective judgment
   - **procedure**: repeatable method or process
3. Assign confidence (0.0-1.0) based on evidence strength.
4. Add relevant tags for categorization.
5. If you notice potential links to existing concepts, emit link_suggestion events.

Emit "extract" events with the extracted claims.
Use temporary IDs like "__new_1", "__new_2" for new claim IDs.

{{> output-format}}
```

### 7.3 link_pass (prompts/link-pass.hbs)

```handlebars
{{> policy-header}}
{{> sync-state}}

---

# TASK: Link Discovery

Find meaningful connections between the target claim and existing claims.

## Target Claim

- ID: {{target.id}}
- Type: {{target.claim_type}}
- Text: {{target.text}}
- Confidence: {{target.confidence}}
- Tags: {{#each target.tags}}{{this}}{{#unless @last}}, {{/unless}}{{/each}}

{{#if principle}}
## Active Principle

{{principle.text}}
{{/if}}

## Candidate Claims (Top 5 by relevance)

{{#each candidateClaims}}
### {{id}}
- Type: {{claim_type}}
- Text: {{text}}
- Confidence: {{confidence}}
- Tags: {{#each tags}}{{this}}{{#unless @last}}, {{/unless}}{{/each}}

{{/each}}

## Existing Edges (Top 10)

{{#each existingEdges}}
- {{from_id}} —[{{relation}}, {{strength}}]—> {{to_id}}: {{rationale}}
{{/each}}

## Instructions

1. Compare the target claim against each candidate.
2. For each meaningful relationship found, emit a "link" or "link_suggestion" event:
   - **link**: high confidence relationship (strength >= 0.7)
   - **link_suggestion**: plausible but uncertain relationship
3. Relation types: supports, contradicts, refines, derived_from, impacts, duplicate, related
4. Assign strength (0.0-1.0) and provide rationale.
5. Do NOT create trivial or obvious links. Quality over quantity.

{{> output-format}}
```

### 7.4 summarize_thread (prompts/summarize-thread.hbs)

```handlebars
{{> policy-header}}
{{> sync-state}}

---

# TASK: Summarize Thread

Update the summary for this thread based on all its thoughts.

## Thread

- ID: {{target.id}}
- Title: {{target.title}}
- Status: {{target.status}}

{{#if target.summary}}
## Current Summary

{{target.summary}}
{{/if}}

## All Thoughts (chronological)

{{#each thoughts}}
### [{{created_at}}] {{id}}
{{content}}

{{/each}}

{{#if principle}}
## Active Principle

{{principle.text}}
{{/if}}

{{#if decision}}
## Latest Decision

{{decision.statement}}
{{/if}}

## Instructions

1. Read all thoughts in chronological order.
2. Write a comprehensive summary that captures:
   - Key insights and conclusions
   - Open questions remaining
   - Important decisions made
   - Evolution of thinking over time
3. Emit a "summarize" event with the new summary.
4. If the current summary exists, note what changed.

{{> output-format}}
```

### 7.5 research_digest (prompts/research-digest.hbs)

```handlebars
{{> policy-header}}
{{> sync-state}}

---

# TASK: Research Digest

Conduct lightweight web research on the given topic.

## Topic

{{target.topic}} (weight: {{target.weight}})

## Open Questions to Investigate

{{#each openQuestions}}
{{add @index 1}}. [priority={{priority}}] {{question}}
{{/each}}

{{#if principle}}
## Active Principle

{{principle.text}}
{{/if}}

## Instructions

1. Use web search/fetch tools to find relevant, recent information.
2. Maximum {{budget.max_tool_calls}} tool calls.
3. For each useful source found, note it in step_logs.
4. Extract claims from the research:
   - **fact**: cite the source URL. MUST include source_id.
   - **hypothesis**: based on the findings
   - **inference**: derived from combining sources
5. Do NOT include opinions or unverifiable claims as facts.
6. Focus on the open questions listed above.
7. Emit "extract" events for discovered claims.
8. Emit "link_suggestion" events if claims relate to existing knowledge.

Note: Sources will be saved by the system. Use temporary IDs like "__src_1" for source references.

{{> output-format}}
```

### 7.6 policy_propose (prompts/policy-propose.hbs)

```handlebars
{{> policy-header}}
{{> sync-state}}

---

# TASK: Propose Principle Change

Review the current principle and propose a change if warranted.

## Current Principle

- ID: {{target.id}}
- Version: {{target.version}}
- Status: {{target.status}}

### Text

{{target.text}}

### Rationale

{{target.rationale}}

## Contradicting Claims

{{#each contradictions}}
### Pair {{add @index 1}}
- Claim A: {{claimA.text}} ({{claimA.claim_type}}, confidence: {{claimA.confidence}})
- Claim B: {{claimB.text}} ({{claimB.claim_type}}, confidence: {{claimB.confidence}})
- Contradiction rationale: {{rationale}}

{{/each}}

## Related Threads

{{#each relatedThreads}}
- {{title}} ({{status}}): {{summary}}
{{/each}}

## Instructions

1. Analyze contradictions in the context of the current principle.
2. If a principle change is warranted:
   - Emit a "proposal" event with:
     - diff: unified diff format showing old → new text
     - why_now: why this change is needed now
     - risk: what could go wrong
     - mitigation: how to reduce that risk
     - affected_ids: which entities would be impacted
     - rollback_instruction: how to revert if needed
3. If no change is needed, emit empty emit_events with step_logs explaining why.
4. Be conservative. Only propose changes with strong evidence.

{{> output-format}}
```

### 7.7 projection_update (prompts/projection-update.hbs)

```handlebars
{{> policy-header}}
{{> sync-state}}

---

# TASK: Update Projections

Generate Obsidian-compatible Markdown for the given entity.

## Target

- Type: {{target.type}}
- ID: {{target.id}}

{{#if target.thread}}
## Thread: {{target.thread.title}}

Summary: {{target.thread.summary}}

### Thoughts
{{#each thoughts}}
- [{{created_at}}] {{content}}
{{/each}}
{{/if}}

{{#if target.project}}
## Project: {{target.project.name}}

{{target.project.description}}
{{/if}}

## Claims

{{#each claims}}
- [{{claim_type}}] {{text}} (confidence: {{confidence}})
{{/each}}

## Links

{{#each links}}
- {{from_id}} —[{{relation}}]—> {{to_id}}: {{rationale}}
{{/each}}

{{#if decisions}}
## Decisions

{{#each decisions}}
- {{statement}} — {{rationale}} ({{status}})
{{/each}}
{{/if}}

## Active Principle

{{principle.text}}

## Instructions

1. Generate well-structured Markdown suitable for Obsidian.
2. Include wiki-style links [[EntityName]] where appropriate.
3. This task does NOT emit events. Return empty emit_events.
4. Put the generated Markdown content in step_logs[0].new_info.

{{> output-format}}
```

### 7.8 apply_corrections (prompts/apply-corrections.hbs)

```handlebars
{{> policy-header}}
{{> sync-state}}

---

# TASK: Apply Corrections

A correction has been made to an entity. Propagate the changes to affected entities.

## Corrected Entity

- ID: {{target.id}}
- Type: {{target.type}}
- Updated fields: {{#each corrections}}{{field}}: {{value}}{{#unless @last}}, {{/unless}}{{/each}}

{{#if threadRecent.length}}
## Recent Thread Context

{{#each threadRecent}}
### {{created_at}}
{{content}}

{{/each}}
{{/if}}

## Related Links

{{#each relatedLinks}}
- {{relation}}: {{from_id}} → {{to_id}} (strength: {{strength}})
  Rationale: {{rationale}}
{{/each}}

{{#if relatedSummary}}
## Current Summary (may need update)

{{relatedSummary}}
{{/if}}

{{#if principle}}
## Active Principle

{{principle.text}}
{{/if}}

## Instructions

1. Analyze how the correction affects related entities.
2. For each affected entity, emit appropriate events:
   - "extract": if claims need updating
   - "link": if link strengths need adjusting
   - "summarize": if summaries need updating
3. Be precise about what changed and why.
4. Do NOT make changes unrelated to the correction.

{{> output-format}}
```

---

## 8. Handlebars ヘルパー関数

```typescript
// テンプレート内で使用するカスタムヘルパー
Handlebars.registerHelper("add", (a: number, b: number) => a + b);

Handlebars.registerHelper("truncate", (str: string, len: number) => {
  if (str.length <= len) return str;
  return str.substring(0, len) + "...";
});

Handlebars.registerHelper("json", (obj: unknown) => {
  return new Handlebars.SafeString(JSON.stringify(obj, null, 2));
});
```

---

## 9. コンテキストサイズ見積もり

| 層 | 概算トークン数 | 説明 |
|---|---|---|
| Layer 0 | ~300 | ポリシーヘッダ固定長 |
| Layer 1 | ~200-500 | SyncState サイズ依存 |
| Layer 2 | ~500-3000 | ジョブ種別・エンティティ数依存 |
| 出力形式 | ~200 | 固定長 |
| **合計** | **~1200-4000** | |

**制約**: Claude Code のコンテキストウィンドウ内に余裕を持って収まる。
research_digest は Layer 3 (ツール使用) で追加コンテキストを取得するため、L2 は軽量に保つ。
