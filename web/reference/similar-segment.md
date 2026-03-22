# Similar Records & Audience Segmentation

Find records similar to a seed entity, or bucket all records into similarity tiers.

## memory_find_similar

Find lookalikes for prospecting, context transfer, relationship mapping.

```
memory_find_similar({
  seed_email: "sarah@meridian.com",
  dimensions: "hybrid",
  top_k: 10,
  min_score: 0.3
})
```

### Parameters

| Param | Default | Description |
|-------|---------|-------------|
| `seed_email` | — | Seed by email (or `seed_record_id`, `seed_website_url`, `seed_custom_key_name` + `seed_custom_key_value`) |
| `dimensions` | `"hybrid"` | `hybrid` (both), `properties` (structured), `memories` (unstructured) |
| `top_k` | 25 | Max results (up to 500) |
| `min_score` | 0.3 | Similarity threshold |
| `return_all_ids` | false | Batch mode: flat list up to 2,000 records |
| `type` | — | Entity type filter |

### Response

Each result includes `score`, `tier` (very_similar/similar/somewhat_similar), and `matchBreakdown` with:
- `propertiesScore` — structured field similarity
- `memoriesScore` — unstructured memory similarity
- `matchedProperties` — which properties matched
- `matchedMemorySnippets` — which memory fragments matched

Balanced ranking gives a +0.08 bonus when a record matches on BOTH properties and memories.

## memory_segment

Bucket all records into similarity tiers relative to a seed.

```
memory_segment({
  seed_text: "Enterprise SaaS CTO interested in AI and compliance",
  dimensions: "properties",
  max_per_tier: 20
})
```

### Text-based seeds

The most powerful pattern — describe your ICP without needing a seed record:

```
memory_segment({
  seed_text: "Mid-market B2B SaaS, VP Sales or RevOps, active outbound motion, 100-500 employees"
})
```

### Parameters

| Param | Default | Description |
|-------|---------|-------------|
| `seed_email` or `seed_text` | required | Record seed or free-text description |
| `dimensions` | `"hybrid"` | `hybrid`, `properties`, or `memories` |
| `max_per_tier` | 50 | RecordIds per tier (up to 500) |
| `return_tier` | all | Fetch single tier only (e.g., `"very_similar"`) |
| `min_score` | 0.3 | Similarity threshold |

### Tiers

| Tier | Score | Meaning |
|------|-------|---------|
| `very_similar` | ≥ 0.75 | Strong match — same ICP, similar history |
| `similar` | ≥ 0.50 | Good match — shared characteristics |
| `somewhat_similar` | ≥ 0.30 | Weak match — some overlap |

### Response

Returns `tiers` with `count`, `recordIds`, `scoreRange`, and `hasMore` per tier, plus `totalRecords`.

## Use Cases

- **Lookalike prospecting** — "Find 10 companies like our best customer"
- **ICP segmentation** — "Tier our entire pipeline by ICP similarity"
- **Context transfer** — "Find past deals similar to this new lead, reuse playbooks"
- **Lead prioritization** — "Which leads in our pipeline are most like our won deals?"
