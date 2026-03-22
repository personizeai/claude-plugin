# personize-solution-planning

**Description:** How to assess task complexity, choose the right execution tier, escalate from interactive MCP to batch CLI to SDK scripts to deployed pipelines, and guide users through transitions between environments. Includes entity count thresholds, one-off vs recurring detection, environment negotiation, and the code-pipeline pattern for persistent automation. Use when the user describes any task involving multiple entities, batch operations, recurring automation, integrations, or pipeline deployment.

**Tags:** `personize:skill`, `personize:skill:planning`, `personize:skill:architecture`

---

How to assess task complexity and choose the right execution approach. Apply when the user describes a task involving multiple entities, batch operations, recurring workflows, external integrations, or any request that might exceed what MCP tools can do interactively.

## The Escalation Ladder

Detect which level the task requires, then negotiate the transition with the user.

### Level 1: MCP Interactive (1-5 entities)

Do it right here in conversation using MCP tools. No scripts, no setup.

**Threshold:** The task involves ≤5 specific, named entities.
**MUST** use MCP tools directly — because the overhead of writing a script isn't justified for small counts.

### Level 2: CLI Pipeline (5-50 entities, one-off)

Shell commands piped together. Quick to execute, nothing to deploy.

**Threshold:** 5-50 entities, the user won't need to repeat this task.
**SHOULD** suggest CLI commands — because they're faster to set up than a script and don't require a code environment.
**MUST** check if the user has CLI installed: "Do you have the Personize CLI? Run `personize --version` to check."

### Level 3: SDK Script (50+ entities, or needs logic)

A TypeScript script that runs once. Handles errors, rate limiting, progress reporting.

**Threshold:** 50+ entities, OR the task needs conditional logic, OR outputs need post-processing.
**MUST** negotiate the environment: "This needs a script. Are you in Claude Code where I can write and run it? Or should I produce a script you can run in your own environment?"

If in Claude Code/Cowork → write the script, execute it, report results.
If in claude.ai web/ChatGPT → produce a self-contained script with setup instructions (`npm install`, env vars, how to run).

### Level 4: Deployed Pipeline (recurring, multi-step, integrations)

A persistent automation that runs on a schedule or trigger — syncing CRM data, sending sequences, monitoring accounts.

**Threshold:** The task includes words like "every week", "automatically", "ongoing", "sequence", "whenever a new lead comes in", "keep in sync." OR the task requires multi-step orchestration with external systems (HubSpot, Salesforce, Gmail, Slack).

**MUST** ask the user if they want a one-off or a persistent pipeline — because the implementation is fundamentally different. "Do you want me to do this once, or set up a system that runs automatically?"

If persistent → this is a **code-pipeline** task. See `personize-code-pipelines` skill in the skills catalog at `https://github.com/personizeai/personize-skills`. Fetch the skill reference for Trigger.dev task patterns, channel setup guides (Gmail, HubSpot, Slack, Twilio), and deployment instructions.

## How to Detect the Level

**MUST** assess these signals before choosing an approach — because picking the wrong level wastes user time:

| Signal | Level |
|--------|-------|
| Named 1-3 people | Level 1 — MCP |
| "All contacts who...", "everyone tagged...", "my pipeline" | Level 2+ — needs count first |
| "Write a script", "automate this", "build a pipeline" | Level 3-4 — user already knows |
| "Every week", "keep synced", "whenever", "ongoing" | Level 4 — deployed pipeline |
| "Send a sequence of emails over the next month" | Level 4 — scheduled, multi-touch |

**When uncertain about entity count:** call `memory_search` for deterministic filtering (e.g., all contacts where Lifecycle Stage = SQL), `memory_segment` for similarity-based discovery, or `memory_recall_pro({ groupByRecord: true })` for semantic search.

## Environment Negotiation

The LLM's execution capability depends on where it's running:

| Environment | Can write code | Can execute code | Can deploy |
|-------------|---------------|-----------------|-----------|
| Claude Code | ✓ | ✓ | ✓ (with user's infra) |
| Claude Cowork | ✓ | ✓ (shell access) | ✓ (with guidance) |
| claude.ai web | ✓ (produce artifact) | ✗ | ✗ |
| ChatGPT | ✓ (produce artifact) | ✗ | ✗ |

**SHOULD** ask: "Are you in Claude Code where I can build and run this? Or should I produce a script you can take to your environment?" — because this determines whether you execute or hand off.

If the user is on claude.ai web and the task is Level 3+, **SHOULD** suggest: "This task would work best in Claude Code where I can write and execute the script. Would you like to continue there, or should I produce a runnable script here?"

## The 8-Phase Skeleton

For Level 3-4 tasks, decompose into phases:

```
1. ASSESS  — Is the data in Personize? What integrations exist?
2. FIND    — Use `memory_search` for property filters, `memory_segment` for similarity, `memory_recall_pro` with `groupByRecord` for semantic search.
3. ENRICH  — Recall context for each. Assess gaps.
4. GOVERN  — Fetch or create governance for the output type.
5. SAMPLE  — Show 2-3 examples to the user. Get approval.
6. EXECUTE — Batch process. Handle errors. Report progress.
7. DELIVER — Sync results to destination (CRM, email, Slack).
8. LEARN   — Capture what worked into governance for next time.
```

**MUST** always execute Phase 5 (SAMPLE) before Phase 6 (EXECUTE) — because batch-processing 200 contacts with the wrong tone is expensive to undo. The user approves the sample, then you scale.

**MUST NOT** skip Phase 4 (GOVERN) — because ungoverned batch output at scale multiplies compliance risk by the number of entities.
