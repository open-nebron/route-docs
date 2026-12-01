# List Incoming Follow Requests (`GET /users/me/follow-requests`)

Lists pending follow requests sent to the authenticated user, ordered newest-first.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/users/me/follow-requests`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: 120 requests per minute per authenticated user
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Query Parameters
| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `limit` | `integer` | No | `30` | Page size (`1–50`) |
| `before` | `string` | No | — | ISO-8601 cursor timestamp (`createdAt < before`) |

---

## Response (`200 OK`)

```json
{
  "data": [
    {
      "id": "6b0e5adad102855c3a3738ae",
      "requester": {
        "userId": "22222222-2222-4222-8222-222222222222",
        "username": "req_b",
        "name": "Requester B",
        "avatarUrl": null,
        "verified": false,
        "followerCount": 12,
        "isPrivate": false
      },
      "createdAt": "2026-12-01T05:00:00.000Z"
    }
  ],
  "hasMore": false
}
```

---

## Curl Example

```bash
curl -s "http://localhost:4002/users/me/follow-requests?limit=30" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```
