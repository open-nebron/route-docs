# Follow Button State Machine (`FollowButton`)

Frontend state machine and API synchronization flow for the `FollowButton` component (`web-frontend/components/social/follow-button.tsx`).

---

## 1. Visual States

| State | Condition | Label / Icon | Primary Click Action |
|---|---|---|---|
| `self` | `viewer.userId === targetUserId` | Hidden (`null`) | N/A |
| `following` | `status.following === true` | `"Following"` (subtle check/secondary variant) | Calls `DELETE /users/:userId/follow` |
| `requested` | `status.following === false && status.hasPendingRequest === true` | `"Requested"` (outline/muted clock) | Opens withdraw confirmation popover (`"Withdraw request?"`), which calls `DELETE /users/me/follow-requests/:id` |
| `idle-private` | `status.following === false && !status.hasPendingRequest && targetIsPrivate === true` | `"Follow"` with lock indicator | Calls `POST /users/:userId/follow` → transitions to `requested` (`201` with `requestId`) |
| `idle` | `status.following === false && !status.hasPendingRequest && targetIsPrivate === false` | `"Follow"` | Calls `POST /users/:userId/follow` → transitions to `following` (`204`) |

---

## 2. Mount & Real-Time Synchronization

1. **Initial hydration**: When `targetUserId !== viewer.userId`, `FollowButton` queries `GET /users/:userId/follow-status` (`['follow-status', targetUserId]`) on mount unless initial props are already fresh, ensuring `following`, `hasPendingRequest`, and `pendingRequestId` stay accurate across reloads.
2. **Optimistic / Mutation transitions**:
   - `POST /users/:userId/follow` returns `204 No Content` for public accounts (`following: true`) or `201 Created` with `{ status: "requested", requestId }` for private accounts (`hasPendingRequest: true, pendingRequestId: requestId`).
   - `DELETE /users/me/follow-requests/:id` clears `hasPendingRequest` and `pendingRequestId`, returning the button to `idle-private` (or `idle` if target became public).
3. **WebSocket updates (`ws-provider.tsx`)**:
   - Receiving `follow_request.approved` / `core.follow_request.approved` invalidates `['follow-status']`, `['user']`, `['user-by-username']`, `['conversations']`, and `['outgoing-follow-requests']`, automatically transitioning `"Requested"` → `"Following"` and unlocking profile content without a page refresh.
   - Receiving `core.user.privacy_changed` invalidates `['user']`, `['user-by-username']`, `['follow-status']`, and `['profile']`.
