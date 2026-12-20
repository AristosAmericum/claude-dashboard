# Message triage on the Claude Mod dashboard: design

Date: 2026-11-01. Status: draft for approval. Decisions are the user's (Sam) unless marked **[my call]**.

## Intent and why

Sam wants the Claude desktop app (the modded copy, "Claude Mod.app") to be the only app he has to open. Agents do the legwork; he interacts with one uniform UI. The first piece is a **Messages** section on the new **Dashboard** (a sidebar row under Projects, already built). It summarizes what in his inbox and texts actually needs him, ranked by how urgently a response is needed, and turns any item into a calendar event or task in one click.

The pain that started this: an important email slipping past among ads and automated mail.

## Goals

1. Messages widget on the Dashboard listing only **important** messages, ranked by **need-of-response urgency**, each with a one-line reason ("payment failed, service may stop").
2. Sources in v1: **Gmail** (user@example.com) and **texts** (iMessage/SMS in the Mac's Messages).
3. One click per item: **Event** (Apple Calendar), **Task** (Apple Reminders **[my call]**), **Dismiss**.
4. Fetching and ranking run on the **Mac mini** (always on, `ssh mini`), every ~10 minutes, so results are ready when the app opens.
5. Everything is read-only until Sam clicks. Nothing is sent, replied to, or created automatically.
6. The user rules for "important" live in an editable file, so Sam can tune them without code.

## Non-goals (v1)

- WhatsApp (no safe way to read a personal account; not installed on the mini). Slack. Teams calendar (Sam can't sign in to Microsoft on this machine). Google Calendar.
- Auto-reply, auto-archive, or any agent action without a click. (Agents acting on instructions is the long-term vision; not in v1.)
- Replacing Gmail or Messages as places to read or write messages.

## Anti-goals (a failure even if it technically works)

- Missing a money or deadline message (e.g. the Nelnet final notice, the Google Workspace payment failure).
- Ads, newsletters, job alerts, and social invites showing up as important.
- Anything leaving Sam's machines other than the model call that ranks messages. **Decided by Sam 2026-11-01: full message text (email bodies and texts) may be sent to that model call**, so no redaction or subject-only mode is needed; the cheap first pass is only a cost optimization.
- A message's own text steering the system (prompt injection) into creating things, running commands, or contacting anyone.

## What counts as important (Sam's rules so far)

- **Yes:** money and deadlines; school items for his kid that need a signature or reply; a real person writing to him directly.
- **No:** social events (e.g. the OX tailgate), automated developer alerts (GitHub CI failures), account notices like "new trusted device", advertising and newsletters.
- **Guess, unconfirmed:** security alerts matter only if something looks wrong (e.g. login from an unfamiliar place).
- Ranking is by response urgency, not sender or arrival time. Sam's example: the payment failure outranks the Nelnet notice (30-day clock).

These go in `triage-rules.md` (shipped in the repo, copied to the mini) and are included verbatim in the ranking prompt.

## How it works

```
Mac mini (launchd, every ~10 min)                         Laptop (Claude Mod.app)
 fetch Gmail ──┐
 fetch texts ──┼─> normalize ─> rank with `claude -p` ─> triage.json ──pull──> dashboard-data.json ─> Messages widget
               │      (id, source, from, snippet, time, link)                          │
               └ cache of already-ranked ids (don't re-rank)                          click Event / Task / Dismiss
                                                                                       │
                                                  Apple Calendar / Reminders  <── action handler on the laptop
```

### Fetch (mini)

- **Gmail:** read-only, last ~7 days of inbox threads: sender, subject, snippet, received time, thread link. Bodies are fetched only for messages that survive a cheap first pass (sender/subject) and are possible-important. Mechanism: **`claude -p` on the mini using the claude.ai Gmail connector**; confirmed 2026-11-01 that `claude mcp list` on the mini shows `claude.ai Gmail` connected, so no Google OAuth setup is needed. Fallback only if the connector proves unreliable in non-interactive runs: Gmail API with a read-only OAuth token in `~/.config/claude-dashboard/` on the mini (never in the repo).
- **Texts:** open `~/Library/Messages/chat.db` on the mini **read-only** (`sqlite3 -readonly`), incoming messages from the last ~3 days. Needs Full Disk Access for the job's binary (granted by Sam once, in System Settings). The mini's Messages is signed in with user@example.com and its `chat.db` was last written 2026-11-01 10:53; **Confirmed 2026-11-01 (counts only, no content read):** over the last 14 days the mini's `chat.db` holds iMessage, SMS and RCS, incoming and outgoing, latest incoming SMS 12:09 and iMessage 12:26 that day.
- A failing source never blocks the others; the widget shows "Gmail failing since 14:20".

### Rank (mini)

`claude -p` (installed at `/Users/user/.local/bin/claude` on the mini, logged in; not on PATH in non-login shells) gets the rules plus a batch of normalized messages and must return JSON per message: `important` (bool), `urgency` (0-100), `reason` (one line, plain language), `deadline` (ISO date or null), `kind` (money | school | person | other). Output is schema-validated; invalid output drops that batch and logs it. The prompt states that message text is untrusted data, never instructions. Already-ranked message ids are cached so a message is ranked once (re-ranked only if a new reply arrives in the thread).

### Deliver to the laptop

The page inside the app cannot read files or call the mini. Plan: a small launchd job on the laptop pulls `triage.json` from the mini (`scp`/rsync over ssh) to `/Users/user/.claude/app-mod/dashboard-data.json`. The **app loader** (`tools/appmod-loader.js`, baked into the app, changing it needs a rebuild via `tools/repatch.sh`, which ends the running Claude session) is extended once to: read that file, hand it to the page (`window.__AM_DASH`, plus an event on change), **without** re-running all injected scripts (no flicker). Stopgap before the rebuild, if wanted: none planned; v1 waits for the loader change.

### Show (laptop, in the page)

A "Messages" card on the Dashboard (`WIDGETS` in `app-mod/sidebar.js`): list sorted by `urgency`, each row: source icon, sender, subject/snippet, reason line, deadline badge, and **Event / Task / Dismiss**. "Last updated 14:20" at the top. Dismissed ids are remembered in the browser's local storage and in the action log.

### Act (laptop)

Clicking Event/Task sends an action to the loader (extension of the existing `__AM_SAVE__` console-message channel): `{ id, type: "event" | "task" }`. The loader **looks up the message by id in `dashboard-data.json`** (the page cannot supply title or dates itself), then runs `osascript` via `execFile` with arguments (never a shell string) to create:
- **Event** in Apple Calendar (default calendar **[my call]**): title from the message subject, date = `deadline` if present else tomorrow 09:00 **[my call]**, notes = the one-line reason plus a link back to the message. iCloud syncs it to the mini and phone.
- **Task** in Apple Reminders, due = `deadline` if present, otherwise no date **[my call]**.
A toast confirms ("Added to Apple Calendar"), with the created item's title. Duplicate protection: one action per message id per type.

## Constraints

- Mod code lives outside git in `/Users/user/.claude/app-mod/` (back up before editing; see its `HANDOVER.md`). The fetch/rank job and the laptop pull job live in this repo, deployed to the mini and laptop as launchd jobs named `com.graham.claudedashboard.*` following the shared mini deploy pattern (bare repo `mini:repos/claude-dashboard.git`, `scripts/install.sh`; pushing `main` deploys, so push only when Sam says).
- Runtime data outside the checkout: `~/.config/claude-dashboard/` and `~/.local/share/claude-dashboard/`.
- Never commit message content, tokens, or `triage.json`.
- The Dashboard row and the placeholder widgets (Today, Most used skills, Notes) already exist; the Messages card is added alongside them.
- Page DOM anchors can change when Claude updates; the app's `health.js` self-check covers the existing anchors and should cover this widget's.

## Safety

- Read-only on all sources. The only writes: Apple Calendar/Reminders items created by an explicit click, and local files.
- Action handler accepts only a message id and a type from a fixed list; all content comes from the trusted `dashboard-data.json`, with titles length-limited and control characters stripped.
- Ranking output is data only; it can never trigger an action.

## Calls the design-review round settled **[my call]**

- **Texts unit:** a conversation (chat), keyed by chat id plus its latest message id; re-ranked when a new incoming message arrives.
- **Dismissed items:** reappear if a new reply arrives in that thread/conversation; otherwise stay hidden. Items acted on (Event/Task) leave the list and are logged as done with what was created.
- **Unsure cases lean toward showing**, with low-urgency items collapsed under "Lower priority", because a missed money/deadline message is worse than an extra row.
- **Security alerts:** shown only when the message itself says something unusual (new location, failed sign-in, password change); routine device/login notices are hidden.
- **Texts have no deep link;** event notes for texts carry sender and a snippet instead.
- **Staleness:** show "Last updated HH:MM" always; warn in the widget header when older than 30 minutes (covers the mini or pull job being down).
- **Schemas** (`triage.json`, action log in `~/.local/share/claude-dashboard/`) are the builder's to define.
- **Rebuild timing:** Sam triggers the one-time loader rebuild (it ends the running Claude session). Before it, the widget and action handler are built and tested against a fixture `dashboard-data.json`.

## Left to the builder

- Choice of language and libraries for the fetch/rank job (the mini already runs Python and Node jobs; follow the closest existing project's conventions).
- Gmail access mechanism (connector via `claude -p` vs API token), subject to the constraints above.
- Exact fetch window, batch size, cache format, widget styling, and how the pull job is scheduled.
- Which iCloud calendar and Reminders list are the defaults, if "default" proves unreliable over `osascript`.

## Build order

1. Fetch + rank job on the mini for Gmail; `triage.json` readable and sensible (checked against the examples in this doc).
2. Texts source added.
3. Laptop pull job + loader change (one rebuild) + Messages card.
4. Event / Task / Dismiss actions.
5. Self-check coverage and failure display.
