# Reject Join Request (`POST /spaces/:id/join-requests/:requestId/reject`)

Rejects a pending join request with an optional reason. Does not create a membership record.

---

## Route Overview
- **Method**: `POST`
- **Path**: `/spaces/:id/join-requests/:requestId/reject`
- **Authentication**: `Bearer <accessToken>` (`spaces` audience)
- **Permissions**: Requires `MANAGE_SPACE`.

---

## Request Body
```json
{
  "reason": "Application cohort is closed"
}
```

## Response (`200 OK`)
```json
{
  "rejected": true,
  "request": {
    "id": "...",
    "status": "rejected",
    "reviewedAt": "2026-12-02T05:10:00.000Z",
    "reviewedBy": "admin-id",
    "rejectionReason": "Application cohort is closed"
  }
}
```
- Logs `join_request_rejected` to `space_audit_log`.
