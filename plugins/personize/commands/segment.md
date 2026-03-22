# /personize:segment

Bucket all records into similarity tiers relative to a seed entity or free-text description. Use for audience segmentation, list building, and prioritization.

## Usage

```
/personize:segment sarah@meridian.com
/personize:segment "Enterprise SaaS CTO interested in AI"
/personize:segment sarah@meridian.com --return-tier very_similar
/personize:segment "VP Operations at mid-market healthcare" --max-per-tier 20
```

## Arguments

`$ARGUMENTS` — An email address for record-based seed, or a quoted string for text-based seed. Optional flags for tier filtering and count.

## Behavior

### Via MCP (interactive):
```
Tool: memory_segment
Parameters:
  seed_email: "{entity email}"       (or seed_text for text-based seed)
  dimensions: "hybrid"
  max_per_tier: 50
```

### Via CLI:
```bash
personize memory segment --email sarah@meridian.com
personize memory segment --text "Enterprise SaaS CTO interested in AI" --max-per-tier 20
personize memory segment --email sarah@meridian.com --return-tier very_similar
```

### Present results:

```
Audience segmentation — seed: sarah@meridian.com

🟢 Very Similar (≥0.75): 5 records
   sarah@healthtechco.com, mike@medicalai.io, ...

🟡 Similar (≥0.50): 23 records
   jane@b2bsaas.com, tom@cloudops.io, ...

🔵 Somewhat Similar (≥0.30): 89 records

Total: 117 matching records out of 941

Use /personize:similar for detailed match breakdowns on specific records.
```

### Text-based seeds:

The most powerful pattern for ICP-based segmentation — describe your ideal customer without needing a seed record:

```
/personize:segment "Mid-market B2B SaaS, VP Sales or RevOps, active outbound motion, 100-500 employees"
```

Returns all records bucketed by similarity to this description.

### Tier thresholds:
- `very_similar` — ≥0.75 similarity score
- `similar` — ≥0.50
- `somewhat_similar` — ≥0.30
