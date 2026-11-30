# Unban Hashtag (`DELETE /admin/hashtags/:tag/ban`)

Removes a hashtag from `banned_hashtags` (idempotent) and emits `core.hashtag.unbanned`. Historical `moderation_queue` entries are preserved.

---

## Route Overview

- **Method**: `DELETE`
- **Path**: `/admin/hashtags/:tag/ban`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience `"core"`, `admin` role required)
- **Rate Limit**: Default Fastify threshold
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <ACCESS_TOKEN>` | Yes | Admin RS256 JWT access token issued by `auth-service` |

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `tag` | `string` | Yes | Hashtag name (`1`–`50` lowercase `[a-z0-9_]`) |

### Body Parameters
None.

---

## Response

### 204 No Content
Hashtag unbanned (idempotent).

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `invalid_tag` | Tag fails `^[a-z0-9_]{1,50}$` validation |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `forbidden` | Caller does not hold admin privileges |

---

## Curl Example

```bash
curl -i -X DELETE http://localhost:4002/admin/hashtags/spam/ban \
  -H "Authorization: Bearer <ADMIN_ACCESS_TOKEN>"
```

Expected response: `HTTP/1.1 204 No Content`.

---

## Related Endpoints

- [Ban Hashtag](./hashtag-ban.md)
- [List Banned Hashtags](./hashtags-banned-list.md)
