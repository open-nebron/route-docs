# Public Space Directory (`GET /spaces/discover` & `GET /spaces/:id/preview`)

Lists public spaces sorted descending by `memberCount`, with optional text search, category filter, and authenticated membership checks.

---

## Discover Public Spaces
- **Method**: `GET`
- **Path**: `/spaces/discover?q=&category=&limit=20&before=`
- **Authentication**: Optional Bearer token (works anonymously; when authenticated, `joined` reflects active membership)

### Query Parameters
| Parameter | Type | Default | Description |
|---|---|---|---|
| `q` | `string` | — | Text search across space `name` and `description` |
| `category` | `string` | — | Optional category filter (`gaming`, `community`, `study`, `team`, etc.) |
| `limit` | `number` | `20` | Page size (`1..50`) |
| `before` | `string` | — | Pagination cursor (`nextCursor` from prior page) |

### Response (`200 OK`)
```json
{
  "data": [
    {
      "id": "674d1a000000000000000001",
      "name": "Nebron Creators",
      "description": "Community showcase",
      "iconUrl": null,
      "bannerUrl": null,
      "memberCount": 142,
      "onlineCount": 18,
      "verified": false,
      "category": "community",
      "visibility": "public",
      "joined": false
    }
  ],
  "hasMore": false,
  "nextCursor": null
}
```

---

## Space Preview (`GET /spaces/:id/preview`)
Returns non-member preview metadata (`visibility`, `memberCount`, `onlineCount`, `joined`, `pendingRequest`) for rendering space join / request-to-join cards before admission.
