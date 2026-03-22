# Memorize — Storing Entity Information

Store information about contacts, companies, and accounts into persistent memory.

## memory_store_pro

```
memory_store_pro({
  content: "Sarah mentioned a $50k budget and Q2 timeline. She's evaluating three vendors for SOC2 compliance. Champion is Jake, going on parental leave in April.",
  email: "sarah@meridian.com",
  type: "Contact",
  collectionIds: ["col_sales"],
  tags: ["source:call-notes", "2026-Q1"],
  enhanced: true,
  speaker: "customer",
  timestamp: "2026-03-21T14:30:00Z"
})
```

## Key Parameters

| Parameter | Why it matters |
|-----------|---------------|
| `enhanced: true` | **Critical.** Without it, extraction is basic only. Always set for rich text (notes, transcripts, emails). |
| `speaker` | Who said the content ("customer", "agent", "sales-team"). Important for transcripts. |
| `timestamp` | ISO 8601. When the content was produced. Enables temporal ordering — recall can distinguish recent from stale. |
| `collectionIds` | Scopes extraction to the right collection's properties. Without it, the engine guesses across ALL collections. |
| `tags` | Boost property extraction (+15% per match). Enable filtered recall. Pattern: `[source, type, time-context, topic]`. |
| `type` | "Contact", "Company", or custom entity type. |
| `about: "self"` | Store about the current user (preferences, timezone, working style). No identifier needed. |

## Extraction Hints

Prepend hints when you know which properties matter:

```
memory_store_pro({
  content: "Also extract Budget, Timeline, and Compliance Requirements.\n\nSarah mentioned $50k budget and Q2 timeline...",
  email: "sarah@meridian.com",
  collectionIds: ["col_sales"],
  enhanced: true
})
```

The extraction engine reads `collectionIds` to know which property definitions to match against. Good property descriptions = better extraction.

## Pre-Extracted Properties

When you have structured values, skip AI extraction:

```
memory_store_pro({
  content: "Updated deal stage after call",
  email: "sarah@meridian.com",
  properties: { "Deal Stage": "Technical Evaluation", "ARR": 50000 },
  enhanced: false
})
```

## Tagging Best Practices

Pattern: `[source, type, time-context, optional-topic]`

```
tags: ["source:gong", "call-notes", "2026-Q1", "pricing-discussion"]
tags: ["source:hubspot", "crm-sync", "2026-03-21"]
tags: ["generated", "email", "follow-up", "source:claude"]
tags: ["source:cs-agent"]
```

## Tier Options

| Tier | When |
|------|------|
| `basic` | Structured data, simple values |
| `pro` (default) | Rich text — notes, transcripts, emails |
| `pro_fast` | Same quality, lower latency |
| `ultra` | Maximum quality extraction |

## What NOT to Do

- **DON'T** pre-summarize before memorizing. Send full content — the extraction engine handles distillation.
- **DON'T** manually deduplicate. The system deduplicates at cosine 0.92 similarity.
- **DON'T** skip `enhanced: true` for rich text. You'll get basic extraction only.
- **DON'T** omit `collectionIds` when you know the target collection. It dramatically improves extraction accuracy.

## memory_update_property

For updating a single property value directly:

```
memory_update_property({
  email: "sarah@meridian.com",
  propertyName: "Deal Stage",
  propertyValue: "Negotiation",
  operation: "set"
})
```

Operations: `set` (replace), `push` (append to array), `remove` (remove from array), `patch` (partial update).
