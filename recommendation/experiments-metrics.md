# Experiment Metrics

Returns per-variant exposures, unique engaged users, engagement rate, interaction breakdown (`like`, `comment`, `share`, `save`, `viewLong`), daily timeseries, winner, and confidence level.

## Endpoint
`GET /admin/experiments/:key/metrics?period=7d|30d`

Proxied via `/api/admin/recommendations/experiments/:key/metrics`.

## Responses

### 200 OK
```json
{
  "experiment": { "key": "feed-blend-v2", "status": "running", "...": "..." },
  "variants": [
    {
      "key": "control",
      "exposures": 1200,
      "uniqueEngaged": 180,
      "engagementRate": 0.15,
      "breakdown": { "like": 110, "comment": 25, "share": 15, "save": 20, "viewLong": 10 },
      "daily": [{ "date": "2026-12-04", "exposures": 1200, "engagementRate": 0.15 }]
    }
  ],
  "winner": "test",
  "confidence": "high"
}
```
Confidence thresholds: `'high'` when all variants have `>= 1000` exposures, `'medium'` when `>= 100`, otherwise `'low'`.
