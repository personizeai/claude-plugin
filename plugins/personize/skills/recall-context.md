# Recall Context

Pull entity knowledge from Personize proactively when a person, company, or account is mentioned. Don't wait to be asked.

## When This Skill Fires

- User mentions a person by name or email
- User mentions a company or account
- User asks "what do we know about..."
- Before any task where entity background would improve the output

## Primary Recall: memory_digest

For the full picture — properties, memories, workspace state, compiled summary:

```
Tool: memory_digest
Parameters:
  email: "{entity email}"        (or recordId, websiteUrl)
  type: "Contact"                (or "Company")
  token_budget: 2000             (500 quick / 1500 standard / 2500 deep / 4000 max)
  include_properties: true
  include_memories: true
```

The digest includes workspace contributions — context summary, open tasks, recent notes, active issues. Present workspace state prominently when present.

## Topic-Specific: memory_recall_pro

For questions about specific topics or when you need a synthesized answer:

```
Tool: memory_recall_pro
Parameters:
  query: "pricing concerns from last meeting"
  email: "{entity email}"
  mode: "fast"                   (1 credit, ~500ms, embedding-only)
       "deep"                   (2 credits, ~10-20s, reflection + answer synthesis)
  limit: 10
  include_property_values: true  (returns structured properties alongside memories)
  groupByRecord: true            (group results by record — returns recordGroups with top scores)
```

**`mode: "deep"` synthesizes an actual answer** — the response includes `data.answer` with:
- `text` — the synthesized narrative
- `confidence` — `high`, `medium`, or `low`
- `reasoning` — the AI's reasoning process
- `sources_used` — which memories were used

Use for complex questions where scattered facts need to be composed into a conclusion.

**`groupByRecord: true`** — groups results by record, returning `recordGroups` alongside flat results. Each group includes `recordId` and its matched results with scores. Use for cross-entity research (e.g., "decision makers at Acme"). CLI: `--group-by-record`.

### Collection Filtering

Scope recall to specific data sources:

```
Tool: memory_recall_pro
Parameters:
  query: "action items and follow-ups"
  email: "sarah@meridian.com"
  collectionNames: ["Meeting Notes", "Call Transcripts"]
  mode: "fast"
```

Also accepts `collectionIds` for ID-based filtering.

### Recency-Aware Recall

Surface recent changes over older facts:

```
Tool: memory_recall_pro
Parameters:
  query: "recent updates and changes"
  email: "sarah@meridian.com"
  prefer_recent: true
  recency_half_life_days: 30      (default: 90 — lower = more aggressive recency bias)
  mode: "fast"
```

### Org-Wide Search

Omit entity scoping to search across all records in the org:

```
Tool: memory_recall_pro
Parameters:
  query: "decision makers evaluating SOC2 compliance"
  groupByRecord: true
  mode: "fast"
```

**Scoping options** — `memory_recall_pro` can scope by many identifiers, or omit all for org-wide search:

| Parameter | Use when |
|-----------|---------|
| `email` | Contact lookup (most common) |
| `websiteUrl` | Company lookup |
| `recordId` | Direct record reference |
| `phoneNumber` | Phone-based identity |
| `postalCode` | Location-based lookup |
| `deviceId` | Device-based identity |
| `contentId` | Content-based identity |
| `customKeyName` + `customKeyValue` | Custom CRM key (e.g., HubSpot ID, studentNumber) |
| `about: "self"` | Current user's own preferences, tasks, deployments (no identifier needed) |
| `about: "org"` | Organization-wide state — shared deployments, team decisions, collective learnings |
| `about: "team:sales"` | Team-specific state — replace `sales` with any team name |
| *(none)* | Org-wide search across all records |

**Self and org memory examples:**
```
Tool: memory_recall_pro
Parameters:
  query: "What are my preferences and pending tasks?"
  about: "self"
  mode: "fast"
```

```
Tool: memory_recall_pro
Parameters:
  query: "Active deployments, open issues, recent team decisions"
  about: "org"
  mode: "fast"
```

### Additional Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `min_score` | 0.3 (fast) | Minimum cosine similarity threshold |
| `min_results` | 10 (fast) | Guarantee at least N results even below min_score. Set to 0 for strict cutoff. |
| `prefer_recent` | false | Apply exponential recency decay to scores |
| `recency_half_life_days` | 90 | Half-life in days (lower = more recency bias) |
| `filters` | — | Metadata filters: persons, entities, location, timestamp range |

## Structured Properties: memory_get_properties

When you need specific property values without full context:

```
Tool: memory_get_properties
Parameters:
  email: "{entity email}"
  type: "Contact"
  propertyNames: ["Lifecycle Stage", "Deal Stage", "ARR"]  (optional — omit for all)
  nonEmpty: true
  includeDescriptions: true
```

Returns each property's value, description, type, and `update` flag (true = replaceable, false = append-only).

## Full Context Assembly: CLI

```bash
personize context --email sarah@meridian.com --token-budget 2000
```

Shows EXACTLY what governance + memory context an AI would see, with token counts. Use for debugging and transparency.

## Presenting Context

### Entity with workspace state:
```
**Sarah Chen** — VP Operations at Meridian Health
Evaluating since July 2025. SOC2 is the main blocker.

Workspace:
⚠️ Issue (high): Champion Jake going on parental leave in April
📋 Task (pending): Schedule QBR prep call — assigned to AE
📝 Note (product-agent): Usage dropped 40% since February

Recent activity:
- Follow-up email sent March 21 re: SOC2 timeline
- Call with Jake on March 15 — restructuring mentioned

Properties: Deal Stage: Technical Evaluation | Budget: ~$50k | Renewal: June 2026
```

## Recall Strategies

| Task | Primary | Additional | Token Budget |
|------|---------|-----------|-------------|
| Quick lookup | memory_digest | — | 500 |
| Email draft | memory_digest + ai_smart_guidelines | memory_recall_pro (recent comms) | 2000 |
| Meeting prep | memory_digest | memory_recall_pro (topics, history) | 2500 |
| Account review | memory_digest | memory_recall_pro (usage, support) | 4000 |
| Complex question | memory_recall_pro mode:"deep" | — | N/A (answer synthesized) |
| Recent changes | memory_recall_pro + prefer_recent | — | N/A |
| Cross-entity research | memory_recall_pro + groupByRecord | — | N/A |
| Scoped recall (one source) | memory_recall_pro + collectionNames | — | N/A |
