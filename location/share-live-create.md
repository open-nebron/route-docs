# Start Live Location Share (`POST /location/share-live`)

Starts a time-bounded live location share (`15m`, `1h`, or `8h`) inside a chat conversation and inserts a `location_live` message card.

---

## Route Overview

- **Method**: `POST`
- **Path**: `/location/share-live`
- **Authentication**: Bearer JWT required
- **Rate Limit**: `10` requests / minute per user (`ratelimit:location_live_create`)
- **Service**: `core-api` (Port: `4002`)

---

## Request Body

| Field | Type | Required | Description |
|---|---|---|---|
| `conversationId` | string | Yes | Target conversation UUID |
| `lat` | number | Yes | Initial latitude (`-90` to `90`), rounded to 3 decimal places |
| `lng` | number | Yes | Initial longitude (`-180` to `180`), rounded to 3 decimal places |
| `accuracy` | number | No | Accuracy in meters (default `50`) |
| `durationMinutes` | integer | Yes | Must be `15`, `60`, or `480` (max 8h per `DECISION_LIVE_STREAM_MAX_DURATION_HOURS`-aligned cap) |

---

## Response (`201 Created`)

```json
{
  "shareId": "674d...",
  "messageId": "00000000-0000-1000-8000-000000000002",
  "liveUntil": "2026-12-02T16:00:00.000Z",
  "lat": 51.507,
  "lng": -0.128,
  "accuracy": 15
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | `durationMinutes` is not `15`, `60`, or `480`, or invalid coordinates |
| `401` | `unauthorized` | Missing or invalid JWT |
| `403` | `not_a_member` | Caller cannot send messages in this conversation |
| `429` | `rate_limit_exceeded` | User exceeded `10` requests / minute |
