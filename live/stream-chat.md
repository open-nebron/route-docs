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
(`1-200` chars). Fails with `410 stream_ended` if stream is not `live`. Inserts into `live_stream_messages` and emits `core.live.chat` on `nebron.events` (`chat-service` broadcasts `live.chat` to `ws:live:{streamId}`, suppressing blocked senders per socket).

---

## `GET /live/streams/:id/chat?before=&limit=50`

Returns `{ messages, hasMore }` paginated backwards via `before` (`_id` ObjectId or ISO timestamp), filtering out any messages authored by users blocked by the caller.
