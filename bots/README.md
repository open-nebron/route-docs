# Bot & App Platform (`bot-gateway` & `bot-dashboard`)

- **API & WebSocket Gateway (`bot-gateway`)**: Port `4009` | Base URL: `http://localhost:4009` | WebSocket: `ws://localhost:4009/gateway`
- **Developer Dashboard (`bot-dashboard`)**: Port `3001` | Base URL: `http://localhost:3001`
- **Bot SDK Package (`nebron-bot-sdk`)**: TypeScript client wrapper (`Client`, `EmbedBuilder`, `ActionRowBuilder`, `ButtonBuilder`, `SelectMenuBuilder`, `ModalBuilder`, component collectors)

## Core Rules

1. **Identity**: Bots carry `isBot: true` on profiles and messages.
2. **Permissions**: Every REST and Space route enforces BigInt bitfields via `@nebron/permissions`.
3. **E2E Privacy Rule (Absolute)**:
   - Bots **cannot** read E2E encrypted ciphertext.
   - When installed in an encrypted Space channel or DM, `MESSAGE_CREATE` / `MESSAGE_UPDATE` dispatches deliver metadata only (`content: "[Encrypted]"`, `encrypted: true`, `metadataOnly: true`, `summary: "Encrypted message sent by User"`).
   - Bots **cannot** send messages (`403`) to E2E-encrypted channels.
   - `GET /channels/:id/commands` returns `commands: []` when `encryptionLocked` is true.
   - Installing a bot into a Space returns `spaceEncryptionEnabled` so UI/dashboard can surface warnings.
4. **Rate Limits**:
   - **REST API**: `50 req/sec` token bucket per bot, emitting `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`, and `Retry-After` on `429`.
   - **WebSocket Gateway**: `120 events/min` cap per bot.

## Documentation

| Area | Doc |
|---|---|
| Bots CRUD, Token, Commands, Webhooks, Team, Analytics | [bots-crud.md](./bots-crud.md) |
| OAuth2 Install & Token Exchange (`GET /oauth2/authorize`, `POST /oauth2/token`) | [oauth2.md](./oauth2.md) |
| Bot REST API (`POST /channels/:id/messages`, etc.) | [rest-api.md](./rest-api.md) |
| WebSocket Gateway, Opcodes, Intents, Sharding & Webhook Fallback | [gateway-ws.md](./gateway-ws.md) |
| Interactions, Slash Commands, Modals & Ephemeral Replies | [interactions.md](./interactions.md) |
| Developer Dashboard & Web Chat/Install UI Integration | [client-ui.md](./client-ui.md) |
| Service Health (`GET /health`) | `bot-gateway:4009/health` (`mongo`, `redis`, `jwks`, `version`) |
