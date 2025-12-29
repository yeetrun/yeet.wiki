# CLI Overview

yeet is the client. catch runs on remote hosts. Most yeet commands are forwarded to catch over RPC on your tailnet.

## Command model

Common patterns:

```bash
yeet <command> <svc> [flags] [-- <args...>]
```

Service selection:

- Most commands target a service. If you pass a service name, yeet routes the command to that service.
- `--service=<svc>` overrides the service for any command.
- If no service is provided, commands run against the system service (`sys`).

Examples:

```bash
yeet status                  # system-wide view
yeet status <svc>             # single service
yeet --service=<svc> logs -f  # service override
```

## Global flags

- `--host=<host>`: override the target host (also set by `CATCH_HOST`).
- `--rpc-port=<port>`: override the RPC port (also set by `CATCH_RPC_PORT`).
- `--service=<svc>`: force a service name for the command.

`yeet prefs` shows the resolved host/port. Use `yeet prefs --save` to persist.

## Passing args to services

For commands that accept arbitrary arguments (run, stage, cron), use `--` to separate service args from yeet flags:

```bash
yeet run <svc> ./bin/<svc> -- --flag value
yeet cron <svc> ./job "0 9 * * *" -- --job-arg foo
```

## TTY requirements

`yeet edit` and interactive commands require a TTY. Run them from an interactive shell.
