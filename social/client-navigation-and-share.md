# Client Navigation, Deep Links & In-App Share Flow

Reference guide for Web (`web-frontend`) and Mobile (`mobile-app`) app routes, canonical deep links, and the unified In-App Share popup.

---

## 1. Mobile & Web Client App Routes

| Client Route | Mobile (`Expo Router`) | Web (`Next.js App Router`) | Query / Behavior Notes |
|---|---|---|---|
| `/reels/[id]` | `src/app/reels/[id].tsx` | `app/(app)/reels/[id]/page.tsx` | Dedicated detail stack route (Mobile preserves Back navigation to Profile/Explore/Search/Analytics). Accepts optional `?userId=<authorId>` to swipe through the author's remaining reels next. Uses `GET /reels/:id` and `GET /users/:userId/reels`. |
| `/posts/[id]` | `src/app/posts/[id].tsx` | `app/(app)/posts/[id]/page.tsx` | Single post detail and threaded comments view (`#comment-<id>` supported externally). |
| `/join/[code]` | `src/app/join/[code].tsx` | `app/(app)/join/[code]/page.tsx` | Resolves invite code (`POST /invites/:code/join`) and enters the Space. |
| `/spaces/join/[code]` | `src/app/spaces/join/[code].tsx` | `app/(app)/spaces/join/[code]/page.tsx` | Canonical Space invite deep-link alias mapped to invite join flow. |
| `/u/[userId]` | `src/app/u/[userId].tsx` | `app/(app)/u/[userId]/page.tsx` | Canonical short user link resolving to full user profile (`/users/[userId]`). Also used for private profiles and story share links. |
| `/live` & `/live/[streamId]` | `src/app/live.tsx` | `app/(app)/live/page.tsx`, `app/(app)/live/[streamId]/page.tsx` | Live stream directory, LiveKit broadcast (`live/create`), and watch rooms. |
| `/settings/voice` | `src/app/settings/voice.tsx` | `app/(app)/settings/voice/page.tsx` | Voice & Push-to-Talk preferences (`GET/PATCH /users/me/voice-preferences`). |
| `/settings/stickers` | `src/app/settings/stickers.tsx` | `app/(app)/settings/stickers/page.tsx` | Sticker pack management & publishing (`core-api` stickers endpoints). |
| `/settings/security` | `src/app/settings/security.tsx` | `app/(app)/settings/security/page.tsx` | Security, E2E verification, and session controls. |

---

## 2. Unified In-App Share Flow (`ShareSheetModal` / `ShareDialog`)

Both clients prioritize **In-App Sharing first** via a single unified popup rather than immediate clipboard copies or raw OS share sheets:

1. **Supported Targets (`ShareContentType`)**:
   - `'post' | 'reel' | 'comment' | 'live' | 'space_invite' | 'group_invite' | 'profile' | 'story' | 'message'`
   - Trackable targets (`post`, `reel`, `comment`) invoke `POST /share` on share/copy/external share to record deduplicated share metrics and fetch the canonical URL.
2. **In-App Destinations (Primary)**:
   - **Send to Chats**: Direct Messages & Group Chats (`GET /conversations`, `POST /conversations/:id/messages`). Supports optional accompanying note and quick per-row send.
   - **Send to Servers**: Joined Spaces & their `text` / `announcement` channels (`GET /spaces`, `GET /spaces/:id` -> channel `conversationId`).
3. **Secondary Actions (Inside Popup)**:
   - **Copy Link**: Copies the normalized canonical HTTPS URL (not raw invite codes or unlinked text).
   - **External Share**: Sends structured `{ title, message, url }` with canonical URL (plus WhatsApp / Telegram / Twitter intents on Web).

---

## 3. Public Origin Normalization & Chat Rich Cards

- **Local Origin Normalization (`normalizeShareUrl`)**: If `POST /share` or an invite endpoint returns a local dev origin (`http://localhost:3000`, `http://127.0.0.1:*`, or `http://10.0.2.2:*`), Mobile and Web clients rewrite the origin to the active gateway URL (`ServerConfig.gatewayUrl`) or browser `window.location.origin` (falling back to `https://nebron.com`).
- **Chat & Channel In-App Link Routing**: `MessageRichBody.tsx` (Mobile) and `MentionText` (Web) parse Nebron URLs matching `/reels/:id`, `/posts/:id`, `/join/:code`, `/spaces/join/:code`, `/u/:userId`, and `/live/:streamId?`:
  - Links navigate directly inside the app rather than opening an external browser tab.
  - Up to 2 unique Nebron links per message render compact interactive preview cards (`Nebron Reel`, `Nebron Post`, `Server Invite`, `Nebron Profile`, `Live Stream`).
