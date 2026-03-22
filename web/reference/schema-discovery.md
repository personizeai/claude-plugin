# Schema Discovery

Before memorizing data, contributing to workspaces, or mapping external data, discover the schema so you work with the right collections and properties.

## When to Discover

- Before any memorization (need `collectionIds`)
- When the user mentions collections, properties, or data structure
- When mapping external data to Personize properties
- First time in a session when workspace contributions will happen

## How to Discover (MCP)

There is no dedicated schema discovery MCP tool, but `memory_get_properties` with `includeDescriptions: true` reveals the schema for a known entity:

```
memory_get_properties({
  email: "{any known entity email}",
  type: "Contact",
  includeDescriptions: true
})
```

Returns each property's name, value, type, description, and `update` flag.

**Limitation:** This only shows populated properties for that specific record. For the full schema (all collections, all properties including empty ones), the user needs the CLI:

```bash
personize collections list --format json
```

If the user doesn't have CLI access, work with what `memory_get_properties` returns and ask the user about any properties you're unsure about.

## Why Schema Matters

### For memorization
When you call `memory_store_pro` with `collectionIds`, the extraction engine reads the **property descriptions** in that collection to decide what to extract. Without `collectionIds`, it guesses across all collections — less accurate.

### For workspaces
The workspace is a collection. You need its collection ID for every contribution. Discover it via `memory_get_properties` on a known entity and note which properties look like workspace fields (Tasks, Notes, Issues, Context, Updates).

### For extraction hints
If you know the schema, prepend extraction hints:

```
memory_store_pro({
  content: "Also extract Budget, Timeline, Compliance Requirements.\n\nSarah mentioned $50k budget...",
  collectionIds: ["{collection_id}"],
  enhanced: true
})
```

## Schema Cache

Schema rarely changes within a session. After the first discovery, remember the result and reuse it. Only re-discover if the user creates new collections or properties.
