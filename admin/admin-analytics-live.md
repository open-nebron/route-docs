# Admin Live Analytics (`GET /admin/analytics/live`)

Reads real-time Redis counters and sliding-window sorted sets to report currently online users, active conversations (last 5 minutes), active calls, messages in the last minute, and signups in the last hour.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/admin/analytics/live`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience `"core"`, `admin` role required)
- **Rate Limit**: 120 requests per minute per admin user
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <ACCESS_TOKEN>` | Yes | Admin RS256 JWT access token issued by `auth-service` |

### Body Parameters
None.

---

## Response

### 200 OK
Live platform telemetry snapshot.

```json
{
  "onlineUsers": 48,
  "activeConversations": 19,
  "activeCalls": 3,
  "messagesLastMinute": 64,
  "signupsLastHour": 5,
  "liveStreams": {
    "streamsToday": 4,
    "streamsThisWeek": 21,
    "activeStreamsNow": 2,
    "avgDurationSeconds": 1420,
    "totalWatchHours": 64.5,
    "topCategories": [
      { "category": "talk", "count": 9 },
      { "category": "music", "count": 6 }
    ]
  },
  "timestamp": "2026-11-30T14:40:00.000Z"
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `forbidden` | Caller does not hold admin privileges |
| `429` | `rate_limit_exceeded` | Exceeded 120 requests per minute |

---

## Curl Example

```bash
curl -i http://localhost:4002/admin/analytics/live \
  -H "Authorization: Bearer <ADMIN_ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"onlineUsers":48,"activeConversations":19,"activeCalls":3,"messagesLastMinute":64,"signupsLastHour":5}
```

---

## Related Endpoints

- [Admin Analytics Overview](./admin-analytics-overview.md)
- [Admin Chat & Voice Analytics](./admin-analytics-chat.md)
