# personize-schema-discovery

**Description:** How to discover and use Personize collection schemas — finding collection IDs, property definitions, the workspace collection, and using schema knowledge to improve extraction accuracy and workspace contributions. Use before memorizing data, contributing to workspaces, or when the user asks about collections, properties, or data structure.

**Tags:** `personize:skill`, `personize:skill:schema`

---

How to discover and use Personize collection schemas. Apply before any memorization (you need `collectionIds`), before workspace contributions (you need the workspace collection ID), or when the user asks about what data is stored and how it's structured.

## Discovering Schema via MCP

Use `memory_get_properties` with `includeDescriptions: true` to reveal the schema for a known entity:

```
memory_get_properties({
  email: "{any known entity email}",
  type: "Contact",
  includeDescriptions: true
})
```

Returns each property's name, value, type, description, and `update` flag (replace vs append). Note the collection IDs — you need these for `collectionIds` on `memory_store_pro`.

**SHOULD** discover schema before first memorization in a session — because `collectionIds` scopes extraction to the right properties, dramatically improving accuracy.

**SHOULD** cache schema results within a session — because schema rarely changes during a conversation.

## The Workspace Collection

One of the collections returned is the workspace collection. **MUST** identify it — you need its collection ID for every workspace contribution.

Workspace properties typically include 11 system properties: Context, Updates, Tasks, Notes, Issues, Decisions, Messages Sent, Monitors, Alerts, Reports, Participants. This is a locked collection — properties cannot be modified by users.

**SHOULD** note the workspace collection ID and reuse it throughout the session — because every workspace contribution requires it in `collectionIds`.

## Using Schema for Better Extraction

When you know the schema, prepend extraction hints to `memory_store_pro`:

```
content: "Also extract Budget, Timeline, Compliance Requirements.\n\n{actual content}"
```

**SHOULD** hint at target properties when you know them — because the extraction engine uses hints to prioritize property selection alongside the collection's property descriptions.

## Property Descriptions Drive Extraction

The AI extraction engine reads property **descriptions** to decide what content maps to what property. Collections with clear, specific property descriptions extract more accurately than those with vague or missing descriptions.

**MAY** suggest improving property descriptions when extraction seems inaccurate — because "Deal size in USD, expected annual value" extracts better than "The deal value."
