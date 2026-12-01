# Internal Space Voice Channel Join (`POST /internal/spaces/:spaceId/channels/:chId/join`)

Internal endpoint called by `spaces-service` to verify voice channel permissions, enforce the 25-video-participant limit and AFK mute rules, and issue a LiveKit access token for room `space_{spaceId}_channel_{chId}`.

---

## Route Overview

- **Method**: `POST`
- **Path**: `/internal/spaces/:spaceId/channels/:chId/join`
- **Authentication**: `X-Internal-Token: <INTERNAL_TOKEN>` (or `Authorization: Bearer <INTERNAL_TOKEN>`)
- **Service**: `voice-service` (Port: `4004`)

---

## Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `userId` | `string` | Yes | Authenticated member ID joining the voice channel |
| `isAfkChannel` | `boolean` | No | Set by `spaces-service` when joining the space's configured AFK channel (forces publish disabled / muted) |

---

## Behavior & Response

1. Looks up channel permissions in Redis (`space:perm:{spaceId}:{chId}:{userId}`, 60s TTL) or fetches `GET /spaces/:spaceId/channels/:chId/permissions/:userId` from `spaces-service` using `INTERNAL_TOKEN`.
2. Requires `isMember === true`, `VIEW_CHANNEL`, and `CONNECT` (`403 missing_permission` otherwise). If `spaces-service` is unreachable, fails closed (`503 service_unavailable`).
3. Checks `SPEAK` bit and per-space `serverMuted` state (unless `isAfkChannel: true`) to decide `MICROPHONE` publish grant.
4. Checks `VIDEO` bit (and `!isAfkChannel`) plus active video count against `SPACE_VOICE_VIDEO_LIMIT` (`25`). Only adds `CAMERA` & `SCREEN_SHARE` publish sources when under the 25-video limit (`videoLimitReached: false`).
5. Mints a LiveKit token scoped to `roomName = "space_{spaceId}_channel_{chId}"`, records participant state, emits `voice.spaces.participant_state_changed` (`action: "joined"`), and returns `200 OK`:
```json
{
  "token": "<livekit-jwt>",
  "roomName": "space_<spaceId>_channel_<chId>",
  "room_name": "space_<spaceId>_channel_<chId>",
  "livekitUrl": "<livekit-ws-url>",
  "canPublish": true,
  "canPublishVideo": true,
  "videoLimitReached": false,
  "videoLimit": 25,
  "serverMuted": false,
  "serverDeafened": false
}
```
