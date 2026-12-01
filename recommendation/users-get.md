# Get Recommended User Suggestions

Returns suggested users to follow blended from friends-of-friends (`60%`), similar-interest affinity embeddings (`30%`), and recently gained popular public creators (`10%`), excluding self, already-followed, blocked, banned, and private accounts.

## Endpoint
`GET /recommendations/users`

## Authentication
Bearer JWT (`RS256`, issued by `auth-service`).

---

## Query Parameters
| Parameter | Type | Default | Description |
|---|---|---|---|
| `limit` | integer (`1..50`) | `10` | Maximum number of suggestions to return |

---

## Response

### 200 OK
```json
{
  "users": [
    {
      "userId": "usr_456",
      "username": "bob_ml",
      "name": "Bob",
      "avatarUrl": null,
      "verified": true,
      "followerCount": 1420,
      "reason": "followed_by_friends",
      "mutualFollowers": 3
    }
  ]
}
```

- `reason`: `"followed_by_friends" | "similar_interests" | "popular"`
- `mutualFollowers`: Count of the viewer's current follows who follow the suggested user.
- Cached in Redis at `users:{userId}` for `CACHE_TTL_SECONDS` (`300s`).
