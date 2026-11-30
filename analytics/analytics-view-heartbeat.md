# Send View Heartbeat (`POST /analytics/view-heartbeat`)

Updates watch progress (`watchedSeconds`, `currentPosition`, and story navigation taps) on an active view session created by `POST /analytics/view-start`.

---

## Route Overview

- **Method**: `POST`
- **Path**: `/analytics/view-heartbeat`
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
| `viewId` | `string` | Yes | 24-character hex ObjectId | Session ID returned by `view-start` |
| `watchedSeconds` | `number` | Yes | `0`–`36000` | Cumulative watched seconds |
| `currentPosition` | `number` | No | `0`–`36000` | Current playback timestamp |
| `tapsForward` | `integer` | No | `0`–`1000` | Story forward taps so far |
| `tapsBack` | `integer` | No | `0`–`1000` | Story backward taps so far |

### Example Request Body
```json
{
  "viewId": "674c25009a1b2c3d4e5f6801",
  "watchedSeconds": 10.5,
  "currentPosition": 10.5
}
```

---

## Response

### 204 No Content
View session progress updated.

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Invalid `viewId` or out-of-range numeric fields |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `429` | `rate_limit_exceeded` | Exceeded 300 analytics beacons per minute |

---

## Curl Example

```bash
curl -i -X POST http://localhost:4002/analytics/view-heartbeat \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"viewId":"674c25009a1b2c3d4e5f6801","watchedSeconds":10.5,"currentPosition":10.5}'
```

Expected response: `HTTP/1.1 204 No Content`.

---

## Related Endpoints

- [Start Watch View](./analytics-view-start.md)
- [End Watch View](./analytics-view-end.md)
