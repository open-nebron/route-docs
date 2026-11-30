# End Watch View (`POST /analytics/view-end`)

Finalizes a watch-through view session with final `watchedSeconds`, `completed` status, story taps/exits, and `replayed` flag. Views with `watchedSeconds >= 5` also feed `view_long` engagement depth events.

---

## Route Overview

- **Method**: `POST`
- **Path**: `/analytics/view-end`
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
| `watchedSeconds` | `number` | Yes | `0`–`36000` | Final cumulative watched seconds |
| `completed` | `boolean` | Yes | — | Whether the viewer watched to completion |
| `tapsForward` | `integer` | No | `0`–`1000` | Total forward taps |
| `tapsBack` | `integer` | No | `0`–`1000` | Total backward taps |
| `exited` | `boolean` | No | — | Whether the viewer exited early |
| `replayed` | `boolean` | No | — | Whether the content was replayed |

### Example Request Body
```json
{
  "viewId": "674c25009a1b2c3d4e5f6801",
  "watchedSeconds": 24,
  "completed": true,
  "exited": false,
  "replayed": false
}
```

---

## Response

### 204 No Content
View session finalized.

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Invalid `viewId`, missing `completed`, or out-of-range values |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `429` | `rate_limit_exceeded` | Exceeded 300 analytics beacons per minute |

---

## Curl Example

```bash
curl -i -X POST http://localhost:4002/analytics/view-end \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"viewId":"674c25009a1b2c3d4e5f6801","watchedSeconds":24,"completed":true}'
```

Expected response: `HTTP/1.1 204 No Content`.

---

## Related Endpoints

- [Start Watch View](./analytics-view-start.md)
- [Send View Heartbeat](./analytics-view-heartbeat.md)
- [Get Engagement Depth](./analytics-depth.md)
