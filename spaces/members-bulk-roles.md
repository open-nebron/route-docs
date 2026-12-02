# Bulk Member Roles (`POST /spaces/:id/members/bulk-roles`)

Adds and/or removes roles across up to 100 members in a single operation.

---

## Route Overview
- **Method**: `POST`
- **Path**: `/spaces/:id/members/bulk-roles`
- **Authentication**: `Bearer <accessToken>` (`spaces` audience)
- **Permissions**: Requires `MANAGE_ROLES` plus role hierarchy enforcement against target roles and target members.

---

## Request Body
```json
{
  "userIds": ["user-1", "user-2"],
  "addRoles": ["674d1a000000000000000010"],
  "removeRoles": []
}
```
| Field | Type | Constraints |
|---|---|---|
| `userIds` | `string[]` | `1..100` valid user IDs (`400` if empty or `> 100`) |
| `addRoles` | `string[]` | Role ObjectIds belonging to the space |
| `removeRoles` | `string[]` | Role ObjectIds belonging to the space |

## Response (`204 No Content`)
- Invalidates space permissions cache, publishes `spaces.member.roles.changed` per member, and records `bulk_roles_updated` in `space_audit_log`.
