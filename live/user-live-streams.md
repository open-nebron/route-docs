# List User Live Streams (`GET /users/:userId/live-streams`)

Lists a user's live and past (`ended`) broadcasts enriched with stream stats (`viewerCount`, `peakViewerCount`, `durationSeconds`), respecting private-account and block privacy rules.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/users/:userId/live-streams`
- **Authentication**: Optional Bearer JWT
- **Rate Limit**: `120` requests / minute (`ratelimit:live_list`)
- **Service**: `core-api` (Port: `4002`)

---

## Query Parameters

- `limit`: integer (`1-50`, default `20`)

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `403` | `private_account` | Target user is private and viewer is not a follower |
| `404` | `user_not_found` | User missing, banned, or blocked |
