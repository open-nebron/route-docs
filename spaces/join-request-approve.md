# Approve Join Request (`POST /spaces/:id/join-requests/:requestId/approve`)

Approves a pending join request for a private space and adds the requester as a space member.

---

## Route Overview
- **Method**: `POST`
- **Path**: `/spaces/:id/join-requests/:requestId/approve`
- **Authentication**: `Bearer <accessToken>` (`spaces` audience)
- **Permissions**: Requires `MANAGE_SPACE`.

---

## Response (`200 OK`)
```json
{
  "approved": true,
  "space": { "id": "...", "memberCount": 12 },
  "request": {
    "id": "...",
    "status": "accepted",
    "reviewedAt": "2026-12-02T05:10:00.000Z",
    "reviewedBy": "admin-id"
  }
}
```
- Emits `spaces.member.added`, `member_joined` system message, and `join_request_approved` audit log entry.
- Returns `409 request_already_resolved` if already accepted/rejected, or `403 space_banned` if requester is banned.
