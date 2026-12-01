# Internal Space Voice Participants, Moderation & Leave (`voice-service`)

Internal endpoints in `voice-service` (Port `4004`) managing Space voice channel participant state, server mute/deafen, and leave cleanup.

All endpoints below require `X-Internal-Token: <INTERNAL_TOKEN>` (or `Authorization: Bearer <INTERNAL_TOKEN>`).

---

## List Voice Participants
- **Method**: `GET`
- **Path**: `/internal/spaces/:spaceId/channels/:chId/voice-participants`
- Reconciles Redis `space:voice:participants:{spaceId}:{chId}` against LiveKit `listParticipants` and enriches entries with user profile (`username`, `name`, `avatarUrl`, `verified`).

### Response (`200 OK`)
```json
{
  "participants": [
    {
      "userId": "user-id",
      "muted": false,
      "deafened": false,
      "serverMuted": false,
      "serverDeafened": false,
      "video": false,
      "speaking": false,
      "joinedAt": "2026-12-01T15:00:00.000Z",
      "username": "alice",
      "name": "Alice",
      "avatarUrl": null,
      "verified": true
    }
  ],
  "count": 1
}
```

---

## Moderate Participant
- **Method**: `POST`
- **Path**: `/internal/spaces/:spaceId/channels/:chId/participants/:userId/moderate`
- **Body**: `{ "serverMuted"?: boolean, "serverDeafened"?: boolean }`
- Persists per-space moderation flags in Redis (`space:voice:mod:{spaceId}:{userId}`), revokes LiveKit publish permission / mutes active mic tracks when `serverMuted: true`, updates participant state, and emits `voice.spaces.participant_state_changed`.

---

## Leave Space Channel
- **Method**: `POST`
- **Path**: `/internal/spaces/:spaceId/channels/:chId/leave`
- **Body**: `{ "userId": string }`
- Removes participant from channel hash, clears per-space moderation flags if active in no other channels of that space, and publishes `voice.spaces.participant_state_changed` (`action: "left"`). Returns `204 No Content`.
