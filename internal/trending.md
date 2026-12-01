# Internal: Trending Public Content

Returns trending public posts and reels using `core-api` engagement velocity scoring while excluding private accounts, banned accounts, and `excludeAuthorIds`. Used by `recommendation-service` for cold-start fallbacks and the trending blend pool.

## Endpoint
`POST /internal/trending`

## Authentication
`x-internal-token` header matching `INTERNAL_TOKEN` (`600/min` rate limit).

## Request Body
```json
{
  "limit": 50,
  "excludeAuthorIds": ["usr_123", "usr_blocked_1"],
  "viewerId": "usr_123"
}
```

## Response (200 OK)
```json
{
  "posts": [...],
  "reels": [...]
}
```
