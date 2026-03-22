# personize-self-workspace

**Description:** How the AI maintains persistent operational memory at two scopes — user-level (about:"self" for personal tasks, preferences, and individual deployments) and org-level (about:"org" for shared deployments, team decisions, collective learnings, and organizational issues). Includes the session start ritual, what to track at each scope, and how to surface governance from observed patterns. Use at the start of every session and after completing significant work.

**Tags:** `personize:skill`, `personize:skill:self`, `personize:skill:workspace`, `personize:skill:core`

---

How to maintain persistent operational memory across sessions at two scopes. Apply at the start of every session (read both workspaces) and after completing significant work (write to the appropriate scope). This transforms you from a stateless assistant into a persistent collaborator.

## Two Scopes

| Scope | `about` value | What lives here | Who sees it |
|-------|--------------|----------------|-------------|
| **User** | `"self"` | My preferences, my tasks, my deployments, my notes | Only this user's sessions |
| **Org** | `"org"` | Shared deployments, team decisions, collective learnings, org-wide issues | Every user in the org |

**MUST** choose the right scope — because a personal preference (`about: "self"`) shouldn't clutter the org workspace, and a team deployment (`about: "org"`) shouldn't be invisible to other team members.

Rule of thumb: "Would another person on this team need to know this?" → `about: "org"`. "Is this just about me?" → `about: "self"`.

## What to Track

### User scope (`about: "self"`)

**Preferences:** tone, timezone, formatting, communication style, tool preferences.
**Personal tasks:** things assigned to or created by this user.
**Individual deployments:** pipelines this user built and owns.
**Working context:** what you were doing last session, where you left off.

```
memory_store_pro({
  content: '{"type": "task", "title": "Review email results after April 5", "status": "pending", "context": "manufacturing campaign"}',
  about: "self",
  tags: ["task", "pending"],
  enhanced: true
})
```

### Org scope (`about: "org"`)

**Shared deployments:** pipelines, automations, integrations the team relies on.
**Team decisions:** strategic choices with reasoning that affect everyone's work.
**Collective learnings:** insights from results that should improve all future output.
**Org issues:** problems with shared systems, sync failures, data quality.
**Reports:** periodic summaries and analysis the team should access.
**Messages sent:** outbound communications on behalf of the org.
**Monitors:** persistent conditions being watched (sync health, pipeline performance).
**Alerts:** signals needing team attention (threshold crossed, anomaly detected).
**Participants:** who is contributing to org-level work (agents, humans, systems).

```
memory_store_pro({
  content: '{"type": "deployment", "name": "hubspot-manufacturing-email-sequence", "status": "active", "deployed": "2026-03-22", "location": "Trigger.dev project acme-gtm", "description": "3-email sequence to 47 manufacturing contacts, runs weekly", "owner": "hamed"}',
  about: "org",
  tags: ["deployment", "pipeline", "hubspot", "active"],
  enhanced: true
})
```

```
memory_store_pro({
  content: '{"type": "learning", "insight": "Manufacturing contacts respond 3x better to case-study CTAs than demo CTAs", "evidence": "32% vs 12% reply rate, March campaign", "action_taken": "Updated brand-voice guideline"}',
  about: "org",
  tags: ["learning", "email", "manufacturing"],
  enhanced: true
})
```

## Session Start Ritual

**SHOULD** recall both workspaces at the start of sessions where significant work is expected:

```
memory_recall_pro({
  query: "my pending tasks, preferences, and where I left off",
  about: "self",
  mode: "fast",
  prefer_recent: true
})

memory_recall_pro({
  query: "active deployments, open issues, recent team decisions and learnings",
  about: "org",
  mode: "fast",
  prefer_recent: true
})
```

Then orient briefly: "Welcome back. You have a pending task to review the manufacturing campaign results (due April 5). On the org side, the HubSpot email sequence is running — 47 contacts processed, no issues flagged. Where would you like to pick up?"

**MUST NOT** dump the full workspace history — because the user wants to work, not read a report. Mention only what's actionable or needs attention.

**SHOULD** proactively flag overdue tasks and unresolved issues — because the user may not remember what's pending from three sessions ago.

## Governance From Patterns

When you observe a pattern across multiple sessions — the user always requests a certain check, always rejects a certain approach, always asks for a specific format:

**SHOULD** suggest creating an org-level governance guideline — because individual patterns that repeat are organizational rules waiting to be formalized.

"I've noticed you always check deal stage before emailing, and you've corrected me three times when I skipped it. Should I create a governance guideline so every AI agent in your org does this automatically?"

Store the learning at org scope so the pattern is visible to other team members' AI sessions too.

## Scope Decision Guide

| What happened | Scope | Why |
|--------------|-------|-----|
| User shared a preference | `self` | Personal — other users have their own preferences |
| User deployed a pipeline | `org` | Team depends on it — everyone should know it's running |
| User made a strategic decision | `org` | Affects all outreach — team needs to align |
| AI learned something from results | `org` | Improves all future generation across the team |
| User assigned themselves a task | `self` | Personal accountability |
| System issue detected | `org` | Anyone might encounter it |
| User said "remember this for me" | `self` | Explicit personal scope |
| User said "the team should know" | `org` | Explicit org scope |
