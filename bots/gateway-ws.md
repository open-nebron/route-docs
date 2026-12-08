# Bot WebSocket Gateway, Sharding & Webhook Fallback

Real-time gateway connection and offline webhook fallback managed by `bot-gateway` (Port `4009`).

---

## 1. Gateway Discovery (`GET /gateway/info`)

- **Authentication**: None (Public)

### Response (`200 OK`)
```json
{
  "url": "/gateway",
  "shards": 1,
  "heartbeat_interval": 30000,
  "heartbeat_timeout": 45000,
  "opcodes": {
    "DISPATCH": 0,
    "HEARTBEAT": 1,
    "HELLO": 10,
    "HEARTBEAT_ACK": 11
  },
  "intents": {
    "GUILDS": 1,
    "GUILD_MEMBERS": 2,
    "GUILD_MESSAGES": 4,
    "MESSAGE_CONTENT": 8,
    "DIRECT_MESSAGES": 16,
    "GUILD_MESSAGE_REACTIONS": 32,
    "INTERACTIONS": 64
  }
}
```

---

## 2. WebSocket Endpoint (`GET /gateway?shard=0&total_shards=1`)

- **Protocol**: WebSocket (`ws://localhost:4009/gateway` or `wss://.../gateway`)
- **Authentication**: `Authorization: Bot <token>` header on upgrade (also supports `?token=` fallback if supplied)
- **Sharding**: Queries `shard` and `total_shards` partition Space events deterministically by FNV-1a hash of `spaceId`; DM/non-space events always route to shard `0`.
- **Rate Limit**: `120 events/min` WebSocket cap (`BOT_WS_EVENTS_PER_MINUTE`).

### Heartbeat Lifecycle
1. Server sends `HELLO` (`op: 10`) with `heartbeat_interval: 30000`.
2. Client sends `HEARTBEAT` (`op: 1`) -> Server responds `HEARTBEAT_ACK` (`op: 11`).
3. Server terminates connections with no heartbeat within **45 seconds** (`heartbeat_timeout: 45000`).

### Dispatch Events (`op: 0`, `{ op, t, s, d }`)
Filtered by `bot.flags` intents:
- `READY` (initial payload with bot info and installed spaces)
- `MESSAGE_CREATE`, `MESSAGE_UPDATE`, `MESSAGE_DELETE` (`GUILD_MESSAGES` / `DIRECT_MESSAGES`)
- `GUILD_MEMBER_ADD`, `GUILD_MEMBER_REMOVE` (`GUILD_MEMBERS`)
- `INTERACTION_CREATE` (`INTERACTIONS` — slash commands, button clicks, select menus, modal submits)

### E2E & `MESSAGE_CONTENT` Enforcement
- If the channel/DM is E2E encrypted (`encrypted: true`), bots **never** receive ciphertext:
  - `content`: `"[Encrypted]"`
  - `encrypted`: `true`
  - `metadataOnly`: `true`
  - `summary`: `"Encrypted message sent by User"`
- For non-encrypted channels, `content` is populated only when the bot has `MESSAGE_CONTENT` (`1 << 3 = 8`); otherwise `content` is `""`.

---

## 3. Offline Webhook Fallback

If a bot has no active WebSocket gateway connections and has configured a webhook URL (`PUT /bots/:id/webhook` or `PUT /gateway/webhook`), `bot-gateway` POSTs event envelopes directly to the registered webhook URL (signed with the optional webhook secret).
