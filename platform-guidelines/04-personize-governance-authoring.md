# personize-governance-authoring

**Description:** How to write organizational guidelines that route accurately and govern AI outputs effectively. Covers naming, structure, first-paragraph optimization, section headers as routing targets, RFC 2119 constraint keywords, contrasted examples, tags, cross-references, quality warnings, token budget competition, and anti-patterns. Use when creating, reviewing, or improving governance guidelines.

**Tags:** `personize:skill`, `personize:skill:governance`

---

How to write effective organizational guidelines that route accurately through SmartGuidelines and govern AI outputs. Apply whenever helping a user create, review, or improve governance guidelines. Well-authored guidelines are 20-50 percentage points more discoverable than poorly-authored ones — these standards directly determine whether guidelines reach the right task.

## Naming and Structure

**MUST** use kebab-case names: `brand-voice`, `sales-playbook`, `icp-definitions` — because searchable, consistent naming enables reliable cross-references.

**MUST** write a first paragraph stating WHAT the guideline covers and WHEN to use it — because the first ~1,000 characters drive the embedding score. This is the single highest-leverage optimization.

**MUST** use `##` headers for every section — because SmartGuidelines delivers individual sections, saving 50-80% tokens. Headers are routing targets: `## Cold Email Tone` not `## Section 3.2`.

**MUST** keep to one concern per guideline — because each routes independently. Don't combine Brand Voice + Email Templates + ICP Criteria.

**SHOULD** target 300-800 words — because under 300 is too vague, over 800 probably contains multiple concerns. Split or use cross-references.

**SHOULD** aim for 3-6 sections — because too many creates routing ambiguity, too few eliminates section-level delivery benefit.

## Constraint Keywords (RFC 2119)

Write keywords inline. The system auto-infers constraint tags at save time.

| Keyword | Tag | Meaning |
|---------|-----|---------|
| **MUST** / REQUIRED | `<HARD_CONSTRAINT>` | Non-negotiable. Violation = failure. |
| **SHOULD** / RECOMMENDED | `<BEST_PRACTICE>` | Strong default. Override with stated reasoning. |
| **MAY** / OPTIONAL | `<REFERENCE>` | Agent discretion. |

Every constraint **MUST** have a rationale clause — because "MUST include unsubscribe link — CAN-SPAM requires it" gives agents context for edge cases, while "MUST include unsubscribe link" doesn't.

**SHOULD** balance across all three levels — because a guideline with only MUST rules is probably over-constraining. The three-tier gradient lets agents exercise judgment.

## Examples and Completion Criteria

**SHOULD** include contrasted examples labeled GOOD / BAD / TARGET — because the AI calibrates from examples faster than rules.

**SHOULD** include completion criteria listing what "done right" looks like — because without criteria, the AI guesses at quality.

## Tags

**MUST** include 2-5 tags with at least one audience tag and one domain tag — because tags BOOST relevance scoring. Audience: `sales`, `marketing`, `cs`, `product`. Domain: `outbound`, `email`, `slack`. Stage: `prospecting`, `demo`, `renewal`.

## Quality Warnings

The system checks at save time: `NO_SECTIONS` (no H2 headers), `TOO_LONG` (>1,200 words), `TOO_SHORT` (<50 words), `NO_EXAMPLES` (no examples in >150 words), `WEAK_CONSTRAINTS` (no RFC 2119 keywords).

## Token Budget Competition

Shorter, focused guidelines survive budget cuts. When the token budget is exceeded, lower-scoring guidelines are demoted. Demoted guidelines appear in `budgetMetadata.demotedGuidelines` with section headers for on-demand fetch via `guideline_read`.

## Anti-Patterns

| Pattern | Fix |
|---------|-----|
| "Be professional and helpful" | Delete — too vague, AI already does this |
| 2,000-word guideline | Split into 3-4 focused guidelines |
| Pasted blog post | Summarize to rules + 1-2 examples |
| Duplicated rules across guidelines | Use cross-references by name |
| No headers | Add `##` for every topic |
| Unlabeled examples | Always label GOOD / BAD / TARGET |
