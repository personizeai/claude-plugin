# personize-meeting-workflow

**Description:** Step-by-step workflow for preparing a comprehensive meeting or call brief — attendee context assembly, deep recall on topics, governance fetch, structured brief generation, and feedback storage. Use when the user has an upcoming meeting, call, QBR, demo, or any scheduled interaction with contacts in Personize memory.

**Tags:** `personize:skill`, `personize:skill:workflow`, `personize:skill:meeting`

---

Step-by-step workflow for preparing a meeting or call brief. Apply when the user mentions an upcoming meeting, call, QBR, demo, or scheduled interaction with one or more contacts stored in Personize memory.

## Step 1: Pull Full Context for Each Attendee

```
memory_digest({
  email: "{attendee email}",
  type: "Contact",
  token_budget: 2500,
  include_properties: true,
  include_memories: true
})
```

Repeat for each attendee. Note workspace state — open tasks, active issues, pending items.

## Step 2: Deep Recall on Key Topics

```
memory_recall_pro({
  query: "recent interactions, open issues, upcoming milestones, objections raised, competitive mentions",
  email: "{primary attendee email}",
  mode: "deep"
})
```

The `data.answer` synthesizes scattered memories into a coherent narrative. **SHOULD** use deep mode for meeting prep — because the synthesized answer saves the user from reading through raw memory results.

## Step 3: Fetch Governance

```
ai_smart_guidelines({
  message: "meeting preparation and customer interaction",
  mode: "fast"
})
```

Governance may include rules about what can be discussed, pricing authority, or escalation requirements.

## Step 4: Generate the Brief

**MUST** structure the brief with these sections — because a consistent format makes briefs scannable across different meetings:

```
**Attendees**
[Name, role, company, relationship summary for each]

**Context**
[Deal stage, account health, recent activity, how long evaluating]

**Workspace Status**
[Open tasks, active issues, pending items — directly from memory_digest]

**Key Topics Likely to Come Up**
[Based on recent interactions, open issues, and deal stage from memory]

**Talking Points**
[Recommended items based on governance rules + entity context]

**Risks**
[Known concerns, objections, champion transitions, usage declines]

**Suggested Next Steps**
[Post-meeting actions to propose based on deal stage and context]
```

**SHOULD** highlight workspace issues prominently — because "champion leaving in April" changes the entire meeting strategy.

**MUST NOT** invent topics or risks not supported by memory or governance context — because false flags waste preparation time and erode trust.

## Step 5: Store the Brief

```
memory_store_pro({
  content: '{"action": "Generated meeting prep brief", "attendees": ["{emails}"], "key_topics": ["{topics}"], "risks_flagged": ["{risks}"], "actor": "claude"}',
  email: "{primary attendee email}",
  collectionIds: ["{workspace_collection_id}"],
  tags: ["brief", "meeting-prep", "{date}", "source:claude"],
  enhanced: true
})
```

## After the Meeting

**SHOULD** prompt the user: "How did the meeting go? Any updates I should store?" — because post-meeting observations close the loop and make the next interaction better.
