# Like Comment (`POST /comments/:id/like`)

Likes a comment on behalf of the authenticated user. The operation is idempotent and increments `likeCount` only on the initial like.

---

## Route Overview

- **Method**: `POST`
- **Path**: `/comments/:id/like`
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
| `id` | `string` | Yes | Target comment ID (24-character hex ObjectId) |

### Body Parameters
None.

---

## Response

### 204 No Content
Comment liked (or already liked by caller).

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `invalid_id` | Comment ID is not a valid ObjectId |
| `400` | `comment_deleted` | Target comment is deleted |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `404` | `not_found` | Comment does not exist |

---

## Curl Example

```bash
curl -i -X POST http://localhost:4002/comments/674c20109a1b2c3d4e5f6790/like \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response: `HTTP/1.1 204 No Content`.

---

## Related Endpoints

- [Unlike Comment](./comment-unlike.md)
- [Add Comment Reaction](./comment-reactions-put.md)

---

## Privacy Visibility

- Returns `403 private_account` (with header `X-Private-Account: 1`) if the parent post/reel author's account is private and the viewer is not a follower (or admin). See [privacy-model.md](./privacy-model.md).
