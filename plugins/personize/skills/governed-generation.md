# Governed Generation

Use this skill whenever generating content for or about a specific person, company, or account — emails, messages, briefs, proposals, Slack posts, SMS, or any outbound communication.

## When This Skill Fires

- User asks to write, draft, compose, or generate any content about a known entity
- User asks for personalized or tailored content
- Any content generation task where a person, company, or deal is mentioned

## The Four-Layer Pattern

**Never generate content without all four layers.**

### Layer 1: Governance — fetch rules FIRST

```
Tool: ai_smart_guidelines
Parameters:
  message: "follow-up email to enterprise SaaS prospect after demo"
  tags: ["email", "outbound", "sales"]
  mode: "fast"
  max_content_tokens: 5000
```

**Critical details:**
- `tags` **BOOST relevance**, they don't filter. Guidelines without matching tags still appear if semantically relevant. Use tags to increase the score of known-relevant categories.
- `excludeTags: ["draft", "deprecated"]` truly excludes — use to keep work-in-progress guidelines out.
- `max_content_tokens` controls how much content is returned (default: 8000). Use 3000-5000 for focused tasks, 8000+ for comprehensive context.
- `mode: "fast"` (~850ms, embedding-only, no LLM). Use for interactive tasks. `"deep"` (~2-5s, LLM routing) for complex/ambiguous tasks. `"auto"` lets the system decide.

**When you KNOW which guideline must apply**, use targeted fetch to bypass scoring entirely:
```
Tool: ai_smart_guidelines
Parameters:
  message: "follow-up email"
  guidelineNames: ["Brand Voice", "Sales Playbook"]
```
This force-includes the named guidelines regardless of relevance score. Use when the task clearly maps to specific policies (e.g., always include "Compliance Policy" for outbound email).

**Check what was trimmed.** The response includes `budgetMetadata.demotedGuidelines` — guidelines that matched but were cut due to token budget. Each demoted entry includes `description` and `sections` (section headers). If a critical guideline was demoted, fetch specific sections on demand with `guideline_read`.

**Session dedup.** In multi-turn conversations, already-delivered guidelines are automatically skipped. Don't re-call with the same message to "refresh" — the system tracks what's been delivered via sessionId.

**Section-level delivery.** The fast path matches your `message` keywords against markdown H2 headers in each guideline. If strong matches found for specific sections, only those sections are delivered (saves 50-80% tokens). This is why well-named section headers matter — they're routing targets.

### Layer 2: Memory — know who you're writing for

```
Tool: memory_digest
Parameters:
  email: "sarah@meridian.com"
  type: "Contact"
  token_budget: 2000
  include_properties: true
  include_memories: true
```

Returns compiled context INCLUDING workspace state — open tasks, recent notes, active issues, context summary. Use this to reference specific facts and avoid repeating what was already communicated.

For topic-specific depth:
```
Tool: memory_recall_pro
Parameters:
  query: "pricing concerns from last meeting"
  email: "sarah@meridian.com"
  mode: "fast"
  limit: 10
  include_property_values: true
```

**`mode: "deep"`** (~10-20s, 2 credits) synthesizes an actual **answer** from retrieved memories — not just a list of results. Use for complex questions where you need the system to reason across multiple memories.

**Scoping beyond email:** `memory_recall_pro` also accepts `recordId`, `websiteUrl`, `phoneNumber`, `customKeyName`/`customKeyValue` for entities identified by other keys.

### Layer 3: Generation — write using both contexts

Combine governance `compiledContext` + digest `compiledContext` + recalled results. Structure your reasoning:

1. **Analyze**: Who is this person? What workspace state matters (open tasks, issues)?
2. **Apply governance**: What MUST/SHOULD/MAY rules apply? What `<HARD_CONSTRAINT>` tags are in the governance context? (The system auto-applies constraint tags — respect them.)
3. **Generate**: Write referencing specific facts from memory. Follow governance tone. Never invent facts.
4. **Self-evaluate**: Does this meet the completion criteria from the governance guideline?

### Layer 4: Feedback — remember what was done AND what was learned

**Record the output (route to workspace collection):**
```
Tool: memory_store_pro
Parameters:
  content: '{"action": "Sent follow-up email", "subject": "SOC2 timeline check-in", "angle": "champion transition + Q2 window", "cta": "call before April", "channel": "email", "actor": "claude"}'
  email: "sarah@meridian.com"
  type: "Contact"
  collectionIds: ["{workspace_collection_id}"]
  tags: ["generated", "email", "source:claude"]
```

**Record a learning (when user gives feedback):**
```
Tool: guideline_update
Parameters:
  updateMode: "appendToSection"
  sectionHeader: "Tone"
  value: "\n**Learning (2026-03-21):** Enterprise CS contacts respond better to direct questions than formal check-ins."
  historyNote: "Added learning from Sarah follow-up feedback"
```

Or via CLI: `personize guidelines learn "Enterprise CS contacts prefer direct questions."`

## For Batch Generation (CLI)

```bash
personize responses \
  --steps "Write a personalized follow-up referencing their context" \
  --with-memory \
  --with-guidelines outbound,email \
  --model anthropic/claude-sonnet-4-6
```

## For SDK: Structured Outputs + Auto-Memorize

The Responses API supports server-side structured output extraction and automatic feedback loop. For full SDK details — steps, template variables, BYOK, client-executed tools, error handling, limits — see the **Responses API skill**.

```typescript
const result = await client.responses.create({
  tier: 'pro',
  steps: [{ prompt: "Write a personalized follow-up email" }],
  personize: {
    governance: { guideline_ids: ['brand-voice'], mode: 'fast' },
    memory: { record_id: 'contact_123', recall: true },
    outputs: [
      { key: 'email_subject', type: 'string' },
      { key: 'email_body', type: 'string' },
    ],
    memorize: { record_id: 'contact_123', collection: 'Workspace' },
  },
});

// Structured outputs — no parsing needed
console.log(result.outputs.email_subject);
console.log(result.outputs.email_body);
// Output is auto-memorized back to the record (feedback loop in one call)
```

**`personize.outputs`** — define named fields; the server extracts them from the generation.
**`personize.memorize`** — auto-stores the output back to the entity record after completion.
**`personize.memory.recall: true`** — recalls entity context before generation (replaces manual digest call).

## OpenAI-Compatible Chat Endpoint

For teams migrating from OpenAI, `POST /api/v1/chat/completions` is a drop-in replacement that adds Personize governance, memory, and evaluation on top of standard chat:

```typescript
const result = await client.chat.completions.create({
  messages: [{ role: 'user', content: 'Draft a follow-up email for Sarah' }],
  tier: 'pro',
  personize: {
    governance: { guideline_ids: ['brand-voice'] },
    memory: { record_id: 'contact_123', recall: true },
  },
});
```

## Channel Formats

| Channel | Format | Constraints |
|---------|--------|-------------|
| Email | Subject (≤80 chars) + body | Under 150 words cold, 200 follow-up |
| Slack | Markdown | Under 100 words. Bold key points. |
| SMS | Plain text | ≤160 chars. Direct CTA. |
| LinkedIn | Plain text with line breaks | Under 300 chars for connection requests. |

## Quality Gates

- **MUST NOT** invent facts not in governance or entity context
- **MUST NOT** skip governance — even for "quick" drafts
- **MUST** match format to channel
- **MUST** record output with `collectionIds` scoped to workspace collection
- **MUST** respect `<HARD_CONSTRAINT>` tags in governance context — these are non-negotiable
- **SHOULD** follow `<BEST_PRACTICE>` tags unless explicitly overridden with reasoning
- **SHOULD** reference ≥2 specific facts from entity memory
- **SHOULD** flag sensitive content (pricing, legal, medical) for human review
- **MAY** suggest a governance learning when user gives feedback on output quality
