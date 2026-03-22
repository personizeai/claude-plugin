# /personize:context

Inspect the exact context bundle that would be assembled for an entity — governance + memory + properties. The transparency tool.

## Usage
```
/personize:context sarah@meridian.com
/personize:context sarah@meridian.com --task "follow-up email"
/personize:context sarah@meridian.com --token-budget 4000
```

## Behavior

### Via CLI (preferred — shows everything):
```bash
personize context --email sarah@meridian.com --token-budget 2000
```

### Via MCP (when CLI unavailable):
1. Call `ai_smart_guidelines` with the task description (or generic "entity interaction").
2. Call `memory_digest` with the email and token budget.
3. Present both contexts side by side:

```
=== GOVERNANCE ===
[Brand voice, playbook, compliance rules that would apply]
[Token count: X]

=== ENTITY MEMORY ===
[Properties, memories, workspace state]
[Token count: Y]

=== TOTAL CONTEXT ===
[X + Y tokens — this is what any AI agent would see]
```

## Why This Matters

When an email comes out wrong, run `/personize:context` to see exactly what the AI had to work with. Was the brand voice guideline missing? Was the entity's deal stage stale? Was a workspace issue not surfaced? This is the debugging tool that builds trust in the system.
