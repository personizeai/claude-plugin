# personize-workspace

**Description:** How to use Personize workspaces for multi-agent collaboration on shared entities — the patient-chart pattern, contribution types (tasks, issues, notes, context, updates), collection scoping with collectionIds, source attribution, progressive autonomy levels, and reading workspace state. Use when coordinating on an entity, assigning tasks, raising issues, logging observations, or reading account status.

**Tags:** `personize:skill`, `personize:skill:workspace`

---

How to use Personize workspaces for multi-agent and multi-human collaboration on shared entities. Apply when the user mentions collaboration, tasks, issues, account status, deal rooms, or when multiple contributors need to coordinate on the same record. The workspace is a Personize collection — the record IS the coordination.

## The Patient-Chart Pattern

Multiple specialists contribute to the same record. Nobody orchestrates. Each reads the chart, acts within their expertise, and records what they did. The AI extraction engine routes structured JSON content to the right workspace property based on property descriptions.

**MUST** call `memory_digest` before contributing — because acting without reading creates duplicates and contradictions.

**MUST** pass `collectionIds` set to the workspace collection ID on every contribution — because without it, the extraction engine can't route to the correct workspace property.

**MUST** include `source:{contributor}` tag — because attribution makes collaboration legible. Who contributed what?

## The 11 System Properties

The workspace collection has 11 locked properties. Text properties are always replaced. Array properties with `update: true` are mutable (status can change); `update: false` are append-only (immutable history).

| Property | Type | Mutable | What goes here |
|----------|------|---------|---------------|
| **Context** | text | replaced | Current-state summary — "start here" for anyone engaging |
| **Updates** | array | no | Timeline of what happened (actions, changes, milestones) |
| **Tasks** | array | yes | Action items with owner, priority, status |
| **Notes** | array | no | Knowledge, observations, ideas from any contributor |
| **Issues** | array | yes | Problems, blockers, risks with severity |
| **Decisions** | array | no | Choices with reasoning and alternatives — explainability layer |
| **Messages Sent** | array | no | Outbound communications audit trail |
| **Monitors** | array | yes | Persistent conditions to watch for on each cycle |
| **Alerts** | array | yes | Notifications requiring human attention |
| **Reports** | array | no | Periodic summaries and analysis |
| **Participants** | array | yes | Registry of contributing agents, humans, and systems |

## Contribution Types

All contributions use `memory_store_pro` with structured JSON and the workspace `collectionIds`. The extraction engine reads property descriptions to route content to the correct property.

**Context** (replaces previous — living summary):
```json
{"summary": "At-risk account. Usage declining, champion transitioning, QBR prep needed.", "updatedBy": "cs-agent"}
```

**Update** (immutable — timeline entry):
```json
{"author": "claude", "type": "action", "summary": "Sent follow-up email re: SOC2 timeline", "timestamp": "2026-03-22T14:30:00Z"}
```

**Task** (mutable — has status and owner):
```json
{"title": "Schedule QBR prep call", "status": "pending", "owner": "AE", "priority": "high", "createdBy": "cs-agent"}
```

**Note** (immutable — knowledge):
```json
{"author": "product-agent", "content": "Login frequency dropped 40% in last 30 days", "category": "observation", "timestamp": "2026-03-20"}
```

**Issue** (mutable — has severity and status):
```json
{"title": "Champion going on parental leave", "severity": "high", "status": "open", "raisedBy": "sales-agent"}
```

**Decision** (immutable — explainability):
```json
{"question": "Email sequence spacing", "decision": "7-day not 5-day", "reasoning": "Audience needs more time between touches", "confidence": "high", "autonomous": false, "approvedBy": "hamed"}
```

**Message Sent** (immutable — audit trail):
```json
{"channel": "email", "recipient": "sarah@meridian.com", "subject": "SOC2 timeline", "summary": "Follow-up with case-study CTA", "sentAt": "2026-03-22T14:30:00Z", "triggeredBy": "claude", "status": "sent"}
```

**Monitor** (mutable — persistent watcher):
```json
{"target": "Login frequency for sarah@meridian.com", "type": "threshold", "frequency": "weekly", "action": "escalate", "status": "active", "createdBy": "cs-agent"}
```

**Alert** (mutable — needs human attention):
```json
{"title": "Usage drop detected", "severity": "warning", "category": "anomaly", "message": "Login frequency dropped 40% week-over-week", "targetAudience": "user", "status": "open"}
```

**Report** (immutable — periodic snapshot):
```json
{"title": "Manufacturing Outreach — Week 1", "content": "47 contacts, 15 replies (32%)...", "period": "week of 2026-03-15", "generatedBy": "claude", "highlights": ["32% reply rate", "Case-study CTAs 3:1"]}
```

**Participant** (mutable — team roster):
```json
{"participantId": "cs-health-agent", "type": "agent", "role": "contributor", "scope": "Usage monitoring and churn risk", "status": "active"}
```

## Reading the Workspace

```
memory_digest({ email: "sarah@meridian.com", type: "Contact", token_budget: 3000, include_properties: true, include_memories: true })
```

**SHOULD** present workspace state prominently — context summary first, then open tasks, active issues, recent notes.

## Updating Task Status

```
memory_update_property({ email: "sarah@meridian.com", propertyName: "Tasks", propertyValue: {"id": "task_1", "status": "done", "completedBy": "AE"}, operation: "patch" })
```

## Progressive Autonomy

| Level | Agents do | Human role |
|-------|----------|------------|
| **Report** | Add notes and observations | Make all decisions |
| **Suggest** | Create tasks with status "pending" | Approve before execution |
| **Act + log** | Execute and record outcomes | Audit weekly |
| **Full autonomy** | Act within governance, escalate critical | Exception-based review |

## Constraints

**MUST NOT** overwrite Updates or Notes — they are append-only history.
**MUST** use `status` field on Tasks and Issues — because statusless entries create ambiguity.
**MUST** use replace semantics for Context — it's a current summary, not a log.
