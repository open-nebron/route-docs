# Pin Comment (`POST /posts/:id/comments/:commentId/pin`)

Pins a comment to the top of a post's comment list. Only the post author can pin comments, with a maximum of 3 pinned comments per post.

---

## Route Overview

- **Method**: `POST`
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
| `commentId` | `string` | Yes | Comment ID to pin (24-character hex ObjectId) |

### Body Parameters
None.

---

## Response

### 204 No Content
Comment pinned to the post.

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `invalid_id` | Post ID or comment ID is not a valid ObjectId |
| `400` | `pin_limit_exceeded` | Post already has the maximum of 3 pinned comments |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `forbidden` | Caller is not the post author |
| `404` | `not_found` | Post or comment does not exist |

---

## Curl Example

```bash
curl -i -X POST http://localhost:4002/posts/674c1a009a1b2c3d4e5f6780/comments/674c1f2e9a1b2c3d4e5f6789/pin \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response: `HTTP/1.1 204 No Content`.

---

## Related Endpoints

- [Unpin Comment](./comment-unpin.md)
- [Create Comment](./comment-create.md)
