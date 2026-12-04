# List & Inspect Recommendation Experiments

## Endpoints
- `GET /admin/experiments` — Lists all experiments sorted by `createdAt DESC`.
- `GET /admin/experiments/:key` — Returns a single experiment definition by key.

Proxied via `/api/admin/recommendations/experiments` and `/api/admin/recommendations/experiments/:key`.

## Authentication
Internal service token (`x-internal-token`).
