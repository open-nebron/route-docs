# Update Live Location (`PATCH /location/share-live/:shareId`)

Updates the active coordinates of a live location share and publishes `core.location.live_updated` so `chat-service` relays real-time `location.live_update` WebSocket events to conversation subscribers.

---

## Route Overview

- **Method**: `PATCH`
- **Path**: `/location/share-live/:shareId`
- **Authentication**: Bearer JWT required (owner only)
- **Rate Limit**: `120` requests / minute per user (`ratelimit:location_live_update`)
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Path Parameters
- `shareId` (ObjectId string, required)

### JSON Body
| Field | Type | Required | Description |
|---|---|---|---|
| `lat` | number | Yes | Updated latitude (`-90` to `90`), rounded to 3 decimals |
| `lng` | number | Yes | Updated longitude (`-180` to `180`), rounded to 3 decimals |
| `accuracy` | number | No | Updated accuracy in meters (default `50`) |

---

## Response (`200 OK`)

```json
{
  "shareId": "674d...",
  "lat": 51.512,
  "lng": -0.132,
  "accuracy": 12,
  "updatedAt": "2026-12-02T15:05:00.000Z",
  "liveUntil": "2026-12-02T16:00:00.000Z"
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `not_live_share` | Share is static (`liveUntil === null`) or invalid payload |
| `401` | `unauthorized` | Missing or invalid JWT |
| `403` | `forbidden` | Caller is not the owner of this live share |
| `404` | `location_share_not_found` | Share ID does not exist |
| `410` | `location_share_expired` | Share was already revoked or `liveUntil <= now` |
| `429` | `rate_limit_exceeded` | Exceeded `120` updates / minute |
