# ICP Definition — Starter Template

Copy and customize. Replace everything in [brackets]. This template follows all Personize authoring standards and will score zero quality warnings.

---

```
guideline_create({
  name: "icp-definitions",
  description: "Ideal Customer Profile tiers for [company name] — who to prioritize, who to nurture, and who to disqualify in outbound and qualification workflows",
  tags: ["sales", "icp", "qualification", "outbound"],
  value: `
Ideal Customer Profile tiers for [company name]. Use when qualifying leads, prioritizing outreach, personalizing messaging, or deciding whether to invest time in a prospect. **MUST** check ICP fit before any outbound sequence or demo scheduling.

## Tier 1 — Best Fit

| Criteria | Value |
|----------|-------|
| Industry | [e.g., B2B SaaS, Fintech, Healthcare Tech] |
| Company size | [e.g., 100-500 employees] |
| Revenue | [e.g., $5M+ ARR] |
| Buyer role | [e.g., VP Sales, Head of Marketing, RevOps Lead] |
| Buy signals | [e.g., Active outbound motion, recently hired SDRs, using competitor X] |

**Action:** **MUST** route to AE immediately with full context from memory — because Tier 1 prospects convert at [X]x the rate of Tier 2.
**SHOULD** personalize heavily using memory context — because Tier 1 deals justify the time investment.

GOOD qualification note:
"Tier 1: 200-person SaaS, VP Sales, active outbound with Outreach.io, evaluating alternatives to [competitor]. Route to AE with full context."

BAD qualification note:
"Looks like a good fit." (No tier, no criteria, no action.)

## Tier 2 — Good Fit

| Criteria | Value |
|----------|-------|
| Industry | [e.g., Enterprise B2B, broader tech] |
| Company size | [e.g., 500-2000 employees] |
| Revenue | [e.g., $2M-10M ARR] |
| Buyer role | [e.g., Director-level or above] |
| Signals | [e.g., Inbound inquiry, evaluating tools] |

**Action:** **SHOULD** add to nurture sequence and tag for monthly review — because these prospects often convert with longer cycles.
**MAY** schedule a discovery call if the prospect shows strong buy signals — because not every Tier 2 needs immediate AE attention.

## Tier 3 — Explore

| Criteria | Value |
|----------|-------|
| Industry | [e.g., SMB SaaS, agencies, consultancies] |
| Company size | [e.g., Under 100 employees] |
| Revenue | [e.g., Under $2M] |
| Buyer role | [e.g., Founder, solo operator] |

**Action:** **SHOULD** offer self-serve resources and content — because these accounts can grow into Tier 2 over time.
**MUST NOT** invest outbound effort beyond automated sequences — because the expected deal size doesn't justify the cost.

## Disqualified

**MUST NOT** pursue: [e.g., Government agencies, non-profits, companies under 10 employees, industries with regulatory conflicts].
**MUST** politely decline and suggest a referral if appropriate — because a good decline preserves the relationship for when they grow.

## Qualification Flow

1. Check ICP fit against the tier tables above
2. If Tier 1 → route to AE with full context from \`memory_digest\`. **MUST** include deal stage, pain points, and champion.
3. If Tier 2 → add to nurture. Tag for monthly review. Note the qualifying criteria.
4. If Tier 3 → self-serve resources. Monitor for signals that could upgrade them.
5. If Disqualified → politely decline. Record the reason in memory.

Cross-reference: After ICP classification, apply the appropriate outreach stage from \`sales-playbook\`.
`
})
```
