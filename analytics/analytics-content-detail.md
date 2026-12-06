# Get Content Deep Dive (`GET /analytics/me/content/:contentType/:contentId`)

Returns daily time-series analytics, totals, traffic source breakdown, watch-through buckets, and story funnel data for a single content item owned by the caller.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/analytics/me/content/:contentType/:contentId`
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
| `contentType` | `string` | Yes | `"post" \| "reel" \| "story"` |
| `contentId` | `string` | Yes | Content ID (24-character hex ObjectId) |

### Query Parameters
| Parameter | Type | Required | Constraints | Description |
|---|---|---|---|---|
| `period` | `string` | No | `"7d" \| "30d" \| "90d"` (default `"30d"`) | Reporting window |
| `from` | `string` | No | ISO date (`YYYY-MM-DD`) | Custom range start |
| `to` | `string` | No | ISO date (`YYYY-MM-DD`) | Custom range end |

---

## Response

### 200 OK
Deep-dive metrics and daily time-series for the owned content item.

```json
{
  "contentType": "post",
  "contentId": "674c1a009a1b2c3d4e5f6780",
  "preview": "Golden hour #photography",
  "thumbnailUrl": null,
  "createdAt": "2026-11-29T18:10:00.000Z",
  "period": "30d",
  "profileVisits": 14,
  "newFollowers": 2,
  "totals": {
    "impressions": 640,
    "reach": 480,
    "views": 0,
    "uniqueViews": 0,
    "watchSeconds": 0,
    "completions": 0,
    "tapsForward": 0,
    "tapsBack": 0,
    "exits": 0,
    "replays": 0,
    "likes": 42,
    "comments": 5,
    "replies": 2,
    "shares": 3,
    "saves": 9
  },
  "series": [],
  "trafficSources": [{ "source": "feed", "count": 420 }]
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Invalid `contentType` or `contentId` ObjectId |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `forbidden` | Caller does not own the target content |
| `403` | `private_account_no_analytics` | Account has `isPrivate: true` |
| `403` | `creator_studio_disabled` | Account has `enableCreatorStudio: false` |
| `404` | `not_found` | Target content does not exist |

---

## Curl Example

```bash
curl -i "http://localhost:4002/analytics/me/content/post/674c1a009a1b2c3d4e5f6780?period=30d" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"contentType":"post","contentId":"674c1a009a1b2c3d4e5f6780","totals":{"impressions":640,"likes":42}}
```

---

## Related Endpoints

- [Get Engagement Depth](./analytics-depth.md)
- [Get Retention Curve](./analytics-curve.md)
- [Get Content Traffic Attribution](./analytics-traffic.md)
