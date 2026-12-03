# Sender Key Distribution (`POST /GET /conversations/:id/sender-keys`)

Stores and fans out pairwise-encrypted Signal Sender Key distributions between group/Space channel members in `chat-service`.

---

## ScyllaDB Table (`group_sender_key_distributions`)

- Partition key: `(conversation_id, user_id)`
- Clustering keys: `(distribution_id, created_at)` (`CLUSTERING ORDER BY (created_at DESC)`)
- Stores `sender_key_id` and `recipient_envelopes` JSON mapping `recipientUserId -> { type, ciphertext, senderDeviceId }`.

---

## Publish Sender Key Distribution

- **Method**: `POST`
- **Path**: `/conversations/:id/sender-keys`
- **Authentication**: `Bearer <accessToken>` (RS256 JWT, audience `"chat"`, must be a group member or hold Space channel `send` permission)
- **Rate Limit**: 60 requests per minute

### Request Body
```json
{
  "distributionId": "3f9a1b2c-4d5e-6f70-8192-aabbccddeeff",
  "senderKeyId": "3f9a1b2c-4d5e-6f70-8192-aabbccddeeff",
  "envelopes": [
    {
      "recipientUserId": "11111111-2222-4333-8444-555555555555",
      "envelope": {
        "type": 3,
        "ciphertext": "<base64-signal-dm-ciphertext>",
        "senderDeviceId": "device-abc123"
      }
    }
  ]
}
```
- `envelopes` accepts `0..200` recipient entries.

### Server Side Effects
1. Upserts the distribution row in `group_sender_key_distributions`.
2. For `kind: "group"` conversations where `encryption_locked` is `false`, locks the conversation (`encryption_locked = true`) and broadcasts `conversation.encryption_locked` to `ws:conv:{id}`.
3. Emits a real-time WebSocket `sender_key_dist` event to `ws:user:{recipientUserId}` for every recipient in `envelopes`.

### 201 Created Response
```json
{
  "data": {
    "conversationId": "a0b1c2d3-1111-4222-8333-444455556666",
    "senderId": "99999999-8888-4777-8666-555544443333",
    "distributionId": "3f9a1b2c-4d5e-6f70-8192-aabbccddeeff",
    "senderKeyId": "3f9a1b2c-4d5e-6f70-8192-aabbccddeeff",
    "recipientCount": 1,
    "createdAt": "2026-12-03T12:00:00.000Z"
  }
}
```

---

## Fetch Sender Key Distributions

- **Method**: `GET`
- **Path**: `/conversations/:id/sender-keys`
- **Authentication**: `Bearer <accessToken>` (group member or Space channel `viewAndHistory` permission)
- **Rate Limit**: 120 requests per minute

### 200 OK Response
Returns all distribution records in the conversation that contain an envelope addressed to the authenticated caller:
```json
{
  "data": [
    {
      "conversationId": "a0b1c2d3-1111-4222-8333-444455556666",
      "senderId": "99999999-8888-4777-8666-555544443333",
      "distributionId": "3f9a1b2c-4d5e-6f70-8192-aabbccddeeff",
      "senderKeyId": "3f9a1b2c-4d5e-6f70-8192-aabbccddeeff",
      "envelope": {
        "type": 3,
        "ciphertext": "<base64-signal-dm-ciphertext>",
        "senderDeviceId": "device-abc123"
      },
      "createdAt": "2026-12-03T12:00:00.000Z"
    }
  ]
}
```
