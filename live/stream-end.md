# End Live Stream (`POST /live/streams/:id/end`)

Ends an active or scheduled live stream immediately, records `endedAt`, `endedBy`, `endReason`, and `peakViewerCount`, deletes the LiveKit room and ingress, clears Redis viewer state, and emits `core.live.ended` so connected viewers immediately receive `live.ended` over WebSockets.

---

## Route Overview

- **Method**: `POST`
- **Path**: `/live/streams/:id/end`
- **Authentication**: Bearer JWT required (stream host only)
- **Service**: `core-api` (Port: `4002`)

---

## Request Body (Optional)

```json
{
  "reason": "host_ended"
}
```
Supported reasons: `host_ended`, `livekit_closed`, `max_duration`, `error`.

---

## Response (`204 No Content`)

Idempotent if already ended.

After ending, `GET /live/streams/:id` includes the finalized `summary` payload on `stream`:

```json
{
  "durationSeconds": 420,
  "peakViewerCount": 38,
  "chatMessagesCount": 112,
  "newFollowersCount": 4,
  "heartsCount": 89,
  "topSupporter": {
    "userId": "u_456",
    "username": "alex",
    "name": "Alex",
    "avatarUrl": null,
    "hearts": 25
  }
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `401` | `unauthorized` | Missing or invalid JWT |
| `403` | `forbidden` | Authenticated user is not the host |
| `404` | `stream_not_found` | Stream ID does not exist |
