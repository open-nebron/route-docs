# Internal Sticker Lookup (`GET /internal/stickers/:stickerId`, `/batch`)

Internal endpoints on `core-api` called by `chat-service` to verify sticker existence, pack access, and hydrate sticker reaction pills.

- **Lookup & Access Check**: `GET /internal/stickers/:stickerId?userId=...&trackUsage=1` (`x-internal-token`)
  - Resolves `sticker` + parent `pack`.
  - When `userId` is passed, verifies access (`pack.isPublic`, `pack.ownerId === userId`, or space membership for `ownerType === 'space'`); returns `403 forbidden` if unauthorized or `404 sticker_not_found`.
  - Increments pack `usageCount` when `trackUsage=1`.
- **Batch Metadata**: `GET /internal/stickers/batch?ids=...` (`x-internal-token`)
  - Returns `{ stickers: [...] }` (up to 100 IDs) for hydrating `sticker:<id>` chat reaction pills.
