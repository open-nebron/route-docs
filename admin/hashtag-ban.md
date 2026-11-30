# Ban Hashtag (`POST /admin/hashtags/:tag/ban`)

Bans a hashtag (idempotent), hides it from hashtag feeds, trending, and search, emits `core.hashtag.banned`, and queues existing posts/reels using the tag into `moderation_queue` (`status: "pending"`).

---

## Route Overview

- **Method**: `POST`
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
| `Content-Type` | `application/json` | Yes | JSON request body |

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `tag` | `string` | Yes | Hashtag name (`1`–`50` lowercase `[a-z0-9_]`) |

### Body Parameters
| Parameter | Type | Required | Constraints | Description |
|---|---|---|---|---|
| `reason` | `string` | Yes | `10`–`500` characters | Moderation reason |

### Example Request Body
```json
{
  "reason": "Coordinated spam and phishing links using this hashtag."
}
```

---

## Response

### 204 No Content
Hashtag banned (or already banned) and existing matching content queued.

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `invalid_tag` | Tag fails `^[a-z0-9_]{1,50}$` validation |
| `400` | `validation_error` | `reason` is shorter than 10 chars or exceeds 500 chars |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `forbidden` | Caller does not hold admin privileges |

---

## Curl Example

```bash
curl -i -X POST http://localhost:4002/admin/hashtags/spam/ban \
  -H "Authorization: Bearer <ADMIN_ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"reason":"Coordinated spam and phishing links using this hashtag."}'
```

Expected response: `HTTP/1.1 204 No Content`.

---

## Related Endpoints

- [Unban Hashtag](./hashtag-unban.md)
- [List Banned Hashtags](./hashtags-banned-list.md)
- [List Moderation Queue](./moderation-queue-list.md)
