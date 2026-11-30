# Unlike Comment (`DELETE /comments/:id/like`)

Removes the authenticated user's like from a comment. The operation is idempotent and decrements `likeCount` only if a like existed.

---

## Route Overview

- **Method**: `DELETE`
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
Like removed (or was not liked by caller).

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `invalid_id` | Comment ID is not a valid ObjectId |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `404` | `not_found` | Comment does not exist |

---

## Curl Example

```bash
curl -i -X DELETE http://localhost:4002/comments/674c20109a1b2c3d4e5f6790/like \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response: `HTTP/1.1 204 No Content`.

---

## Related Endpoints

- [Like Comment](./comment-like.md)
- [Remove Comment Reaction](./comment-reactions-delete.md)
