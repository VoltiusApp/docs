---
icon: lucide/building
---

# Deploy in an organization

This page is for the IT or security team that installs Voltius on company computers and phones. It shows how to point every install at your own server, lock settings, and check what users can still change.

The details live in two reference pages: [Machine policy](../reference/machine-policy.md) and [Command line](../reference/cli.md). This page ties them together.

!!! info "Plans"
    Machine policy, the macOS configuration profile and MDM configuration on Android and iOS are free. They work with Voltius Cloud and with a [self-hosted server](../self-hosting/index.md). [Enrolment tokens](../teams/enrollment-tokens.md) and [team policy](../teams/team-policy.md) need the Business plan. A self-hosted server counts as Business.

## How the layers fit

| Layer | Set by | Applies to |
|---|---|---|
| Machine policy | `policy.json`, a macOS configuration profile, or Android and iOS MDM | Every account on that device |
| Team policy | A team admin, in **Members → Security → Device policy** | The team's members while that team's account is active. On an [enrolled machine](../teams/enrollment-tokens.md#team-policy-on-enrolled-machines), every account |
| User settings | The user, in Settings | That user |

For each setting, a lock in the machine policy wins. A team policy can only tighten it, never loosen it. Then comes the user's own value, then the machine default, then Voltius's built-in value. See [Precedence](../teams/team-policy.md#precedence).

## Rollout

1. Run your server. See [Quickstart](../self-hosting/quickstart.md). Skip this step to use Voltius Cloud.
2. Install Voltius on each machine. See [Install](../getting-started/install.md). Check that `voltius-cli` is on the PATH: see [Getting `voltius-cli` on your PATH](../reference/cli.md#getting-voltius-cli-on-your-path). The Microsoft Store and Flatpak builds don't include it.
3. Write the machine policy. Start from the [example](#example-a-locked-down-company) below.
4. Optional: enrol the machines in your team, so the team policy applies to every account on them. See [Enrol machines in your team](#enrol-machines-in-your-team).
5. Optional: set a [team policy](../teams/team-policy.md) for settings that should follow people on every device.
6. Phones, tablets and MDM-managed Macs: push the configuration from your MDM. See [MDM](#mdm-managed-devices).
7. Check the result on one machine with `voltius-cli policy show`.

## Where the policy lives

| Platform | Source | Who can change it | What Voltius checks |
|---|---|---|---|
| Windows | `%ProgramData%\Voltius\policy.json` | Administrators and SYSTEM | Owner and access list of the file and its folder |
| macOS | `/Library/Application Support/Voltius/policy.json` | root | Nothing |
| macOS | Configuration profile, domain `com.voltius.app` | Your MDM | Owner and mode of the profile file |
| Linux | `/etc/voltius/policy.json` | root | Nothing |
| Android | Managed configuration from your EMM | Your EMM | Set by the device or work-profile owner only |
| iOS, iPadOS | Managed App Configuration from your MDM | Your MDM | Set by the MDM only |

`voltius-cli policy path` prints the file's path.

**Windows.** Voltius reads `policy.json` only when the file and its folder are owned by SYSTEM, Administrators or TrustedInstaller, and no one else has write access. It also ignores the file if it, or its folder, is a link. Write the file with `voltius-cli`, never by copying it into the folder. `voltius-cli` sets the folder to full control for SYSTEM and Administrators and read-only for Users. If the folder already exists and a standard user owns it, `voltius-cli` renames it to `Voltius.untrusted-<timestamp>` and creates a new one.

**macOS and Linux.** Voltius does not check who owns `policy.json`. It relies on the folder's permissions. `voltius-cli` writes the file with mode `0644`. Keep the folder owned by root and not writable by anyone else.

**macOS configuration profile.** Voltius reads `/Library/Managed Preferences/com.voltius.app.plist` only when the file and its folder are owned by root and not writable by group or others. Assign the profile to devices: a user-scoped profile is ignored.

!!! warning "Not tamper-proof"
    Machine policy stops accidental changes and keeps a fleet consistent. Someone who is an administrator of their own computer can edit or remove it.

A broken file never stops Voltius from starting. If the file can't be read at all, none of it applies and users see a notice. If only some keys are wrong, the rest still applies.

## File format

```json
{
  "version": 1,
  "policy":   { "server.url": "https://voltius.example.com" },
  "defaults": { "appSettings.timeFormat": "24h" }
}
```

- `version` is `1`. A file with a higher version still loads. Voltius applies the keys it knows and reports the rest.
- `policy` holds **enforced** settings. A fixed value locks the setting: the control is disabled and a sync from another device can't change it. A `{"$range": {...}}` value limits it instead: users still choose, but only inside the range. See [Ranges](../reference/machine-policy.md#ranges).
- `defaults` holds **starting values**. Each one applies once for each user who hasn't set that key on this computer. After that, the user's choice stands. Some keys have no default: the **Default** column in [All keys](#all-keys) says which. `voltius-cli` warns when you set a default it won't apply.

Voltius ignores keys it doesn't know, so a newer file still works on an older Voltius. `voltius-cli policy check` reports them, along with wrong types and values out of range.

## Example: a locked-down company

This file pins a self-hosted server, refuses every other server, turns off plugin installs, the `~/.ssh/config` import and update checks, and makes the app lock after at most 15 minutes.

```json
{
  "version": 1,
  "policy": {
    "server.url": "https://voltius.example.com",
    "server.allowOther": false,
    "plugins.allowInstall": false,
    "sshConfig.import": false,
    "security.lockTimeoutMinutes": { "$range": { "max": 15 } },
    "security.lockAction": "vault",
    "security.systemAuthRequireTpm": true,
    "appSettings.toggles.mcp-server": false,
    "appSettings.toggles.plugin-install-review": true,
    "appSettings.detachedTtlHours": { "$range": { "max": 24 } },
    "updates.check": false
  },
  "defaults": {
    "appSettings.timeFormat": "24h"
  }
}
```

| Line | Effect |
|---|---|
| `server.url` | Every sign-in and sign-up goes to your server |
| `server.allowOther: false` | Accounts on any other server, Voltius Cloud included, are refused |
| `plugins.allowInstall: false` | Users can't install plugins. Add `plugins.install` to push the ones you approve |
| `sshConfig.import: false` | Hosts are not imported from `~/.ssh/config` |
| `security.lockTimeoutMinutes` | The app locks after 15 minutes at most. Users may pick a shorter time |
| `security.lockAction: "vault"` | Locking locks the vault |
| `security.systemAuthRequireTpm` | On Windows, Windows Hello unlock needs a TPM-backed key |
| `appSettings.toggles.mcp-server: false` | The [MCP server](../integrations/mcp.md) stays off |
| `appSettings.toggles.plugin-install-review: true` | Users always see a plugin's permissions before it installs |
| `appSettings.detachedTtlHours` | Detached terminal sessions close after 24 hours at most |
| `updates.check: false` | Voltius never contacts the update service. You deploy new versions yourself |
| `defaults` | 24-hour clock to start with. Users may change it |

Check the file, then install it as the machine policy. `--replace` makes the machine file exactly this file:

```sh
voltius-cli policy check ./policy.json
sudo voltius-cli policy import --replace ./policy.json
sudo voltius-cli policy show
```

On Windows, run the same commands without `sudo` in a terminal opened as Administrator.

Restart Voltius after the first install. The `server.*` keys apply at the next launch. Other keys apply when the Voltius window regains focus. For Ansible playbooks, see [Ansible](../reference/machine-policy.md#ansible).

## Pin the server

```sh
sudo voltius-cli server set https://voltius.example.com --lock
sudo voltius-cli policy set server.allowOther false
```

`server set --lock` writes `server.url` into the machine policy. Restart Voltius afterwards.

- With `server.url` locked, the server field in the app is read-only and every new sign-in goes to that server. `voltius-cli login` refuses any other server.
- `server.url` alone does not remove accounts a user already saved on another server. `server.allowOther: false` refuses them. They show *This server isn't allowed by your organization*.
- `server set --defaults` only pre-fills the server. Users can change it.
- Local accounts, which have no server, are always allowed. No key turns them off.
- When your server moves to a new address, list the old one in `server.previousUrls`. See [Moving the server](../reference/machine-policy.md#moving-the-server).

## Enrol machines in your team

An enrolment token makes Voltius ask people on the machine to sign in to your team, and puts every account on the machine under the team policy.

```sh
sudo voltius-cli enroll "vte1.…"
sudo voltius-cli enroll --show
```

The token must come from the server that `server.url` locks, or `enroll` refuses it. See [Enrol a fleet](../teams/enrollment-tokens.md#enrol-a-fleet) for creating the token, Ansible and image builds.

## MDM-managed devices

| Device | Mechanism | Details |
|---|---|---|
| Android | Managed configuration (app restrictions) | [Android](../reference/machine-policy.md#android-managed-configurations) |
| iPhone, iPad | Managed App Configuration, bundle id `app.voltius` | [iOS and iPadOS](../reference/machine-policy.md#ios-and-ipados-managed-app-configuration) |
| Mac | Configuration profile, domain `com.voltius.app` | [macOS](../reference/machine-policy.md#macos-configuration-profile) |

All three take the same four keys: `server_url`, `server_allow_other`, `enrollment_token`, and `policy`, which holds a whole `policy.json` document as text. So any key on this page can be set through MDM. Android and iOS report problems back to the MDM console as app feedback.

There is no Windows MDM channel and no Group Policy template. On Windows, deploy the policy by running `voltius-cli` from your software deployment tool.

## `voltius-cli` for administrators

Commands that write the machine policy need root (`sudo`) or Administrator.

| Command | What it does |
|---|---|
| `policy set <key> <value>` | Lock a setting. Add `--defaults` for a starting value instead |
| `policy set <key> --min <n> --max <n> --allow <value>` | Limit a setting to a range |
| `policy unset <key>` | Remove a key |
| `policy check [file]` | Validate a file, or the machine file |
| `policy import <file> [--replace]` | Merge a file in, or replace the machine file. Nothing is written if the file has a problem |
| `policy show` | Each setting's effective value and where it comes from |
| `policy export` / `policy path` | Print the machine file, or its path |
| `server show` | The server URL and where it comes from |
| `server set <url> --lock` / `--defaults` | Lock or pre-fill the server for every user |
| `enroll <token>` / `--show` / `--remove` | Enrol the machine in a team, show it, or remove it |
| `plugins install <id> --lock` | Install a plugin for every user and lock it. `enable`, `disable` and `remove` work the same way. `--defaults` applies the change once |
| `plugins list` | Installed plugins, with the organization's policy for each |

`login`, `logout` and `whoami` act on the current user's own Voltius and refuse to run as root or SYSTEM. Run them as the person who uses the computer.

Add `--json` for scripts. Exit code `3` means a validation error or a locked setting, and `4` means the command needs root or Administrator. See [Exit codes](../reference/cli.md#exit-codes) and the full [command reference](../reference/cli.md#commands).

## What users see

- **A locked setting** shows *Managed by your organization*, or *Managed by* and the team name for a team policy. The control is disabled.
- **A range** keeps the control editable. Options outside the range are greyed out, and a line says the limit, for example *Your organization allows up to 24*.
- **Plugins** pushed with `plugins.install` carry an **Organization** badge and can't be removed. With `plugins.allowInstall` off, the Browse tab says *Your organization has turned off installing plugins.*
- **A pinned server** shows as read-only on the sign-in screen. A refused server shows *This server isn't allowed by your organization*.
- **An enrolled machine** shows **Sign in to** and your team's name on first launch. See [What people see](../teams/enrollment-tokens.md#what-people-see).
- **A policy problem** shows a notice: the file couldn't be read, the file was ignored because standard users can change it, or some keys have problems and the rest still applies.
- **The command line** refuses to change a locked setting: `voltius-cli config set` exits `3` and says the key is locked by your organization's policy.

Some settings have extra rules when locked, such as the proxy and keyword rules. See [Locked settings in the app](../reference/machine-policy.md#locked-settings-in-the-app).

## All keys

This is every key Voltius knows. `voltius-cli policy show --json` lists them too.

- **Lock**: `Yes` if the key can go under `policy`. `Lock only` means it can't be a default. `Adds` means a lock adds to the user's own value instead of replacing it. `No` means it can only be a default.
- **Default**: `Yes` if Voltius applies the key under `defaults`. Under `defaults`, a `No` key is saved but ignored.
- **Range**: the `$range` fields the key accepts. An empty cell means no range.

### Server and enrolment

| Key | Type | Lock | Default | Range | Effect |
|---|---|---|---|---|---|
| `server.url` | string | Yes | Yes |  | Sync server, an absolute `http` or `https` URL. Locked: every sign-in and sign-up goes to this server and the server field is read-only. Default: pre-fills the server field |
| `server.allowOther` | bool | Yes | No |  | `false`, together with a locked `server.url`: accounts on any other server are refused, including saved accounts and enrolment links. Scheme, host, port and path must match |
| `server.previousUrls` | list of strings | Yes | No |  | Old addresses of `server.url`. Accounts on them move to `server.url` at the next launch. See [Moving the server](../reference/machine-policy.md#moving-the-server) |
| `enrollment.token` | string | Lock only | No |  | An [enrolment token](../teams/enrollment-tokens.md). Write it with `voltius-cli enroll`. Puts every account on the machine under the team's policy |

### Plugins

| Key | Type | Lock | Default | Range | Effect |
|---|---|---|---|---|---|
| `plugins.install` | list of strings | Yes | Yes |  | Plugin ids. Locked: installed and can't be removed. Default: installed once, users may remove them |
| `plugins.enabled` | list of strings | Yes | Yes |  | Plugin ids turned on. Locked: users can't turn them off. Default: turned on once |
| `plugins.disabled` | list of strings | Yes | Yes |  | Plugin ids turned off. Locked: users can't turn them on. Default: turned off once |
| `plugins.allowInstall` | bool | Yes | No |  | `false`: users can only install plugins listed in `plugins.install`, from the catalogue or from a file. Updates of installed plugins still work |
| `appSettings.plugins.overrides` | object | No | Yes |  | The user's map of enabled plugins. Defaults only: to lock a plugin on or off, use `plugins.enabled` and `plugins.disabled` |

### Security

| Key | Type | Lock | Default | Range | Effect |
|---|---|---|---|---|---|
| `security.lockTimeoutMinutes` | number | Yes | No | `min`, `max`, `allowed` | App lock timeout in minutes: `0` (immediately), `5`, `15`, `30`, `60` or `240`. A range with `max` also applies to users who chose never |
| `security.lockAction` | string | Yes | No | `allowed` | What the app lock does: `vault` locks the vault, `screen` locks the screen |
| `security.systemAuthRequireTpm` | bool | Yes | No |  | `true`: on Windows, unlocking with Windows Hello needs a key held by the TPM. A Hello key kept in software is refused. No effect on other platforms |
| `sshConfig.import` | bool | Yes | No |  | `false` turns off the `~/.ssh/config` import and hides its first-run prompt. `true` only stops users from turning it off once it is on |

### Updates

Desktop only. Both keys are machine-only: a team policy can't set them.

| Key | Type | Lock | Default | Range | Effect |
|---|---|---|---|---|---|
| `updates.check` | bool | Yes | No |  | `false`: Voltius never asks the update service for a new version. No check at launch or every 4 hours, and the "Check for update" buttons are greyed out. Deploy new versions with your own tools |
| `updates.autoDownload` | bool | Yes | No |  | Locks the "Auto-download updates" switch on or off |

### Connections and terminal

| Key | Type | Lock | Default | Range | Effect |
|---|---|---|---|---|---|
| `appSettings.proxy` | object | Yes | Yes |  | Global proxy: `mode` (`none`, `system`, `socks5`, `http`, `https`), plus `host` and `port` unless the mode is `none` or `system`. Optional `username`. Never a password. A lock also applies to every host |
| `appSettings.authTimeoutSecs` | number | Yes | Yes | `min`, `max` | SSH authentication timeout in seconds, 5 to 600. A lock or range also applies to hosts that set their own timeout |
| `appSettings.keepalivePreset` | string | Yes | Yes | `allowed` | `fast`, `balanced`, `tolerant` or `off`. A lock or range also applies to hosts that set their own preset |
| `appSettings.detectedPorts` | string | Yes | Yes | `allowed` | What happens to [ports a server opens](../terminal/port-forwarding.md#detected-ports): `ask`, `selected`, `auto` (all ports) or `off`. A lock or range also applies to hosts that set their own choice |
| `appSettings.forwardPorts` | string | Yes | Yes |  | Ports that `selected` forwards, for example `3000, 8000-8999`. A lock also applies to hosts that set their own list |
| `appSettings.detachedTtlHours` | number | Yes | Yes | `min`, `max`, `allowed` | How long an idle detached session lives: `1`, `6`, `12`, `24`, `72` or `168` hours. A lock or range forces session expiry on |
| `appSettings.terminal.preferredShell` | string | Yes | Yes | `allowed` | Default shell for local terminals, a path or a name. `allowed` is a list of shells. Desktop only |
| `appSettings.terminal.cursorStyle` | string | Yes | Yes | `allowed` | `bar`, `block` or `underline` |
| `appSettings.terminal.keywordRules` | object | Adds | Yes |  | Keyword highlight rules: `id`, `color` (an ANSI colour name such as `red` or `brightYellow`), `words`, optional `enabled`. At most 20 rules, 50 words a rule, 64 characters a word. A lock adds the rules above the user's own and forces keyword highlighting on |
| `appSettings.terminal.extraKeys` | object | No | Yes |  | The extra keys row on mobile. Defaults only, it can't be locked |
| `appSettings.sftp.autoRefreshIntervalMs` | number | Yes | Yes | `min`, `max` | SFTP refresh interval in milliseconds, at least 500 |

### Interface

| Key | Type | Lock | Default | Range | Effect |
|---|---|---|---|---|---|
| `appSettings.locale` | string | Yes | Yes | `allowed` | Interface language: `en`, `de`, `fr`, `ru`, `zh`, `zh-TW`, `tr`, `cs`, `pt`, `pt-BR`, `pt-PT`, `ja` |
| `appSettings.timeFormat` | string | Yes | Yes | `allowed` | `auto`, `12h` or `24h` |
| `themes.location` | object | Yes | Yes |  | `{"lat": 48.85, "lng": 2.35}`, used for sunrise and sunset themes. Optional `label` |

### Switches

Every on/off switch in Settings is a bool key. Each can be locked, set as a default, and has no range.

| Key | Setting | Built-in value |
|---|---|---|
| `appSettings.toggles.cursor-blink` | Cursor blink | On |
| `appSettings.toggles.scroll-minimap` | Scroll minimap | On |
| `appSettings.toggles.select-to-copy` | Select to copy | On |
| `appSettings.toggles.drag-selects-text` | Drag selects text | On |
| `appSettings.toggles.group-tabs-by-host` | Group tabs by host | Off |
| `appSettings.toggles.database-compact-rows` | Compact table rows | Off |
| `appSettings.toggles.database-alternate-rows` | Alternate row colors | On |
| `appSettings.toggles.ignore-bracketed-paste` | Plain paste (no bracketed paste) | Off |
| `appSettings.toggles.command-history` | Command history | On |
| `appSettings.toggles.paste-image-as-path` | Paste images as a file path | On |
| `appSettings.toggles.volume-down-ctrl` | Use Volume Down as Ctrl (Android) | Off |
| `appSettings.toggles.keyword-highlight` | Keyword highlighting | On |
| `appSettings.toggles.auto-forward` | Replaced by `appSettings.detectedPorts`. `true` still means `auto` and `false` means `off` | None |
| `appSettings.toggles.forwarding-notifications` | Port forwarding notifications | Off |
| `appSettings.toggles.sftp-tar` | SFTP tar acceleration | On |
| `appSettings.toggles.sftp-autorefresh` | SFTP auto-refresh | On |
| `appSettings.toggles.reachability` | Reachability check | On |
| `appSettings.toggles.team-presence` | Team presence | On |
| `appSettings.toggles.shell-integration` | Shell integration | On |
| `appSettings.toggles.persistent-sessions` | Persistent sessions | On |
| `appSettings.toggles.tmux-auto-update` | Update Voltius's tmux automatically | On |
| `appSettings.toggles.detached-session-ttl` | Close idle detached sessions | On |
| `appSettings.toggles.restore-workspace` | Restore workspace on launch | On |
| `appSettings.toggles.cross-device-sessions` | Cross-device sessions | On |
| `appSettings.toggles.changelog-popup` | Show what's new after updates | On |
| `appSettings.toggles.plugin-install-review` | Review permissions before installing plugins | On |
| `appSettings.toggles.mcp-server` | MCP server | Off |
| `appSettings.toggles.password-manager-changes` | Report changes from password managers | On |

### Sync

These bool keys choose what syncs between the user's devices. `false` keeps it on the device, `true` syncs it. They can be locked but have no default and no range.

| Key | What it syncs |
|---|---|
| `sync.types.connection` | Hosts: SSH connections |
| `sync.types.identity` | Identities: Usernames and credentials |
| `sync.types.key` | SSH Keys: Key pairs stored in keychain |
| `sync.types.folder` | Folders: Folder structure for organizing objects |
| `sync.types.snippet` | Snippets: Saved commands and scripts |
| `sync.types.port-forwarding-rule` | Port Forwarding: Saved tunnel rules |
| `sync.types.plugin` | Plugins: Installed plugins |
| `sync.domains.themes` | Themes: Active theme and custom themes |
| `sync.domains.uiPreferences` | Interface: Scale, layouts and sort order |
| `sync.domains.shortcuts` | Shortcuts: Keyboard overrides |
| `sync.domains.appSettings` | App settings: Terminal, SFTP, plugins, language |
| `sync.domains.recentPeople` | Recent people: Who you have invited lately |
| `sync.domains.sftpPairs` | SFTP pairs: Saved pairs of hosts and folders |
| `sync.settings.<key>` | One setting. `<key>` is any `appSettings.*` key or `themes.location` from the tables above, for example `sync.settings.appSettings.proxy` |

## What policy does not cover

- No key blocks local accounts, which have no server.
- No key turns off [local network sync](../sync/local-network.md).
- On macOS and Linux, Voltius does not check the owner of `policy.json`. Protect it with file permissions.
- Some keys can't be set as a default: `server.allowOther`, `server.previousUrls`, `plugins.allowInstall`, `sshConfig.import`, the `security.*` keys, the `updates.*` keys and the sync keys. Put them under `policy`.
- Sync providers such as GitHub Gist are plugins. `plugins.allowInstall: false` stops users adding one. If one is already installed, list its id in `plugins.disabled`.
