# Chapter 8 — Agentic RAG Systems

## Agentic RAG vs Traditional RAG

**Traditional RAG** — always searches, every query:
```
User question → ALWAYS search vector store → retrieve docs → generate answer
```

**Agentic RAG** — agent decides when to search:
```
User question → Agent decides: general knowledge? answer directly. custom data? use retrieval tool.
```

| | Traditional RAG | Agentic RAG |
|---|---|---|
| Efficiency | Searches every time | Only when needed |
| Speed | Slow for simple questions | Fast for simple, thorough for complex |
| Cost | Embedding + search on every query | Lower — skips unnecessary retrieval |
| Complexity | Simple chain | Requires agent loop |

---

## When to Use RAG vs Prompt Engineering

```
Data fits easily in prompt?         → Prompt Engineering
Large knowledge base (100s+ docs)?  → RAG
Frequently updated content?         → RAG
Need source citations?              → RAG
```

**Prompt Engineering** — stuff the context directly into the system prompt. Simple, fast, no infrastructure. Works for small static FAQ-style content.

**RAG** — load docs into a vector store, search at query time. Scalable to millions of docs, stays up-to-date, provides source attribution.

---

## Traditional RAG Pattern (Always-Search)

Uses `createRetrievalChain()` — simple chain that always retrieves before answering.

```ts
import { createRetrievalChain } from "langchain/chains";
import { createStuffDocumentsChain } from "langchain/chains";

const retriever = vectorStore.asRetriever({ k: 2 }); // top 2 docs

const combineDocsChain = await createStuffDocumentsChain({ llm: model, prompt });

const ragChain = await createRetrievalChain({ retriever, combineDocsChain });

const result = await ragChain.invoke({ input: "What is LangChain?" });
// ALWAYS searches even for "What is 2+2?" — wastes API calls
```

---

## Agentic RAG — Wrap Vector Store as a Tool

The key pattern: convert your vector store into a `tool()` and give it to `createAgent()`. The agent then decides when to call it.

```ts
import { createAgent, HumanMessage, tool } from "langchain";
import * as z from "zod";

// 1. Build vector store (from Chapter 7)
const vectorStore = await MemoryVectorStore.fromDocuments(docs, embeddings);

// 2. Wrap it as a retrieval tool
const retrievalTool = tool(
  async (input) => {
    const results = await vectorStore.similaritySearch(input.query, 2);
    return results.map(doc => `[${doc.metadata.source}]: ${doc.pageContent}`).join("\n\n");
  },
  {
    name: "searchCompanyDocs",
    description: "Search company documents for specific information about history, financials, policies. Use when you need factual company data that isn't general knowledge.",
    schema: z.object({
      query: z.string().describe("The search query"),
    }),
  }
);

// 3. Give to agent — it decides when to use it
const agent = createAgent({ model, tools: [retrievalTool] });

// General knowledge → no retrieval
await agent.invoke({ messages: [new HumanMessage("What is 2 + 2?")] });
// → "4" (no tool call)

// Company-specific → triggers retrieval
await agent.invoke({ messages: [new HumanMessage("What was our Q3 2024 revenue?")] });
// → searches docs, returns "$5.2M based on financials-q3-2024.md"
```

**How the agent decides:** it reads the tool's `description`. Write clear descriptions — "use when you need factual company data" tells the agent exactly when to call it.

**Detecting if retrieval was used:**
```ts
const response = await agent.invoke({ messages: [new HumanMessage(question)] });
const usedRetrieval = response.messages.some(msg => msg.tool_calls?.length > 0);
```

---

## Retrieval Strategies

**Default — similarity search:**
```ts
const retriever = vectorStore.asRetriever({ k: 4 }); // top 4 docs
```

**MMR (Maximum Marginal Relevance) — balances relevance with diversity:**
```ts
const retriever = vectorStore.asRetriever({
  searchType: "mmr",
  searchKwargs: { fetchK: 20, lambda: 0.5 }, // lambda: 0=diverse, 1=relevant
});
```

**Score threshold — only return docs above a confidence score:**
```ts
const retriever = vectorStore.asRetriever({
  searchType: "similarity_score_threshold",
  searchKwargs: { scoreThreshold: 0.8 },
});
```

---

## RAG as an MCP Service (Advanced)

Instead of embedding RAG logic in each agent, expose your knowledge base as a shared MCP server. Multiple agents connect to one centralized vector store.

```
Agent 1 ─┐
          ├─→ MCP RAG Server (shared vector store)
Agent 2 ─┘
```

**Benefits:** shared knowledge base, independent scaling, easy updates without redeploying agents, centralized access control.

**When to use:** multiple agents / teams need the same documents. Otherwise embedded RAG is simpler.

**Security note:** this pattern has no built-in auth — add authentication, rate limiting, input validation, and audit logging before exposing over a network.

---

## Advanced RAG Patterns (Beyond This Course)

- **Multi-query RAG** — generate multiple search queries per user question for better coverage
- **Contextual compression** — compress retrieved docs to only the relevant portion
- **Hybrid search** — combine semantic search with keyword (BM25) search
