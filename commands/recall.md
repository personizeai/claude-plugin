# /personize:recall

Pull the full context Personize has about a person or company.

## Usage

```
/personize:recall sarah@meridian.com
/personize:recall John Smith
```

## Arguments

`$ARGUMENTS` — An email address or person/company name.

## Behavior

1. If the argument is an email, call `memory_digest` with that email, type "Contact", token_budget 2000, include_properties true, include_memories true.
2. If the argument is a name (no @), call `memory_recall_pro` with query set to the name, mode "fast", to find matching records, then call `memory_digest` on the best match.
3. Also call `memory_recall_pro` with query "recent activity, interactions, pending items" for additional context.
4. Present the result as a structured brief: name, title, company, relationship summary, key facts, recent activity, flags.

If no records found, inform the user and suggest memorizing context first.
