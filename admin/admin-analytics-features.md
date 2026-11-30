# Admin Feature Adoption Analytics (`GET /admin/analytics/features`)

Returns active user counts and adoption rates across Nebron platform features (`stories`, `reels`, `spaces`, `calls`, `comments`, `reactions`) along with a daily adoption series.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/admin/analytics/features`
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
Feature-by-feature adoption metrics and daily trend.

```json
{
  "period": "30d",
  "stories": { "users": 180, "adoptionRate": 0.1452, "totalCreated": 215 },
  "reels": { "users": 92, "adoptionRate": 0.0742, "totalCreated": 98 },
  "spaces": { "spaces": 24, "activeSpaces": 15, "members": 210, "adoptionRate": 0.1694 },
  "calls": { "users": 64, "adoptionRate": 0.0516 },
  "comments": { "users": 410, "adoptionRate": 0.3306 },
  "reactions": { "users": 285, "adoptionRate": 0.2298 },
  "adoptionSeries": [
    { "date": "2026-11-30", "stories": 19, "reels": 12, "comments": 48, "reactions": 35 }
  ]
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
curl -i "http://localhost:4002/admin/analytics/features?period=30d" \
  -H "Authorization: Bearer <ADMIN_ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"period":"30d","stories":{"users":180,"adoptionRate":0.1452},"spaces":{"spaces":24,"activeSpaces":15}}
```

---

## Related Endpoints

- [Admin Content Analytics](./admin-analytics-content.md)
- [Admin Analytics Overview](./admin-analytics-overview.md)
