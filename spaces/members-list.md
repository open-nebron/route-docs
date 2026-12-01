# List Space Members (`GET /spaces/:id/members`)

Returns paginated members sorted by role hoisting (`isOwner` / highest role `position` DESC, then `joinedAt` DESC), enriched with profile identity, verification badge, online presence, per-space nickname, and role colors. Respects privacy (`isPrivate` profile masking shows avatar, name, username, and verified badge without bio/follower leakage; `showOnlineStatus: "nobody"` hides `online` status).

- **Method**: `GET`
- **Path**: `/spaces/:id/members?limit=50&before=<cursor>`
- **Service**: `spaces-service` (`4005`)
- **Authentication**: `Bearer <accessToken>` (`spaces` audience, active member required)

## Response (`200 OK`)
Both `data` (new SPACES-1 envelope) and `members` (legacy alias) arrays are returned for backward compatibility, along with `hasMore` and `nextCursor`:
```json
{
  "data": [
    {
      "userId": "674...",
      "spaceId": "674...",
      "username": "alice",
      "name": "Alice",
      "avatarUrl": "https://...",
      "verified": true,
      "isPrivate": false,
      "nickname": "Mod Alice",
      "roles": [{ "id": "...", "name": "Moderator", "color": "#3B82F6", "position": 10 }],
      "roleIds": ["..."],
      "topRole": { "id": "...", "name": "Moderator", "color": "#3B82F6", "position": 10 },
      "online": true,
      "joinedAt": "2026-12-01T12:00:00.000Z",
      "timeoutUntil": null,
      "isOwner": false
    }
  ],
  "members": ["..."],
  "hasMore": false,
  "nextCursor": null
}
```
