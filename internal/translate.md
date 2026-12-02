# Internal: Message Translation

Internal translation endpoint on `core-api` backed by OpenAI (`gpt-4o-mini` by default) or DeepL (configured via `DECISION_TRANSLATION_PROVIDER`), with shared 30-day Redis translation caching.

---

## Route Overview

- **Method**: `POST`
- **Path**: `/internal/translate`
- **Authentication**: `x-internal-token` header (or `Authorization: Bearer <INTERNAL_TOKEN>`) matching `INTERNAL_TOKEN`
- **Rate Limit**: `600` requests / minute per internal caller (`ratelimit:internal_translate`)
- **Service**: `core-api` (Port: `4002`)

---

## Request Body

```json
{
  "text": "Hola @alice! 🎉",
  "targetLang": "en",
  "sourceLang": "es"
}
```

| Field | Type | Required | Constraints / Notes |
|---|---|---|---|
| `text` | string | Yes | `1` to `5000` characters |
| `targetLang` | string | Yes | Valid BCP-47 language tag (e.g. `en`, `es`, `pt-BR`) |
| `sourceLang` | string | No | Optional BCP-47 hint; auto-detected when omitted |

---

## Provider & Caching Behavior

- **Provider selection**: controlled by `DECISION_TRANSLATION_PROVIDER` (`openai` default, `deepl` alternative).
  - **OpenAI (`openai`)**: calls `OPENAI_TRANSLATION_MODEL` (`gpt-4o-mini`) with system prompt `"Translate to {targetLang}. Preserve formatting, emoji, and @mentions. Return only the translation."` and `temperature: 0`.
  - **DeepL (`deepl`)**: calls DeepL v2 `/v2/translate` (`api-free.deepl.com` for `:fx` keys, `api.deepl.com` otherwise).
- **Redis cache**: stored under `translation:{sha256(text)}:{targetLang}` (normalized BCP-47 tag) for `2592000` seconds (`30 days`). Repeated requests for the same `(text, targetLang)` pair return `fromCache: true` without invoking the external provider.

---

## Response (200 OK)

```json
{
  "translatedText": "Hello @alice! 🎉",
  "detectedLang": "es",
  "targetLang": "en",
  "fromCache": false
}
```

---

## Error Responses

| Status | Error Code | When It Fires |
|---|---|---|
| `400` | `validation_error` | `text` outside `1..5000` chars or invalid BCP-47 `targetLang` / `sourceLang` |
| `401` | `invalid_internal_token` | Missing or mismatched `INTERNAL_TOKEN` |
| `429` | `rate_limit_exceeded` | Caller exceeded `600` requests / minute |
| `502` | `translation_provider_error` | Upstream OpenAI/DeepL error or empty response |
| `503` | `translation_not_configured` | Required provider API key (`OPENAI_API_KEY` or `DEEPL_API_KEY`) missing on cache miss |
