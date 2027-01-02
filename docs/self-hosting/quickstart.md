---
icon: lucide/play
---

# Quickstart

## Deploy to Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/voltius-server?utm_medium=integration&utm_source=template&utm_campaign=voltius-server)

Provisions the server + a Postgres database, generates `JWT_SECRET` for you. No local Docker needed.

## Prerequisites

- Docker + Compose
- A way to reach the host from your desktop client — `localhost`, a Tailscale IP, or a public domain behind a reverse proxy

## Run

```bash
git clone https://github.com/VoltiusApp/server voltius-server
cd voltius-server

# Generate the only required secret
echo "JWT_SECRET=$(openssl rand -hex 32)" > .env

docker compose up -d
```

That's it. The server is now running on port `14372` with a bundled Postgres. Every paid feature is unlocked — no `SELF_HOSTED=true` flag to set, no Stripe keys, no tier configuration. Migrations run automatically on first start.

## Verify

```bash
curl http://localhost:14372/health
# → ok

curl http://localhost:14372/v1/meta
# → {"self_hosted":true,"billing_enabled":false,"registration_enabled":true,"team_invites_enabled":true,"identity_picks":true,"handles_from_email":false}
```

## Point the desktop at it

The desktop client talks to the hosted Voltius service by default, but you can point it at your self-host at runtime — no rebuild needed.

On the **sign-in** and **register** screens, expand **Custom server URL** and enter your server (e.g. `https://voltius.example.com` or `http://localhost:14372` for a local test). The URL is persisted in the OS keychain and reused for every subsequent request. You can switch back to a different server or the hosted service at any time by logging out and entering a different URL on the sign-in screen.

## Behind a reverse proxy

Run any TLS-terminating proxy (Caddy, Nginx, Cloudflare Tunnel) in front of port `14372`. A minimal Caddyfile:

```caddy
voltius.example.com {
    reverse_proxy localhost:14372
}
```

Then set `TRUSTED_PROXIES` in `.env`, or the server cannot see real client addresses and **every user shares one rate-limit bucket**. Give the proxy's address as the server sees it, which is not `127.0.0.1`: a proxy container beside the server (the usual Cloudflare Tunnel setup) and a proxy on the host forwarding to port `14372` both reach the server from the compose network. Trust that network's range:

```bash
docker network inspect voltius-server_default --format '{{(index .IPAM.Config 0).Subnet}}'
# 172.22.0.0/16  ->  TRUSTED_PROXIES=172.22.0.0/16
```

That name assumes the `voltius-server` directory from the clone above; `docker network ls` lists yours. `127.0.0.1` is only right when the server itself runs directly on the host rather than in Docker.

## Updating

```bash
docker compose pull
docker compose up -d
```

The [release notes](https://github.com/VoltiusApp/server/releases) list what changed, including new settings and database migrations.

Update the server whenever you update the app. An older server can make the app turn features off — for example, it locks your team's custom roles and permissions, and lock policies can't be set.

### Choosing a version

`SERVER_TAG` in `.env` picks the server image:

| Tag | Meaning |
|---|---|
| `latest` | The newest build of the server's `main` branch. Moves on every change. The default. |
| `stable` | The newest release. |
| `<version>` | One release, such as `0.2.0`. Never changes. |
| `sha-<short>` | One exact build. Never changes. |

With `stable` you move from release to release instead of with every change. Security fixes reach you with the next release.

```bash
echo "SERVER_TAG=stable" >> .env
docker compose pull
docker compose up -d
```

If your `compose.yml` is older than this setting, change the server's `image` line to `ghcr.io/voltiusapp/voltius-server:${SERVER_TAG:-latest}`.

Before you go from `latest` to `stable`, make sure the newest release isn't older than what you run.

### Going back to an older version

Set `SERVER_TAG` to the older version and run `docker compose up -d`. This doesn't undo database migrations, and an older server may not work with the newer database. So make a dump before each update:

```bash
docker compose exec -T db pg_dump -U voltius -Fc voltius > voltius-$(date +%F-%H%M).dump
```

The date and time in the name keep a second dump from overwriting the first.

If the older server has problems with the database, load the dump. Everything since then is lost.

First check that the dump can be read, with the name of your file:

```bash
docker compose exec -T db pg_restore -f /dev/null < voltius-2027-01-02-1430.dump
```

If this prints an error, the file is empty or cut off. Stop here, because the next commands delete the current database. If it prints nothing, load the dump:

```bash
docker compose stop server
docker compose exec -T db dropdb -U voltius --force voltius
docker compose exec -T db createdb -U voltius voltius
docker compose exec -T db pg_restore -U voltius -d voltius < voltius-2027-01-02-1430.dump
docker compose up -d
```

The commands are for the bundled Postgres with its default user and database name.
