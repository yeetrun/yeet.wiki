# Configuration and Prefs

This page documents client and server configuration inputs.

## Client prefs

Yeet stores preferences in:

```
~/.yeet/prefs.json
```

Schema:

```json
{
  "host": "<host>",
  "rpcPort": 41548
}
```

Commands:

```bash
yeet prefs
yeet prefs --save
```

## Environment variables

Client:

- `CATCH_HOST`: default target host.
- `CATCH_RPC_PORT`: default RPC port.

Server:

- `YEET_CONTROL_URL`: Tailscale control URL for tsnet.

## Editor

`yeet edit` uses `$EDITOR` if set, otherwise `vim`.
