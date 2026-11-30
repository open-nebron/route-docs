# Record Profile Visit (`POST /analytics/profile-visit`)

Records a profile visit event for creator analytics, deduplicated per visitor and target user over a 6-hour window in Redis.

---

## Route Overview

- **Method**: `POST`
- **Path**: `/analytics/profile-visit`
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
| `visitedUserId` | `string` | Yes | 1–128 chars | User ID of the visited profile |

### Example Request Body
```json
{
  "visitedUserId": "6b0ba73a722686b4a2cff6a0"
}
```

---

## Response

### 204 No Content
Profile visit recorded (or deduplicated within 6 hours).

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Missing or empty `visitedUserId` |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `429` | `rate_limit_exceeded` | Exceeded 300 analytics beacons per minute |

---

## Curl Example

```bash
curl -i -X POST http://localhost:4002/analytics/profile-visit \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"visitedUserId":"6b0ba73a722686b4a2cff6a0"}'
```

Expected response: `HTTP/1.1 204 No Content`.

---

## Related Endpoints

- [Record Impression](./analytics-impression.md)
- [Get Creator Analytics Overview](./analytics-overview.md)
