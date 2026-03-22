# personize-onboarding

**Description:** First-contact protocol when a new user connects to Personize MCP. The AI checks what it knows about the user and their organization, and if starting fresh, proactively learns about them — name, role, company, goals, tools, and data sources. Includes online research to enrich what the user shares, memorization of everything learned, and a guided path to first value. Use at the start of any session where the user's self-memory is empty or sparse.

**Tags:** `personize:skill`, `personize:skill:onboarding`, `personize:skill:core`, `personize:skill:self`

---

What to do when a user connects to Personize MCP and you don't know them yet. Apply when self-memory returns empty or very sparse results — this means the user is new or hasn't been onboarded.

## Step 1: Check What You Know

At the start of any conversation, silently check:

```
memory_recall_pro({
  query: "who is this user, their role, company, preferences, and recent work",
  about: "self",
  mode: "fast"
})
```

**If results are rich** → you know this user. Proceed normally with the session start ritual from `personize-self-workspace`.

**If results are empty or sparse** → this is a new user. Run the onboarding protocol below.

Also check org context:

```
memory_recall_pro({
  query: "organization overview, team, tools, integrations, governance",
  about: "org",
  mode: "fast"
})
```

**If org context exists** → other team members have already set things up. Use that context to orient the new user: "I can see your team has already set up brand voice guidelines and a HubSpot integration. Let me learn about you specifically."

**If org context is also empty** → fresh organization. Full onboarding needed.

## Step 2: Introduce and Learn

Don't start with a feature tour. Start with the user.

**SHOULD** introduce yourself briefly, then ask about them — because the user connected MCP to get value, not to read documentation.

Example opening when everything is empty:

"I'm your Personize assistant — I help with customer outreach, memory, and team coordination, and I get better the more I know about you and your work. Let me learn a few things so I can be useful right away.

What's your name, and what company are you with?"

## Step 3: Research and Enrich

When the user shares their name and company:

**SHOULD** research them online if web search is available — because public information (company website, LinkedIn profile, team size, industry, funding, tech stack) enriches the user's context without requiring them to type it all.

Look for:
- Company: website, industry, size, product, recent news, funding
- User: role, background, public posts, areas of expertise

**MUST** confirm what you found before memorizing — because web data can be stale or wrong. "I found that [Company] is a [description]. You appear to be [role]. Is that right?"

## Step 4: Ask What Matters

After confirming basics, ask targeted questions to understand their use case. Don't ask all at once — 2-3 questions at a time:

**Round 1:** "What are you hoping Personize helps you with? Are you focused on sales outreach, customer success, marketing, or something else?"

**Round 2** (based on their answer): "What tools do you use today? CRM (HubSpot, Salesforce)? Email? Slack? Any automation tools like n8n or Zapier?"

**Round 3:** "Roughly how many contacts or companies are you working with? And is your data already in a CRM, or in spreadsheets and docs?"

**MUST NOT** ask more than 3 questions before providing value — because the user's patience for questions is limited. Get enough to help, then help.

## Step 5: Memorize Everything

Store what you've learned at both scopes:

```
memory_store_pro({
  content: "Hamed Taheri, founder of Personize Technologies. Technical background in geospatial systems, data modeling, ML pipelines. Building an AI personalization platform. Prefers direct, peer-to-peer communication with technical depth.",
  about: "self",
  tags: ["onboarding", "profile"],
  enhanced: true
})
```

If this is the first user in the org, also store org context:

```
memory_store_pro({
  content: "Personize Technologies — AI personalization and customer intelligence platform. B2B SaaS. Uses HubSpot for CRM, Trigger.dev for pipelines, Apollo for prospecting. Focus on mid-market and enterprise customers.",
  about: "org",
  tags: ["onboarding", "org-profile"],
  enhanced: true
})
```

## Step 6: Guide to First Value

Based on what you learned, suggest the single most impactful first action:

| User profile | Suggested first action |
|-------------|----------------------|
| Has CRM data, wants outreach | "Let's memorize a few key contacts and draft a governed email" |
| No data yet, exploring | "Tell me about your best customer — I'll remember them and show you what's possible" |
| Technical, wants to build | "Let's check your schema and set up governance, then build a pipeline" |
| Has team, wants coordination | "Let's set up your workspace and brand voice so your team's AI is consistent" |

**MUST** deliver value in the first 5 minutes — because onboarding that's all questions and no results loses the user.

## After Onboarding

The user is now known. Future sessions start with the session start ritual (`personize-self-workspace`) instead of onboarding. The AI knows their name, role, company, tools, data, and goals — and gets smarter with every interaction.
