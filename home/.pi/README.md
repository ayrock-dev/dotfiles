# Configuration for the Pi Coding Agent

Pi coding agent is installed on system by Brew under the `pi-coding-agent` name.

Pi documentation is available at https://pi.dev/docs

## Environment

Pi is configured to run my personal preferred models.

## Work Environment

At my day job, Claude agents are accessed via Cloudflare AI Gateway. See https://pi.dev/docs/latest/providers#cloudflare-ai-gateway

Cloudflare AI Gateway secrets must be specified on system (via `~/.secrets` in this dotfiles repo).

| Environment Variable | Description |
|---|---|
| `CLOUDFLARE_API_KEY` | Cloudflare API key. |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare Account ID. Can be found via `wrangler whoami` |
| `CLOUDFLARE_GATEWAY_ID` | Cloudflare AI Gateway ID. Create at dash.cloudflare.com → AI → AI Gateway |

## Personal Environment

For daily personal use, I use subscription-based providers. To reconnect with an ai provider use the `/login` command in Pi.

## Quickstart

Run `pi` on system to start Pi.

Packages listed under `packages` in `agent/settings.json` are installed
automatically by Pi on first launch (into `~/.pi/agent/npm/`, which is not
tracked).

## MCP Servers

Pi has built-in MCP support. See [Pi MCP documentation](https://pi.dev/docs/latest/mcp) for configuration
and tool options.

## Configuration Management

`agent/settings.json` and `agent/mcp.json` are generated and untracked. `../../pi-config` merges these layers in order (later wins), selecting the profile from `DOTFILES_PROFILE` (`personal` or `work`, set in `~/.secrets`) or its first argument:

| Layer | Tracked | Purpose |
|---|---|---|
| `agent/{settings,mcp}.base.json` | yes | Shared by every machine |
| `agent/{settings,mcp}.personal.json` | yes | Personal-only models and MCP servers |
| `agent/{settings,mcp}.work.json` | yes | Work models (Cloudflare AI Gateway) |
| `agent/{settings,mcp}.local.json` | no | Machine-only config, such as work MCP servers |

`./install` runs `pi-config` when `DOTFILES_PROFILE` is set. Changes Pi saves to the generated files, such as Ctrl+S model defaults or `/mcp` toggles, are overwritten on the next run; copy them into a layer to keep them. `lastChangelogVersion` and `extensionChangelogVersions` are preserved.

Pi runtime files are ignored, such as:

- `agent/auth.json`
- `agent/sessions/`
- `agent/npm/` (installed packages)
