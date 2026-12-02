# Stop Live Location Share (`DELETE /location/share-live/:shareId`)

Immediately revokes an active live location share (`revoked: true`) and publishes `core.location.live_stopped` so connected conversation members immediately see `"Location sharing ended"`.

---

## Route Overview

- **Method**: `DELETE`
- **Path**: `/location/share-live/:shareId`
- **Authentication**: Bearer JWT required (owner only)
- **Rate Limit**: `30` requests / minute per user (`ratelimit:location_live_stop`)
- **Service**: `core-api` (Port: `4002`)

---

## Response (`204 No Content`)

Idempotent for the owner: returns `204` even if already revoked; publishes `core.location.live_stopped` on first revocation.

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `401` | `unauthorized` | Missing or invalid JWT |
| `403` | `forbidden` | Caller is not the owner of this live share |
| `404` | `location_share_not_found` | Invalid or missing share ID |
| `429` | `rate_limit_exceeded` | User exceeded `30` requests / minute |
