# Governance Authoring Standards

Guidelines are the shared rules — brand voice, ICPs, compliance, playbooks — available to every AI agent via `ai_smart_guidelines`. Well-authored guidelines are 20-50 percentage points more discoverable than poorly-authored ones.

## Creating a Guideline

```
guideline_create({
  name: "brand-voice",
  description: "How our outbound voice should sound across all channels",
  value: "# Brand Voice\n\n## Tone\n...",
  tags: ["marketing", "outbound", "all"]
})
```

## Naming Conventions

- **kebab-case:** `brand-voice`, `sales-playbook`, `icp-definitions`
- **Searchable** — a human or AI looking for the guideline should find it by name
- No version numbers in names — use `historyNote` for versioning

## Structure (Hard Constraints)

1. **First paragraph: WHAT + WHEN.** First sentence: what this covers. Second: when to use it. The first ~1,000 characters drive the embedding score — this is the single highest-leverage optimization.
2. **Use `##` headers for every section.** SmartGuidelines delivers individual sections instead of full documents, saving 50-80% tokens. **Headers are routing targets.** Name them as someone would search: `## Cold Email Tone` not `## Section 3.2`.
3. **One concern per guideline.** Don't combine Brand Voice + Email Templates + ICP Criteria. Each routes independently.
4. **300-800 words.** Under 300 = too vague. Over 800 = probably multiple concerns, split it.
5. **3-6 sections.** Too many = routing ambiguity. Too few = no section-level delivery benefit.

## Token Budget Competition

Guidelines compete for space in the agent's context window:

1. SmartGuidelines tries **section-level delivery** first (matched H2 sections only)
2. If over budget, lower-scoring guidelines are **demoted** (removed from context)
3. Demoted guidelines appear in `budgetMetadata.demotedGuidelines` with `description` + `sections`
4. Fetch specific sections on demand: `guideline_read(id, header: "Section Name")`

**Shorter, focused guidelines survive budget cuts.** A 300-word guideline with strong first-paragraph keywords outcompetes a 1,500-word guideline with a vague intro.

## Constraint Strength (RFC 2119)

Write keywords inline. The system auto-infers constraint tags at save time.

| Keyword | Synonyms | Tag | Meaning |
|---------|----------|-----|---------|
| **MUST** | REQUIRED, SHALL | `<HARD_CONSTRAINT>` | Non-negotiable. Violation = failure. |
| **MUST NOT** | SHALL NOT | `<HARD_CONSTRAINT>` | Absolute prohibition. |
| **SHOULD** | RECOMMENDED | `<BEST_PRACTICE>` | Strong default. Override with reasoning. |
| **MAY** | OPTIONAL | `<REFERENCE>` | Agent discretion. |

Every constraint gets a rationale: "**MUST** include unsubscribe link — CAN-SPAM requires it."

### Language that triggers auto-inference

| Detected | Level |
|----------|-------|
| "MUST", "REQUIRED", "Never...", "Prohibited:" | Hard |
| "SHOULD", "Recommended:", "Prefer..." | Soft |
| "MAY", "FYI:", "Note:", "For reference:" | Reference |

## Contrasted Examples

Show GOOD / BAD / TARGET side by side. The AI calibrates from examples faster than rules.

```
TOO FORMAL (avoid):
"Dear Mr. Johnson, I hope this correspondence finds you well..."

TARGET TONE:
"Hi David — I noticed Acme recently expanded into healthcare..."
```

## Tags

2-5 tags per guideline. At least one audience tag + one domain tag:

- **Audience:** `sales`, `marketing`, `cs`, `product`, `engineering`, `ops`
- **Domain:** `outbound`, `inbound`, `email`, `slack`, `sms`, `linkedin`
- **Stage:** `prospecting`, `qualification`, `demo`, `proposal`, `renewal`
- **Compliance:** `compliance`, `legal`, `privacy`

## Cross-References

Reference other guidelines by name, don't duplicate:

```
## Qualification Flow
Check ICP fit against the tier table in `icp-definitions`.
```

## Quality Warnings (Automated)

| Warning | Trigger | Fix |
|---------|---------|-----|
| `NO_SECTIONS` | No `##` headers | Add H2 headers for every major topic |
| `TOO_LONG` | >1,200 words | Split into focused guidelines |
| `TOO_SHORT` | <50 words | Add more substance |
| `NO_EXAMPLES` | No examples in >150 words | Add GOOD/BAD/TARGET examples |
| `WEAK_CONSTRAINTS` | No RFC 2119 keywords | Add MUST/SHOULD/MAY with rationales |

## Updating Guidelines

```
guideline_update({
  id: "{guideline_id}",
  updateMode: "section",
  sectionHeader: "Tone",
  value: "Confident, direct, and helpful.",
  historyNote: "Refined tone based on Q1 results"
})
```

Modes: `replace` (full), `section` (one section), `append` (end), `appendToSection`. Always include `historyNote`. Always show the proposed change to the user before executing.

## Verify After Creating

Ask the user: "Should I test whether this guideline routes correctly?" Then call:

```
ai_smart_guidelines({ message: "the topic this guideline covers" })
```

If the guideline doesn't appear, check: first-paragraph keywords, tags, section headers.

## Token Budget Guide

| Guideline Type | Target Words | Target Sections | Notes |
|---|---|---|---|
| Brand Voice | 300-500 | 3-4 (Tone, Vocabulary, Examples, Anti-patterns) | 2-3 contrasted examples |
| Email Templates | 400-600 | By template type (Cold, Follow-up, Break-up) | 1 example per type |
| ICP / Qualification | 200-400 | Criteria table + routing flow | 1 table per tier |
| Compliance / Legal | 200-300 | MUST rules + prohibited actions | No examples needed |
| Product Knowledge | 500-800 | By feature or use case | Use cross-references for deep docs |
| Sales Playbook | 400-700 | By stage (Discovery, Demo, Proposal) | 1-2 examples per stage |

## Anti-Patterns

| Anti-Pattern | Problem | Fix |
|---|---|---|
| "Be professional and helpful" | Too vague — AI already does this | Delete it. Adds nothing. |
| 2,000-word guideline with 15 sections | Everything selected = nothing prioritized | Split into 3-4 focused guidelines |
| Pasting entire blog posts as guidelines | Huge token cost, low signal density | Summarize to rules + 1-2 examples |
| Duplicating rules across guidelines | Token waste, contradictions over time | Use cross-references by name |
| No markdown headers | No section-level delivery possible | Add `##` headers for every major topic |
| Examples without labels | AI can't tell good from bad | Always label: "GOOD:", "BAD:", "TARGET:" |
| "Follow all company policies" | Circular — the AI is reading policies to learn them | Be specific about which policies |
| Flat walls of prose | Hard to scan, low keyword density | Use headers, bullets, and tables |
