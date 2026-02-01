# Configuration

Environment variables and settings for cursor-demo.

## Required Variables

| Variable       | Description                    |
|----------------|--------------------------------|
| `OPENAI_API_KEY` | OpenAI API key for embeddings |
| `QDRANT_URL`     | Qdrant vector DB URL          |
| `QDRANT_API_KEY` | Qdrant API key (if required)  |

## Optional Variables

- `WIKI_BASE_URL` – Base URL for the wiki (default: project wiki)
- `CHUNK_SIZE` – Chunk size for splitting documents (default: 512)
- `TOP_K` – Number of chunks to retrieve per query (default: 5)

## Loading Config

Config is loaded from `.env` in the project root. Never commit `.env`; use `.env.example` as a template.
