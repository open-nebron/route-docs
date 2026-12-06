# Get Creator Audience Analytics (`GET /analytics/me/audience`)

Returns aggregated follower growth, active hours, follow attribution sources, and a 7×24 activity heatmap without exposing any follower PII.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/analytics/me/audience`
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

---

## Response

### 200 OK
Aggregated audience growth and activity metrics.

```json
{
  "followerGrowth": [
    { "date": "2026-11-29", "count": 4 },
    { "date": "2026-11-30", "count": 2 }
  ],
  "activeHours": [
    { "hour": 18, "followers": 42 },
    { "hour": 19, "followers": 51 }
  ],
  "followSources": [
    { "source": "profile", "count": 14 },
    { "source": "feed", "count": 8 }
  ],
  "activityHeatmap": []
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
curl -i "http://localhost:4002/analytics/me/audience?period=30d" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"followerGrowth":[{"date":"2026-11-30","count":2}],"followSources":[{"source":"profile","count":14}]}
```

---

## Related Endpoints

- [Get Audience Growth](./analytics-audience-growth.md)
- [Get Audience Activity](./analytics-audience-activity.md)
- [Get Audience Sources](./analytics-audience-sources.md)
