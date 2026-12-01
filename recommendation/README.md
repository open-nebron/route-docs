# Recommendation Service (`recommendation-service`)

ML-based recommendation microservice (`port 4006`) providing personalized feeds, user suggestions, and similar-content discovery using OpenAI embeddings (`text-embedding-3-small`) with automatic local Xenova (`Xenova/all-MiniLM-L6-v2`) fallback and collaborative filtering.

---

## Stage Roadmap & Status

- **Stage B3-1**: Service skeleton, `nebron_recs` MongoDB schema, `nebron.events` stream consumer, embedding pipeline + batch jobs, and `GET /health`.
- **Stage B3-2**: `GET /recommendations/feed`, `GET /recommendations/users`, and `GET /recommendations/similar-content` with Redis caching, cold-start fallback, B2 privacy enforcement, and `503` graceful degradation.
- **Stage B3-3 (Complete)**: Web UI integration, server-side admin proxy, runtime tuning/cache/jobs/stats admin endpoints, and Playwright smoke tests.

---

## Available Routes

| Route | Method | Description | Doc |
|---|---|---|---|
| `/recommendations/feed` | `GET` | Personalized ML-blended feed with cold-start fallback | [feed-get.md](./feed-get.md) |
| `/recommendations/users` | `GET` | Suggested users (friends-of-friends, similar interests, popular) | [users-get.md](./users-get.md) |
| `/recommendations/similar-content` | `GET` | Cosine-similar posts or reels | [similar-content-get.md](./similar-content-get.md) |
| `/admin/config` | `GET`, `PATCH` | Runtime blend weights, threshold, and cache TTL overrides (`INTERNAL_TOKEN`) | [admin-config.md](./admin-config.md) |
| `/admin/cache/invalidate` | `POST` | Scope/user Redis cache invalidation via `SCAN` (`INTERNAL_TOKEN`) | [admin-cache-invalidate.md](./admin-cache-invalidate.md) |
| `/admin/jobs/run` | `POST` | Immediate async batch job dispatch (`INTERNAL_TOKEN`) | [admin-jobs-run.md](./admin-jobs-run.md) |
| `/admin/stats` | `GET` | Embedding counts, affinity/similarity telemetry, cache hit rate (`INTERNAL_TOKEN`) | [admin-stats.md](./admin-stats.md) |
| `Web Integration` | `Guide` | Next.js proxy, React Query fallback hooks, and admin UI | [integration.md](./integration.md) |
| `/health` | `GET` | Service readiness, dependencies, and embeddings provider status | [service-health.md](./service-health.md) |
| `/docs` | `GET` | Interactive OpenAPI 3.1 UI | OpenAPI |
