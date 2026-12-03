# Live Stream Chat (`POST /live/streams/:id/chat`, `GET /live/streams/:id/chat`)

Ephemeral live chat endpoints (MongoDB TTL `7` days) supporting plain text + `@mentions` and real-time WebSocket fanout via `core.live.chat`.

---

## Route Overview

- **Methods**: `POST`, `GET`
- **Path**: `/live/streams/:id/chat`
- **Authentication**: Bearer JWT required
- **Rate Limits**:
  - `POST`: `30` requests / minute per user per stream (`ratelimit:live_chat`)
  - `GET`: `120` requests / minute per user (`ratelimit:live_list`)
- **Service**: `core-api` (Port: `4002`)

---

## `POST /live/streams/:id/chat`

### Body
```json
{ "body": "Hello @host!" }
```
(`1-200` chars). Fails with `410 stream_ended` if stream is not `live`, `403 muted_in_stream` if the host has muted or blocked the viewer via `/relationships/:userId/mute` or `/block`, or `429 rate_limit_exceeded` beyond 30/min per user per stream. Inserts into `live_stream_messages` and emits `core.live.chat` on `nebron.events` (`chat-service` broadcasts `live.chat` to `ws:live:{streamId}`, suppressing blocked senders per socket).

### Moderation Behavior
- **Timed / Session Mutes**: Calling `POST /relationships/:userId/mute` (`messages: true`, optional `until`) blocks new chat messages from that viewer (`403 muted_in_stream`) and emits `live.moderation` (`action: "muted"`) to `ws:live:{streamId}` for immediate UI locking.
- **Stream Bans**: Calling `POST /relationships/:userId/block` blocks stream visibility, watch tokens, and chat, and emits `live.moderation` (`action: "banned"`).

---

## `GET /live/streams/:id/chat?before=&limit=50`

Returns `{ messages, hasMore }` paginated backwards via `before` (`_id` ObjectId or ISO timestamp), filtering out any messages authored by users blocked by the caller.
