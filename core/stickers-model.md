# Animated Stickers Data Model & Pack Types

Behavior specification for user-owned and space-owned animated sticker packs across `core-api`, `chat-service`, and Nebron Web.

---

## Collections (`nebron_core` MongoDB)

### `sticker_packs`
- `_id`: Mongo ObjectId
- `ownerId`: User ID of pack creator
- `ownerType`: `'user' | 'space'`
- `spaceId`: Optional Space ID when `ownerType === 'space'`
- `name`: String (`1..50` chars)
- `coverStickerKey`: R2 key under `stickers/{userId|spaceId}/...`
- `coverStickerUrl`: Public asset URL computed from `R2_PUBLIC_BASE_URL`
- `isPublic`: Boolean (`false` by default; `true` enables discovery in trending/public tabs)
- `usageCount`: Number (incremented when stickers from pack are sent/reacted)
- `createdAt`, `updatedAt`: Dates
- **Indexes**:
  - `{ ownerId: 1, ownerType: 1, createdAt: -1 }`
  - `{ spaceId: 1, createdAt: -1 }`
  - `{ isPublic: 1, usageCount: -1, createdAt: -1 }`

### `stickers`
- `id`: UUID (`idx_stickers_id_unique`)
- `packId`: String (`_id` of parent `sticker_packs` document)
- `name`: Shortcode (`1..30` lowercase `[a-z0-9]`)
- `fileKey`: R2 key under `stickers/{userId|spaceId}/...`
- `fileUrl`: Public asset URL
- `format`: `'webp' | 'gif' | 'apng' | 'png'`
- `width`, `height`: Integer dimensions (`1..4096`)
- `sizeBytes`: Confirmed R2 byte length (`1..1048576` bytes / max `1 MB`)
- `createdAt`: Date
- **Index**: `{ packId: 1, createdAt: 1 }`

---

## Ownership & Access Rules

1. **User Packs (`ownerType: 'user'`)**: Manageable only by `ownerId`. Private until `POST /sticker-packs/:id/publish` sets `isPublic: true`.
2. **Space Packs (`ownerType: 'space'`)**: Require `MANAGE_SPACE` (or `ADMINISTRATOR` / space owner) via `spaces-service` `/spaces/:id/permissions/:userId` to create, upload, delete, or publish; readable by any space member.
3. **Chat Delivery (`messages.kind = 'sticker'`)**: Stored in ScyllaDB `messages` with JSON `body` (`{ stickerId, packId, fileUrl, name, format, width, height }`) and rendered borderless without bubble background.
