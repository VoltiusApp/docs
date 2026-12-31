---
icon: lucide/shield
---

# Roles & permissions

![The Roles panel: members with role badges on the left, a built-in role's permission matrix expanded on the right](../assets/screenshots/teams-roles.png){ .voltius-shot }
/// caption
Every member gets a role. Expand a built-in role to see exactly what it allows.
///

## Built-in roles (Teams)

| Role | What it can do |
| --- | --- |
| **Owner** | Everything, including billing and vault settings, and always sees every object. |
| **Manager** | Everything an Editor can, plus the audit log, inviting people and managing members and roles. |
| **Editor** | Add and change hosts, identities, keys, folders and snippets. |
| **Member** | Connect and see credentials, and edit snippets, but not change hosts or keys. |
| **Connect-only** | Open connections, without the app showing the credentials behind them (see [what View secrets protects](#what-view-secrets-protects)). |

## What View secrets protects

Without **View secrets**, the app doesn't show a password or private key to a member, but still uses it to connect. To do that, their device has to receive it. The app keeps it hidden, but someone technical could still get it, with a modified app or by rerouting connections on their own device. Treat **Connect** as trusting that person with the credential, and change the password when they leave.

The app also keeps a hidden credential where it is:

- Editing hosts, identities and keys needs **View secrets**. Without it, those edit permissions have no effect.
- Copying or moving an item with credentials out of a team vault needs **View secrets** and **Copy secrets**.
- An identity whose secrets are hidden can't be linked to another host. Hosts that already use it keep connecting.

## Business: granular permissions

Business adds three layers on top of the built-in roles. Per-member and per-object permissions use the same **Allow / Inherit / Deny** control.

### Custom roles

![The custom role builder with per-resource, per-action permission checkboxes](../assets/screenshots/teams-roles-custom.png){ .voltius-shot }
/// caption
Give a role a name and colour, then pick exactly the permissions it grants.
///

For example, a Deploy role that can view secrets and connect, but not copy secrets.

### Per-member permissions

Open a member and set Allow or Deny on any permission for that person only. A Deny always wins over what their roles grant.

### Per-object permissions

Every host, folder, snippet and port forward has a **Permissions** section (for keys and identities it's called **Who can use this key** / **Who can use this identity**); you see it if you have the Manage roles permission. Choose @everyone, a role or a member, then set Allow or Deny per permission.

- An object inside a folder is **synced** with the folder until you give it its own rules.
- Hiding a folder hides everything synced with it. An item with its own rules follows those rules instead.
- The owner and anyone with the Administrator permission always see and use every object.

## Check what someone can access

On Business, choose **View as** on a member, or **Preview as role** on a role card, to see the app as that person or role would. The preview is read-only: it cannot connect, edit or run anything as that member. Open an item to see why they can or cannot use it, with each rule listed in the order it applies. Edits you make in the **View as** side panel, for a member's access or a role's permissions, stay a draft and only apply when you press **Save**.

## Downgrading from Business

When a team drops below Business, everything Business **granted** stops and everything it **restricted** stays — nobody ever gets more access than they had:

- Custom roles grant nothing; members keep their built-in roles. A member whose only role is custom loses access until you give them a built-in role or upgrade.
- A member's allowed overrides are off; their denied overrides still apply.
- On objects with their own rules, allow rules are off and deny rules still apply. The team owner still sees everything.

![A locked Permissions section with the upgrade prompt](../assets/screenshots/teams-permissions-locked.png){ .voltius-shot }
/// caption
After a downgrade: allow rules are off, deny rules still apply, and the owner can upgrade or remove the rules.
///

You can remove rules (**Remove rules**, **Remove overrides**, removing a custom role from a member, or **Use team's** (or **Sync now** for an item in a folder) on an object) but not add or change them. Nothing is deleted: upgrading back to Business restores every rule. The team owner can upgrade from the same place.

Self-hosting? Update the server together with the app — an older server makes the app lock your team's permissions.
