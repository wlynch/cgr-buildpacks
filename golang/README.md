# Go Buildpack

CNB buildpack for Go applications.

## Metadata

- **ID**: `chainguard/golang`
- **Version**: `0.0.1`
- **API**: `0.10`

## Detection

Checks for:
- `go.mod` (required)
- `*.go` files

## Build Process

1. Verify Go toolchain
2. Parse `go.mod`
3. Detect main package (root `main.go` or `cmd/*/main.go`)
4. Create layers:
   - `gomod-cache` - Go modules (cached)
   - `gocache` - Build cache (cached)
   - `app-binary` - Compiled binary
5. Build with: `-trimpath -ldflags="-s -w"`

## Usage

```bash
pack build my-app \
  --path /path/to/app \
  --buildpack ./golang \
  --builder ttl.sh/wlynch/go-builder
```

## Environment Variables

Set during build:
- `GOPATH` - Points to gomod-cache
- `GOMODCACHE` - Module cache location
- `GOCACHE` - Build cache location

## Limitations

- Single binary only (first main package found)
- No custom build flags
- No go.work support

## Development

```bash
# Test locally
pack build test-app --buildpack . --builder ttl.sh/wlynch/go-builder --verbose

# Modify detection: edit bin/detect
# Modify build: edit bin/build
```

## Troubleshooting

**Detection fails**: Ensure `go.mod` exists
**Build cache issues**: Use `--clear-cache`
**Module download fails**: Check network/auth
