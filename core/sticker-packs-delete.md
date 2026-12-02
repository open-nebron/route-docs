# Delete Sticker or Sticker Pack (`DELETE /sticker-packs/:id/...`)

Deletes an individual sticker or removes a sticker pack with cascading deletion of all child stickers and R2 storage assets.

- **Delete Sticker**: `DELETE /sticker-packs/:id/stickers/:stickerId` (`core-api:4002`, Bearer JWT)
  - Requires pack ownership (`ownerId === userId`) or `MANAGE_SPACE`.
  - Deletes sticker document and R2 object `fileKey`. Returns `204 No Content`.
- **Delete Pack**: `DELETE /sticker-packs/:id` (`core-api:4002`, Bearer JWT)
  - Requires pack ownership, `MANAGE_SPACE`, or platform admin (`isAdmin`).
  - Deletes `sticker_packs` doc, all `stickers` where `packId === id`, cover `coverStickerKey`, and every sticker `fileKey` from R2. Returns `204 No Content`.
