# Record Impression (`POST /analytics/impression`)

Records a content impression event (`post`, `reel`, or `story`) with traffic source attribution. Deduplicated per user and content over a 24-hour window in Redis.

---

## Route Overview

- **Method**: `POST`
- **Path**: `/analytics/impression`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: 300 requests per minute per user (shared across analytics beacons)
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
| `contentType` | `string` | Yes | `"post" \| "reel" \| "story"` | Content kind |
| `contentId` | `string` | Yes | 24-character hex ObjectId | Content ID |
| `source` | `string` | Yes | `"feed" \| "profile" \| "explore" \| "shared" \| "hashtag" \| "recommendations"` | Traffic surface where impression occurred |

### Example Request Body
```json
{
  "contentType": "post",
  "contentId": "674c1a009a1b2c3d4e5f6780",
  "source": "feed"
}
```

---

## Response

### 204 No Content
Impression accepted and queued/recorded.

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Invalid `contentType`, `contentId` ObjectId format, or `source` enum |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `429` | `rate_limit_exceeded` | Exceeded 300 analytics beacons per minute |

---

## Curl Example

```bash
curl -i -X POST http://localhost:4002/analytics/impression \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"contentType":"post","contentId":"674c1a009a1b2c3d4e5f6780","source":"feed"}'
```

Expected response: `HTTP/1.1 204 No Content`.

---

## Related Endpoints

- [Start Watch View](./analytics-view-start.md)
- [Record Profile Visit](./analytics-profile-visit.md)
- [Get Content Traffic Attribution](./analytics-traffic.md)
