# Get Best Time to Post (`GET /analytics/me/best-time`)

Analyzes historical engagement rates by hour of day (optionally filtered by `contentType`) and returns the top 3 posting hours and a human-readable recommendation.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/analytics/me/best-time`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: 60 requests per minute per user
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
| `contentType` | `string` | No | `"post" \| "reel" \| "story"` | Optional filter by content type |
| `period` | `string` | No | `"7d" \| "30d" \| "90d"` (default `"30d"`) | Reporting window |

---

## Response

### 200 OK
Hourly engagement breakdown and top 3 recommended hours.

```json
{
  "hours": [
    { "hour": 18, "engagementRate": 0.125, "sampleSize": 5, "verdict": "high" },
    { "hour": 19, "engagementRate": 0.118, "sampleSize": 4, "verdict": "high" }
  ],
  "top3Hours": [18, 19, 20],
  "recommendation": "Your audience engages most between 18:00 and 20:00 UTC."
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Invalid `contentType` or `period` |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `private_account_no_analytics` | Account has `isPrivate: true` |
| `403` | `creator_studio_disabled` | Account has `enableCreatorStudio: false` |
| `429` | `rate_limit_exceeded` | Exceeded 60 requests per minute |

---

## Curl Example

```bash
curl -i "http://localhost:4002/analytics/me/best-time?contentType=post&period=30d" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"top3Hours":[18,19,20],"recommendation":"Your audience engages most between 18:00 and 20:00 UTC."}
```

---

## Related Endpoints

- [Get Audience Activity](./analytics-audience-activity.md)
- [Get Creator Analytics Overview](./analytics-overview.md)
