# Recipe: Triage an At-Risk Account

## When to use
User asks about account health, wants to assess risk, or mentions churn/renewal concerns.

## Steps

### 1. Pull full workspace state
```
memory_digest({
  email: "{account contact email}",
  type: "Contact",
  token_budget: 3000,
  include_properties: true,
  include_memories: true
})
```

### 2. Deep recall on risk signals
```
memory_recall_pro({
  query: "usage decline, support issues, competitor mentions, champion changes, renewal risk, dissatisfaction",
  email: "{account contact email}",
  mode: "deep"
})
```

### 3. Check recent changes
```
memory_recall_pro({
  query: "what changed in the last 30 days",
  email: "{account contact email}",
  prefer_recent: true,
  recency_half_life_days: 30,
  mode: "fast"
})
```

### 4. Assess and present

```
## Account Health: {name} at {company}

**Risk Level: HIGH / MEDIUM / LOW**

### Signals
- [List each risk signal from memory with evidence]

### Workspace Status
- Open issues: [from digest]
- Pending tasks: [from digest]
- Last update: [date from timeline]

### Recommended Actions
1. [Immediate — what to do this week]
2. [Short-term — what to do this month]
3. [Structural — what to change in the relationship]
```

### 5. Create workspace entries

Raise an issue if one doesn't exist:
```
memory_store_pro({
  content: '{"title": "At-risk: [reason]", "severity": "high", "status": "open", "raisedBy": "claude"}',
  email: "{email}",
  collectionIds: ["{workspace_collection_id}"],
  tags: ["source:claude"]
})
```

Create action tasks:
```
memory_store_pro({
  content: '{"title": "Schedule urgent check-in", "status": "pending", "owner": "CSM", "priority": "high"}',
  email: "{email}",
  collectionIds: ["{workspace_collection_id}"],
  tags: ["source:claude"]
})
```

Update the context summary:
```
memory_store_pro({
  content: '{"summary": "At-risk. [concise current state]. Action needed: [key action].", "updatedBy": "claude"}',
  email: "{email}",
  collectionIds: ["{workspace_collection_id}"],
  tags: ["source:claude"]
})
```
