# Confirm Custom Emoji Upload (`POST /spaces/:id/emojis/confirm`)

Verifies the uploaded PNG/GIF in S3 storage (format magic bytes, max `256KB`, max `128x128` pixels), registers it in `space_emojis`, and invalidates Redis emoji cache.

---

## Route Overview
- **Method**: `POST`
- **Path**: `/spaces/:id/emojis/confirm`
- **Authentication**: `Bearer <accessToken>` (`spaces` audience)
- **Permissions**: Requires `MANAGE_SPACE`.

---

## Request Body
| Field | Type | Constraints |
|---|---|---|
| `name` | `string` | `2..32` chars, lowercase `^[a-z0-9_]{2,32}$` |
| `objectKey` | `string` | Must match `spaces/{spaceId}/emojis/{uuid}.{png\|gif}` |

## Response (`201 Created`)
```json
{
  "emoji": {
    "id": "674d1e000000000000000001",
    "spaceId": "...",
    "name": "party_cat",
    "imageKey": "spaces/.../emojis/....png",
    "imageUrl": "http://localhost:9000/nebron-media/spaces/.../emojis/....png",
    "uploadedBy": "owner-id",
    "createdAt": "2026-12-02T05:25:00.000Z"
  }
}
```
- Returns `409 emoji_name_taken` if `:name:` already exists in the space. Logs `emoji_created` in `space_audit_log`.
