# Live Stream Viewer Experience & Recovery

Documents client and media behavior on `/live`, Home `GoLiveBanner`, and `/live/[streamId]`.

---

## Discovery & Home Strip

- `/live` defaults to viewer-count descending sort with `All`, `Following`, and Category (`Talk`, `Gaming`, `Music`, `Education`, `Other`) tabs, infinite scroll loading up to 50 active streams, and suggested creators (`SuggestedUsersWidget`) in the empty state.
- Home displays up to 3 active streams in `GoLiveBanner` between `StoryBar` and the main feed (followed hosts prioritized) and auto-hides when none are active.

## Watch Player, Reconnection & PiP

- **Joining**: Displays the stream thumbnail with `"Connecting to stream..."`; transient watch-token failures auto-retry after 5 seconds or on manual Retry.
- **Mobile Fullscreen**: Opens in edge-to-edge full-screen (`fixed inset-0 z-50`) with tap-to-toggle overlay controls fading after ~3 seconds, double-tap to send floating hearts, landscape fill toggle, and collapsible bottom-sheet chat.
- **Reconnection**: Tracks LiveKit `ConnectionState.Reconnecting` with a translucent overlay while waiting for the 60-second backend reconnect grace window.
- **Ended Overlay**: On `live.ended` or ended status, renders `"Stream ended"` with host avatar, Follow action (`FollowButton`), `"Back to live"`, and `"View profile"`.
- **Picture-in-Picture**: Exposes PiP when supported by the browser (`document.pictureInPictureEnabled` or Safari `webkitSupportsPresentationMode`) and hides the button gracefully when unsupported.
