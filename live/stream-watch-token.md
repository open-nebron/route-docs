# Get Watch Token (`GET /live/streams/:id/watch-token`)

Issues a subscribe-only LiveKit room token (`canSubscribe: true`, `canPublish: false`) for a viewer joining a `live` stream, enforcing `DECISION_LIVE_STREAM_MAX_VIEWERS` (`10000`) and B2 privacy rules.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/live/streams/:id/watch-token`
- **Authentication**: Bearer JWT required
- **Service**: `core-api` (Port: `4002`)

---

## Behavior

1. Validates stream exists and is `live` (returns `410 stream_ended` if ended, `400 stream_not_live` if scheduled).
2. Enforces private-account follower check and mutual block filter.
3. Checks active viewer count (`max(doc.viewerCount, zcard("live:viewers:{streamId}"))`); if non-host viewer would exceed `DECISION_LIVE_STREAM_MAX_VIEWERS` (`10000`), returns `429 stream_full` (`"Stream full"`).
4. Inserts join analytics record into `live_stream_viewers` (30-day TTL).
5. Signs LiveKit `AccessToken` (`4h` TTL).

---

## Response (`200 OK`)

```json
{
  "token": "eyJ...",
  "roomName": "live_674d...",
  "viewerCount": 42,
  "livekitUrl": "ws://localhost:7880"
}
```
