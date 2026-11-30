# Admin Analytics Overview (`GET /admin/analytics/overview`)

Returns platform-wide health, user, content, chat, moderation, and daily timeline metrics for administrators, with optional prior-period comparison deltas.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/admin/analytics/overview`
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
| `compare` | `boolean \| string` | No | `true \| false \| "1"` | Include `comparison` snapshot and `deltas` |

---

## Response

### 200 OK
Platform overview metrics.

```json
{
  "period": "30d",
  "users": {
    "total": 1240,
    "new": 148,
    "active24h": 310,
    "active7d": 620,
    "active30d": 980,
    "banned": 4,
    "verified": 18,
    "growthRate": 13.5
  },
  "content": {
    "postsCreated": 412,
    "reelsCreated": 98,
    "storiesCreated": 215,
    "totalLikes": 5840,
    "totalComments": 910,
    "totalShares": 240,
    "totalSaves": 620,
    "growthRate": { "posts": 12.1, "reels": 18.4, "stories": 9.2 }
  },
  "chat": {
    "messagesSent": 14200,
    "conversationsActive": 420,
    "callsMade": 86,
    "callMinutes": 312,
    "growthRate": { "messages": 14.0, "calls": 7.5 }
  },
  "moderation": {
    "reportsCreated": 19,
    "reportsResolved": 16,
    "usersBanned": 2,
    "avgResolutionTimeHours": 3.4,
    "pendingBacklog": 3
  },
  "timeline": [],
  "trend": { "users": 13.5, "content": 12.8, "chat": 14.0 }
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
curl -i "http://localhost:4002/admin/analytics/overview?period=30d&compare=true" \
  -H "Authorization: Bearer <ADMIN_ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"period":"30d","users":{"total":1240,"new":148},"moderation":{"pendingBacklog":3}}
```

---

## Related Endpoints

- [Admin Users Analytics](./admin-analytics-users.md)
- [Admin Live Analytics](./admin-analytics-live.md)
- [Admin Export Platform CSV](../analytics/admin-export-csv.md)
