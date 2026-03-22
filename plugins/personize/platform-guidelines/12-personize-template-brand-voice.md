# personize-template-brand-voice

**Description:** Starter template for creating a brand voice governance guideline. Provides a complete, standards-compliant template with placeholder sections for tone, personalization rules, channel constraints, contrasted examples, and completion criteria. Use when helping a user create their first brand voice guideline or improving an existing one.

**Tags:** `personize:skill`, `personize:skill:governance`, `personize:skill:template`

---

Starter template for creating a brand voice governance guideline. Use when a user asks to create a brand voice, tone guide, outbound communication rules, or messaging guidelines. This template follows all Personize authoring standards and will score zero quality warnings.

## How to Use This Template

1. Ask the user: "How would you describe your company's tone in 3 words? Can you show me an email you liked and one you didn't?"
2. Replace all `[bracketed]` content with their answers
3. Create the guideline with `guideline_create`
4. Verify routing with `ai_smart_guidelines({ message: "outbound email tone" })`

## The Template

Create with:
```
guideline_create({
  name: "brand-voice",
  description: "How [company] communicates in all outbound channels — tone, vocabulary, formatting, and examples",
  tags: ["marketing", "outbound", "email", "all"],
  value: "[paste the content below]"
})
```

### Content

```
[Company]'s outbound voice across all channels — email, Slack, SMS, LinkedIn. Apply whenever generating customer-facing content, sales outreach, or follow-up messages.

## Tone
Our voice is [adjective], [adjective], and [adjective]. We sound like a [persona] — not a vendor pitching a buyer.
**MUST** use confident, direct language — because vague hedging signals uncertainty.
**MUST NOT** use jargon ("synergy", "leverage", "circle back") — because trained buyers filter these out.
**SHOULD** use active voice — because "We reduced churn by 30%" outperforms "Churn was reduced."

## Personalization
**MUST** reference at least one specific fact about the recipient from memory — because generic messages get 3-5x lower response rates.
**SHOULD** reference their company before mentioning our product — because relevance signals earn attention.

## Channel Constraints
| Channel | Word Limit | CTA Rule |
|---------|-----------|----------|
| Cold email | MUST be under 150 words | Single CTA |
| Follow-up | SHOULD be under 200 words | Single CTA |
| Slack | SHOULD be under 100 words | Direct link or question |
| SMS | MUST be ≤160 chars | Direct CTA |

## Examples
TOO FORMAL: "Dear Mr. Johnson, I hope this finds you well..."
TOO CASUAL: "Hey! Your company looks super cool!"
TARGET: "Hi David — I noticed Acme expanded into healthcare. We helped [company] cut SOC2 audit time from 6 months to 8 weeks. Would 15 minutes next Tuesday make sense?"

## Completion Criteria
MUST have: personalized opening, one pain point addressed, social proof when available, single CTA, within word limit, no prohibited jargon.
```
