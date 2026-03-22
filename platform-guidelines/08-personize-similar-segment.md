# personize-similar-segment

**Description:** How to find similar records and segment audiences using memory_find_similar and memory_segment — dimensions (hybrid, properties, memories), tier thresholds, text-based seeds for ICP segmentation, match breakdowns, batch mode, and practical use cases like lookalike prospecting, context transfer, and lead prioritization. Use when finding lookalikes, segmenting audiences, or building targeted lists.

**Tags:** `personize:skill`, `personize:skill:similar`, `personize:skill:segment`

---

How to find similar records and segment audiences using Personize's multi-vector similarity tools. Apply when the user wants to find lookalike prospects, segment a pipeline by ICP fit, discover related accounts, transfer context from won deals to new leads, or build targeted outreach lists.

## memory_find_similar — Lookalike Discovery

Find records similar to a seed entity across structured properties AND unstructured memories.

```
memory_find_similar({
  seed_email: "sarah@meridian.com",
  dimensions: "hybrid",
  top_k: 10,
  min_score: 0.3
})
```

**Dimensions** control what drives similarity:
- `hybrid` (default) — both properties and memories. Balanced ranking gives +0.08 bonus when matching on both.
- `properties` — structured fields only (industry, role, company size, deal stage).
- `memories` — unstructured observations only (pain points, conversations, behaviors).

**SHOULD** use `dimensions: "properties"` for ICP-based matching — because structured fields are more deterministic.
**SHOULD** use `dimensions: "memories"` for behavioral matching — because unstructured observations capture nuance that properties miss.

Each result includes `matchBreakdown` with `propertiesScore`, `memoriesScore`, matched property names, and matched memory snippets.

**Batch mode** (`return_all_ids: true`): flat list of up to 2,000 recordIds with scores — designed for piping into bulk operations. No breakdowns. **SHOULD** use batch mode when results feed into a pipeline — because breakdowns consume tokens unnecessarily in automated workflows.

## memory_segment — Audience Bucketing

Bucket all records into similarity tiers relative to a seed. **MUST** present tier counts before listing individual records — because the user needs the big picture before the details.

```
memory_segment({
  seed_text: "Enterprise SaaS CTO interested in AI and compliance",
  dimensions: "properties",
  max_per_tier: 20
})
```

### Tiers

| Tier | Score | Meaning |
|------|-------|---------|
| `very_similar` | ≥ 0.75 | Strong match — same ICP profile |
| `similar` | ≥ 0.50 | Good match — shared characteristics |
| `somewhat_similar` | ≥ 0.30 | Weak match — some overlap |

### Text-Based Seeds

The most powerful pattern. Describe your ideal customer without needing a seed record:

```
memory_segment({ seed_text: "Mid-market B2B SaaS, VP Sales or RevOps, active outbound motion, 100-500 employees" })
```

**SHOULD** use text-based seeds for ICP-based segmentation — because it doesn't require an existing "perfect" record as a template.

**MAY** use `return_tier: "very_similar"` to fetch only the top tier — because often only the best matches are actionable.

## Use Cases

| Scenario | Tool | Seed | Dimensions |
|----------|------|------|-----------|
| "Find 10 companies like our best customer" | `memory_find_similar` | seed_email of best customer | `hybrid` |
| "Tier our pipeline by ICP fit" | `memory_segment` | seed_text describing ICP | `properties` |
| "Find past deals similar to this new lead" | `memory_find_similar` | seed_email of new lead | `memories` |
| "Which leads are most like our won deals?" | `memory_segment` | seed_email of a won deal | `hybrid` |
| "Build a list of CTOs in healthcare SaaS" | `memory_segment` | seed_text: "CTO healthcare SaaS" | `properties` |

## Presenting Results

GOOD: "Found 8 records similar to Sarah Chen. Top 3: Jane at HealthTechCo (0.87 — matched on industry + compliance concerns), Mike at MedicalAI (0.63 — similar role + usage patterns)..."

BAD: "Here are the similar records: [dumps raw JSON]"
