# Go Builder

CNB builder for Go applications using Wolfi.

## Quick Start

```bash
# Build builder
make all

# Build a Go app
pack build my-app \
  --path ../../examples/golang \
  --buildpack ../../golang \
  --builder ttl.sh/wlynch/go-builder

# Run
docker run --rm my-app
```

## Makefile Targets

- `make all` - Publish + create builder
- `make publish` - Publish base image
- `make test` - Test with example app
- `make clean` - Clean up

## Configuration

```bash
IMAGE_NAME=ttl.sh/wlynch/cnb-base
BUILDER_NAME=ttl.sh/wlynch/go-builder
ARCH=aarch64  # or x86_64 (auto-detected)
```

## Features

- Go 1.25+
- Module caching
- Build caching
- Optimized binaries
- ~260MB images

## Supported Layouts

```
# Simple
app/
├── go.mod
└── main.go

# Standard
app/
├── go.mod
└── cmd/
    └── server/
        └── main.go
```

## Customization

Edit `apko.yaml` to add packages, then `make publish`.
