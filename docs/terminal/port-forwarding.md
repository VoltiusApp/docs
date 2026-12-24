---
icon: lucide/arrow-left-right
---

# Port forwarding

![The Ports panel listing active port forwards in a live SSH session](../assets/screenshots/port-forwarding.png){ .voltius-shot }
/// caption
The Ports panel: detected and manually created forwards, live. Type a port to forward one.
///

Three tunnel types, mapped to the OpenSSH equivalents.

## Tunnel types

=== "Local (`-L`)"

    **Open something from the SSH server on your machine.**

    `localhost:3000` on your computer → `127.0.0.1:3000` on the server.

    Use case: reach a service that only listens on the server's loopback.

=== "Remote (`-R`)"

    **Expose something from your machine on the SSH server.**

    The server listens on a port and forwards traffic back to you.

    Use case: share a local dev server with a teammate via a bastion.

=== "Dynamic (`-D`)"

    **SOCKS5 proxy on your machine.**

    Point a browser or app at `localhost:1080` to route all its traffic through the SSH server.

    Set **Who can connect** to **Network** and other devices can use your machine's address and that port as their proxy too.

    Use case: browse as if from inside the server's network.

## Detected ports

When a server starts listening on a port during an SSH session, Voltius notices it. **Settings → Port Forwarding → Detected ports** decides what happens next:

| Choice | What happens |
| --- | --- |
| **Ask** (default) | The port is listed under **Detected** in the **Ports** panel and a notification offers to forward it. Nothing opens until you choose **Forward**. Ports already open when you connect are listed without a notification |
| **Selected ports** | Ports on your **Ports to forward** list open automatically. The others are only listed |
| **All ports** | Every detected port opens automatically, except common system and database ports such as 22 and 5432 |
| **Off** | Voltius does not look for ports |

**Ports to forward** takes ports and ranges, separated by commas: `3000, 8000-8999`. A port you list opens even if **All ports** would skip it. Changes apply to connected hosts right away: switching to **Ask** or **Off**, or taking a port off the list, closes the ports that opened automatically. Saved rules and ports you forwarded yourself stay open.

A host can have its own choice, and its own list, in the **Advanced** part of its form. **Always forward on this host**, under the detected ports, sets that host to **All ports**. It is greyed out on team hosts, where it would change the setting for everyone; edit the host to do that.

### Pausing

With **Selected ports** or **All ports**, the pause button at the top of the **Ports** panel stops automatic forwarding on that host. You can also right-click the status bar, or on a phone use the row on the **Port Forwarding** page. Pausing closes the ports that opened automatically. Saved rules and ports you forwarded yourself stay open.

The pause lasts until you resume or close the host's last terminal. The status bar shows **paused** meanwhile.

## Creating a rule

**Port Forwarding** page → **+ New Rule**. The arrow next to it starts a **Local tunnel**, **Remote tunnel** or **Dynamic SOCKS proxy** directly.

![The rule editor for a local forward: the route from your computer through the SSH server to a service, with Who can connect set to Network](../assets/screenshots/port-forwarding-rule.png){ .voltius-shot }
/// caption
A rule is laid out as the route its traffic takes. The line under it says where traffic goes and gives the matching ssh command.
///

The **Route** section reads top to bottom, in the order traffic travels:

=== "Local"

    1. **Your computer**: **Listen on port** and **Who can connect**.
    2. **SSH server**: **Apply to** **All connections** or **Specific** ones.
    3. **Service**: the **Host** and **Port** to reach, as the server sees them. Leave the host on `127.0.0.1` for a service running on the server itself.

=== "Remote"

    1. **SSH server**: **Listen on port**, **Who can connect** and **Apply to**.
    2. **Your computer**: the **Host** and **Port** that receive the traffic.

=== "Dynamic"

    1. **Your computer**: **SOCKS proxy port** and **Who can connect**.
    2. **SSH server**: **Apply to**.
    3. **Any destination**: each app picks where it goes, and its traffic leaves from the server.

Under the route, one sentence says where traffic will go, followed by the equivalent `ssh` command with a copy button. With exactly one connection selected, the command names that host.

### Who can connect

This sets the address the tunnel listens on: on your computer for local and dynamic rules, on the SSH server for remote ones.

| Choice | Listens on | Who reaches it |
| --- | --- | --- |
| **This computer** (**Server only** for remote rules) | `127.0.0.1` | Only the machine that listens |
| **Network** | `0.0.0.0` | Any device that can reach that machine |
| **Custom** | The address you type, e.g. `192.168.1.2` | Devices that can reach that one address |

Changing a rule between **Remote** and the other two types puts this back on the private choice, because the listener moves to the other machine.

!!! warning "Anything but the first choice shares the tunnel"
    Other devices can then use it without signing in to anything: a shared SOCKS proxy has no password, and a shared local forward exposes the service behind it. A rule in a team vault listens the same way on every member's machine.

A **Custom** address has to belong to the machine that listens. For a remote rule the server also has to allow it (`GatewayPorts` in `sshd_config`).

## Running

Each rule card has a play/pause button (**Resume forwarding** / **Pause forwarding**) and a live status dot. Detected and ad-hoc forwards appear per host in the **Active session forwards** section at the top of the page.

A rule that cannot start turns red and says why on its row, for example **This computer has no address 192.168.1.2**. The same reason shows in the terminal's **Ports** panel. It stays until the next attempt.

!!! tip "Rules start automatically"
    Every rule comes up whenever an SSH session to a host in its scope connects. Use the card's pause button to stop a running rule.
