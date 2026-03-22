# Personize Plugin for Claude

**Persistent customer memory, organizational governance, and workspace collaboration for Claude.**

Give Claude knowledge about your contacts, companies, and deals that persists across sessions. Every output follows your brand voice. Multiple agents and humans collaborate on shared entity records. Batch operations across thousands of records.

Works on **Claude Cowork** (desktop), **Claude Code** (IDE), and **Claude Web** (claude.ai via MCP).

**→ [Getting Started Guide](./GETTING_STARTED.md)** — 6 levels from first contact to production pipelines.

---

## Install

```bash
# CLI + SDK
npm install -g @personize/cli
export PERSONIZE_API_KEY="sk_live_YOUR_KEY"
personize doctor

# Plugin
# Cowork: Plugins → "+" → Add from GitHub → personizeai/claude-plugin
# Code:   claude plugin add github:personizeai/claude-plugin

# Skills catalog
npx skills add personizeai/personize-skills
```

**Claude Web:** Settings → Integrations → Add MCP Server → `https://agent.personize.ai/mcp/sse?organizationId=org_YOUR_ORG` (Client ID: `1oe3h50chvlddca1110ncmr7bg`)

**Claude Web + Skills:** For maximum value on claude.ai, add the MCP server above AND paste [`web/personize-mcp-skill.md`](./web/personize-mcp-skill.md) into your Project's Custom Instructions. This teaches Claude the four-layer pattern, proactive recall, governance authoring standards, and feedback loop — all using the MCP tools.

---

## Three Tiers

| Tier | When | How |
|------|------|-----|
| **MCP** (16 tools) | One entity, conversational | Claude calls tools directly in chat |
| **CLI** (`@personize/cli`) | Batch, schema, search, generation | Shell out from Cowork/Code |
| **SDK** (`@personize/sdk`) | Custom product code, pipelines | TypeScript in your codebase |

---

## Benchmark Performance

Independently validated on LoCoMo, the most rigorous long-term conversational memory benchmark:

| Metric | Personize | Best Alternative |
|--------|-----------|------------------|
| **Overall accuracy** | **74.8%** | Mem0: 64-67% |
| **Open-ended inference** | **83.6%** | Human: 75.4% |
| **Governance precision** | **92%** | — |
| **Entity isolation** | **Zero leakage** | — |

Full results: [RESEARCH.md](./RESEARCH.md) · Paper: [arxiv.org/abs/2603.17787](https://arxiv.org/abs/2603.17787)

---

## Commands

| Command | What It Does |
|---------|-------------|
| `/personize:recall {email}` | Pull full context for an entity |
| `/personize:memorize [file]` | Store entity details in memory |
| `/personize:generate {channel} {email}` | Governed, personalized content |
| `/personize:brief {emails}` | Meeting/call prep brief |
| `/personize:digest {email}` | Quick compiled summary |
| `/personize:similar {email}` | Find records similar to a seed entity |
| `/personize:segment {email\|"text"}` | Bucket records into similarity tiers |
| `/personize:workspace {action} {email}` | Manage tasks, notes, issues, context |
| `/personize:guidelines {action}` | Create/read/update governance |
| `/personize:context {email}` | Inspect full context bundle (debugging) |
| `/personize:update-property {email} {prop} {val}` | Update a property value |
| `/personize:setup` | First-time onboarding check |

---

## Skills (Auto-Fire)

| Skill | Fires When |
|-------|-----------|
| **Governed Generation** | Writing any outbound content → governance + memory + write + feedback |
| **Responses API** | SDK/API generation → steps, BYOK, client-executed tools, structured outputs |
| **Schema Discovery** | Before memorization → discovers collections + properties |
| **Workspace Coordination** | Entity collaboration → patient-chart model with tasks, notes, issues |
| **Recall Context** | Entity mentioned → proactively pulls full context |
| **Memorize Interactions** | Processing notes or data → routes MCP (single) or CLI (batch) |
| **Batch Pipeline** | Multiple entities → CLI for search, batch, generation |
| **Governance Management** | Setting up org rules → authoring standards + learning loop |

---

## The Journey

| Level | What You Learn | Time |
|-------|---------------|------|
| **1. Connect + Remember** | Memory persists, feedback loop closes | 5 min |
| **2. Governance** | Brand voice + ICPs enforced on every output | 10 min |
| **3. Batch Memorize** | Import CRM, transcripts, analytics at scale | 15 min |
| **4. Workspaces** | Multi-agent collaboration on shared entities | 20 min |
| **5. Batch Execution** | Generate for hundreds of entities in parallel | 30 min |
| **6. Learning Loop** | System gets smarter from every interaction | Ongoing |

**→ [Start the journey](./GETTING_STARTED.md)**

---

## Links

- **CLI:** [@personize/cli](https://www.npmjs.com/package/@personize/cli)
- **SDK:** [@personize/sdk](https://www.npmjs.com/package/@personize/sdk)
- **Skills:** [personizeai/personize-skills](https://github.com/personizeai/personize-skills)
- **API:** [personize.ai/technical-guide](https://www.personize.ai/technical-guide)
- **Dashboard:** [app.personize.ai](https://app.personize.ai)
- **GitHub:** [github.com/personizeai](https://github.com/personizeai)

MIT — Personize Technologies Limited
