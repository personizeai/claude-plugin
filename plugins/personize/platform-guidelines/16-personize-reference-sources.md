# personize-reference-sources

**Description:** Where to find up-to-date technical details when planning or building Personize integrations — SDK documentation, API reference, CLI reference, skills catalog, sample code, and integration templates. Use when you need SDK method signatures, API endpoint parameters, CLI command syntax, or integration patterns that go beyond what the platform guidelines cover.

**Tags:** `personize:skill`, `personize:skill:reference`, `personize:skill:sdk`, `personize:skill:api`, `personize:skill:cli`

---

Where to find live technical details when building Personize integrations. Apply when you need SDK method signatures, API parameters, CLI syntax, integration templates, or sample code — information that's too detailed or too frequently updated to embed in guidelines.

## Primary References

**MUST** check these sources before writing SDK code or CLI commands — because API surfaces change and guidelines may lag behind the live documentation.

| Resource | URL | What it covers |
|----------|-----|---------------|
| **Technical Guide** | `https://www.personize.ai/technical-guide` | SDK methods, API endpoints, authentication, BYOK, responses API, complete parameter reference |
| **Skills Catalog** | `https://github.com/personizeai/personize-skills` | Production-ready skills for memory, governance, workspace, pipelines, diagnostics, signals, and more |
| **CLI on npm** | `https://www.npmjs.com/package/@personize/cli` | CLI command reference, installation, changelog |
| **SDK on npm** | `https://www.npmjs.com/package/@personize/sdk` | SDK API, TypeScript types, changelog |

## When to Fetch Live Documentation

**SHOULD** fetch from the technical guide when writing SDK code that uses endpoints not covered by MCP tools — because the Responses API, batch memorize, search, similar, and segment all have parameters that the platform guidelines summarize but don't exhaustively list.

**SHOULD** fetch from the skills catalog when the user's task matches a pre-built skill — because production-ready skills include reference docs, templates, and tested patterns that save implementation time.

Specific skills in the catalog:

| Skill | When to fetch |
|-------|-------------|
| `personize-memory` | Building memorize or recall pipelines — has HubSpot, Salesforce, Postgres templates |
| `personize-governance` | Complex governance setup — has advanced authoring patterns |
| `personize-code-pipelines` | Building pipelines with Trigger.dev — has channel setup guides (Gmail, HubSpot, Slack, Twilio) |
| `personize-no-code-pipelines` | n8n workflows — has node reference and workflow templates |
| `personize-diagnostics` | Something isn't working — has troubleshooting runbooks for bad extraction, missing data, routing failures |
| `personize-signal` | Smart notifications — has the notification scoring and channel routing architecture |
| `personize-agent-workspace` | Multi-agent workspace design — has advanced workspace patterns |
| `personize-solution-architect` | End-to-end integration planning — has discovery questions and implementation roadmaps |

## How to Use References

When building a solution:

1. **Plan** using the platform guidelines (tool selection, four-layer pattern, solution planning)
2. **Fetch details** from the technical guide or skills catalog for specific method signatures and parameters
3. **Write code** using the fetched reference, not from memory — because parameter names and types change between versions
4. **Cite the source** when presenting code to the user — because they need to know where to find updates

**MUST NOT** invent SDK method signatures or API parameters from memory — because incorrect method names cause immediate runtime errors. Always verify against a live source.

## Package Versions

| Package | Install |
|---------|---------|
| `@personize/sdk` | `npm install @personize/sdk` |
| `@personize/cli` | `npm install -g @personize/cli` |

**SHOULD** check the npm page for the current version when writing install instructions — because version numbers change and outdated examples confuse users.
