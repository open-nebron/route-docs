# Space Invites Management (`GET /spaces/:id/invites` & `POST /spaces/:id/invites/:code/revoke`)

Lists space invite codes (with usage history and `usedBy` summaries) and supports revoking invites via either `POST .../revoke` or `DELETE ...`.

---

## List Invites
- **Method**: `GET`
- **Path**: `/spaces/:id/invites`
- **Authentication**: `Bearer <accessToken>` (`spaces` audience)
- **Permissions**: Requires `MANAGE_SPACE`.

### Response (`200 OK`)
```json
{
  "invites": [
    {
      "code": "AbCd12Ef",
      "url": "/spaces/join/AbCd12Ef",
      "spaceId": "...",
      "createdBy": "owner-id",
      "maxUses": null,
      "uses": 1,
      "usedBy": [
        { "userId": "member-id", "username": "bob", "joinedAt": "2026-12-02T05:00:00.000Z" }
      ],
      "expiresAt": null,
      "revokedAt": null,
      "createdAt": "2026-12-02T04:55:00.000Z"
    }
  ]
}
```

---

## Revoke Invite
- **Method**: `POST` (alias for `DELETE /spaces/:id/invites/:code`)
- **Path**: `/spaces/:id/invites/:code/revoke`
- **Permissions**: Requires `CREATE_INVITES`.
- **Response**: `204 No Content`. Logs `invite_revoked` to `space_audit_log`.
