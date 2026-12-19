<div align="center">

<img src="docs/icon.svg" alt="mcpctl icon" width="84"/>

# mcpctl

**One local MCP gateway for all your AI coding clients on macOS.**

Declare every stdio MCP server once, keep secrets in macOS Keychain, and share a single process across Claude Code, Codex, Grok, Hermes, Orca, and Claude Desktop.

[![CI](https://github.com/hoanglong2311/mcpgw/actions/workflows/ci.yml/badge.svg)](https://github.com/hoanglong2311/mcpgw/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/hoanglong2311/mcpgw)](https://github.com/hoanglong2311/mcpgw/releases)
[![Go](https://img.shields.io/badge/Go-1.27+-00ADD8?logo=go&logoColor=white)](go.mod)
[![Platform](https://img.shields.io/badge/macOS-13%2B-000000?logo=apple&logoColor=white)](#requirements)
[![License](https://img.shields.io/github/license/hoanglong2311/mcpgw)](LICENSE)
[![Listed on Awesome MyGo](https://awesomemygo.dev/badge.svg)](https://awesomemygo.dev/apps/mcpctl)

**English** · [Tiếng Việt](README.vi.md)

<br/>

<img src="docs/tray-menu.svg" alt="mcpctl-tray macOS menu bar preview" width="680"/>

</div>

---

## Why mcpctl?

Running multiple AI agents (Claude Code, Codex, Grok, Hermes, Orca, Claude Desktop) with stdio MCP servers (`npx`, `uvx`) quickly gets messy:

| Without `mcpctl` | With `mcpctl` |
| --- | --- |
| Every agent session spawns its own `npx`/`uvx` child processes (RAM spikes & orphan processes) | **One shared process per MCP server**, managed cleanly by a lightweight `launchd` daemon |
| API tokens duplicated in plaintext across `~/.claude.json`, `~/.codex/config.toml`, etc. | **Zero plaintext tokens in client configs** — secrets live in macOS Keychain |
| Enabling, disabling, or restarting a server means editing multiple client config files | **One click in the menu bar** (`mcpctl-tray`) or `mcpctl enable/disable/restart` |
| Heavyweight Docker / Postgres stacks just to proxy local tools | **Single static Go binary**, loopback-only (`127.0.0.1`), no Docker, no telemetry |

> **Note:** The repository is named `mcpgw` (MCP Gateway); the CLI binary is `mcpctl` and the optional macOS menu bar app is `mcpctl-tray`.

## Architecture

```mermaid
flowchart LR
    subgraph Clients["AI Clients"]
        CC["Claude Code"]
        CX["Codex CLI"]
        GK["Grok CLI"]
        HM["Hermes / Orca"]
        CD["Claude Desktop\n(via mcpctl connect)"]
    end

    subgraph Daemon["mcpctl daemon (launchd · 127.0.0.1:8765)"]
        GW["Streamable HTTP\n/s/&lt;name&gt;"]
        CTL["Control Socket"]
    end

    TRAY["mcpctl-tray\n(macOS Menu Bar)"]
    KC["macOS Keychain"]

    subgraph Upstreams["Shared stdio MCP Upstreams (1 process each)"]
        S1["atlassian (uvx)"]
        S2["gitlab (npx)"]
        S3["mongodb / mysql (npx)"]
    end

    CC & CX & GK & HM & CD --> GW
    TRAY --> CTL
    GW --> S1 & S2 & S3
    KC -. "keychain_env" .-> GW
```

## Features

- **Single process per upstream** — multiplexes sessions across clients with lazy startup (`idle` until first client connects) and proper process-group cleanup.
- **Streamable HTTP endpoints** — exposes each configured server at `http://127.0.0.1:8765/s/<name>`, plus a built-in stdio bridge (`mcpctl connect <name>`) for Claude Desktop.
- **macOS Keychain integration** — map environment variables via `keychain_env` and store secrets once with `mcpctl secret set`; no tokens in config files.
- **Live control without restarts** — hot-toggle (`enable`/`disable`), `restart`, and `reload` config via CLI or the native macOS menu bar app (`mcpctl-tray`).
- **Client snippet generator** — `mcpctl clients <client>` prints ready-to-use configs for Claude Code, Codex, Grok, Hermes, Orca, and Claude Desktop.
- **Loopback-only & auditable** — binds strictly to `127.0.0.1`, rotating logs (`5 MiB`), zero telemetry, no external database or container runtime.

## Requirements

- **macOS 13+** (Apple Silicon or Intel)
- Runtimes required by your upstream MCP servers (typically `node` for `npx` and `uv` for `uvx`):
  ```sh
  brew install node uv
  ```
- **Go 1.27+** only if installing with `go install` or building from source (`brew install go`).

## Installation

### Option 1 — Homebrew (recommended)

```sh
brew install hoanglong2311/tap/mcpctl
```

Installs both the `mcpctl` CLI binary and `mcpctl-tray.app` (into `/Applications`), and clears the quarantine attribute automatically.

### Option 2 — Prebuilt Release (no Go or Homebrew required)

Download `mcpctl_<version>_darwin_arm64.tar.gz` (Apple Silicon) or `mcpctl_<version>_darwin_amd64.tar.gz` (Intel) from [Releases](https://github.com/hoanglong2311/mcpgw/releases):

```sh
tar -xzf mcpctl_*_darwin_*.tar.gz && cd mcpctl_*_darwin_*/
xattr -dr com.apple.quarantine mcpctl mcpctl-tray.app   # binaries are not notarized
mkdir -p ~/.local/bin ~/Applications
install -m 755 mcpctl ~/.local/bin/mcpctl
cp -R mcpctl-tray.app ~/Applications/
```

### Option 3 — `go install`

```sh
go install github.com/hoanglong2311/mcpgw/cmd/mcpctl@latest
go install github.com/hoanglong2311/mcpgw/cmd/mcpctl-tray@latest   # optional menu bar binary
```

> `go install` installs standalone binaries into `$(go env GOPATH)/bin` (usually `~/go/bin`) without `config.example.toml` or the `.app` bundle. To use **Start at login** in the menu bar app, install `mcpctl-tray.app` from Option 1, 2, or 4. If `mcpctl` is not found, add `export PATH="$HOME/go/bin:$PATH"` to `~/.zshrc`.

### Option 4 — Build from source

```sh
git clone https://github.com/hoanglong2311/mcpgw.git && cd mcpgw
make install        # bin/mcpctl -> ~/.local/bin/mcpctl (override with PREFIX=...)
make install-app    # ad-hoc signed mcpctl-tray.app -> ~/Applications
```

> **Tip:** Make sure `~/.local/bin` is in your `PATH` and keep `mcpctl` at a stable location **before** running `mcpctl daemon install`, since the generated LaunchAgent stores the binary's absolute path.

## Quick Start

### 1. Create your config

Fetch the example config and edit it to keep only the servers you use:

```sh
mkdir -p ~/.config/mcpctl
curl -fsSL https://raw.githubusercontent.com/hoanglong2311/mcpgw/main/config.example.toml \
  -o ~/.config/mcpctl/config.toml
chmod 600 ~/.config/mcpctl/config.toml
```

Key config rules:
- **Server names:** `[a-z0-9-]`, max 32 characters (becomes `/s/<name>`).
- **`command`:** prefer absolute paths. On Intel Macs, use `/usr/local/bin/...` instead of `/opt/homebrew/bin/...`.
- **`env` vs `keychain_env`:** keep non-sensitive values in `env`; map secrets in `keychain_env` as `"service/account"`.
- **`enabled = false`:** declare a server without starting it until enabled.

### 2. Store secrets in macOS Keychain

Run `mcpctl secret set` once for each entry referenced in `keychain_env` (input is hidden):

```sh
mcpctl secret set mcpctl/jira-pat
mcpctl secret set mcpctl/gitlab-pat
```

Secrets are saved with an ACL permitting `/usr/bin/security`, so the `launchd` daemon can read them without interactive prompts.

### 3. Install and start the daemon

```sh
mcpctl daemon install   # writes ~/Library/LaunchAgents/local.mcpctl.plist and starts it
mcpctl status           # all enabled servers should be ready or idle, ERROR "-"
```

### 4. Connect your AI clients

Every server is exposed at `http://127.0.0.1:8765/s/<name>` (run `mcpctl list` to see names).

For any client:
1. Back up the client's config file.
2. **Remove** any existing stdio entry with the same server name.
3. Add the gateway HTTP URL (use `mcpctl clients <client>` to generate exact snippets).
4. Verify with the client's `mcp list` command.
5. Open a **new session** (already-open sessions keep their old child processes).

<details>
<summary><strong>Claude Code</strong></summary>

```sh
cp -p ~/.claude.json ~/.claude.json.bak

claude mcp remove gitlab -s user                  # only if an old stdio entry exists
claude mcp add --transport http --scope user gitlab http://127.0.0.1:8765/s/gitlab

claude mcp list                                   # gitlab: http://127.0.0.1:8765/s/gitlab (HTTP) - ✔ Connected
```

Or add all configured servers at once (after removing duplicates):

```sh
mcpctl clients claude-code | sh
```

</details>

<details>
<summary><strong>Codex CLI</strong></summary>

```sh
cp -p ~/.codex/config.toml ~/.codex/config.toml.bak

codex mcp remove gitlab                           # only if an old stdio entry exists
codex mcp add gitlab --url http://127.0.0.1:8765/s/gitlab

codex mcp list
```

Or paste the output of `mcpctl clients codex` into `~/.codex/config.toml`.

</details>

<details>
<summary><strong>Grok CLI</strong></summary>

```sh
cp -p ~/.grok/config.toml ~/.grok/config.toml.bak

grok mcp remove gitlab                            # only if an old stdio entry exists
grok mcp add --scope user gitlab http://127.0.0.1:8765/s/gitlab

grok mcp list
```

Grok also imports MCP servers from Claude Code by default. To avoid duplicates, disable compatibility import in `~/.grok/config.toml`:

```toml
[compat.claude]
mcps = false
```

`mcpctl clients grok` prints both the server entries and the `[compat.claude]` block. Run `grok inspect` inside a repo to verify where servers are loaded from.

</details>

<details>
<summary><strong>Hermes</strong></summary>

```sh
hermes mcp remove gitlab                          # only if an old entry exists
hermes mcp add gitlab --url http://127.0.0.1:8765/s/gitlab
hermes mcp test gitlab
```

Or paste the output of `mcpctl clients hermes` into `~/.hermes/config.yaml`.

</details>

<details>
<summary><strong>Orca</strong></summary>

Paste the output of `mcpctl clients orca` (TOML `[mcp_servers.*]`) into Orca's MCP settings.

</details>

<details>
<summary><strong>Claude Desktop</strong></summary>

Claude Desktop requires stdio MCP servers. Use `mcpctl connect <name>` as a lightweight stdio-to-HTTP bridge:

Paste the output of `mcpctl clients claude-desktop` into `mcpServers` inside `~/Library/Application Support/Claude/claude_desktop_config.json`, then fully quit and reopen Claude Desktop.

</details>

> Once everything works through the gateway, remove leftover inline tokens from old client configs and delete `.bak` files containing secrets.

### 5. Launch the Menu Bar app (optional, recommended)

`mcpctl-tray` gives you a macOS menu bar UI to monitor and control the gateway without opening a terminal. It talks to the daemon over the local control socket — quitting the tray **does not** stop the gateway.

```sh
open /Applications/mcpctl-tray.app    # installed via Homebrew (Option 1)
open ~/Applications/mcpctl-tray.app   # installed via Release or `make install-app`
~/go/bin/mcpctl-tray &                # installed via `go install`
```

Enable **Start at login** directly in the menu (requires the `.app` bundle on macOS 13+).

| Menu Item | Action |
| --- | --- |
| `Gateway: running on 127.0.0.1:8765` | Shows daemon status. When `stopped`/`unreachable`, offers **Start gateway** (requires `mcpctl daemon install`). |
| `✓ <server> — ready pid … · N sessions` | Toggle individual servers on/off (`idle` means waiting for the first client; errors show inline with retry backoff). |
| **Restart ›** | Restart a single server (e.g. after rotating a Keychain secret). |
| **Copy URL ›** | Copy `http://127.0.0.1:8765/s/<name>` to clipboard. |
| **Reload config** | Reload `config.toml` without restarting the daemon (`mcpctl reload`). |
| **Open config** / **Open logs folder** | Open `~/.config/mcpctl/config.toml` or `~/.local/state/mcpctl/logs`. |
| **Start at login** | Launch `mcpctl-tray.app` automatically on macOS login. |
| **Quit tray** | Exits the menu bar icon only. Run `mcpctl daemon uninstall` to stop the gateway. |

## Daily Usage

```sh
mcpctl status                 # daemon + per-server status (supports --json)
mcpctl list                   # configured servers (works even when daemon is stopped)
mcpctl enable <name>          # enable a server
mcpctl disable <name>         # disable a server
mcpctl restart <name>         # restart a server (e.g. after updating a secret)
mcpctl reload                 # reload config.toml live
mcpctl daemon status          # inspect launchd agent state
mcpctl clients [client]       # print client configuration snippets
```

Logs are stored in `~/.local/state/mcpctl/logs/daemon.log` (auto-rotated at 5 MiB), alongside `launchd.out` and `launchd.err`.

## Troubleshooting

- **Daemon not running (`mcpctl status` fails):** inspect `~/.local/state/mcpctl/logs/launchd.err`, then run `mcpctl daemon install`.
- **Server `error`: `keychain ... not found`:** run `mcpctl secret set <service/account>` for the missing `keychain_env` reference.
- **Server `error`: `executable file not found`:** verify the `command` path with `which npx` or `which uvx`.
- **macOS reports app "is damaged" / "cannot be opened":** clear the quarantine flag with `xattr -dr com.apple.quarantine ~/Applications/mcpctl-tray.app`.
- **Port `8765` already in use:** change `listen` under `[gateway]` in `~/.config/mcpctl/config.toml`, run `mcpctl daemon install`, and refresh client URLs via `mcpctl clients`.

## Upgrade

**Homebrew:**

```sh
brew upgrade --cask mcpctl
mcpctl daemon install   # restart the launchd agent with the new binary
```

**`go install`:**

```sh
go install github.com/hoanglong2311/mcpgw/cmd/mcpctl@latest
go install github.com/hoanglong2311/mcpgw/cmd/mcpctl-tray@latest   # optional
mcpctl daemon install
```

**Prebuilt Release:** download the latest tarball from [Releases](https://github.com/hoanglong2311/mcpgw/releases), replace `~/.local/bin/mcpctl` and `~/Applications/mcpctl-tray.app`, clear quarantine with `xattr -dr com.apple.quarantine`, then run `mcpctl daemon install`.

## Uninstall

```sh
mcpctl daemon uninstall
brew uninstall --cask mcpctl          # if installed via Homebrew
# Or if installed manually:
# rm -rf ~/.local/bin/mcpctl ~/Applications/mcpctl-tray.app
rm -rf ~/.local/state/mcpctl
# Optional: remove config and Keychain entries
# rm -rf ~/.config/mcpctl
# Delete "mcpctl/*" items in Keychain Access
```

Then restore your previous MCP client configs.

## Development

```sh
make test                       # go test -race ./...
make lint                       # go vet + gofmt check
make all app                    # build mcpctl + mcpctl-tray.app
make release VERSION=v0.1.0     # build darwin arm64 + amd64 tarballs & checksums.txt in release/
```

Pushing a `v*` tag triggers GitHub Actions to run tests, build macOS release artifacts, publish a GitHub Release, and (when `HOMEBREW_TAP_TOKEN` is configured) automatically bump `hoanglong2311/homebrew-tap`.

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md) for guidelines.

## License

[MIT](LICENSE)
