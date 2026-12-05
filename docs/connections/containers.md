---
icon: lucide/container
---

# Containers

![The Docker plugin panel listing containers running on a connected SSH host](../assets/screenshots/containers.png){ .voltius-shot }
/// caption
The Docker panel — containers on the connected host over the existing SSH channel, with start/stop/logs/exec per row.
///

Manage Docker containers, Kubernetes pods and Proxmox VE LXC containers from the right-side rail without leaving your terminal session.

## Where

Voltius exposes container management as plugin panels on any active session:

| Panel | Available when | Target |
| --- | --- | --- |
| **Docker** | Docker is available locally or on the connected SSH host | Docker daemon for the current session |
| **Kubernetes** | `kubectl` is installed locally or on the connected SSH host, with a current context | Pods of the cluster that `kubectl` reaches |
| **Proxmox** | Any SSH session; lists containers once the host is detected as Proxmox VE | LXC containers on that Proxmox node |

Docker works for both local terminals and SSH sessions. Remote Docker access uses the existing SSH channel, so you do not need to expose the Docker socket or switch Docker contexts.

The **Proxmox** panel manages containers through the connected host when it is a Proxmox VE node.

## Docker

| Action | How |
| --- | --- |
| Exec a shell in a container | Click **Open terminal** on the container's row |
| Start / stop / restart / pause | Use the row actions for the container |
| Tail logs | Open **Logs** for the container |
| Browse resources | Switch between **Containers**, **Images**, **Volumes**, **Networks**, and **Stacks** |
| Check image updates | Use the Images view update check |
| Update Compose stacks | Open **Stacks**, then run stack actions |

Exec terminals open as normal Voltius tabs, with the same split panes, broadcast, snippets, and terminal features as any other session.

!!! tip
    For remote hosts, no Docker context switching is needed — Voltius proxies Docker operations over the active SSH connection.

## Kubernetes

![The Kubernetes panel listing pods by namespace, one pod opened to show its containers' actions](../assets/screenshots/kubernetes.png){ .voltius-shot }
/// caption
The Kubernetes panel — pods grouped by namespace with their status, ready containers, restarts and age.
///

The **Kubernetes** panel uses the host's own `kubectl` and kubeconfig: it never reads or stores cluster credentials, and talks to no cluster directly. It works on an SSH host the same way as on this computer, and on the phone app.

| Action | How |
| --- | --- |
| See pods | Open the **Kubernetes** right-panel section; pods update live as they change |
| Filter by namespace | Pick one in the namespace list |
| Follow a container's logs | Open a pod, then **Logs** on the container |
| Logs before a restart | **Previous**, shown on containers that have restarted |
| Open a shell in a container | **Shell** on the container — bash where the image has it, sh otherwise |
| Delete a pod | **Delete pod**, then confirm. A Deployment or another controller starts a replacement |

Shells open as normal terminal tabs labeled `exec: <pod>/<container>`. On an SSH host they reconnect with the host, like Docker and LXC shells.

The panel lists the pods of the current kubectl context. If your account may not list pods in every namespace, it shows the context's namespace instead.

!!! note
    These are the only commands the panel runs: `kubectl config current-context`, `kubectl get pods` (once, then a `--watch-only` stream, listed again every five minutes), `kubectl logs`, `kubectl exec` and, after you confirm, `kubectl delete pod`.

## Proxmox LXC

The **Proxmox LXC** panel is focused on LXC container lifecycle and snapshot workflows.

| Action | How |
| --- | --- |
| View LXC containers | Open the **Proxmox** right-panel section |
| Start / stop / restart | Use the row actions for the LXC container |
| Open a shell | Click the terminal action on a running container |
| View snapshots | Click the snapshot action for a container |
| Create a snapshot | Enter a name, optionally add a description, then create |
| Roll back or delete snapshots | Use the actions in the snapshot list |

Shells opened from LXC containers are added as normal terminal tabs and are labeled with the container name.

!!! note
    Proxmox LXC management requires an SSH connection to a Proxmox VE host. If the active connection is not detected as Proxmox VE, the panel shows a "Proxmox VE not detected" state instead of listing containers.
