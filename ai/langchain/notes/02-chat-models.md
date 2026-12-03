# Chapter 2 — Chat Models & Basic Interactions

## Multi-Turn Conversations

Models have **no memory** — they only know what's in the messages array you send. You build history manually.

```ts
const messages: BaseMessage[] = [
  new SystemMessage("You are a helpful coding tutor."),
  new HumanMessage("What is TypeScript?"),
];

const response1 = await model.invoke(messages);
messages.push(new AIMessage(String(response1.content))); // push AI reply into history

messages.push(new HumanMessage("Can you show me an example?"));
const response2 = await model.invoke(messages); // full history sent each time
```

**Key rule:** After every `.invoke()`, push the AI's reply as `new AIMessage(...)` before the next turn — otherwise the model forgets it responded.

## Message Types

| Type | Purpose |
|---|---|
| `SystemMessage` | Sets persona/behavior — goes first, once |
| `HumanMessage` | User input |
| `AIMessage` | Model's prior reply — you push this manually to maintain history |

## Streaming

`.invoke()` waits for the full response. `.stream()` sends tokens as they're generated — better UX for long outputs.

```ts
const stream = await model.stream("Explain how the internet works in 3 paragraphs.");
for await (const chunk of stream) {
  process.stdout.write(chunk.content as string); // print without newline for streaming effect
}
```

**When to use streaming:**
- Long responses, chatbots, anything user-facing
- Not when you need the full response before doing something (parsing, validation)

> **Known limitation:** `withRetry()` doesn't work correctly with `.stream()` — use `.invoke()` for critical calls that need retry logic.

## Model Parameters

| Parameter | Range | Effect |
|---|---|---|
| `temperature` | 0–2 | Randomness — 0 = deterministic, 1 = default/balanced, 2 = creative |
| `maxTokens` | int | Caps response length (~1 token ≈ 4 chars / ¾ of a word) |

```ts
const model = new ChatOpenAI({
  model: process.env.AI_MODEL,
  temperature: 0,     // deterministic
  maxTokens: 500,     // cap response
  ...
});
```

> **Model quirk:** Some models (e.g. `gpt-5-mini`) only support `temperature: 1` (the default). Passing 0 or 2 throws a 400 error. Wrap in try-catch and handle gracefully.

## Error Handling & Retries

Wrap calls in try-catch and use LangChain's built-in `.withRetry()` for automatic exponential backoff.

```ts
const modelWithRetry = model.withRetry({ stopAfterAttempt: 3 });

try {
  const response = await modelWithRetry.invoke("What is LangChain?");
} catch (error: any) {
  if (error.message.includes("429")) console.log("Rate limited — try again shortly.");
  if (error.message.includes("401")) console.log("Check your API key.");
}
```

**What `.withRetry()` does:**
- Retries automatically on 429 (rate limit), 500, timeouts
- Exponential backoff: waits 1s, 2s, 4s... between attempts
- After `stopAfterAttempt` failures, throws the error

**Common errors:**
- `429` — rate limit hit (most common on free tiers)
- `401` — bad API key
- `500` — provider-side issue
- Network timeout — connection problem

## Token Tracking

Every response includes usage metadata. Use it for cost monitoring.

```ts
const response = await model.invoke("Explain TypeScript in 2 sentences.");
const usage = response.usage_metadata;

console.log(usage.input_tokens);   // tokens in your prompt
console.log(usage.output_tokens);  // tokens in the response
console.log(usage.total_tokens);   // what you're billed for
```

- **Input tokens** = your prompt + full conversation history
- **Output tokens** = the model's reply
- Longer history = more input tokens = higher cost per call

## Cost Optimization

**1. Cap response length with `maxTokens`:**
```ts
const model = new ChatOpenAI({ maxTokens: 1000, ... });
```

**2. Trim history — don't send the entire conversation forever:**
```ts
const recentMessages = messages.slice(-10); // keep last 10 messages
const response = await model.invoke(recentMessages);
```

Both reduce tokens sent per request. Models have context window limits (4K–200K+ tokens) — history that exceeds the window gets dropped or errors out.

---

## Appendix: `initChatModel()` — Provider-Agnostic Initialization

LangChain provides `initChatModel()` as an alternative that lets you switch between providers using a string.

```ts
import { initChatModel } from "langchain";

const openaiModel = await initChatModel("openai:gpt-5-mini", {
  apiKey: process.env.OPENAI_API_KEY,
});

const anthropicModel = await initChatModel("anthropic:claude-sonnet-4-6", {
  apiKey: process.env.ANTHROPIC_API_KEY,
});
```

**When to use it:**
- Building frameworks or libraries that need to support multiple providers
- Code that must run against OpenAI, Anthropic, Google, etc. with no changes

**When to use `ChatOpenAI` directly (this course):**
- Microsoft Foundry / Azure-compatible endpoints — use `configuration.baseURL` with `ChatOpenAI`
- `initChatModel("azure_openai:...")` creates `AzureChatOpenAI` and expects `AZURE_OPENAI_*` env vars — not what this course uses

| Feature | `ChatOpenAI` | `initChatModel()` |
|---|---|---|
| Foundry endpoint (`/openai/v1`) | ✅ via `configuration.baseURL` | ⚠️ wrong for `azure_openai` |
| Multi-provider switching | ❌ | ✅ |
| Learning clarity | ✅ explicit | 🔄 moderate |
