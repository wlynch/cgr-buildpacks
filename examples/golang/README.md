# Example Go Application

Simple Hello World app for testing the Go buildpack.

## Files

- `go.mod` - Module: `example.com/go-app`, Go 1.21
- `main.go` - Prints "Hello from Chainguard Go Buildpack!"

## Build

```bash
# From repo root
pack build go-app \
  --path ./examples/golang \
  --buildpack ./golang \
  --builder ttl.sh/wlynch/go-builder

# Or use make
make test-go
```

## Run

```bash
docker run --rm go-app
# Output: Hello from Chainguard Go Buildpack!
```

## What Gets Built

- Binary: `go-app` (~1.5MB, stripped)
- Image: ~260MB (Wolfi runtime)
- Flags: `-trimpath -ldflags="-s -w"`

## Customizing

Add dependencies:

```go
import "github.com/google/uuid"
```

Then:
```bash
go get github.com/google/uuid
go mod tidy
pack build go-app --path . --buildpack ../../golang --builder ttl.sh/wlynch/go-builder
```

Dependencies are cached on rebuild.
