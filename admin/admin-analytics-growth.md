# Admin Growth Analytics (`GET /admin/analytics/growth`)

Returns platform growth funnel metrics: daily signups and churn, signup attribution sources, weekly D1/D7/D30 retention cohorts, viral coefficient, and 30/60/90-day growth projections.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/admin/analytics/growth`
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
| `period` | `string` | No | `"7d" \| "30d" \| "90d"` (default `"90d"`) | Reporting window |
| `from` | `string` | No | ISO date (`YYYY-MM-DD`) | Custom range start |
| `to` | `string` | No | ISO date (`YYYY-MM-DD`) | Custom range end |

---

## Response

### 200 OK
Growth funnel, cohort retention, viral coefficient, and projections.

```json
{
  "period": "90d",
  "daily": [
    { "date": "2026-11-30", "newUsers": 19, "churn": 2 }
  ],
  "signupSources": [
    { "source": "organic", "count": 98 },
    { "source": "invite", "count": 50 }
  ],
  "retentionCohorts": [
    { "week": "2026-W47", "cohortSize": 42, "d1": 0.64, "d7": 0.48, "d30": 0.35 }
  ],
  "viralCoefficient": 0.28,
  "projectedGrowth": {
    "30d": 1410,
    "60d": 1580,
    "90d": 1750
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
curl -i "http://localhost:4002/admin/analytics/growth?period=90d" \
  -H "Authorization: Bearer <ADMIN_ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"period":"90d","viralCoefficient":0.28,"projectedGrowth":{"30d":1410,"60d":1580,"90d":1750}}
```

---

## Related Endpoints

- [Admin Users Analytics](./admin-analytics-users.md)
- [Admin Analytics Overview](./admin-analytics-overview.md)
