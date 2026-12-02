# Accept Contact Invite Referral (`POST /invites/accept/:code`)

Links a newly signed-up user to the sender of an invitation link (`?invite=CODE` on `/register`) and marks the invite accepted.

---

## Route Overview

- **Method / Path**: `POST /invites/accept/:code` (`core-api:4002`, Web Proxy `/api/core/invites/accept/:code`)
- **Authentication**: Bearer JWT required (invoked immediately after registration + login)
- **Rate Limit**: `20` requests / minute per user (`ratelimit:invites_accept`)

---

## Behavior & Errors

1. Looks up `invites` by `inviteCode === :code`.
2. Rejects own invites (`inviterId === userId` -> `400 cannot_accept_own_invite`), expired invites (`400 invite_expired`), or invites already used by another user (`409 invite_already_used`).
3. Updates invite `{ status: 'accepted', acceptedByUserId: userId, acceptedAt }` and records `{ inviterId, inviteeId: userId, inviteCode, acceptedAt }` in `referrals`.
4. Returns `204 No Content`.
