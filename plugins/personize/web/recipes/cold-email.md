# Recipe: Draft a Governed, Personalized Cold Email

## When to use
User asks to draft, write, or compose an email for a known contact.

## Steps

### 1. Fetch governance
```
ai_smart_guidelines({
  message: "cold outbound email to prospect",
  tags: ["email", "outbound", "sales"],
  mode: "fast"
})
```
Note the `<HARD_CONSTRAINT>` rules (word limit, required elements, prohibited content).

### 2. Fetch entity context
```
memory_digest({
  email: "{contact email}",
  type: "Contact",
  token_budget: 2000,
  include_properties: true,
  include_memories: true
})
```
Note: deal stage, pain points, champion, recent activity, workspace issues.

### 3. Generate the email
Using governance + memory context:
- Personalized opening (name + specific company detail from memory)
- One clear pain point addressed (from memory)
- Social proof if available
- Single CTA matching governance rules
- Word count under governance limit

### 4. Present for review
Show the draft. Highlight which governance rules were applied and which memory facts were referenced.

### 5. Store what was generated
After user approves (or even if showing draft):
```
memory_store_pro({
  content: '{"action": "Drafted cold email", "subject": "{subject}", "angle": "{main angle}", "cta": "{cta}", "channel": "email", "actor": "claude"}',
  email: "{contact email}",
  collectionIds: ["{workspace_collection_id}"],
  tags: ["generated", "email", "cold-outreach", "source:claude"],
  enhanced: true
})
```

### 6. Capture feedback (if given)
If the user says "that tone worked better" or "don't mention X next time":
```
guideline_update({
  id: "{relevant guideline id}",
  updateMode: "appendToSection",
  sectionHeader: "{relevant section}",
  value: "\n\n**Learning ({date}):** {the feedback}",
  historyNote: "Learning from {contact} outreach"
})
```
