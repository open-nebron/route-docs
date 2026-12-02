# Live Streaming Architecture, WebSocket Protocol & OBS Setup Guide

Overview of Stage V6-6 infrastructure (`DECISION_LIVE_STREAMING_INFRA: livekit-ingress`), lifecycle caps, WebSocket fanout, internal webhooks, and OBS Studio broadcasting setup.

---

## Infrastructure Topology

1. **`livekit` + `livekit-ingress` (`infra/docker-compose.yml`)**:
   - `livekit` (`ws://livekit:7880`) runs with Redis RPC (`--redis-host redis:6379`) and delivers webhooks to `voice:4004/webhooks/livekit`.
   - `livekit-ingress` (`livekit/ingress:latest`, profile `voice`) connects to `ws://livekit:7880` and `redis:6379`, exposing:
     - RTMP ingest: port `1935` (`LIVEKIT_RTMP_PUBLIC_URL=rtmp://localhost:1935/live`)
     - WHIP ingest: container port `8080` mapped to host port `${LIVEKIT_WHIP_HOST_PORT:-8085}` (`LIVEKIT_WHIP_PUBLIC_URL=http://localhost:8085/w`)
2. **`voice-service` -> `core-backend` Webhook Bridge**:
   - Live streaming rooms use the `live_<streamId>` naming prefix.
   - `LiveKitWebhookService` forwards `room_finished`, `participant_joined`, `participant_left`, `ingress_started`, and `ingress_ended` events for `live_*` rooms to `core-backend` `POST /internal/live/webhook-room-event`.

---

## OBS Studio Setup Guide

1. Navigate to `/live/create` in Nebron Web and choose **Use OBS (RTMP)**.
2. Enter a title and category, then click **Generate OBS Key**.
3. Open **OBS Studio &rarr; Settings &rarr; Stream**:
   - **Service**: `Custom...`
   - **Server**: copy the `rtmpUrl` shown (e.g. `rtmp://localhost:1935/live`)
   - **Stream Key**: reveal and copy your secret `streamKey`
4. Click **Start Streaming** in OBS, then click **Go Live Now** on Nebron so followers receive `"X is live"` notifications and viewers can join `/live/<streamId>`.

---

## Viewer Counting, Limits & Reconnect Grace

- **Redis Viewer Tracking**: `chat-service` maintains `live:viewers:{streamId}` (Redis ZSET) on WS `live.subscribe`, `live.unsubscribe`, and multi-socket disconnect cleanup.
- **5-Second Batch Sync**: `core-backend/src/jobs/live-streams.ts` syncs `ZCARD` into `live_streams.viewerCount` / `peakViewerCount` and publishes `core.live.viewer_count` every 5s.
- **Max Viewers**: Enforced server-side at `DECISION_LIVE_STREAM_MAX_VIEWERS=10000` (`429 "Stream full"`).
- **Max Duration Cap**: Background job auto-ends streams exceeding `DECISION_LIVE_STREAM_MAX_DURATION_HOURS=8` with `endReason: "max_duration"`.
- **60-Second Host Reconnect Grace**: If a broadcaster's participant/ingress drops temporarily, `live:host_grace:{streamId}` records the timestamp; if the host rejoins within 60s, the stream continues uninterrupted. Otherwise the cleanup job ends the stream with `endReason: "livekit_closed"`.

---

## WebSocket Frames (`chat-service /ws`)

- Client &rarr; Server:
  - `live.subscribe { streamId }` — validates access via `POST /internal/live/streams/:id/viewer-check`, subscribes to `ws:live:{streamId}`, adds user to `live:viewers:{streamId}`
  - `live.unsubscribe { streamId }`
  - `live.chat { streamId, body }` — proxies to `POST /internal/live/streams/:id/chat` (`30/min per user per stream`)
  - `live.heart { streamId, count }` — broadcasts bottom-right heart animation burst (client batches taps every 1s)
- Server &rarr; Client:
  - `live.started` (on `ws:user:{followerId}`)
  - `live.chat` (on `ws:live:{streamId}`, blocked senders filtered per viewer)
  - `live.viewer_count` (on `ws:live:{streamId}`)
  - `live.ended` (on `ws:live:{streamId}`)
  - `live.heart` (on `ws:live:{streamId}`)
