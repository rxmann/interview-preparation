# Chapter 7 — Documents, Embeddings & Semantic Search

## The Pipeline

```
Load → Split → Embed → Vector Store → Similarity Search
```

This is the foundation for RAG: get documents into a searchable form based on **meaning**, not keywords.

---

## Document Loaders

`TextLoader` reads files and returns `Document` objects with `pageContent` and `metadata`.

```ts
import { TextLoader } from "@langchain/classic/document_loaders/fs/text";

const loader = new TextLoader("./data/sample.txt");
const docs = await loader.load(); // returns Document[]

docs[0].pageContent; // the text
docs[0].metadata;    // { source: './data/sample.txt' }
```

Other loaders exist for PDF, web pages, JSON, CSV — same `Document` interface.

---

## Text Splitting

LLMs have context limits and smaller chunks = more precise retrieval. Use `RecursiveCharacterTextSplitter` (recommended — splits on paragraphs, then sentences, then words).

```ts
import { RecursiveCharacterTextSplitter } from "@langchain/textsplitters";

const splitter = new RecursiveCharacterTextSplitter({
  chunkSize: 500,     // target size in characters
  chunkOverlap: 100,  // overlap between adjacent chunks (20% of chunkSize)
});

const chunks = await splitter.createDocuments([text]);
// or: await splitter.splitDocuments(existingDocs)  — preserves metadata
```

**Splitter types:**

| Splitter | How it works |
|---|---|
| `RecursiveCharacterTextSplitter` | Tries paragraphs → sentences → words — best structure preservation |
| `CharacterTextSplitter` | Simple character count split |
| `TokenTextSplitter` | Splits by token count — most precise for LLM limits |

**Tuning guidelines:**
- Start: 500 chars, 100 overlap
- Too few results → increase `chunkSize`
- Results too generic → decrease `chunkSize`
- Context lost at boundaries → increase `chunkOverlap`

---

## Chunk Overlap

Without overlap, sentence boundaries split mid-thought. With 20% overlap, adjacent chunks share text so context is preserved.

```
No overlap:  "The mitochondria is the | powerhouse of the cell" → context lost
With overlap: both chunks include "is the powerhouse"
```

---

## Document Metadata

Metadata is arbitrary key-value pairs attached to a `Document`. It's preserved when splitting.

```ts
import { Document } from "@langchain/core/documents";

const doc = new Document({
  pageContent: "LangChain.js is a framework...",
  metadata: { source: "guide.md", category: "tutorial", date: "2024-01-15" },
});

const chunks = await splitter.splitDocuments([doc]);
chunks[0].metadata; // { source: "guide.md", category: "tutorial", date: "2024-01-15" }
```

Use metadata for: filtering search results, tracking document source, access control, faceted search.

---

## Embeddings

An embedding is a numerical vector that represents the meaning of text. Similar meanings → similar (close) vectors.

```ts
import { OpenAIEmbeddings } from "@langchain/openai";

const embeddings = new OpenAIEmbeddings({
  model: process.env.AI_EMBEDDING_MODEL,
  configuration: { baseURL: process.env.AI_ENDPOINT },
  apiKey: process.env.AI_API_KEY,
});

// Single text
const vector = await embeddings.embedQuery("LangChain makes building AI apps easier");
// vector is an array of 1536 numbers

// Batch (5–10x faster)
const vectors = await embeddings.embedDocuments(["text1", "text2", "text3"]);
```

**Always batch** (`embedDocuments`) when processing multiple texts — far more efficient than looping `embedQuery`.

---

## Cosine Similarity

Measures how similar two vectors are. The standard metric for text embeddings.

```ts
function cosineSimilarity(a: number[], b: number[]): number {
  const dot = a.reduce((sum, val, i) => sum + val * b[i], 0);
  const magA = Math.sqrt(a.reduce((sum, val) => sum + val * val, 0));
  const magB = Math.sqrt(b.reduce((sum, val) => sum + val * val, 0));
  return dot / (magA * magB);
}
```

Score interpretation: 1.0 = identical, 0.85–0.95 = very similar, 0.5–0.7 = somewhat similar, <0.3 = unrelated.

---

## Vector Stores

Databases optimized for storing embeddings and searching by similarity.

```ts
import { MemoryVectorStore } from "@langchain/classic/vectorstores/memory";

// Automatically embeds all docs and stores them
const vectorStore = await MemoryVectorStore.fromDocuments(docs, embeddings);

// Semantic search — finds by meaning, not keywords
const results = await vectorStore.similaritySearch("animals that live indoors", 2);
// returns top 2 Document matches

// With scores
const withScores = await vectorStore.similaritySearchWithScore("indoor pets", 4);
// returns [Document, number][] — higher score = better match
```

**Popular vector stores:**

| Store | Best for |
|---|---|
| `MemoryVectorStore` | Testing, prototypes, small datasets |
| Chroma | Local development |
| Pinecone | Cloud production |
| Qdrant | High performance self-hosted |

---

## Semantic Search vs Keyword Search

**Keyword:** finds exact word matches — misses synonyms, related concepts.  
**Semantic:** understands meaning — "preparing Italian noodles" matches "how do I cook pasta?"

The vector store finds "animals that live indoors" matching "fish live in aquariums" even though "indoors" appears in neither document.

---

## Embedding Properties (Deep Dive)

- **1536 dimensions** (text-embedding-3-small) — each dimension encodes a facet of meaning
- **Cross-lingual:** `Embedding("hello") ≈ Embedding("hola") ≈ Embedding("bonjour")`
- **Context-aware:** `"I'm feeling blue"` ≠ `"The sky is blue"` → different vectors
- **Vector arithmetic:** `Embedding("Puppy") - Embedding("Dog") + Embedding("Cat") ≈ Embedding("Kitten")`
