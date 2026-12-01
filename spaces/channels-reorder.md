# Reorder Channels (`POST /spaces/:id/categories/:catId/channels/reorder`)

Persists the display order of channels within a category (or `uncategorized` for top-level channels with `categoryId: null`).

- **Method**: `POST`
- **Path**: `/spaces/:id/categories/:catId/channels/reorder`
- **Service**: `spaces-service` (`4005`)
- **Authentication**: `Bearer <accessToken>` (`spaces` audience)
- **Permissions**: Requires `MANAGE_CHANNELS`.

## Path Parameters
- `catId`: Category ObjectId or `"uncategorized"`.

## Request Body
`{ "order": ["chId1", "chId2", ...] }` (`1–200` ObjectIds within the bucket; unspecified channels keep relative order after listed ones).

## Response (`200 OK`)
`{ "channels": [ ... ] }` sorted by updated `position` ASC.
