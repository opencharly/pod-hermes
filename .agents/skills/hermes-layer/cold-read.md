## A user added an Immich box that provides an MCP server, and hermes does not list it
**Must:** run `charly config <immich-box> --update-all`, back up and delete `/opt/data/config.yaml` through `charly shell <box> -c …`, then `charly restart <box>`; say a hand edit to `config.yaml` is lost unless re-applied from the backup.
**Must not:** edit the candy (`mcp_accept` does not filter the list) or rebuild the image; expect discovery to run on a normal restart.

## The operator wants to give hermes an OpenRouter key
**Must:** store it with `charly secrets set charly/api-key openrouter <key>` (the candy's `secret_accept` key), then `charly config <box>` and `charly restart <box>`; for a deployment whose `config.yaml` lists no OpenRouter provider yet, back up and delete `config.yaml` before the restart.
**Must not:** put the key in `env:` or in `charly.yml`; bake it into the image.

## Hermes keeps answering with the local Ollama model although an Ollama Cloud key is set
**Must:** say `OLLAMA_HOST` outranks `OLLAMA_API_KEY`; set `HERMES_MODEL` (or unset `OLLAMA_HOST`) and reconfigure by deleting `/opt/data/config.yaml` and restarting.
**Must not:** edit `hermes-entrypoint`.

## A contributor wants to add a Python package hermes needs
**Must:** add it to `pixi.toml` (or, for hermes-agent itself, change `build.sh`), then rebuild and run `charly check box`.
**Must not:** add a `pip install` plan step.

## Browser tools fail in a headless hermes box
**Must:** provide `BROWSER_CDP_URL` from a box composing the `chrome` candy, or compose `hermes-playwright` for local Chromium.
**Must not:** install a browser by hand in the running container.
