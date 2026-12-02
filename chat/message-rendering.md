# Behavior: Chat Message Rendering & Thread Navigation

**Applies to:** Web Frontend (`web-frontend/components/chat/`)

---

## Summary

Chat message rendering applies safe client-side token parsing without HTML injection (`dangerouslySetInnerHTML` is never used), transforming stored message bodies into rich, accessible React fragments.

---

## Supported Syntax Rules

| Feature | Syntax / Input | Rendering Behavior |
|---|---|---|
| **Bold** | `**text**` | Bold (`font-semibold`) |
| **Italic** | `*text*` | Italic (`italic`) |
| **Strikethrough** | `~~text~~` | Line-through (`line-through opacity-80`) |
| **Inline Code** | `` `code` `` | Monospace inline pill (`font-mono`) |
| **Code Block** | ` ```lang\ncode\n``` ` | Monospace block with optional language label + Copy button |
| **Block Quote** | `> quote` | Left accent bar quote block (`border-l-2 pl-2.5 italic`) |
| **URL Autolink** | `https://example.com` | Underlined external anchor (`target="_blank" rel="noopener noreferrer"`) |
| **User Mention** | `@username` | Verified existing usernames render interactive user popover chip |
| **Hashtag (DM)** | `#tag` | Intentionally left as **plain text** in DMs & group threads (no clickable feed link) |
| **Emoji Shortcodes** | `:heart:`, `:fire:`, `:thumbsup:`, etc. | Substituted to Unicode emoji unless shadowed by a Space custom emoji `:name:` |
| **Conversation Previews** | List snippet | Markdown wrappers stripped via `stripChatMarkdown()` |

---

## Thread & Conversation UX Details

1. **Unread Sorting & Pinning**: Conversations sort with unread items first, followed by locally pinned chats (`nebron:pinned_conversations`), then descending by most recent message timestamp (`lastMessageAt` / `updatedAt`).
2. **Unread Divider & Initial Scroll**: Opening a conversation with unread messages renders the `"New messages"` divider at the boundary and scrolls to it on mount; otherwise opens at the bottom.
3. **In-Thread Search**: `Cmd/Ctrl+F` (or header search button) toggles the inline search bar with live `"X of Y"` counter, up/down match stepping, `Esc` dismiss, and inline `<mark>` text highlights.
4. **Optimistic Send State**: Outgoing optimistic messages render at reduced opacity (`opacity-70`) and transition smoothly to full opacity once acknowledged by the server.
5. **Group Read Receipts**: Double-tick delivery/read icons are hidden on group conversations (`isGroupChat = true`) and shown on 1:1 threads.
