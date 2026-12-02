# Get Location Share Details (`GET /location/share/:shareId`)

Retrieves a static or active live location share for a conversation participant. Enforces conversation membership, revocation checks, and live expiration (+ 60s clock-skew grace window).

---

## Route Overview

- **Method**: `GET`
- **Path**: `/location/share/:shareId`
- **Authentication**: Bearer JWT required
- **Rate Limit**: `120` requests / minute per user (`ratelimit:location_read`)
- **Service**: `core-api` (Port: `4002`)

---

## Access & Expiration Rules

1. Caller must either be `ownerId` or pass `POST /internal/conversations/:conversationId/check-member` (`isMember: true`).
2. If `revoked === true`, returns `410 location_share_ended`.
3. If `liveUntil` is set and `now > liveUntil + 60_000ms`, returns `410 location_share_ended`.

---

## Response (`200 OK`)

```json
{
  "shareId": "674d...",
  "ownerId": "uuid",
  "scope": "conversation",
  "conversationId": "conv-uuid",
  "lat": 51.507,
  "lng": -0.128,
  "accuracy": 15,
  "isLive": true,
  "liveUntil": "2026-12-02T16:00:00.000Z",
  "messageId": "msg-uuid",
  "revoked": false,
  "createdAt": "2026-12-02T15:00:00.000Z",
  "updatedAt": "2026-12-02T15:05:00.000Z"
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `401` | `unauthorized` | Missing or invalid JWT |
| `403` | `not_a_member` | Viewer is not a member of the conversation |
| `404` | `location_share_not_found` | Share ID does not exist |
| `410` | `location_share_ended` | Share was stopped or expired past grace window |
| `429` | `rate_limit_exceeded` | Viewer exceeded `120` requests / minute |
