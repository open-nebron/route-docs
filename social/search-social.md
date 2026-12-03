# Search Social Content (`GET /search/social`)

Searches public non-deleted posts or reels via Meilisearch, automatically excluding blocked and banned authors.

---

## Route Overview

- **Method**: `GET`
- **Path**: `/search/social`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience must include `"core"`)
- **Rate Limit**: Default Fastify threshold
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
| `q` | `string` | Yes | `1`–`100` characters | Search query string |
| `type` | `string` | No | `"posts" \| "reels" \| "live"` (default `"posts"`) | Target content index or active live streams |
| `limit` | `integer` | No | `1`–`50` (default `20`) | Maximum number of results |

---

## Response

### 200 OK
Matching posts or reels ordered by Meilisearch relevance.

```json
{
  "query": "distributed",
  "type": "posts",
  "items": [
    {
      "id": "674c1a009a1b2c3d4e5f6780",
      "authorId": "6b0ba73a722686b4a2cff69f",
      "body": "Exploring distributed caches #systems",
      "likeCount": 87,
      "commentCount": 19,
      "createdAt": "2026-11-29T10:00:00.000Z"
    }
  ]
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | Missing `q`, `q` > 100 chars, invalid `type`, or `limit` outside `1`–`50` |
| `401` | `invalid_token` | Missing, expired, or invalid JWT token |

---

## Curl Example

```bash
curl -i "http://localhost:4002/search/social?q=distributed&type=posts&limit=20" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

Expected response snippet:
```json
{"query":"distributed","type":"posts","items":[{"id":"674c1a009a1b2c3d4e5f6780"}]}
```

---

## Related Endpoints

- [Explore Trending Content](./explore-trending.md)
- [List Posts by Hashtag](./hashtag-posts.md)

---

## Privacy Visibility

- Excludes posts and reels authored by private accounts unless the viewer follows the author (applied via `excludeAuthorIds` before Meilisearch query). Tradeoff: excludes non-followed private author IDs at query time without storing follower graphs in Meilisearch. See [privacy-model.md](./privacy-model.md).

---

## Client Tab Filters (`/search` & `Cmd+K`)

- Web global search combines this endpoint (`type="posts"`, `type="reels"`, and `type="live"`) with user search (`GET /users/search`), hashtag lookup (`GET /hashtags/trending`), and public spaces discovery (`GET /spaces/discover`) across tabs: `all`, `live`, `users`, `posts`, `reels`, `hashtags`, and `spaces` (`/search?q=<query>&tab=<tab>`).
