# Save Reel (`POST /reels/:id/save`)

Bookmarks a reel for the authenticated user (idempotent) and emits `core.reel.saved` on the first save.

---

## Route Overview

- **Method**: `POST`
- **Path**: `/reels/:id/save`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: Default Fastify threshold
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <ACCESS_TOKEN>` | Yes | Valid RS256 JWT access token issued by `auth-service` |

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | `string` | Yes | Reel ID (24-character hex ObjectId) |

### Body Parameters
None.

---

## Response

### 204 No Content
Reel saved (or already saved by caller).

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `invalid_id` | Reel ID is not a valid ObjectId |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `404` | `not_found` | Reel does not exist or is deleted |

---

## Curl Example

```bash
curl -i -X POST http://localhost:4002/reels/674c1b009a1b2c3d4e5f6781/save \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response: `HTTP/1.1 204 No Content`.

---

## Related Endpoints

- [Unsave Reel](./reel-unsave.md)
- [List Saved Reels](./saved-reels-list.md)

---

## Privacy Visibility

- Returns `403 private_account` (with header `X-Private-Account: 1`) if the reel author's account is private and the viewer is not a follower (or admin). See [privacy-model.md](./privacy-model.md).
