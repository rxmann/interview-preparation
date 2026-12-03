# Generative AI Fundamentals

Notes from learning generative AI concepts, following the LangChain.js for Beginners course (Microsoft) and supplementary resources.

---

## 1. What is Generative AI?

Generative AI refers to AI models that can **generate new content** — text, images, audio, code — rather than just classifying or predicting from existing data.

Key distinction:

- **Discriminative models**: classify or predict (e.g. spam filter, image classifier)
- **Generative models**: produce new outputs (e.g. GPT, DALL·E, Stable Diffusion)

---

## 2. Large Language Models (LLMs)

LLMs are deep learning models trained on massive text corpora to predict the next token in a sequence.

**Core concepts:**

- **Tokens**: chunks of text (roughly 3–4 characters or ~¾ of a word on average)
- **Context window**: the max number of tokens the model can process at once
- **Temperature**: controls output randomness — lower = more deterministic, higher = more creative
- **Top-p / Top-k**: sampling strategies that limit the token pool at each generation step

**How they work (simplified):**

1. Input text is tokenized
2. Tokens are converted to embeddings (vectors)
3. Transformer layers process relationships between tokens (via attention)
4. The model outputs a probability distribution over the vocabulary
5. A token is sampled and appended; repeat until done

**Popular LLMs:**

- OpenAI: GPT-4o, o1
- Anthropic: Claude 3.5 Sonnet, Claude 3 Opus
- Google: Gemini 1.5 Pro
- Meta: Llama 3
- Microsoft: Phi-3

---

## 3. Prompting

How you phrase your input (prompt) dramatically affects the output.

**Prompt components:**

- **System prompt**: sets model behavior/persona (e.g. "You are a helpful assistant")
- **User message**: the actual request
- **Assistant message**: prior model responses (used for multi-turn chat history)

**Prompting techniques:**

| Technique              | Description                                                   |
| ---------------------- | ------------------------------------------------------------- |
| Zero-shot              | No examples — just the instruction                            |
| Few-shot               | 1–3 examples included in the prompt                           |
| Chain-of-thought (CoT) | Ask model to reason step-by-step ("Let's think step by step") |
| ReAct                  | Interleave reasoning + tool actions                           |

---

## 4. Embeddings

Embeddings are **numerical vector representations** of text that capture semantic meaning. Similar concepts have similar (close) vectors.

**Use cases:**

- Semantic search (find similar documents by meaning, not keyword)
- Retrieval-Augmented Generation (RAG)
- Clustering / classification

**How they're used:**

1. Text → embedding model → vector (e.g. 1536 dimensions for `text-embedding-ada-002`)
2. Store vectors in a **vector database** (Pinecone, Chroma, Qdrant, pgvector)
3. At query time: embed the query, do a nearest-neighbor search, retrieve top-k chunks

---

## 5. Retrieval-Augmented Generation (RAG)

RAG grounds LLM responses in **your own data** without fine-tuning.

**Pipeline:**

```
User query
  → embed query
  → vector search → top-k relevant chunks
  → inject chunks into prompt as context
  → LLM generates answer grounded in that context
```

**Why RAG?**

- LLMs have a knowledge cutoff — RAG injects fresh/private data
- Reduces hallucination by giving the model factual source material
- Cheaper than fine-tuning

---

## 6. LangChain

LangChain is a framework for building LLM-powered applications. It provides abstractions for:

- **Models**: wrappers around LLM APIs (OpenAI, Anthropic, etc.)
- **Prompts**: `PromptTemplate`, `ChatPromptTemplate`
- **Chains**: sequences of calls (prompt → LLM → parser)
- **Memory**: persist conversation history across turns
- **Tools & Agents**: let the LLM decide which tools to call and when
- **Retrievers**: interface for fetching relevant documents (used in RAG)
- **Document loaders & text splitters**: ingest and chunk documents

**LangChain Expression Language (LCEL):**

```ts
const chain = prompt.pipe(model).pipe(outputParser);
const result = await chain.invoke({ input: "Hello" });
```

---

## 7. Agents & Tools

An **agent** is an LLM that can decide to call **tools** (functions) based on the user's request, observe results, and loop until it has an answer.

**ReAct loop:**

```
Thought → Action (tool call) → Observation → Thought → ... → Final Answer
```

**Common tools:**

- Web search
- Calculator
- Code interpreter
- Database queries
- Custom API calls

---

## 8. Key Terms Glossary

| Term           | Definition                                                             |
| -------------- | ---------------------------------------------------------------------- |
| Token          | Smallest unit of text a model processes                                |
| Context window | Max tokens model can handle at once                                    |
| Hallucination  | Model confidently states false information                             |
| Fine-tuning    | Additional training on domain-specific data                            |
| RAG            | Retrieval-Augmented Generation — grounding responses in retrieved docs |
| Embedding      | Dense vector representation of text                                    |
| Vector DB      | Database optimized for similarity search over embeddings               |
| Agent          | LLM that can call tools and reason iteratively                         |
| Chain          | Sequence of LLM/tool calls                                             |
| LCEL           | LangChain Expression Language — composable chain syntax                |

---

## Resources

- [LangChain.js for Beginners — Microsoft (GitHub)](https://github.com/microsoft/generative-ai-with-javascript)
- [LangChain.js Docs](https://js.langchain.com)
- [OpenAI Tokenizer](https://platform.openai.com/tokenizer)
- [Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/)
