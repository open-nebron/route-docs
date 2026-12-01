# Recommendation Admin Config

Read and update runtime tuning parameters (`feedBlend` weights, `coldStartThreshold`, `cacheTtlSeconds`) stored as overrides in Redis (`config:override`).

## Endpoints
- `GET /admin/config`
- `PATCH /admin/config`

## Authentication
Requires `x-internal-token` matching `INTERNAL_TOKEN` (must be called server-side; e.g. Next.js admin route handler verifies caller's `isAdmin` before attaching `INTERNAL_TOKEN`).
`PATCH /admin/config` is rate-limited to `10/min`.

---

## `GET /admin/config` Response (200 OK)
```json
{
  "feedBlend": {
    "following": 0.4,
    "similarity": 0.3,
    "trending": 0.2,
    "discovery": 0.1
  },
  "coldStartThreshold": 5,
  "cacheTtlSeconds": 300,
  "embeddingsProvider": "openai",
  "embeddingsModel": "text-embedding-3-small",
  "lastAffinityUpdateAt": "2026-12-01T10:00:00.000Z",
  "lastSimilarityUpdateAt": "2026-12-01T08:00:00.000Z"
}
```

---

## `PATCH /admin/config` Request Body
```json
{
  "feedBlend": {
    "following": 0.5,
    "similarity": 0.25,
    "trending": 0.15,
    "discovery": 0.1
  },
  "coldStartThreshold": 5,
  "cacheTtlSeconds": 300
}
```

### Validation Rules
- `feedBlend` weights (`following + similarity + trending + discovery`) must sum to `1.0` within `±0.01`; otherwise returns `400 invalid_feed_blend`.
- Applying a config update clears `feed:*` Redis keys so new requests pick up updated weights immediately.
