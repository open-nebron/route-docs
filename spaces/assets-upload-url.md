# Upload Space Asset URL (`POST /spaces/:id/assets/upload-url`)

Generates a presigned S3/MinIO POST upload slot for Space icon or banner images selected directly from the user's gallery or file picker.

- **Service**: `spaces-service` (Port `4005`)
- **Authentication**: Required (Bearer JWT with `MANAGE_SPACE` permission or Space owner)

---

## Request Body
```json
{
  "kind": "icon",
  "contentType": "image/jpeg",
  "contentLength": 65536
}
```
- `kind`: `"icon" | "banner"`
- `contentType`: `"image/png" | "image/jpeg" | "image/webp" | "image/gif"`
- `contentLength`: Optional integer (`1` to `5242880` bytes / 5 MB)

## Response (`200 OK`)
```json
{
  "uploadUrl": "http://localhost:9000/nebron-media",
  "fields": { "key": "spaces/<spaceId>/icon/<uuid>.jpg", "...": "..." },
  "objectKey": "spaces/<spaceId>/icon/<uuid>.jpg",
  "expiresAt": "2026-12-09T07:35:00.000Z",
  "maxBytes": 5242880
}
```
After uploading via multipart `POST` to `uploadUrl`, persist `iconKey: objectKey` or `bannerKey: objectKey` via `PATCH /spaces/:id`.
