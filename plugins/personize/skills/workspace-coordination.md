# Workspace Coordination

The workspace is a Personize **collection** with 11 system properties (Context, Updates, Tasks, Notes, Issues, Decisions, Messages Sent, Monitors, Alerts, Reports, Participants). Properties are locked — users cannot modify them. It turns any entity into a shared space where multiple agents and humans collaborate. The record IS the coordination.

**Mental model: a patient chart.** Multiple specialists contribute to the same record. Nobody orchestrates them. They each read the chart, act within their expertise, record what they did. The chart IS the coordination.

## When This Skill Fires

- User mentions collaboration on an entity ("assign a task," "log a note," "flag an issue," "what's the status")
- At the START of any task involving an entity (read workspace state)
- At the END of any completed task (record what was done)
- When multiple contributors need to work on the same entity
- User says "workspace," "deal room," "account intelligence"

## Step 0: Discover the Workspace Schema

**The workspace is a collection. Discover it before contributing.**

```bash
personize collections list --format json
```

Find the Workspace collection and note its **collection ID** and **property definitions**. The property descriptions tell the AI extraction engine what content belongs in Tasks vs Notes vs Issues. Users can customize property names, types, and entry structure.

The workspace is a locked system collection with 11 properties:

| Property | Type | Mutable | What Goes Here |
|----------|------|---------|---------------|
| **Context** | text | replaced | Current state summary — "start here" for anyone engaging |
| **Updates** | array | no | Timeline of what happened — actions, changes, milestones |
| **Tasks** | array | yes | Action items with owner, priority, status |
| **Notes** | array | no | Knowledge, observations, ideas from any contributor |
| **Issues** | array | yes | Problems, blockers, risks with severity |
| **Decisions** | array | no | Choices with reasoning — the explainability layer |
| **Messages Sent** | array | no | Outbound communications audit trail |
| **Monitors** | array | yes | Persistent conditions to watch on each cycle |
| **Alerts** | array | yes | Notifications requiring human attention |
| **Reports** | array | no | Periodic summaries and analysis |
| **Participants** | array | yes | Registry of contributing agents, humans, systems |

Via MCP (if CLI unavailable and you know a record):
```
Tool: memory_get_properties
Parameters:
  email: "{entity email}"
  type: "Contact"
  includeDescriptions: true
```

## The Contribution Loop

Every participant — agent or human — follows the same loop:

```
DISCOVER → personize collections list  (know the schema + workspace collection ID)
READ     → memory_digest              (see current workspace state)
GOVERN   → ai_smart_guidelines        (check what rules apply)
ACT      → Do your work (analyze, generate, decide)
RECORD   → memory_store_pro           (contribute to the workspace)
```

## How to Contribute

Use `memory_store_pro` with structured JSON content. **Pass the workspace collection ID** in `collectionIds` so the AI extraction engine routes the content to the correct workspace property based on the property descriptions.

The `source:{contributor}` tag provides attribution — who contributed this entry.

### Add a task:
```
Tool: memory_store_pro
Parameters:
  content: '{"title": "Schedule QBR prep call", "description": "Usage dropped 30% — understand why before renewal.", "status": "pending", "owner": "account-manager", "priority": "high", "createdBy": "cs-health-agent"}'
  email: "sarah@meridian.com"
  type: "Contact"
  collectionIds: ["{workspace_collection_id}"]
  tags: ["source:cs-health-agent"]
```

### Add a note:
```
Tool: memory_store_pro
Parameters:
  content: '{"observation": "Login frequency dropped 40% in last 30 days. Team feature shows zero usage since February.", "source": "product-analytics-agent"}'
  email: "sarah@meridian.com"
  collectionIds: ["{workspace_collection_id}"]
  tags: ["source:product-agent"]
```

### Raise an issue:
```
Tool: memory_store_pro
Parameters:
  content: '{"title": "Champion going on parental leave", "description": "Jake leaving in April. No identified successor.", "severity": "high", "status": "open", "raisedBy": "sales-agent"}'
  email: "sarah@meridian.com"
  collectionIds: ["{workspace_collection_id}"]
  tags: ["source:sales-agent"]
```

### Update context (replaces the current-state summary):
```
Tool: memory_store_pro
Parameters:
  content: '{"summary": "At-risk account. Usage declining (40% drop), champion transitioning (April), QBR prep needed.", "updatedBy": "cs-agent"}'
  email: "sarah@meridian.com"
  collectionIds: ["{workspace_collection_id}"]
  tags: ["source:cs-agent"]
```

### Log a timeline update (immutable):
```
Tool: memory_store_pro
Parameters:
  content: '{"action": "Sent follow-up email re: SOC2 timeline", "outcome": "Awaiting reply", "actor": "claude-cowork"}'
  email: "sarah@meridian.com"
  collectionIds: ["{workspace_collection_id}"]
  tags: ["source:claude-cowork"]
```

### For custom properties:

If the schema has "Decisions," "Messages Sent," or other custom properties, follow the same pattern — structured JSON matching the property description, scoped with `collectionIds`. The AI extraction engine reads the property descriptions to determine which property receives the content.

## How Extraction Works

When you call `memory_store_pro` with `collectionIds` pointing to the Workspace collection:

1. The AI extraction engine reads the property **descriptions** in that collection
2. It matches the structured JSON content to the most relevant property
3. Content about tasks (with title, status, owner) gets extracted to the Tasks property
4. Content about issues (with severity, status) gets extracted to the Issues property
5. The property descriptions are what drive this routing — write good descriptions

This is why schema discovery matters. Without `collectionIds`, the extraction engine has to guess which collection to target across ALL collections. With it, extraction is scoped and accurate.

## Reading the Workspace

```
Tool: memory_digest
Parameters:
  email: "sarah@meridian.com"
  type: "Contact"
  token_budget: 3000
  include_properties: true
  include_memories: true
```

Returns compiled narrative including all workspace properties — context, open tasks, notes, issues, and custom properties. Present workspace state prominently when present.

For workspace-specific queries:
```
Tool: memory_recall_pro
Parameters:
  query: "open tasks and pending issues"
  email: "sarah@meridian.com"
  mode: "fast"
```

## Modifying Workspace Properties

To update a task status (e.g., mark as done):
```
Tool: memory_update_property
Parameters:
  email: "sarah@meridian.com"
  propertyName: "Tasks"
  propertyValue: {"id": "task_1", "status": "done", "completedBy": "AE", "completedAt": "2026-03-21"}
  operation: "patch"
```

## Extending the Workspace Schema

When a user needs more than the current properties:

```bash
personize collections add-property <workspace-collection-id> \
  --name "Decisions" \
  --type array \
  --description "Key decisions with reasoning, alternatives, and confidence level. Each entry: {question, decision, reasoning, alternatives, confidence, decidedBy, decidedAt}"
```

The property **description** is what tells the AI extraction engine what content belongs here. Write good descriptions with entry structure examples.

## Progressive Autonomy

Start conservative. The schema doesn't change between levels.

| Level | Agents do | Human role |
|-------|----------|------------|
| **Report** | Add notes and updates only | Make all decisions |
| **Suggest** | Create tasks with status "pending" | Approve before execution |
| **Act + log** | Execute and record outcomes | Audit weekly |
| **Full autonomy** | Act within governance, escalate critical | Exception-based review |

## Constraints

- **MUST** discover the workspace collection (schema + collection ID) before contributing
- **MUST** pass `collectionIds` on every `memory_store_pro` call for workspace entries
- **MUST** include `source:{contributor}` tag — attribution makes collaboration legible
- **MUST NOT** overwrite or delete Updates or Notes — append-only history
- **MUST** use `status` field on Tasks and Issues — statusless entries create ambiguity
- **MUST** use `replace` semantics for Context — it's a current summary, not a log
- **SHOULD** call `memory_digest` before contributing — acting without reading creates duplicates
- **SHOULD** call `ai_smart_guidelines` before generating — governance defines what's permitted
- **SHOULD** write clear property descriptions when extending the schema — descriptions drive extraction accuracy
