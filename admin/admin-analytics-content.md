# Admin Content Analytics (`GET /admin/analytics/content`)

Returns platform-wide content creation, reach, completion, and engagement totals for posts, reels, and stories, plus the top 10 engaging items.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/admin/analytics/content`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience `"core"`, `admin` role required)
- **Rate Limit**: 120 requests per minute per admin user
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <ACCESS_TOKEN>` | Yes | Admin RS256 JWT access token issued by `auth-service` |

### Query Parameters
| Parameter | Type | Required | Constraints | Description |
|---|---|---|---|---|
| `period` | `string` | No | `"7d" \| "30d" \| "90d"` (default `"30d"`) | Reporting window |
| `from` | `string` | No | ISO date (`YYYY-MM-DD`) | Custom range start |
| `to` | `string` | No | ISO date (`YYYY-MM-DD`) | Custom range end |

---

## Response

### 200 OK
Platform content metrics and top content leaderboard.

```json
{
  "period": "30d",
  "posts": {
    "created": 412,
    "impressions": 48200,
    "reach": 29100,
    "likes": 4200,
    "comments": 720,
    "shares": 190,
    "avgEngagementRate": 0.106
  },
  "reels": {
    "created": 98,
    "views": 18400,
    "uniqueViews": 12200,
    "avgWatchSeconds": 15.4,
    "completionRate": 0.58,
    "likes": 1640,
    "comments": 190,
    "shares": 50
  },
  "stories": {
    "created": 215,
    "views": 9600,
    "uniqueViewers": 6400,
    "completionRate": 0.74,
    "replies": 0
  },
  "topContent": [],
  "engagement": {
    "totalEngagements": 7610,
    "byType": { "like": 5840, "comment": 910, "share": 240, "save": 620 }
  }
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Invalid `period` or date range |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `forbidden` | Caller does not hold admin privileges |
| `429` | `rate_limit_exceeded` | Exceeded 120 requests per minute |

---

## Curl Example

```bash
curl -i "http://localhost:4002/admin/analytics/content?period=30d" \
  -H "Authorization: Bearer <ADMIN_ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"period":"30d","posts":{"created":412,"avgEngagementRate":0.106},"reels":{"created":98,"views":18400}}
```

---

## Related Endpoints

- [Admin Analytics Overview](./admin-analytics-overview.md)
- [Admin Features Analytics](./admin-analytics-features.md)
