# /personize:guidelines
Manage organizational guidelines.
## Usage
`/personize:guidelines list` | `read "Brand Voice"` | `create` | `update "Sales Playbook" section "Tone"`
## Behavior
- **list**: `guideline_list`. Present name, tags, description.
- **read {name}**: Resolve ID via list, `guideline_read`. Show structure or section.
- **create**: Ask for name, description, Markdown content, tags. `guideline_create`.
- **update {name} [section]**: `guideline_update` with appropriate mode. Require historyNote.
