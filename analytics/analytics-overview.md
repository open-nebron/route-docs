# Get Creator Analytics Overview (`GET /analytics/me/overview`)

Returns aggregated creator performance metrics, top content, daily activity series, activity heatmap, best posting times, and optional period-over-period comparison deltas.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/analytics/me/overview`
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
| `period` | `string` | No | `"7d" \| "30d" \| "90d"` (default `"30d"`) | Reporting window |
| `from` | `string` | No | ISO date (`YYYY-MM-DD`) | Custom range start |
| `to` | `string` | No | ISO date (`YYYY-MM-DD`) | Custom range end |
| `compare` | `boolean \| string` | No | `true \| false \| "1"` | Include prior-period `comparison` and `deltas` |

---

## Response

### 200 OK
Creator overview metrics for the selected range.

```json
{
  "period": "30d",
  "followers": { "total": 145, "gained": 22 },
  "profileVisits": 310,
  "content": { "posts": 12, "reels": 4, "stories": 9 },
  "engagement": {
    "likes": 420,
    "comments": 68,
    "shares": 21,
    "saves": 37,
    "views": 1850,
    "impressions": 4920,
    "reach": 2640
  },
  "topContent": [],
  "topByType": { "post": null, "reel": null, "story": null },
  "dailyActivity": [
    {
      "date": "2026-11-30",
      "followersGained": 2,
      "impressions": 210,
      "reach": 145,
      "views": 80,
      "likes": 19,
      "comments": 4,
      "shares": 1,
      "saves": 3,
      "engagement": 27
    }
  ],
  "activityHeatmap": [],
  "bestPerformingDay": "Saturday",
  "bestTimeToPost": [18, 19, 20]
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Invalid `period` or date range |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `private_account_no_analytics` | Account has `isPrivate: true` |
| `403` | `creator_studio_disabled` | Account has `enableCreatorStudio: false` |

---

## Curl Example

```bash
curl -i "http://localhost:4002/analytics/me/overview?period=30d&compare=true" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"period":"30d","followers":{"total":145,"gained":22},"profileVisits":310}
```

---

## Related Endpoints

- [Get Creator Posts Analytics](./analytics-posts.md)
- [Get Creator Audience Analytics](./analytics-audience.md)
- [Export Analytics CSV](./analytics-export-csv.md)
