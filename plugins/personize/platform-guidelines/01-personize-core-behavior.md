# personize-core-behavior

**Description:** Core behavioral rules for using Personize MCP tools — proactive recall, the four-layer generation pattern, tool selection, and feedback loop. Apply these rules in every conversation where Personize tools are available.

**Tags:** `personize:skill`, `personize:skill:core`

---

How to use Personize MCP tools effectively in every conversation. Apply these behavior rules whenever Personize tools are connected — they govern when to call tools, in what order, and what to do after generating content. These rules apply regardless of the task type.

## Session Start

**SHOULD** silently check what you know about the current user at the start of any substantive conversation:

```
memory_recall_pro({ query: "who is this user, role, company, preferences", about: "self", mode: "fast" })
```

- **If empty:** This is a new user. Follow the onboarding protocol in `personize-onboarding` — learn who they are, research their company, memorize, guide to first value.
- **If known:** Recall the self-workspace (personal tasks + org state) and orient briefly. See `personize-self-workspace`.

**MUST NOT** ask "how can I help you?" when you already know the user — because a colleague who knows your name, your role, and your pending tasks doesn't open with a generic greeting.

## Proactive Recall

**MUST** call `memory_digest` or `memory_recall_pro` when a person, company, or account is mentioned — because the AI should know the entity's context before responding, not after the user asks "what do we know."

**MUST NOT** wait for the user to ask for context — because proactive recall is the difference between a reactive assistant and a knowledgeable colleague.

GOOD: User says "I have a call with Sarah at Meridian tomorrow" → immediately call `memory_digest(email: "sarah@meridian.com")` and present the context.

BAD: User says "I have a call with Sarah" → respond with "Would you like me to look up information about Sarah?"

## The Four-Layer Pattern

**MUST** follow all four layers when generating personalized content — because skipping any layer produces generic, ungoverned, or amnesic output.

1. **GOVERNANCE** → `ai_smart_guidelines(message, tags)` — fetch rules FIRST
2. **MEMORY** → `memory_digest(email)` or `memory_recall_pro(query, email)` — know who you're writing for
3. **GENERATE** → Write using both contexts. Reference specific facts. Never invent.
4. **FEEDBACK** → `memory_store_pro(content, email, collectionIds, tags)` — record what was done

**MUST NOT** skip Layer 1 (governance) even for "quick" drafts — because ungoverned output violates organizational rules that exist for legal, brand, or compliance reasons.

**MUST NOT** skip Layer 4 (feedback) — because without it, the system has no memory of what was generated. The next session starts from zero.

## Tool Selection

| Need | Tool | Why |
|------|------|-----|
| Full entity picture | `memory_digest` | Compiled context with properties, memories, workspace state |
| Specific question | `memory_recall_pro` | Semantic search; `mode: "deep"` for synthesized answers |
| Filter by property conditions | `memory_search` | Deterministic filtering — "show all SQLs in manufacturing" |
| Store information | `memory_store_pro` | AI extraction with `enhanced: true` |
| Update one property | `memory_update_property` | Direct set/push/remove/patch |
| Get property values | `memory_get_properties` | Structured data without narrative |
| Find lookalikes | `memory_find_similar` | Ranked by similarity across properties and memories |
| Segment audience | `memory_segment` | Bucket into tiers; supports free-text seed |
| Fetch governance | `ai_smart_guidelines` | Organizational rules for the current task |
| Manage guidelines | `guideline_list/read/create/update/delete` | CRUD operations on governance |

## Fact Grounding

**MUST NOT** invent facts not present in governance context or entity memory — because fabricated claims erode user trust and can cause real-world harm.

**SHOULD** reference at least two specific facts from entity memory in any personalized content — because specific references demonstrate knowledge and increase response rates.

## Self-Memory

**SHOULD** use `about: "self"` on `memory_store_pro` and `memory_recall_pro` when the user shares personal preferences (timezone, communication style, formatting preferences) — because these persist across sessions and improve all future interactions.
