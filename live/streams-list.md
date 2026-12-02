# List Live Streams (`GET /live/streams`)

Discovery feed returning active (`live`) or past (`ended` / `all`) live streams sorted by `viewerCount DESC`, enriched with host profile metadata and verified badges. Respects B2 privacy (`isPrivate`) and mutual block relationships.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/live/streams`
- **Authentication**: Optional Bearer JWT (required to see live streams from followed private accounts and `isFollowingHost` prioritization)
- **Rate Limit**: `120` requests / minute per user or IP (`ratelimit:live_list`)
- **Service**: `core-api` (Port: `4002`)

---

## Query Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `status` | `live` \| `ended` \| `all` | `live` | Filter by stream lifecycle state |
| `category` | enum | — | Optional category filter (`gaming`, `music`, `talk`, `education`, `other`) |
| `limit` | integer | `20` | Max streams to return (`1-50`) |

---

## Privacy & Security Filtering

- Streams from hosts with `isPrivate: true` are hidden unless the authenticated viewer is the host or an accepted follower.
- Streams from mutually blocked hosts are filtered out.
- Sensitive ingest secrets (`streamKey`, `rtmpUrl`, `whipUrl`) are never returned in discovery responses.
