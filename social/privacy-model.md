# Private Accounts & Content Visibility Model (Model B)

Canonical reference for Nebron's private account privacy model (`isPrivate`), follow requests, and visibility rules across all services.

---

## 1. Account Privacy Modes

- **`isPrivate: false` (default)**: Public account. Anyone (not blocked) can view profile, posts, reels, stories, followers/following, and follow immediately (`204`).
- **`isPrivate: true`**: Private account (Twitter-protected Model B).
  - Existing followers remain intact when switching `false -> true`.
  - New follow attempts create a pending `follow_request` (`200 { status: "requested", requestId }`).
  - Owner approves (`POST /users/me/follow-requests/:id/approve`) -> creates follow, deletes request, notifies requester via WS.
  - Owner cancels (`POST /users/me/follow-requests/:id/cancel`) -> deletes request silently (no notification, no reason, no cooldown; requester can immediately retry).
  - Switching `true -> false` auto-approves all pending requests into follows (excluding blocked pairs).

---

## 2. Profile Visibility (`GET /users/:userId`, `GET /users/by-username/:username`)

| Field | Public Account | Private Account (Follower / Self / Admin) | Private Account (Non-Follower) |
|---|---|---|---|
| `userId`, `username`, `name`, `avatarUrl`, `verified`, `isPrivate` | Returned | Returned | Returned |
| `followerCount`, `followingCount`, `isFollowingViewer` | Returned | Returned | Returned |
| `isFollowingTarget`, `hasPendingRequest`, `pendingRequestId` | Returned | Returned | Returned |
| `bio`, `about`, `bannerUrl`, `postCount`, `createdAt`, `online`, `lastSeenAt` | Returned | Returned | **Omitted** |

- `GET /users/search` includes private accounts with `isPrivate: true` so users can find and request to follow them.

---

## 3. Content & Interaction Visibility Matrix

Helper: `src/modules/privacy/visibility.ts` (`canViewPrivateContent`, `assertCanViewPrivateContent`, `getVisibleAuthorIds`).

When a non-follower accesses a private user's content or interacts with it:
- **Status**: `403 Forbidden`
- **Body**: `{ "error": { "code": "private_account", "message": "This account is private" } }`
- **Header**: `X-Private-Account: 1`

Protected endpoints:
- **Lists & Details**: `GET /users/:userId/posts`, `GET /users/:userId/reels`, `GET /stories/:userId`, `GET /users/:userId/followers`, `GET /users/:userId/following`, `GET /users/:userId/stats`, `GET /posts/:id`, `GET /reels/:id`, `GET /posts/:id/comments`, `GET /comments/:id/replies`.
- **Interactions**: `POST /posts/:id/like`, `POST /posts/:id/save`, `POST /reels/:id/like`, `POST /reels/:id/save`, `POST /comments/:id/save`, `POST /share`, `POST /posts/:id/comments`, `POST /comments/:id/like`, `PUT /comments/:id/reactions/:emoji`.
- **Feeds & Discovery**:
  - `GET /stories` excludes private accounts the viewer does not follow.
  - `GET /explore/trending` excludes all private accounts' posts and reels.
  - `GET /hashtags/:tag/posts` excludes posts from private accounts unless the viewer follows the author.
  - `GET /search/social` applies application-level filtering (`getVisibleAuthorIds` + Meilisearch exclusion) to exclude posts/reels authored by private users the viewer does not follow. (Tradeoff: larger candidate sets may be queried before filtering; acceptable for MVP without caching follower graphs in Meilisearch.)

---

## 4. Precedence & Overrides

1. **Block Filter Precedence**: Blocks always take precedence over privacy and follow requests (a blocked user cannot request to follow, and an owner cannot approve a request if a block exists).
2. **Admin Override**: Users with `isAdmin: true` bypass `private_account` checks for moderation visibility, though admins cannot approve/cancel follow requests on a user's behalf.
3. **Unfollow Revocation**: Unfollowing a private user (`DELETE /users/:userId/follow`) immediately revokes access on the next request.

---

## 5. Frontend UI Flow (`web-frontend`)

- **Privacy Settings (`/settings/privacy`)**: Toggling `isPrivate` opens a confirmation dialog explaining either *"Only approved followers will be able to see your posts, reels, stories, and follower lists"* (`false -> true`) or *"All pending follow requests will be approved and your posts will be visible to everyone"* (`true -> false`).
- **Follow Requests (`/settings/follow-requests`)**: Displays **Incoming** requests (`Approve` button, silent `Cancel` with confirmation dialog) and **Sent** requests (`Withdraw` with confirmation dialog). Live pending counts sync to `settings-sidebar` and `app-sidebar` badges via `useChatStore` and WebSocket events (`follow_request.new`, `core.follow_request.created`, `core.follow_request.withdrawn`).
- **Locked Profile View (`/[username]`)**: When `profile.isPrivate && !profile.isSelf && !profile.isFollowingTarget`, only public header fields (`userId`, `username`, `name`, `avatarUrl`, `verified`, `isPrivate`, `followerCount`, `followingCount`, `FollowButton`, `Send Message`) and `<PrivateAccountLock />` are rendered; bio, about, tabs, posts, reels, stories, and follower/following lists are hidden. Attempting `Send Message` when `dm_not_allowed` (`403`) is returned shows an inline banner without opening an empty chat.
- **Search (`search-dialog.tsx`)**: Displays a lock icon next to private accounts (`u.isPrivate`).
