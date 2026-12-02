# Request Custom Emoji Upload URL (`POST /spaces/:id/emojis/upload-url`)

Generates an R2/MinIO S3 presigned POST slot for uploading a custom space emoji image.

---

## Route Overview
- **Method**: `POST`
- **Path**: `/spaces/:id/emojis/upload-url`
- **Authentication**: `Bearer <accessToken>` (`spaces` audience)
- **Permissions**: Requires `MANAGE_SPACE`.

---

## Request Body
```json
{
  "contentType": "image/png",
  "contentLength": 16384
}
```
- **Constraints**: Only `image/png` and `image/gif` up to `262144` bytes (256 KB), max 50 custom emojis per space.

## Response (`200 OK`)
```json
{
  "uploadUrl": "http://localhost:9000/nebron-media",
  "fields": { "key": "spaces/<spaceId>/emojis/<uuid>.png" },
  "objectKey": "spaces/<spaceId>/emojis/<uuid>.png",
  "expiresAt": "2026-12-02T05:30:00.000Z",
  "maxBytes": 262144
}
```
