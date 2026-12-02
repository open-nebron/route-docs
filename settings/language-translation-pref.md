# Language Settings & Auto-Translate Preference

Client and UI behavior for preferred language selection and ephemeral per-view message translation across DMs, groups, threads, and space channels.

---

## Preferred Language Persistence (`/settings/language`)

- **Profile field**: `language` (stored on `core-backend` user profile via `PUT /users/me`, exposed on self/internal `GET /users/:userId` reads, default `'en'`).
- Used by `chat-service` as the default `targetLang` when `POST /messages/:messageId/translate` is called without an explicit `?lang=` parameter.
- `chat-service` caches user preferred languages in Redis under `user_lang:{userId}` for `60` seconds.

---

## Auto-Translate Toggle (`nebron_auto_translate`)

- Exposed on `/settings/language` inside `LanguageSelector` (`data-testid="auto-translate-toggle"`): **"Auto-translate messages from other languages"** (defaults to **off** / `false`).
- Stored client-side in `localStorage` under `nebron_auto_translate` and broadcast across components in the same tab via `CustomEvent('nebron:auto-translate-change')`.

---

## Message Translation UI (`MessageRow`)

- **Manual trigger**: Hover action button (`data-testid="msg-translate-btn"`) or context menu item (`"Translate"` via right-click or 500ms touch long-press, `data-testid="msg-context-translate-item"`).
- **Automatic trigger**: When `"Auto-translate messages from other languages"` is enabled and the viewer's preferred language differs from the message's client-detected language, `MessageRow` automatically invokes `POST /api/chat/messages/:messageId/translate`. If the server detects the source base language already matches the viewer's preferred base language, the inline translation block is suppressed.
- **Display**: Ephemeral block (`data-testid="msg-translation-block"`) rendered below the original message with a top divider and small italic text:
  - Clickable `"Translated from {detectedLang}"` header button (`data-testid="msg-hide-translation-btn"`) to hide the translation.
  - Copy translation icon button (`data-testid="msg-copy-translation-btn"`).
