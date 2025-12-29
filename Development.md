# Development

This page is for local dev on the yeet repo.

## Build

```bash
go build ./cmd/yeet
go build ./cmd/catch
```

## Test

```bash
go test ./...
```

## Run locally

Run catch in the foreground with a local data dir:

```bash
go run ./cmd/catch --data-dir ./data
```

Run yeet against a target host:

```bash
CATCH_HOST=<host> go run ./cmd/yeet status
```

## Notes

- Most CLI behavior is in `cmd/yeet` and `pkg/cli`.
- RPC handling lives in `pkg/catch` and `pkg/catchrpc`.
