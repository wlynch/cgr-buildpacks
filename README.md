# CGR Buildpacks

Cloud Native Buildpacks using Chainguard's Wolfi base images, built with apko.

## Prerequisites

- [apko](https://github.com/chainguard-dev/apko)
- [pack](https://buildpacks.io/docs/tools/pack/)
- Docker
- Make

## Quick Start

```bash
# Build the Go builder
make build-go

# Build a Go app
pack build my-app \
  --path ./examples/golang \
  --buildpack ./golang \
  --builder ttl.sh/wlynch/go-builder

# Run it
docker run --rm my-app
```

## Structure

```
.
├── builders/
│   ├── base/       # Base CNB stack (Wolfi base image)
│   └── go/         # Go builder (base + golang buildpack)
├── golang/         # Go buildpack implementation
└── examples/
    └── golang/     # Example Go application
```

## Makefile Targets

### Top-level

- `make build-go` - Build Go builder
- `make test-go` - Test with example app
- `make clean` - Clean up

### Builder-specific

```bash
cd builders/go
make all        # Build and publish
make publish    # Publish base image
make test       # Test builder
```

## Configuration

Set environment variables to customize:

```bash
IMAGE_NAME=myregistry.io/base
BUILDER_NAME=myregistry.io/go-builder
ARCH=aarch64  # or x86_64
```

## Features

- **Minimal images** - Wolfi-based (~260MB)
- **Fast builds** - Layer caching for Go modules and build artifacts
- **Secure** - Low CVE count, SBOM generation
- **Standard** - CNB API 0.10 compliant

## Buildpack Support

### Go

Detects `go.mod` files and builds optimized binaries with:
- Automatic main package detection
- Go module caching
- Build cache layer
- Stripped binaries (`-trimpath`, `-ldflags="-s -w"`)

See [golang/README.md](golang/README.md) for details.
