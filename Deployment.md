# Deployment

How to deploy cursor-demo in production.

## Docker

A `docker-compose.yml` is provided for local and simple production setups.

```bash
docker-compose up -d
```

This typically starts:

- The application (API + agent)
- Qdrant
- Any required sidecars (e.g. for secrets)

## Environment

Set all required environment variables in the deployment environment (see Configuration). Prefer secrets management (e.g. Kubernetes secrets, AWS Secrets Manager) over plain env files in production.

## Scaling

- **Qdrant:** Can be scaled separately; use a managed Qdrant or cluster for high load.
- **App:** Run multiple instances behind a load balancer; ensure ingest is triggered from a single place or coordinated to avoid duplicate runs.

## Health Checks

Use the `/health` endpoint for load balancer and orchestration health checks. Ensure Qdrant connectivity is validated if you add a custom health implementation.

## Post-Deploy

After deployment, run an initial ingestion so the vector index is populated from the wiki.
