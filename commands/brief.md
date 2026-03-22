# /personize:brief

Prepare a comprehensive meeting or call brief for one or more attendees.

## Usage

```
/personize:brief sarah@meridian.com
/personize:brief sarah@meridian.com john@meridian.com
```

## Arguments

`$ARGUMENTS` — One or more email addresses.

## Behavior

1. For each attendee, call `memory_digest` with token_budget 2500.
2. For each attendee, call `memory_recall_pro` with queries: "recent interactions", "open issues", "upcoming milestones".
3. Call `ai_smart_guidelines` with message "meeting preparation brief".
4. Claude generates a structured brief:
   - **Attendees**: Name, role, company, relationship summary
   - **Context**: Deal stage, account health, recent activity
   - **Key topics**: What's likely to come up
   - **Talking points**: Recommended items based on governance + context
   - **Risks**: Known concerns, objections, tensions
   - **Next steps**: Post-meeting actions to propose
5. Save brief to project folder as `brief-{entity}-{date}.md`.
6. Call `memory_store_pro` to record the brief with tags ["brief", "meeting-prep", "{date}"].
