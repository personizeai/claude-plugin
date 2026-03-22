# Personize Plugin — Project Instructions

Three integration tiers. Use the right one for the job.

## Tier 1: MCP — Interactive, Single-Entity (16 tools)

| Tool | Purpose |
|------|---------|
| `memory_store_pro` | Store memories with AI extraction |
| `memory_recall_pro` | RAG retrieval with reflection + answer synthesis |
| `memory_digest` | Compiled context bundle (properties + memories + workspace) |
| `memory_search` | Filter records by property conditions (returns lightweight results) |
| `memory_get_properties` | Structured property values with schema descriptions |
| `memory_update_property` | Update properties (set/push/remove/patch) |
| `memory_find_similar` | Find records similar to a seed entity |
| `memory_segment` | Bucket all records into similarity tiers |
| `ai_smart_guidelines` | Fetch relevant governance for a task |
| `guideline_list/read/create/update/delete` | Manage guidelines |
| `list_organizations` / `select_organization` | Org management (OAuth) |

### ai_smart_guidelines — Critical Details
- `tags` **BOOST**, they don't filter. Guidelines without matching tags still appear.
- `excludeTags` truly excludes.
- `guidelineNames` / `guidelineIds` force-include specific guidelines (bypass scoring).
- `max_content_tokens` defaults to 8000. Use 3000-5000 for focused tasks.
- `mode: "fast"` (~850ms, no LLM) vs `"deep"` (~2-5s, LLM routing) vs `"auto"`.
- Session dedup: already-delivered guidelines are auto-skipped in multi-turn.
- Section-level delivery: fast path matches keywords against H2 headers. Good headers = targeted delivery.
- Response includes `<HARD_CONSTRAINT>`, `<BEST_PRACTICE>`, `<REFERENCE>` tags auto-applied at save time.
- `budgetMetadata.demotedGuidelines` shows what was cut (with description + section headers).

### memory_recall_pro — Critical Details
- `mode: "deep"` synthesizes an **answer** in `data.answer`, not just results.
- `include_property_values: true` returns structured properties alongside memories.
- `groupByRecord: true` groups results by record, returning `recordGroups` with top scores and match counts.
- Scopes by: email, recordId, websiteUrl, phoneNumber, postalCode, deviceId, contentId, customKeyName/customKeyValue.
- `about: "self"` stores/recalls about the *current user* (preferences, tasks, deployments). No identifier needed.
- `about: "org"` stores/recalls organization-wide state (shared deployments, team decisions, collective learnings). Visible to all users in the org.
- `about: "team:sales"` stores/recalls team-specific state. Replace `sales` with any team name.

### memory_find_similar / memory_segment — Critical Details
- `memory_find_similar(seed_email="...")` finds records similar to a seed entity. Returns ranked results with match breakdowns.
- `memory_segment(seed_text="...")` buckets all records into similarity tiers. Supports free-text seeds.
- `dimensions`: `hybrid` (default, both), `properties` (structured only), `memories` (unstructured only).
- Tiers: `very_similar` (≥0.75), `similar` (≥0.50), `somewhat_similar` (≥0.30).

### memory_store_pro — Critical Details
- `enhanced: true` enables richer AI extraction (default is false — basic extraction only).
- `speaker` identifies who said the content (e.g., "customer", "agent") — important for transcripts.
- `timestamp` (ISO 8601) anchors content temporally for recency-aware recall.
- `tier` options: `basic`, `pro` (default), `pro_fast`, `ultra`.
- `about: "self"` stores about the current user. `about: "org"` stores org-wide state. `about: "team:{name}"` stores team state.

## Tier 2: CLI (`@personize/cli`) — Batch, Schema, Search, Generation

| Command | What MCP can't do |
|---------|-------------------|
| `personize collections list` | Schema discovery |
| `personize collections get <id>` | Full collection with properties |
| `personize memory batch --file ./data.csv` | Batch memorize with field mapping + extractMemories |
| `personize filter --property X --eq Y` | Deterministic entity filter |
| `personize memory search --filter "..."` | Search with conditions |
| `personize memory similar --email ...` | Find lookalike records |
| `personize memory segment --text "..."` | Audience segmentation by similarity tiers |
| `personize prompt --instruction "..."` | Multi-step generation |
| `personize responses --with-memory --with-guidelines` | Responses API |
| `personize context --email ...` | Full context assembly (debugging) |
| `personize agents run <id>` | Agent execution |
| `personize guidelines learn "..."` | Governance learning loop |

## Tier 3: SDK (`@personize/sdk`) — Custom Code, Product Integration

Use when: building product features, custom pipelines, embedding Personize in your codebase.

Key SDK-only capabilities (not available via MCP or CLI):
- `client.responses.create()` — multi-step generation with structured outputs, auto-memorize, and client-executed tools
- `client.chat.completions.create()` — OpenAI-compatible endpoint with Personize governance + memory
- `client.memory.queryProperties()` — NL search on a single property across records
- `client.evaluate.memorizationAccuracy()` — test schema extraction quality

Note: `similar()` and `segment()` are available via both MCP (`memory_find_similar`, `memory_segment`) and SDK.

## The Rule

- One entity, conversational → **MCP tools**
- Batch, search, schema, generation → **CLI**
- Custom product code → **SDK**
- **Never loop MCP tools for batch work**

## Architecture: Four-Layer Pattern

```
Layer 1: GOVERNANCE    → ai_smart_guidelines (MCP) or personize guidelines fetch (CLI)
Layer 2: MEMORY        → memory_digest (MCP) or personize context (CLI)
Layer 3: GENERATION    → Claude writes (MCP) or personize prompt/responses (CLI)
Layer 4: FEEDBACK LOOP → memory_store_pro (MCP) or personize memory memorize (CLI)
```

## Benchmark Performance

Personize achieves 74.8% on LoCoMo (vs Mem0: 64-67%, Zep: 42-66%). Exceeds human-level on open-ended inference (83.6% vs 75.4%). 92% governance routing precision. Zero cross-entity leakage. See RESEARCH.md for full results.

## Key Files
- `/skills/` — 8 skills (including Responses API for SDK/API generation)
- `/commands/` — 12 commands
- `/GETTING_STARTED.md` — 6-level progressive onboarding
- `/RESEARCH.md` — Benchmark results and architecture validation
- `/README.md` — Quick reference

## Install Everything
```bash
npm install -g @personize/cli
npm install @personize/sdk
npx skills add personizeai/personize-skills
export PERSONIZE_API_KEY=sk_live_YOUR_KEY
personize doctor
```
