# /personize:workspace

Manage the shared workspace for an entity. The workspace is a Personize collection — discover its schema and collection ID before contributing.

## Usage
```
/personize:workspace schema
/personize:workspace status sarah@meridian.com
/personize:workspace task sarah@meridian.com "Schedule QBR" --owner AE --priority high
/personize:workspace note sarah@meridian.com "Budget approval expected Q2"
/personize:workspace issue sarah@meridian.com "Champion leaving in April" --severity high
/personize:workspace context sarah@meridian.com "At-risk. Usage declining, champion transitioning."
/personize:workspace update sarah@meridian.com "Sent follow-up email re: SOC2 timeline"
```

## Subcommands

### schema
Discover the workspace collection, its ID, and its properties:
```bash
personize collections list --format json
```
Find the Workspace collection. Note the collection ID — you'll need it for every contribution. Show the property names, types, and descriptions. Adapt all subsequent contributions to this schema.

### status {email}
Read the full workspace. Call `memory_digest` (token_budget: 3000) and present workspace state prominently: context summary, open tasks, recent notes, active issues, plus any custom workspace properties.

### task {email} "{title}" [--owner X] [--priority low|medium|high] [--source X]
Add a workspace task. Call `memory_store_pro` with structured JSON matching the Tasks property, `collectionIds` set to the workspace collection ID, and `source:{contributor}` tag.

### note {email} "{observation}" [--source X]
Add a workspace note. Same pattern — structured JSON, `collectionIds`, `source:` tag. Notes are immutable (append-only).

### issue {email} "{title}" [--severity low|medium|high|critical] [--source X]
Raise a workspace issue. Structured JSON with severity and status, scoped to workspace collection.

### context {email} "{summary}"
Rewrite the current-state summary. This REPLACES the previous context — it's a living summary, not a log.

### update {email} "{what happened}"
Log a timeline entry. Immutable — append only.

### Custom workspace properties
If the workspace schema includes properties beyond the starter five, contribute to them the same way — structured JSON matching the property description, scoped with `collectionIds`:
```
/personize:workspace decision sarah@meridian.com "Proceed with SOC2 audit" --reasoning "Blocker for Q2 close"
```
