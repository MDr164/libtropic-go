# Contributing to libtropic-go

## Prerequisites

- Go 1.25 or later
- `golangci-lint` ([installation](https://golangci-lint.run/welcome/install/))

## Development Workflow

### Running Tests

Tests use the simulator transport (`tropic01/hal/sim`) and require no hardware:

```sh
go test -race ./...
```

To view per-package coverage:

```sh
go test -race -coverprofile=coverage.out ./...
go tool cover -func=coverage.out
```

### Linting

```sh
golangci-lint run ./...
```

The linter configuration lives in `.golangci.yml`. All pull requests must pass the lint check.

### Formatting

All code must be `gofmt`-compliant:

```sh
gofmt -w .
```

## Submitting Changes

1. Fork the repository and create a feature branch from `master`.
2. Make your changes. Add or update tests where appropriate.
3. Ensure all checks pass locally: `go test -race ./...` and `golangci-lint run ./...`.
4. Open a pull request against `master`. The CI pipeline will run automatically.

## Code Style

- Follow standard Go conventions ([Effective Go](https://go.dev/doc/effective_go)).
- Export only what is necessary; keep internal helpers unexported.
- Document all exported symbols.
- Prefer clear, direct code over clever code — this library implements a hardware security protocol where correctness matters more than brevity.

## Reporting Bugs

Please open a GitHub issue with a minimal reproduction case. For security vulnerabilities, see [SECURITY.md](SECURITY.md).
