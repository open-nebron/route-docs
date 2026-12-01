# Admin Update Member Nickname (`PATCH /spaces/:id/members/:userId/nickname`)

Updates another space member's per-space nickname. Requires `MANAGE_NICKNAMES` (`1n << 20n`) permission and respects role hierarchy (cannot modify higher/equal roles or the space owner unless caller is owner).

- **Method**: `PATCH`
- **Path**: `/spaces/:id/members/:userId/nickname`
- **Service**: `spaces-service` (`4005`)
- **Authentication**: `Bearer <accessToken>` (`spaces` audience)

## Request Body
```json
{
  "nickname": "Guest Speaker"
}
```

## Response
- `204 No Content`
- `403 missing_permission` / `403 insufficient_role_hierarchy` / `403 cannot_modify_owner`
- `404 member_not_found`
