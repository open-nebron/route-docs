# Real-Time Personalization & 5-Minute Affinity Refresh

## Overview
Recommendation v2 reduces B3's 6-hour affinity refresh latency to **5 minutes** via Redis streaming state, adds a **30-minute rolling session interest layer**, and invalidates both feed and user-suggestion caches on every interaction. B3's 6-hour batch job (`update-user-affinity.ts`) remains active as a fallback safety net.

## Streaming Affinity Layer (`src/modules/affinity/streaming.ts`)
On every interaction event (`like`, `save`, `share`, `comment`, `view_long`, and reversals):
- Updates Redis hash `aff:stream:{userId}` (7-day TTL):
  - `affinity:author:{authorId}` weighted delta
  - `affinity:hashtag:{hashtag}` weighted delta
  - `affinity:type:{post|reel}` weighted delta
- Sets active window flag `affinity:window:{userId}` (`EX 604800`).
- Pushes `{ weight, dim, embedding }` into bounded Redis list `aff:embeddings:{userId}` (`LPUSH` + `LTRIM 0 199`).
- Invalidates Redis caches: `feed:{userId}:*`, `users:{userId}*`, and `similar:{type}:{id}:*`.

## 5-Minute Flush Job (`src/jobs/affinity-flush.ts`)
- Scans `affinity:window:*` every 5 minutes (also triggerable via `POST /admin/jobs/run` with `{ "job": "affinity_flush" }`).
- Computes `topContentTypes`, `topHashtags`, `topAuthors`, and weighted average `embedding` from Redis buffers and upserts into `user_content_affinity` (same MongoDB schema as B3).

## Session-Based Interest (30-Minute Window)
On `view_long`, `like`, `comment`, and `save` events:
- Updates `session:aff:{userId}` (`session:author:{authorId}`, `session:hashtag:{hashtag}`) and refreshes `session:active:{userId}` (`EX 1800`).
- During feed scoring, if `session:active:{userId}` exists:
  ```
  finalAffinity = 0.75 * longTermAffinity + 0.25 * sessionAffinity
  ```
- Automatically expires after 30 minutes of inactivity while long-term affinity persists.
