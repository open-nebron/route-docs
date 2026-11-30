# Admin Chat & Voice Analytics (`GET /admin/analytics/chat`)

Aggregates messaging volume from `chat-service` and 1:1/group call metrics from `voice-service` for platform administrators.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/admin/analytics/chat`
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
Messaging, group chat, and voice/video call metrics.

```json
{
  "period": "30d",
  "totalMessages": 14200,
  "totalConversations": 420,
  "avgMessagesPerConversation": 33.81,
  "daily": [
    { "date": "2026-11-30", "messages": 910, "calls": 4 }
  ],
  "groups": { "totalGroups": 38, "activeGroups": 21 },
  "calls": {
    "total": 86,
    "avgDurationSeconds": 217,
    "totalMinutes": 312,
    "byType": { "audio": 54, "video": 32 },
    "durationHistogram": [
      { "bucket": "<1m", "count": 14 },
      { "bucket": "1-5m", "count": 48 }
    ]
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
curl -i "http://localhost:4002/admin/analytics/chat?period=30d" \
  -H "Authorization: Bearer <ADMIN_ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"period":"30d","totalMessages":14200,"totalConversations":420,"calls":{"total":86,"totalMinutes":312}}
```

---

## Related Endpoints

- [Admin Analytics Overview](./admin-analytics-overview.md)
- [Admin Live Analytics](./admin-analytics-live.md)
