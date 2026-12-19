# Security Policy

## Security Model

- `mcpctl` binds strictly to loopback (`127.0.0.1` by default) and is intended for single-user local workstations on macOS.
- Upstream secrets should be referenced via `keychain_env` and stored in macOS Keychain using `mcpctl secret set`, rather than placed inline in `config.toml` or client configuration files.
- `mcpctl` performs no telemetry and makes no outbound network requests on its own (upstream MCP servers may connect to the services you configure).

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities.

Instead, report vulnerabilities privately via GitHub Security Advisories on this repository (`Security` -> `Report a vulnerability`), or contact the maintainer directly. Please include:

- A clear description of the vulnerability and potential impact
- Steps to reproduce or a minimal proof of concept
- Affected `mcpctl version` and macOS version

We will acknowledge your report as soon as possible and coordinate a fix before public disclosure.
