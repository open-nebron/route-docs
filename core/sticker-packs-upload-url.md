# Request Sticker Pack Cover Upload URL (`POST /sticker-packs/upload-url`)

Issues a presigned S3/R2 `POST` upload slot for a sticker pack cover asset.

- **Method / Path**: `POST /sticker-packs/upload-url` (`core-api:4002`)
- **Authentication**: Bearer JWT required

## Request Body
```json
{
  "contentType": "image/webp",
  "contentLength": 65536,
  "spaceId": "optional-space-id"
}
```
- `contentType`: `'image/webp' | 'image/gif' | 'image/apng' | 'image/png'`
- `contentLength`: `1..1048576` (`MAX_STICKER_BYTES = 1 MB`)
- `spaceId`: Optional; requires `MANAGE_SPACE` permission in `spaces-service`

## Response (`200 OK`)
Returns `{ uploadUrl, fields, objectKey, expiresAt, maxBytes }` with `objectKey` under `stickers/{spaceId|userId}/{uuid}.{ext}`.
