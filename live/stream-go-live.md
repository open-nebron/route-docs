# Go Live (`POST /live/streams/:id/go-live`)

Transitions a `scheduled` live stream created by the host to `live`, sets `startedAt`, publishes `core.live.started` to the event bus, and fans out real-time `"live.started"` WebSocket notifications to non-blocked, unmuted followers.

---

## Route Overview

- **Method**: `POST`
- **Path**: `/live/streams/:id/go-live`
- **Authentication**: Bearer JWT required (stream host only)
- **Service**: `core-api` (Port: `4002`)

---

## Response (`204 No Content`)

Stream status becomes `live`. Accepted followers connected to `chat-service` WebSockets receive `{ "type": "live.started", "payload": { ... } }` on `ws:user:{followerId}`.

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `401` | `unauthorized` | Missing or invalid JWT |
| `403` | `forbidden` | Authenticated user is not the stream's `hostId` |
| `404` | `stream_not_found` | Stream ID does not exist |
| `409` | `stream_ended` | Stream has already ended and cannot be restarted |
