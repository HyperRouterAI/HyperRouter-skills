---
description: How to use the hyperrouter-ai Python SDK. Use when the user is writing Python code that calls Hyper Router and wants the native SDK.
---

# hyperrouter-ai (Python)

The native Python SDK for Hyper Router. Wraps the `openai` package with HR-specific defaults and typed routing extensions.

## Install

```bash
pip install hyperrouter-ai
```

## Quickstart

```python
from hyperrouter import HyperRouter

client = HyperRouter(api_key="hr-...")
# Or read from env: HyperRouter() picks up HYPERROUTER_API_KEY

response = client.chat.completions.create(
    model="anthropic/claude-sonnet-4.6",
    messages=[{"role": "user", "content": "Hello"}],
)

print(response.choices[0].message.content)
```

## Streaming

```python
stream = client.chat.completions.create(
    model="openai/gpt-4.1",
    messages=[{"role": "user", "content": "Tell me a story"}],
    stream=True,
)

for chunk in stream:
    if chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="")
```

## Async

```python
from hyperrouter import AsyncHyperRouter

async def main():
    client = AsyncHyperRouter(api_key="hr-...")
    response = await client.chat.completions.create(
        model="anthropic/claude-sonnet-4.6",
        messages=[{"role": "user", "content": "Hello"}],
    )
    print(response.choices[0].message.content)
```

## Env vars

- `HYPERROUTER_API_KEY` — required when constructor is called without `api_key`
- `HYPERROUTER_BASE_URL` — override default `https://api.hyperrouter.ai/v1`

## Differences from raw `openai` SDK

Same surface as OpenAI's `openai-python` for `chat.completions`, embeddings, etc. The wrapper adds:

- Default endpoint already pointing at Hyper Router
- Typed support for multi-model fallback (`model=["...", "..."]`)
- Typed support for `model="hyperrouter/auto"` router

## Common patterns

```python
# Multi-model fallback
response = client.chat.completions.create(
    model=["openai/gpt-4.1", "anthropic/claude-sonnet-4.6"],
    messages=[...],
)

# Auto router
response = client.chat.completions.create(
    model="hyperrouter/auto",
    messages=[...],
)
```

## When to use the OpenAI SDK instead

If the codebase already uses `openai` Python SDK and you just want to switch endpoints:

```python
from openai import OpenAI
client = OpenAI(api_key="hr-...", base_url="https://api.hyperrouter.ai/v1")
```

That works too. Use `hyperrouter-ai` for new code or when you want HR-typed routing.
