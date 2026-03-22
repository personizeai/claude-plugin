# /personize:similar

Find records similar to a seed entity — for lookalike prospecting, context transfer, and relationship mapping.

## Usage

```
/personize:similar sarah@meridian.com
/personize:similar sarah@meridian.com --dimensions properties
/personize:similar sarah@meridian.com --top-k 10 --min-score 0.5
```

## Arguments

`$ARGUMENTS` — An email address (or `--record-id`, `--website-url`). Optional flags for dimensions, count, and threshold.

## Behavior

### Via MCP (interactive):
```
Tool: memory_find_similar
Parameters:
  seed_email: "{entity email}"
  dimensions: "hybrid"
  top_k: 10
```

### Via CLI (when more results needed):
```bash
personize memory similar --email sarah@meridian.com --dimensions properties --top-k 20
```

### Present results:

```
Similar to Sarah Chen (sarah@meridian.com):

🟢 Very Similar (≥0.75):
  1. jane@healthtechco.com — 0.87 (properties: 0.91, memories: 0.82)
     Matched: industry=Healthcare SaaS, role=VP Operations

🟡 Similar (≥0.50):
  2. mike@medicalai.io — 0.63 (properties: 0.58, memories: 0.67)
     Matched: compliance concerns, SOC2 evaluation

3 records found across 2 tiers.
```

### Dimensions:
- `hybrid` (default) — both structured properties and unstructured memories
- `properties` — structured fields only (industry, role, company size)
- `memories` — unstructured observations only (pain points, conversations)

### For batch mode:
```bash
personize memory similar --email sarah@meridian.com --return-all-ids --format json
```

Returns flat list of up to 2,000 matching record IDs — designed for piping into bulk operations.
