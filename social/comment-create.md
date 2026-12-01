# Create Comment (`POST /posts/:id/comments`)

Creates a top-level comment on a post or a threaded reply to an existing comment (`depth` up to 2: top-level `0`, reply `1`, reply-to-reply `2`). Records `comment_thread_depth`, updates `replyCount` on parent comments, and emits `core.comment.created` (or `core.comment.replied`).

---

## Route Overview

- **Method**: `POST`
- **Path**: `/posts/:id/comments`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: 30 requests per hour per user
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <ACCESS_TOKEN>` | Yes | Valid RS256 JWT access token issued by `auth-service` |
| `Content-Type` | `application/json` | Yes | JSON request body |

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | `string` | Yes | Target post ID (24-character hex ObjectId) |

### Body Parameters
| Parameter | Type | Required | Constraints | Description |
|---|---|---|---|---|
| `body` | `string` | Yes | 1–300 characters | Comment text content |
| `parentCommentId` | `string \| null` | No | Valid 24-character hex ObjectId | Parent comment ID when creating a threaded reply |

### Example Request Body
```json
{
  "body": "Great shot! Love the lighting on this.",
  "parentCommentId": "674c1f2e9a1b2c3d4e5f6789"
}
```

---

## Response

### 201 Created
Comment created successfully.

```json
{
  "id": "674c20109a1b2c3d4e5f6790",
  "postId": "674c1a009a1b2c3d4e5f6780",
  "authorId": "6b0ba73a722686b4a2cff69f",
  "parentCommentId": "674c1f2e9a1b2c3d4e5f6789",
  "body": "Great shot! Love the lighting on this.",
  "likeCount": 0,
  "replyCount": 0,
  "pinned": false,
  "deleted": false,
  "likedByMe": false,
  "reactions": [],
  "createdAt": "2026-11-30T14:30:00.000Z",
  "updatedAt": "2026-11-30T14:30:00.000Z"
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `invalid_id` | Post ID or `parentCommentId` is not a valid ObjectId |
| `400` | `validation_error` | `body` is empty, missing, or exceeds 300 characters |
| `400` | `max_thread_depth` | Parent comment is already at maximum reply nesting depth |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `404` | `not_found` | Post or `parentCommentId` does not exist or is deleted |
| `429` | `rate_limit_exceeded` | Exceeded 30 comments per hour |

---

## Curl Example

```bash
curl -i -X POST http://localhost:4002/posts/674c1a009a1b2c3d4e5f6780/comments \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"body":"Great shot!","parentCommentId":null}'
```

Expected response snippet:
```json
{"id":"674c20109a1b2c3d4e5f6790","postId":"674c1a009a1b2c3d4e5f6780","parentCommentId":null,"body":"Great shot!","likeCount":0,"replyCount":0}
```

---

## Related Endpoints

- [Edit Comment](./comment-edit.md)
- [Delete Comment](./comment-delete.md)
- [List Comment Replies](./comment-replies-list.md)
- [Pin Comment](./comment-pin.md)

---

## Privacy Visibility

- Returns `403 private_account` (with header `X-Private-Account: 1`) if the post/reel author's account is private and the viewer is not a follower (or admin). See [privacy-model.md](./privacy-model.md).
