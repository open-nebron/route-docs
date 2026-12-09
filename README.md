# route-docs

API route documentation and endpoint specifications for the Nebron polyrepo ecosystem.

---

## Microservices Directory

### Authentication Service (`auth-service`)
Port: `4001` | Base URL: `http://localhost:4001`

| Route | Method | Title | Description | Documentation |
|---|---|---|---|---|
| `/auth/register` | `POST` | [Register User](./auth/register.md) | Create user account with email & password | [register.md](./auth/register.md) |
| `/auth/login` | `POST` | [User Login](./auth/login.md) | Authenticate user & issue RS256 access + refresh tokens | [login.md](./auth/login.md) |
| `/auth/login/cookie` | `POST` | [User Login (Cookie)](./auth/login-cookie.md) | Authenticate web client & set HttpOnly refresh token cookie | [login-cookie.md](./auth/login-cookie.md) |
| `/auth/refresh` | `POST` | [Refresh Access Token](./auth/refresh.md) | Rotate refresh token with reuse detection (body-based) | [refresh.md](./auth/refresh.md) |
| `/auth/refresh/cookie` | `POST` | [Refresh Access Token (Cookie)](./auth/refresh-cookie.md) | Rotate HttpOnly cookie refresh token with reuse detection | [refresh-cookie.md](./auth/refresh-cookie.md) |
| `/auth/logout` | `POST` | [User Logout](./auth/logout.md) | Invalidate refresh token session (body-based) | [logout.md](./auth/logout.md) |
| `/auth/logout/cookie` | `POST` | [User Logout (Cookie)](./auth/logout-cookie.md) | Invalidate session and clear HttpOnly cookie | [logout-cookie.md](./auth/logout-cookie.md) |
| `/auth/me` | `GET` | [Current User Identity](./auth/me.md) | Verify Bearer access token and retrieve claims | [me.md](./auth/me.md) |
| `/.well-known/jwks.json` | `GET` | [JSON Web Key Set](./auth/jwks.md) | Public RSA keys for token verifiers | [jwks.md](./auth/jwks.md) |
| `/health` | `GET` | [Health Check](./auth/health.md) | MongoDB & Redis connectivity probe | [health.md](./auth/health.md) |
| `/docs` | `GET` | [Swagger UI](./auth/docs.md) | Interactive OpenAPI 3.1 documentation | [docs.md](./auth/docs.md) |

---

### Core API Service (`core-api`)
Port: `4002` | Base URL: `http://localhost:4002`

| Route | Method | Title | Description | Documentation |
|---|---|---|---|---|
| `/meta` | `GET` | [Platform Metadata](./profile/meta.md) | Public metadata: supported languages, themes, limits | [meta.md](./profile/meta.md) |
| `/username/check` | `GET` | [Check Username Availability](./profile/check-username.md) | Public check for username availability (20/min per IP) | [check-username.md](./profile/check-username.md) |
| `/me` | `GET` | [Get Current Profile](./profile/get-profile.md) | Retrieve authenticated user profile with computed media URLs | [get-profile.md](./profile/get-profile.md) |
| `/me` | `PATCH` | [Update Profile & Preferences](./profile/update-profile.md) | Update profile fields (`name`, `dateOfBirth`, `about`, `bio`, `language`, `theme`) | [update-profile.md](./profile/update-profile.md) |
| `/me/username` | `PATCH` | [Claim Username](./profile/claim-username.md) | Claim or update username for authenticated user | [claim-username.md](./profile/claim-username.md) |
| `/me/avatar/upload-url` | `POST` | [Avatar Upload Slot](./profile/media-upload-url.md) | Request presigned POST slot for direct avatar upload ($\le 5$ MB) | [media-upload-url.md](./profile/media-upload-url.md) |
| `/me/avatar/confirm` | `POST` | [Confirm Avatar Upload](./profile/media-confirm.md) | Verify upload in R2, save avatarKey, delete previous avatar | [media-confirm.md](./profile/media-confirm.md) |
| `/me/avatar` | `DELETE` | [Remove Avatar](./profile/media-delete.md) | Clear avatarKey and async delete file from storage | [media-delete.md](./profile/media-delete.md) |
| `/me/banner/upload-url` | `POST` | [Banner Upload Slot](./profile/media-upload-url.md) | Request presigned POST slot for direct banner upload ($\le 10$ MB) | [media-upload-url.md](./profile/media-upload-url.md) |
| `/me/banner/confirm` | `POST` | [Confirm Banner Upload](./profile/media-confirm.md) | Verify upload in R2, save bannerKey, delete previous banner | [media-confirm.md](./profile/media-confirm.md) |
| `/me/banner` | `DELETE` | [Remove Banner](./profile/media-delete.md) | Clear bannerKey and async delete file from storage | [media-delete.md](./profile/media-delete.md) |
| `/relationships/:userId/block` | `POST` | [Block User](./relationships/block-user.md) | Block a user and emit event (30/min per user) | [block-user.md](./relationships/block-user.md) |
| `/relationships/:userId/block` | `DELETE` | [Unblock User](./relationships/unblock-user.md) | Unblock a user and emit event (30/min per user) | [unblock-user.md](./relationships/unblock-user.md) |
| `/relationships/:userId/mute` | `POST` | [Mute User](./relationships/mute-user.md) | Mute calls and/or messages from a user (30/min per user) | [mute-user.md](./relationships/mute-user.md) |
| `/relationships/:userId/mute` | `DELETE` | [Unmute User](./relationships/unmute-user.md) | Clear all mute restrictions from a user (30/min per user) | [unmute-user.md](./relationships/unmute-user.md) |
| `/relationships/:userId` | `GET` | [Get Relationship](./relationships/get-relationship.md) | Get block and mute status with a user (300/min per user) | [get-relationship.md](./relationships/get-relationship.md) |
| `/relationships/check` | `GET` | [Batch Check Relationships](./relationships/check-relationships.md) | Internal batch check with token and cache header (600/min) | [check-relationships.md](./relationships/check-relationships.md) |
| `/health` | `GET` | [Health Check](./profile/health.md) | MongoDB, Redis, and JWKS cache readiness probe | [health.md](./profile/health.md) |
| `/internal/health` | `GET` | [Internal Health](./profile/internal-health.md) | JWKS cache age and debugging telemetry | [internal-health.md](./profile/internal-health.md) |
| `/docs` | `GET` | [Swagger UI](./profile/docs.md) | Interactive OpenAPI 3.1 documentation | [docs.md](./profile/docs.md) |

#### Social, Comments, Saves, Hashtags & Explore (`core-api` — `social/`)

| Route | Method | Title | Description | Documentation |
|---|---|---|---|---|
| `/posts/:id/comments` | `POST` | [Create Comment](./social/comment-create.md) | Create top-level comment or threaded reply (`parentCommentId`) | [comment-create.md](./social/comment-create.md) |
| `/comments/:id` | `PATCH` | [Edit Comment](./social/comment-edit.md) | Edit comment body (author only) | [comment-edit.md](./social/comment-edit.md) |
| `/comments/:id` | `DELETE` | [Delete Comment](./social/comment-delete.md) | Delete comment or mask into placeholder if replies exist | [comment-delete.md](./social/comment-delete.md) |
| `/comments/:id/like` | `POST` | [Like Comment](./social/comment-like.md) | Like a comment (idempotent) | [comment-like.md](./social/comment-like.md) |
| `/comments/:id/like` | `DELETE` | [Unlike Comment](./social/comment-unlike.md) | Unlike a comment (idempotent) | [comment-unlike.md](./social/comment-unlike.md) |
| `/comments/:id/replies` | `GET` | [List Comment Replies](./social/comment-replies-list.md) | Paginated replies with batch-loaded emoji reactions | [comment-replies-list.md](./social/comment-replies-list.md) |
| `/posts/:id/comments/:commentId/pin` | `POST` | [Pin Comment](./social/comment-pin.md) | Pin comment to post (author only, max 3) | [comment-pin.md](./social/comment-pin.md) |
| `/posts/:id/comments/:commentId/pin` | `DELETE` | [Unpin Comment](./social/comment-unpin.md) | Unpin comment from post | [comment-unpin.md](./social/comment-unpin.md) |
| `/comments/:id/reactions/:emoji` | `PUT` | [Add Comment Reaction](./social/comment-reactions-put.md) | Add emoji reaction to comment (60/min) | [comment-reactions-put.md](./social/comment-reactions-put.md) |
| `/comments/:id/reactions/:emoji` | `DELETE` | [Remove Comment Reaction](./social/comment-reactions-delete.md) | Remove caller's emoji reaction (60/min) | [comment-reactions-delete.md](./social/comment-reactions-delete.md) |
| `/comments/:id/reactions` | `GET` | [Get Comment Reactions](./social/comment-reactions-get.md) | Aggregated reaction summary (120/min) | [comment-reactions-get.md](./social/comment-reactions-get.md) |
| `/posts/:id/save` | `POST` | [Save Post](./social/post-save.md) | Bookmark a post (idempotent) | [post-save.md](./social/post-save.md) |
| `/posts/:id/save` | `DELETE` | [Unsave Post](./social/post-unsave.md) | Remove post bookmark | [post-unsave.md](./social/post-unsave.md) |
| `/reels/:id` | `GET` | [Get Single Reel](./social/reel-get-by-id.md) | Fetch single enriched reel enforcing block & private-account checks | [reel-get-by-id.md](./social/reel-get-by-id.md) |
| `/reels/:id/save` | `POST` | [Save Reel](./social/reel-save.md) | Bookmark a reel (idempotent) | [reel-save.md](./social/reel-save.md) |
| `/reels/:id/save` | `DELETE` | [Unsave Reel](./social/reel-unsave.md) | Remove reel bookmark | [reel-unsave.md](./social/reel-unsave.md) |
| `/comments/:id/save` | `POST` | [Save Comment](./social/comment-save.md) | Bookmark a comment (idempotent) | [comment-save.md](./social/comment-save.md) |
| `/comments/:id/save` | `DELETE` | [Unsave Comment](./social/comment-unsave.md) | Remove comment bookmark | [comment-unsave.md](./social/comment-unsave.md) |
| `/users/me/saved/posts` | `GET` | [List Saved Posts](./social/saved-posts-list.md) | Paginated saved posts sorted by `savedAt` DESC | [saved-posts-list.md](./social/saved-posts-list.md) |
| `/users/me/saved/reels` | `GET` | [List Saved Reels](./social/saved-reels-list.md) | Paginated saved reels sorted by `savedAt` DESC | [saved-reels-list.md](./social/saved-reels-list.md) |
| `/users/me/saved/comments` | `GET` | [List Saved Comments](./social/saved-comments-list.md) | Paginated saved comments sorted by `savedAt` DESC | [saved-comments-list.md](./social/saved-comments-list.md) |
| `/share` | `POST` | [Share Content](./social/content-share.md) | Record share (24h dedup) and return canonical URL | [content-share.md](./social/content-share.md) |
| `/hashtags/:tag/posts` | `GET` | [List Posts by Hashtag](./social/hashtag-posts.md) | Posts matching hashtag sorted DESC | [hashtag-posts.md](./social/hashtag-posts.md) |
| `/hashtags/trending` | `GET` | [Get Trending Hashtags](./social/hashtag-trending.md) | Top hashtags over last 7 days | [hashtag-trending.md](./social/hashtag-trending.md) |
| `/users/:userId/follow` | `POST` | [Follow User](./social/follow-user.md) | Follow user (or create follow request if target is private) | [follow-user.md](./social/follow-user.md) |
| `/users/:userId/follow-status` | `GET` | [Get Follow Status](./social/follow-status.md) | Get follow and pending-request status between viewer and target | [follow-status.md](./social/follow-status.md) |
| `/users/me/follow-requests` | `GET` | [Incoming Follow Requests](./social/follow-requests-incoming.md) | List pending incoming follow requests | [follow-requests-incoming.md](./social/follow-requests-incoming.md) |
| `/users/me/follow-requests/sent` | `GET` | [Sent Follow Requests](./social/follow-requests-sent.md) | List pending outgoing follow requests | [follow-requests-sent.md](./social/follow-requests-sent.md) |
| `/users/me/follow-requests/:id/approve` | `POST` | [Approve Follow Request](./social/follow-request-approve.md) | Approve incoming follow request and create follow | [follow-request-approve.md](./social/follow-request-approve.md) |
| `/users/me/follow-requests/:id/cancel` | `POST` | [Cancel Follow Request](./social/follow-request-cancel.md) | Silently deny/cancel incoming follow request | [follow-request-cancel.md](./social/follow-request-cancel.md) |
| `/users/me/follow-requests/:id` | `DELETE` | [Withdraw Follow Request](./social/follow-request-withdraw.md) | Withdraw own pending outgoing follow request | [follow-request-withdraw.md](./social/follow-request-withdraw.md) |
| — | `Guide` | [Privacy Model](./social/privacy-model.md) | Canonical reference for private accounts, visibility rules, and `403 private_account` | [privacy-model.md](./social/privacy-model.md) |
| — | `Guide` | [Follow Button Flow](./social/follow-button-flow.md) | Frontend `FollowButton` state machine and WebSocket sync | [follow-button-flow.md](./social/follow-button-flow.md) |
| — | `Guide` | [Client Routes & Share Flow](./social/client-navigation-and-share.md) | Web/Mobile `/reels/[id]`, invite deep links, In-App Share popup & chat link cards | [client-navigation-and-share.md](./social/client-navigation-and-share.md) |
| `/explore/trending` | `GET` | [Explore Trending Content](./social/explore-trending.md) | Trending posts/reels ranked by engagement velocity | [explore-trending.md](./social/explore-trending.md) |
| `/users/:userId/stats` | `GET` | [Get User Public Stats](./social/user-stats-public.md) | Aggregate public user stats respecting privacy/blocks | [user-stats-public.md](./social/user-stats-public.md) |
| `/users/me/stats` | `GET` | [Get My Stats](./social/user-stats-me.md) | Aggregate public + private user stats | [user-stats-me.md](./social/user-stats-me.md) |
| `/explore/suggestions` | `GET` | [Explore Creator Suggestions](./social/explore-suggestions.md) | Friend-of-friend, interest, and popular creator suggestions | [explore-suggestions.md](./social/explore-suggestions.md) |
| `/search/social` | `GET` | [Search Social Content](./social/search-social.md) | Search public posts and reels via Meilisearch | [search-social.md](./social/search-social.md) |

#### Creator Analytics, Beacons, Exports & Scheduled Reports (`core-api` — `analytics/`)

| Route | Method | Title | Description | Documentation |
|---|---|---|---|---|
| `/analytics/impression` | `POST` | [Record Impression](./analytics/analytics-impression.md) | Record content impression (24h dedup, 300/min) | [analytics-impression.md](./analytics/analytics-impression.md) |
| `/analytics/view-start` | `POST` | [Start Watch View](./analytics/analytics-view-start.md) | Start reel/story watch session | [analytics-view-start.md](./analytics/analytics-view-start.md) |
| `/analytics/view-heartbeat` | `POST` | [Send View Heartbeat](./analytics/analytics-view-heartbeat.md) | Update `watchedSeconds` on active view session | [analytics-view-heartbeat.md](./analytics/analytics-view-heartbeat.md) |
| `/analytics/view-end` | `POST` | [End Watch View](./analytics/analytics-view-end.md) | Finalize watch session and completion state | [analytics-view-end.md](./analytics/analytics-view-end.md) |
| `/analytics/profile-visit` | `POST` | [Record Profile Visit](./analytics/analytics-profile-visit.md) | Record profile visit (6h dedup) | [analytics-profile-visit.md](./analytics/analytics-profile-visit.md) |
| `/analytics/me/overview` | `GET` | [Creator Overview](./analytics/analytics-overview.md) | Aggregated overview, daily activity, and deltas | [analytics-overview.md](./analytics/analytics-overview.md) |
| `/analytics/me/posts` | `GET` | [Creator Posts Analytics](./analytics/analytics-posts.md) | Per-post analytics sorted DESC | [analytics-posts.md](./analytics/analytics-posts.md) |
| `/analytics/me/reels` | `GET` | [Creator Reels Analytics](./analytics/analytics-reels.md) | Per-reel watch and completion metrics | [analytics-reels.md](./analytics/analytics-reels.md) |
| `/analytics/me/stories` | `GET` | [Creator Stories Analytics](./analytics/analytics-stories.md) | Per-story viewer, tap, exit, and reply metrics | [analytics-stories.md](./analytics/analytics-stories.md) |
| `/analytics/me/content/:contentType/:contentId` | `GET` | [Content Deep Dive](./analytics/analytics-content-detail.md) | Daily time series for an owned content item | [analytics-content-detail.md](./analytics/analytics-content-detail.md) |
| `/analytics/me/audience` | `GET` | [Creator Audience Analytics](./analytics/analytics-audience.md) | Follower growth, active hours, and heatmap | [analytics-audience.md](./analytics/analytics-audience.md) |
| `/analytics/me/content/:contentType/:contentId/depth` | `GET` | [Engagement Depth](./analytics/analytics-depth.md) | Granular breakdown, `discussionScore`, and top commenters | [analytics-depth.md](./analytics/analytics-depth.md) |
| `/analytics/me/content/:contentType/:contentId/curve` | `GET` | [Retention & Engagement Curve](./analytics/analytics-curve.md) | 10% retention curve or 7d hourly post curve | [analytics-curve.md](./analytics/analytics-curve.md) |
| `/analytics/me/content/:contentType/:contentId/traffic` | `GET` | [Traffic Attribution](./analytics/analytics-traffic.md) | Impressions and engagements by traffic source | [analytics-traffic.md](./analytics/analytics-traffic.md) |
| `/analytics/me/content/:contentType/:contentId/compare` | `GET` | [Cohort Comparison](./analytics/analytics-compare.md) | Compare against `previous_post`, `7d_ago`, or `30d_ago` | [analytics-compare.md](./analytics/analytics-compare.md) |
| `/analytics/me/content/:contentType/:contentId/speed` | `GET` | [Engagement Speed](./analytics/analytics-speed.md) | Time to first engagement and half-life rating | [analytics-speed.md](./analytics/analytics-speed.md) |
| `/analytics/me/content/:contentType/:contentId/decay` | `GET` | [Content Decay](./analytics/analytics-decay.md) | Engagement distribution across age buckets | [analytics-decay.md](./analytics/analytics-decay.md) |
| `/analytics/me/hashtags` | `GET` | [Hashtag Performance](./analytics/analytics-hashtags.md) | Hashtag engagement relative to creator baseline | [analytics-hashtags.md](./analytics/analytics-hashtags.md) |
| `/analytics/me/best-time` | `GET` | [Best Time to Post](./analytics/analytics-best-time.md) | Content-type-aware top posting hours | [analytics-best-time.md](./analytics/analytics-best-time.md) |
| `/analytics/me/audience/growth` | `GET` | [Audience Growth](./analytics/analytics-audience-growth.md) | Daily/weekly/monthly growth, churn, and retention | [analytics-audience-growth.md](./analytics/analytics-audience-growth.md) |
| `/analytics/me/audience/activity` | `GET` | [Audience Activity](./analytics/analytics-audience-activity.md) | Follower activity by hour, weekday, and peak window | [analytics-audience-activity.md](./analytics/analytics-audience-activity.md) |
| `/analytics/me/audience/sources` | `GET` | [Audience Sources](./analytics/analytics-audience-sources.md) | Follower growth attribution and daily source trend | [analytics-audience-sources.md](./analytics/analytics-audience-sources.md) |
| `/analytics/me/audience/sources` | `GET` | [Follower Sources](./analytics/analytics-follower-sources.md) | `follow_sources` attribution breakdown (`X-Follow-Source`) | [analytics-follower-sources.md](./analytics/analytics-follower-sources.md) |
| `/analytics/me/export/csv` | `GET` | [Export Creator CSV](./analytics/analytics-export-csv.md) | Download creator analytics CSV (5/day) | [analytics-export-csv.md](./analytics/analytics-export-csv.md) |
| `/analytics/me/export/pdf` | `GET` | [Export Creator PDF](./analytics/analytics-export-pdf.md) | Download creator analytics PDF report (3/day) | [analytics-export-pdf.md](./analytics/analytics-export-pdf.md) |
| `/admin/analytics/export/csv` | `GET` | [Admin Export CSV](./analytics/admin-export-csv.md) | Download platform analytics CSV (admin) | [admin-export-csv.md](./analytics/admin-export-csv.md) |
| `/admin/analytics/export/bulk` | `POST` | [Admin Bulk Export](./analytics/admin-export-bulk.md) | Bulk export `users`, `content`, or `moderation` CSV (2/day, admin) | [admin-export-bulk.md](./analytics/admin-export-bulk.md) |
| `/analytics/me/reports/schedules` | `GET` | [List Scheduled Reports](./analytics/reports-list.md) | List recurring analytics email schedules | [reports-list.md](./analytics/reports-list.md) |
| `/analytics/me/reports/schedules` | `POST` | [Create Scheduled Report](./analytics/reports-create.md) | Create weekly/monthly report schedule (max 3 active) | [reports-create.md](./analytics/reports-create.md) |
| `/analytics/me/reports/schedules/:id` | `PUT` | [Update Scheduled Report](./analytics/reports-update.md) | Update schedule cadence, time, email, or status | [reports-update.md](./analytics/reports-update.md) |
| `/analytics/me/reports/schedules/:id` | `DELETE` | [Delete Scheduled Report](./analytics/reports-delete.md) | Delete scheduled analytics report | [reports-delete.md](./analytics/reports-delete.md) |

#### Platform Admin Analytics (`core-api` — `admin/`)

| Route | Method | Title | Description | Documentation |
|---|---|---|---|---|
| `/admin/analytics/overview` | `GET` | [Admin Overview](./admin/admin-analytics-overview.md) | Platform-wide KPIs, timeline, and comparison deltas | [admin-analytics-overview.md](./admin/admin-analytics-overview.md) |
| `/admin/analytics/users` | `GET` | [Admin Users Analytics](./admin/admin-analytics-users.md) | DAU/WAU/MAU, retention, cohorts, and demographics | [admin-analytics-users.md](./admin/admin-analytics-users.md) |
| `/admin/analytics/content` | `GET` | [Admin Content Analytics](./admin/admin-analytics-content.md) | Posts, reels, stories, and top content leaderboard | [admin-analytics-content.md](./admin/admin-analytics-content.md) |
| `/admin/analytics/chat` | `GET` | [Admin Chat & Voice Analytics](./admin/admin-analytics-chat.md) | Messaging volume, groups, and call duration histograms | [admin-analytics-chat.md](./admin/admin-analytics-chat.md) |
| `/admin/analytics/moderation` | `GET` | [Admin Moderation Analytics](./admin/admin-analytics-moderation.md) | Reports, resolution SLA, actions, and top moderators | [admin-analytics-moderation.md](./admin/admin-analytics-moderation.md) |
| `/admin/analytics/features` | `GET` | [Admin Feature Adoption](./admin/admin-analytics-features.md) | Feature adoption rates and daily adoption series | [admin-analytics-features.md](./admin/admin-analytics-features.md) |
| `/admin/analytics/growth` | `GET` | [Admin Growth Analytics](./admin/admin-analytics-growth.md) | Signup sources, cohorts, viral coefficient, projections | [admin-analytics-growth.md](./admin/admin-analytics-growth.md) |
| `/admin/analytics/live` | `GET` | [Admin Live Analytics](./admin/admin-analytics-live.md) | Real-time online users, active calls, and 1m/5m/1h counters | [admin-analytics-live.md](./admin/admin-analytics-live.md) |
| `/verification/request` | `POST` | [Request Verification](./core/verification-request-create.md) | Submit account verification application | [verification-request-create.md](./core/verification-request-create.md) |
| `/verification/status` | `GET` | [Get Verification Status](./core/verification-status.md) | Check verified status, pending request, or rejection cooldown | [verification-status.md](./core/verification-status.md) |
| `/verification/request` | `DELETE` | [Cancel Verification](./core/verification-request-cancel.md) | Cancel own pending verification request | [verification-request-cancel.md](./core/verification-request-cancel.md) |
| `/users/resolve-usernames` | `POST` | [Resolve Usernames](./core/users-resolve-usernames.md) | Internal batch username-to-userId resolution (`INTERNAL_TOKEN`) | [users-resolve-usernames.md](./core/users-resolve-usernames.md) |
| `/users/:userId/chat-permission` | `GET` | [Check Chat Permission](./core/chat-permission.md) | Internal private-account DM permission check (`INTERNAL_TOKEN`) | [chat-permission.md](./core/chat-permission.md) |
| `/admin/verification-requests` | `GET` | [List Verification Requests](./admin/verification-requests-list.md) | List pending/reviewed verification requests (admin) | [verification-requests-list.md](./admin/verification-requests-list.md) |
| `/admin/verification-requests/:id` | `GET` | [Verification Request Detail](./admin/verification-request-detail.md) | Full request detail with requester profile & recent posts (admin) | [verification-request-detail.md](./admin/verification-request-detail.md) |
| `/admin/verification-requests/:id/approve` | `POST` | [Approve Verification](./admin/verification-request-approve.md) | Approve pending verification request and set `verified: true` (admin) | [verification-request-approve.md](./admin/verification-request-approve.md) |
| `/admin/verification-requests/:id/reject` | `POST` | [Reject Verification](./admin/verification-request-reject.md) | Reject pending request with reason and 30d cooldown (admin) | [verification-request-reject.md](./admin/verification-request-reject.md) |
| `/admin/users/:userId/verified` | `DELETE` | [Unverify User](./admin/user-unverify.md) | Remove verification badge from user profile (admin) | [user-unverify.md](./admin/user-unverify.md) |
| `/hashtags/:tag/follow` | `POST` | [Follow Hashtag](./social/hashtag-follow.md) | Follow a hashtag (cap 100, idempotent) | [hashtag-follow.md](./social/hashtag-follow.md) |
| `/hashtags/:tag/follow` | `DELETE` | [Unfollow Hashtag](./social/hashtag-unfollow.md) | Unfollow a hashtag (idempotent) | [hashtag-unfollow.md](./social/hashtag-unfollow.md) |
| `/hashtags/:tag` | `GET` | [Get Hashtag Summary](./social/hashtag-get.md) | Public hashtag counts, follow state, and banned status | [hashtag-get.md](./social/hashtag-get.md) |
| `/users/me/followed-hashtags` | `GET` | [List Followed Hashtags](./social/hashtag-followed-list.md) | List followed hashtags with banned status | [hashtag-followed-list.md](./social/hashtag-followed-list.md) |
| `/feed/followed-hashtags` | `GET` | [Followed Hashtags Feed](./social/feed-followed-tags.md) | Feed of posts from followed non-banned hashtags | [feed-followed-tags.md](./social/feed-followed-tags.md) |
| `/feed` | `GET` | [Get Personalized Feed](./social/feed-get.md) | Home feed with optional `includeFollowedTags` blending | [feed-get.md](./social/feed-get.md) |
| `/admin/hashtags/:tag/ban` | `POST` | [Ban Hashtag](./admin/hashtag-ban.md) | Ban hashtag and queue existing content (admin) | [hashtag-ban.md](./admin/hashtag-ban.md) |
| `/admin/hashtags/:tag/ban` | `DELETE` | [Unban Hashtag](./admin/hashtag-unban.md) | Unban hashtag (admin) | [hashtag-unban.md](./admin/hashtag-unban.md) |
| `/admin/hashtags/banned` | `GET` | [List Banned Hashtags](./admin/hashtags-banned-list.md) | List banned hashtags and affected counts (admin) | [hashtags-banned-list.md](./admin/hashtags-banned-list.md) |
| `/admin/moderation/queue` | `GET` | [List Moderation Queue](./admin/moderation-queue-list.md) | List queued banned-hashtag content (admin) | [moderation-queue-list.md](./admin/moderation-queue-list.md) |

#### Internal Service Endpoints (`core-api` — `internal/`, `INTERNAL_TOKEN` required)

| Route | Method | Title | Description | Documentation |
|---|---|---|---|---|
| `/internal/users/following-ids` | `POST` | [Following IDs](./internal/users-following-ids.md) | List followed user IDs for a viewer | [users-following-ids.md](./internal/users-following-ids.md) |
| `/internal/users/blocked-ids` | `POST` | [Blocked IDs](./internal/users-blocked-ids.md) | Union of users blocked by or blocking a viewer | [users-blocked-ids.md](./internal/users-blocked-ids.md) |
| `/internal/content/batch` | `POST` | [Content Batch](./internal/content-batch.md) | Batch lookup of posts and reels with `isPrivate` flags | [content-batch.md](./internal/content-batch.md) |
| `/internal/users/batch` | `POST` | [Users Batch](./internal/users-batch.md) | Batch lookup of user profile summaries | [users-batch.md](./internal/users-batch.md) |
| `/internal/trending` | `POST` | [Internal Trending](./internal/trending.md) | Trending public posts and reels for recommendation fallback/blend | [trending.md](./internal/trending.md) |
| `/internal/users/follower-ids` | `POST` | [Follower IDs](./internal/users-follower-ids.md) | List follower IDs for live notification fanout (`INTERNAL_TOKEN`) | [users-follower-ids.md](./internal/users-follower-ids.md) |
| `/internal/users/emails` | `POST` | [Lookup User Emails](./internal/users-emails.md) | Batch lookup user emails by userIds on `auth-service:4001` (`INTERNAL_TOKEN`) | [users-emails.md](./internal/users-emails.md) |
| `/internal/conversations/:conversationId` | `GET` | [Bot Chat Internals](./internal/chat-bot.md) | Resolve channel `encryptionLocked`, `spaceId`, and `memberIds` on `chat-service:4003` (`INTERNAL_TOKEN`) | [chat-bot.md](./internal/chat-bot.md) |
| `/internal/bot/channels/:conversationId/messages` | `POST` | [Bot Chat Internals](./internal/chat-bot.md) | Send public/ephemeral bot message on `chat-service:4003` (`INTERNAL_TOKEN`) | [chat-bot.md](./internal/chat-bot.md) |
| `/internal/bot/channels/:conversationId/messages/:messageId` | `PATCH` | [Bot Chat Internals](./internal/chat-bot.md) | Edit bot message on `chat-service:4003` (`INTERNAL_TOKEN`) | [chat-bot.md](./internal/chat-bot.md) |
| `/internal/bot/channels/:conversationId/typing` | `POST` | [Bot Chat Internals](./internal/chat-bot.md) | Emit bot `typing.update` on `chat-service:4003` (`INTERNAL_TOKEN`) | [chat-bot.md](./internal/chat-bot.md) |
| `/internal/bot/modals` | `POST` | [Bot Chat Internals](./internal/chat-bot.md) | Deliver `bot.modal.open` exclusively to `ws:user:{id}` (`INTERNAL_TOKEN`) | [chat-bot.md](./internal/chat-bot.md) |
| `/internal/spaces/:id/bots` | `POST` | [Internal Space Bots](./internal/spaces-bots.md) | Install bot into Space and return `encryptionEnabled` (`INTERNAL_TOKEN`) | [spaces-bots.md](./internal/spaces-bots.md) |
| `/internal/spaces/:id/members/:userId/roles/:roleId` | `PUT` | [Internal Space Bots](./internal/spaces-bots.md) | Assign Space member role on behalf of bot (`INTERNAL_TOKEN`) | [spaces-bots.md](./internal/spaces-bots.md) |

---

### Chat Service (`chat-service`)
Port: `4003` | Base URL: `http://localhost:4003`

| Route | Method | Title | Description | Documentation |
|---|---|---|---|---|
| `/conversations` | `POST` | [Start Direct Conversation](./chat/start-conversation.md) | Compute deterministic UUIDv5 conversation and seed participant records | [start-conversation.md](./chat/start-conversation.md) |
| `/conversations` | `GET` | [List Conversations](./chat/list-conversations.md) | Retrieve user conversations ordered DESC by last message timestamp with cursor | [list-conversations.md](./chat/list-conversations.md) |
| `/conversations/:id/messages` | `GET` | [List Messages](./chat/list-messages.md) | Paginated messages in reverse chronological order via TimeUUID cursor | [list-messages.md](./chat/list-messages.md) |
| `/conversations/:id/messages` | `POST` | [Send Message](./chat/send-message.md) | Post new message (1–4000 chars) and atomically update unread counts | [send-message.md](./chat/send-message.md) |
| `/conversations/:id/read` | `POST` | [Mark Read](./chat/mark-read.md) | Update read receipt up to messageId and reset unread counter | [mark-read.md](./chat/mark-read.md) |
| `/conversations/:id/messages/:messageId` | `DELETE` | [Soft-Delete Message](./chat/delete-message.md) | Soft-delete message (sender-only check) | [delete-message.md](./chat/delete-message.md) |
| `/users/me/mentions` | `GET` | [List User Mentions](./chat/user-mentions.md) | Paginated messages where the current user was `@mentioned` | [user-mentions.md](./chat/user-mentions.md) |
| — | `Guide` | [Mention Parsing & Flow](./chat/mention-parsing.md) | `@username` regex, Redis cache, Scylla storage, and cross-service flow | [mention-parsing.md](./chat/mention-parsing.md) |
| — | `Guide` | [DM Restrictions](./chat/dm-restriction.md) | Private-account DM rules (`existing-conversation-or-mutual-follow`) and cache invalidation | [dm-restriction.md](./chat/dm-restriction.md) |
| `/ws` | `GET` (WS) | [WebSocket Messaging Protocol](./chat/ws-protocol.md) | Bidirectional real-time messaging, typing indicators, and presence updates | [ws-protocol.md](./chat/ws-protocol.md) |
| `/ws` (Errors) | `WS` | [WebSocket Close & Error Codes](./chat/ws-errors.md) | Specification of close codes (4401, 4403, 4408, 4409) and error frames | [ws-errors.md](./chat/ws-errors.md) |
| `/internal/channels` | `POST` | [Internal Provision Space Channel](./chat/internal-channels.md) | Idempotent `kind='channel'` conversation provisioning for Space text channels (`INTERNAL_TOKEN`) | [internal-channels.md](./chat/internal-channels.md) |
| `/health` | `GET` | [Health Check](./chat/health.md) | ScyllaDB, Redis, and JWKS cache readiness probe | [health.md](./chat/health.md) |
| `/docs` | `GET` | [Swagger UI](./chat/docs.md) | Interactive OpenAPI 3.1 documentation | [docs.md](./chat/docs.md) |

---

### Voice Service (`voice-service`)
Port: `4004` | Base URL: `http://localhost:4004`

| Route | Method | Title | Description | Documentation |
|---|---|---|---|---|
| `/calls` | `POST` | [Initiate Call](./voice/call-start.md) | Start 1:1 call, check block/mute, push signaling events | [call-start.md](./voice/call-start.md) |
| `/calls/:id/accept` | `POST` | [Accept Call](./voice/call-accept.md) | Accept ringing call, mint LiveKit tokens for both parties | [call-accept.md](./voice/call-accept.md) |
| `/calls/:id/reject` | `POST` | [Reject Call](./voice/call-reject.md) | Reject ringing call with reason code (callee only) | [call-reject.md](./voice/call-reject.md) |
| `/calls/:id/end` | `POST` | [End / Cancel Call](./voice/call-end.md) | Terminate active call or cancel outbound ringing call | [call-end.md](./voice/call-end.md) |
| `/calls/active` | `GET` | [Get Active Call](./voice/call-active.md) | Retrieve current active ringing/accepted call or 204 | [call-active.md](./voice/call-active.md) |
| `/calls/:id` | `GET` | [Get Call Details](./voice/call-get.md) | Fetch call metadata and peer status (participant only) | [call-get.md](./voice/call-get.md) |
| `/calls/:id/tokens` | `POST` | [Refresh Tokens](./voice/call-tokens.md) | Mint fresh LiveKit token for reconnects during accepted call | [call-tokens.md](./voice/call-tokens.md) |
| `/calls` | `GET` | [List Call History](./voice/call-history.md) | Paginated past call history for user ordered DESC | [call-history.md](./voice/call-history.md) |
| `/webhooks/livekit` | `POST` | [LiveKit Webhooks](./voice/webhooks-livekit.md) | Ingest LiveKit server events (`room_finished`, `participant_left`) and auto-end calls | [webhooks-livekit.md](./voice/webhooks-livekit.md) |
| `/calls/:id/debug` | `GET` | [Call Diagnostic Debug](./voice/call-debug.md) | Internal inspection comparing ScyllaDB and LiveKit room states for divergence | [call-debug.md](./voice/call-debug.md) |
| `CallReconcileJob` | `Job` | [Call Reconciliation](./voice/call-reconcile.md) | Background self-healing job auto-ending stuck calls using Scylla LWT | [call-reconcile.md](./voice/call-reconcile.md) |
| `/internal/spaces/:spaceId/channels/:chId/join` | `POST` | [Internal Space Voice Join](./voice/spaces-voice-join.md) | Verify space voice channel permissions, video limit (25), and issue LiveKit token (`INTERNAL_TOKEN`) | [spaces-voice-join.md](./voice/spaces-voice-join.md) |
| `/internal/spaces/:spaceId/channels/:chId/voice-participants` | `GET` | [Internal Space Voice Participants](./internal/voice-participants.md) | List enriched active voice participants in a space channel (`INTERNAL_TOKEN`) | [voice-participants.md](./internal/voice-participants.md) |
| `/internal/spaces/:spaceId/channels/:chId/participants/:userId/moderate` | `POST` | [Internal Voice Moderate](./internal/voice-participants.md) | Apply server mute/deafen in Redis and LiveKit (`INTERNAL_TOKEN`) | [voice-participants.md](./internal/voice-participants.md) |
| `/internal/spaces/:spaceId/channels/:chId/leave` | `POST` | [Internal Voice Leave](./internal/voice-participants.md) | Remove participant and clear space mod state (`INTERNAL_TOKEN`) | [voice-participants.md](./internal/voice-participants.md) |
| `ws:signal:{userId}` | `Pub/Sub` | [Voice Signaling Protocol](./voice/ws-signal.md) | Specification of Redis pub/sub push frames and chat-service forwarder | [ws-signal.md](./voice/ws-signal.md) |
| Call Lifecycle | `Guide` | [End-to-End Call Lifecycle](./voice/call-flow.md) | State machine transitions, sequence diagram, and timeout sweeps | [call-flow.md](./voice/call-flow.md) |
| `/health` | `GET` | System Health | Scylla, Redis, JWKS, and LiveKit readiness check | OpenAPI |
| `/docs` | `GET` | Swagger UI | Interactive OpenAPI 3.1 documentation | OpenAPI |

---

### Spaces Service (`spaces-service`)
Port: `4005` | Base URL: `http://localhost:4005`

| Route | Method | Title | Description | Documentation |
|---|---|---|---|---|
| `/spaces` | `POST` | [Create Space](./spaces/spaces.md) | Create space, `@everyone` role, default categories, `#general` text & `General` voice channels | [spaces.md](./spaces/spaces.md) |
| `/spaces/from-template` | `POST` | [Create from Template](./spaces/from-template.md) | Create pre-configured space (`gaming`, `community`, `study`, `team`) | [from-template.md](./spaces/from-template.md) |
| `/spaces/discover` | `GET` | [Discover Public Spaces](./spaces/discover.md) | Searchable public space directory sorted by `memberCount` | [discover.md](./spaces/discover.md) |
| `/spaces/:id/preview` | `GET` | [Space Preview](./spaces/discover.md) | Non-member space summary with join/pending state | [discover.md](./spaces/discover.md) |
| `/spaces` | `GET` | [List Spaces](./spaces/spaces.md) | List all spaces where caller is a member | [spaces.md](./spaces/spaces.md) |
| `/spaces/:id` | `GET` | [Get Space Detail](./spaces/spaces.md) | Fetch space metadata, visible channels, categories, roles, and `myPermissions` | [spaces.md](./spaces/spaces.md) |
| `/spaces/:id` | `PATCH` | [Update Space & Visibility](./spaces/space-update.md) | Update `name`, `description`, `iconKey`, `bannerKey`, `visibility`, `category` (`MANAGE_SPACE`) | [space-update.md](./spaces/space-update.md) |
| `/spaces/:id` | `DELETE` | [Delete Space](./spaces/spaces.md) | Owner-only cascading deletion of space and all child collections | [spaces.md](./spaces/spaces.md) |
| `/spaces/:id/invites` | `POST` | [Create Invite](./spaces/invites-and-members.md) | Generate invite code with optional `maxUses` and `expiresInHours` (`CREATE_INVITES`) | [invites-and-members.md](./spaces/invites-and-members.md) |
| `/spaces/:id/invites` | `GET` | [List Invites](./spaces/invites-and-members.md) | List invites and usage stats (`MANAGE_SPACE`) | [invites-and-members.md](./spaces/invites-and-members.md) |
| `/spaces/:id/invites/:code` | `DELETE` | [Revoke Invite](./spaces/invites-and-members.md) | Revoke invite code (`CREATE_INVITES`) | [invites-and-members.md](./spaces/invites-and-members.md) |
| `/spaces/join/:code` | `POST` | [Join via Invite](./spaces/invites-and-members.md) | Idempotent invite join enforcing ban, expiry, revocation, and `maxUses` | [invites-and-members.md](./spaces/invites-and-members.md) |
| `/spaces/:id/members` | `GET` | [List Members](./spaces/members-list.md) | Role-hoisted, enriched member list with nicknames, role colors, verified badge, and online status | [members-list.md](./spaces/members-list.md) |
| `/spaces/:id/members/me` | `PATCH` | [Update Own Nickname](./spaces/member-update-nickname-self.md) | Update caller's per-space nickname (`1–32` chars or `null`) | [member-update-nickname-self.md](./spaces/member-update-nickname-self.md) |
| `/spaces/:id/members/:userId/nickname` | `PATCH` | [Update Member Nickname](./spaces/member-update-nickname-admin.md) | Update target member's nickname (`MANAGE_NICKNAMES` + hierarchy) | [member-update-nickname-admin.md](./spaces/member-update-nickname-admin.md) |
| `/spaces/:id/mutes/space` | `POST` | [Mute Space](./spaces/mute-space.md) | Mute or unmute space notifications (`hour`, `8hours`, `week`, `forever`, `null`) | [mute-space.md](./spaces/mute-space.md) |
| `/spaces/:id/channels/:chId/mutes` | `POST` | [Mute Channel](./spaces/mute-channel.md) | Mute or unmute channel notifications | [mute-channel.md](./spaces/mute-channel.md) |
| `/spaces/:id/mutes` | `GET` | [List Active Mutes](./spaces/mutes-list.md) | Fetch active space and channel mute timestamps | [mutes-list.md](./spaces/mutes-list.md) |
| `/spaces/:id/unread` | `GET` | [Space Unread Summary](./internal/spaces-unread.md) | Per-channel unread counts and mention flags for caller | [spaces-unread.md](./internal/spaces-unread.md) |
| `/conversations/:id/messages/:messageId/pin` | `POST` | [Pin Message](./spaces/message-pin.md) | Pin message in channel (`MANAGE_MESSAGES`) | [message-pin.md](./spaces/message-pin.md) |
| `/conversations/:id/messages/:messageId/pin` | `DELETE` | [Unpin Message](./spaces/message-unpin.md) | Unpin message in channel (`MANAGE_MESSAGES`) | [message-unpin.md](./spaces/message-unpin.md) |
| `/conversations/:id/messages/pinned` | `GET` | [List Pinned Messages](./spaces/pinned-messages-list.md) | Paginated pinned messages DESC by `pinnedAt` | [pinned-messages-list.md](./spaces/pinned-messages-list.md) |
| `/internal/spaces/unread` | `GET` | [Internal Spaces Unread](./internal/spaces-unread.md) | Query `channel_read_state` and unread mentions per channel (`INTERNAL_TOKEN`) | [spaces-unread.md](./internal/spaces-unread.md) |
| `/spaces/:id/members/:userId` | `DELETE` | [Kick / Leave Space](./spaces/invites-and-members.md) | Self-leave or kick member enforcing `KICK_MEMBERS` and role hierarchy | [invites-and-members.md](./spaces/invites-and-members.md) |
| `/spaces/:id/bans` | `POST` | [Ban Member](./spaces/invites-and-members.md) | Ban member, remove membership, block re-join (`BAN_MEMBERS`) | [invites-and-members.md](./spaces/invites-and-members.md) |
| `/spaces/:id/bans` | `GET` | [List Bans](./spaces/invites-and-members.md) | List active bans in space (`BAN_MEMBERS`) | [invites-and-members.md](./spaces/invites-and-members.md) |
| `/spaces/:id/bans/:userId` | `DELETE` | [Unban Member](./spaces/invites-and-members.md) | Remove space ban (`BAN_MEMBERS`) | [invites-and-members.md](./spaces/invites-and-members.md) |
| `/spaces/:id/roles` | `GET` | [List Roles](./spaces/roles-and-permissions.md) | List roles ordered by position DESC | [roles-and-permissions.md](./spaces/roles-and-permissions.md) |
| `/spaces/:id/roles` | `POST` | [Create Role](./spaces/roles-and-permissions.md) | Create custom role (`MANAGE_ROLES`, enforces hierarchy) | [roles-and-permissions.md](./spaces/roles-and-permissions.md) |
| `/spaces/:id/roles/:roleId` | `PATCH` | [Edit Role](./spaces/roles-and-permissions.md) | Update role name, color, permissions, position (`MANAGE_ROLES`) | [roles-and-permissions.md](./spaces/roles-and-permissions.md) |
| `/spaces/:id/roles/:roleId` | `DELETE` | [Delete Role](./spaces/roles-and-permissions.md) | Delete custom role (forbids `@everyone`) | [roles-and-permissions.md](./spaces/roles-and-permissions.md) |
| `/spaces/:id/members/:userId/roles` | `PUT` | [Assign Member Roles](./spaces/roles-and-permissions.md) | Replace member role set (`MANAGE_ROLES` + hierarchy) | [roles-and-permissions.md](./spaces/roles-and-permissions.md) |
| `/spaces/:id/permissions/:userId` | `GET` | [Resolve Space Permissions](./spaces/roles-and-permissions.md) | Evaluate bitmask permissions (`INTERNAL_TOKEN` or space member) | [roles-and-permissions.md](./spaces/roles-and-permissions.md) |
| `/spaces/:id/channels/:chId/permissions/:userId` | `GET` | [Resolve Channel Permissions](./spaces/roles-and-permissions.md) | Evaluate bitmask permissions with channel overrides (`INTERNAL_TOKEN` or space member) | [roles-and-permissions.md](./spaces/roles-and-permissions.md) |
| `/spaces/:id/categories` | `POST` | [Create Category](./spaces/channels-and-categories.md) | Create channel category (`MANAGE_CHANNELS`) | [channels-and-categories.md](./spaces/channels-and-categories.md) |
| `/spaces/:id/categories/:catId` | `PATCH` | [Edit Category](./spaces/channels-and-categories.md) | Rename or reposition category (`MANAGE_CHANNELS`) | [channels-and-categories.md](./spaces/channels-and-categories.md) |
| `/spaces/:id/categories/:catId` | `DELETE` | [Delete Category](./spaces/channels-and-categories.md) | Delete category and unlink child channels (`MANAGE_CHANNELS`) | [channels-and-categories.md](./spaces/channels-and-categories.md) |
| `/spaces/:id/channels` | `GET` | [List Channels](./spaces/channels-and-categories.md) | List space channels filtered by `VIEW_CHANNEL` | [channels-and-categories.md](./spaces/channels-and-categories.md) |
| `/spaces/:id/channels` | `POST` | [Create Channel](./spaces/channels-and-categories.md) | Create `text`, `voice`, `announcement`, or `forum` channel (`MANAGE_CHANNELS`) | [channels-and-categories.md](./spaces/channels-and-categories.md) |
| `/spaces/:id/channels/:chId` | `PATCH` | [Edit Channel & Slow Mode](./spaces/channel-update.md) | Update channel metadata, `slowModeSeconds`, or `permissionOverrides` | [channel-update.md](./spaces/channel-update.md) |
| `/spaces/:id/channels/:chId` | `DELETE` | [Delete Channel](./spaces/channels-and-categories.md) | Delete channel (`MANAGE_CHANNELS`) | [channels-and-categories.md](./spaces/channels-and-categories.md) |
| `/spaces/:id/categories/reorder` | `POST` | [Reorder Categories](./spaces/categories-reorder.md) | Reorder space categories (`MANAGE_CHANNELS`) | [categories-reorder.md](./spaces/categories-reorder.md) |
| `/spaces/:id/categories/:catId/channels/reorder` | `POST` | [Reorder Channels](./spaces/channels-reorder.md) | Reorder channels within category or `uncategorized` (`MANAGE_CHANNELS`) | [channels-reorder.md](./spaces/channels-reorder.md) |
| `/spaces/:id/welcome` | `GET` | [Get Welcome Screen](./spaces/welcome-get.md) | Fetch onboarding welcome screen config and featured channels | [welcome-get.md](./spaces/welcome-get.md) |
| `/spaces/:id/welcome` | `PATCH` | [Update Welcome Screen](./spaces/welcome-update.md) | Configure welcome screen (`MANAGE_SPACE`) | [welcome-update.md](./spaces/welcome-update.md) |
| `/conversations/:id/messages/:messageId/thread` | `POST` | [Create Thread](./spaces/thread-create.md) | Create or retrieve Discord-style thread on channel message | [thread-create.md](./spaces/thread-create.md) |
| `/conversations/:id/messages/:messageId/thread` | `GET` | [Get Thread](./spaces/thread-get.md) | Fetch thread metadata and parent message preview | [thread-get.md](./spaces/thread-get.md) |
| `/conversations/:id/threads` | `GET` | [List Channel Threads](./spaces/threads-list.md) | List active/archived threads in a channel | [threads-list.md](./spaces/threads-list.md) |
| `/threads/:threadId/archive` | `POST` | [Archive Thread](./spaces/thread-archive.md) | Archive thread (`MANAGE_MESSAGES` or author) | [thread-archive.md](./spaces/thread-archive.md) |
| `/threads/:threadId/unarchive` | `POST` | [Unarchive Thread](./spaces/thread-unarchive.md) | Unarchive thread (`MANAGE_MESSAGES` or author) | [thread-unarchive.md](./spaces/thread-unarchive.md) |
| `/conversations/:id/forum/threads` | `GET` | [List Forum Threads](./spaces/forum-threads-list.md) | List forum topic posts sorted by activity with tag filter | [forum-threads-list.md](./spaces/forum-threads-list.md) |
| `/conversations/:id/forum/threads` | `POST` | [Create Forum Thread](./spaces/forum-thread-create.md) | Create forum topic with title, body, and tags | [forum-thread-create.md](./spaces/forum-thread-create.md) |
| `/spaces/:id/channels/:chId/voice/join` | `POST` | [Join Voice Channel](./spaces/channels-and-categories.md) | Check `CONNECT`, AFK status, and 25-video limit via `voice-service` | [channels-and-categories.md](./spaces/channels-and-categories.md) |
| `/spaces/:id/channels/:chId/voice/leave` | `POST` | [Leave Voice Channel](./spaces/voice-state.md) | Notify leave and clear space voice moderation state | [voice-state.md](./spaces/voice-state.md) |
| `/spaces/:id/channels/:chId/voice-state` | `GET` | [Voice Channel State](./spaces/voice-state.md) | List live voice participants (5s Redis cache) | [voice-state.md](./spaces/voice-state.md) |
| `/spaces/:id/channels/:chId/voice/participants/:userId/moderate` | `POST` | [Moderate Voice Participant](./spaces/voice-moderate.md) | Server-mute or server-deafen participant (`MUTE_MEMBERS`/`DEAFEN_MEMBERS`) | [voice-moderate.md](./spaces/voice-moderate.md) |
| `/spaces/:id/afk` | `PATCH` | [Configure AFK Channel](./spaces/afk-update.md) | Set space AFK voice channel and idle timeout (`MANAGE_SPACE`) | [afk-update.md](./spaces/afk-update.md) |
| `/internal/spaces/:id/afk` | `GET` | [Internal AFK Config](./spaces/afk-update.md) | Fetch AFK channel config (`INTERNAL_TOKEN`) | [afk-update.md](./spaces/afk-update.md) |
| `/users/me/voice-preferences` | `GET`, `PATCH` | [User Voice Preferences](./spaces/voice-preferences.md) | Read/update Push-to-Talk & AFK opt-out preferences | [voice-preferences.md](./spaces/voice-preferences.md) |
| `/internal/users/:userId/voice-preferences` | `GET` | [Internal Voice Preferences](./spaces/voice-preferences.md) | Fetch user PTT & AFK preferences (`INTERNAL_TOKEN`) | [voice-preferences.md](./spaces/voice-preferences.md) |
| `/spaces/:id/request-join` | `POST` | [Request Join Space](./spaces/request-join.md) | Auto-join public space or request admission to private space | [request-join.md](./spaces/request-join.md) |
| `/spaces/:id/join-requests` | `GET` | [List Join Requests](./spaces/join-requests-list.md) | List join requests filtered by status (`MANAGE_SPACE`) | [join-requests-list.md](./spaces/join-requests-list.md) |
| `/spaces/:id/join-requests/:requestId/approve` | `POST` | [Approve Join Request](./spaces/join-request-approve.md) | Approve join request and admit member (`MANAGE_SPACE`) | [join-request-approve.md](./spaces/join-request-approve.md) |
| `/spaces/:id/join-requests/:requestId/reject` | `POST` | [Reject Join Request](./spaces/join-request-reject.md) | Reject join request with optional reason (`MANAGE_SPACE`) | [join-request-reject.md](./spaces/join-request-reject.md) |
| `/spaces/:id/audit-log` | `GET` | [Space Audit Log](./spaces/audit-log.md) | Query 90-day governance & moderation audit entries (`MANAGE_SPACE`) | [audit-log.md](./spaces/audit-log.md) |
| `/spaces/:id/invites/:code/revoke` | `POST` | [Invites Management](./spaces/invites-list.md) | Revoke invite code (`CREATE_INVITES`) | [invites-list.md](./spaces/invites-list.md) |
| `/spaces/:id/analytics` | `GET` | [Space Owner Analytics](./spaces/analytics.md) | Fetch member growth, message, voice, peak hours & retention (`MANAGE_SPACE`) | [analytics.md](./spaces/analytics.md) |
| `/spaces/:id/members/bulk-roles` | `POST` | [Bulk Member Roles](./spaces/members-bulk-roles.md) | Bulk add/remove roles for up to 100 members (`MANAGE_ROLES`) | [members-bulk-roles.md](./spaces/members-bulk-roles.md) |
| `/spaces/:id/emojis/upload-url` | `POST` | [Emoji Upload URL](./spaces/emoji-upload-url.md) | Issue S3 presigned POST slot for custom PNG/GIF emoji (`MANAGE_SPACE`) | [emoji-upload-url.md](./spaces/emoji-upload-url.md) |
| `/spaces/:id/emojis/confirm` | `POST` | [Confirm Custom Emoji](./spaces/emoji-confirm.md) | Validate dimensions (`<=128x128`) & size (`<=256KB`) and register emoji | [emoji-confirm.md](./spaces/emoji-confirm.md) |
| `/spaces/:id/emojis/:emojiId/delete` | `POST` | [Delete Custom Emoji](./spaces/emoji-delete.md) | Delete custom emoji and backing asset (`MANAGE_SPACE`) | [emoji-delete.md](./spaces/emoji-delete.md) |
| `/spaces/:id/emojis` | `GET` | [List Custom Emojis](./spaces/emoji-list.md) | Fetch space custom emojis | [emoji-list.md](./spaces/emoji-list.md) |
| `/spaces/:id/assets/upload-url` | `POST` | [Upload Space Asset](./spaces/assets-upload-url.md) | Issue S3 presigned POST slot for Space icon or banner (`MANAGE_SPACE`) | [assets-upload-url.md](./spaces/assets-upload-url.md) |
| `/spaces/:id/bots` | `GET` | [List Installed Bots](./spaces/bots.md) | List installed bots in a space with encryption state | [bots.md](./spaces/bots.md) |
| `/health` | `GET` | [Health Check](./spaces/health-and-metrics.md) | MongoDB, Redis, and JWKS readiness probe | [health-and-metrics.md](./spaces/health-and-metrics.md) |
| `/internal/health` | `GET` | [Internal Health](./spaces/health-and-metrics.md) | JWKS cache telemetry | [health-and-metrics.md](./spaces/health-and-metrics.md) |
| `/metrics` | `GET` | [Metrics](./spaces/health-and-metrics.md) | Prometheus text exposition placeholder | [health-and-metrics.md](./spaces/health-and-metrics.md) |
| `/docs` | `GET` | [Swagger UI](./spaces/health-and-metrics.md) | Interactive OpenAPI 3.1 documentation | [health-and-metrics.md](./spaces/health-and-metrics.md) |

---

### Recommendation Service (`recommendation-service`)
Port: `4006` | Base URL: `http://localhost:4006` | [Overview](./recommendation/README.md)

| Route | Method | Title | Description | Documentation |
|---|---|---|---|---|
| `/recommendations/feed` | `GET` | [Personalized Feed](./recommendation/feed-get.md) | Blended ML feed (`40/30/20/10`) with cold-start fallback & B2 privacy | [feed-get.md](./recommendation/feed-get.md) |
| `/recommendations/users` | `GET` | [User Suggestions](./recommendation/users-get.md) | Friends-of-friends, similar interests, and popular user suggestions | [users-get.md](./recommendation/users-get.md) |
| `/recommendations/similar-content` | `GET` | [Similar Content](./recommendation/similar-content-get.md) | Cosine-similar posts or reels respecting B2 privacy | [similar-content-get.md](./recommendation/similar-content-get.md) |
| `/admin/config` | `GET`, `PATCH` | [Admin Config](./recommendation/admin-config.md) | View/override feed blend weights, threshold, and TTL (`INTERNAL_TOKEN`) | [admin-config.md](./recommendation/admin-config.md) |
| `/admin/cache/invalidate` | `POST` | [Invalidate Cache](./recommendation/admin-cache-invalidate.md) | Clear Redis caches by scope via `SCAN` (`INTERNAL_TOKEN`) | [admin-cache-invalidate.md](./recommendation/admin-cache-invalidate.md) |
| `/admin/jobs/run` | `POST` | [Trigger Batch Job](./recommendation/admin-jobs-run.md) | Run `affinity`, `similarity`, or `embeddings` job immediately (`INTERNAL_TOKEN`) | [admin-jobs-run.md](./recommendation/admin-jobs-run.md) |
| `/admin/stats` | `GET` | [Admin Stats](./recommendation/admin-stats.md) | Embedding, interaction, affinity/similarity, and hit-rate metrics (`INTERNAL_TOKEN`) | [admin-stats.md](./recommendation/admin-stats.md) |
| `Integration` | `Guide` | [Web Integration](./recommendation/integration.md) | Frontend hooks, fallback behavior, and server-side admin proxy | [integration.md](./recommendation/integration.md) |
| `/health` | `GET` | [Service Health](./recommendation/service-health.md) | MongoDB, Redis, JWKS, core-api, and active embeddings provider probe | [service-health.md](./recommendation/service-health.md) |
| `/docs` | `GET` | Swagger UI | Interactive OpenAPI 3.1 documentation | OpenAPI |

---

### Notifications Service (`notifications-service`)
Port: `4008` | Base URL: `http://localhost:4008` | [Overview](./notifications/README.md)

| Route | Method | Title | Description | Documentation |
|---|---|---|---|---|
| `/notifications` | `GET` | [List Notifications](./notifications/notifications.md) | Paginated notifications (`limit` 1–50, `before`) | [notifications.md](./notifications/notifications.md) |
| `/notifications/unread-count` | `GET` | [Unread Count](./notifications/notifications.md) | Count unread notifications for current user | [notifications.md](./notifications/notifications.md) |
| `/notifications/read-all` | `PATCH` | [Mark All Read](./notifications/notifications.md) | Mark all user notifications read | [notifications.md](./notifications/notifications.md) |
| `/notifications/:id/read` | `PATCH` | [Mark Notification Read](./notifications/notifications.md) | Mark single notification read | [notifications.md](./notifications/notifications.md) |
| `/preferences` | `GET`, `PATCH` | [Notification Preferences](./notifications/preferences.md) | Read/update `emailDigest`, `pushEnabled`, and `mutedTypes` | [preferences.md](./notifications/preferences.md) |
| `/push/vapid-public-key` | `GET` | [VAPID Public Key](./notifications/push.md) | Browser Web Push VAPID public key | [push.md](./notifications/push.md) |
| `/push/subscribe` | `POST`, `DELETE` | [Browser Web Push](./notifications/push.md) | Register/remove browser Web Push subscription | [push.md](./notifications/push.md) |
| `/notifications/mobile/subscribe` | `POST`, `DELETE` | [Mobile Expo Push](./notifications/push.md) | Register/remove Expo Push device token (`ios`/`android`) | [push.md](./notifications/push.md) |
| `/health` | `GET` | [Service Health](./notifications/health.md) | MongoDB, Redis, and JWKS readiness probe | [health.md](./notifications/health.md) |

---

### Bot & App Platform (`bot-gateway`, `bot-dashboard`)
Gateway Port: `4009` | Base URL: `http://localhost:4009` | Dashboard Port: `3001` (`http://localhost:3001`) | [Overview](./bots/README.md)

| Route | Method | Title | Description | Documentation |
|---|---|---|---|---|
| `/bots` | `POST`, `GET` | [Create / List Bots](./bots/bots-crud.md) | Create bot app (`name`, `description`, `avatarUrl`, `flags`) or list owned/team bots | [bots-crud.md](./bots/bots-crud.md) |
| `/bots/:id` | `GET`, `PATCH` | [Get / Update Bot](./bots/bots-crud.md) | Public bot profile (`isBot: true`) or update profile & intent flags | [bots-crud.md](./bots/bots-crud.md) |
| `/bots/:id/manage` | `GET` | [Manage Bot Detail](./bots/bots-crud.md) | Full management payload for owner or team members | [bots-crud.md](./bots/bots-crud.md) |
| `/bots/:id/token/regenerate` | `POST` | [Regenerate Bot Token](./bots/bots-crud.md) | Rotate SHA-256 hashed token and return plaintext once | [bots-crud.md](./bots/bots-crud.md) |
| `/bots/:id/install` | `POST` | [Install Bot](./bots/bots-crud.md) | Install bot into a Space or User DM with BigInt permissions | [bots-crud.md](./bots/bots-crud.md) |
| `/bots/:id/commands` | `PUT`, `GET` | [Bot Slash Commands](./bots/bots-crud.md) | Register/list slash commands (up to 5 typed options) | [bots-crud.md](./bots/bots-crud.md) |
| `/bots/:id/commands/:name` | `DELETE` | [Delete Slash Command](./bots/bots-crud.md) | Remove registered slash command (`204 No Content`) | [bots-crud.md](./bots/bots-crud.md) |
| `/bots/:id/webhook` | `PUT` | [Set Bot Webhook](./bots/bots-crud.md) | Configure offline webhook fallback URL and signing secret | [bots-crud.md](./bots/bots-crud.md) |
| `/bots/:id/team` | `POST` | [Add Team Member](./bots/bots-crud.md) | Add bot co-maintainer by `userId` or `username` | [bots-crud.md](./bots/bots-crud.md) |
| `/bots/:id/team/:memberId` | `DELETE` | [Remove Team Member](./bots/bots-crud.md) | Remove co-maintainer from bot team | [bots-crud.md](./bots/bots-crud.md) |
| `/bots/:id/analytics` | `GET` | [Bot Analytics](./bots/bots-crud.md) | Message count, API call count, WS online status & uptime | [bots-crud.md](./bots/bots-crud.md) |
| `/oauth2/authorize` | `GET` | [OAuth2 Authorize](./bots/oauth2.md) | Build install URL and mint 10-minute auth code (`scope=bot+applications.commands`) | [oauth2.md](./bots/oauth2.md) |
| `/oauth2/token` | `POST` | [OAuth2 Token](./bots/oauth2.md) | Exchange auth code or `client_credentials` for Bearer `bot_token` | [oauth2.md](./bots/oauth2.md) |
| `/channels/:id/messages` | `POST` | [Bot Send Message](./bots/rest-api.md) | Send message with `content`, `embeds`, `components` (`SEND_MESSAGES`, 50/s bucket) | [rest-api.md](./bots/rest-api.md) |
| `/channels/:id/messages/:msgId` | `PATCH` | [Bot Edit Message](./bots/rest-api.md) | Edit own bot message (`SEND_MESSAGES`) | [rest-api.md](./bots/rest-api.md) |
| `/channels/:id/messages/:msgId` | `DELETE` | [Bot Delete Message](./bots/rest-api.md) | Delete channel message (`MANAGE_MESSAGES`) | [rest-api.md](./bots/rest-api.md) |
| `/spaces/:id/members/:userId/roles/:roleId` | `PUT` | [Bot Assign Role](./bots/rest-api.md) | Add Space role to user (`MANAGE_ROLES`) | [rest-api.md](./bots/rest-api.md) |
| `/channels/:id/typing` | `POST` | [Bot Typing Indicator](./bots/rest-api.md) | Emit bot typing indicator (`SEND_MESSAGES`) | [rest-api.md](./bots/rest-api.md) |
| `/gateway/info` | `GET` | [Gateway Info](./bots/gateway-ws.md) | Discovery metadata, heartbeat interval/timeout, opcodes & intents | [gateway-ws.md](./bots/gateway-ws.md) |
| `/gateway` | `GET` (WS) | [WebSocket Gateway](./bots/gateway-ws.md) | Sharded WS gateway (`Authorization: Bot <token>`, `120 events/min`, E2E guard) | [gateway-ws.md](./bots/gateway-ws.md) |
| `/gateway/webhook` | `PUT` | [Gateway Webhook Setup](./bots/bots-crud.md) | Set/clear webhook fallback using Bot token auth | [bots-crud.md](./bots/bots-crud.md) |
| `/gateway/commands` | `PUT` | [Gateway Command Register](./bots/bots-crud.md) | Register slash command using Bot token auth | [bots-crud.md](./bots/bots-crud.md) |
| `/channels/:id/commands` | `GET` | [List Channel Commands](./bots/interactions.md) | Fetch installed bot commands for autocomplete (empty if E2E-locked) | [interactions.md](./bots/interactions.md) |
| `/bot-gateway/interactions`, `/interactions` | `POST` | [Dispatch Interaction](./bots/interactions.md) | Route button/select/slash-command/modal submit to owning bot | [interactions.md](./bots/interactions.md) |
| `/interactions/:id/:token/callback` | `POST` | [Interaction Callback](./bots/interactions.md) | Fulfill interaction via one-time token (public/ephemeral message or modal) | [interactions.md](./bots/interactions.md) |
| `/interactions/:id/reply` | `POST` | [Interaction Bot Reply](./bots/interactions.md) | Fulfill interaction using `Authorization: Bot <token>` | [interactions.md](./bots/interactions.md) |
| `/health` | `GET` | [Health Check](./bots/README.md) | MongoDB, Redis, and JWKS readiness probe | [README.md](./bots/README.md) |
| Dashboard (`3001`) & `/bots/authorize/[clientId]` | `UI` | [Dashboard & Platform UI](./bots/client-ui.md) | Developer Dashboard, OAuth2 install page, `[BOT]` badges & component rendering | [client-ui.md](./bots/client-ui.md) |

