# Responses API

The Responses API (`POST /api/v1/responses`) is Personize's primary generation endpoint. Step-driven orchestration with governance, memory, structured outputs, client-executed tools, and BYOK support. The OpenAI-compatible chat endpoint (`POST /api/v1/chat/completions`) is also available as a drop-in replacement.

Both endpoints accept Personize extensions (governance, memory, structured outputs, auto-memorize) via the `personize` config object.

## When This Skill Fires

- User asks to build a generation pipeline using the SDK or API
- User asks about structured outputs, BYOK, client-executed tools, or template variables
- User asks to integrate Personize with their own LLM provider keys
- User asks about the responses or chat completions endpoint
- User is building a pipeline that needs tool orchestration (CRM lookups, Slack sends, etc.)

## Quick Start (SDK)

```typescript
import { Personize } from '@personize/sdk';
const client = new Personize({ secretKey: process.env.PERSONIZE_API_KEY! });

const result = await client.responses.create({
  tier: 'pro',
  steps: [
    { prompt: 'Write a professional follow-up email for a SaaS demo' }
  ]
});

console.log(result.output[0].content[0].text);
console.log(`Credits: ${result.metadata.credits_charged}`);
```

Note: The SDK does not auto-read env vars. `secretKey` is a required constructor arg. `PERSONIZE_API_KEY` is the recommended env var name (`PERSONIZE_SECRET_KEY` also works in the CLI as a fallback).

## Steps

Steps are ordered instructions the AI executes sequentially. Each step sees context from all previous steps.

```typescript
const result = await client.responses.create({
  tier: 'pro',
  steps: [
    { prompt: 'Research {{company}} tech stack', tools: ['web_search'] },
    { prompt: 'Draft a personalized outreach email based on the research' }
  ],
  inputs: { company: 'Acme Corp' }
});
```

**Why steps instead of one prompt:**
- Decompose complex tasks into focused instructions
- Scope tools per step (step 1 can search, step 2 can only write)
- Get per-step results for debugging (`result.steps[0].text`, `result.steps[0].usage`)
- Predictable execution order

**Step fields:**

| Field | Type | Description |
|-------|------|-------------|
| `prompt` | string | The instruction for this step (required) |
| `tools` | string[] | Tool names available for this step. Omit = all tools available. |
| `max_steps` | number | Maximum tool roundtrips for this step (default: 5) |

### Template Variables

Use `inputs` to inject dynamic values into step prompts via `{{variable}}` syntax:

```typescript
const result = await client.responses.create({
  steps: [
    { prompt: 'Research {{company}} and find their {{technology}} usage' },
    { prompt: 'Write a cold email referencing what you found about {{company}}' }
  ],
  inputs: {
    company: 'Acme Corp',
    technology: 'Kubernetes'
  }
});
```

Powerful for batch generation — define the template once, inject per-entity values in a loop.

**Note:** Template variables are available in the SDK and API. The CLI `personize responses` command does not currently support an `--inputs` flag — use the SDK for template-driven batch generation.

## Personize Extensions

Both `/responses` and `/chat/completions` accept an optional `personize` object:

```typescript
const result = await client.responses.create({
  tier: 'pro',
  steps: [{ prompt: 'Draft a follow-up email' }],
  personize: {
    // Governance — apply organizational rules
    governance: {
      guideline_ids: ['brand-voice', 'compliance'],
      mode: 'fast'                    // 'fast' (default) or 'deep'
    },

    // Memory — recall entity context before generation
    memory: {
      record_id: 'contact-123',
      recall: true
    },

    // Structured outputs — extract named fields server-side
    outputs: [
      { key: 'email_subject', type: 'string' },
      { key: 'email_body', type: 'string' },
      { key: 'sentiment_score', type: 'number' }
    ],

    // Auto-memorize — feedback loop in one call
    memorize: {
      record_id: 'contact-123',
      collection: 'outreach',
      capture_tool_results: true      // also memorize tool call results
    },

    // MCP integrations — load server-side tools
    mcp_integration_ids: ['hubspot-integration']
  }
});

// Access structured outputs directly
const { email_subject, email_body } = result.outputs;
```

### Extension summary

| Extension | What it does |
|-----------|-------------|
| `governance` | Injects organizational guidelines into the context. Deduped within a session. |
| `memory` | Recalls entity memories before generation. Pass `record_id` + `recall: true`. |
| `outputs` | Extracts named fields (key + type) from the response server-side. No parsing needed. |
| `memorize` | Auto-stores outputs (and optionally tool results) back to the entity record. |
| `mcp_integration_ids` | Loads tools from registered MCP servers (HubSpot, Slack, etc.). |

## Client-Executed Tools

Register functions that run on **your server**, not Personize's. The AI can call them during orchestration; Personize pauses so your code handles them.

### The flow

1. You send tool schemas (name, description, JSON Schema parameters) with the request
2. The LLM decides to call your tool → Personize returns `status: "requires_action"` with the tool calls
3. Your code executes the tools locally and sends results back
4. Personize resumes from where it left off
5. Repeats until all steps complete

### SDK — automatic tool execution loop

The SDK handles the loop automatically:

```typescript
const result = await client.responses.create({
  steps: [{ prompt: 'Look up this lead and draft a follow-up' }],
  tools: {
    crm_lookup: {
      description: 'Find contact in CRM by email',
      parameters: {
        type: 'object',
        properties: {
          email: { type: 'string', description: 'Email to look up' }
        },
        required: ['email']
      },
      execute: async (args) => {
        // This runs on YOUR server — Personize never sees the implementation
        return await db.contacts.findByEmail(args.email);
      }
    },
    send_slack: {
      description: 'Send a Slack message',
      parameters: {
        type: 'object',
        properties: {
          channel: { type: 'string' },
          message: { type: 'string' }
        }
      },
      execute: async (args) => {
        return await slack.postMessage(args.channel, args.message);
      }
    }
  }
});
// SDK automatically: sends schemas → receives requires_action → calls execute → sends results → repeats
```

### CLI — manual tool execution

```bash
# Send request with tool schemas (JSON file)
personize responses --steps "Look up jane@acme.com and draft a follow-up" --tools ./tool-schemas.json

# Response returns tool calls, exit code 4 (requires action)
# Execute the tools locally, then continue:
personize responses --continue cont_123 --tool-results '[{"tool_call_id":"tc_1","output":"{\"name\":\"Jane\"}"}]'
```

### Scoping tools to steps

```typescript
steps: [
  { prompt: 'Research the company', tools: ['web_search', 'crm_lookup'] },  // can search + lookup
  { prompt: 'Draft the email' }                                              // no tools — just write
]
```

## BYOK (Bring Your Own Key)

Use your own LLM provider API keys. Personize handles orchestration, governance, and memory; you pay your provider directly for LLM usage.

### Supported providers

| Provider | `provider` value | Example `model` |
|----------|-----------------|----------------|
| OpenRouter | `openrouter` | `anthropic/claude-sonnet-4-6` |
| OpenAI | `openai` | `gpt-4o` |
| Anthropic | `anthropic` | `claude-sonnet-4-6` |
| Google | `google` | `gemini-2.5-flash` |
| DeepSeek | `deepseek` | `deepseek-chat` |
| xAI | `xai` | `grok-4.1` |

### SDK usage

```typescript
// Direct provider
const result = await client.responses.create({
  provider: 'anthropic',
  model: 'claude-sonnet-4-6',
  llm_api_key: 'sk-ant-your_key_here',
  steps: [{ prompt: 'Analyze this quarterly report' }],
  personize: { governance: { guideline_ids: ['brand-voice'] } }
});

// Via OpenRouter (access any model)
const result = await client.responses.create({
  provider: 'openrouter',
  model: 'anthropic/claude-sonnet-4-6',
  openrouter_api_key: 'sk-or-your_key_here',
  steps: [{ prompt: 'Draft an outreach email' }]
});
```

### CLI usage

```bash
personize responses --steps "..." --provider anthropic --model claude-sonnet-4-6 --llm-api-key sk-ant-...
personize responses --steps "..." --openrouter-api-key sk-or-...
```

When using BYOK, both `model` and `provider` are required. The `tier` field is ignored for model selection but still used for feature gating.

## OpenAI-Compatible Chat Completions

Drop-in replacement for the OpenAI SDK with optional Personize extensions:

```typescript
const chat = await client.chat.completions.create({
  messages: [
    { role: 'system', content: 'You are a helpful sales assistant.' },
    { role: 'user', content: 'Draft a follow-up email for Jane at Acme Corp.' }
  ],
  tier: 'pro',
  personize: {
    governance: { guideline_ids: ['brand-voice'] },
    memory: { record_id: 'contact-123', recall: true }
  }
});

console.log(chat.choices[0].message.content);
```

Supports tools (OpenAI format), BYOK, and all Personize extensions. No automatic tool execution loop — that's what `/responses` is for.

## Session Continuity

Pass `session_id` across requests to maintain context and enable governance dedup:

```typescript
// First request — session_id auto-generated
const first = await client.responses.create({
  tier: 'pro',
  steps: [{ prompt: 'Research Acme Corp' }]
});

// Second request — same session
const second = await client.responses.create({
  tier: 'pro',
  session_id: first.session_id,
  steps: [{ prompt: 'Now draft an email based on what you found' }],
  personize: { governance: { guideline_ids: ['brand-voice'] } }
});
// Governance guidelines already delivered in the first request are auto-skipped (session dedup)
```

## Additional Request Fields

| Field | Type | Description |
|-------|------|-------------|
| `system_prompt` | string | System-level instructions prepended to all steps |
| `temperature` | number | Sampling temperature (0-2) |
| `max_tokens` | number | Maximum tokens in the response |
| `attachments` | Attachment[] | File attachments (max 10, 50MB total) |

## Error Handling

All errors follow a consistent format:

```json
{
  "error": {
    "message": "Human-readable description",
    "type": "invalid_request_error",
    "code": "missing_input"
  }
}
```

### Error types

| Type | HTTP Status | Description |
|------|-------------|-------------|
| `invalid_request_error` | 400 | Malformed request or missing required fields |
| `authentication_error` | 401 | Missing, invalid, or expired API key |
| `permission_error` | 403 | Not allowed on your plan (e.g., BYOK) |
| `rate_limit_error` | 429 | Too many requests — retry after the period in response headers |
| `server_error` | 500 | Internal error — contact support if persistent |

### Common error codes

| Code | Cause |
|------|-------|
| `missing_input` | Neither `steps` nor `messages` provided |
| `too_many_steps` | More than 20 steps |
| `byok_missing_model` | BYOK used without `model` + `provider` |
| `unsupported_provider` | Invalid `provider` value |
| `unknown_tool` | Step references a tool name not in the request |
| `invalid_conversation_signature` | Conversation tampered with between tool roundtrips |

## Limits

| Limit | Value |
|-------|-------|
| Steps per request | 20 |
| Tool roundtrips per step | 5 (configurable via `max_steps`) |
| Tool roundtrips per request | 20 |
| Conversation messages | 200 |
| Conversation size | 512 KB |
| Attachments | 10 (50 MB total) |
| Request timeout | 20 minutes |

## Billing

| Mode | How it works |
|------|-------------|
| **Tier-based** (default) | Personize selects a model based on `tier` (basic/pro/ultra). Credits charged based on token usage. |
| **BYOK via OpenRouter** | You pay OpenRouter for LLM usage. Personize charges a small platform fee. |
| **BYOK direct provider** | You pay the provider. Personize charges a platform fee based on request duration. |

Usage is reported in every response under `metadata.credits_charged`. Check monthly usage: `GET /api/v1/usage/current`.
