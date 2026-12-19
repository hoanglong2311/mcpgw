# Contributing to mcpctl

Thanks for your interest in contributing to `mcpctl` (`hoanglong2311/mcpgw`)!

## Prerequisites

- macOS 13+ (Apple Silicon or Intel)
- Go 1.27+

## Local Development

```sh
git clone https://github.com/hoanglong2311/mcpgw.git
cd mcpgw

# Run tests with the race detector
make test

# Run go vet and gofmt checks
make lint

# Build CLI and menu bar app bundle
make all app
```

## Making Changes

1. Open an issue first for larger changes or new features so we can align on design.
2. Keep pull requests focused and small.
3. Follow existing Go idioms and package boundaries under `internal/`.
4. Add or update unit/integration tests for behavior changes.
5. Ensure `make lint` and `make test` pass before opening a PR.

## Reporting Bugs

Please use the [Bug Report](.github/ISSUE_TEMPLATE/bug_report.md) template and include:
- macOS version and architecture (`arm64` or `amd64`)
- `mcpctl version`
- Steps to reproduce and relevant lines from `~/.local/state/mcpctl/logs/daemon.log` (redact any secrets)
