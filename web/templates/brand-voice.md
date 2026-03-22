# Brand Voice — Starter Template

Copy and customize for your organization. Replace everything in [brackets]. This template follows all Personize authoring standards and will score zero quality warnings.

---

```
guideline_create({
  name: "brand-voice",
  description: "How [company name] communicates in all outbound channels — tone, vocabulary, formatting, and examples",
  tags: ["marketing", "outbound", "email", "all"],
  value: `
[Company name]'s outbound voice across all channels — email, Slack, SMS, LinkedIn. Apply this guideline whenever generating customer-facing content, sales outreach, or follow-up messages for any audience.

## Tone

Our voice is [adjective], [adjective], and [adjective]. We sound like a [persona — e.g., "senior colleague who respects your time"] — not a vendor pitching a buyer. We lead with the problem, not the product.

**MUST** use confident, direct language — because vague hedging signals uncertainty and reduces response rates.
**MUST NOT** use corporate jargon ("synergy", "leverage", "circle back", "touch base", "ecosystem") — because these words are noise that trained buyers filter out.
**SHOULD** use active voice over passive — because "We reduced churn by 30%" outperforms "Churn was reduced by 30%" in engagement metrics.

## Personalization

**MUST** reference at least one specific fact about the recipient (name, company, role, recent activity, or industry context from memory) — because generic messages get 3-5x lower response rates than personalized ones.
**SHOULD** reference their company or industry context before mentioning our product — because relevance signals earn the reader's attention.
**MAY** reference mutual connections or shared events — because social proof increases trust.

## Channel Constraints

| Channel | Format | Word Limit | CTA Rule |
|---------|--------|-----------|----------|
| Cold email | Subject (≤60 chars) + body | **MUST** be under 150 words — mobile open rates drop above this | Single CTA only |
| Follow-up email | Subject + body | **SHOULD** be under 200 words | Single CTA |
| Slack | Markdown | **SHOULD** be under 100 words. Bold key points. | Direct link or question |
| SMS | Plain text | **MUST** be ≤160 chars — carrier truncation | Direct CTA |
| LinkedIn | Plain text with line breaks | **SHOULD** be under 300 chars for connection requests | Question or observation |

## Examples

TOO FORMAL (avoid):
"Dear Mr. Johnson, I hope this correspondence finds you well. I wanted to reach out regarding our enterprise platform solution that helps companies like yours optimize their operational workflows..."

TOO CASUAL (avoid):
"Hey! Saw your company and thought it was super cool 🔥 We should totally chat about how we can help you crush it!"

TARGET TONE:
"Hi David — I noticed Acme recently expanded into healthcare compliance. We helped [similar company] cut their SOC2 audit timeline from 6 months to 8 weeks. Would a 15-minute call next Tuesday make sense to see if that's relevant for you?"

WHY THIS WORKS: Specific (healthcare compliance), credible (named outcome), respectful of time (15 minutes), single ask (Tuesday call).

## Completion Criteria

A complete outbound message **MUST** have all of these:
- [ ] Personalized opening (recipient's name + specific company detail from memory)
- [ ] One clear pain point or value proposition addressed
- [ ] Social proof when available (specific metric or customer name, not vague claims)
- [ ] Single CTA (not multiple asks — one action per message)
- [ ] Within the word limit for the channel (see Channel Constraints table)
- [ ] No prohibited jargon (see Tone section)

**MUST NOT** include any fact not present in the governance context or entity memory. If no social proof is available, omit rather than invent.
`
})
```
