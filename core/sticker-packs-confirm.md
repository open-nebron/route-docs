# Confirm Sticker Pack Creation (`POST /sticker-packs/confirm`)

Validates the uploaded cover object via R2 `HEAD` metadata (size <= `1 MB`, whitelisted format, valid owner/space scope) and creates a `sticker_packs` document.

- **Method / Path**: `POST /sticker-packs/confirm` (`core-api:4002`)
- **Authentication**: Bearer JWT required

## Request Body
```json
{
  "name": "Cozy Reactions",
  "coverStickerKey": "stickers/usr_123/abc.webp",
  "ownerType": "user",
  "spaceId": "optional-space-id"
}
```
When `spaceId` is provided or `ownerType === "space"`, validates `MANAGE_SPACE` permission in that space.

## Response (`201 Created`)
Returns `{ pack }` with `isPublic: false`, `coverStickerUrl`, `ownerType`, and timestamps.
