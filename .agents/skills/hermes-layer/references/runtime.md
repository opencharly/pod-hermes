# Hermes runtime: providers, MCP, browser, build

## Provider priority

`hermes-entrypoint` configures every provider whose variable is set on first start; the
priority picks only the default model and auxiliary routing.

| Priority | Variable | Provider | Default model |
|---|---|---|---|
| 1 | `OLLAMA_HOST` | local Ollama (`custom`) | `qwen2.5-coder:32b` |
| 2 | `OLLAMA_API_KEY` | Ollama Cloud (`custom`) | `kimi-k2.5:cloud` |
| 3 | `OPENROUTER_API_KEY` | OpenRouter (built-in) | `qwen/qwen3.6-plus:free` |

`HERMES_MODEL` overrides the default model. In a session, `/model custom:ollama-cloud:kimi-k2.5:cloud`
or `hermes chat --provider openrouter` switches between registered providers.

## MCP discovery

On first start the entrypoint reads `CHARLY_MCP_SERVERS` (a JSON array injected by
`mcp_provide` candies) and writes each server under `mcp_servers:` in `config.yaml`. The candy
accepts `chrome-devtools`. Tools register as `mcp_<server_name>_<tool_name>`.

- `hermes mcp list` shows the registered servers; `hermes mcp test <name>` tests one.
- `/reload-mcp` in an interactive chat reloads them.
- `charly check live <box> --filter mcp` proves the server side is alive (`/charly-build:charly-mcp-cmd`).

## Browser backends

| Priority | Variable | Backend |
|---|---|---|
| 1 | `CAMOFOX_URL` | Camoufox REST API |
| 2 | `BROWSER_CDP_URL` | an existing Chrome over CDP (`agent-browser --cdp`) |
| 3 | Browserbase configured | a cloud session |
| 4 | none | local headless (`agent-browser --session`), which needs Playwright Chromium |

A box composing the `chrome` candy provides `BROWSER_CDP_URL` through `env_provide`, and
`charly config --update-all` injects it into the hermes deployment. The `hermes-playwright`
candy provides Chromium for backend 4. Without either, the browser tools fail.

## Build pipeline

1. `pixi.toml` — Python 3.13 and the hermes-agent `[all]` PyPI dependencies.
2. `build.sh`, in the pixi builder stage: `git clone --depth 1` hermes-agent, `pip install
   --no-deps .` into the pixi environment, `npm install` in the project tree and in
   `scripts/whatsapp-bridge/`, and a copy of the source tree to `$HOME/hermes-agent`.
3. A `copy:` step installs `hermes-entrypoint` to `~/.local/bin/`.

At start the entrypoint creates the `$HERMES_HOME` subdirectories, copies the example config
files when absent, configures providers and MCP servers once, syncs the bundled skills, and
execs `hermes`.
