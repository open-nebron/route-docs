# List Active Space & Channel Mutes (`GET /spaces/:id/mutes`)

Returns the authenticated member's active space mute status and per-channel mute expiration timestamps (expired mutes are pruned automatically).

- **Method**: `GET`
- **Path**: `/spaces/:id/mutes`
- **Service**: `spaces-service` (`4005`)
- **Authentication**: `Bearer <accessToken>` (audience `spaces`, active member required)

## Response (`200 OK`)
```json
{
  "spaceMutedUntil": "2026-12-02T15:00:00.000Z",
  "spaceMuted": true,
  "channelMutes": [
    {
      "channelId": "674...",
      "mutedUntil": null
    }
  ]
}
```
`mutedUntil: null` inside `channelMutes` or when `spaceMuted: true` indicates the mute is permanent (`"forever"`).
