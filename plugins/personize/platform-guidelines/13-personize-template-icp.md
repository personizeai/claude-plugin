# personize-template-icp

**Description:** Starter template for creating an Ideal Customer Profile governance guideline with tiered qualification criteria, routing actions, contrasted examples, and a qualification flow. Use when helping a user define their ICP, set up lead qualification rules, or create targeting criteria for outbound prospecting.

**Tags:** `personize:skill`, `personize:skill:governance`, `personize:skill:template`, `personize:skill:icp`

---

Starter template for creating an ICP (Ideal Customer Profile) governance guideline. Use when a user asks to define their ICP, set up qualification criteria, create targeting rules, or establish lead scoring tiers. This template follows all authoring standards.

## How to Use This Template

1. Ask the user: "Who's your best customer? What makes them a good fit — company size, industry, role, revenue? Who's a bad fit?"
2. Replace all `[bracketed]` content with their answers
3. Create with `guideline_create`, verify routing with `ai_smart_guidelines({ message: "ICP qualification" })`

## The Template

Create with:
```
guideline_create({
  name: "icp-definitions",
  description: "Ideal Customer Profile tiers for [company] — who to prioritize, nurture, or disqualify",
  tags: ["sales", "icp", "qualification", "outbound"],
  value: "[paste the content below]"
})
```

### Content

```
ICP tiers for [company]. Use when qualifying leads, prioritizing outreach, or personalizing messaging. **MUST** check ICP fit before any outbound sequence.

## Tier 1 — Best Fit
| Criteria | Value |
|----------|-------|
| Industry | [e.g., B2B SaaS, Fintech] |
| Size | [e.g., 100-500 employees] |
| Revenue | [e.g., $5M+ ARR] |
| Buyer role | [e.g., VP Sales, RevOps Lead] |
| Buy signals | [e.g., Active outbound, hired SDRs] |

**MUST** route to AE immediately with full context — because Tier 1 converts at [X]x the rate of Tier 2.

GOOD: "Tier 1: 200-person SaaS, VP Sales, evaluating alternatives. Routed to AE with full memory."
BAD: "Looks like a good fit." (No tier, no evidence, no action.)

## Tier 2 — Good Fit
| Criteria | Value |
|----------|-------|
| Industry | [e.g., Enterprise B2B] |
| Size | [e.g., 500-2000 employees] |
| Revenue | [e.g., $2M-10M ARR] |
| Buyer role | [e.g., Director-level+] |

**SHOULD** add to nurture and tag for monthly review — because these convert with longer cycles.

## Tier 3 — Explore
Size under [100] employees, revenue under [$2M]. **SHOULD** offer self-serve only.
**MUST NOT** invest outbound effort beyond automated sequences — because expected deal size doesn't justify cost.

## Disqualified
**MUST NOT** pursue: [e.g., government, non-profits, companies under 10 people].

## Qualification Flow
1. Check ICP fit against tiers above
2. Tier 1 → route to AE with `memory_digest` context
3. Tier 2 → nurture sequence, tag for review
4. Tier 3 → self-serve resources
5. Disqualified → politely decline, record reason in memory

Cross-reference: After classification, apply stage rules from `sales-playbook`.
```
