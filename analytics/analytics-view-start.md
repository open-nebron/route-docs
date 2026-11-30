# Start Watch View (`POST /analytics/view-start`)

Starts a watch-through view session for a `reel` or `story` and returns a `viewId` to be updated via heartbeats and finalized at view end.

---

## Route Overview

- **Method**: `POST`
- **Path**: `/analytics/view-start`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: 300 requests per minute per user (shared across analytics beacons)
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <ACCESS_TOKEN>` | Yes | Valid RS256 JWT access token issued by `auth-service` |
| `Content-Type` | `application/json` | Yes | JSON request body |

### Body Parameters
| Parameter | Type | Required | Constraints | Description |
|---|---|---|---|---|
| `contentType` | `string` | Yes | `"reel" \| "story"` | Content kind |
| `contentId` | `string` | Yes | 24-character hex ObjectId | Reel or story ID |
| `source` | `string` | No | 1–40 chars (default `"feed"`) | Traffic surface |
| `sessionId` | `string` | No | 1–128 chars | Client playback session identifier |
| `totalSeconds` | `number` | No | `0`–`3600` | Total media duration in seconds |
| `replayed` | `boolean` | No | — | Whether this playback is a replay |

### Example Request Body
```json
{
  "contentType": "reel",
  "contentId": "674c1b009a1b2c3d4e5f6781",
  "source": "feed",
  "totalSeconds": 24,
  "replayed": false
}
```

---

## Response

### 201 Created
View session created.

```json
{
  "viewId": "674c25009a1b2c3d4e5f6801"
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Invalid `contentType`, `contentId`, or out-of-range `totalSeconds` |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `429` | `rate_limit_exceeded` | Exceeded 300 analytics beacons per minute |

---

## Curl Example

```bash
curl -i -X POST http://localhost:4002/analytics/view-start \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"contentType":"reel","contentId":"674c1b009a1b2c3d4e5f6781","source":"feed","totalSeconds":24}'
```

Expected response snippet:
```json
{"viewId":"674c25009a1b2c3d4e5f6801"}
```

---

## Related Endpoints

- [Send View Heartbeat](./analytics-view-heartbeat.md)
- [End Watch View](./analytics-view-end.md)
- [Get Retention Curve](./analytics-curve.md)
