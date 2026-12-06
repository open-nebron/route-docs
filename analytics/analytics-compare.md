# Compare Content Cohort (`GET /analytics/me/content/:contentType/:contentId/compare`)

Compares an owned content item against the creator's `previous_post`, `7d_ago`, or `30d_ago` item of the same `contentType`, returning percentage deltas and a `better | similar | worse` verdict (±10% threshold).

---

## Route Overview

- **Method**: `GET`
- **Path**: `/analytics/me/content/:contentType/:contentId/compare`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: 60 requests per minute per user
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
| `contentType` | `string` | Yes | `"post" \| "reel" \| "story"` |
| `contentId` | `string` | Yes | Content ID (24-character hex ObjectId) |

### Query Parameters
| Parameter | Type | Required | Constraints | Description |
|---|---|---|---|---|
| `against` | `string` | No | `"previous_post" \| "7d_ago" \| "30d_ago"` (default `"previous_post"`) | Cohort baseline target |

---

## Response

### 200 OK
Current item snapshot, baseline comparison snapshot (or `null`), percentage deltas, and verdict.

```json
{
  "against": "previous_post",
  "current": {
    "contentId": "674c1a009a1b2c3d4e5f6780",
    "preview": "Golden hour #photography",
    "createdAt": "2026-11-29T18:10:00.000Z",
    "impressions": 640,
    "reach": 480,
    "views": 0,
    "likes": 42,
    "comments": 5,
    "shares": 3,
    "saves": 9,
    "engagements": 59,
    "engagementRate": 0.0922
  },
  "comparison": {
    "contentId": "6749a0009a1b2c3d4e5f6710",
    "preview": "Morning walk",
    "createdAt": "2026-11-25T09:00:00.000Z",
    "impressions": 500,
    "reach": 390,
    "views": 0,
    "likes": 30,
    "comments": 4,
    "shares": 2,
    "saves": 5,
    "engagements": 41,
    "engagementRate": 0.082
  },
  "deltas": {
    "impressions": 28,
    "engagements": 43.9,
    "engagementRate": 12.4,
    "likes": 40,
    "comments": 25,
    "shares": 50,
    "saves": 80,
    "views": 0
  },
  "verdict": "better"
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Invalid `contentType`, `contentId`, or `against` value |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `forbidden` | Caller does not own the target content |
| `403` | `private_account_no_analytics` | Account has `isPrivate: true` |
| `403` | `creator_studio_disabled` | Account has `enableCreatorStudio: false` |
| `404` | `not_found` | Content does not exist |
| `429` | `rate_limit_exceeded` | Exceeded 60 requests per minute |

---

## Curl Example

```bash
curl -i "http://localhost:4002/analytics/me/content/post/674c1a009a1b2c3d4e5f6780/compare?against=previous_post" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"against":"previous_post","verdict":"better","deltas":{"impressions":28,"engagements":43.9}}
```

---

## Related Endpoints

- [Get Content Deep Dive](./analytics-content-detail.md)
- [Get Engagement Depth](./analytics-depth.md)
