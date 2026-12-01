# DM Restrictions for Private Accounts

Behavioral documentation for `DECISION_DM_RULE` (`existing-conversation-or-mutual-follow`).

---

## 1. Rule Summary

A user (`requester`) may start or use a 1:1 DM with `target` if **any** of the following hold:
1. `target` is public (`isPrivate: false`).
2. `target` follows `requester` (mutual or one-way from `target`'s side).
3. An existing 1:1 conversation between `requester` and `target` already exists in ScyllaDB.

Otherwise, `POST /conversations` returns `403 Forbidden`:
```json
{
  "error": {
    "code": "dm_not_allowed",
    "message": "This user only accepts messages from people they follow",
    "reason": "private_account_no_mutual_follow"
  }
}
```

---

## 2. Cross-Service Flow

1. `chat-service` computes the deterministic 1:1 `conversationId` (`getDirectConversationId`) and checks ScyllaDB.
2. If the conversation already exists -> returns it (`200`), regardless of `isPrivate` (existing conversations remain usable).
3. If the conversation is new:
   - Checks Redis key `chat-perm:{requesterId}:{targetId}`.
   - On cache miss, calls `GET {CORE_URL}/users/{targetId}/chat-permission?requesterId={requesterId}` with `x-internal-token`.
   - Caches the result for **5 minutes** (`300s`).
4. Group creation (`POST /conversations/group`) is unaffected.

---

## 3. Cache Invalidation

`chat-perm:*:{userId}` and `chat-perm:{userId}:*` keys are invalidated when:
- `core-backend` processes a `PATCH /me` `isPrivate` transition or follow/unfollow.
- `chat-service` consumes `core.user.privacy_changed` from Redis Streams (`nebron.events`).
