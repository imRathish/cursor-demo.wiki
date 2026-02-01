# Testing

How to run and extend tests for cursor-demo.

## Running Tests

```bash
# Unit tests
pytest tests/ -v

# With coverage
pytest tests/ --cov=src/dockling --cov-report=html
```

## Test Markdown Files

The wiki includes 10 markdown files for testing ingestion and search:

- Getting-Started.md
- API-Reference.md
- Configuration.md
- Changelog.md
- FAQ.md
- Architecture.md
- Testing.md (this file)
- Contributing.md
- Glossary.md
- Deployment.md

Use these to verify chunking, embedding, and retrieval without touching production content.

## Manual Testing

1. Run ingest and confirm all 10+ pages are indexed.
2. Query for terms that appear in specific files (e.g. "API key", "Qdrant").
3. Check that returned chunks match the expected source file.
