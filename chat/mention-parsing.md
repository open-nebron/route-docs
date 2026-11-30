# DM Mention Parsing & Cross-Service Flow

Documentation for how `@username` mentions in chat messages are parsed, resolved, stored, and fanned out.

---

## 1. Regex & Token Extraction

- Pattern: `/(?<![a-z0-9_])@([a-z0-9_]{3,20})(?![a-z0-9_-])/gi`
- Tokens are normalized to lowercase and deduplicated per message.
- Ignored tokens:
  - Shorter than 3 characters (`@ab`, `@`)
  - Longer than 20 characters
  - Hyphenated tokens (e.g. `@some-very-long-username-here`)
  - All-numeric tokens (e.g. `@123`)
- Stored message `body` is **not** modified; `@username` text remains as-is in ScyllaDB.

---

## 2. Cross-Service Resolution & Caching

1. `chat-service` (`src/lib/mention-parser.ts`) checks Redis key `mention_cache:{lowercase_username}` for each extracted token.
2. Cache misses are batched (up to 50 usernames per call) to `core-backend`:
   - `POST /users/resolve-usernames` with header `x-internal-token: <INTERNAL_TOKEN>`
3. Resolved `userId`s are cached in Redis under `mention_cache:{lowercase_username}` with a **5-minute TTL** (`300s`).
4. Unknown usernames (`null` from `core-backend`) are silently skipped and not stored in `mentions`.

---

## 3. Storage (ScyllaDB)

- `messages.mentions` (`list<uuid>`): stores the deduplicated resolved `userId`s on the message row. Existing rows without the column return `[]`.
- `mentions_by_user`: parallel lookup table (`PRIMARY KEY ((mentioned_user_id), message_id) WITH CLUSTERING ORDER BY (message_id DESC)`) written at message creation and cleaned up on soft-delete (`DELETE /conversations/:id/messages/:messageId`).

---

## 4. Event Fanout & Known Limitations

- For each mentioned user (excluding the sender, non-members, and blocked pairs), `chat-service` publishes:
  - Redis Streams (`nebron.events`): `chat.message.mentioned`
  - Per-user WebSocket channel (`ws:user:{mentionedUserId}`): `chat.message.mentioned`
- **Known limitation**: Resolution caches for 5 minutes; if a user changes their username, mentions may briefly resolve to the old cache entry within that 5-minute window.
- **Known limitation**: Mentions do not trigger external push/email notifications (notifications-service is deferred); users see them via real-time WS toast/badge and `/chat/mentions`.
