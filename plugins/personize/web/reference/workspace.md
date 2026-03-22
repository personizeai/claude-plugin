# Workspace Coordination

The workspace is a Personize collection where multiple agents and humans collaborate on the same entity. Mental model: a patient chart. Multiple specialists contribute, nobody orchestrates, the record IS the coordination.

## How It Works

The workspace is a locked system collection with 11 properties: Context, Updates, Tasks, Notes, Issues, Decisions, Messages Sent, Monitors, Alerts, Reports, and Participants. Use `memory_store_pro` with structured JSON and `collectionIds` targeting the workspace collection. Properties are locked — consistent across all organizations.

The `source:{contributor}` tag provides attribution.

## Contributing

### Task
```
memory_store_pro({
  content: '{"title": "Schedule QBR prep call", "description": "Usage dropped 30% — understand why before renewal.", "status": "pending", "owner": "account-manager", "priority": "high", "createdBy": "cs-health-agent"}',
  email: "sarah@meridian.com",
  type: "Contact",
  collectionIds: ["{workspace_collection_id}"],
  tags: ["source:claude"]
})
```

### Issue
```
memory_store_pro({
  content: '{"title": "Champion going on parental leave", "description": "Jake leaving in April. No identified successor.", "severity": "high", "status": "open", "raisedBy": "sales-agent"}',
  email: "sarah@meridian.com",
  collectionIds: ["{workspace_collection_id}"],
  tags: ["source:claude"]
})
```

### Note (append-only)
```
memory_store_pro({
  content: '{"observation": "Login frequency dropped 40% in last 30 days. Team feature shows zero usage since February.", "source": "product-analytics-agent"}',
  email: "sarah@meridian.com",
  collectionIds: ["{workspace_collection_id}"],
  tags: ["source:claude"]
})
```

### Context (replaces previous — living summary)
```
memory_store_pro({
  content: '{"summary": "At-risk account. Usage declining (40% drop), champion transitioning (April), QBR prep needed.", "updatedBy": "cs-agent"}',
  email: "sarah@meridian.com",
  collectionIds: ["{workspace_collection_id}"],
  tags: ["source:claude"]
})
```

### Update (immutable timeline)
```
memory_store_pro({
  content: '{"action": "Sent follow-up email re: SOC2 timeline", "outcome": "Awaiting reply", "actor": "claude"}',
  email: "sarah@meridian.com",
  collectionIds: ["{workspace_collection_id}"],
  tags: ["source:claude"]
})
```

## Reading the Workspace

```
memory_digest({
  email: "sarah@meridian.com",
  type: "Contact",
  token_budget: 3000,
  include_properties: true,
  include_memories: true
})
```

## Updating Task Status

```
memory_update_property({
  email: "sarah@meridian.com",
  propertyName: "Tasks",
  propertyValue: {"id": "task_1", "status": "done", "completedBy": "AE"},
  operation: "patch"
})
```

## Constraints

- **MUST** pass `collectionIds` on every workspace contribution
- **MUST** include `source:{contributor}` tag — attribution makes collaboration legible
- **MUST NOT** overwrite Updates or Notes — they are append-only
- **MUST** use `status` field on Tasks and Issues
- **MUST** read the workspace (`memory_digest`) before contributing — acting without reading creates duplicates
- **SHOULD** call `ai_smart_guidelines` before generating — governance defines what's permitted

## Progressive Autonomy

Start conservative. Increase agent independence as trust builds.

| Level | Agents do | Human role |
|-------|----------|------------|
| **Report** | Add notes and observations only | Make all decisions |
| **Suggest** | Create tasks with status "pending" | Approve before execution |
| **Act + log** | Execute and record outcomes | Audit weekly |
| **Full autonomy** | Act within governance, escalate critical issues | Exception-based review |

The workspace schema doesn't change between levels — the difference is what status values agents set (pending vs done) and whether they wait for approval.
