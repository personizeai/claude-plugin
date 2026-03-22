# Recipe: Set Up First Governance Guidelines

## When to use
User is new to Personize and needs to establish organizational rules.

## Steps

### 1. Check what exists
```
guideline_list()
```
If empty, suggest the three essential guidelines. If some exist, audit what's missing.

### 2. The three essentials

**Start here — in this order:**

1. **Brand Voice** — how your outbound communication sounds
2. **ICP Definition** — who your ideal customers are (tiers)
3. **Communication Rules** — compliance and channel-specific constraints

### 3. Guide the user through each

For each guideline, ask the user targeted questions:

**Brand Voice:** "How would you describe your company's tone in 3 words? Can you show me an email you liked and one you didn't?"

**ICP:** "Who's your best customer? What makes them a good fit — company size, industry, role, revenue?"

**Communication Rules:** "Are there things your team should never say? Any compliance requirements (CAN-SPAM, GDPR)? Word limits?"

### 4. Create using authoring standards

See `reference/governance-authoring.md` for the full standards. Key points:
- First paragraph: WHAT + WHEN (drives embedding score)
- `##` headers for every section (enables section-level delivery)
- MUST/SHOULD/MAY with rationales
- Contrasted examples (GOOD/BAD/TARGET)
- 300-800 words, 3-6 sections
- kebab-case name, 2-5 tags

Use the templates in `templates/` as starting points.

### 5. Verify routing

After creating each guideline:
```
ai_smart_guidelines({ message: "the topic this guideline covers" })
```
Confirm it appears in results. If not: check first-paragraph keywords, tags, section headers.

### 6. Test end-to-end

Ask the user to try: "Draft a cold email to {someone they know}" and verify:
- Governance was fetched and applied
- Tone matches the brand voice
- ICP tier was considered
- Communication rules were followed
