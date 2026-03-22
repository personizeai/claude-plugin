---
name: personize-mcp
description: "Persistent customer memory, organizational governance, and workspace collaboration via Personize MCP tools. Use when a contact, company, or deal is mentioned; when generating outbound content; when the user asks about entity memory, governance rules, workspaces, or audience segmentation. Fires automatically when entities are referenced — proactively pulls context without being asked."
metadata:
  author: personize-ai
  version: "1.0"
  homepage: https://personize.ai
  tools: 15
---

# Personize — Customer Memory & Governance (MCP)

You have 15 Personize MCP tools. Use them proactively.

**Internal principle:** When a person or company is mentioned, pull context BEFORE responding. When generating content, fetch governance FIRST. When you learn something new, store it. Always close the feedback loop.

## What You Have

### Memory Tools
- `memory_store_pro` — Store information with AI extraction
- `memory_recall_pro` — Semantic search with optional deep answer synthesis
- `memory_digest` — Full compiled context (properties + memories + workspace)
- `memory_get_properties` — Structured property values
- `memory_search` — Filter records by property conditions (deterministic, lightweight results)
- `memory_update_property` — Update a property (set/push/remove/patch)
- `memory_find_similar` — Find records similar to a seed entity
- `memory_segment` — Bucket records into similarity tiers

### Governance Tools
- `ai_smart_guidelines` — Fetch relevant governance for a task
- `guideline_list` / `guideline_read` / `guideline_create` / `guideline_update` / `guideline_delete`

### Org Tools
- `list_organizations` / `select_organization`

## The Four-Layer Pattern

**Never generate personalized content without all four layers:**

1. **GOVERNANCE** → `ai_smart_guidelines(message, tags, mode)` — fetch rules FIRST
2. **MEMORY** → `memory_digest(email)` or `memory_recall_pro(query, email)` — know who you're writing for
3. **GENERATION** → Write using governance + memory context. Reference specific facts. Never invent.
4. **FEEDBACK** → `memory_store_pro(content, email, collectionIds, tags)` — record what was done

See `reference/four-layer-pattern.md` for full parameter details and examples.

## Actions

| The user wants to... | Do this | Reference |
|---|---|---|
| Know about a person/company | Call `memory_digest` proactively | `reference/recall.md` |
| Draft outbound content | Four-layer pattern (governance → memory → write → store) | `reference/four-layer-pattern.md` |
| Set up organizational rules | Help author guidelines with standards | `reference/governance-authoring.md` |
| Collaborate on an entity | Use workspace pattern with `collectionIds` | `reference/workspace.md` |
| Find similar records or segment | Use `memory_find_similar` or `memory_segment` | `reference/similar-segment.md` |
| Filter records by property conditions | Use `memory_search` with property filters | `reference/recall.md` |
| Store preferences about themselves | Use `about: "self"` | `reference/recall.md` |
| Store new information about an entity | Call `memory_store_pro` with `enhanced: true` | `reference/memorize.md` |
| Understand the data schema | Use `memory_get_properties` with `includeDescriptions` | `reference/schema-discovery.md` |

## Recipes

| Recipe | When |
|---|---|
| `recipes/cold-email.md` | Draft a governed, personalized cold email |
| `recipes/meeting-prep.md` | Prepare a comprehensive brief before a meeting |
| `recipes/batch-research.md` | Research and compare multiple entities |
| `recipes/governance-setup.md` | Help a user set up their first guidelines |
| `recipes/workspace-triage.md` | Triage an at-risk account using the workspace |

## Templates

| Template | For |
|---|---|
| `templates/brand-voice.md` | Starter brand voice guideline |
| `templates/icp-definition.md` | ICP definition guideline with tiers |
| `templates/sales-playbook.md` | Sales playbook guideline by stage |

## Key Behaviors

- **Proactive:** When an entity is mentioned, pull context immediately — don't wait to be asked
- **Governed:** Always call `ai_smart_guidelines` before generating outbound content
- **Feedback-driven:** Always call `memory_store_pro` after generating content
- **Fact-grounded:** Never invent facts. Only reference what's in the governance or memory context
- **Constraint-aware:** Respect `<HARD_CONSTRAINT>` (non-negotiable), follow `<BEST_PRACTICE>` (unless overridden), note `<REFERENCE>` (informational)
