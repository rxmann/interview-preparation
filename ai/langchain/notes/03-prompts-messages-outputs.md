# Chapter 3 — Prompts, Messages & Outputs

## Decision Framework: Messages vs Templates

| Approach | Use for | Leads to |
|---|---|---|
| **Messages** (direct arrays) | Agents, dynamic workflows, multi-step reasoning | Ch 5 — Agents |
| **Templates** (variable substitution) | Reusable prompts, RAG systems, consistency | Ch 7 — RAG |

Both produce the same result. The difference is reusability and structure.

---

## Part 1: Message-Based Prompting

### Message Types (quick ref)

| Type | When to use |
|---|---|
| `SystemMessage` | First message — sets persona. Used once. |
| `HumanMessage` | Every user turn |
| `AIMessage` | Prior AI replies — for history or few-shot examples |

### Three Message Syntaxes

All three are equivalent — pick whichever you prefer:

```ts
// 1. Message classes (explicit, used in this course)
new SystemMessage("You are helpful")
new HumanMessage("Hello!")

// 2. Dict format (concise)
{ role: "system", content: "You are helpful" }
{ role: "user", content: "Hello!" }

// 3. String shortcut (quick single message)
await model.invoke("Hello!")  // equivalent to new HumanMessage("Hello!")
```

### Dynamic Message Construction

Build message arrays programmatically — essential for agents that adapt prompts based on runtime data.

```ts
function createConversation(
  role: string,
  examples: { question: string; answer: string }[],
  newQuestion: string,
): BaseMessage[] {
  const messages: BaseMessage[] = [new SystemMessage(`You are a ${role}.`)];

  // Few-shot: inject examples as Human→AI pairs
  examples.forEach(({ question, answer }) => {
    messages.push(new HumanMessage(question));
    messages.push(new AIMessage(answer));
  });

  messages.push(new HumanMessage(newQuestion));
  return messages;
}

const msgs = createConversation(
  "emoji translator",
  [{ question: "happy", answer: "😊" }, { question: "sad", answer: "😢" }],
  "surprised",
);
const response = await model.invoke(msgs); // → 😮
```

This pattern: `SystemMessage` + example pairs + final question = few-shot learning with messages.

---

## Part 2: Template-Based Prompting

### ChatPromptTemplate (chat models)

Defines the full message structure with `{variable}` placeholders. Best for chat models — supports system messages.

```ts
const template = ChatPromptTemplate.fromMessages([
  ["system", "You are a helpful assistant that translates {input_language} to {output_language}."],
  ["human", "{text}"],
]);

const chain = template.pipe(model); // connect template → model

const result = await chain.invoke({
  input_language: "English",
  output_language: "French",
  text: "Hello, how are you?",
});
```

Reuse the same `chain` with different values — template fills in vars each time.

### PromptTemplate (simple strings)

For single-string prompts with no system/human separation.

```ts
const prompt = PromptTemplate.fromTemplate("Write a {adjective} poem about {topic}.");
const filled = await prompt.format({ adjective: "funny", topic: "JavaScript" });
// → "Write a funny poem about JavaScript."
await model.invoke(filled);
```

Use `ChatPromptTemplate` when you need system messages or multi-turn structure.
Use `PromptTemplate` for simple, flat prompts.

### Few-Shot Prompting with Templates

Teach the model by embedding examples in the template itself.

```ts
const exampleTemplate = ChatPromptTemplate.fromMessages([
  ["human", "{input}"],
  ["ai", "{output}"],
]);

const fewShotTemplate = new FewShotChatMessagePromptTemplate({
  examplePrompt: exampleTemplate,
  examples: [
    { input: "happy", output: "😊" },
    { input: "sad", output: "😢" },
    { input: "excited", output: "🎉" },
  ],
  inputVariables: [],
});

// Compose: system + examples + user question
const finalTemplate = ChatPromptTemplate.fromMessages([
  ["system", "Convert emotions to emojis based on these examples:"],
  fewShotTemplate,  // examples injected here
  ["human", "{input}"],
]);

const chain = finalTemplate.pipe(model);
await chain.invoke({ input: "surprised" }); // → 😮
```

### Template Composition

Build reusable prompt pieces and combine them with string concatenation — no special API needed.

```ts
const systemPart = "You are an expert {domain} educator.";
const contextPart = "Teaching level: {level}\nAudience: {audience}";
const taskPart = "Explain {topic} in simple terms.";

const template = ChatPromptTemplate.fromMessages([
  ["system", systemPart + "\n\n" + contextPart], // concatenate pieces
  ["human", taskPart],
]);

await template.pipe(model).invoke({
  domain: "programming",
  level: "beginner",
  audience: "high school students",
  topic: "variables",
});
```

Write shared prompt pieces once, mix and match for different scenarios.

---

## Part 3: Structured Outputs

Force the model to return a specific typed shape — no manual JSON parsing.

### Basic Structured Output

```ts
import * as z from "zod";

const PersonSchema = z.object({
  name: z.string().describe("The person's full name"),
  age: z.number().describe("The person's age in years"),
  email: z.string().email().describe("Email address"),
});

// strict: true = output must exactly match the schema
const structuredModel = model.withStructuredOutput(PersonSchema, { strict: true });

const result = await structuredModel.invoke(
  "My name is Alice Johnson, I'm 28, alice.j@email.com"
);

console.log(result.name);  // "Alice Johnson" — fully typed, no parsing
console.log(result.age);   // 28
```

**Key points:**
- Always add `.describe()` to fields — it goes into the prompt and guides the model
- `strict: true` is recommended — enforces schema compliance
- Uses function calling / tool use under the hood
- Result is TypeScript-typed automatically

### Nested Schemas (objects, arrays, booleans)

```ts
const CompanySchema = z.object({
  name: z.string().describe("Company name"),
  founded: z.number().describe("Year founded"),
  headquarters: z.object({          // nested object
    city: z.string(),
    country: z.string(),
  }).describe("HQ location"),
  products: z.array(z.string()).describe("Main products"),
  isPublic: z.boolean().describe("Publicly traded?"),
});

const structuredModel = model.withStructuredOutput(CompanySchema, { strict: true });

// Combine with a template for structured extraction
const template = ChatPromptTemplate.fromMessages([
  ["system", "Extract company info from the text."],
  ["human", "{text}"],
]);

const chain = template.pipe(structuredModel);
const result = await chain.invoke({ text: "Microsoft was founded in 1975..." });

console.log(result.headquarters.city); // "Redmond"
console.log(result.products);          // ["Windows", "Office", "Azure", "Xbox"]
```

### When to Use Structured Output

- Extracting data from free-form text (emails, documents)
- Inserting into databases (guaranteed field names + types)
- API responses that need a fixed format
- Classification with predefined categories
- RAG systems extracting structured metadata

---

## Quick Reference

```
messages array            → model.invoke(messages)
chat template             → ChatPromptTemplate.fromMessages([["system","..."], ["human","..."]])
string template           → PromptTemplate.fromTemplate("...{var}...")
dynamic message builder   → function returning BaseMessage[]
few-shot (messages)       → push Human+AI pairs before final question
few-shot (templates)      → FewShotChatMessagePromptTemplate({ examples, examplePrompt })
composition               → string concatenation inside fromMessages
pipe to model             → template.pipe(model).invoke({ vars })
structured output         → model.withStructuredOutput(zodSchema, { strict: true })
nested schema             → z.object({ field: z.object({...}) })
arrays in schema          → z.array(z.string())
```
