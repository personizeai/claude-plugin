# Getting Started with Personize + Claude

Six levels — from first contact to production-grade AI operations. Each builds on the previous. Start at Level 1, skip to whatever matches your ambition.

**Time to first value: 5 minutes.**

---

## Prerequisites

- A Personize account at [app.personize.ai](https://app.personize.ai)
- An API key (`sk_live_...`) from Settings → API Keys

---

## Level 1: Connect + Remember + Recall (5 minutes)

*Connect Claude to Personize. Memorize your first contact. See the memory persist.*

### Connect

**Claude Web (claude.ai):**
```
Settings → Integrations → Add MCP Server
URL: https://agent.personize.ai/mcp/sse?organizationId=org_YOUR_ORG
Client ID: 1oe3h50chvlddca1110ncmr7bg
```

**Cowork / Code:**
```bash
export PERSONIZE_API_KEY="sk_live_YOUR_KEY"
# Cowork: Plugins → "+" → Add from GitHub → personizeai/claude-plugin
# Code:   claude plugin add github:personizeai/claude-plugin
```

### Remember

Say to Claude:

> "Remember that Sarah Chen at Meridian Health is VP of Operations, evaluating us for SOC2-compliant infrastructure. She prefers email over calls, her champion is Jake who's going on parental leave in April, and the deal is in technical evaluation with a $50k budget."

Claude calls `memory_store_pro`. Sarah's profile is created with AI-extracted properties.

### Recall

> "What do we know about Sarah at Meridian Health?"

Claude calls `memory_digest`. Returns the full profile — role, company, deal stage, budget, champion, preferences. Everything you just told it, structured and queryable.

### Close the loop

> "Draft a check-in email to Sarah."

Claude calls `ai_smart_guidelines` (governance — if you have guidelines set up) + `memory_digest` (Sarah's context) → writes a personalized email → calls `memory_store_pro` to record what was generated.

Next session, Claude knows the email was sent. The loop is closed.

**What you've proven:** Memory persists. Recall works. The feedback loop closes.

---

## Level 2: Set Up Governance (10 minutes)

*Teach Claude your organization's rules. Every output follows them from now on.*

### Create your brand voice

> "Create a governance guideline called 'Brand Voice' with this content:
>
> ## Tone
> Confident, direct, specific. Expert operator who cares about outcomes, not buzzwords.
>
> ## Do
> - Reference specific facts about the recipient
> - Include a clear, single CTA
> - Keep emails under 150 words
> - Use the prospect's first name
>
> ## Don't
> - Use corporate jargon ("synergy", "leverage", "circle back")
> - Make claims not supported by data
> - Mention competitor pricing
> - Include multiple CTAs
>
> Tag it with 'outbound' and 'email'."

Claude calls `guideline_create`. The guideline is now available to every AI interaction across your org.

### Create your ICP definition

> "Create a guideline called 'ICP Definitions' with tiers:
>
> ## Tier 1 — Best Fit
> Mid-market B2B SaaS, 100-500 employees, $5M+ revenue. VP Sales, Head of Marketing, or RevOps lead. Active outbound motion.
>
> ## Tier 2 — Good Fit
> Enterprise B2B, 500-2000 employees. Inbound + outbound blend. Director-level or above.
>
> ## Tier 3 — Explore
> SMB SaaS under 100 employees. Founder-led sales. Early-stage.
>
> Tag it with 'sales' and 'icp'."

### Verify governance works

> "Draft a cold email to Sarah at Meridian Health."

Claude now fetches the Brand Voice guideline AND Sarah's memory before writing. The output follows your tone rules, references specific facts about Sarah, and keeps under 150 words. Compare this to what Claude writes without governance — the difference is immediately visible.

**What you've proven:** Governance constrains output. One set of rules, enforced everywhere.

---

## Level 3: Batch Memorize Your Data (15 minutes)

*Populate Personize with real data from your CRM, call transcripts, or product analytics.*

### Install the CLI

```bash
npm install -g @personize/cli
export PERSONIZE_API_KEY="sk_live_YOUR_KEY"
personize doctor    # verify connection
```

### Discover your schema

```bash
personize collections list --format json
```

This shows all collections and their properties — what Personize expects for each entity type. Use this to map your data correctly.

### Batch memorize a CRM export

```bash
# Simplest — auto-detect column mapping
personize memory batch \
  --source "HubSpot Export" \
  --file ./contacts.csv \
  --entity-type contact \
  --dry-run              # preview mapping before executing
```

The `--dry-run` flag shows you the field mapping — which CSV columns map to which Personize collection properties, and whether AI extraction is enabled for each field.

**If your CSV columns don't match Personize property names**, use inline flags:

```bash
personize memory batch \
  --source "HubSpot Export" \
  --file ./contacts.csv \
  --entity-type contact \
  --email-field "email_address" \
  --collection-name "Sales" \
  --extract-from "notes,call_summary" \
  --dry-run
```

Or use a mapping file for full per-field control:

```bash
personize memory batch \
  --source "HubSpot Export" \
  --file ./contacts.csv \
  --entity-type contact \
  --mapping-file ./mapping.json \
  --dry-run
```

See the Batch Pipeline skill for the mapping file format and all available flags.

**The key decision: `extractMemories` per field.**

| CSV column | Personize property | Collection | extractMemories | Why |
|-----------|-------------------|------------|-----------------|-----|
| email | *(identifier)* | — | — | Used to match/create the entity |
| first_name | First Name | Standard | **false** | Structured value — store as-is |
| company | Company | Standard | **false** | Structured value |
| deal_stage | Deal Stage | Sales | **false** | Options value (Discovery/Demo/Proposal) |
| annual_revenue | ARR | Sales | **false** | Number — store directly |
| notes | Notes | Sales | **true** | Rich text — AI extracts pain points, timeline, budget |
| call_summary | *(free-form memory)* | — | **true** | AI extracts insights, sentiment, action items |

- **extractMemories: false** → value stored exactly as provided. Use for structured data: names, stages, scores, dates, booleans.
- **extractMemories: true** → AI reads the text and extracts structured properties from it. Use for notes, descriptions, transcripts, feedback — any field where meaning is embedded in prose.

Review the mapping. Remove `--dry-run` to execute. The CLI handles rate limiting and reports progress.

### Memorize meeting notes (individual files)

In Claude Cowork:

> "Go through the files in my /Sales/call-notes/ folder. For each file, identify the contacts mentioned and memorize the key details into Personize."

Or via CLI:
```bash
for f in ./call-notes/*.md; do
  email=$(grep -oP '[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+' "$f" | head -1)
  [ -n "$email" ] && personize memory memorize \
    --content "$(cat "$f")" --email "$email" --tier pro -q
done
```

### Verify data is in memory

> "What do we know about john@acme.com?"

You should see everything from the CRM + the call notes combined into one entity profile.

**What you've proven:** Personize ingests data from any source. Your 500 (or 5,000) contacts now have persistent, AI-queryable memory.

---

## Level 4: Shared Workspaces (20 minutes)

*Turn entities into collaborative spaces where multiple agents and humans coordinate — the patient-chart pattern.*

### Understand the workspace

The workspace is a locked Personize **collection** with 11 system properties: Context, Updates, Tasks, Notes, Issues, Decisions, Messages Sent, Monitors, Alerts, Reports, and Participants. Multiple contributors write to the same entity record. Nobody orchestrates — the record IS the coordination.

### Discover (or create) the workspace collection

```bash
personize collections list --format json
```

Look for the Workspace collection. Note its **collection ID** — you'll need it for contributions.

### Contribute from different perspectives

**As a CS agent — raise an issue:**

> "For Sarah at Meridian Health, add a workspace issue: Champion going on parental leave in April. No identified successor. Severity: high."

**As a product agent — log an observation:**

> "Add a workspace note for Sarah: Login frequency dropped 40% in the last 30 days. Team feature adopted in Q4 shows zero usage since February."

**As a sales agent — assign a task:**

> "Add a workspace task for Sarah: Schedule QBR prep call before Jake leaves. Owner: account-manager. Priority: high."

**Update the context (current-state summary):**

> "Update Sarah's workspace context: At-risk account. Usage declining, champion transitioning in April, QBR prep needed urgently."

### Read the combined picture

> "What's the full workspace status for Sarah at Meridian Health?"

Claude calls `memory_digest` and presents everything: the context summary, the open tasks, the product notes, the champion issue — all from different contributors, compiled into one narrative.

A CSM, a sales manager, or another AI agent reads this same workspace and gets the complete picture. Zero meetings required.

### Progressive autonomy

Start with agents that only report. As trust builds:

| Level | Agents do | You do |
|-------|----------|--------|
| **Report** | Add notes and observations | Make all decisions |
| **Suggest** | Create tasks with status "pending" | Approve before action |
| **Act + log** | Execute and record what they did | Review weekly |
| **Full autonomy** | Act within governance, escalate critical issues | Exception-based audit |

**What you've proven:** Multiple contributors collaborate on the same entity. The workspace is the coordination layer. No orchestrator needed.

---

## Level 5: Batch Execution at Scale (30 minutes)

*Find entities, generate personalized content for each, deliver, and record outcomes — across hundreds of records.*

### The scenario

"Write follow-up emails to all leads who attended our March webinar. Use each person's own context. Follow our brand voice."

### Step 1: Find the leads

```bash
personize filter --property "Tags" --contains "webinar-march-2026" --format json
```

Returns all matching contacts with their record IDs and properties.

### Step 2: Generate per entity with context + governance

```bash
personize responses \
  --steps "Write a personalized webinar follow-up email referencing what we know about this person and their company. Follow the brand voice guidelines." \
  --with-memory \
  --with-guidelines outbound,email \
  --model anthropic/claude-sonnet-4-6
```

Personize assembles governance + entity memory for each contact, runs multi-step generation, and returns the output. The `--with-memory` and `--with-guidelines` flags handle the three-layer pattern automatically.

### Step 3: For full pipeline control (SDK)

Ask Claude Code:

> "Build a pipeline that finds all contacts tagged 'webinar-march-2026', generates a personalized follow-up for each using our brand voice and their memory, saves drafts to ./drafts/, and memorizes what was generated. Include rate limiting."

Claude Code generates a TypeScript script using `@personize/sdk`:

```typescript
import { Personize } from '@personize/sdk';
import { writeFileSync } from 'fs';
const client = new Personize({ secretKey: process.env.PERSONIZE_API_KEY! });

const leads = await client.memory.filterByProperty({
  conditions: [{ propertyName: "Tags", operator: "contains", value: "webinar-march-2026" }],
});

for (const record of leads.data?.records || []) {
  // Responses API handles governance + memory + generation + memorize in one call
  const result = await client.responses.create({
    tier: 'pro',
    steps: [
      { prompt: 'Analyze: who is {{contact}}, what did they attend, what matters to them.' },
      { prompt: 'Write a personalized follow-up referencing their context. Keep under 150 words.' },
    ],
    inputs: { contact: record.email },
    personize: {
      governance: { mode: 'fast' },
      memory: { record_id: record.recordId, recall: true },
      outputs: [
        { key: 'email_subject', type: 'string' },
        { key: 'email_body', type: 'string' },
      ],
      memorize: { record_id: record.recordId, collection: 'Workspace' },
    },
  });

  // Structured outputs — no parsing needed
  const { email_subject, email_body } = result.outputs;
  writeFileSync(`./drafts/${record.email.replace('@','_')}.md`, `# ${email_subject}\n\n${email_body}`);
}
```

**What you've proven:** Personize enables batch execution across hundreds of entities — each getting full context, governed generation, and feedback loop closure. One person's morning work.

---

## Level 6: The Learning Loop (Ongoing)

*Make the system smarter over time. Feedback from batch runs and conversations evolves your governance.*

### After a batch run, review outputs

Look through the drafts in `./drafts/`. When you notice patterns:

**Something worked:**
> "Update the Brand Voice guideline: add a learning that enterprise prospects respond better to question CTAs than link CTAs."

Claude calls `guideline_update` with the learning appended to the relevant section.

**Something didn't work:**
> "Update the Sales Playbook: add a note that we SHOULD NOT mention competitor certifications in follow-ups — it triggers comparison shopping."

### Via CLI

```bash
personize guidelines learn "Enterprise prospects respond 40% better to question CTAs vs link CTAs. Add to outbound email guidelines."
```

### Why this matters

Every batch run, every A/B result, every piece of feedback becomes governance that improves ALL future generation — across every agent, every tool, every team member. The system doesn't just remember contacts; it remembers what works.

---

## Quick Reference: What Lives Where

| You want to... | Method | Level |
|----------------|--------|-------|
| Remember a contact | Say "remember that..." in Claude | 1 |
| Recall a contact | `/personize:recall sarah@co.com` | 1 |
| Draft a governed email | `/personize:generate email sarah@co.com` | 1 + 2 |
| Create brand voice rules | `/personize:guidelines create` | 2 |
| Import CRM contacts | `personize memory batch --file contacts.csv` | 3 |
| See your schema | `personize collections list` | 3 |
| Add a workspace task | `/personize:workspace task sarah@co.com "..."` | 4 |
| Check account status | `/personize:workspace status sarah@co.com` | 4 |
| Find entities by criteria | `personize filter --property X --eq Y` | 5 |
| Find lookalike records | `/personize:similar sarah@co.com` | 5 |
| Segment audience by ICP | `/personize:segment "Enterprise SaaS CTO"` | 5 |
| Generate for many entities | `personize responses --with-memory --with-guidelines` | 5 |
| Build a pipeline | Ask Claude Code to generate SDK script | 5 |
| Improve governance from results | `/personize:guidelines update` or `personize guidelines learn` | 6 |
| Inspect what AI sees | `/personize:context sarah@co.com` | Any |
| First-time setup check | `/personize:setup` | Any |

---

## Install Everything

```bash
# CLI (batch, schema, search, generation)
npm install -g @personize/cli

# SDK (for custom pipelines in Claude Code)
npm install @personize/sdk

# Skills catalog (production patterns)
npx skills add personizeai/personize-skills

# Set API key
export PERSONIZE_API_KEY="sk_live_YOUR_KEY"

# Verify
personize doctor
```

---

## Links

| Resource | URL |
|----------|-----|
| Dashboard | [app.personize.ai](https://app.personize.ai) |
| API Reference | [personize.ai/technical-guide](https://www.personize.ai/technical-guide) |
| CLI on npm | [@personize/cli](https://www.npmjs.com/package/@personize/cli) |
| SDK on npm | [@personize/sdk](https://www.npmjs.com/package/@personize/sdk) |
| Skills | [github.com/personizeai/personize-skills](https://github.com/personizeai/personize-skills) |
| AI Prospecting Agent | [github.com/personizeai/ai-prospecting-agent](https://github.com/personizeai/ai-prospecting-agent) |
| Research Paper | [arxiv.org/abs/2603.17787](https://arxiv.org/abs/2603.17787) |
| Plugin source | [github.com/personizeai/claude-plugin](https://github.com/personizeai/claude-plugin) |
