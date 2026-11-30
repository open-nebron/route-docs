# List Saved Comments (`GET /users/me/saved/comments`)

Returns the authenticated user's bookmarked comments sorted by `savedAt` descending.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/users/me/saved/comments`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: Default Fastify threshold
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <ACCESS_TOKEN>` | Yes | Valid RS256 JWT access token issued by `auth-service` |

### Query Parameters
| Parameter | Type | Required | Constraints | Description |
|---|---|---|---|---|
| `limit` | `integer` | No | `1`–`50` (default `20`) | Maximum number of saved comments to return |
| `before` | `string` | No | ISO 8601 `date-time` | Cursor timestamp for older saves |

---

## Response

### 200 OK
Paginated list of saved comments.

```json
{
  "items": [
    {
      "id": "674c1f2e9a1b2c3d4e5f6789",
      "postId": "674c1a009a1b2c3d4e5f6780",
      "authorId": "6b0ba73a722686b4a2cff69f",
      "body": "Great shot! Love the lighting on this.",
      "savedAt": "2026-11-30T14:22:00.000Z",
      "createdAt": "2026-11-30T14:15:00.000Z"
    }
  ],
  "nextCursor": null
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | `limit` or `before` query parameter is invalid |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |

---

## Curl Example

```bash
curl -i "http://localhost:4002/users/me/saved/comments?limit=20" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"items":[{"id":"674c1f2e9a1b2c3d4e5f6789","postId":"674c1a009a1b2c3d4e5f6780"}],"nextCursor":null}
```

---

## Related Endpoints

- [Save Comment](./comment-save.md)
- [List Saved Posts](./saved-posts-list.md)
