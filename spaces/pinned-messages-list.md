# List Pinned Messages (`GET /conversations/:id/messages/pinned`)

Lists pinned messages in descending order of `pinnedAt` with cursor pagination and bidirectional block filtering.

- **Method**: `GET`
- **Path**: `/conversations/:id/messages/pinned?limit=30&before=<ISO>`
- **Service**: `chat-service` (`4003`)
- **Authentication**: `Bearer <accessToken>` (`chat` audience; `VIEW_CHANNEL` + `READ_HISTORY` required for channels)
- **Rate Limit**: `60/min`

## Response (`200 OK`)
```json
{
  "data": [
    {
      "id": "...",
      "conversationId": "...",
      "senderId": "...",
      "body": "Important announcement",
      "createdAt": "2026-12-01T15:00:00.000Z",
      "pinnedAt": "2026-12-01T15:05:00.000Z",
      "pinnedBy": "...",
      "mentions": []
    }
  ],
  "hasMore": false,
  "nextCursor": null
}
```
