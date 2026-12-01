# Voice Channel Participant State & Leave (`GET /spaces/:id/channels/:chId/voice-state` & `POST .../voice/leave`)

Returns active voice participants in a space voice channel (cached for 5 seconds in Redis) and lets clients notify leaving to clear per-space moderation state cleanly.

---

## Get Voice State
- **Method**: `GET`
- **Path**: `/spaces/:id/channels/:chId/voice-state`
- **Authentication**: `Bearer <accessToken>` (`spaces` audience)
- **Permissions**: Active member with `VIEW_CHANNEL`; channel `kind` must equal `"voice"`.

### Response (`200 OK`)
```json
{
  "participants": [
    {
      "userId": "user-id",
      "username": "alice",
      "name": "Alice",
      "avatarUrl": "https://cdn.example.com/a.png",
      "verified": true,
      "muted": false,
      "deafened": false,
      "serverMuted": false,
      "serverDeafened": false,
      "video": true,
      "speaking": false,
      "joinedAt": "2026-12-01T15:00:00.000Z"
    }
  ],
  "count": 1,
  "videoLimit": 25
}
```

### Real-time Updates (`chat-service` WebSocket)
When participants join, leave, mute, publish video/screen share, speak, get moderated, or move to AFK, `voice-service` publishes `voice.spaces.participant_state_changed` to `nebron.events`. `chat-service` invalidates `space:voice_state:{spaceId}:{channelId}` and fans out `{ type: "space.voice_state", payload }` to `ws:space:{spaceId}` and `ws:signal:{userId}`.

---

## Leave Voice Channel
- **Method**: `POST`
- **Path**: `/spaces/:id/channels/:chId/voice/leave`
- **Authentication**: `Bearer <accessToken>`
- **Response**: `204 No Content`
- Calls `voice-service` `POST /internal/spaces/:spaceId/channels/:chId/leave` to remove the participant from Redis state and clear server mute/deafen moderation once the user leaves all voice channels in the space.
