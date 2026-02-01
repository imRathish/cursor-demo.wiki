# Glossary

Definitions of terms used in the cursor-demo project.

| Term | Definition |
|------|------------|
| **RAG** | Retrieval-augmented generation: combine a vector search over documents with an LLM to answer questions. |
| **Embedding** | A numerical vector representing the meaning of text; used for similarity search. |
| **Chunk** | A segment of a document (e.g. a few sentences or paragraphs) used as a unit for indexing. |
| **Qdrant** | Vector database used to store embeddings and run similarity search. |
| **Reranker** | A model or step that reorders retrieved chunks by relevance to the query. |
| **Hybrid search** | Combining keyword (e.g. BM25) and vector search for better recall. |
| **Ingestion** | Process of reading wiki Markdown, chunking, embedding, and writing to the vector DB. |

## Related

See Architecture for how these pieces fit together.
