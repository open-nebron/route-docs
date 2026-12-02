# List & Fetch Sticker Packs (`GET /sticker-packs`, `GET /sticker-packs/:id`)

Lists caller-owned packs, space-owned packs, or public trending packs, and fetches individual packs with their ordered stickers.

- **List Packs**: `GET /sticker-packs` (`core-api:4002`, Bearer JWT)
  - Default: caller's personal packs (`ownerType: 'user'`)
  - `?spaceId=<id>`: packs owned by space (requires space membership)
  - `?scope=trending` or `?scope=public`: public packs ordered by `usageCount` desc, `createdAt` desc
  - `?includeStickers=1`: hydrates `stickers[]` inline per pack
- **Single Pack**: `GET /sticker-packs/:id` (`core-api:4002`, Bearer JWT)
  - Enforces access: public pack -> allowed; user pack -> `ownerId === caller`; space pack -> space member (`403 forbidden` otherwise)
  - Returns `{ pack, stickers }`
