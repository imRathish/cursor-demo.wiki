# Architecture

High-level design of the cursor-demo system.

## Components

1. **Wiki Fetcher** – Fetches Markdown content from the wiki (local clone or remote).
2. **Chunker** – Splits documents into overlapping chunks with configurable size.
3. **Indexer** – Generates embeddings via OpenAI and stores them in Qdrant.
4. **Retriever** – Hybrid search (keyword + vector) to find relevant chunks.
5. **Reranker** – Optionally reranks results for better precision.
6. **Agent** – Orchestrates retrieval and LLM to produce answers.

## Data Flow

```
Wiki (Markdown) → Chunker → Embeddings → Qdrant
                                    ↑
User Query → Retriever → Reranker → Agent → Answer
```

## Tech Stack

- **Embeddings:** OpenAI text-embedding-3-small
- **Vector DB:** Qdrant
- **LLM:** OpenAI GPT-4 (or configurable)
- **Framework:** Python, FastAPI (if applicable)
