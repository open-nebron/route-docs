# Update Space & Visibility (`PATCH /spaces/:id`)

Updates space metadata (`name`, `description`, `iconKey`, `bannerKey`), discovery `visibility`, and `category`.

See [Spaces CRUD & Detail](./spaces.md) for full CRUD specifications.

---

## Visibility Modes
- `public`: Listed in `GET /spaces/discover`; anyone can join directly.
- `unlisted` (default): Invite-link only; hidden from public directory.
- `private`: Hidden from directory; users may join via invite link or submit a join request via `POST /spaces/:id/request-join`.

## Request Fields (`PATCH /spaces/:id`)
Requires `MANAGE_SPACE` permission or ownership.
```json
{
  "name": "Nebron Builders",
  "description": "Community & engineering discussions",
  "visibility": "public",
  "category": "tech"
}
```
Logs `space_updated` to `space_audit_log` and emits `spaces.space.updated`.
