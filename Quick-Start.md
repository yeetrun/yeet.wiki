# Quick Start

This is the fastest path to a working install. It assumes you have a Linux host with Tailscale connected and systemd available.

## 1) Install yeet locally

From the repo root:

```bash
go build ./cmd/yeet
```

Or install globally:

```bash
go install ./cmd/yeet
```

## 2) Bootstrap catch on a host

Use SSH to install the catch service on a remote host:

```bash
yeet init root@<host>
```

If you use a non-root user, yeet will invoke sudo on the remote.

## 3) Sanity check

```bash
yeet version
yeet status
```

## 4) Deploy something

Binary:

```bash
yeet run <svc> ./bin/<svc>
```

Docker Compose:

```bash
yeet run <svc> ./compose.yml --net=svc,ts --ts-tags=tag:app
```

Docker image (must exist locally):

```bash
docker pull ghcr.io/org/app:latest
yeet run <svc> ghcr.io/org/app:latest
```

## 5) Observe and iterate

```bash
yeet logs -f <svc>
yeet restart <svc>
```

If you change the binary or compose file, re-run the same `yeet run` command to roll a new generation.
