# Recall & Context Assembly

Pull entity knowledge proactively when a person, company, or account is mentioned.

## memory_digest — full compiled context

Best for: getting the complete picture before any task.

```
memory_digest({
  email: "sarah@meridian.com",
  type: "Contact",
  token_budget: 2000,
  include_properties: true,
  include_memories: true
})
```

**Token budget guide:**
- 500 — quick lookup (name, role, company)
- 1500 — standard (+ deal stage, recent activity)
- 2500 — deep (+ full history, workspace state)
- 4000 — maximum (everything available)

Returns compiled narrative including workspace properties: context summary, open tasks, notes, issues.

## memory_recall_pro — semantic search

Best for: specific questions, topic-focused depth, cross-entity research.

```
memory_recall_pro({
  query: "pricing concerns and budget authority",
  email: "sarah@meridian.com",
  mode: "fast",
  limit: 10,
  include_property_values: true
})
```

### Modes

| Mode | Latency | Credits | What you get |
|------|---------|---------|-------------|
| `fast` | ~500ms | 1 | Ranked memory list + optional properties |
| `deep` | ~10-20s | 2 | Ranked list + synthesized `answer` with `confidence` and `reasoning` |

### Deep mode answer shape

```
data.answer = {
  text: "Sarah has budget authority for up to $50k...",
  confidence: "high",      // high | medium | low
  reasoning: "Found 3 memories referencing budget...",
  sources_used: ["mem_1", "mem_2", "mem_3"]
}
```

### Advanced options

| Parameter | Default | Use case |
|-----------|---------|----------|
| `groupByRecord: true` | false | Cross-entity search. Returns `recordGroups` with top scores per record. |
| `prefer_recent: true` | false | Weight recent memories higher (recency decay). |
| `recency_half_life_days: 30` | 90 | Lower = more aggressive recency bias. |
| `collectionNames: ["Meeting Notes"]` | all | Scope to specific data sources. |
| `min_score: 0.4` | 0.3 (fast) | Minimum similarity threshold. |
| `min_results: 0` | 10 (fast) | Set to 0 for strict cutoff (no guaranteed minimum). |
| `filters: {...}` | — | Metadata filters: persons, entities, location, timestamp range. |

### Entity scoping

| Parameter | Use when |
|-----------|---------|
| `email` | Contact lookup (most common) |
| `websiteUrl` | Company lookup (website or domain) |
| `recordId` | Direct record reference |
| `phoneNumber` | Phone-based identity |
| `postalCode` | Location-based |
| `deviceId` | Device-based |
| `contentId` | Content-based |
| `customKeyName` + `customKeyValue` | Custom CRM key (e.g., hubspotId, studentNumber) |
| `about: "self"` | Current user's own preferences (no identifier needed) |
| *(none)* | Org-wide search across all records |

## Self-memory

Store and recall preferences about the current user — no identifier needed:

```
memory_store_pro({ content: "I prefer formal tone. My timezone is PST. I care about technical depth.", about: "self" })
memory_recall_pro({ query: "my preferences and working style", about: "self", mode: "deep" })
```

## memory_get_properties — structured data only

When you just need specific field values without the full narrative:

```
memory_get_properties({
  email: "sarah@meridian.com",
  type: "Contact",
  propertyNames: ["Lifecycle Stage", "Deal Stage", "ARR"],
  nonEmpty: true,
  includeDescriptions: true
})
```

## How to present context

```
**Sarah Chen** — VP Operations at Meridian Health
Evaluating since July 2025. SOC2 is the main blocker.

Workspace:
⚠️ Issue (high): Champion Jake going on parental leave in April
📋 Task (pending): Schedule QBR prep call — assigned to AE
📝 Note (product-agent): Usage dropped 40% since February

Recent: Follow-up email sent March 21 re: SOC2 timeline
Properties: Deal Stage: Technical Evaluation | Budget: ~$50k | Renewal: June 2026
```

Always present workspace state prominently when present — tasks, issues, and context are the collaboration signal.

## Recall strategy by task

| Task | Primary tool | Additional | Budget |
|------|-------------|-----------|--------|
| Quick lookup | `memory_digest` | — | 500 |
| Email draft | `memory_digest` + `ai_smart_guidelines` | `memory_recall_pro` (recent comms) | 2000 |
| Meeting prep | `memory_digest` | `memory_recall_pro` (topics, history) | 2500 |
| Account review | `memory_digest` | `memory_recall_pro` (usage, support) | 4000 |
| Complex question | `memory_recall_pro` mode:"deep" | — | N/A |
| Recent changes | `memory_recall_pro` + `prefer_recent` | — | N/A |
| Cross-entity | `memory_recall_pro` + `groupByRecord` | — | N/A |
