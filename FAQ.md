# Frequently Asked Questions

## General

**Q: What is cursor-demo?**  
A: A demo project that indexes a GitHub wiki and answers questions using RAG (retrieval-augmented generation).

**Q: How do I add new wiki pages?**  
A: Edit or add Markdown files in the wiki repo, then run the ingest script or call the `/ingest` endpoint.

**Q: Why are some queries slow?**  
A: First query may be slower due to cold start. Subsequent queries use the vector index and are faster.

## Troubleshooting

**Q: Ingestion fails with "Connection refused".**  
A: Ensure Qdrant is running (e.g. via Docker) and `QDRANT_URL` is correct.

**Q: Queries return no results.**  
A: Run ingestion first. Check that the wiki was cloned and markdown files exist in the wiki directory.
