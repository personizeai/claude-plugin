# /personize:digest

Get a quick compiled summary of an entity — lighter than a full brief, richer than a raw lookup.

## Usage

```
/personize:digest sarah@meridian.com
/personize:digest "Acme Corp"
```

## Arguments

`$ARGUMENTS` — An email address or entity name.

## Behavior

1. For emails: call `memory_digest` with token_budget 1500, include_properties true, include_memories true.
2. For company names: call `memory_digest` with website_url if known, or `memory_recall_pro` with the name as query to find the record first.
3. Present the compiled context in a clean, readable format.
4. No generation, no governance — just recall. This is the "quick check" command.
