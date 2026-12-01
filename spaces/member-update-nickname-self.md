# Update Own Space Nickname (`PATCH /spaces/:id/members/me`)

Sets or resets the caller's per-space display nickname (`1–32` characters, or `null` to clear).

- **Method**: `PATCH`
- **Path**: `/spaces/:id/members/me`
- **Service**: `spaces-service` (`4005`)
- **Authentication**: `Bearer <accessToken>` (`spaces` audience, active member required)

## Request Body
```json
{
  "nickname": "Community Mod"
}
```

## Response
- `204 No Content`
- `400` validation error / `403 not_a_member`
