# Governance Management

Create, read, and manage organizational guidelines that govern all AI outputs. Guidelines are the shared rules — brand voice, ICPs, compliance, playbooks — available to every agent via `ai_smart_guidelines`.

**Well-authored guidelines are 20-50 percentage points more discoverable** than poorly-authored equivalents. In 3 of 5 tested categories, poorly-authored guidelines scored 0% discovery rate. The authoring standards below are not style preferences — they directly determine whether your guidelines reach the right agent at the right time.

## When This Skill Fires

- User wants to set up, review, or modify organizational rules
- User says "brand voice", "compliance", "ICP", "playbook", "policy", "guideline"
- User asks "what rules do we have?" or "how should we write?"
- User asks to improve or tighten existing guidelines
- After generating content, user wants to capture a learning ("that tone worked better")

## Reading Guidelines

```
guideline_list                              # List all with name, tags, description
guideline_read (id)                         # Show structure (headings)
guideline_read (id, header: "Tone")         # Show one section
```

CLI alternative: `personize guidelines list`, `personize guidelines get <id>`

## Creating Guidelines — Authoring Standards

When helping a user write a guideline, follow these rules for maximum routing accuracy and agent effectiveness.

### Naming Conventions

- **kebab-case names:** `brand-voice`, `sales-playbook`, `icp-definitions` — not "Brand Voice Doc v2"
- Names should be **searchable** — a human or AI looking for the guideline should be able to find it by name
- Avoid version numbers in names; use `historyNote` for versioning

### Structure (Hard Constraints)

1. **First paragraph: WHAT + WHEN.** First sentence: what this guideline covers. Second: when to use it. The first ~1,000 characters drive the embedding score — front-loaded key terms get dramatically better routing. This is the single highest-leverage optimization.
2. **Use `##` headers for every section.** SmartContext can deliver individual sections instead of the full document, saving 50-80% tokens. **Headers ARE routing targets** — the fast path matches query keywords against H2 headers. Name them as someone would search: `## Cold Email Tone` not `## Section 3.2`.
3. **One concern per guideline.** Don't combine Brand Voice + Email Templates + ICP Criteria. Split them. Each routes independently through SmartContext.
4. **300-800 words.** Under 300: too vague. Over 800: probably contains multiple concerns. Split or use references.
5. **3-6 sections per guideline.** Too many = routing ambiguity. Too few = no section-level delivery benefit.

### Token Budget Competition

Guidelines compete for space in the agent's context window. When the token budget is exceeded:

1. SmartContext tries **section-level delivery** first — delivering only the matched H2 sections instead of the full document
2. If still over budget, lower-scoring guidelines are **demoted** — removed from the main context
3. Demoted guidelines appear in `budgetMetadata.demotedGuidelines` with their `description` and `sections` (H2 header list)
4. You can fetch specific sections of demoted guidelines on demand with `guideline_read(id, header: "Section Name")`

**Practical implication:** shorter, focused guidelines survive budget cuts. A 300-word guideline with strong first-paragraph keywords will outcompete a 1,500-word guideline with a vague intro, even if the long one contains better content.

### Constraint Strength (RFC 2119) and Auto-Inference

Use RFC 2119 strength keywords so agents know what's negotiable. **You write the keywords; the system infers the constraint tags automatically at save time.**

#### The Three Levels

| Keyword | Synonyms | Level | Auto-Applied Tag | Meaning |
|---------|----------|-------|------------------|---------|
| **MUST** | REQUIRED, SHALL | Hard | `<HARD_CONSTRAINT>` | Non-negotiable. Violation = failure. |
| **MUST NOT** | SHALL NOT | Hard | `<HARD_CONSTRAINT>` | Absolute prohibition. |
| **SHOULD** | RECOMMENDED | Soft | `<BEST_PRACTICE>` | Strong default. Override with explicit reasoning. |
| **SHOULD NOT** | NOT RECOMMENDED | Soft | `<BEST_PRACTICE>` | Strong default against. |
| **MAY** | OPTIONAL | Reference | `<REFERENCE>` | Agent discretion. |

#### How Auto-Inference Works

1. **You write** RFC 2119 keywords inline: "Emails **MUST** include an unsubscribe link"
2. **At save time**, the system detects language patterns and infers `constraintLevel` (hard/soft/reference), wrapping rules in `<HARD_CONSTRAINT>`, `<BEST_PRACTICE>`, or `<REFERENCE>` XML tags
3. **Agents receive** a ~40-token preamble explaining the tags: `<HARD_CONSTRAINT>` = non-negotiable, `<BEST_PRACTICE>` = follow when applicable, `<REFERENCE>` = informational
4. **You can also write tags explicitly** when auto-inference isn't precise enough

#### Language That Triggers Auto-Inference

| Detected Language | Inferred Level | Tag |
|---|---|---|
| "MUST", "REQUIRED", "SHALL", "Never...", "Must always...", "Required:", "Prohibited:" | Hard | `<HARD_CONSTRAINT>` |
| "SHOULD", "RECOMMENDED", "Should...", "Recommended:", "Prefer..." | Soft | `<BEST_PRACTICE>` |
| "MAY", "OPTIONAL", "FYI:", "Note:", "Context:", "For reference:" | Reference | `<REFERENCE>` |

#### Rationale Clauses

Every constraint gets a "because" rationale after an em dash. This gives agents context for edge cases.

```
**MUST** include unsubscribe link — CAN-SPAM and GDPR require it; fines and domain blacklisting.
**SHOULD** be under 150 words — mobile open rates drop above this; override for A/B tests.
**MAY** include a PS line — works well for enterprise prospects.
```

#### Balance Check

Not everything should be MUST. A guideline with zero SHOULD or MAY is probably over-constraining. Aim for a healthy mix across all three levels.

### Contrasted Examples

Show GOOD / BAD / TARGET side by side. The AI calibrates from examples faster than rules.

```
TOO FORMAL (avoid):
"Dear Mr. Johnson, I hope this correspondence finds you well..."

TARGET TONE:
"Hi David — I noticed Acme recently expanded into healthcare..."
```

### Completion Criteria

Tell the AI what "done right" looks like:
```
A complete cold email MUST have:
- Personalized opening (name + specific company detail)
- One clear pain point addressed
- Social proof (metric or customer reference)
- Single CTA (not multiple asks)
- Under 150 words
```

### Tags (Critical for Routing)

2-5 tags per guideline. At least one audience tag (who) and one domain tag (what).

Controlled vocabulary:
- Audience: `sales`, `marketing`, `cs`, `product`, `engineering`, `ops`
- Domain: `outbound`, `inbound`, `email`, `slack`, `sms`, `linkedin`
- Stage: `prospecting`, `qualification`, `demo`, `proposal`, `renewal`
- Compliance: `compliance`, `legal`, `privacy`

Tags **BOOST** relevance — they don't filter. Guidelines without matching tags still appear if semantically relevant. Use tags to increase the score of known-relevant categories.

### Cross-Guideline References

When one guideline depends on another, reference it by name:

```
## Qualification Flow
Check ICP fit against the tier table in `icp-definitions`. If Tier 1: route to AE immediately.
```

Don't duplicate content across guidelines — reference the source of truth. This avoids contradiction drift and token waste.

## Creating via MCP

```
Tool: guideline_create
Parameters:
  name: "brand-voice" (kebab-case, searchable)
  description: "How our outbound voice should sound across all channels"
  value: "# Brand Voice\n\n## Tone\n..."  (Markdown with ## headers)
  tags: ["marketing", "outbound", "all"]
```

## Creating via CLI (from file)

```bash
personize guidelines create --name "brand-voice" --file ./brand-voice.md --tags "marketing,outbound"
```

## Updating Guidelines

```
Tool: guideline_update
Parameters:
  id: "{guideline_id}"
  updateMode: "section"    (or "replace", "append", "appendToSection")
  sectionHeader: "Tone"
  value: "Confident, direct, and helpful."
  historyNote: "Refined tone based on Q1 outreach results"   ← REQUIRED
```

Always include `historyNote`. Always show the proposed change to the user before executing.

## Quality Warnings (Automated)

The system checks these automatically when you save a guideline. They are non-blocking warnings:

| Warning | Trigger | Why It Matters |
|---------|---------|----------------|
| **NO_SECTIONS** | No `##` headers | SmartContext always delivers the full content — no section-level delivery possible |
| **TOO_LONG** | Over 1,200 words | Token budget competition — likely contains multiple concerns, should be split |
| **TOO_SHORT** | Under 50 words | Too vague to guide the AI effectively |
| **NO_EXAMPLES** | No contrasted examples in >150 word content | AI calibrates from examples faster than rules |
| **WEAK_CONSTRAINTS** | No RFC 2119 keywords or constraint tags | Agents cannot distinguish hard requirements from soft preferences |

If any warning fires, suggest fixes. Some guidelines are intentionally short or purely informational — use judgment.

## The Learning Loop

After generating content that works well (or poorly), contribute the learning back to governance:

**Via CLI:**
```bash
personize guidelines learn "Enterprise prospects respond better to shorter emails (under 100 words) with a single question CTA rather than a link CTA."
```

**Via MCP** (update the relevant guideline):
```
Tool: guideline_update
Parameters:
  id: "act_sales_playbook"
  updateMode: "appendToSection"
  sectionHeader: "Email Length"
  value: "\n\n**Learning (2026-03-21):** Enterprise prospects respond better to sub-100-word emails with question CTAs."
  historyNote: "Added learning from March outreach batch"
```

This is what makes the system get smarter over time. Every batch run, every A/B result, every piece of feedback can become governance that improves all future generation.

## Quality Checks

After creating or updating, verify retrieval:
```bash
personize guidelines fetch "the topic this guideline covers"
```
Confirm the guideline appears in the results. If not: check first-paragraph keywords, check tags, check section headers — these three are the routing inputs.

## Token Budget Guide

| Guideline Type | Target Words | Target Sections | Notes |
|---|---|---|---|
| Brand Voice | 300-500 | 3-4 (Tone, Vocabulary, Examples, Anti-patterns) | 2-3 contrasted examples |
| Email Templates | 400-600 | By template type (Cold, Follow-up, Break-up) | 1 example per type |
| ICP / Qualification | 200-400 | Criteria table + routing flow | 1 table |
| Compliance / Legal | 200-300 | MUST rules + prohibited actions | No examples needed |
| Product Knowledge | 500-800 | By feature or use case | Use cross-references for deep docs |
| Sales Playbook | 400-700 | By stage (Discovery, Demo, Proposal) | 1-2 examples per stage |

## Anti-Patterns

| Anti-Pattern | Problem | Fix |
|---|---|---|
| "Be professional and helpful" | Too vague, AI already does this | Delete — adds nothing |
| 2,000-word guideline with 15 sections | Everything selected = nothing prioritized | Split into 3-4 focused guidelines |
| Pasting entire blog posts | Huge token cost, low signal density | Summarize to rules + 1-2 examples |
| Duplicating rules across guidelines | Token waste, contradictions over time | Use cross-references |
| No markdown headers | No section-level delivery | Add `##` headers for every major topic |
| Examples without labels | AI can't tell good from bad | Always label: "GOOD:", "BAD:", "TARGET:" |
