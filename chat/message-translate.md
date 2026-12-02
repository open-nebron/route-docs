# Translate Chat Message (`POST /messages/:messageId/translate`)

Translates an existing DM, group, thread, or space channel message into the requested language (or the viewer's preferred `profile.language`), enforcing conversation membership / space channel permissions, block relationships, and 30-day Redis caching.

---

## Route Overview

- **Method**: `POST`
- **Path**: `/messages/:messageId/translate`
- **Web Proxy Path**: `/api/chat/messages/:messageId/translate`
- **Authentication**: Bearer JWT required (`fastify.authenticate`)
- **Rate Limit**: `30` requests / minute per authenticated user
- **Service**: `chat-service` (Port: `4003`)

---

## Request

### Path Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `messageId` | UUID | Yes | Message ID across DM, group, thread, or space channel conversations |

### Query Parameters
| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `lang` | string | No | Viewer's `profile.language` (fallback `en`) | Target BCP-47 language tag (also accepted in JSON body `{ "lang": "..." }`) |

---

## Access Control & Behavior

1. Looks up the message by `messageId`; returns `404 message_not_found` if absent or soft-deleted.
2. Verifies caller access based on conversation kind:
   - **`direct` / `group` / non-channel `thread`**: caller must be in `memberIds` (else `403 not_a_member`).
   - **`channel` (or thread inside a channel)**: delegates to `checkChannelAccess(..., ChannelChecks.viewAndHistory)` via `spaces-service`.
3. Enforces block filtering (`isPeerBlocked` against `message.senderId`); blocked peers receive `404 message_not_found`.
4. Rejects empty/media-only messages with `400 invalid_payload` (`Message has no translatable text`).
5. Resolves target language from `?lang=` -> body `lang` -> cached/fetched `GET {CORE_URL}/users/{userId}` `language` field -> `en`.
6. Checks Redis cache `translation:{sha256(sourceText)}:{targetLang}` first (`fromCache: true` on hit).
7. On cache miss, calls `POST {CORE_URL}/internal/translate` with `x-internal-token`, writes result to Redis for `30 days` (`2592000`s), and returns `fromCache: false`. Translations are **not** persisted in ScyllaDB.

---

## Response (200 OK)

```json
{
  "translatedText": "Hello everyone!",
  "detectedLang": "es",
  "sourceLang": "es",
  "targetLang": "en",
  "fromCache": false
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `invalid_uuid` / `invalid_payload` | Invalid `messageId`, invalid BCP-47 `lang`, or empty message body |
| `401` | `unauthorized` | Missing or invalid JWT |
| `403` | `not_a_member` / `missing_permission` | Caller cannot access the DM, group, thread, or space channel |
| `404` | `message_not_found` | Message does not exist, is deleted, or sender is blocked |
| `429` | `rate_limit_exceeded` | User exceeded `30` translation requests per minute |
| `503` | `translation_not_configured` | Core translation provider key missing on cache miss |
