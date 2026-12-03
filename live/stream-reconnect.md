# Live Stream Reconnect & Unexpected End Behavior

Describes how Nebron handles temporary broadcaster disconnects versus unexpected room termination across `voice-service`, `core-backend`, and the host dashboard UI.

---

## Reconnect Grace Window (`60s`)

1. When a broadcaster drops (`participant_left` or `ingress_ended` webhook forwarded from `voice-service` to `POST /internal/live/webhook-room-event`), `core-backend` writes a Redis grace key `live:host_grace:<streamId>` with the disconnect timestamp.
2. The stream remains in `status: "live"` for up to **60 seconds** so a brief network blip or encoder reconnect does not abruptly end the broadcast.
3. If the broadcaster rejoins (`participant_joined` or `ingress_started`) within 60 seconds, `live:host_grace:<streamId>` is cleared and the stream continues uninterrupted.

---

## Unexpected Termination (`livekit_closed`)

- If the grace period expires (`>60s` elapsed) when `enforceLiveStreamLimits` runs, or if LiveKit emits `room_finished`, `core-backend` calls `endStream(null, streamId, 'livekit_closed', true)`.
- Connected clients and the host receive WebSocket event `live.ended` with `endReason: "livekit_closed"`, and polling `GET /live/streams/:id` reflects `status: "ended"` and `endReason: "livekit_closed"`.
- In the Host Dashboard UI, `livekit_closed` opens the Reconnect dialog (`"Your stream ended unexpectedly — reconnect?"`) with a **Restart stream** action that provisions a fresh stream using the same `title`, `category`, `audience`, and `ingestType`.
