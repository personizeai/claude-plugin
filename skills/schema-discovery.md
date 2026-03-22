# Schema Discovery

Before memorizing, generating, or mapping data, discover the schema so you work with the right collections, properties, and entity types.

## When This Skill Fires

- Before any batch memorization or CSV/JSON import
- When user mentions collections, properties, schemas, or data structure
- When you need to suggest which property to store data in
- When mapping CSV columns to Personize properties
- First time in a session when memorization will happen

## How to Discover Schema

### Via CLI (preferred — shows full schema):

```bash
personize collections list --format json
```

Returns all collections with all property definitions: names, types, descriptions, update modes.

For a specific collection:
```bash
personize collections get <collection_id> --format json
```

### Via MCP (partial — requires an existing record):

```
Tool: memory_get_properties
Parameters:
  email: "{known entity email}"
  type: "Contact"
  includeDescriptions: true
```

Returns properties for that record with descriptions and types. Limited: only shows populated properties for that specific record.

### When to use which:

| Situation | Method | Why |
|-----------|--------|-----|
| First-time setup, full schema needed | CLI: `personize collections list` | Shows ALL collections and ALL properties |
| Mapping CSV columns to properties | CLI: `personize collections get <id>` | Need full property list with types and descriptions |
| Quick check on one entity's properties | MCP: `memory_get_properties` | Fast, no shell needed |
| Creating new properties | CLI: `personize collections add-property` | MCP can't create properties |

## Using Schema During Memorization

Once you know the schema, use it to guide extraction:

### 1. Scope to the right collection

Pass `collectionIds` when calling `memory_store_pro` to target extraction:

```
Tool: memory_store_pro
Parameters:
  content: "Sarah mentioned $50k budget and Q2 timeline..."
  email: "sarah@meridian.com"
  collectionIds: ["col_sales"]    ← Scoped to Sales collection
```

### 2. Hint at target properties

Prepend extraction hints based on known schema properties:

```
content: "Also extract Budget, Timeline, and Compliance Requirements.\n\nSarah mentioned $50k budget and Q2 timeline..."
```

### 3. Map source fields to collection properties for batch memorization

This is the critical step for batch imports. Each source field (CSV column, JSON key) maps to a specific collection property, with `extractMemories` controlling whether AI processes that field.

**The mapping pattern:**

```
Source field (CSV/JSON)  →  Collection property  →  extractMemories?
─────────────────────────────────────────────────────────────────────
email                    →  (identifier)          →  N/A
company_name             →  Company (Standard)    →  false (direct value)
deal_stage               →  Deal Stage (Sales)    →  false (structured)
annual_revenue           →  ARR (Sales)           →  false (number)
notes                    →  Notes (Sales)         →  TRUE  (rich text → AI extracts)
call_transcript          →  (free-form memory)    →  TRUE  (AI extracts insights)
pain_points              →  Pain Points (Sales)   →  TRUE  (free text → AI extracts)
lifecycle_stage          →  Lifecycle Stage (Std)  →  false (options value)
```

**When to use extractMemories: true:**
- Free-form text: notes, descriptions, call transcripts, feedback, comments
- Content where meaning needs to be extracted: "John mentioned budget concerns and a Q2 timeline"
- The AI reads the text and populates structured properties from it

**When to use extractMemories: false:**
- Structured values: email, name, stage, score, date, boolean
- Values that should be stored exactly as provided: "SQL", 50000, "2026-06-30"
- No AI processing needed — direct property assignment

**Building the mapping requires schema discovery.** You need to know:
- Which collections exist (Standard, Sales, CS, custom)
- Which properties are in each collection (name, type, description)
- What the property type expects (text, number, options, array, date)

Then match each source field to the right collection + property + extractMemories flag.

**Always show the mapping to the user before executing.** Highlight:
- Fields that auto-match existing properties
- Fields with no match (suggest creating a property or skipping)
- Fields marked for AI extraction vs direct assignment
- Fields that will be skipped (internal IDs, timestamps, etc.)

### 4. Create missing properties when needed

If the data has fields that don't match existing properties:

```bash
personize collections add-property <collection_id> \
  --name "Budget" \
  --type number \
  --description "Estimated deal size in USD"
```

## Schema Cache

Schema rarely changes within a session. After the first discovery, cache the result and reuse it. Only re-discover if the user creates new collections or properties.

## The Workspace Collection

One of the collections returned by `personize collections list` is the Workspace collection. This is the schema that powers the entire workspace coordination pattern — tasks, notes, issues, context, updates, and any custom properties the user has added.

**Always check for it.** If the Workspace collection exists, the Workspace Coordination skill can contribute structured entries. If it doesn't exist, suggest creating one:

```bash
personize collections create \
  --name "Workspace" \
  --properties-file ./workspace-schema.json
```

The workspace schema is customizable. Users might have:
- Renamed properties to match their domain language
- Added custom properties (Decisions, Messages Sent, Monitors)
- Changed entry schemas within properties

Discover first, then adapt.

## Schema Evaluation (SDK/API)

Test whether your schema captures the right information from real-world text:

```typescript
const evaluation = await client.evaluate.memorizationAccuracy({
  collectionId: "col_sales",
  input: "Sarah mentioned a $50k budget and Q2 timeline. She's evaluating three vendors for SOC2 compliance...",
  skipStorage: true,              // Don't write results — just test
  includeFreeformMemories: true,  // Include open-set memories in the analysis
});
```

This runs three phases: extraction → analysis → schema optimization suggestions. Use it to:
- Verify a collection's properties capture what you expect from sample content
- Identify missing properties that should be added
- Tune property descriptions for better extraction accuracy

Run after creating a new collection or before a large batch import.
