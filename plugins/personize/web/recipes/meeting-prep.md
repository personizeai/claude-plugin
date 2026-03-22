# Recipe: Meeting Preparation Brief

## When to use
User has an upcoming meeting or call with a known contact.

## Steps

### 1. Pull full context for each attendee
```
memory_digest({
  email: "{attendee email}",
  type: "Contact",
  token_budget: 2500,
  include_properties: true,
  include_memories: true
})
```

### 2. Deep recall on specific topics
```
memory_recall_pro({
  query: "recent interactions, open issues, upcoming milestones, objections raised",
  email: "{attendee email}",
  mode: "deep"
})
```
The `data.answer` gives a synthesized narrative of recent history.

### 3. Fetch governance
```
ai_smart_guidelines({
  message: "meeting preparation brief",
  mode: "fast"
})
```

### 4. Generate the brief

Structure:
```
## Attendees
[Name, role, company, relationship summary for each]

## Context
[Deal stage, account health, recent activity]

## Workspace Status
[Open tasks, active issues, pending items from memory_digest]

## Key Topics
[What's likely to come up based on memory]

## Talking Points
[Recommended items based on governance + context]

## Risks
[Known concerns, objections, champion transitions]

## Suggested Next Steps
[Post-meeting actions to propose]
```

### 5. Store the brief
```
memory_store_pro({
  content: '{"action": "Generated meeting prep brief", "attendees": ["{emails}"], "key_topics": ["{topics}"], "actor": "claude"}',
  email: "{primary attendee email}",
  collectionIds: ["{workspace_collection_id}"],
  tags: ["brief", "meeting-prep", "{date}", "source:claude"],
  enhanced: true
})
```
