# Admin Users Analytics (`GET /admin/analytics/users`)

Returns platform user totals, DAU/WAU/MAU (`d1`, `d7`, `d30`), retention rates, signup cohorts, age/verification/privacy demographics, and daily growth series.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/admin/analytics/users`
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
User engagement, retention, and demographic metrics.

```json
{
  "period": "30d",
  "total": 1240,
  "new": 148,
  "active": { "d1": 310, "d7": 620, "d30": 980 },
  "retention": { "d1": 0.64, "d7": 0.48, "d30": 0.35 },
  "cohorts": [
    { "signupWeek": "2026-W47", "totalUsers": 42, "retainedAfter30d": 15 }
  ],
  "demographics": {
    "ageDistribution": [{ "bucket": "18-24", "count": 410 }],
    "verifiedCount": 18,
    "privateCount": 0
  },
  "growth": [{ "date": "2026-11-30", "total": 1240, "new": 19 }]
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
curl -i "http://localhost:4002/admin/analytics/users?period=30d" \
  -H "Authorization: Bearer <ADMIN_ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"period":"30d","total":1240,"active":{"d1":310,"d7":620,"d30":980}}
```

---

## Related Endpoints

- [Admin Analytics Overview](./admin-analytics-overview.md)
- [Admin Growth Analytics](./admin-analytics-growth.md)
- [Admin Bulk Export](../analytics/admin-export-bulk.md)
