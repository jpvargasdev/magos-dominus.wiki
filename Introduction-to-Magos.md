Welcome to the intro guide to Magos Dominus (A.K.A Magos), this guide is the best place to start with Magos.

### What is Magos Dominus

**Magos Dominus** is a Lightweight, self-contained GitOps daemon designed for homelab and edge environments.

It automates container deployments from a Git repository -- watching for new image tags, decrypting secrets, and reconciling system state using rootless Podman.

### Philosophy

Magos Dominus follows three guiding principles:
1. Simplicity over sprawl - The daemon runs as a single binary with minimal dependencies.
2. Reproducibility through Git - Your repository is the source of truth. Changes to configurations or images automatically reconcile on the host.
3. Rootless by design - Magos runs entirely in user space via systemd --user, Podman, Docker, LXContainer, Sops - No privileged access required.

### System Overview

The diagram below illustrates the high-level data flow inside Magos Dominus:

<img width="1001" height="701" alt="Screenshot 2025-10-22 at 10 44 12" src="https://github.com/user-attachments/assets/0551f9fd-b300-47da-8a22-001224e00cf2" />


Flow summary:
1. The Daemon initializes and spawns the Watcher.
2. The Watcher monitors both the Git repository and container registry for new versions or config updates.
3. When a change is detected, it sends an event back to the Daemon.
4. The Daemon triggers a Reconcile operation.
5. Reconcile clones the repo, decrypts secrets with SOPS, and applies stack updates through Podman Compose.


### Why Rootless?
Running rootless makes Magos ideal for:
* Homelabs and personal servers – no need for sudo or root systemd units.
* Security isolation – Podman userspaces are sandboxed per-user.
* Portability – easily move between devices or VMs without reconfiguration.


### Example Workflow

``` bash
# 1. Place your .env for configuration, Age keys for encryption, github action pem for authentication
mkdir -p ~/.local/share/magos
cp .env ~/.local/share/magos/.env
cp sops/keys.txt sops/keys.txt
cp github_app.pem ~/.local/share/magos/

# 2. Enable the systemd service
systemctl --user enable --now magos.service

# 3. Watch it running and reconcile!
journalctl --user -fu magos
```

