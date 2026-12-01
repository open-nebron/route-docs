# Get Recommendation Service Health

Liveness, dependency readiness, and active ML embeddings provider status for `recommendation-service`.

## Endpoint
`GET /health`

## Authentication
None (Public health probe).

---

## Response

### 200 OK (Healthy or Gracefully Degraded)
Returned whenever MongoDB (`nebron_recs`) is reachable. If Redis, JWKS, or `core-api` are unavailable, `status` reports `"degraded"` with HTTP `200` so callers can still receive trending/cached fallbacks.

```json
{
  "status": "ok",
  "mongo": "ok",
  "redis": "ok",
  "jwks": "ok",
  "coreApi": "ok",
  "embeddingsProvider": "openai",
  "embeddingsModel": "text-embedding-3-small",
  "version": "1.0.0"
}
```

### 503 Service Unavailable (MongoDB Down)
Returned only when MongoDB is unreachable.

```json
{
  "status": "degraded",
  "mongo": "down",
  "redis": "ok",
  "jwks": "ok",
  "coreApi": "ok",
  "embeddingsProvider": "xenova",
  "embeddingsModel": "Xenova/all-MiniLM-L6-v2",
  "version": "1.0.0"
}
```

### Response Fields
- `status`: `"ok" | "degraded"`
- `mongo`: `"ok" | "down"`
- `redis`: `"ok" | "down"`
- `jwks`: `"ok" | "stale"`
- `coreApi`: `"ok" | "degraded"`
- `embeddingsProvider`: `"openai" | "xenova" | "degraded"` (`"openai"` when `OPENAI_API_KEY` is configured; `"xenova"` otherwise)
- `embeddingsModel`: Active model identifier (`text-embedding-3-small` or `Xenova/all-MiniLM-L6-v2`)
- `version`: Service semantic version (`"1.0.0"`)
