# Workflows

These are the core workflows used day-to-day. All examples use placeholders.

## Deploy a binary

```bash
GOOS=linux GOARCH=amd64 go build -o ./bin/<svc> ./cmd/<svc>
yeet run <svc> ./bin/<svc>
```

## Deploy a compose stack

```bash
yeet run <svc> ./compose.yml --net=svc,ts --ts-tags=tag:app
```

## Deploy a docker image

Images must exist locally before yeet can push them:

```bash
docker pull ghcr.io/org/app:latest
yeet run <svc> ghcr.io/org/app:latest
```

Update later:

```bash
yeet docker pull <svc>
yeet docker update <svc>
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
