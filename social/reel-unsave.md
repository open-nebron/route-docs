# Unsave Reel (`DELETE /reels/:id/save`)

Removes a reel bookmark for the authenticated user (idempotent).

---

## Route Overview

- **Method**: `DELETE`
- **Path**: `/reels/:id/save`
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
| `id` | `string` | Yes | Reel ID (24-character hex ObjectId) |

### Body Parameters
None.

---

## Response

### 204 No Content
Reel bookmark removed (idempotent if not saved).

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `invalid_id` | Reel ID is not a valid ObjectId |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |

---

## Curl Example

```bash
curl -i -X DELETE http://localhost:4002/reels/674c1b009a1b2c3d4e5f6781/save \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response: `HTTP/1.1 204 No Content`.

---

## Related Endpoints

- [Save Reel](./reel-save.md)
- [List Saved Reels](./saved-reels-list.md)
