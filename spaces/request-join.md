# Request to Join Space (`POST /spaces/:id/request-join`)

Allows a user to join a `public` space directly or submit a pending join request for a `private` space.

---

## Route Overview
- **Method**: `POST`
- **Path**: `/spaces/:id/request-join`
- **Authentication**: `Bearer <accessToken>` (`spaces` audience)

---

## Behavior
- **Banned users**: Returns `403 space_banned`.
- **Already member**: Returns `200 OK` `{ "status": "already_member", "joined": true, "alreadyMember": true, "space": { ... } }`.
- **Public space (`visibility = "public"`)**: Automatically adds user as a member, increments `memberCount`, emits `member_joined` system message & audit log entry, and returns `200 OK` `{ "status": "joined", "joined": true, "alreadyMember": false, "space": { ... } }`.
- **Unlisted space (`visibility = "unlisted"`)**: Returns `403 invite_required`.
- **Private space (`visibility = "private"`)**:
  - Returns `409 request_pending` if user already has a pending request.
  - Otherwise inserts into `space_join_requests` and returns `201 Created` `{ "status": "pending", "joined": false, "request": { ... } }`.
