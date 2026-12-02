# Stories Feed & Viewers (`GET /stories`, `GET /stories/:id/viewers`)

Retrieves active 24-hour stories grouped by user for the feed story bar, plus author-only viewer lists (`Seen by`).

---

## Route Overview

- **Feed Endpoint**: `GET /stories`
- **User Stories**: `GET /stories/:userId`
- **Viewers Endpoint (author only)**: `GET /stories/:id/viewers`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience `"core"`)
- **Service**: `core-api` (Port: `4002`)

---

## Response Highlights

- `GET /stories` returns `{ groups: StoryGroup[] }` where each group includes `userId`, `username`, `name`, `avatarUrl`, `hasUnviewed`, `isMine`, and `stories[]`.
- Each story item returns `viewerCount`, `viewedByMe`, `mediaType`, `mediaUrl`, `duration`, `caption`, and `createdAt`.
- `GET /stories/:id/viewers` returns `{ viewerCount, viewers: Array<{ userId, username, name, avatarUrl, viewedAt }> }` ordered for display (`Seen by N`).
- Story viewer interactions on web:
  - **Story reply**: Sends a DM via existing `POST /conversations/:id/messages` with prefix `"Replied to your story: \"...\""`.
  - **Heart reaction**: Client-side animated floating heart feedback without extra server roundtrips.
