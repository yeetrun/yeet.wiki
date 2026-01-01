# yeet CLI

This is the client-side command reference. Most commands are forwarded to catch.

## Global flags

- `--host=<host>`: target host (overrides prefs).
- `--rpc-port=<port>`: target RPC port (overrides prefs).
- `--service=<svc>`: force the service name.

## Commands

Note: Binary payloads uploaded by `run`, `stage`, and `cron` are zstd-compressed; catch auto-decompresses on receipt.

### `yeet init [REMOTE]`

Install or update catch on a remote host via SSH.

```bash
yeet init root@<host>
```

If omitted, `init` uses the current `CATCH_HOST` value.

### `yeet run <svc> <file-or-image> [-- <args...>]`

Install or update a service based on the payload:

- Binary or script -> systemd service
- Docker Compose file -> docker compose service
- TypeScript or Python file -> systemd service using a container runtime
- Docker image ref (`nginx:latest`, `ghcr.io/org/app:latest`) -> pulled on the catch host and installed
- `Dockerfile` -> built locally for the remote platform, pushed to the internal registry, then installed

Examples:

```bash
yeet run <svc> ./compose.yml --net=svc,ts --ts-tags=tag:app
yeet run --pull <svc> ./compose.yml
yeet run <svc> ./Dockerfile
yeet run <svc> ./bin/<svc> -- --app-flag value
yeet run <svc> ghcr.io/org/app:latest
```

If you want to run a local image instead of pulling from a registry, use `yeet docker push --run`:

```bash
yeet docker push <svc> <local-image>:<tag> --run
```

Run flags:

- `--pull`: for docker compose/image payloads, pull latest images on deploy. Without this, `run` reuses existing images.
- `--net=<list>`: network modes (`ts`, `svc`, `lan`). Comma-separated.
- `--ts-ver=<ver>`: tailscale version for service netns.
- `--ts-exit=<node>`: tailscale exit node.
- `--ts-tags=<tag>`: tailscale tags (repeatable or comma-separated).
- `--ts-auth-key=<key>`: tailscale auth key for service netns.
- `--macvlan-parent=<iface>`: parent interface for `lan`.
- `--macvlan-vlan=<vlan>`: VLAN id for `lan`.
- `--macvlan-mac=<mac>`: MAC address for `lan`.
- `--restart=<bool>`: currently unused.

For compose services, `yeet docker update <svc>` also pulls and recreates containers.

### `yeet stage <svc> [args...]`

Stage a change without installing it yet.

Examples:

```bash
yeet stage <svc> ./bin/<svc>
yeet stage <svc> --net=ts --ts-tags=tag:app
yeet stage <svc> show
yeet stage <svc> show --env
yeet stage <svc> commit
```

Notes:

- `stage show` prints the staged config or env.
- `stage clear` is not implemented.
- `stage commit` applies the staged version.

Stage flags match `run` flags (see above), plus:

- `--env`: show staged env when used with `stage show`.

### `yeet copy <svc> <file> <dest>`

Copy a local file to a service.

Destinations:

- `env` writes the service env file.
- `data/<path>` writes under the service data dir.

Examples:

```bash
yeet copy <svc> ./app.env env
yeet copy <svc> ./config.yml data/config.yml
```

### `yeet cron <svc> <file> "<expr>" [-- <args...>]`

Install a cron job from a file. The cron expression must have 5 fields.

```bash
yeet cron <svc> ./job.sh "0 9 * * *" -- --job-arg foo
```

### `yeet logs <svc> [-f] [-n <lines>]`

Tail service logs.

- `-f`/`--follow`: follow logs.
- `-n`/`--lines`: number of lines (default `-1`).

### `yeet status [<svc>] [--format=table|json|json-pretty]`

Show service status.

```bash
yeet status
yeet status <svc> --format=json
```

### `yeet start|stop|restart <svc>`

Manage service lifecycle.

### `yeet enable|disable <svc>`

Enable or disable autostart for a service (systemd-backed services only).

### `yeet remove <svc>`

Remove a service.

### `yeet rollback <svc>`

Roll back to the previous generation if available.

### `yeet env <svc>`

Print the current env file for a service.

### `yeet edit <svc> [--env] [--config] [--ts] [--restart]`

Open the current config for editing in `$EDITOR` (defaults to vim).

- `--env` edits the env file.
- `--config` edits the service JSON (limited; not implemented for docker/systemd content).
- `--ts` is reserved.
- `--restart` is currently unused.

### `yeet ip <svc>`

Show the service IP (only meaningful when `--net=svc` was used).

### `yeet mount <source> [name] [flags]`

Mount a network filesystem on the host (global, not per-service). If no args are given, it lists mounts.

```bash
yeet mount host:/export data-share --type=nfs --opts=defaults
yeet mount             # list mounts
```

### `yeet umount <name>`

Unmount a mount by name.

```bash
yeet umount data-share
```

### `yeet ts <svc> -- <tailscale args...>`

Run tailscale commands inside the service netns.

```bash
yeet ts <svc> -- serve --bg 8080
yeet ts <svc> -- debug daemon-logs
```

### `yeet events [<svc>] [--all]`

Subscribe to events. Use `--all` for global events.

### `yeet docker pull|update <svc>`

Docker compose maintenance for services that were installed from compose files.

- `pull` prefetches images without restarting.
- `update` pulls images and recreates containers (restart).

### `yeet docker-host`

Prints the Tailscale DNS name for the current host (used for docker registry pushes).

### `yeet docker push <svc> <image> [--run] [--all-local]`

Push a local image into the internal registry.

- `--run`: tag image as `run`.
- `--all-local`: push all local images for the service matching remote OS/arch.

### `yeet list-hosts [--tags=<tags>]`

List tailnet hosts matching tags (default `tag:catch`).

### `yeet prefs [--save]`

Show or save client preferences.

### `yeet version [--json]`

Show the catch server version for the current host.

### `yeet skirt`

Hidden easter egg.
