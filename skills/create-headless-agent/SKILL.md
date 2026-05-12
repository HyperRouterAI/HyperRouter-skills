---
description: Scaffold a headless (CLI-only, no UI) agent using Hyper Router. Use when the user asks to build an agent, automation bot, background worker, or scheduled task that calls AI models without a chat UI.
---

# Create a headless agent with Hyper Router

A headless agent is a script that runs in the background — no chat UI, no React frontend. Examples: scheduled report writer, GitHub PR reviewer bot, log triage worker. Use Hyper Router to call models from the script.

## When to use

User says things like:
- "build me an agent that watches X and does Y"
- "I want to automate Z with AI"
- "I need a background bot / cron job that uses an LLM"

If they want a chat UI, this isn't the skill — point them at the `hyperrouter-typescript-sdk` skill for a normal SDK integration.

## Minimal TypeScript scaffold

```ts
// agent.ts
import { HyperRouter } from "@hyperrouter/sdk";

const client = new HyperRouter();  // reads HYPERROUTER_API_KEY env

async function step(messages: Array<{role: string; content: string}>) {
  const response = await client.chat.completions.create({
    model: "anthropic/claude-sonnet-4.6",
    messages,
    tools: TOOLS,
  });
  return response.choices[0].message;
}

const TOOLS = [
  {
    type: "function" as const,
    function: {
      name: "do_thing",
      description: "Do the thing",
      parameters: { type: "object", properties: {} },
    },
  },
];

async function run() {
  let messages: Array<{role: string; content: string}> = [
    { role: "system", content: "You are an agent that..." },
    { role: "user", content: "Start." },
  ];
  for (let i = 0; i < 5; i++) {  // cap loop depth
    const msg = await step(messages);
    messages.push(msg as any);
    if (!msg.tool_calls?.length) break;
    // dispatch tool calls
    for (const tc of msg.tool_calls) {
      const result = await dispatchTool(tc.function.name, JSON.parse(tc.function.arguments));
      messages.push({
        role: "tool",
        content: JSON.stringify(result),
      } as any);
    }
  }
  console.log(messages[messages.length - 1].content);
}

async function dispatchTool(name: string, args: any) {
  if (name === "do_thing") return { ok: true };
  throw new Error(`Unknown tool: ${name}`);
}

run().catch(console.error);
```

Run with: `HYPERROUTER_API_KEY=hr-... npx tsx agent.ts`

## Minimal Python scaffold

```python
# agent.py
from hyperrouter import HyperRouter
import json

client = HyperRouter()  # reads HYPERROUTER_API_KEY

TOOLS = [{
    "type": "function",
    "function": {
        "name": "do_thing",
        "description": "Do the thing",
        "parameters": {"type": "object", "properties": {}},
    },
}]

def dispatch_tool(name, args):
    if name == "do_thing":
        return {"ok": True}
    raise ValueError(f"Unknown tool: {name}")

def step(messages):
    response = client.chat.completions.create(
        model="anthropic/claude-sonnet-4.6",
        messages=messages,
        tools=TOOLS,
    )
    return response.choices[0].message

def run():
    messages = [
        {"role": "system", "content": "You are an agent that..."},
        {"role": "user", "content": "Start."},
    ]
    for _ in range(5):  # cap loop depth
        msg = step(messages)
        messages.append(msg.model_dump())
        if not msg.tool_calls:
            break
        for tc in msg.tool_calls:
            result = dispatch_tool(tc.function.name, json.loads(tc.function.arguments))
            messages.append({
                "role": "tool",
                "tool_call_id": tc.id,
                "content": json.dumps(result),
            })
    print(messages[-1]["content"])

if __name__ == "__main__":
    run()
```

Run with: `HYPERROUTER_API_KEY=hr-... python agent.py`

## What this scaffold provides

- Single-file, runnable agent
- Multi-turn loop with depth cap (`for ... in range(5)`) to prevent runaway
- Tool definition + dispatch
- Reads `HYPERROUTER_API_KEY` from env (don't hardcode keys)
- Default model `anthropic/claude-sonnet-4.6` (good for tool-using agentic work)

## Common extensions

| Need | How |
|---|---|
| Run on schedule | Wrap `run()` in a cron job, GitHub Actions, or systemd timer |
| Persist state between runs | Save `messages` to disk / DB at end of `run()`, load at start |
| Stream output | Pass `stream=True` to `create()`, iterate chunks |
| Cost cap | Track `response.usage.total_tokens` after each step, abort if over threshold |
| Multiple models per task | Pass `model=["...", "..."]` for fallback chain (see `hyperrouter-routing` skill) |
| Web search tool | Use Hyper Router's plugin layer instead of writing your own (see HR docs) |

## Gotchas

- **Don't loop forever**. Always cap the outer `for` loop. 5-10 turns is usually enough; agentic coding can need 20-30.
- **Tool errors crash the loop unless handled**. Wrap `dispatch_tool` in try/except and feed errors back into messages so the model can recover.
- **Streaming + tools is more complex** — tool calls only finalize at end of stream. If first-token-latency matters, stream the final user-facing turn but block on tool turns.
- **`HYPERROUTER_API_KEY` should not be checked into git**. Use env vars, dotenv, or secret manager.
- **For 20+ turn agents, consider `@hyperrouter/agent`** (when it ships) — it handles loop/tool/stop conditions out of the box.
