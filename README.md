# Chat+ for Synology

**A keyboard-first Mac app for Synology Chat.** Same chat, same NAS, same sign-in. A cleaner interface, real shortcuts and link previews on top.

<picture><source media="(prefers-color-scheme: dark)" srcset="images/hero-dark.png"><img alt="Chat+ for Synology: a conversation with sections in the sidebar, a ticket chip, a bot card, a highlighted code block, and the focus timer and music player at the bottom left" src="images/hero-light.png"></picture>

Chat+ opens the Synology Chat web app from your own NAS and draws a new interface over it. Sign-in, messages, encryption and notifications stay with Synology; Chat+ only changes how they look and how fast you get around.

### See it in action

![Demo: Jump to… opens a conversation, a ticket shows its details, a thread opens at the side, a ticket is picked while typing, then the calendar, the focus timer and music](images/demo.gif)

> Chat+ is an independent project. It is not made, endorsed or supported by Synology Inc. Synology and Synology Chat are trademarks of Synology Inc.

## Highlights

**Keyboard first**
- ⌘T jumps to any conversation by name or username, unread first · ⌃Tab cycles recent ones
- ⌥↑ / ⌥↓ the conversation above or below · ⌥⇧↑ / ⌥⇧↓ the next one with something unread
- ⌃⇧Space brings Chat+ forward from any app, with the switcher open (change it or turn it off in Settings)
- ⇧⌘T opens the threads you follow; arrows and Enter take you through them
- ⌘F searches this conversation, ⇧⌘F everywhere (`from:` `in:` `has:`)
- ⇧⌘J your downloads · ⇧⌘A your Synology apps · ⌘/ lists every shortcut

<p>
  <picture><source media="(prefers-color-scheme: dark)" srcset="images/switcher-dark.png"><img width="49%" alt="The ⌘T switcher filtering conversations as you type" src="images/switcher-light.png"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="images/slash-dark.png"><img width="49%" alt="Typing / lists Synology's commands and the ones Chat+ adds, such as /schedule, /poll and /collapse" src="images/slash-light.png"></picture>
</p>

**A calmer interface**
- A Liquid Glass sidebar on the left or right that you can resize or hide (⌘S); hidden, it floats out when the pointer reaches the window's edge; message bubbles or a compact layout, light and dark themes, in your Mac's language
- Your own sidebar sections: drag conversations in and into order, fold a section to its unread ones, mark a whole section as read
- A threads inbox across all conversations, and drafts that survive restarts
- Bot posts made of `Key: value` lines become cards; runs of bot posts fold together
- See who's typing, with their pictures above the message box
- Unread conversations out of view are counted at the edge of the sidebar; click the count to scroll to them
- An optional menu bar icon with a quick switcher: a grey dot for unread messages, red for mentions and direct messages

**Writing**
- Select text for the format bar, or use ⌘B, ⌘I and friends; lists, quotes, `[named links](…)` and times shown in each reader's time zone
- Hide a spoiler with `||two bars||`; it shows when clicked
- Code blocks are syntax-highlighted: name the language (```` ```js ````, `sql`, `py`, `bash`…) or let Chat+ guess, mark lines with ```` ```js {2-3} ````, number them with ```` ```js {#} ````
- Mentions and pasted links become tidy chips right in the message box; ⇧⌘V pastes plain text
- Name a group in the channel purpose (`@fe-team = mia, leo`) and mention everyone at once
- Take a screenshot of part of the screen from the message box; it lands in your attachments
- Click a picture before sending to draw on it, add text, number steps or hide parts of it
- GIFs: search GIPHY from the GIF button or `/gif`, and keep your favorites

**Links and previews**
- Jira, Confluence, GitHub, Bitbucket, Google Docs and more become tidy chips; long URLs are shortened
- Copy a link to any message: pasted, it shows the channel, author and start of the message, and a click jumps there
- Shared HTML pages, PDFs, CSV tables, audio and video open in place; pictures zoom
- With your own Atlassian token (optional):
  - live ticket titles and status, with details when you point at one
  - whole tickets and Confluence pages in the side panel, next to the chat
  - a ticket picker: type `PROJ-` to choose one of your issues
  - the tickets mentioned in each conversation

<p>
  <picture><source media="(prefers-color-scheme: dark)" srcset="images/jira-dark.png"><img width="49%" alt="Pointing at a Jira chip shows the ticket: status, assignee, priority and the latest comment" src="images/jira-light.png"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="images/tickets-dark.png"><img width="49%" alt="Typing PROD- lists your issues in that project to pick from" src="images/tickets-light.png"></picture>
</p>

**Getting things done**
- Today's and tomorrow's Synology Calendar events next to the message box, or a full month view: `/calendar`
- A focus timer in the sidebar: `/focus 25` or ⌥⌘K
- Chat+ Music: internet radio while you work, with your own stations (off until you turn it on)
- Schedule a message by typing the time (`fri 10:00`, `tomorrow`, `30m`), and set reminders on any message
- Slash commands with hints as you type: `/schedule`, `/poll` (people vote with one click), `/collapse` for long conversations, `/purpose`, `/invite`, `/leave`, plus Synology's own
- ⌘I shows a conversation's files, links and members; create channels, invite people or leave from Chat+
- Right-click a message for quick reactions and every message action
- Downloads go straight to your Downloads folder, with progress at the top of the sidebar

<p>
  <picture><source media="(prefers-color-scheme: dark)" srcset="images/calendar-dark.png"><img width="49%" alt="Today's events from Synology Calendar, grouped by calendar" src="images/calendar-light.png"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="images/focus-music-dark.png"><img width="49%" alt="The focus timer and the music player at the bottom of the sidebar" src="images/focus-music-light.png"></picture>
</p>

## How it works, and why it's safe

<picture><source media="(prefers-color-scheme: dark)" srcset="images/how-dark.png"><img alt="Chat+ runs inside the official Synology Chat web app, which talks only to your NAS" src="images/how-light.png"></picture>

- The window only ever shows your NAS. Other links open in your browser.
- What you type on Chat+'s sign-in screen goes only to your NAS's own DSM sign-in page, which does the signing in. For other ways to sign in, Chat+ shows that page itself. Chat+ saves your password only if you turn on Touch ID sign-in: it is then encrypted with a key in this Mac's Keychain, used only for your NAS, and never without Touch ID.
- Server and web-app updates from Synology reach Chat+ automatically.
- Your DSM sign-in is kept encrypted on disk with a key in your macOS Keychain.
- The optional Atlassian token is encrypted the same way and sent only to Atlassian.
- Shared HTML pages open in a sandbox with no access to your session.

## Install

1. Download `Chat-Plus-for-Synology-<version>-universal.dmg` from [Releases](../../releases).
2. Optional: check it against `SHA256SUMS.txt` from the same release:
   ```bash
   shasum -a 256 Chat-Plus-for-Synology-*-universal.dmg
   ```
3. Open the disk image and drag **Chat+ for Synology** to Applications.
4. The app isn't notarized by Apple yet, so the first time macOS blocks it: open **System Settings → Privacy & Security** and click **Open Anyway**.
5. Enter your Chat address, for example `https://nas.example.com/chat/` or `https://example.synology.me:5001/chat/`, with your Synology account and password. You can change it later from the app menu.

**Requirements:** macOS 13 or later (Apple silicon or Intel), and a Synology NAS running Synology Chat Server that your Mac can reach. The Liquid Glass sidebar needs macOS 26 or later.

## Good to know

- **Notifications.** The Dock badge, bounce and sound work out of the box. Allow Chat+ in **System Settings → Notifications** and new messages show as regular notifications with the Chat+ icon; clicking one opens that message. If macOS doesn't show them, turn on pop-up banners in Settings: they then come through Script Editor, and clicking one still opens the message.
- **Your data stays local.** Sections, drafts, reminders and settings are kept on your Mac. Besides your NAS, Chat+ contacts GitHub to check for updates and, only when you use them, Atlassian (your token), GIPHY (GIF search and previews) and the radio stations you play.
- **Updates.** Once a day Chat+ asks GitHub whether a newer release exists; nothing about you is sent. A new version downloads in the background, then Chat+ offers to restart into it. Use **Check for Updates…** in the app menu any time, or untick **Check for Updates Automatically**.
- **Switching back.** ⇧⌘U toggles Synology's classic interface at any time.

## License

[MIT](LICENSE)
