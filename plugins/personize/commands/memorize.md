# /personize:memorize

Scan current folder or specified files for content about entities and memorize into Personize.

## Usage

```
/personize:memorize
/personize:memorize ./meeting-notes/
/personize:memorize call-transcript.md
```

## Arguments

`$ARGUMENTS` — Optional path to a file or folder. If omitted, scan the current project folder.

## Behavior

1. Scan target for text files (md, txt, csv, json, pdf).
2. For each file, identify mentioned entities (email addresses, names, company references).
3. For each entity found, call `memory_store_pro`:
   - content: relevant portions of the file
   - email: entity email
   - type: "Contact"
   - tags: [source filename, date, content type]
4. For CSVs/JSON: parse rows, one `memory_store_pro` per row with ~2s delay between calls.
5. Report what was memorized: entity count, file count, any unresolved entities.

See Memorize Interactions and Batch Pipeline skills for detailed guidance.
