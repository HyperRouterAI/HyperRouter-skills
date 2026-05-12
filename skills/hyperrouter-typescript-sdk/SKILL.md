---
description: How to use the @hyperrouter/sdk TypeScript / JavaScript client. Use when the user is writing TS/JS code that calls Hyper Router and wants the native SDK (not the OpenAI SDK).
---

# @hyperrouter/sdk (TypeScript)

The native TypeScript SDK for Hyper Router. A thin wrapper over `openai` that adds Hyper Router-specific types and defaults.

## Install

```bash
npm install @hyperrouter/sdk
```

## Quickstart

```ts
import { HyperRouter } from "@hyperrouter/sdk";

const client = new HyperRouter({ apiKey: "hr-..." });
// Or read from env: new HyperRouter() picks up HYPERROUTER_API_KEY

const response = await client.chat.completions.create({
  model: "anthropic/claude-sonnet-4.6",
  messages: [{ role: "user", content: "Hello" }],
});

console.log(response.choices[0].message.content);
```

## Streaming

```ts
const stream = await client.chat.completions.create({
  model: "openai/gpt-4.1",
  messages: [{ role: "user", content: "Tell me a story" }],
  stream: true,
});

for await (const chunk of stream) {
  process.stdout.write(chunk.choices[0]?.delta?.content ?? "");
}
```

## Env vars

- `HYPERROUTER_API_KEY` — required when constructor is called without `apiKey`
- `HYPERROUTER_BASE_URL` — override the default `https://api.hyperrouter.ai/v1` (rarely needed)

## Differences from raw `openai` SDK

- `client.chat.completions.create()` still works (same signature)
- Hyper Router-specific extensions (routing strategy, fallback chain) come through as typed extra fields
- Default model can be set at the client level: `new HyperRouter({ defaultModel: "openai/gpt-4.1" })`

## Common patterns

### Multi-model fallback

```ts
const response = await client.chat.completions.create({
  model: ["openai/gpt-4.1", "anthropic/claude-sonnet-4.6"],  // tries first, falls back to second
  messages: [...],
});
```

### Auto router

```ts
const response = await client.chat.completions.create({
  model: "hyperrouter/auto",  // HR picks the best model
  messages: [...],
});
```

## When to use the OpenAI SDK instead

If the codebase already heavily uses `openai` SDK and you just want to switch endpoints, the `hyperrouter-openai-compat` skill shows the two-line change (set `baseURL` and `apiKey`). Use the native `@hyperrouter/sdk` for new code or when you want HR-typed routing extensions.
