---
icon: lucide/shield-alert
---

# Admin dashboard

An optional web console for self-hosters who want to manage users, inspect audit logs, and watch signups. It is a **separate container** ([`VoltiusApp/admin-dashboard`](https://github.com/VoltiusApp/admin-dashboard)) and is not required to run the server.

!!! note "Designed for private networks"
    The dashboard ships behind a shared email+password login and is meant to be exposed only on a private network (Tailscale, VPN, LAN). Do not put it on the public internet.

## What you can do

- View user accounts, devices, and presence.
- Search, filter, ban/unban, and soft-delete users.
- Extend trials, follow the promo funnel on the hosted service (offers shown, trials activated, trial-to-paid), and set per-user feature flags.
- **Change settings without a restart.** The **Settings** page switches registration, team invites and handles from email, sets up email through SMTP or Resend, and tunes the rate limits. A value set in the server's environment wins and shows read-only. New email settings first send a test email to you. See [Settings](#settings) below.
- Inspect the admin audit log.
- Track signups and churn over time.
- **Clear a user's two-factor authentication.** For someone who lost every second factor and their recovery codes. It removes the authenticator app and all passkeys. Accounts with [two-factor](../sync/two-factor.md) on show a **Two-factor authentication** section on the user panel; **Clear** asks for a second click, is written to the admin audit log and ends that user's sessions. They still need their master password to sign in. Check who is asking first: there is no other reset path, by design.
- **Set a user's handle.** On a user's page, type a new handle and save. The old one is retired and can't be reused. This works whether or not `HANDLES_FROM_EMAIL` is on.
- **Derive handles from email.** With `HANDLES_FROM_EMAIL=true`, the **Handles** page lists every account whose handle doesn't match its email, and what it would become. **Apply** renames the accounts it can, oldest first. The rest are marked "set by hand": their handle is taken by someone else, reserved, or not valid. Any account whose email isn't verified yet will be renamed automatically once it verifies.

When the dashboard detects the backend is self-hosted (via `GET /v1/meta`), all billing (Stripe) widgets — MRR, paying subscribers, revenue, recent orders — and the promo funnel, which only applies to the hosted service, are hidden automatically. You only see operational metrics that actually apply to a self-hosted setup.

## Settings

The **Settings** page changes the feature switches, email and rate limits without a restart. Which variables it covers is in the **Dashboard** column of the tables on the [Environment](environment.md) page. Everything else stays in `.env`.

- A variable set to a non-empty value in the server's environment always wins. The page shows it read-only, with a note that it comes from the environment. To manage it here, remove it from `.env` and recreate the container. The bundled `compose.yml` passes unset variables as empty strings, which count as unset. If you saved a value here before setting the variable, the page offers to remove the saved one.
- Saved values live in the server's `server_settings` table. The SMTP password and the Resend API key are stored encrypted with a key derived from `TOTP_ENC_KEY`, so a database dump or backup doesn't contain them in plain text. Without `TOTP_ENC_KEY` they can't be saved here. The page never shows them again, only whether one is saved.
- A change is checked with the same rules as the variable at startup. New email settings first send a test email to your sign-in address, and they're only saved once it goes out. Sending saved SMTP credentials to another host, port, security mode or username needs the password again. A rate limit has to be a whole number from 1 to 1,000,000.
- Every change is written to the admin audit log with its old and new value. Secrets show up only as changed or cleared.
- With [several instances](infrastructure.md#running-several-instances), every instance picks up a change within moments, and checks again once a minute.

## Run it

The backend needs `ADMIN_SECRET` set so it accepts admin requests:

```bash
# server/.env
JWT_SECRET=...
ADMIN_SECRET=<32-byte hex, same value as the dashboard>
```

Then in a separate directory:

```bash
git clone https://github.com/VoltiusApp/admin-dashboard
cd admin-dashboard

cat > .env <<EOF
ADMIN_API_URL=http://<server-host-ip>:14372
ADMIN_SECRET=<same value as server/.env>
ADMIN_EMAILS=you@example.com
ADMIN_PASSWORD=$(openssl rand -hex 16)
COOKIE_SECURE=false
EOF

docker compose up -d
```

`voltius-server:8080` works only if you attach the dashboard to the server's Docker network (`networks: [voltius-server_default]`, declared `external`); the two compose projects don't share one by default.

The dashboard binds to host port `3001` on every interface. Open `http://<tailscale-ip>:3001/admin/login` and sign in with one of the emails in `ADMIN_EMAILS` plus the shared `ADMIN_PASSWORD`.

## Updating

Update the server first, then the dashboard:

```bash
docker compose pull
docker compose up -d
```

If you set up the dashboard while it was still built on your own server, run `git pull` once before that, so that `docker-compose.yml` uses the published image.

The [release notes](https://github.com/VoltiusApp/admin-dashboard/releases) list what changed.

### Choosing a version

`DASHBOARD_TAG` in the dashboard's `.env` picks the image:

| Tag | Meaning |
|---|---|
| `latest` | The newest build of the dashboard's `main` branch. Moves on every change. The default. |
| `stable` | The newest release. |
| `<version>` | One release, such as `0.2.0`. Never changes. |
| `sha-<short>` | One exact build. Never changes. |

With `stable`, security fixes reach you with the next release.

```bash
echo "DASHBOARD_TAG=stable" >> .env
docker compose pull
docker compose up -d
```

If `docker compose pull` can't find the tag, check the spelling before you run `up`. Otherwise Compose builds the image from your checkout and gives it that name.

Before you go from `latest` to `stable`, make sure the newest release isn't older than what you run. The dashboard keeps no data, so you can go back to an older version at any time.

## Required environment

| Variable | Purpose |
|---|---|
| `ADMIN_API_URL` | URL of the Voltius backend as the dashboard container can reach it (e.g. `http://<server-host-ip>:14372`) |
| `ADMIN_SECRET` | Shared secret sent to the backend as `X-Admin-Key`. Must match the server's `ADMIN_SECRET`. |
| `ADMIN_EMAILS` | Comma-separated list of emails allowed to log in |
| `ADMIN_PASSWORD` | Shared password for all admin emails |
| `COOKIE_SECURE` | `true` if you serve the dashboard over HTTPS, otherwise `false` |

!!! warning
    `ADMIN_SECRET` grants full control over every account on your server — reading account data, changing tiers and handles, banning and deleting users. Treat it like any other production secret, never commit it, and don't expose port `3001` to the internet.
