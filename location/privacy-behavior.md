# Location Sharing Privacy, Precision & Lifecycle Behavior

Documents privacy guarantees, map provider behavior, and WebSocket event contracts introduced in Stage V6-5.

---

## Coordinate Precision (~100m Rounding)

- All coordinates persisted in `profile_locations` and `location_shares` — as well as coordinates broadcast via `nebron.events` / `ws:conv:{conversationId}` — are rounded server-side and client-side with `Math.round(val * 1000) / 1000` (3 decimal places, ~110m resolution).
- Exact GPS coordinates are never stored or returned to viewers.

---

## Map Provider Configuration

- **Decision**: `DECISION_MAP_PROVIDER: mapbox` in `DECISIONS.md`.
- **Reverse Geocoding**: If `MAPBOX_ACCESS_TOKEN` is configured, `POST /location/profile` optionally resolves missing `city` / `country` labels via Mapbox Geocoding v5.
- **Web Map Rendering**: Uses `mapbox-gl` when `NEXT_PUBLIC_MAPBOX_TOKEN` is present; falls back cleanly to an interactive grid/pin coordinate preview card if unset.

---

## Privacy & Scoped Access

1. **Profile Location (`profile_locations`)**:
   - Opt-in (`visible: true`); removed immediately on `DELETE /location/profile` (`visible: false`, city/country cleared).
   - Respects private-account locks (`403 private_account` to non-followers) and mutual block lists (`404 location_not_found`).
2. **Chat Shares (`location_shares`)**:
   - Strictly scoped to conversation members verified against `chat-service` (`isMember`). Non-members receive `403`.
   - Message bodies in ScyllaDB store only `{"shareId": "..."}` (`kind: "location_static"` or `"location_live"`), preventing stale or unrevoked coordinates from leaking in message history after expiry/stop.
   - Translation endpoint (`POST /messages/:messageId/translate`) rejects `location_static`, `location_live`, and `sticker` messages with `400`.

---

## Live Sharing Constraints & Auto-Expiry

- Supported durations: `15`, `60`, or `480` minutes (`8h` max).
- Browser live updates stream every ~15s while the sender's tab remains open; if the tab is closed, the pin displays the last known rounded position until `liveUntil`.
- A background scheduler (`location-cleanup.ts`, every 5 minutes) marks expired live shares (`liveUntil < now`, `revoked: false`) as `revoked: true` and publishes `core.location.live_stopped`.
- `chat-service` `RedisStreamEventConsumer` intercepts `core.location.live_updated` and `core.location.live_stopped` on `nebron.events` and fans out `location.live_update` (and `location.live_stopped`) on `ws:conv:{conversationId}`.
