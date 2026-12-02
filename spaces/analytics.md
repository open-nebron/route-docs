# Space Owner Analytics (`GET /spaces/:id/analytics` & `GET /internal/analytics/spaces/:spaceId/messages`)

Returns daily growth, message volume, channel breakdown, voice minutes, peak activity hours, and retention cohorts backed by `space_daily_stats` (populated periodically) and `chat-service` message stats.

---

## Owner Analytics (`spaces-service`)
- **Method**: `GET`
- **Path**: `/spaces/:id/analytics?period=7d|30d|90d`
- **Authentication**: `Bearer <accessToken>` (`spaces` audience)
- **Permissions**: Requires `MANAGE_SPACE`.

### Response (`200 OK`)
```json
{
  "memberGrowth": [{ "date": "2026-12-01", "total": 25, "joined": 3, "left": 0 }],
  "messageActivity": [{ "date": "2026-12-01", "count": 42 }],
  "channelBreakdown": [
    { "channelId": "...", "name": "general", "messageCount": 42, "uniqueAuthors": 5 }
  ],
  "voiceMinutes": [{ "date": "2026-12-01", "minutes": 0 }],
  "peakHours": [{ "hour": 0, "avgActive": 1.2 }],
  "retentionCohorts": [{ "week": "2026-11-30", "cohortSize": 25, "retained7d": 25, "retained30d": 25 }]
}
```

---

## Internal Chat Aggregation (`chat-service`)
- **Method**: `GET`
- **Path**: `/internal/analytics/spaces/:spaceId/messages?since=&until=`
- **Authentication**: `X-Internal-Token: <INTERNAL_TOKEN>`
- Aggregates per-channel message counts, unique authors, reaction totals, and 24-hour distribution from ScyllaDB `messages`.
