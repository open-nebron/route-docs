# Get Similar Content Recommendations

Finds posts or reels with the highest cosine similarity against the source item's vector in `content_embeddings`, excluding the source item itself, the viewer's own posts/reels, blocked authors, and unfollowed private accounts.

## Endpoint
`GET /recommendations/similar-content`

## Authentication
Bearer JWT (`RS256`, issued by `auth-service`).

---

## Query Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `contentType` | `"post" \| "reel"` | Yes | Content type of the source item |
| `contentId` | string | Yes | Source post or reel ID |
| `limit` | integer (`1..50`) | No (`10`) | Maximum similar items to return |

---

## Response

### 200 OK
```json
{
  "data": [
    {
      "contentType": "post",
      "content": {
        "id": "66b1...",
        "body": "Related ML engineering post",
        "hashtags": ["ml"],
        "likeCount": 18,
        "commentCount": 2,
        "saveCount": 3,
        "shareCount": 1,
        "createdAt": "2026-12-01T08:00:00.000Z",
        "author": {
          "userId": "usr_789",
          "username": "carol",
          "name": "Carol",
          "avatarUrl": null,
          "verified": false
        }
      },
      "similarity": 0.9142
    }
  ]
}
```

- Excludes items matching the viewer's negative signals (`not_interested`, `show_fewer_like_this`, `mute_author`, or muted topic hashtags).
- Reranks eligible matches with MMR (`lambda = rec:mmr:lambda`, default `0.65`) so top-1 retains highest cosine similarity while remaining items span diverse creators.
- Returns `{ "data": [] }` if the source item has no computed embedding (`embeddingDim === 0`), belongs to an unfollowed private account, or belongs to a blocked author.
- Cached in Redis at `similar:{contentType}:{contentId}:{userId}` for `CACHE_TTL_SECONDS` (`600s`).
