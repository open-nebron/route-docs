# Web Frontend Recommendation Integration Reference

Architecture reference for how `web-frontend` consumes `recommendation-service` (`port 4006`) and degrades gracefully when `recommendation-service` is unavailable.

---

## 1. Proxy Routing (`next.config.mjs` & Server Route Handler)

- **User-facing endpoints**: Next.js rewrites `/api/recommendation/:path*` → `http://localhost:4006/:path*`. Requests carry the user's RS256 Bearer JWT.
- **Admin endpoints (`/admin/recommendations/*`)**: Browser UI calls Next.js Route Handler `/api/admin/recommendations/[...path]` with user Bearer JWT. The server-side route verifies `isAdmin === true` via `GET ${CORE_URL}/me`, then attaches `x-internal-token: INTERNAL_TOKEN` when calling `recommendation-service`. `INTERNAL_TOKEN` is never exposed to browser JS.

---

## 2. React Query Hooks (`hooks/use-recommendations.ts`)

All recommendation hooks configure `staleTime: 5 * 60 * 1000` (5 minutes) matching `CACHE_TTL_SECONDS=300`:
- **`useRecommendedFeed(limit)`**: Queries `GET /recommendations/feed`. On `503` or network failure, automatically falls back to `GET /api/core/feed`, emits toast `"Personalized feed temporarily unavailable, showing recent content"` once per outage, and sets `isFallback: true`.
- **`useRecommendedUsers(limit)`**: Queries `GET /recommendations/users`. Falls back to `GET /api/core/users/me/suggestions` on failure.
- **`useSimilarContent(contentType, contentId, limit)`**: Queries `GET /recommendations/similar-content`. Returns `[]` on error so `<MoreLikeThis />` hides cleanly.

---

## 3. UI Touchpoints

- **Home Feed (`app/(app)/page.tsx`)**: Default `"For you"` tab (`useRecommendedFeed`), `"Following"` (`GET /feed`), `"Following tags"` (`GET /feed?includeFollowedTags=true`). Displays dismissible cold-start banner (`localStorage`) when `isColdStart: true`, reason pills (`"Because you liked similar content"`, `"Trending now"`), and suggested creators in empty state / right-rail `SuggestedUsersWidget`.
- **Explore (`app/(app)/explore/page.tsx`)**: `"People"` tab uses `GET /recommendations/users` with reason/mutual follower labels and falls back to `GET /explore/suggestions`.
- **Detail Pages (`app/(app)/posts/[id]/page.tsx`, `app/(app)/reels/[id]/page.tsx`)**: Renders `<MoreLikeThis />` horizontal strip below comments/player (hidden if empty).
- **Admin UI (`app/(admin)/admin/recommendations/*`)**: `/admin/recommendations/config`, `/admin/recommendations/stats`, and `/admin/recommendations/test`.
