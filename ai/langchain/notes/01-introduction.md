# Chapter 1 — Introduction to LangChain.js

## The Hardware Store Analogy

Building AI apps without LangChain = manufacturing your own bricks.
LangChain.js is the **hardware store** — pre-built components you assemble instead of build.

## 5 Core Abstractions

| Abstraction | Purpose | Covered in |
|---|---|---|
| **Models** | AI "brain" — processes input, generates output | Ch 1 |
| **Prompts** | Reusable templates to structure input | Ch 3 |
| **Tools** | Extend AI with external functions/APIs | Ch 4 |
| **Agents** | AI that reasons and decides which tools to use | Ch 5 |
| **Memory** | Conversation history across turns | Ch 2 |

## Setup — Environment Variables

Credentials go in `.env`, never hardcoded. Three required vars:

```ts
const model = new ChatOpenAI({
  model: process.env.AI_MODEL,
  configuration: { baseURL: process.env.AI_ENDPOINT },
  apiKey: process.env.AI_API_KEY,
});
```

- `AI_MODEL` — which model (e.g. `gpt-5`, `gpt-5-mini`)
- `AI_ENDPOINT` — where the API lives (Microsoft Foundry baseURL)
- `AI_API_KEY` — auth token

Changing provider = update `.env`, not your code.

## Your First Call

```ts
const response = await model.invoke("What is LangChain in one sentence?");
console.log(response.content);
```

`.invoke()` accepts a plain string or a messages array. Returns an `AIMessage` object — text is at `.content`.

## Why Messages, Not Strings?

```ts
const messages = [
  new SystemMessage("You are a helpful assistant who explains things simply."),
  new HumanMessage("Explain quantum computing to a 10-year-old."),
];
const response = await model.invoke(messages);
```

- **SystemMessage** shapes personality/behavior
- **HumanMessage** is the user's input
- Structured messages give you better control than raw strings

## Model Comparison Pattern

Loop through models with the same prompt and time each — useful for picking the right model for your use case.

```ts
const models = ["gpt-5", "gpt-5-mini"];
for (const modelName of models) {
  const model = new ChatOpenAI({ model: modelName, ... });
  const start = Date.now();
  const res = await model.invoke(prompt);
  console.log(`${modelName}: ${Date.now() - start}ms`, res.content);
}
```

`gpt-5` = more capable, slower, pricier. `gpt-5-mini` = faster, cheaper, still good for simple tasks.

## `initChatModel()` vs `ChatOpenAI`

`ChatOpenAI` is what this course uses — explicit, matches Microsoft Foundry's OpenAI-compatible endpoint.

`initChatModel()` is a provider-agnostic alternative. Useful when switching between OpenAI / Anthropic / Google. Not needed here because Foundry uses a `baseURL` override, not Azure-specific auth.
