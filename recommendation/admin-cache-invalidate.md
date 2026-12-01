# Recommendation Admin: Invalidate Cache

Clears Redis recommendation cache keys across a target scope (`feed`, `users`, `similar`, or `all`), optionally scoped to a single `userId`, using `SCAN` pattern deletion.

## Endpoint
`POST /admin/cache/invalidate`

## Authentication
`x-internal-token` matching `INTERNAL_TOKEN` (`30/min` rate limit; server-side only).

---

## Request Body
```json
{
  "scope": "all",
  "userId": "usr_123"
}
```
- `scope`: `"feed" | "users" | "similar" | "all"`
- `userId`: Optional. When omitted, clears all keys in the selected scope.

## Response (200 OK)
```json
{
  "ok": true,
  "scope": "all",
  "deletedKeys": 14
}
```
