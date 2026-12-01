# Internal: List Bidirectional Blocked User IDs

Returns the union of user IDs blocked by `userId` and user IDs who have blocked `userId` so recommendation candidates never include blocked relationships.

## Endpoint
`POST /internal/users/blocked-ids`

## Authentication
`x-internal-token` header matching `INTERNAL_TOKEN` (`600/min` rate limit; `401 invalid_internal_token` otherwise).

## Request Body
```json
{
  "userId": "usr_123",
  "limit": 500
}
```

## Response (200 OK)
```json
{
  "blockedIds": ["usr_blocked_1"]
}
```
