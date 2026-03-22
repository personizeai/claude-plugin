# Sales Playbook — Starter Template

Copy and customize. Replace everything in [brackets]. This template follows all Personize authoring standards and will score zero quality warnings.

---

```
guideline_create({
  name: "sales-playbook",
  description: "Stage-specific sales rules for [company name] — what to say, what to avoid, how to move deals forward at each stage from discovery through renewal",
  tags: ["sales", "outbound", "playbook", "qualification"],
  value: `
Stage-specific sales conversation rules for [company name]. Apply whenever generating sales content, preparing for a call, or advising on deal strategy. **MUST** check the prospect's deal stage in memory before generating any sales content. Cross-reference ICP tier from \`icp-definitions\`.

## Discovery

Goal: Understand pain, budget, timeline, decision process. Do NOT pitch.

**MUST** ask open-ended questions about their current workflow — because understanding pain drives everything downstream.
**MUST NOT** pitch product features during discovery — because premature pitching kills trust and shortens conversations.
**SHOULD** reference specific facts about their company from memory — because it shows preparation and respect for their time.

GOOD discovery opener:
"I noticed [Company] recently expanded the sales team from 10 to 25. How has that affected your outbound process?"

BAD discovery opener:
"Let me tell you about our platform's AI-powered features..."

## Demo / Evaluation

Goal: Show value, build champion, identify blockers.

**MUST** tailor the demo to their stated pain points from Discovery notes in memory — because generic demos waste everyone's time.
**SHOULD** include ROI framing specific to their industry and company size — because "companies like yours see X" is more credible than abstract claims.
**MUST NOT** demo features they haven't expressed interest in — because feature overload overwhelms and delays decisions.
**MUST** send a follow-up within 24 hours summarizing what was discussed and specific next steps — because momentum dies after 48 hours.

## Proposal / Negotiation

Goal: Close the deal, handle objections, prove ROI.

**MUST** include a case study or metric relevant to their industry — because proof of outcomes for similar companies is the strongest closer.
**SHOULD** reference their champion by name and their stated timeline from memory — because it signals you've been listening.
**MUST NOT** discount more than [X]% without manager approval — because ad-hoc discounting erodes pricing integrity.
**SHOULD** address their specific objections from memory proactively — because surfacing concerns first shows confidence.

## Renewal

Goal: Retain, expand, build advocacy.

**MUST** reference usage data and value delivered — because renewal justification requires evidence, not relationship.
**SHOULD** propose expansion based on observed usage patterns — because data-driven upsell converts [X]x better than generic upgrades.
**MUST NOT** surprise the customer with pricing changes — because surprise pricing destroys trust faster than any product issue.

## Objection Handling

| Objection | Framework | Example |
|-----------|-----------|---------|
| "Too expensive" | Anchor to ROI, not price | "Companies similar to yours saw [X]% improvement in [metric] — the ROI typically covers the cost in [N] months." |
| "Using [competitor]" | Don't trash-talk. Explore gaps. | "What's working well with [competitor]? And what would you change if you could?" |
| "Not the right time" | Understand timeline. Offer async value. | "Completely fair. Would it be helpful if I sent our [benchmark report] so you have it when timing works? When should I follow up?" |
| "Need internal approval" | Arm the champion. | "Happy to put together a one-pager your team can review. What matters most to [decision maker]?" |

**MUST NOT** pressure a prospect who says "not now" — because forced urgency burns the relationship.
**SHOULD** always set a specific follow-up date — because "I'll circle back" means never.

## Completion Criteria

Any sales-related content **MUST**:
- [ ] Match the prospect's current deal stage (from memory)
- [ ] Follow the stage-specific rules above
- [ ] Reference at least one fact from entity memory
- [ ] Follow tone from \`brand-voice\` guideline
- [ ] Include a clear next step
`
})
```
