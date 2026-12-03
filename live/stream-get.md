# Get Single Live Stream (`GET /live/streams/:id`)

Fetches metadata for a single `live` or `ended` live stream (or a `scheduled` stream when requested by its host), enforcing B2 private-account and block checks.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/live/streams/:id`
- **Authentication**: Optional Bearer JWT
- **Rate Limit**: `120` requests / minute (`ratelimit:live_list`)
- **Service**: `core-api` (Port: `4002`)

---

## Privacy & Field Redaction

- Returns `403 private_account` if the host is private and the viewer is not a follower (or `403 followers_only` if `audience: "followers"`).
- Returns `404 stream_not_found` for blocked viewers, banned hosts, or `scheduled` streams accessed by non-hosts.
- Includes `rtmpUrl`, `streamKey`, and `whipUrl` **only** when `viewerUserId === hostId`.

## Response Fields (`200 OK`)

Returns `{ stream }` including:
- `status`: `"scheduled" | "live" | "ended"`
- `endedAt`: ISO timestamp (`string | null`) when ended
- `endedBy`: Host `userId` (`string | null`), or `null` when ended by timeout/LiveKit webhook
- `endReason`: `"host_ended" | "livekit_closed" | "max_duration" | "error" | null`
- `isFollowingHost`: `boolean` (included when authenticated non-host caller)
- `isMutedInChat`: `boolean` (included when authenticated non-host caller; reflects active `relationships` chat mute/block)
- `summary`: Finalized metrics (`durationSeconds`, `peakViewerCount`, `chatMessagesCount`, `newFollowersCount`, `heartsCount`, `topSupporter`) populated for ended streams and for the host (also aggregated into creator `/analytics/live`).
