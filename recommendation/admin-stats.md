# Recommendation Admin: Statistics

Returns embedding coverage counts by provider, tracked interactions, computed affinity/similarity user counts, affinity age, and Redis feed cache hit rate.

## Endpoint
`GET /admin/stats`

## Authentication
`x-internal-token` matching `INTERNAL_TOKEN` (server-side only).

---

## Response (200 OK)
```json
{
  "totalEmbeddings": 420,
  "embeddingsByProvider": {
    "openai": 400,
    "xenova": 20
  },
  "totalInteractions": 3890,
  "usersWithAffinity": 115,
  "usersWithSimilarity": 110,
  "avgAffinityComputeAgeHours": 2.15,
  "feedCacheHitRate": 0.7824
}
```

Also supplemented by `GET /admin/recommendations/preview?userId=<id>&limit=20` for raw admin feed debugging.
