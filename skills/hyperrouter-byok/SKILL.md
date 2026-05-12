---
description: How to use Hyper Router's BYOK (Bring Your Own Keys) — let users plug in their own OpenAI/Anthropic/etc keys so Hyper Router uses those instead of HR-paid credits. Use when the user mentions BYOK, free-tier fallback, or wants to use their existing provider keys.
---

# Hyper Router BYOK

BYOK = Bring Your Own Keys. Users link their existing OpenAI / Anthropic / Google / DeepSeek / etc keys to their Hyper Router account, and calls that route to those providers use the user's key (no HR platform fee on those calls).

## Why use BYOK

- **Free tier**: PAYG accounts get 1M free requests/month with BYOK
- **Existing quota**: users with existing API contracts (Anthropic enterprise, Google AI Studio credits) can keep using those quotas through HR
- **Lower platform fee**: no 4% deposit fee on BYOK calls
- **Same routing benefits**: HR still handles model selection, fallback, observability

## Setup (user action, not code)

Users add provider keys at https://hyperrouter.ai/dashboard/byok. Per provider:
- OpenAI: `sk-...` key
- Anthropic: `sk-ant-...` key
- Google AI Studio: API key
- DeepSeek, Mistral, etc.

After adding, **no code change needed** — Hyper Router auto-detects BYOK availability per provider per request.

## Code: same as without BYOK

```python
# This call uses the user's BYOK Anthropic key if it's configured;
# falls back to HR-paid credits if not. No code change.
response = client.chat.completions.create(
    model="anthropic/claude-sonnet-4.6",
    messages=[...],
)
```

Response header `x-hr-byok-used: true` indicates the call used the user's own key.

## Forcing BYOK only

If the user wants "use my key only, never HR credits":

```python
response = client.chat.completions.create(
    model="anthropic/claude-sonnet-4.6",
    extra_body={"byok": {"strict": True}},
    messages=[...],
)
```

If BYOK isn't configured for that provider, the request fails (no HR-credit fallback).

## Forcing HR-credit only

The opposite — use HR-paid credits even if BYOK is available:

```python
response = client.chat.completions.create(
    model="anthropic/claude-sonnet-4.6",
    extra_body={"byok": {"disabled": True}},
    messages=[...],
)
```

## Org-level BYOK

For team accounts, BYOK keys can be added at the Org level. Members of the Org share the team's BYOK keys without each needing to add their own. Configured at https://hyperrouter.ai/dashboard/org/byok.

## Free-tier with BYOK

Free PAYG accounts use this pattern: 1M requests/month for free on BYOK-routed calls, plus 50 requests/day on HR-paid free-tier models.

## Gotchas

- BYOK keys are stored server-side, AES-encrypted. Hyper Router doesn't surface them back to clients.
- Adding BYOK doesn't reduce existing HR credit balance — it just changes which key gets used for new calls.
- BYOK applies per-provider, not per-model. If user adds OpenAI BYOK, all OpenAI-served models use it.
- Don't show users `sk-...` / `sk-ant-...` keys in your UI — they're write-once at the BYOK page.
