# /personize:setup

First-time onboarding. Detects what's configured, what's missing, and guides the user through setup.

## Usage
```
/personize:setup
/personize:setup check
```

## Behavior

### 1. Health check
```bash
personize doctor
```
Verifies: API key, connection, org, plan, rate limits.

### 2. Schema check
```bash
personize collections list --format json
```
Are collections defined? Do they have properties with descriptions?

### 3. Governance check
```bash
personize guidelines list --format json
```
Are governance guidelines defined? At minimum: Brand Voice, ICP, Communication Rules.

### 4. Data check
```bash
personize memory search --type Contact --limit 1
```
Are there any records? Is the memory populated?

### 5. Report and recommend

Present a setup status:
```
✓ Connected to org: Personize Technologies (plan: Pro)
✓ 3 collections with 24 properties defined
✗ No governance guidelines found
✓ 847 contact records in memory
✗ CLI not installed (batch operations unavailable)

Recommended next steps:
1. Create governance: /personize:guidelines create
   Start with Brand Voice, ICP Definitions, and Communication Rules.
2. Install CLI: npm install -g @personize/cli
   Enables batch memorize, search, and generation.
3. Install skills: npx skills add personizeai/personize-skills
```

Prioritize what's missing. Don't overwhelm — suggest the single most impactful next step.
