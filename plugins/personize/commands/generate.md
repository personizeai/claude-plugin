# /personize:generate

Generate governed, personalized content for a specific entity and channel.

## Usage

```
/personize:generate email sarah@meridian.com
/personize:generate slack john@acme.com
/personize:generate sms maria@startup.io
```

## Arguments

`$ARGUMENTS` — Channel type followed by entity email. Channels: email, slack, sms, brief, proposal.

## Behavior

Follow the Governed Generation skill strictly:

1. Call `ai_smart_guidelines` with channel-appropriate message and tags.
2. Call `memory_digest` for the entity (token_budget 2000).
3. Using governance + memory context, Claude writes the content natively:
   - Analyze the entity and relevant governance rules
   - Generate content matching channel format (email=subject+body, slack=markdown, sms=≤160 chars)
   - Self-evaluate against governance criteria
4. Present the draft for review.
5. After approval, call `memory_store_pro` to record what was generated.

Note: There is no generation MCP tool — Claude IS the generation engine, using Personize's context.
