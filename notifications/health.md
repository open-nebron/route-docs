# Notifications Service Health (`GET /health`)

- **Service**: `notifications-service` (Port `4008`)
- **Authentication**: None (Public)

### Response (`200 OK` or `503 Service Unavailable`)
Returns `200` when MongoDB is reachable (`status: "ok"` when MongoDB, Redis, and JWKS are healthy; `status: "degraded"` otherwise) and `503` when MongoDB is down:

```json
{
  "status": "ok",
  "mongo": "ok",
  "redis": "ok",
  "jwks": "ok",
  "version": "1.0.0"
}
```
