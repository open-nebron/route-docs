# Create Live Stream (`POST /live/streams`)

Schedules a new live broadcast with either RTMP ingest (OBS / StreamYard) or WHIP ingest (browser WebRTC camera), provisioning a unique LiveKit room (`live_<streamId>`) and optional LiveKit Ingress endpoint. Enforces a maximum of **1 concurrent active or scheduled stream per host**.

---

## Route Overview

- **Method**: `POST`
- **Path**: `/live/streams`
- **Authentication**: Bearer JWT required
- **Rate Limit**: `3` requests / hour per user (`ratelimit:live_create`)
- **Service**: `core-api` (Port: `4002`)

---

## Request Body

| Field | Type | Required | Description |
|---|---|---|---|
| `title` | string | Yes | Broadcast title (`1-100` characters) |
| `category` | enum | Yes | `gaming`, `music`, `talk`, `education`, or `other` |
| `ingestType` | enum | Yes | `rtmp` (OBS / external encoder) or `whip` (browser camera) |
| `audience` | enum | No | `everyone` (default) or `followers` (follows-only restriction; private accounts always enforce followers) |
| `thumbnailUrl` | string \| null | No | Optional HTTPS URL or inline image data URL (`<= 250KB`, PNG/JPEG/WebP) |

---

## Response (`201 Created`)

### RTMP (`ingestType: "rtmp"`)
```json
{
  "id": "674d...",
  "roomName": "live_674d...",
  "ingestType": "rtmp",
  "rtmpUrl": "rtmp://localhost:1935/live",
  "streamKey": "secret-stream-key"
}
```

### WHIP (`ingestType: "whip"`)
```json
{
  "id": "674d...",
  "roomName": "live_674d...",
  "ingestType": "whip",
  "whipUrl": "http://localhost:8085/w/...",
  "token": "livekit-publisher-jwt",
  "livekitUrl": "ws://localhost:7880"
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Missing title, invalid category, or unsupported ingestType |
| `401` | `unauthorized` | Missing or invalid JWT |
| `409` | `concurrent_stream_limit` | Host already has a `scheduled` or `live` stream |
| `429` | `rate_limit_exceeded` | User exceeded `3` stream creations per hour |
