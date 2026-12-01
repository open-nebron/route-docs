# Recommendation Service (`recommendation-service`)

ML-based recommendation microservice (`port 4006`) providing personalized feeds, user suggestions, and similar-content discovery using OpenAI embeddings (`text-embedding-3-small`) with automatic local Xenova (`Xenova/all-MiniLM-L6-v2`) fallback and collaborative filtering.

---

## Stage Roadmap & Status

- **Stage B3-1 (Current)**: Service skeleton, `nebron_recs` MongoDB schema (`content_embeddings`, `user_interactions`, `user_content_affinity`, `user_similarity`, `recommendation_cache_log`, `content_metadata`), `nebron.events` stream consumer, embedding pipeline + batch jobs, and `GET /health`.
- **Stage B3-2 (Upcoming)**: `GET /recommendations/feed`, `GET /recommendations/users`, and `GET /recommendations/similar-content` (enforcing B2 private account visibility).
- **Stage B3-3 (Upcoming)**: Web integration + admin tuning/stats/cache/job endpoints.

---

## Available Routes

| Route | Method | Description | Doc |
|---|---|---|---|
| `/health` | `GET` | Service readiness, dependencies, and embeddings provider status | [service-health.md](./service-health.md) |
| `/docs` | `GET` | Interactive OpenAPI 3.1 UI | OpenAPI |
