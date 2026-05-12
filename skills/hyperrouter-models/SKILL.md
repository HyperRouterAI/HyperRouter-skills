---
description: How to list available Hyper Router models, choose one for a task, and read pricing. Use when the user asks which model to use, how to query the model list, or how much a call will cost.
---

# Hyper Router models

Hyper Router proxies 400+ models from OpenAI, Anthropic, Google, DeepSeek, Meta, Mistral, Qwen, etc. Use this skill when picking the right one for a task or reading the live catalog.

## Model ID convention

`<author>/<slug>`, lowercase.

| Example | Author | Slug |
|---|---|---|
| `openai/gpt-4.1` | OpenAI | gpt-4.1 |
| `anthropic/claude-sonnet-4.6` | Anthropic | claude-sonnet-4.6 |
| `deepseek/deepseek-v3.2` | DeepSeek | deepseek-v3.2 |
| `hyperrouter/auto` | Hyper Router itself | auto (smart routing) |

The model ID goes verbatim into the `model` field of any chat/completions request.

## Listing models programmatically

`GET /v1/models` returns the OpenAI-compatible list:

```python
from openai import OpenAI
client = OpenAI(api_key="hr-...", base_url="https://api.hyperrouter.ai/v1")
for m in client.models.list().data:
    print(m.id)
```

For richer metadata (pricing, context window, capabilities), use the Hyper Router models page or the catalog API:

```bash
curl https://hyperrouter.ai/api/models  # public, no auth needed
```

## Recommended models by task

These are baseline picks the team has tested — fine to start here, swap based on user feedback / cost.

| Task | First choice | Cheaper alt | Tool-calling needed? |
|---|---|---|---|
| Autocomplete (low-latency, short response) | `deepseek/deepseek-v3.2` | `openai/gpt-4.1-mini` | No |
| Chat + edit | `anthropic/claude-sonnet-4.6` | `openai/gpt-4.1` | Yes |
| Agentic coding (multi-step, tool-heavy) | `anthropic/claude-sonnet-4.6` | `openai/gpt-4.1` | Yes |
| Refactor (large context, careful) | `anthropic/claude-sonnet-4.6` | `deepseek/deepseek-v4-pro` | No |
| Reasoning (math, planning) | `deepseek/deepseek-r1-0528` | `openai/o-series` | Sometimes |
| Vision (image input) | `anthropic/claude-sonnet-4.6` | `openai/gpt-4.1` | — |

## Auto router

If the user doesn't know what to pick, set `model: "hyperrouter/auto"`. Hyper Router classifies the request and routes to a good model. Cost similar to mid-tier directly.

## Pricing

Hyper Router charges provider's original price + a 4% platform fee at deposit (PAYG). No per-call markup. Live pricing on each model's page.

## Free tier

`hyperrouter/free` is a router that only routes to free models (limited per-day quota, no credit card needed). Useful for prototyping.

## Gotchas

- **Don't hardcode model lists** — call `/v1/models` or rely on `hyperrouter/auto`. New models get added, old ones get deprecated.
- **Match model to task**: don't use Claude Sonnet for autocomplete (latency too high) or DeepSeek for vision (no image support).
- **Tool-calling support varies**: some open-weight models don't support tools. Check the model's capability flags or stick to first-tier (Claude / GPT / DeepSeek main models).
