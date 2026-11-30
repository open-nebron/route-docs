# Delete Comment (`DELETE /comments/:id`)

Deletes a comment authored by the caller (or moderated by the post author). If the comment has replies, it is soft-deleted into a thread placeholder so nested replies remain intact; otherwise it is removed and parent counters are decremented.

---

## Route Overview

- **Method**: `DELETE`
- **Path**: `/comments/:id`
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
Comment deleted (or converted to a thread placeholder if child replies exist).

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `invalid_id` | Comment ID is not a valid ObjectId |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `forbidden` | Caller is neither the comment author nor the parent post author |
| `404` | `not_found` | Comment does not exist |

---

## Curl Example

```bash
curl -i -X DELETE http://localhost:4002/comments/674c20109a1b2c3d4e5f6790 \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response: `HTTP/1.1 204 No Content`.

---

## Related Endpoints

- [Create Comment](./comment-create.md)
- [Edit Comment](./comment-edit.md)
- [List Comment Replies](./comment-replies-list.md)

## Notes

- When a parent comment with `replyCount > 0` is deleted, its `deleted` flag becomes `true` and its body is masked while preserving child replies in `GET /comments/:id/replies`.
