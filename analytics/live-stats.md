# Creator Live Stream Analytics (`GET /analytics/me/live`, `GET /analytics/live`)

Returns live broadcast performance metrics across the authenticated host's live and past streams within a period, including per-stream viewer/engagement breakdown, chronological viewer timeline, and best stream highlight for the past 30 days.

---

## Route Overview

- **Methods**: `GET`
- **Paths**: `/analytics/me/live`, `/analytics/live`
- **Authentication**: Bearer JWT required
- **Service**: `core-api` (Port: `4002`)

---

## Query Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `period` | `7d \| 30d \| 90d \| all` | `30d` | Date window preset |
| `from` | ISO date string | — | Custom window start |
| `to` | ISO date string | — | Custom window end |

---

## Response (`200 OK`)

```json
{
  "period": "30d",
  "streams": [
    {
      "id": "674d...",
      "title": "Architecture Tour",
      "category": "talk",
      "status": "ended",
      "startedAt": "2026-12-03T05:00:00.000Z",
      "endedAt": "2026-12-03T05:30:00.000Z",
      "durationSeconds": 1800,
      "peakViewerCount": 42,
      "avgViewerCount": 28.4,
      "uniqueViewersCount": 37,
      "totalWatchSeconds": 51120,
      "chatMessagesCount": 145,
      "heartsCount": 320,
      "newFollowersCount": 6
    }
  ],
  "summary": {
    "totalStreams": 1,
    "totalWatchSeconds": 51120,
    "peakViewersAllTime": 42,
    "totalHearts": 320,
    "totalChatMessages": 145,
    "bestStreamThisMonth": {
      "id": "674d...",
      "title": "Architecture Tour",
      "peakViewerCount": 42
    }
  },
  "timeline": [
    {
      "streamId": "674d...",
      "dateLabel": "12-03",
      "peakViewers": 42,
      "avgViewers": 28.4,
      "watchMinutes": 852
    }
  ]
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `private_account_no_analytics` | Account has `isPrivate: true` |
| `403` | `creator_studio_disabled` | Account has `enableCreatorStudio: false` |
