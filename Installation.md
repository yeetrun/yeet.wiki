# Installation

This is a personal homelab setup. The install flow assumes:

- A Linux host with systemd and Tailscale connected to the same tailnet.
- SSH access to the host.
- Go toolchain on your workstation.

## Install yeet

From the repo root:

```bash
go build ./cmd/yeet
```

Or install globally:

```bash
go install ./cmd/yeet
```

## Install catch on a host

`yeet init` builds a `catch` binary for the remote OS/arch, copies it to the host, and installs it as a service.

```bash
yeet init root@<host>
```

Notes:

- If you pass a non-root user, yeet will run the install with sudo on the remote.
- The catch service runs as root.

## Docker requirements (internal registry)

Yeet’s internal registry expects Docker to use the containerd snapshotter so pushed images show up locally (no pull needed).
Ensure the host has this in `/etc/docker/daemon.json`:

```json
{
  "features": {
    "containerd-snapshotter": true
  }
}
```

Then restart Docker:

```bash
systemctl restart docker
```

## Manual catch install

If you want to install without yeet:

1) Build `catch` for the target architecture.
2) Copy it to the host.
3) Run `./catch install` on the host.

Example (from the repo root):

```bash
GOOS=linux GOARCH=amd64 go build -o catch ./cmd/catch
scp catch root@<host>:
ssh root@<host> ./catch install
```

## Catch flags and environment

See [[Catch-CLI]] for detailed flags. Common settings:

- `--data-dir` to control where state is stored on the host.
- `--tsnet-host` and `--rpc-port` for RPC connectivity.
- `YEET_CONTROL_URL` to set the Tailscale control URL.

## Client defaults

`yeet` stores prefs in `~/.yeet/prefs.json`. You can override at runtime with:

```bash
CATCH_HOST=<host> CATCH_RPC_PORT=<port> yeet status
```
