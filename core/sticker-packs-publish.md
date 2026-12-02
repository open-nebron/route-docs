# Publish or Moderate Sticker Pack (`POST /sticker-packs/:id/publish`)

Publishes a sticker pack to the public catalog (`isPublic: true`) or allows moderation unpublishing (`isPublic: false`).

- **Method / Path**: `POST /sticker-packs/:id/publish` (`core-api:4002`, Bearer JWT)
- **Access**: Pack owner (`ownerId === userId`), space admin (`MANAGE_SPACE`), or platform admin (`isAdmin`).
- **Moderation Check**: When publishing (`isPublic: true`), checks pack `name` against `banned_hashtags` (`403 moderation_blocked` on match).
- **Body**: Optional `{ "isPublic": true }` (defaults `true`).
- **Response (`200 OK`)**: `{ pack }`.
