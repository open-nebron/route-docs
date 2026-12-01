# Save Post (`POST /posts/:id/save`)

Bookmarks a post for the authenticated user (idempotent) and emits `core.post.saved` on the first save.

---

## Route Overview

- **Method**: `POST`
- **Path**: `/posts/:id/save`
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
| `id` | `string` | Yes | Post ID (24-character hex ObjectId) |

### Body Parameters
None.

---

## Response

### 204 No Content
Post saved (or already saved by caller).

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `invalid_id` | Post ID is not a valid ObjectId |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `404` | `not_found` | Post does not exist or is deleted |

---

## Curl Example

```bash
curl -i -X POST http://localhost:4002/posts/674c1a009a1b2c3d4e5f6780/save \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response: `HTTP/1.1 204 No Content`.

---

## Related Endpoints

- [Unsave Post](./post-unsave.md)
- [List Saved Posts](./saved-posts-list.md)

---

## Privacy Visibility

- Returns `403 private_account` (with header `X-Private-Account: 1`) if the target author's account is private and the viewer is not a follower (or admin). See [privacy-model.md](./privacy-model.md).
