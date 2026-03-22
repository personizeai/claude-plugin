# The Four-Layer Pattern

Never generate personalized content without all four layers. This is the core workflow.

## Layer 1: GOVERNANCE — fetch rules first

```
ai_smart_guidelines({
  message: "follow-up email to enterprise SaaS prospect after demo",
  tags: ["email", "outbound", "sales"],
  mode: "fast",
  max_content_tokens: 5000
})
```

### Critical details

- `tags` **BOOST** relevance — they don't filter. Guidelines without matching tags still appear if semantically relevant. Use tags to increase the score of known-relevant categories.
- `excludeTags: ["draft", "deprecated"]` truly excludes.
- `guidelineNames: ["Brand Voice", "Sales Playbook"]` force-includes specific guidelines, bypassing scoring entirely. Use when the task clearly maps to known policies.
- `mode: "fast"` (~850ms, embedding-only, no LLM). Use for interactive tasks. `"deep"` (~2-5s, LLM routing) for complex/ambiguous tasks.
- `max_content_tokens` controls how much content is returned (default: 8000). Use 3000-5000 for focused tasks.

### What comes back

- `compiledContext` — the governance text to use in your reasoning
- `<HARD_CONSTRAINT>` tags — non-negotiable rules. Violation = failure.
- `<BEST_PRACTICE>` tags — strong defaults. Override only with explicit reasoning.
- `<REFERENCE>` tags — informational context. Agent discretion.
- `budgetMetadata.demotedGuidelines` — guidelines that matched but were cut for token budget. Each has `description` and `sections` (H2 headers). Fetch specific sections on demand with `guideline_read`.

### Session dedup

In multi-turn conversations, already-delivered guidelines are automatically skipped. Don't re-call with the same message to "refresh" — the system tracks what's been delivered.

## Layer 2: MEMORY — know who you're writing for

### Full context (most common)

```
memory_digest({
  email: "sarah@meridian.com",
  type: "Contact",
  token_budget: 2000,
  include_properties: true,
  include_memories: true
})
```

Returns compiled context including workspace state — open tasks, recent notes, active issues.

### Topic-specific depth

```
memory_recall_pro({
  query: "pricing concerns from last meeting",
  email: "sarah@meridian.com",
  mode: "fast",
  limit: 10,
  include_property_values: true
})
```

`mode: "deep"` (~10-20s, 2 credits) synthesizes an actual answer in `data.answer` with `text`, `confidence` (high/medium/low), `reasoning`, and `sources_used`.

### Choosing digest vs recall

| Need | Use |
|------|-----|
| Full picture before writing | `memory_digest` |
| Specific question about the entity | `memory_recall_pro` with the question as query |
| Both breadth and depth | Call both — digest for context, recall for specifics |

## Layer 3: GENERATION — write using both contexts

Combine the governance `compiledContext` + digest context. Structure your reasoning:

1. **Analyze**: Who is this person? Deal stage? Workspace issues? Recent activity?
2. **Apply governance**: What `<HARD_CONSTRAINT>` rules apply? What `<BEST_PRACTICE>` defaults? What completion criteria exist?
3. **Generate**: Reference ≥2 specific facts from entity memory. Follow governance tone. Never invent facts not in the context.
4. **Self-evaluate**: Does this meet the completion criteria from the governance guideline? Is it under the word limit? Does it have exactly one CTA?

### Channel Formats

Match format and constraints to the channel:

| Channel | Format | Constraints |
|---------|--------|-------------|
| Email (cold) | Subject (≤60 chars) + body | **Under 150 words.** Single CTA. |
| Email (follow-up) | Subject + body | Under 200 words. Reference previous contact. |
| Slack | Markdown | Under 100 words. Bold key points. |
| SMS | Plain text | ≤160 chars. Direct CTA. |
| LinkedIn | Plain text with line breaks | Under 300 chars for connection requests. |

## Layer 4: FEEDBACK — remember what was done

```
memory_store_pro({
  content: '{"action": "Sent follow-up email", "subject": "SOC2 timeline check-in", "angle": "champion transition + Q2 window", "cta": "call before April", "channel": "email", "actor": "claude"}',
  email: "sarah@meridian.com",
  type: "Contact",
  collectionIds: ["{workspace_collection_id}"],
  tags: ["generated", "email", "source:claude"],
  enhanced: true
})
```

**Always close the loop.** Next session, Claude (or another agent) will know the email was sent, what angle was used, and what CTA was proposed. Without this step, the system has amnesia.

### When user gives feedback on output

Contribute the learning back to governance:

```
guideline_update({
  id: "{guideline_id}",
  updateMode: "appendToSection",
  sectionHeader: "Email Length",
  value: "\n\n**Learning (2026-03-22):** Enterprise CS contacts respond better to direct questions than formal check-ins.",
  historyNote: "Added learning from Sarah follow-up feedback"
})
```

This is what makes the system get smarter over time.
