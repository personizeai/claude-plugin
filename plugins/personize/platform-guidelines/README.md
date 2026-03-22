# Personize Platform Guidelines

14 guidelines that teach any MCP-connected AI how to use Personize effectively, plus 4 guidelines that enable solution architecture, persistent operational memory, and intelligent onboarding. Stored as governance guidelines with the reserved `personize:skill` tag namespace. Served through the `personize_skill` tool — a thin wrapper around `ai_smart_guidelines` with preset, immutable tags.

## How It Works

```
User says: "Draft a follow-up email to Sarah"
  → LLM calls: personize_skill({ message: "draft follow-up email to prospect" })
    → Server calls: ai_smart_guidelines({ message: "...", tags: ["personize:skill"], mode: "fast" })
      → Routing engine matches against all 14 guidelines
        → Returns relevant sections: core-behavior (four-layer pattern), 
          content-generation (channel formats), email-workflow (step-by-step recipe)
```

The LLM gets exactly the guidance it needs, routed by embedding similarity, section-level delivered, session-deduped. Same infrastructure as org governance — no new systems.

## The 18 Guidelines

### Core Behavior (always relevant)
| # | Name | Words | Sections | What it teaches |
|---|------|-------|----------|----------------|
| 1 | `personize-core-behavior` | ~480 | 5 | Proactive recall, four-layer pattern, tool selection, fact grounding, self-memory |

### Memory Operations
| # | Name | Words | Sections | What it teaches |
|---|------|-------|----------|----------------|
| 2 | `personize-memorize` | ~520 | 7 | enhanced, speaker, timestamp, tiers, hints, tags, properties, collectionIds |
| 3 | `personize-recall` | ~590 | 6 | digest vs recall_pro, modes, scoping, groupByRecord, prefer_recent, strategies |

### Governance
| # | Name | Words | Sections | What it teaches |
|---|------|-------|----------|----------------|
| 4 | `personize-governance-authoring` | ~580 | 8 | Structure, RFC 2119, examples, tags, quality warnings, token budget, anti-patterns |

### Content Generation
| # | Name | Words | Sections | What it teaches |
|---|------|-------|----------|----------------|
| 5 | `personize-content-generation` | ~560 | 5 | Four-layer detail, channel formats, constraint tags, completion criteria, learnings |

### Workspace
| # | Name | Words | Sections | What it teaches |
|---|------|-------|----------|----------------|
| 6 | `personize-workspace` | ~510 | 6 | Patient-chart, contribution types, progressive autonomy, collectionIds, source tags |

### Discovery & Intelligence
| # | Name | Words | Sections | What it teaches |
|---|------|-------|----------|----------------|
| 7 | `personize-schema-discovery` | ~340 | 4 | Collections, properties, workspace detection, extraction hints |
| 8 | `personize-similar-segment` | ~530 | 5 | Find similar, segment, dimensions, tiers, text seeds, use cases |

### Workflows (recipes)
| # | Name | Words | Sections | What it teaches |
|---|------|-------|----------|----------------|
| 9 | `personize-email-workflow` | ~490 | 6 | Cold email step-by-step: governance → context → write → review → store → feedback |
| 10 | `personize-meeting-workflow` | ~430 | 5 | Meeting prep: attendee context → deep recall → governance → brief → store |
| 11 | `personize-account-health` | ~510 | 5 | Account triage: workspace → risk signals → recency → assess → create issues/tasks |

### Templates (cloneable starters)
| # | Name | Words | Sections | What it teaches |
|---|------|-------|----------|----------------|
| 12 | `personize-template-brand-voice` | ~420 | 3 | Complete brand voice guideline template with examples |
| 13 | `personize-template-icp` | ~380 | 3 | Three-tier ICP template with qualification flow |
| 14 | `personize-template-playbook` | ~450 | 3 | Stage-specific sales playbook template with objection handling |

### Planning & Reference (solution architecture)
| # | Name | Words | Sections | What it teaches |
|---|------|-------|----------|----------------|
| 15 | `personize-solution-planning` | ~790 | 4 | Escalation ladder, entity count thresholds, environment negotiation, 8-phase skeleton |
| 16 | `personize-reference-sources` | ~420 | 4 | Where to fetch live SDK docs, API reference, CLI syntax, skills catalog, integration templates |

### Operational Memory (self-workspace + onboarding)
| # | Name | Words | Sections | What it teaches |
|---|------|-------|----------|----------------|
| 17 | `personize-self-workspace` | ~720 | 5 | Dual-scope (self + org), track deployments/decisions/tasks/learnings, session start ritual, governance from patterns |
| 18 | `personize-onboarding` | ~750 | 7 | First-contact protocol: check self-memory → research user/company online → memorize → guide to first value in 5 minutes |

## Tag Namespace

| Tag | Meaning | Who creates |
|-----|---------|------------|
| `personize:skill` | Platform skills (these 16) | Personize — reserved, immutable |
| `personize:skill:core` | Core behavior | Personize |
| `personize:skill:memory` | Memory operations | Personize |
| `personize:skill:governance` | Governance authoring | Personize |
| `personize:skill:generation` | Content generation | Personize |
| `personize:skill:workspace` | Workspace coordination | Personize |
| `personize:skill:schema` | Schema discovery | Personize |
| `personize:skill:similar` | Similar/segment | Personize |
| `personize:skill:workflow` | Workflow recipes | Personize |
| `personize:skill:template` | Guideline templates | Personize |
| `personize:skill:planning` | Solution architecture | Personize |
| `personize:skill:reference` | Live doc sources | Personize |
| `personize:skill:sdk` | SDK-related guidance | Personize |
| `personize:skill:api` | API-related guidance | Personize |
| `personize:skill:cli` | CLI-related guidance | Personize |
| `personize:skill:self` | Self-workspace / operational memory | Personize |
| `personize:skill:onboarding` | First-contact user onboarding | Personize |
| `skill:org` | Org-specific context | Customer admin |
| `skill:role:sales` | Sales role skills | Team lead |
| `skill:role:cs` | CS role skills | Team lead |
| `skill:role:*` | Any role | Team lead / user |

## Multi-Layer Architecture

```
┌──────────────────────────────────────────────┐
│ Layer 3: ROLE SKILLS         skill:role:*     │
│ Team-specific workflows, channel preferences  │
├──────────────────────────────────────────────┤
│ Layer 2: ORG SKILLS          skill:org        │
│ Company collections, guideline names, CRM IDs │
├──────────────────────────────────────────────┤
│ Layer 1: PLATFORM SKILLS    personize:skill   │
│ These 14 guidelines — how to use the tools    │
└──────────────────────────────────────────────┘

personize_skill({ message: "..." }) fetches from all three layers,
merged by relevance, token-budgeted, session-deduped.
```

## Loading These Guidelines

Each `.md` file in this folder is a complete guideline. To load them:

```typescript
import { Personize } from '@personize/sdk';
import { readdirSync, readFileSync } from 'fs';

const client = new Personize({ secretKey: process.env.PERSONIZE_API_KEY! });

for (const file of readdirSync('./personize-platform-guidelines').filter(f => f.endsWith('.md') && f !== 'README.md')) {
  const content = readFileSync(`./personize-platform-guidelines/${file}`, 'utf-8');
  
  // Parse frontmatter-style metadata from the file
  const name = content.match(/^# (.+)/m)?.[1] || file.replace('.md', '');
  const description = content.match(/\*\*Description:\*\* (.+)/)?.[1] || '';
  const tags = content.match(/\*\*Tags:\*\* (.+)/)?.[1]?.match(/`([^`]+)`/g)?.map(t => t.replace(/`/g, '')) || [];
  const value = content.split('---\n').slice(-1)[0].trim();
  
  await client.guidelines.create({ name, description, value, tags });
  console.log(`Created: ${name} (${tags.join(', ')})`);
}
```
