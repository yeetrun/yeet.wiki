# Workflows

These are the core workflows used day-to-day. All examples use placeholders.

## Deploy a compose stack (most common)

```bash
yeet run <svc> ./compose.yml --net=svc,ts --ts-tags=tag:app
```

Update later (compose services):

```bash
yeet docker pull <svc>
yeet docker update <svc>
```

## Build from a Dockerfile and run

```bash
yeet run <svc> ./Dockerfile
```

## Deploy a binary

```bash
GOOS=linux GOARCH=amd64 go build -o ./bin/<svc> ./cmd/<svc>
yeet run <svc> ./bin/<svc>
```

## Run a registry image or push a local image (less common)

Pull a public image on the catch host:

```bash
yeet run <svc> nginx:latest
```

Push a local image instead (for custom builds):

```bash
yeet push <svc> <local-image>:<tag> --run
```

## Update a service

For binaries or compose files, just re-run `yeet run` with the new payload.

```bash
yeet run <svc> ./bin/<svc>
```

## Stage then commit

```bash
yeet stage <svc> ./bin/<svc>
yeet stage <svc> show
yeet stage <svc> commit
```

## Edit config or env

```bash
yeet edit <svc>          # compose or systemd units
yeet edit <svc> --env     # env file
```

## Copy files into a service

```bash
yeet copy <svc> ./app.env env
yeet copy <svc> ./config.yml data/config/config.yml
```

## Run a cron job

```bash
yeet cron <svc> ./job.sh "0 9 * * *" -- --job-arg foo
```

## Tail logs

```bash
yeet logs -f <svc>
```

## Multi-host usage

Set the host per command:

```bash
CATCH_HOST=<host> yeet status
```

Or save it:

```bash
yeet prefs --host=<host> --save
```
