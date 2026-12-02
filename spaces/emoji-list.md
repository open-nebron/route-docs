# List Space Custom Emojis (`GET /spaces/:id/emojis` & `GET /internal/spaces/:id/emojis`)

Returns custom emojis configured for a space so composers and message renderers resolve `:emoji_name:` tokens.

---

## Member Endpoint (`spaces-service`)
- **Method**: `GET`
- **Path**: `/spaces/:id/emojis`
- **Authentication**: `Bearer <accessToken>` (`spaces` audience, active member required)

### Response (`200 OK`)
```json
{
  "emojis": [
    {
      "id": "674d1e000000000000000001",
      "spaceId": "...",
      "name": "party_cat",
      "imageKey": "spaces/.../emojis/....png",
      "imageUrl": "http://localhost:9000/nebron-media/spaces/.../emojis/....png",
      "uploadedBy": "owner-id",
      "createdAt": "2026-12-02T05:25:00.000Z"
    }
  ]
}
```

## Internal Lookup (`GET /internal/spaces/:id/emojis`)
- Authenticated by `X-Internal-Token: <INTERNAL_TOKEN>`; called by `chat-service` (cached 60s in Redis) to populate `resolvedEmojis` for `:name:` tokens in channel messages.
