# Get Audience Growth (`GET /analytics/me/audience/growth`)

Returns daily, weekly, and monthly follower totals, gained/lost counts, churn rate, and 30-day retention rate.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/analytics/me/audience/growth`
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
| `period` | `string` | No | `"7d" \| "30d" \| "90d"` (default `"30d"`) | Reporting window |
| `from` | `string` | No | ISO date (`YYYY-MM-DD`) | Custom range start |
| `to` | `string` | No | ISO date (`YYYY-MM-DD`) | Custom range end |

---

## Response

### 200 OK
Follower growth time-series and retention/churn rates.

```json
{
  "daily": [
    { "date": "2026-11-29", "totalFollowers": 143, "gained": 4, "lost": 1 },
    { "date": "2026-11-30", "totalFollowers": 145, "gained": 2, "lost": 0 }
  ],
  "weekly": [
    { "weekStart": "2026-11-24", "totalFollowers": 145, "gained": 12, "lost": 2 }
  ],
  "monthly": [
    { "monthStart": "2026-11-01", "totalFollowers": 145, "gained": 34, "lost": 5 }
  ],
  "churnRate": 0.0345,
  "retentionRate": 0.9655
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
| `429` | `rate_limit_exceeded` | Exceeded 60 requests per minute |

---

## Curl Example

```bash
curl -i "http://localhost:4002/analytics/me/audience/growth?period=30d" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"churnRate":0.0345,"retentionRate":0.9655,"daily":[{"date":"2026-11-30","totalFollowers":145}]}
```

---

## Related Endpoints

- [Get Creator Audience Analytics](./analytics-audience.md)
- [Get Audience Activity](./analytics-audience-activity.md)
- [Get Audience Sources](./analytics-audience-sources.md)
