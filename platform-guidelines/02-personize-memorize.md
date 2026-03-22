# personize-memorize

**Description:** How to store entity information into Personize memory using memory_store_pro. Covers enhanced extraction, speaker attribution, timestamps, collection scoping, tagging, pre-extracted properties, tier selection, and extraction hints. Use when memorizing call notes, transcripts, meeting notes, CRM data, or any content about a contact, company, or account.

**Tags:** `personize:skill`, `personize:skill:memory`, `personize:skill:memorize`

---

How to store information about contacts, companies, and accounts into Personize memory using `memory_store_pro`. Apply whenever the user shares, processes, or dictates information about an entity — call notes, transcripts, emails, CRM data, meeting observations, or generated content that should be remembered.

## Required Parameters

```
memory_store_pro({
  content: "{the information to store}",
  email: "sarah@meridian.com",
  type: "Contact",
  enhanced: true,
  collectionIds: ["{target collection ID}"],
  tags: ["source:call-notes", "2026-Q1"]
})
```

**MUST** set `enhanced: true` for any rich text (notes, transcripts, emails, descriptions) — because without it, extraction is basic only: the AI extraction engine won't identify structured properties from prose. This is the single most common mistake.

**MUST** include `collectionIds` when you know the target collection — because it scopes extraction to the right property definitions. Without it, the engine guesses across all collections, reducing accuracy.

## Speaker and Timestamp

**SHOULD** include `speaker` (who said the content: "customer", "agent", "sales-team") — because multi-party transcripts need attribution to distinguish the customer's pain points from the agent's promises.

**SHOULD** include `timestamp` (ISO 8601: "2026-03-21T14:30:00Z") — because temporal ordering lets recall distinguish recent facts from stale ones. Recency-aware retrieval depends on this field.

## Extraction Hints

When you know the schema, prepend hints to improve extraction targeting:

```
memory_store_pro({
  content: "Also extract Budget, Timeline, Compliance Requirements.\n\nSarah mentioned $50k budget and Q2 timeline...",
  collectionIds: ["{collection_id}"],
  enhanced: true
})
```

**SHOULD** prepend extraction hints for identity fields (name, company, title, location) when those fields may be empty for the record — because the extraction engine uses these hints to prioritize property selection.

## Pre-Extracted Properties

When you already have structured values, skip AI extraction:

```
memory_store_pro({
  content: "Updated deal stage after call",
  email: "sarah@meridian.com",
  properties: { "Deal Stage": "Technical Evaluation", "ARR": 50000 },
  enhanced: false
})
```

**MAY** use `properties` for direct writes when values are known and structured — because this avoids unnecessary AI processing and guarantees exact values.

## Multi-Entity Memorization

Passing both `email` AND `websiteUrl` in the same call creates or updates records at both contact and company level:

```
memory_store_pro({
  content: "Sarah Chen at Meridian Health is evaluating SOC2 vendors. Budget $50k.",
  email: "sarah@meridian.com",
  websiteUrl: "https://meridian.com",
  enhanced: true
})
```

This creates/updates both the contact record (Sarah) and the company record (Meridian Health). The extraction engine routes relevant facts to each — personal details to the contact, company-level facts to the company.

**SHOULD** use multi-entity memorization when content mentions both a person and their company — because it builds both records from a single call instead of requiring two separate memorize calls.

## Tagging

Pattern: `[source, type, time-context, optional-topic]`

GOOD tags: `["source:gong", "call-notes", "2026-Q1", "pricing-discussion"]`
GOOD tags: `["generated", "email", "follow-up", "source:claude"]`
BAD tags: `["important"]` (too vague, no source, no type)

**MUST** include a `source:` tag on every memorization — because attribution is essential for data lineage and filtered recall.

## Tier Selection

| Tier | When to use |
|------|------------|
| `basic` | Structured data, simple property updates |
| `pro` (default) | Rich text — notes, transcripts, emails. **Recommended.** |
| `pro_fast` | Same quality as pro, lower latency |
| `ultra` | Maximum extraction quality for complex content |

## What NOT to Do

**MUST NOT** pre-summarize content before memorizing with `enhanced: true` — because double-processing wastes tokens and the extraction engine works best on raw content.

**MUST NOT** manually deduplicate before memorizing — because the platform deduplicates at cosine 0.92 similarity and runs background consolidation automatically.

**MUST** include full content, not summaries — because the AI extraction engine handles distillation. Summarizing first loses detail that extraction would have captured.
