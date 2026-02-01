# API Reference

Documentation for the cursor-demo API endpoints and usage.

## Endpoints

### GET /health

Returns service health status.

**Response:** `{ "status": "ok" }`

### POST /query

Submit a natural language query. Returns relevant chunks from the indexed wiki.

**Body:** `{ "query": "your question here" }`

### POST /ingest

Trigger a full re-ingestion of wiki content. Use after updating wiki pages.

**Response:** `{ "message": "Ingestion started" }`

## Authentication

All endpoints except `/health` require an API key in the `X-API-Key` header.
