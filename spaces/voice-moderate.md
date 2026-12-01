# Voice Participant Server Moderation (`POST /spaces/:id/channels/:chId/voice/participants/:userId/moderate`)

Server-mutes or server-deafens a participant in a space voice channel. Moderation state persists across channel switches within the same space and clears when the user leaves voice completely.

---

## Route Overview
- **Method**: `POST`
- **Path**: `/spaces/:id/channels/:chId/voice/participants/:userId/moderate`
- **Authentication**: `Bearer <accessToken>` (`spaces` audience)
- **Permissions**:
  - `serverMuted`: requires space owner or `MUTE_MEMBERS`
  - `serverDeafened`: requires space owner, `DEAFEN_MEMBERS`, or `MUTE_MEMBERS`
  - Channel `kind` must equal `"voice"`.

---

## Request Body
```json
{
  "serverMuted": true,
  "serverDeafened": false
}
```
At least one of `serverMuted` or `serverDeafened` must be provided.

---

## Response (`200 OK`)
```json
{
  "ok": true,
  "serverMuted": true,
  "serverDeafened": false
}
```

### Side Effects
- Proxies to `voice-service` `POST /internal/spaces/:spaceId/channels/:chId/participants/:userId/moderate`, which updates Redis `space:voice:mod:{spaceId}:{userId}`, updates LiveKit participant permissions/published tracks, and emits `voice.spaces.participant_state_changed`.
- Invalidates Redis cache key `space:voice_state:{spaceId}:{chId}`.
