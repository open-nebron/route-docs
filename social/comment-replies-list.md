# List Comment Replies (`GET /comments/:id/replies`)

Returns paginated replies for a top-level comment, including batch-loaded emoji reactions (`reactions: [{ emoji, count, userIds }]`) and block-filtered authors.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/comments/:id/replies`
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
| `id` | `string` | Yes | Parent comment ID (24-character hex ObjectId) |

### Query Parameters
| Parameter | Type | Required | Constraints | Description |
|---|---|---|---|---|
| `limit` | `integer` | No | `1`–`50` (default `20`) | Maximum number of replies to return |
| `before` | `string` | No | ISO 8601 `date-time` | Cursor timestamp for older replies |

---

## Response

### 200 OK
Paginated list of replies.

```json
{
  "items": [
    {
      "id": "674c21059a1b2c3d4e5f6791",
      "postId": "674c1a009a1b2c3d4e5f6780",
      "parentCommentId": "674c1f2e9a1b2c3d4e5f6789",
      "authorId": "6b0ba73a722686b4a2cff69f",
      "author": {
        "userId": "6b0ba73a722686b4a2cff69f",
        "username": "alex.smith",
        "name": "Alex Smith",
        "avatarUrl": null
      },
      "body": "Totally agree!",
      "likeCount": 2,
      "replyCount": 0,
      "likedByMe": false,
      "reactions": [
        { "emoji": "🔥", "count": 1, "userIds": ["6b0ba73a722686b4a2cff69f"] }
      ],
      "createdAt": "2026-11-30T14:32:00.000Z"
    }
  ],
  "nextCursor": null
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `invalid_id` | Parent comment ID is not a valid ObjectId |
| `400` | `validation_error` | `limit` or `before` query parameter is invalid |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `404` | `not_found` | Parent comment does not exist |

---

## Curl Example

```bash
curl -i "http://localhost:4002/comments/674c1f2e9a1b2c3d4e5f6789/replies?limit=20" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"items":[{"id":"674c21059a1b2c3d4e5f6791","parentCommentId":"674c1f2e9a1b2c3d4e5f6789","body":"Totally agree!"}],"nextCursor":null}
```

---

## Related Endpoints

- [Create Comment](./comment-create.md)
- [Get Comment Reactions](./comment-reactions-get.md)

---

## Privacy Visibility

- Returns `403 private_account` (with header `X-Private-Account: 1`) if the parent post/reel author's account is private and the viewer is not a follower (or admin). See [privacy-model.md](./privacy-model.md).
