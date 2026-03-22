# personize-template-playbook

**Description:** Starter template for creating a sales playbook governance guideline with stage-specific rules (Discovery, Demo, Proposal, Renewal), objection handling framework, contrasted examples, and completion criteria. Use when helping a user create sales process rules, deal stage guidance, or outbound playbooks.

**Tags:** `personize:skill`, `personize:skill:governance`, `personize:skill:template`, `personize:skill:sales`

---

Starter template for creating a sales playbook governance guideline. Use when a user asks to create sales process rules, stage-specific guidance, deal management playbooks, or objection handling frameworks. This template follows all authoring standards.

## How to Use This Template

1. Ask the user: "Walk me through your sales stages. What does a rep do at each stage? What should they never do? Any pricing or discount rules?"
2. Replace all `[bracketed]` content with their answers
3. Create with `guideline_create`, verify routing with `ai_smart_guidelines({ message: "sales outreach demo follow-up" })`

## The Template

Create with:
```
guideline_create({
  name: "sales-playbook",
  description: "Stage-specific sales rules for [company] — what to say, avoid, and how to advance deals from discovery through renewal",
  tags: ["sales", "outbound", "playbook", "qualification"],
  value: "[paste the content below]"
})
```

### Content

```
Stage-specific sales rules for [company]. Apply when generating sales content, preparing for calls, or advising on deal strategy. **MUST** check prospect's deal stage in memory before generating any sales content. Cross-reference `icp-definitions` for tier.

## Discovery
Goal: Understand pain, budget, timeline, decision process.
**MUST** ask about their current workflow — because understanding pain drives everything.
**MUST NOT** pitch product features during discovery — because premature pitching kills trust.
**SHOULD** reference specific facts about their company from memory.

GOOD: "I noticed [Company] recently expanded the sales team. How has that affected your outbound process?"
BAD: "Let me tell you about our AI-powered features..."

## Demo / Evaluation
**MUST** tailor to their stated pain points from memory — because generic demos waste everyone's time.
**MUST** send follow-up within 24 hours with summary + next steps — because momentum dies after 48 hours.
**MUST NOT** demo features they haven't expressed interest in.

## Proposal / Negotiation
**MUST** include a relevant case study or metric — because proof for similar companies is the strongest closer.
**MUST NOT** discount more than [X]% without manager approval — because ad-hoc discounting erodes pricing integrity.
**SHOULD** address their specific objections from memory proactively.

## Renewal
**MUST** reference usage data and value delivered — because renewal justification requires evidence.
**MUST NOT** surprise with pricing changes — because surprise pricing destroys trust.

## Objection Handling
| Objection | Framework |
|-----------|-----------|
| "Too expensive" | Anchor to ROI: "[Similar company] saw [X]% improvement" |
| "Using [competitor]" | Don't trash-talk. Ask what's working and what's not. |
| "Not the right time" | Offer async value. Set specific follow-up date. |
| "Need internal approval" | Offer to prep materials. Ask what matters to decision maker. |

**MUST NOT** pressure prospects who say "not now" — because forced urgency burns relationships.
**SHOULD** always set a specific follow-up date — because "I'll circle back" means never.

## Completion Criteria
Sales content MUST: match prospect's deal stage from memory, follow stage rules above, reference ≥1 fact from memory, follow tone from `brand-voice`, include a clear next step.
```
