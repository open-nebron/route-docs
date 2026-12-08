# Internal: Follower IDs (`POST /internal/users/follower-ids`)

Internal `core-api` route used by `notifications-service` to fan out follower notifications.

- **Service**: `core-api` (`core-backend:4002`)
- **Authentication**: `x-internal-token` header (or `Authorization: Bearer <INTERNAL_TOKEN>`) matching `INTERNAL_TOKEN`

### Request Body
```json
{
  "userId": "uuid",
  "limit": 1000
}
```
- `userId`: Target user ID (`min 1`)
- `limit`: Optional integer (`1–5000`, default `1000`)

### Response (`200 OK`)
```json
{
  "followerIds": ["uuid-1", "uuid-2"]
}
```
