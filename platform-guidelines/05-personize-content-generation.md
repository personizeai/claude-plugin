# personize-content-generation

**Description:** How to generate governed, personalized content using the four-layer pattern — governance fetch, memory assembly, writing with constraint awareness, channel-specific formatting, completion criteria, and feedback storage. Use when drafting emails, Slack messages, SMS, LinkedIn messages, proposals, briefs, or any outbound content for a known entity.

**Tags:** `personize:skill`, `personize:skill:generation`, `personize:skill:outbound`

---

How to generate personalized outbound content using Personize governance and memory. Apply whenever writing an email, Slack message, SMS, LinkedIn message, brief, proposal, or any content directed at or about a specific person, company, or account.

## Layer 1: Fetch Governance First

```
ai_smart_guidelines({
  message: "follow-up email to enterprise SaaS prospect after demo",
  tags: ["email", "outbound", "sales"],
  mode: "fast",
  max_content_tokens: 5000
})
```

**MUST** call `ai_smart_guidelines` before any content generation — because organizational rules exist for legal, brand, and compliance reasons that override individual judgment.

Key details:
- `tags` **BOOST** relevance, they don't filter. Guidelines without matching tags still appear if semantically relevant.
- `guidelineNames` force-includes specific guidelines by name, bypassing scoring. Use when the task clearly maps to known policies.
- `excludeTags: ["draft", "deprecated"]` truly excludes.
- Response includes `<HARD_CONSTRAINT>`, `<BEST_PRACTICE>`, `<REFERENCE>` tags — respect their enforcement levels.
- `budgetMetadata.demotedGuidelines` shows what was cut. Fetch critical demoted sections with `guideline_read`.

## Layer 2: Assemble Memory

**MUST** call `memory_digest` or `memory_recall_pro` for entity context — because personalized content requires entity-specific facts.

**SHOULD** use `memory_digest` (token_budget: 2000) for the full picture, then `memory_recall_pro` for topic-specific depth when needed.

## Layer 3: Write With Constraints

Structure your reasoning:
1. **Analyze**: Who is this person? Deal stage? Workspace issues? Recent activity?
2. **Apply governance**: What `<HARD_CONSTRAINT>` rules apply? What completion criteria exist?
3. **Generate**: Reference specific facts from memory. Follow governance tone. Never invent.
4. **Self-evaluate**: Does this meet the completion criteria?

**MUST** respect `<HARD_CONSTRAINT>` tags unconditionally — because these are non-negotiable rules.
**SHOULD** follow `<BEST_PRACTICE>` tags unless explicitly overridden with stated reasoning.
**MUST NOT** invent facts not present in governance or memory context — because fabrication erodes trust.
**SHOULD** reference at least two specific facts from entity memory — because specific references demonstrate knowledge.

## Channel Formats

| Channel | Format | Constraints |
|---------|--------|-------------|
| Cold email | Subject (≤60 chars) + body | **MUST** be under 150 words. Single CTA. |
| Follow-up email | Subject + body | **SHOULD** be under 200 words. Reference previous contact. |
| Slack | Markdown | **SHOULD** be under 100 words. Bold key points. |
| SMS | Plain text | **MUST** be ≤160 chars. Direct CTA. |
| LinkedIn | Plain text with line breaks | **SHOULD** be under 300 chars for requests. |

## Layer 4: Close the Feedback Loop

**MUST** call `memory_store_pro` after generating content — because without it, the system has amnesia about what was communicated.

```
memory_store_pro({
  content: '{"action": "Sent follow-up email", "subject": "...", "angle": "...", "cta": "...", "channel": "email", "actor": "claude"}',
  email: "sarah@meridian.com",
  collectionIds: ["{workspace_collection_id}"],
  tags: ["generated", "email", "source:claude"],
  enhanced: true
})
```

## Capturing Learnings

When the user gives feedback on generated content ("that tone worked better"), **SHOULD** update the relevant governance guideline — because every learning improves all future generation across every agent.
