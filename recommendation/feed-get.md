# Get Personalized Feed Recommendations

Returns a personalized blended feed (`following` 40%, `similar_interest` 30%, `trending` 20%, `discovery` 10%) or trending fallback for cold-start users, while enforcing B2 private account and block filters.

## Endpoint
`GET /recommendations/feed`

## Authentication
Bearer JWT (`RS256`, issued by `auth-service`).

---

## Query Parameters
| Parameter | Type | Default | Description |
|---|---|---|---|
| `limit` | integer (`1..50`) | `20` | Number of items per page |
| `before` | string | — | Opaque base64url cursor from the previous page (`cursor`) |

---

## Responses

### 200 OK
```json
{
  "data": [
    {
      "contentType": "post",
      "content": {
        "id": "66b0...",
        "body": "Designing scalable feed pipelines #engineering",
        "imageUrl": null,
        "blurhash": null,
        "hashtags": ["engineering"],
        "likeCount": 42,
        "commentCount": 5,
        "saveCount": 8,
        "shareCount": 2,
        "createdAt": "2026-12-01T10:00:00.000Z",
        "author": {
          "userId": "usr_123",
          "username": "alice",
          "name": "Alice",
          "avatarUrl": null,
          "verified": true
        }
      },
      "score": 2.41,
      "reason": "similar_interest"
    }
  ],
  "hasMore": true,
  "cursor": "eyJvZmZzZXQiOjIwLCJsYXN0U2VlbklkIjoiNjZiMCIsInBvb2wiOiJibGVuZGVkIn0",
  "isColdStart": false
}
```

### Cold-Start Fallback
When a user has fewer than `COLD_START_THRESHOLD` (default `5`) interactions in the last 30 days, has no computed affinity yet, or pools return fewer than `5` candidates, trending public content is returned with `"reason": "trending"` and `"isColdStart": true` (cached 600s).

### Caching & Pagination Notes
- Warm responses are cached in Redis at `feed:{userId}:{cursor || 'first'}` for `CACHE_TTL_SECONDS` (`300s`).
- Cursor pagination uses offset-based cursors (`{ offset, lastSeenId, pool }`). New content arriving between page fetches may shift offsets.

### 503 Service Unavailable
Returned when `core-backend` internal endpoints fail critically:
```json
{
  "error": {
    "code": "recommendations_unavailable",
    "message": "Personalized feed temporarily unavailable"
  }
}
```
