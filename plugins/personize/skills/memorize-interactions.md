# Memorize Interactions

Store information about contacts, companies, or accounts into Personize memory.

## When This Skill Fires

- User shares or processes meeting notes, call transcripts, or emails
- User dictates info ("Remember that Sarah mentioned...")
- User imports data from CSV/JSON files
- After any task where new information was learned about an entity

## Choosing the Right Tier

| Data type | Volume | Method |
|-----------|--------|--------|
| Conversation context, dictated info | 1 entity | MCP: `memory_store_pro` |
| Single file (notes, transcript) | 1 entity | MCP: `memory_store_pro` |
| CSV/JSON with structured data | Many entities | CLI: `personize memory batch --file ...` |
| Folder of files | Many entities | CLI: shell loop with `personize memory memorize` |

## Before Memorizing: Discover Schema

Run schema discovery (see Schema Discovery skill) to know:
- What collections exist and which to target (`collectionIds`)
- What properties are defined (to hint at extraction targets)
- What property types are expected (text, number, options, array)

```bash
personize collections list --format json
```

## Single Entity (MCP)

```
Tool: memory_store_pro
Parameters:
  content: "Also extract Budget, Timeline, Compliance Requirements.\n\n{actual content}"
  email: "sarah@meridian.com"
  type: "Contact"
  collectionIds: ["col_sales"]        ← Scope to right collection (from schema discovery)
  tags: ["source:gong", "call-notes", "2026-Q1"]
  enhanced: true                      ← Enable richer AI extraction (default: false)
  speaker: "customer"                 ← Who said this (for transcripts)
  timestamp: "2026-03-21T14:30:00Z"   ← When content was produced (ISO 8601)
```

**`about: "self"`** — store about the *current user* (preferences, tasks, deployments). No email/identifier needed:
```
Tool: memory_store_pro
Parameters:
  content: "I prefer formal communication. My timezone is PST. Focus on technical depth."
  about: "self"
```

**`about: "org"`** — store organization-wide state (shared deployments, team decisions, collective learnings). Visible to all users:
```
Tool: memory_store_pro
Parameters:
  content: '{"type": "deployment", "name": "hubspot-email-sequence", "status": "active", "deployed": "2026-03-22"}'
  about: "org"
  tags: ["deployment", "active"]
  enhanced: true
```

**`about: "team:sales"`** — store team-specific state. Replace `sales` with any team name:
```
Tool: memory_store_pro
Parameters:
  content: '{"type": "learning", "insight": "Case-study CTAs outperform demo CTAs 3:1 for manufacturing contacts"}'
  about: "team:sales"
  tags: ["learning", "email"]
  enhanced: true
```

Key principles:
- **Include full content** — don't summarize. Personize's AI extraction handles distillation.
- **Use `enhanced: true`** — without it, extraction is basic only. Always set for rich text (notes, transcripts, emails).
- **Include `speaker`** — for transcripts and multi-party content, identifies who said what.
- **Include `timestamp`** — enables temporal ordering so recall distinguishes recent facts from stale ones.
- **Hint at target properties** — prepend "Also extract X, Y, Z" when you know the schema.
- **Scope with collectionIds** — guides extraction to the right properties.
- **Tag everything** — tags boost property extraction (+15% per match) and enable filtered recall.
- **Use `properties`** — pass pre-extracted property values directly (skip AI extraction for known structured data):
  ```
  properties: { "Deal Stage": "SQL", "ARR": 50000 }
  ```
- **Tier selection** — `basic` (fastest, cheapest), `pro` (default, recommended), `pro_fast` (fast LLMs), `ultra` (best quality). Use `basic` for structured data, `pro` or `ultra` for rich text.
- **Multi-entity memorization** — pass both `email` AND `websiteUrl` to create/update both the contact and company records from a single call. The extraction engine routes personal facts to the contact, company-level facts to the company.

## Batch (CLI)

```bash
# Pattern 1: Auto-detect column mapping
personize memory batch \
  --source "HubSpot Export" \
  --file ./contacts.csv \
  --entity-type contact \
  --dry-run                          # Always preview first

# Pattern 2: Inline control (when columns don't match properties)
personize memory batch \
  --source "HubSpot Export" \
  --file ./contacts.csv \
  --entity-type contact \
  --email-field "email_address" \
  --collection-name "Sales" \
  --extract-from "notes,call_summary" \
  --dry-run

# Pattern 3: Full mapping file (maximum control)
personize memory batch \
  --source "HubSpot Export" \
  --file ./contacts.csv \
  --entity-type contact \
  --mapping-file ./mapping.json \
  --dry-run

# Single files in a loop (unstructured — each gets AI extraction)
for f in ./notes/*.md; do
  personize memory memorize \
    --content "$(cat "$f")" \
    --email "$(grep -oP '[\w.+-]+@[\w.-]+' "$f" | head -1)" \
    --enhanced \
    --collection-ids col_sales \
    --tags "source:manual,notes" -q
done
```

See the Batch Pipeline skill for the mapping file JSON format and all CLI flags.

## Tagging Best Practices

Pattern: `[source, type, time-context, optional-topic]`
```
tags: ["source:gong", "call-notes", "2026-Q1", "pricing-discussion"]
tags: ["source:hubspot", "crm-sync", "2026-03-21"]
tags: ["generated", "email", "follow-up"]
tags: ["source:cs-agent"]  # + collectionIds for workspace entries
```

## After Memorizing

Confirm to the user: what was stored, which entities, any unmatched records.
