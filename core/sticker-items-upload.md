# Upload & Confirm Sticker Item (`POST /sticker-packs/:id/stickers/...`)

Adds an animated WebP/GIF/APNG or static PNG sticker (`<= 1 MB`) to an existing user or space pack.

- **Presign Slot**: `POST /sticker-packs/:id/stickers/upload-url` (`core-api:4002`, Bearer JWT)
  - Body: `{ contentType: 'image/webp'|'image/gif'|'image/apng'|'image/png', contentLength: 1..1048576 }`
  - Validates pack ownership (`ownerId === userId` or `MANAGE_SPACE`) and `120` sticker cap per pack.
- **Confirm Sticker**: `POST /sticker-packs/:id/stickers/confirm` (`core-api:4002`, Bearer JWT)
  - Body: `{ name: string (1-30 [a-z0-9]), fileKey: string, width: 1..4096, height: 1..4096 }`
  - Re-validates uploaded R2 object via `HeadObject` (`<= 1 MB`, whitelisted format, valid key prefix).
  - Returns `201 Created` `{ sticker }`.
