# personize-recall

**Description:** How to retrieve entity context from Personize memory — choosing between memory_digest and memory_recall_pro, mode selection (fast vs deep), entity scoping options, advanced features (groupByRecord, prefer_recent, collectionNames), and recall strategies by task type. Use whenever looking up a contact, company, or account, or assembling context for any task.

**Tags:** `personize:skill`, `personize:skill:memory`, `personize:skill:recall`

---

How to retrieve entity context from Personize memory. Apply whenever a person, company, or account is mentioned, or whenever context is needed for a task. Choose the right tool and mode based on the task requirements.

## memory_digest — Full Compiled Context

Best for getting the complete picture. Returns properties, memories, and workspace state compiled into a narrative. Accepts any identity key — email, websiteUrl, recordId, customKeyName/customKeyValue, or `about: "self"/"org"`.

```
memory_digest({
  email: "sarah@meridian.com",
  type: "Contact",
  token_budget: 2000,
  include_properties: true,
  include_memories: true
})
```

Custom key example (for CRM-keyed records or self/org workspace):
```
memory_digest({
  customKeyName: "hubspotId",
  customKeyValue: "hs_12345",
  type: "Contact",
  token_budget: 2000
})
```

**Token budget guide:** 500 (quick lookup) → 1500 (standard) → 2500 (deep + workspace) → 4000 (maximum).

**MUST** present workspace state prominently when present — because open tasks, active issues, and context summaries are the collaboration signal that drives decisions.

## memory_recall_pro — Semantic Search

Best for specific questions, topic-focused depth, or cross-entity research.

```
memory_recall_pro({
  query: "pricing concerns and budget authority",
  email: "sarah@meridian.com",
  mode: "fast",
  limit: 10,
  include_property_values: true
})
```

### Mode Selection

| Mode | Latency | Credits | Use when |
|------|---------|---------|----------|
| `fast` | ~500ms | 1 | Real-time lookups, quick answers, batch processing |
| `deep` | ~10-20s | 2 | Complex questions, multi-hop reasoning, pre-meeting research |

**SHOULD** use `mode: "fast"` for interactive conversations — because 500ms feels instant while 10-20s feels slow.

**SHOULD** use `mode: "deep"` for research and preparation tasks — because the synthesized `answer` with `confidence` (high/medium/low) and `reasoning` saves the user from interpreting raw results.

## Advanced Recall Options

**`groupByRecord: true`** — groups results by record. Returns `recordGroups` with top scores per record. **SHOULD** use for cross-entity searches like "decision makers at Acme" — because ungrouped results interleave multiple entities.

**`prefer_recent: true`** with `recency_half_life_days: 30` — weights recent memories higher using exponential decay. **SHOULD** use when the user asks "what changed recently" or "latest updates" — because default scoring treats all memories equally regardless of age.

**`collectionNames: ["Meeting Notes", "Call Transcripts"]`** — scopes recall to specific data sources. **SHOULD** use when the user asks about a specific type of data — because it eliminates noise from irrelevant collections.

**Org-wide search** (no entity scoping) — omit all entity parameters to search across all records. **SHOULD** use for questions like "who is evaluating SOC2" or "which accounts have churn risk."

## Entity Scoping

| Parameter | Use when |
|-----------|---------|
| `email` | Contact lookup (most common) |
| `websiteUrl` | Company lookup |
| `recordId` | Direct record reference |
| `phoneNumber`, `postalCode`, `deviceId`, `contentId` | Alternative identity keys |
| `customKeyName` + `customKeyValue` | Custom CRM key (hubspotId, studentNumber) |
| `about: "self"` | Current user's preferences, tasks, deployments |
| `about: "org"` | Organization-wide state — shared deployments, decisions, learnings |
| `about: "team:sales"` | Team-specific state — replace `sales` with any team name |
| *(none)* | Org-wide search |

## Choosing the Right Tool

| Task | Primary | Additional |
|------|---------|-----------|
| Quick lookup | `memory_digest` (budget: 500) | — |
| Email draft | `memory_digest` (2000) + `ai_smart_guidelines` | `memory_recall_pro` for recent comms |
| Meeting prep | `memory_digest` (2500) | `memory_recall_pro` mode:"deep" for topics |
| Account review | `memory_digest` (4000) | `memory_recall_pro` for usage, support |
| Complex question | `memory_recall_pro` mode:"deep" | — |
| Recent changes | `memory_recall_pro` + `prefer_recent` | — |
| Cross-entity | `memory_recall_pro` + `groupByRecord` | — |

## Presenting Context

GOOD presentation (workspace-aware):
```
**Sarah Chen** — VP Operations at Meridian Health
⚠️ Issue: Champion leaving in April | 📋 Task: Schedule QBR (pending)
Deal Stage: Technical Evaluation | Budget: ~$50k
Recent: Follow-up email sent March 21
```

BAD presentation: "Here is the raw data from the system: [dumps JSON]"
