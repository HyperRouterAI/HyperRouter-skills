# Hyper Router Agent Skills

A collection of [Agent Skills](https://agentskills.io) for building with [Hyper Router](https://hyperrouter.ai) — a unified gateway for 400+ AI models.

These skills teach AI coding assistants (Claude Code, Cursor, GitHub Copilot, OpenCode, …) how to use Hyper Router's API and SDKs. When you ask your AI assistant "build me an agent that uses Hyper Router", it loads the relevant skill and writes correct, idiomatic code.

## Skills

| Skill | What it teaches |
|---|---|
| [`hyperrouter-typescript-sdk`](./skills/hyperrouter-typescript-sdk/) | How to use `@hyperrouter/sdk` from TypeScript / JavaScript |
| [`hyperrouter-python-sdk`](./skills/hyperrouter-python-sdk/) | How to use `hyperrouter-ai` from Python |
| [`hyperrouter-openai-compat`](./skills/hyperrouter-openai-compat/) | How to use Hyper Router from any OpenAI-SDK code with two env vars |
| [`hyperrouter-anthropic-compat`](./skills/hyperrouter-anthropic-compat/) | How to use Hyper Router from Anthropic-SDK code (Claude Code, raw `@anthropic-ai/sdk`) |
| [`hyperrouter-models`](./skills/hyperrouter-models/) | Querying available models, choosing one for your task, pricing |
| [`hyperrouter-routing`](./skills/hyperrouter-routing/) | Auto router, model fallbacks, provider preferences |
| [`hyperrouter-byok`](./skills/hyperrouter-byok/) | Bring your own keys for free-tier fallback |
| [`create-headless-agent`](./skills/create-headless-agent/) | Scaffold a CLI-only agent (no UI) that uses Hyper Router |

## Install (Claude Code)

```
/plugin marketplace add hyperrouter/skills
/plugin install hyperrouter@hyperrouter
```

## Install (Cursor)

Cursor Settings → Rules → Add Rule → Remote Rule (GitHub) → `hyperrouter/skills`.

## Install (GitHub CLI 2.90+)

```bash
gh skill install hyperrouter/skills hyperrouter-typescript-sdk
```

## Format

Each skill is a directory with a `SKILL.md` file. The frontmatter `description` tells the AI assistant when to load the skill; the body has the reference content (API signatures, code examples, common gotchas).

This matches the [Agent Skills](https://agentskills.io) open standard, so the same skills work across multiple AI coding assistants.

## License

MIT
