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

- Returns `403 private_account` if the host is private and the viewer is not a follower.
- Returns `404 stream_not_found` for blocked viewers, banned hosts, or `scheduled` streams accessed by non-hosts.
- Includes `rtmpUrl`, `streamKey`, and `whipUrl` **only** when `viewerUserId === hostId`.
