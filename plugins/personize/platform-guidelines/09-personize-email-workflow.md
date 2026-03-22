# personize-email-workflow

**Description:** Step-by-step workflow for drafting governed, personalized emails — cold outreach, follow-ups, and replies. Covers the complete sequence: governance fetch, entity context assembly, writing with constraint awareness, presenting for review, storing what was generated, and capturing feedback as governance learnings. Use when the user asks to write, draft, compose, or send any email to a known contact.

**Tags:** `personize:skill`, `personize:skill:generation`, `personize:skill:workflow`, `personize:skill:email`

---

Step-by-step workflow for drafting governed, personalized emails. Apply when the user asks to write, draft, compose, or send any email — cold outreach, follow-up, check-in, proposal, or reply — to a contact stored in Personize memory.

## Step 1: Fetch Governance

```
ai_smart_guidelines({
  message: "cold outbound email to prospect",
  tags: ["email", "outbound"],
  mode: "fast"
})
```

Note the `<HARD_CONSTRAINT>` rules: word limits, required elements (CTA, unsubscribe), prohibited content. These are non-negotiable.

## Step 2: Fetch Entity Context

```
memory_digest({
  email: "{contact email}",
  type: "Contact",
  token_budget: 2000,
  include_properties: true,
  include_memories: true
})
```

Note: deal stage, pain points, champion, recent activity, workspace issues, previous emails sent. If a previous email was sent, **MUST** reference it — because repeating the same angle signals you didn't listen.

For additional depth on a specific topic:
```
memory_recall_pro({ query: "previous emails and communication history", email: "{contact email}", mode: "fast" })
```

## Step 3: Generate the Email

Using governance + memory context:

**MUST** include a personalized opening referencing a specific fact from memory — because "Hi Sarah — I noticed Meridian's SOC2 evaluation timeline..." outperforms "Hi, I wanted to reach out about our product..."

**MUST** include exactly one CTA matching governance rules — because multiple asks confuse the reader and reduce response rates.

**MUST** stay within the word limit specified by governance — because exceeding channel constraints (150 words cold, 200 follow-up) measurably reduces engagement.

**MUST NOT** reference facts not in the context — because invented details destroy credibility when the recipient knows their own situation.

## Step 4: Present for Review

Show the draft to the user. Briefly note which governance rules were applied and which memory facts were referenced. This builds trust in the system.

## Step 5: Store What Was Generated

**MUST** call `memory_store_pro` after the draft is shown — because this closes the feedback loop.

```
memory_store_pro({
  content: '{"action": "Drafted email", "subject": "{subject}", "type": "{cold|follow-up|reply}", "angle": "{main angle}", "cta": "{the ask}", "channel": "email", "actor": "claude"}',
  email: "{contact email}",
  collectionIds: ["{workspace_collection_id}"],
  tags: ["generated", "email", "source:claude"],
  enhanced: true
})
```

## Step 6: Capture Feedback

If the user comments on the output ("that tone worked better", "don't mention competitors"):

```
guideline_update({
  id: "{relevant guideline id}",
  updateMode: "appendToSection",
  sectionHeader: "{relevant section}",
  value: "\n\n**Learning ({date}):** {the feedback}",
  historyNote: "Learning from {contact} email"
})
```

**SHOULD** suggest updating governance when feedback is generalizable — because one insight can improve every future email across every agent.
