# Get Profile Location (`GET /location/profile/:userId`)

Returns the target user's approximate profile location if opt-in visibility is enabled and permitted under privacy and block rules.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/location/profile/:userId`
- **Authentication**: Optional Bearer JWT (required when viewing a private account's location as an accepted follower)
- **Rate Limit**: `120` requests / minute per user or IP (`ratelimit:location_read`)
- **Service**: `core-api` (Port: `4002`)

---

## Path Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `userId` | string | Yes | Target profile user ID |

---

## Privacy & Visibility Rules

1. Target account must exist and not be banned.
2. If viewer has a mutual or one-way block with the target user, returns `404 location_not_found`.
3. If target account is private (`isPrivate: true`) and viewer is not the owner or an accepted follower, returns `403 private_account`.
4. If the user has not set a profile location or `visible === false`, returns `404 location_not_found`.

---

## Response (`200 OK`)

```json
{
  "lat": 37.775,
  "lng": -122.419,
  "city": "San Francisco",
  "country": "United States",
  "updatedAt": "2026-12-02T15:00:00.000Z"
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `403` | `private_account` | Target is private and viewer is not a follower |
| `404` | `location_not_found` | User missing, banned, blocked, or location hidden |
| `429` | `rate_limit_exceeded` | Exceeded `120` requests / minute |
