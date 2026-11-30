# Edit Comment (`PATCH /comments/:id`)

Updates the text body of an existing comment. Only the comment author can edit it, and deleted comments cannot be edited.

---

## Route Overview

- **Method**: `PATCH`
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
| `Content-Type` | `application/json` | Yes | JSON request body |

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | `string` | Yes | Target comment ID (24-character hex ObjectId) |

### Body Parameters
| Parameter | Type | Required | Constraints | Description |
|---|---|---|---|---|
| `body` | `string` | Yes | 1–300 characters | Updated comment text |

### Example Request Body
```json
{
  "body": "Updated thought: love the composition here."
}
```

---

## Response

### 200 OK
Comment updated and returned with `editedAt` populated.

```json
{
  "id": "674c20109a1b2c3d4e5f6790",
  "postId": "674c1a009a1b2c3d4e5f6780",
  "authorId": "6b0ba73a722686b4a2cff69f",
  "body": "Updated thought: love the composition here.",
  "editedAt": "2026-11-30T14:35:00.000Z",
  "updatedAt": "2026-11-30T14:35:00.000Z"
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `invalid_id` | Comment ID is not a valid ObjectId |
| `400` | `validation_error` | `body` is empty or exceeds 300 characters |
| `400` | `comment_deleted` | Target comment has already been deleted |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `forbidden` | Caller is not the comment author |
| `404` | `not_found` | Comment does not exist |

---

## Curl Example

```bash
curl -i -X PATCH http://localhost:4002/comments/674c20109a1b2c3d4e5f6790 \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"body":"Updated thought: love the composition here."}'
```

Expected response snippet:
```json
{"id":"674c20109a1b2c3d4e5f6790","body":"Updated thought: love the composition here.","editedAt":"2026-11-30T14:35:00.000Z"}
```

---

## Related Endpoints

- [Create Comment](./comment-create.md)
- [Delete Comment](./comment-delete.md)
