# Internal: List Following User IDs

Returns user IDs that the target user follows from `core-backend` `follows` collection.

## Endpoint
`POST /internal/users/following-ids`

## Authentication
Internal service token required via `x-internal-token` header matching `INTERNAL_TOKEN` (rate-limited at `600/min` per caller). Unauthenticated or mismatched callers receive `401 invalid_internal_token`.

## Request Body
```json
{
  "userId": "usr_123",
  "limit": 1000
}
```

## Response (200 OK)
```json
{
  "followingIds": ["usr_456", "usr_789"]
}
```
