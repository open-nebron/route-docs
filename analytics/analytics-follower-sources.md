# Get Follower Sources (`GET /analytics/me/audience/sources`)

Provides the follower attribution breakdown populated by `POST /users/:userId/follow` (`X-Follow-Source` header) and stored in `follow_sources`. Shares the `/analytics/me/audience/sources` route with [Get Audience Sources](./analytics-audience-sources.md).

---

## Route Overview

- **Method**: `GET`
- **Path**: `/analytics/me/audience/sources`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: 60 requests per minute per user
- **Service**: `core-api` (Port: `4002`)

---

## Request

### Headers
| Header | Value | Required | Description |
|---|---|---|---|
| `Authorization` | `Bearer <ACCESS_TOKEN>` | Yes | Valid RS256 JWT access token issued by `auth-service` |

### Query Parameters
| Parameter | Type | Required | Constraints | Description |
|---|---|---|---|---|
| `period` | `string` | No | `"7d" \| "30d" \| "90d"` (default `"30d"`) | Reporting window |
| `from` | `string` | No | ISO date (`YYYY-MM-DD`) | Custom range start |
| `to` | `string` | No | ISO date (`YYYY-MM-DD`) | Custom range end |

---

## Response

### 200 OK
Follower counts grouped by `FollowSourceType` (`profile`, `feed`, `reel`, `search`, `suggestion`, `other`) plus daily trend.

```json
{
  "sources": [
    { "source": "profile", "newFollowers": 14 },
    { "source": "feed", "newFollowers": 8 },
    { "source": "suggestion", "newFollowers": 4 }
  ],
  "topSource": "profile",
  "trend": [
    { "date": "2026-11-30", "source": "profile", "count": 2 }
  ]
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Invalid `period` or date range |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |
| `403` | `private_account_no_analytics` | Account has `isPrivate: true` |
| `403` | `creator_studio_disabled` | Account has `enableCreatorStudio: false` |
| `429` | `rate_limit_exceeded` | Exceeded 60 requests per minute |

---

## Curl Example

```bash
curl -i "http://localhost:4002/analytics/me/audience/sources?period=7d" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"topSource":"profile","sources":[{"source":"profile","newFollowers":14}]}
```

---

## Related Endpoints

- [Follow User (X-Follow-Source)](../social/follow-user.md)
- [Get Audience Sources](./analytics-audience-sources.md)
