# Chapter 4 — Function Calling & Tools

## The Core Idea

**The LLM never executes functions.** It only *describes* which function to call and with what arguments. Your code does the actual work.

Three-step loop every time:
1. **LLM plans** — analyzes query, generates a structured `tool_calls` object
2. **Your code executes** — calls the actual function, gets a real result
3. **LLM responds** — receives the result, forms a natural language reply

```
"What's the weather in Tokyo?"
  → LLM: { name: "getWeather", args: { city: "Tokyo" } }
  → Your code: getWeather("Tokyo") → "24°C, sunny"
  → LLM: "Tokyo is currently 24°C and sunny."
```

---

## Creating a Tool

Use `tool()` with a Zod schema for type-safe parameters.

```ts
import { tool } from "langchain";
import * as z from "zod";
import { evaluate } from "mathjs";

const calculatorTool = tool(
  async (input) => {
    try {
      const result = evaluate(input.expression); // mathjs — safe, no eval()
      return `The result is: ${result}`;
    } catch (e) {
      return `Error: ${e instanceof Error ? e.message : String(e)}`;
    }
  },
  {
    name: "calculator",
    description: "Perform mathematical calculations. Use when asked to compute numbers.",
    schema: z.object({
      expression: z.string().describe("Math expression to evaluate, e.g. '25 * 4'"),
    }),
  }
);
```

**Four parts of every tool:**
| Part | Purpose |
|---|---|
| implementation fn | What the tool actually does |
| `name` | How the LLM refers to the tool |
| `description` | How the LLM decides *when* to use it — write this carefully |
| `schema` | Zod object — defines parameters + types the LLM must pass |

> **Security:** Use `mathjs evaluate()` for math, not `eval()` or `Function()`. Zod validates inputs at runtime automatically.

---

## Binding Tools to a Model

```ts
const model = new ChatOpenAI({ model: process.env.AI_MODEL, ... });
const modelWithTools = model.bindTools([calculatorTool]);

const response = await modelWithTools.invoke("What is 25 * 17?");
console.log(response.tool_calls);
// [{ name: "calculator", args: { expression: "25 * 17" }, type: "tool_call", id: "call_abc123" }]
```

`response.content` will be empty — the model returned a tool call, not a text reply.

> **Beta:** Check tool support before binding with `model.profile.toolCalling`. Profile also exposes `structuredOutput`, `imageInputs`, etc.

---

## The Complete 3-Step Execution Loop

```ts
// Step 1: LLM generates the tool call
const response1 = await modelWithTools.invoke("What's the weather in Seattle?");
const toolCall = response1.tool_calls[0];
// { name: "getWeather", args: { city: "Seattle" }, id: "call_xyz" }

// Step 2: YOUR code executes the tool
const toolResult = await weatherTool.invoke(weatherTool.schema.parse(toolCall.args));
// → "Current temperature in Seattle: 62°F"

// Step 3: Send result back so LLM can respond
const messages = [
  { role: "user",      content: "What's the weather in Seattle?" },
  response1,           // LLM's tool call (AIMessage with tool_calls)
  { role: "tool",      content: String(toolResult), tool_call_id: toolCall.id },
];
const finalResponse = await model.invoke(messages);
// → "The current temperature in Seattle is 62°F and it's partly cloudy."
```

The `tool_call_id` in `ToolMessage` links the result back to the specific call — required when multiple tools run in parallel.

---

## Multiple Tools

Bind an array — the LLM picks the right one based on name + description + schema.

```ts
const modelWithTools = model.bindTools([calculatorTool, searchTool, weatherTool]);

await modelWithTools.invoke("What is 125 * 8?");        // → picks: calculator
await modelWithTools.invoke("Capital of France?");       // → picks: search (or answers directly)
await modelWithTools.invoke("Weather in Tokyo?");        // → picks: getWeather
```

> **Note:** Tool selection is probabilistic. For simple queries (basic math, common facts), some models may answer directly instead of calling a tool. Use explicit prompts like "Use the calculator tool to compute..." for more reliable triggering.

---

## Provider Built-in Tools

OpenAI and Anthropic offer pre-built tools — no execution logic needed from you.

```ts
// OpenAI web search
import { ChatOpenAI, tools } from "@langchain/openai";
const model = new ChatOpenAI({ model: "gpt-5-mini" });
const response = await model.invoke("Latest TypeScript 5.9 features?", {
  tools: [tools.webSearch()],
});

// Anthropic web search
import { ChatAnthropic, tools } from "@langchain/anthropic";
const model = new ChatAnthropic({ model: "claude-sonnet-4-5-20250929" });
const response = await model.invoke("Current weather in Seattle?", {
  tools: [tools.webSearch_20250305()],
});
```

| | Custom Tools | Provider Built-in |
|---|---|---|
| Implementation | You write it | Provider handles it |
| Flexibility | Full control | Limited config |
| Use for | Business logic, APIs, DBs | Web search, file search, code interpreter |

---

## Best Practices

**Write clear descriptions** — the description is how the LLM decides to use a tool:
```ts
// bad
description: "Does weather stuff"
// good
description: "Get current weather for a specific city. Returns temperature and conditions."
```

**Describe parameters** — `.describe()` on schema fields guides argument generation:
```ts
schema: z.object({
  city: z.string().describe("The city name, e.g. 'Paris' or 'Tokyo'"),
  units: z.enum(["celsius", "fahrenheit"]).describe("Temperature unit to return"),
})
```

**Always handle errors inside the tool** — return error strings instead of throwing, so the LLM can respond gracefully:
```ts
async (input) => {
  try {
    return await doWork(input);
  } catch (e) {
    return `Error: ${e.message}. Try different parameters.`;
  }
}
```

---

## What's Next

Tools are building blocks. Right now you manually run the 3-step loop. In **Chapter 5 — Agents**, the agent runs this loop automatically, deciding which tools to call and chaining multiple steps together without you writing the control flow.
