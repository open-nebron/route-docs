# Get Content Traffic Attribution (`GET /analytics/me/content/:contentType/:contentId/traffic`)

Returns impressions, attributed engagements, and engagement rate broken down by traffic source (`feed`, `profile`, `explore`, `hashtag`, `shared`, `recommendations`).

---

## Route Overview

- **Method**: `GET`
- **Path**: `/analytics/me/content/:contentType/:contentId/traffic`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: 60 requests per minute per user
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <ACCESS_TOKEN>` | Yes | Valid RS256 JWT access token issued by `auth-service` |

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `contentType` | `string` | Yes | `"post" \| "reel" \| "story"` |
| `contentId` | `string` | Yes | Content ID (24-character hex ObjectId) |

### Body Parameters
None.

---

## Response

### 200 OK
Traffic source breakdown and top performing surface.

```json
{
  "sources": [
    { "source": "feed", "impressions": 420, "engagements": 44, "engagementRate": 0.1048 },
    { "source": "profile", "impressions": 110, "engagements": 16, "engagementRate": 0.1455 },
    { "source": "explore", "impressions": 70, "engagements": 8, "engagementRate": 0.1143 },
    { "source": "hashtag", "impressions": 30, "engagements": 3, "engagementRate": 0.1 },
    { "source": "shared", "impressions": 10, "engagements": 1, "engagementRate": 0.1 },
    { "source": "recommendations", "impressions": 0, "engagements": 0, "engagementRate": 0 }
  ],
  "totalImpressions": 640,
  "topSource": "feed"
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Invalid `contentType` or `contentId` ObjectId |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `forbidden` | Caller does not own the target content |
| `403` | `private_account_no_analytics` | Account has `isPrivate: true` |
| `403` | `creator_studio_disabled` | Account has `enableCreatorStudio: false` |
| `404` | `not_found` | Content does not exist |
| `429` | `rate_limit_exceeded` | Exceeded 60 requests per minute |

---

## Curl Example

```bash
curl -i http://localhost:4002/analytics/me/content/post/674c1a009a1b2c3d4e5f6780/traffic \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"totalImpressions":640,"topSource":"feed","sources":[{"source":"feed","impressions":420}]}
```

---

## Related Endpoints

- [Record Impression](./analytics-impression.md)
- [Get Audience Sources](./analytics-audience-sources.md)
