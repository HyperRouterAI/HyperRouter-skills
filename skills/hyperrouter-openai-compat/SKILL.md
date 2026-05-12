---
description: How to call Hyper Router from any OpenAI-SDK code by changing the base URL. Use when the user wants to route OpenAI SDK calls through Hyper Router (any language, any framework).
---

# Hyper Router via OpenAI SDK

Hyper Router is OpenAI-compatible. Any code written for the OpenAI SDK can call Hyper Router by changing two things: the base URL and the API key.

## Base URL and key

- Base URL: `https://api.hyperrouter.ai/v1`
- API keys start with `hr-` (users create them at https://hyperrouter.ai/dashboard)

## Python

```python
from openai import OpenAI

client = OpenAI(
    api_key="hr-...",                          # or os.environ["HYPERROUTER_API_KEY"]
    base_url="https://api.hyperrouter.ai/v1",  # or env OPENAI_BASE_URL
)

response = client.chat.completions.create(
    model="anthropic/claude-sonnet-4.6",
    messages=[{"role": "user", "content": "Hello"}],
)
print(response.choices[0].message.content)
```

## TypeScript / Node

```ts
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.HYPERROUTER_API_KEY,
  baseURL: "https://api.hyperrouter.ai/v1",
});

const response = await client.chat.completions.create({
  model: "anthropic/claude-sonnet-4.6",
  messages: [{ role: "user", content: "Hello" }],
});
console.log(response.choices[0].message.content);
```

## Model IDs

Use the `<author>/<slug>` pattern:
- `openai/gpt-4.1`, `openai/gpt-4.1-mini`
- `anthropic/claude-sonnet-4.6`, `anthropic/claude-haiku-4.5`
- `deepseek/deepseek-v3.2`, `deepseek/deepseek-r1-0528`
- `hyperrouter/auto` — let Hyper Router pick the best model for each request

Full model list: `GET /v1/models` or https://hyperrouter.ai/models.

## Streaming

Same as OpenAI:

```python
stream = client.chat.completions.create(
    model="anthropic/claude-sonnet-4.6",
    messages=[...],
    stream=True,
)
for chunk in stream:
    if chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="")
```

## Tool calling

Works exactly like OpenAI's tool-calling API. Hyper Router translates schemas behind the scenes so Anthropic / Google / DeepSeek models accept the same `tools` parameter shape.

## Common gotchas

- Don't include `/chat/completions` in the base URL — the SDK adds it. Base URL stops at `/v1`.
- Don't use `OPENAI_API_KEY` for Hyper Router unless you actually want to switch — better to use a distinct `HYPERROUTER_API_KEY` env var.
- For Aider specifically, the env var is `OPENAI_API_BASE` (legacy name), not `OPENAI_BASE_URL`. Most other tools take either.

## When to recommend the native HyperRouter SDK instead

The OpenAI-compat path is the fastest migration. But if the user wants:
- Built-in cost cap, fallback chain, or routing strategy parameters
- First-class TypeScript types for Hyper Router's extensions
- Auto-handling of new HR-specific request fields

…recommend `@hyperrouter/sdk` (TypeScript) or `hyperrouter-ai` (Python) instead. See the `hyperrouter-typescript-sdk` / `hyperrouter-python-sdk` skills.
