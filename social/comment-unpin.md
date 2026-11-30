# Unpin Comment (`DELETE /posts/:id/comments/:commentId/pin`)

Removes the pinned status from a comment on a post. Only the post author can unpin comments.

---

## Route Overview

- **Method**: `DELETE`
- **Path**: `/posts/:id/comments/:commentId/pin`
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
| `commentId` | `string` | Yes | Comment ID to unpin (24-character hex ObjectId) |

### Body Parameters
None.

---

## Response

### 204 No Content
Comment unpinned (idempotent if already unpinned).

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `invalid_id` | Post ID or comment ID is not a valid ObjectId |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `forbidden` | Caller is not the post author |
| `404` | `not_found` | Post or comment does not exist |

---

## Curl Example

```bash
curl -i -X DELETE http://localhost:4002/posts/674c1a009a1b2c3d4e5f6780/comments/674c1f2e9a1b2c3d4e5f6789/pin \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response: `HTTP/1.1 204 No Content`.

---

## Related Endpoints

- [Pin Comment](./comment-pin.md)
- [Delete Comment](./comment-delete.md)
