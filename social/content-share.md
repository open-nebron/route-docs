# Share Content (`POST /share`)

Records a content share event (deduplicated per user/content over a 24-hour window), increments `shareCount`, emits `core.content.shared`, and returns the canonical share URL.

---

## Route Overview

- **Method**: `POST`
- **Path**: `/share`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: 30 requests per minute per user
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <ACCESS_TOKEN>` | Yes | Valid RS256 JWT access token issued by `auth-service` |
| `Content-Type` | `application/json` | Yes | JSON request body |

### Body Parameters
| Parameter | Type | Required | Constraints | Description |
|---|---|---|---|---|
| `contentType` | `string` | Yes | `"post" \| "reel" \| "comment"` | Target content type |
| `contentId` | `string` | Yes | 24-character hex ObjectId | Target content ID |

### Example Request Body
```json
{
  "contentType": "post",
  "contentId": "674c1a009a1b2c3d4e5f6780"
}
```

---

## Response

### 200 OK
Share recorded and canonical deep link returned.

```json
{
  "url": "https://nebron.com/posts/674c1a009a1b2c3d4e5f6780",
  "shareCount": 14
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `invalid_id` | `contentId` is not a valid ObjectId |
| `400` | `validation_error` | Missing or invalid `contentType` |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `404` | `not_found` | Target post, reel, or comment does not exist or is deleted |
| `429` | `rate_limit_exceeded` | Exceeded 30 share requests per minute |

---

## Curl Example

```bash
curl -i -X POST http://localhost:4002/share \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"contentType":"post","contentId":"674c1a009a1b2c3d4e5f6780"}'
```

Expected response snippet:
```json
{"url":"https://nebron.com/posts/674c1a009a1b2c3d4e5f6780","shareCount":14}
```

---

## Related Endpoints

- [Record Impression](../analytics/analytics-impression.md)
- [Get Content Traffic Attribution](../analytics/analytics-traffic.md)
- [Client Navigation, Deep Links & In-App Share Flow](./client-navigation-and-share.md)

---

## Client Origin Normalization

If `WEB_PUBLIC_URL` in `core-api` defaults to a local development origin (`localhost` / `127.0.0.1`), `mobile-app` (`normalizeShareUrl` in `src/lib/share-utils.ts`) and `web-frontend` (`normalizeShareUrl` in `lib/share-utils.ts`) rewrite the returned `url` origin to the active public gateway / browser origin before sending in-app, copying, or invoking OS external share.

---

## Privacy Visibility

- Returns `403 private_account` (with header `X-Private-Account: 1`) if the content owner's account is private and the viewer is not a follower (or admin). See [privacy-model.md](./privacy-model.md).
