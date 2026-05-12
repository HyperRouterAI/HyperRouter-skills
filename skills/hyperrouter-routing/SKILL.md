---
description: How to use Hyper Router's auto router, model fallbacks, and provider preferences. Use when the user wants automatic model selection, retry chains, or wants to prefer specific providers (e.g. Anthropic over OpenAI).
---

# Hyper Router routing

Hyper Router's value beyond "OpenAI-compatible endpoint" is the routing layer — automatic model selection, cross-provider fallback, and provider preferences. Use this skill when the user wants any of those.

## Auto router

Let Hyper Router pick the model for each request:

```python
response = client.chat.completions.create(
    model="hyperrouter/auto",
    messages=[{"role": "user", "content": "..."}],
)
```

`hyperrouter/auto` classifies the prompt (simple chat vs reasoning vs coding vs vision) and routes to a tested model. The chosen model id comes back in response headers (`x-hr-routed-model`).

## Model fallback chain

Pass an array of models. Hyper Router tries them in order; on failure (rate limit, provider outage, content filter), retries the next:

```python
response = client.chat.completions.create(
    model=["anthropic/claude-sonnet-4.6", "openai/gpt-4.1", "deepseek/deepseek-v4-pro"],
    messages=[...],
)
```

Response header `x-hr-fallback-used: true` indicates a fallback was triggered.

## Provider preferences

When multiple providers serve the same model (rare but happens for open-weight models), specify preferred providers:

```python
response = client.chat.completions.create(
    model="deepseek/deepseek-v3.2",
    extra_body={
        "provider": {
            "order": ["fireworks", "together", "anyscale"],
        },
    },
    messages=[...],
)
```

## Free-tier router

`hyperrouter/free` only routes to free-tier models (subject to per-day quota):

```python
response = client.chat.completions.create(
    model="hyperrouter/free",
    messages=[...],
)
```

## Strategy parameter

Tell the auto router what to optimize for:

```python
response = client.chat.completions.create(
    model="hyperrouter/auto",
    extra_body={"routing": {"strategy": "cost"}},   # or "speed", "quality", "auto"
    messages=[...],
)
```

## Combining

You can stack: fallback chain *and* per-model provider preferences *and* a strategy hint.

```python
response = client.chat.completions.create(
    model=["hyperrouter/auto", "anthropic/claude-haiku-4.5"],
    extra_body={"routing": {"strategy": "speed"}},
    messages=[...],
)
```

## Observability

Each response includes routing metadata in headers:

| Header | Meaning |
|---|---|
| `x-hr-routed-model` | Which model actually served the call |
| `x-hr-fallback-used` | `true` if a fallback was triggered |
| `x-hr-provider` | Which upstream provider was used |
| `x-hr-request-id` | Internal trace ID; reference when filing support issues |

## Gotchas

- Fallback chains add latency: on first-model failure, the user waits for both timeouts. Use a short fallback list (2-3 models) unless reliability is critical.
- `hyperrouter/auto` is opinionated. For deterministic behavior in production, pick an explicit model.
- Provider preferences only matter for models served by multiple providers. Most Claude/GPT models have only one upstream.
