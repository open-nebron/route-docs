# Reorder Categories (`POST /spaces/:id/categories/reorder`)

Persists the display order of categories in a space after drag-and-drop reordering.

- **Method**: `POST`
- **Path**: `/spaces/:id/categories/reorder`
- **Service**: `spaces-service` (`4005`)
- **Authentication**: `Bearer <accessToken>` (`spaces` audience)
- **Permissions**: Requires `MANAGE_CHANNELS`.

## Request Body
`{ "order": ["catId1", "catId2", ...] }` (`1–200` ObjectIds; unspecified categories are appended preserving relative order).

## Response (`200 OK`)
`{ "categories": [ ... ] }` sorted by updated `position` ASC.
