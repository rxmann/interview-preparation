# Chapter 5 — Agents

## What is an Agent?

An agent is an LLM that autonomously decides which tools to use, runs them, observes results, and loops until it has a final answer — no hardcoded control flow from you.

**Standard LLM:**
```
"What's the weather in Paris?" → "I cannot access real-time weather data..."
```
**Agent with tools:**
```
"What's the weather in Paris?"
  → Thinks: use getWeather
  → Calls: getWeather({ city: "Paris" }) → "18°C, partly cloudy"
  → Responds: "It's 18°C and partly cloudy in Paris."
```

---

## The ReAct Pattern

**ReAct = Reasoning + Acting.** Agents loop through this until they reach a final answer:

```
Thought  → What do I need to do?
Action   → Call a tool
Observe  → What did the tool return?
(repeat)
Final Answer → Respond to the user
```

**Example — multi-step:**
```
"Calculate 25 * 17, then tell me if it's prime."

Thought 1: Need to calculate 25 * 17
Action 1: calculator({ expression: "25 * 17" }) → 425

Thought 2: Need to check if 425 is prime
Action 2: isPrime({ number: 425 }) → false (divisible by 5)

Final Answer: "25 * 17 = 425, which is not prime — it's divisible by 5."
```

---

## `createAgent()` — Recommended API

Handles the ReAct loop automatically. No manual invoke → execute → loop code needed.

```ts
import { createAgent, HumanMessage } from "langchain";

const agent = createAgent({
  model,
  tools: [calculatorTool],
});

const response = await agent.invoke({ messages: [new HumanMessage("What is 125 * 8?")] });
const answer = response.messages[response.messages.length - 1].content;
// → "125 × 8 = 1000"
```

What `createAgent()` handles for you:
- Full ReAct loop (Thought → Action → Observation → repeat)
- Message history management
- Iteration limits (prevents infinite loops)
- Error handling

---

## Multiple Tools — Agent Auto-Selects

Pass all tools, let the agent pick the right one based on descriptions.

```ts
const agent = createAgent({
  model,
  tools: [calculatorTool, weatherTool, searchTool],
});

await agent.invoke({ messages: [new HumanMessage("What is 50 * 25?")] });       // → calculator
await agent.invoke({ messages: [new HumanMessage("Weather in Tokyo?")] });       // → weatherTool
await agent.invoke({ messages: [new HumanMessage("Tell me about LangChain")] }); // → searchTool
```

The agent reads tool names + descriptions to decide — this is why clear descriptions matter.

---

## Middleware

Middleware intercepts agent behavior without changing your tools or core logic — think plugins.

```ts
import { createAgent, createMiddleware } from "langchain";

// wrapModelCall — intercepts calls TO the model
const dynamicModel = createMiddleware({
  name: "DynamicModelSelection",
  wrapModelCall: (request, handler) => {
    if (request.messages.length > 10) {
      return handler({ ...request, model: capableModel }); // upgrade model mid-conversation
    }
    return handler(request);
  },
});

// wrapToolCall — intercepts tool executions
const errorHandler = createMiddleware({
  name: "ToolErrorHandler",
  wrapToolCall: async (request, handler) => {
    try {
      return await handler(request);
    } catch (error) {
      return { content: `Error: ${error.message}. Let me try another approach.` };
    }
  },
});

const agent = createAgent({
  model,
  tools: [calculatorTool, searchTool],
  middleware: [dynamicModel, errorHandler], // applied in order
});
```

| Hook | Use for |
|---|---|
| `wrapModelCall` | Dynamic model selection, logging, context injection |
| `wrapToolCall` | Error handling, retries, permission checks, result transformation |

---

## Built-in Middleware — `summarizationMiddleware`

Long conversations eventually exceed the model's context window. `summarizationMiddleware` auto-summarizes old messages when thresholds are hit.

```ts
import { createAgent, summarizationMiddleware } from "langchain";

const agent = createAgent({
  model,
  tools: [researchTool],
  middleware: [
    summarizationMiddleware({
      model,                                  // model used to write the summary
      trigger: { tokens: 200, messages: 4 }, // AND logic — both must be exceeded
      keep: { messages: 2 },                 // keep 2 most recent messages after summarizing
    }),
  ],
});
```

**Trigger logic:**
- Single object `{ tokens: 1000, messages: 8 }` → AND — both must be met
- Array `[{ tokens: 2000 }, { messages: 10 }]` → OR — either triggers it

**Keep — pick exactly one:**
- `{ messages: N }` — keep N recent messages
- `{ tokens: N }` — keep N tokens worth
- `{ fraction: 0.3 }` — keep 30% of context window

When summarization fires, older messages are replaced by a condensed summary. The agent keeps coherence without blowing the context window.

---

## Manual ReAct Loop (Under the Hood)

`createAgent()` abstracts this, but understanding the manual loop explains what it's doing. The pattern:

1. Send messages to model with `.bindTools()`
2. If response has `tool_calls` → execute them, push `AIMessage` + `ToolMessage` to history
3. If no `tool_calls` → final answer, break

```ts
const modelWithTools = model.bindTools([calculatorTool]);
let messages: any[] = [new HumanMessage("What is 125 * 8?")];
const maxIterations = 5;

for (let i = 0; i < maxIterations; i++) {
  const response = await modelWithTools.invoke(messages);

  if (!response.tool_calls?.length) {
    console.log("Final answer:", response.content);
    break;
  }

  const toolCall = response.tool_calls[0];
  const toolResult = await calculatorTool.invoke(calculatorTool.schema.parse(toolCall.args));

  messages.push(
    new AIMessage({ content: response.content, tool_calls: response.tool_calls }),
    new ToolMessage({ content: String(toolResult), tool_call_id: toolCall.id || "" })
  );
}
```

**Key guards:** Always set `maxIterations` — a stuck agent can loop forever. Prefer `createAgent()` in practice.

---

## Common Bugs & Fixes

**Agent loops forever:**
- Tool descriptions are too vague — agent can't decide to stop
- Tools return unhelpful results — agent retries the same thing
- Fix: make tool return descriptive strings, not bare values (`"Result: 42"` not `"42"`)

**Wrong tool chosen:**
```ts
// bad
description: "Does calculations"
// good
description: "Perform mathematical calculations like addition, multiplication, percentages. Use when asked to compute numbers."
```

**Tool name mismatch error:**
- `name:` in your `tool()` definition must exactly match what the LLM generates
- If the agent calls `"calc"` but you defined `"calculator"` → it breaks

**`tool_calls` is undefined:**
- You forgot `.bindTools()` — `createAgent()` handles this, but in manual loops always check

**Agent stuck repeating same tool:**
- Tool response doesn't give the agent enough to move forward
- Return descriptive results: `"The result of 25 * 17 is 425."` not just `"425"`
