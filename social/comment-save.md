# Save Comment (`POST /comments/:id/save`)

Bookmarks a comment for the authenticated user (idempotent).

---

## Route Overview

- **Method**: `POST`
- **Path**: `/comments/:id/save`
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
| `id` | `string` | Yes | Comment ID (24-character hex ObjectId) |

### Body Parameters
None.

---

## Response

### 204 No Content
Comment saved (or already saved by caller).

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `invalid_id` | Comment ID is not a valid ObjectId |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `404` | `not_found` | Comment does not exist or is deleted |

---

## Curl Example

```bash
curl -i -X POST http://localhost:4002/comments/674c1f2e9a1b2c3d4e5f6789/save \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response: `HTTP/1.1 204 No Content`.

---

## Related Endpoints

- [Unsave Comment](./comment-unsave.md)
- [List Saved Comments](./saved-comments-list.md)

---

## Privacy Visibility

- Returns `403 private_account` (with header `X-Private-Account: 1`) if the parent post/reel author's account is private and the viewer is not a follower (or admin). See [privacy-model.md](./privacy-model.md).
