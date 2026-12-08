---
icon: lucide/server-cog
---

# Deploying the infrastructure too

The [quickstart](quickstart.md) assumes you already have a host and run `docker compose up -d` on
it by hand. If you would rather describe the whole thing — the machine, the host setup, and moving
to a bigger machine later — the server repository ships what Voltius' own production runs on:
[`infra/`](https://github.com/VoltiusApp/server/tree/main/infra) for OpenTofu and
[`ansible/`](https://github.com/VoltiusApp/server/tree/main/ansible) for everything on the host.

This is the harder path, and worth it for one reason: replacing the machine stops being a project.

## What is and is not tied to a provider

Only creating the machine is provider-specific. `infra/oci` describes Oracle Cloud because that is
where the hosted service runs, on the free tier. Ansible never mentions a cloud: it takes any
Ubuntu 24.04 host reachable over SSH. It does assume the rest of Voltius' own setup — a Docker
network named `cloudflare` for the tunnel connector, backups in S3-compatible storage (the variables
are named `R2_*`), and the paths in `ansible/group_vars/all.yml` — so adjust those first.

So on Hetzner, a VPS, or a machine in your house, you skip the OpenTofu part, or write the
equivalent for your provider. `site.yml` and `rehearse.yml` run unchanged; `migrate.yml`'s cutover
is written for Voltius' Cloudflare Tunnel, so run it with `-e voltius_cutover=false` and repoint
your own DNS or proxy. What the host has to satisfy:

| | |
|---|---|
| OS | Ubuntu 24.04, aarch64 or x86-64 — the server image is multi-arch |
| RAM | 4 GB or more |
| Disk | your database, its WAL and one base backup, with room to grow |
| Network | SSH from wherever you run the playbooks, and outbound to your registry, object storage and Cloudflare |
| Inbound | none, if you reach the server through a tunnel |

No Hetzner configuration ships with it, because none has been tested. Untested infrastructure code
reads as a supported path and fails in the middle of a rebuild.

## Preparing a host

```bash
ansible-playbook site.yml -l newhost
```

Installs Docker, `age` and `rclone`, creates the container network on a fixed subnet — the one
`TRUSTED_PROXIES` names, so client addresses survive the proxy — lays out the compose files, and
builds the Postgres and WAL-G images. It starts nothing, and it tells you which secret files are
still missing.

## Rehearsing before you need it

```bash
ansible-playbook rehearse.yml -e voltius_target=throwaway
```

Restores your database into a throwaway volume on a throwaway host, counts the tables and
migrations, and deletes the copy. It runs with archiving **off** and starts nothing that writes to
your object storage, so it cannot disturb the backups it reads.

A rebuild path nobody has run is a guess. Voltius' own first rehearsal found four faults that
linting had not: the whole thing aborted before its first task, a package came back "unavailable"
on a host where it was available, an image build demanded credentials that do not exist yet, and a
config parse silently produced nothing. Run it before you are relying on it.

## Moving to a bigger machine

```bash
ansible-playbook migrate.yml -e voltius_source=old -e voltius_target=new
```

Eight phases, of which four are the outage, usually around five minutes:

1. Preflight: source healthy, backups fresh, target prepared and idle.
2. Restore the secrets onto the target from your encrypted bundle.
3. Copy the local dump directory across.
4. Stop the server, close the current WAL segment, wait for it to be archived, then stop the source
   database **for good**.
5. Restore the newest base plus WAL onto the target and promote it.
6. Start the server there.
7. Point `api.voltius.app`'s Cloudflare Tunnel at the new host (`tofu apply`); pass `-e voltius_cutover=false` to skip this and repoint your own DNS by hand.
8. Wait for the backup watchdog to pass a full round.

Three things in there are easy to get wrong by hand, and are the reason this is a playbook:

- **The source database must never come back.** Once the target is promoted, both would archive
  diverging timelines into the same prefix.
- **The dumps have to be copied before the mirror starts.** It runs `rclone sync`, so a first run
  against an empty directory deletes every mirrored dump you have.
- **The last WAL segment has to be archived before the restore**, or the move loses whatever was
  written in the final minute.

## Running several instances

Moving to a bigger machine scales up. The server can also scale out: several instances on one
database, behind a load balancer. One larger host handles a great deal, so measure before assuming
you need more.

Everything the instances must agree on is in Postgres: presence, rate limits, sync events (carried
between instances by `pg_notify`) and the state of shared terminal sessions. A shared terminal's
live connection stays on the instance that started it, and a participant who lands on another
instance is relayed to it over the internal listener on port `8081`. Periodic jobs take a database
lock, so two instances never run the same one at once.

What a setup with two or more instances needs:

- **A load balancer that checks `/ready`.** `/health` answers as long as the process runs, without
  touching the database, so use it only to tell whether the process is alive. `/ready` answers
  `503` while an instance cannot reach the database or its event listener, or is shutting down, so
  load balancers, readiness probes and orchestrators should all use `/ready`.
- **No buffering.** Sync streams (SSE) and shared terminals (WebSocket) must pass through as they
  arrive: flush immediately.
- **A short hold during restarts.** With one instance, or when all are restarting, the load
  balancer should hold or retry requests for a few seconds instead of failing them.
- **Port `8081` between instances, never published.** Only the other instances should reach it.
- **The same `JWT_SECRET` and `DATABASE_URL` everywhere.** The key that vouches for a relayed
  terminal is derived from `JWT_SECRET`, and is accepted only while the instances' clocks agree
  within 30 seconds.
- **`ALLOW_MULTIPLE_INSTANCES=true` on every instance.** Without it, a second server on the same
  database refuses to start.
- **`INTERNAL_URL` where needed.** Each instance tells the others to reach it on `INTERNAL_PORT` at
  the address it uses to reach the database. Set `INTERNAL_URL` on any instance the others cannot
  reach there.
- **`RATE_LIMIT_SHORT_SOURCE=postgres`**, so the per-minute limits are one budget across all
  instances rather than one per instance.
- **Enough database connections.** Postgres' `max_connections` (100 by default) must be at least the
  number of instances times `DATABASE_MAX_CONNECTIONS` (10 by default), plus room for backups and
  `psql`.

With Caddy, the load balancer part looks like this (the server repository's
[`Caddyfile`](https://github.com/VoltiusApp/server/blob/main/Caddyfile) is the one Voltius'
production runs):

```caddy
voltius.example.com {
    reverse_proxy server-a:8080 server-b:8080 {
        health_uri /ready
        health_interval 1s
        lb_try_duration 10s
        flush_interval -1
    }
}
```

`TRUSTED_PROXIES` on each instance must cover the load balancer's address, as with any
[reverse proxy](quickstart.md#behind-a-reverse-proxy). See [Environment](environment.md#several-instances)
for each variable.

When an instance restarts, the sync streams on it reconnect to another one. From the first app
release after 0.92.0, shared terminals do too; see
[Sharing → If the connection drops](../terminal/sharing.md#if-the-connection-drops). A session
whose host runs 0.92.0 or older ends when the instance holding it stops.
