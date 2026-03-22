# Batch Pipeline

Governs batch operations that process multiple entities. Batch operations use the CLI or SDK — never loop via MCP.

## When This Skill Fires

- User asks to process a folder of files, a CSV, or a dataset
- User asks to batch-generate content for multiple contacts
- User asks to find/filter entities by criteria
- User asks to write emails to a group ("all webinar leads", "stale contacts")
- Any task involving more than one entity

## The Rule: MCP = Single Entity, CLI = Batch

**Never loop MCP tools for batch work.** The CLI exists for this.

| Operation | MCP tool | CLI command |
|-----------|----------|-------------|
| Memorize one entity | `memory_store_pro` | `personize memory memorize` |
| Batch memorize CSV/JSON | ✗ | `personize memory batch --file ./data.csv` |
| Recall one entity | `memory_recall_pro` / `memory_digest` | `personize memory digest --email ...` |
| Search/filter entities | ✗ | `personize filter --property "Tags" --contains "webinar"` |
| Find similar records | `memory_find_similar` | `personize memory similar --email ...` |
| Segment audience | `memory_segment` | `personize memory segment --text "..."` |
| Generate for one entity | Claude + MCP context | `personize prompt --instruction "..."` |
| Generate for many entities | ✗ | `personize filter ... \| personize prompt ...` |
| Assemble context | `ai_smart_guidelines` + `memory_digest` | `personize context --email ...` |

## Prerequisite: CLI Must Be Installed

Check if the CLI is available:

```bash
personize --version
```

If not installed, tell the user:
```bash
npm install -g @personize/cli
export PERSONIZE_API_KEY=sk_live_YOUR_KEY
personize doctor
```

## Batch Memorization

### Structured data (CSV/JSON):

```bash
# Discover schema first — you need collection names + property definitions
personize collections list --format json
```

The CLI (`@personize/cli@0.2.3`) supports three batch import patterns:

#### Pattern 1: Auto-detect (simplest)

```bash
personize memory batch \
  --source "HubSpot Export" \
  --file ./contacts.csv \
  --entity-type contact \
  --dry-run              # Preview auto-detected mapping before executing
```

The CLI auto-matches CSV column names to Personize property names. Works well when columns closely match properties (e.g., `email`, `Company`, `Deal Stage`). Always `--dry-run` first.

#### Pattern 2: Inline control (common)

```bash
personize memory batch \
  --source "HubSpot Export" \
  --file ./contacts.csv \
  --entity-type contact \
  --email-field "email_address" \
  --collection-name "Sales" \
  --extract-from "notes,call_summary" \
  --dry-run
```

Inline flags give you control without a mapping file:

| Flag | What it does |
|------|-------------|
| `--email-field <col>` | Which CSV column has the email (if not `email`) |
| `--website-field <col>` | Which CSV column has the website URL |
| `--phone-field <col>` | Which CSV column has phone numbers |
| `--device-id-field <col>` | Which CSV column has device IDs |
| `--custom-key-field <col>` | Which CSV column has custom CRM key values |
| `--collection-name <name>` | Target collection for all properties |
| `--extract-from <cols>` | Comma-separated columns where AI extraction should run (`extractMemories: true`) |

#### Pattern 3: Full mapping file (maximum control)

```bash
personize memory batch \
  --source "HubSpot Export" \
  --file ./contacts.csv \
  --entity-type contact \
  --mapping-file ./mapping.json \
  --dry-run
```

The mapping file gives per-field control over source columns, target collections, and AI extraction:

```json
{
  "entityType": "Contact",
  "email": "email_address",
  "properties": {
    "company":    { "sourceField": "company_name", "collectionName": "Standard", "extractMemories": false },
    "deal_stage": { "sourceField": "deal_stage",   "collectionName": "Sales",    "extractMemories": false },
    "arr":        { "sourceField": "deal_value",    "collectionName": "Sales",    "extractMemories": false },
    "notes":      { "sourceField": "call_notes",    "collectionName": "Sales",    "extractMemories": true }
  }
}
```

#### The key decision: `extractMemories` per field

- **extractMemories: false** → structured values (name, stage, score, date) stored directly as-is
- **extractMemories: true** → rich text (notes, transcripts, feedback) processed by AI to extract structured properties

#### Which pattern to use

| Scenario | Pattern |
|----------|---------|
| Column names match properties, quick import | Auto-detect |
| Need to specify the email column or target collection | Inline control |
| Need per-field AI extraction, columns don't match properties | Mapping file |
| Complex transforms (combine fields, derive values) | SDK `memorizeBatch()` |

#### SDK (programmatic mapping)

For custom pipelines in Claude Code:

```typescript
await client.memory.memorizeBatch({
  source: 'HubSpot Export',
  mapping: {
    entityType: 'Contact',
    email: 'email_address',
    properties: {
      company:    { sourceField: 'company_name', collectionName: 'Standard', extractMemories: false },
      deal_stage: { sourceField: 'deal_stage',   collectionName: 'Sales',    extractMemories: false },
      arr:        { sourceField: 'deal_value',   collectionName: 'Sales',    extractMemories: false },
      notes:      { sourceField: 'call_notes',   collectionName: 'Sales',    extractMemories: true },
    },
  },
  rows: parsedCSVData,
});
```

### Unstructured data (folder of files):

For meeting notes, transcripts, and docs — the CLI's `memory memorize` handles one at a time. Write a shell loop:

```bash
for f in ./call-notes/*.md; do
  email=$(grep -oP '[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+' "$f" | head -1)
  if [ -n "$email" ]; then
    personize memory memorize \
      --content "$(cat "$f")" \
      --email "$email" \
      --tier pro \
      --tags "source:gong,call-notes" \
      -q
  fi
done
```

Or recommend the SDK for programmatic entity extraction from unstructured text.

## Search & Filter

Three search modes — use the right one for the job.

### 1. Deterministic filter (CLI — exact property match, no LLM):

```bash
# Exact match
personize filter --property "Lifecycle Stage" --eq "SQL" --format json

# Contains
personize filter --property "Tags" --contains "webinar-march-2026" --format json

# Numeric comparison
personize filter --property "Score" --gt 80

# Count only
personize filter --property "Lifecycle Stage" --eq "SQL" --count

# Export emails only (pipe-friendly)
personize filter --property "Tags" --contains "webinar" --fields "email" --format json

# Multi-condition from file (OR logic)
personize filter --conditions-file ./filter.json --logic OR
```

**Operators:** `--eq`, `--neq`, `--gt`, `--gte`, `--lt`, `--lte`, `--contains`, `--exists`, `--is-empty`

### 2. Structured search (API/SDK — conditions with collection scoping):

The search endpoint supports structured `groups` with `conditions` for precise queries:

```typescript
const results = await client.memory.search({
  groups: [{
    conditions: [
      { property: "Lifecycle Stage", operator: "equals", value: "SQL" },
      { property: "Score", operator: "gte", value: 80 },
    ]
  }],
  collectionIds: ["col_sales"],   // Scope to specific collections
  returnRecords: true,           // Include property values in results
  includeMemories: true,          // Include memories in results
});
```

**Condition operators:** `equals`, `contains`, `gt`, `gte`, `lt`, `lte`, `exists`, `is-empty`

Each condition takes: `property` (name), `operator`, `value`, and optional `collectionId` to filter within a specific collection.

### 3. Natural language search (API/SDK — semantic query):

```typescript
const results = await client.memory.search({
  query: "enterprise prospects evaluating SOC2 compliance",
  returnRecords: true,
  includeMemories: true,
});
```

### Combined: NL query + structured conditions

The two modes can be combined — natural language for intent, structured conditions for precision:

```typescript
const results = await client.memory.search({
  query: "prospects with budget concerns",
  groups: [{
    conditions: [
      { property: "Deal Stage", operator: "equals", value: "Technical Evaluation" },
      { property: "ARR", operator: "gte", value: 50000 },
    ]
  }],
  returnRecords: true,
  includeMemories: true,
});
```

### When to use which

| Need | Method | Why |
|------|--------|-----|
| Exact property match, CLI pipeline | `personize filter` | Fastest, no LLM, pipe-friendly |
| Precise multi-condition query with collection scoping | Structured `groups` + `conditions` | Deterministic, supports all operators |
| Semantic/fuzzy entity discovery | NL `query` | Finds entities by meaning, not exact values |
| "Smart filter" — intent + constraints | Combined `query` + `groups` | Best of both: semantic relevance with hard filters |

## Similar Records

Find records similar to a seed entity. Uses multi-vector search across structured properties AND unstructured memories. Returns ranked results with match breakdowns.

### Via MCP (interactive):
```
Tool: memory_find_similar
Parameters:
  seed_email: "sarah@meridian.com"     (or seed_record_id, seed_website_url)
  dimensions: "hybrid"                  (default — both properties and memories)
  top_k: 10
```

### Via CLI:
```bash
personize memory similar --email sarah@meridian.com
personize memory similar --email sarah@meridian.com --dimensions properties --top-k 10
personize memory similar --record-id rec_123 --min-score 0.5 --ranking-mode weighted
personize memory similar --email sarah@meridian.com --return-all-ids    # batch mode: flat list up to 2000
```

### Via SDK:
```typescript
const results = await client.memory.similar({
  seed: { email: "sarah@meridian.com" },
  topK: 20,
  dimensions: "hybrid",
  candidatePool: { type: "contact", collectionIds: ["col_sales"] },
});

// Each result includes match breakdown
for (const r of results.data.results) {
  console.log(`${r.recordId}: ${r.score} (${r.tier})`);
  console.log(`  Properties: ${r.matchBreakdown.propertiesScore}`);
  console.log(`  Memories: ${r.matchBreakdown.memoriesScore}`);
}
```

**Key parameters:**

| Param | Default | Description |
|-------|---------|-------------|
| `seed` | required | `{ email?, recordId?, websiteUrl?, customKeyName?, customKeyValue? }` |
| `topK` | 25 | Results per page (max 500) |
| `dimensions` | `"hybrid"` | `hybrid` (both), `properties` (structured only), `memories` (unstructured only) |
| `minScore` | 0.3 | Similarity threshold |
| `rankingMode` | `"balanced"` | `balanced` (+0.08 bonus when matching on both dimensions) or `weighted` |
| `candidatePool` | all | `{ recordIds?, type?, collectionIds? }` to narrow scope |
| `returnAllIds` | false | Batch mode: flat list up to 2000 records, no breakdowns — designed for piping into bulk operations |

**Tier thresholds:** `very_similar` (≥0.75), `similar` (≥0.50), `somewhat_similar` (≥0.30)

## Audience Segmentation

Bucket all records into similarity tiers relative to a seed record or free text. Use for list building, prioritization, and targeted campaigns.

### Via MCP:
```
Tool: memory_segment
Parameters:
  seed_text: "Enterprise SaaS CTO interested in AI"     (or seed_email for record-based seed)
  max_per_tier: 20
  dimensions: "hybrid"
```

### Via CLI:
```bash
personize memory segment --email sarah@meridian.com
personize memory segment --text "Enterprise SaaS CTO interested in AI"
personize memory segment --text "Enterprise SaaS CTO" --max-per-tier 20
personize memory segment --email sarah@meridian.com --return-tier very_similar
```

### Via SDK:
```typescript
const segments = await client.memory.segment({
  seed: { text: "VP Operations at mid-market healthcare companies" },
  maxPerTier: 50,
  dimensions: "properties",
});

// Tiers with counts and recordIds
console.log(`Very similar: ${segments.data.tiers.very_similar.count} records`);
console.log(`Similar: ${segments.data.tiers.similar.count} records`);
console.log(`Total: ${segments.data.totalRecords} records`);
```

**Text-based seeds** — segment supports `{ text: "..." }` to find records similar to a description, not just an existing record. Powerful for ICP-based segmentation without a seed entity.

## NL Property Query

Semantic search on a single property across all records — the middle ground between deterministic filter and full recall:

```bash
personize memory query-properties --property "Notes" --query "budget concerns" --type Contact
```

```typescript
const results = await client.memory.queryProperties({
  propertyName: "Pain Points",
  query: "concerns about data security and compliance",
  type: "Contact",
});
```

Use when deterministic operators are too rigid and you need fuzzy matching on a specific field.

## Batch Generation

### The full pipeline: search → context → generate → memorize

```bash
# Step 1: Find the entities
personize filter --property "Tags" --contains "webinar-march" --format json > leads.json

# Step 2: For each entity, generate governed content
# Using the responses API with memory + guidelines:
personize responses \
  --steps "Write a personalized webinar follow-up email" \
  --with-memory \
  --with-guidelines outbound,email \
  --format json
```

### For per-entity generation at scale, recommend the SDK:

```typescript
import { Personize } from '@personize/sdk';
const client = new Personize({ secretKey: process.env.PERSONIZE_API_KEY! });

// Search
const leads = await client.memory.filterByProperty({
  conditions: [{ propertyName: "Tags", operator: "contains", value: "webinar" }],
});

// Generate per entity with structured outputs + auto-memorize
for (const record of leads.data?.records || []) {
  const result = await client.responses.create({
    tier: 'pro',
    steps: [
      { prompt: "Analyze {{contact_email}} and write a follow-up email" },
    ],
    inputs: { contact_email: record.email },
    personize: {
      governance: { mode: 'fast' },
      memory: { record_id: record.recordId, recall: true },
      outputs: [
        { key: 'email_subject', type: 'string' },
        { key: 'email_body', type: 'string' },
      ],
      memorize: {
        record_id: record.recordId,
        collection: 'Workspace',
      },
    },
  });

  // Structured outputs extracted server-side
  const { email_subject, email_body } = result.outputs;
  writeFileSync(`./drafts/${record.email.replace('@','_')}.md`, `# ${email_subject}\n\n${email_body}`);
}
```

**Key SDK features used above:**
- `inputs` — template variables injected into step prompts via `{{variable}}` syntax
- `personize.outputs` — named structured outputs extracted server-side (no parsing needed)
- `personize.memorize` — auto-stores outputs back to the record after completion (feedback loop in one call)
- `personize.memory.recall: true` — automatically recalls entity context before generation
- `personize.governance.mode` — controls governance retrieval speed

## Summary Report

After every batch run, report:
- Total processed / success / failed
- Key errors (grouped by type)
- Output location (files saved, records updated)
