---
icon: lucide/monitor
---

# Remote desktop (RDP and VNC)

![An RDP host open in a tab, with the remote desktop toolbar](../assets/screenshots/connections-remote-desktop.png){ .voltius-shot }
/// caption
A Windows server over RDP, in a tab next to an SSH session.
///

See and control the screen of another computer. Use RDP for Windows, and VNC for Linux desktops and macOS Screen Sharing. Both are built in: there is nothing else to install.

## Add a host

**New Host**, then pick **RDP (remote desktop)** or **VNC (remote desktop)** in **Protocol**.

![The connection form for an RDP host](../assets/screenshots/connections-remote-desktop-form.png){ .voltius-shot }
/// caption
An RDP host in the connection form.
///

| Field | Default |
| --- | --- |
| **Host / IP** | hostname or IP |
| **Port** | `3389` (RDP), `5900` (VNC) |
| **Username** / **Password** | empty, or pick a **Keychain Identity** |
| **Domain** (RDP, optional) | empty for a local account; set it for a domain account, such as `CORP` or `corp.example.com` |
| **Domain controller (KDC)** (RDP, optional) | the KDC for Kerberos sign-in, as `host` or `host:port`; leave empty to find it from the domain |
| **RD Gateway** (RDP, optional) | empty to connect directly; otherwise the gateway's address, on port 443 unless you add `:port` |
| **Gateway sign-in** (RDP) | the same as the host, or pick a **Keychain Identity** |
| **View only** | off |

- **Username** is optional for VNC. On a Mac, use the account name you sign in with.
- **View only** opens the desktop without sending keyboard, mouse or clipboard. The tab's toolbar can turn it off.
- **Hosts Chaining**, **Port Knocking**, **Wake-on-LAN** and **Proxy** work as for SSH hosts. See [Jump hosts](jump-hosts.md). With an RD Gateway, hosts chaining, port knocking and the proxy don't apply: Voltius connects to the gateway directly.

The host saves in your vault like any other: folders, tags, sync and team vaults included. Double-click the card to open it in a tab. Desktops go in [split panes](../terminal/panes.md) like terminals.

To open a desktop without saving a host, type `rdp://host` or `vnc://host:5901` in the **Jump to...** bar (++ctrl+k++). The port is optional.

## Security

**RDP** always uses TLS. When the server asks for it, Voltius signs in with NLA (CredSSP). Servers that only offer standard RDP security, without TLS, are refused.

NLA uses Kerberos when the host has a domain and its domain controller answers, and NTLM otherwise:

- Voltius uses the **Domain controller (KDC)** field when it is set. When it is empty, it looks the KDC up from the domain (or the `DOMAIN\user` / `user@domain` part of the username): `krb5.conf` or the Windows registry first, then DNS `_kerberos._tcp` records. Use the full domain name, such as `corp.example.com`, for the DNS lookup to work.
- Android does not look up the KDC. Fill in the field to use Kerberos for the host, otherwise the sign-in uses NTLM. The sign-in to an RD Gateway always uses NTLM there.
- On Linux, signing in to an RD Gateway, or to a host in another domain than the user's, uses Kerberos only when `krb5.conf` lists the KDCs. Otherwise it uses NTLM.
- Kerberos traffic goes through the host's jump hosts or proxy, like the desktop connection, unless an RD Gateway is set. The DNS lookup runs on your device, so behind a jump host fill in the KDC field.
- A KDC typed in the field that does not answer stops the connection with an error. A KDC found by lookup that does not answer means NTLM.
- When Kerberos sign-in fails after the KDC answered, for example because the host name is not the computer's name in the domain or the clocks differ by more than 5 minutes, Voltius connects again with NTLM.
- Hosts reached by IP address always use NTLM, as Windows does. Use the host name to sign in with Kerberos.
- KDC proxy URLs (Kerberos over HTTPS) are not supported.

**VNC** uses VeNCrypt with TLS when the server offers it. Otherwise it signs in without encryption:

| Sign-in | Encrypted | Used for |
| --- | --- | --- |
| VeNCrypt with X.509 TLS | yes | servers set up with a certificate |
| Apple Remote Desktop | no | macOS Screen Sharing (needs **Username**) |
| VNC password | no | most VNC servers |
| None | no | servers with no password |

The first time Voltius sees a host's certificate, it pins it in [Known hosts](../keychain/known-hosts.md), like an SSH host key. If the certificate later changes, the connection stops on a **CERTIFICATE CHANGED** screen with **Replace**, **Add as new** and **Abort**. Once a VNC host's certificate is pinned, Voltius also refuses to connect if the server stops offering encryption.

!!! warning "Plain VNC is not encrypted"
    Without TLS, anyone on the network can see the screen and your keystrokes, and can attack the password. Voltius shows a warning above the desktop. Reach the host through a [jump host](jump-hosts.md) to tunnel it over SSH: the warning does not show then.

## Toolbar

| Button | What it does |
| --- | --- |
| **Ctrl+Alt+Del** | sends Ctrl+Alt+Del to the remote computer |
| **Super key** | presses the Windows (Super) key on the remote computer |
| **Fit** | scales the desktop to fit the tab |
| **1:1** | actual size; scroll to see the rest |
| **Resize** | resizes the remote desktop to fit the tab. Only shown when the server supports it |
| **View only** | watch the screen without sending keyboard, mouse or clipboard |
| **Files** (RDP) | shows the files copied on the remote computer, and sends yours |
| **Full screen** | the desktop fills the screen |
| **Disconnect** | closes the session |

A tab you are not looking at stops drawing until you come back to it.

## Clipboard and keyboard

- **Clipboard**: text, both ways. Copy on one side, paste on the other.
- **Files** (RDP): copy them on the remote computer, then get them from **Files** in the toolbar. To send local files, drop them on the desktop, or use **Send files…** and paste on the remote computer. Copying local files with Ctrl+C does not send them. Phones can send files but not folders.
- **Keyboard**: Voltius sends the physical keys, so your local layout does not matter and AltGr works. Held keys repeat.
- **Caps Lock, Num Lock, Scroll Lock** follow your keyboard each time the desktop gets focus.

## Phones and tablets

![A remote desktop on a phone, with the keys row and the System drawer open](../assets/screenshots/connections-remote-desktop-mobile.png){ .voltius-shot style="max-width: 560px" }
/// caption
On a phone: the keys row under the desktop, and the drawer's System tab.
///

Touch works like a map: the desktop zooms and pans under your fingers.

| Gesture | Action |
| --- | --- |
| Tap | click |
| Two taps | double click |
| Swipe with one finger | pan the zoomed view |
| Pinch | zoom |
| Long press, then move | drag |
| Long press, or two-finger tap | right click |
| Swipe with two fingers | scroll |

The **Keyboard** button in the toolbar opens the on-screen keyboard. Under the desktop, a keys row holds:

- **Ctrl**, **Alt** and **Shift**: tap once for the next key, double tap to lock.
- **Win**, **Esc**, **Tab** and the arrows. Swipe up on an arrow for Home, End, PgUp or PgDn.
- The drawer button, with three tabs: **Nav** keys, **Fn** (F1 to F12) and **System** (Win, Ctrl+Alt+Del, Ctrl+Shift+Esc, Alt+Tab, Alt+F4, PrtSc).

With a hardware keyboard connected, the keys row and drawer are hidden.

## Not supported yet

- **RDP**: H.264 (AVC) graphics, audio, images through the clipboard, drive redirection, multiple monitors and KDC proxies.
- **VNC**: copying files. The clipboard is text only.
