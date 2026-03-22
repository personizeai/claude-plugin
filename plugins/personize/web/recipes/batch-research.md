# Recipe: Research and Compare Multiple Entities

## When to use
User asks to compare contacts, find patterns across accounts, or research a group.

## Steps

### 1. Find the entities
If the user gives specific names/emails, use those. If they describe a group:
```
memory_segment({
  seed_text: "Enterprise SaaS CTOs evaluating compliance tools",
  dimensions: "properties",
  max_per_tier: 10
})
```
Or find lookalikes:
```
memory_find_similar({
  seed_email: "best-customer@acme.com",
  dimensions: "hybrid",
  top_k: 10
})
```

### 2. Pull context for each
For each entity in the results:
```
memory_recall_pro({
  query: "{the user's research question}",
  email: "{entity email}",
  mode: "fast",
  include_property_values: true
})
```
Use `mode: "fast"` for batch to keep it efficient. Save deep mode for specific follow-ups.

### 3. Synthesize and compare
Build a comparison table or narrative covering:
- Common patterns across entities
- Key differences
- Groupings or segments that emerge
- Recommendations based on what you found

### 4. Store the analysis
```
memory_store_pro({
  content: '{"action": "Batch research analysis", "entities_analyzed": 10, "finding": "{key finding}", "actor": "claude"}',
  email: "{primary entity or user}",
  tags: ["research", "analysis", "source:claude"],
  enhanced: true
})
```

## Tips
- Use `groupByRecord: true` on recall for org-wide searches without specific entity scoping
- Use `collectionNames` to scope to specific data sources when the user asks about specific types of data
- For large result sets, segment first, then deep-dive on the top tier
