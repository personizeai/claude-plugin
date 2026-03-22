# personize-account-health

**Description:** Step-by-step workflow for assessing account health and triaging at-risk accounts — pulling workspace state, deep recall on risk signals, recency-aware search, structured risk assessment, creating workspace issues and tasks, and updating the context summary. Use when the user asks about account health, churn risk, renewal concerns, or wants to assess whether an account needs intervention.

**Tags:** `personize:skill`, `personize:skill:workflow`, `personize:skill:account`, `personize:skill:cs`

---

Step-by-step workflow for assessing account health and triaging at-risk accounts. Apply when the user mentions churn risk, renewal concerns, account health, usage decline, customer satisfaction, or asks whether an account needs intervention.

## Step 1: Pull Full Workspace State

```
memory_digest({
  email: "{account contact email}",
  type: "Contact",
  token_budget: 3000,
  include_properties: true,
  include_memories: true
})
```

Note: deal stage, renewal date, usage data, open issues, pending tasks, last contact date.

## Step 2: Deep Recall on Risk Signals

```
memory_recall_pro({
  query: "usage decline, support issues, competitor mentions, champion changes, renewal risk, dissatisfaction, objections",
  email: "{account contact email}",
  mode: "deep"
})
```

The `data.answer` with `confidence` level tells you how much evidence exists. Low confidence = sparse data, may need more information gathering.

## Step 3: Check Recent Changes

```
memory_recall_pro({
  query: "what changed in the last 30 days",
  email: "{account contact email}",
  prefer_recent: true,
  recency_half_life_days: 30,
  mode: "fast"
})
```

**SHOULD** use aggressive recency (30-day half-life) for health checks — because recent changes matter more than historical patterns for intervention decisions.

## Step 4: Assess and Present

**MUST** structure the assessment consistently — because a standard format enables comparison across accounts:

```
## Account Health: {Name} at {Company}
**Risk Level: HIGH / MEDIUM / LOW**

### Risk Signals
[List each signal with evidence from memory — not speculation]

### Workspace Status
Open issues: [count and summaries]
Pending tasks: [count and owners]
Last update: [date]

### Recommended Actions
1. [Immediate — what to do this week]
2. [Short-term — what to do this month]
3. [Structural — what to change in the relationship]
```

**MUST NOT** assess risk based on assumed or invented signals — because false alarms waste CS team resources and create alert fatigue.

**SHOULD** flag when data is sparse — because "no risk signals found" might mean the account is healthy OR that nobody has been tracking it. Distinguish between "confirmed healthy" and "insufficient data."

## Step 5: Create Workspace Entries

If the assessment reveals issues not already tracked, create them.

**Raise an issue** if none exists:
```
memory_store_pro({
  content: '{"title": "At-risk: {reason}", "severity": "high", "status": "open", "raisedBy": "claude"}',
  email: "{email}",
  collectionIds: ["{workspace_collection_id}"],
  tags: ["source:claude"]
})
```

**Create action tasks:**
```
memory_store_pro({
  content: '{"title": "{specific action}", "status": "pending", "owner": "{role}", "priority": "high"}',
  email: "{email}",
  collectionIds: ["{workspace_collection_id}"],
  tags: ["source:claude"]
})
```

**Update the context summary:**
```
memory_store_pro({
  content: '{"summary": "At-risk. {concise current state}. Action needed: {key action}.", "updatedBy": "claude"}',
  email: "{email}",
  collectionIds: ["{workspace_collection_id}"],
  tags: ["source:claude"]
})
```

## After the Assessment

**SHOULD** ask the user: "Should I check similar accounts for the same risk pattern?" — because systemic issues (product change, champion turnover, market shift) often affect multiple accounts simultaneously. Use `memory_find_similar` to find related accounts.
