---
description: How to call Hyper Router from any Anthropic-SDK code (Claude Code, raw @anthropic-ai/sdk). Use when the user wants to route Anthropic SDK calls through Hyper Router instead of api.anthropic.com.
---

# Hyper Router via Anthropic SDK

Hyper Router exposes an Anthropic-compatible `/v1/messages` endpoint that behaves like `api.anthropic.com`. Any code written for `@anthropic-ai/sdk` can call Hyper Router by changing two env vars.

## Base URL and key

- Base URL: `https://api.hyperrouter.ai` (**no `/v1` suffix** — the SDK appends `/v1/messages` itself)
- API keys start with `hr-` (users create them at https://hyperrouter.ai/dashboard)

## Python (anthropic SDK)

```python
import anthropic

client = anthropic.Anthropic(
    base_url="https://api.hyperrouter.ai",
    auth_token="hr-...",   # not api_key — auth_token sends as Bearer
)

message = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello"}],
)
print(message.content[0].text)
```

## TypeScript (anthropic SDK)

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic({
  baseURL: "https://api.hyperrouter.ai",
  authToken: process.env.HYPERROUTER_API_KEY,
});

const message = await client.messages.create({
  model: "claude-sonnet-4-6",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Hello" }],
});
console.log(message.content[0].text);
```

## Claude Code

```bash
export ANTHROPIC_BASE_URL=https://api.hyperrouter.ai
export ANTHROPIC_AUTH_TOKEN=hr-...
export ANTHROPIC_API_KEY=""   # must be explicitly empty to avoid auth-precedence conflicts
claude
```

Or project-level `.claude/settings.local.json`:

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.hyperrouter.ai",
    "ANTHROPIC_AUTH_TOKEN": "hr-...",
    "ANTHROPIC_API_KEY": ""
  }
}
```

## Why no /v1 in the base URL

Anthropic SDKs hard-code the `/v1/messages` path. If you put `/v1` in `base_url`, you get `/v1/v1/messages` → 404. Stop at the host.

OpenAI-compatible base URL is different — that one needs `/v1` because the OpenAI SDK doesn't add it.

## Model IDs

Anthropic-compat endpoint accepts standard Claude model IDs:
- `claude-sonnet-4-6`, `claude-haiku-4-5`, `claude-opus-4-6`
- Note: no `anthropic/` prefix here (that's the OpenAI-compat convention)

If you want to route non-Claude models through this endpoint, it won't work — that's the OpenAI-compat endpoint's job. Anthropic-compat is for Claude models specifically.

## Tool use

Standard Anthropic tool-use API works as-is:

```python
message = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    tools=[{
        "name": "get_weather",
        "description": "Get current weather",
        "input_schema": {...},
    }],
    messages=[...],
)
```

## Common gotchas

- **`/logout` is a slash command inside Claude Code's interactive session**, not a shell command. If switching from a real Anthropic login, run `claude` then type `/logout` inside the session before changing endpoints.
- **Beta header errors**: if you see warnings about `anthropic-beta`, try `export CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` (Claude Code only).
- **Don't use `ANTHROPIC_API_KEY` and `ANTHROPIC_AUTH_TOKEN` together**. With `hr-` keys, use `AUTH_TOKEN` (Bearer) and set `API_KEY=""` explicitly.

## When to recommend OpenAI-compat instead

The Anthropic-compat path is best when the user is:
- Using Claude Code directly
- Already has `@anthropic-ai/sdk` code they don't want to rewrite
- Specifically wants Claude models (no need for multi-provider routing)

For multi-provider workflows (Claude + GPT + DeepSeek in the same agent), use the OpenAI-compat path — see the `hyperrouter-openai-compat` skill.
