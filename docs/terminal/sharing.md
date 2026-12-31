---
icon: lucide/users
---

# Sharing

![A guest watching a shared terminal in real time, with Request Control and Leave in the multiplayer bar](../assets/screenshots/terminal-sharing.png){ .voltius-shot }
/// caption
Guests watch the session live as it happens. Any guest can request control; the host grants or revokes it, and either side can leave whenever.
///

Live, collaborative terminal sessions.

## Plans

| Plan | Active sessions | Guests per session |
| --- | --- | --- |
| Free | — | — |
| Pro | 1 | 1 |
| Teams | 5 | 10 |
| Business | 20 | 50 |

Free users can still share a connection stored in a team vault whose owner is on Teams or Business; the session counts against the owner's plan.

## Sharing a session

Click **Share** in the title bar while a terminal is focused. Pick **People** to invite specific users, **Team vault** to share with a vault's members, or **Link** → **Generate invite link**. Voltius copies the link to your clipboard; it works until you stop sharing, so send it via a channel you trust.

## What guests can do

| Mode | Guest can |
| --- | --- |
| **View** | Watch the session live |
| **Control** | Type into the terminal |

You stay the host. **Revoke** in the multiplayer bar takes control back, **Withdraw** in the Share popover removes someone you invited, and **Stop** ends the session for everyone.

## If the connection drops

From the first Voltius release after 0.92.0, a shared session rides out a dropped connection or a server restart. The host and guests all need that version or later; with an older app the session ends as before.

- **The host drops.** Guests see **Reconnecting…** in the multiplayer bar. If the host is back within 45 seconds the session carries on; if not, it ends.
- **The server restarts.** Everyone's app reconnects on its own, and guests' terminals are redrawn from the host's screen and its recent scrollback. A guest's own scrollback from before the restart is not kept. If the server stays out of reach for about a minute, the app stops trying and reports the session as ended.
- **The session is gone.** If the session ended while you were away, or the host removed you, the app tells you the session has ended instead of retrying.

## Audit

Terminal sharing is not recorded in the [audit log](../teams/audit-logs.md), except when an AI agent shares, unshares, or hands off control through MCP (Teams/Business).

!!! warning "Out-of-band auth"
    Share links don't identify who is joining: anyone with the link and a Voltius account can join, up to your plan's guest limit. Send via a channel you trust, or use **People** to invite named users.
