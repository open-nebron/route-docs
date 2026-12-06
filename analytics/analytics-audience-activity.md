# Get Audience Activity (`GET /analytics/me/audience/activity`)

Returns follower activity distributions grouped by hour of day (`0..23`), day of week (`mon..sun`), and the peak 3-hour activity window.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/analytics/me/audience/activity`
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
Hourly and weekday follower activity plus peak window.

```json
{
  "byHour": [
    { "hour": 18, "activeFollowers": 42 },
    { "hour": 19, "activeFollowers": 51 }
  ],
  "byDayOfWeek": [
    { "day": "mon", "activeFollowers": 68 },
    { "day": "sat", "activeFollowers": 94 }
  ],
  "peakWindow": {
    "startHour": 18,
    "endHour": 21,
    "totalActive": 138
  }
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
curl -i "http://localhost:4002/analytics/me/audience/activity?period=30d" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"peakWindow":{"startHour":18,"endHour":21,"totalActive":138},"byHour":[{"hour":18,"activeFollowers":42}]}
```

---

## Related Endpoints

- [Get Best Time to Post](./analytics-best-time.md)
- [Get Audience Growth](./analytics-audience-growth.md)
