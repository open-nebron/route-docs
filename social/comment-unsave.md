# Unsave Comment (`DELETE /comments/:id/save`)

Removes a comment bookmark for the authenticated user (idempotent).

---

## Route Overview

- **Method**: `DELETE`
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
Comment bookmark removed (idempotent if not saved).

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `invalid_id` | Comment ID is not a valid ObjectId |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |

---

## Curl Example

```bash
curl -i -X DELETE http://localhost:4002/comments/674c1f2e9a1b2c3d4e5f6789/save \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response: `HTTP/1.1 204 No Content`.

---

## Related Endpoints

- [Save Comment](./comment-save.md)
- [List Saved Comments](./saved-comments-list.md)
