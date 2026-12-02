# Share Static Location (`POST /location/share-static`)

Shares a one-shot static coordinate pin into a chat conversation (DM, group, or space channel) after verifying membership/send permission.

---

## Route Overview

- **Method**: `POST`
- **Path**: `/location/share-static`
- **Authentication**: Bearer JWT required
- **Rate Limit**: `30` requests / minute per user (`ratelimit:location_static`)
- **Service**: `core-api` (Port: `4002`)

---

## Request Body

| Field | Type | Required | Description |
|---|---|---|---|
| `conversationId` | string | Yes | Destination conversation or channel UUID |
| `lat` | number | Yes | Latitude (`-90` to `90`), rounded to 3 decimal places |
| `lng` | number | Yes | Longitude (`-180` to `180`), rounded to 3 decimal places |
| `accuracy` | number | No | Reported accuracy radius in meters (default `50`) |

---

## Downstream Chat Integration

1. Calls `chat-service` `POST /internal/conversations/:conversationId/check-member` to confirm `isMember && canSend`.
2. Persists a document in `location_shares` (`scope: "conversation"`, `liveUntil: null`).
3. Calls `chat-service` `POST /internal/conversations/:conversationId/location-message` with `kind: "location_static"` and body `{"shareId": "..."}`.

---

## Response (`201 Created`)

```json
{
  "shareId": "674d...",
  "messageId": "00000000-0000-1000-8000-000000000001",
  "lat": 40.713,
  "lng": -74.006,
  "accuracy": 30
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Invalid coordinates or missing fields |
| `401` | `unauthorized` | Missing or invalid JWT |
| `403` | `not_a_member` | Caller is not a permitted sender in the conversation |
| `429` | `rate_limit_exceeded` | User exceeded `30` requests / minute |
