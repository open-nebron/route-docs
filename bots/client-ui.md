# Developer Dashboard & Platform UI Integration

UI surfaces consuming `bot-gateway`, `spaces-service`, and `chat-service`.

---

## 1. Bot Developer Dashboard (`bot-dashboard`, Port `3001`)

Base URL: `http://localhost:3001`

Next.js application for Nebron bot developers communicating with `bot-gateway` (`http://localhost:4009`) and Nebron JWT auth (`auth-service`):
- **My Bots & Create Bot**: List bots, configure name, description, avatar URL, and Gateway Intent flags (`GUILDS`, `GUILD_MEMBERS`, `GUILD_MESSAGES`, `MESSAGE_CONTENT`, `DIRECT_MESSAGES`, `GUILD_MESSAGE_REACTIONS`, `INTERACTIONS`).
- **Visual Slash Command Builder**: Build commands with up to 5 typed options (`string`, `integer`, `boolean`, `user`, `channel`) -> `PUT /bots/:id/commands`, `DELETE /bots/:id/commands/:name`.
- **Token Manager**: Regenerate Bot Token (`POST /bots/:id/token/regenerate`), display once.
- **Webhook Setup**: Configure fallback HTTP endpoint & secret (`PUT /bots/:id/webhook`).
- **Team Management**: Add/remove co-maintainers (`POST /bots/:id/team`, `DELETE /bots/:id/team/:memberId`).
- **Analytics**: View `messageCount`, `apiCalls`, live WS online status, and `wsUptimeSeconds` (`GET /bots/:id/analytics`).

---

## 2. Web & Mobile Platform UI

- **OAuth2 Install Page (`web-frontend`)**: `/bots/authorize/[clientId]`
  - Fetches bot profile (`GET /bots/:id`) and user Spaces (`GET /spaces`).
  - Maps requested BigInt permission bits via `@nebron/permissions` into human-readable labels.
  - Submits installation via `POST /bots/:id/install` and displays the E2E warning banner when `spaceEncryptionEnabled` is true (`"E2E Encryption is enabled here. Bots cannot read content."`).
- **Chat UI (`web-frontend` & `mobile-app`)**:
  - Renders `[BOT]` badge next to bot messages (`isBot: true`).
  - Renders rich embeds, action rows (Primary/Secondary/Danger/Link buttons), and select dropdowns via `MessageRichBody` / interactive message components.
  - Dispatches interactions to `POST /bot-gateway/interactions` (`POST /interactions`).
  - Listens on WebSocket for `bot.modal.open` to open modal text-input overlays (`modal_submit`) and ephemeral `message.new` frames (`ws:user:{userId}`).
  - Fetches `/` slash commands via `GET /channels/:id/commands` for autocomplete and option entry.
