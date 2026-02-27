## Install

For downloading and installing [Codex](https://developers.openai.com/codex), use `npm` or refer to other [installation options](https://developers.openai.com/codex/quickstart#setup):

* `npm install -g @openai/codex`

## Configure

Codex configuration is mainly done in `~/.codex/config.toml`. It's possible to either manually add a configuration to that file, for example:

```toml
[mcp_servers.uyuni]
command = "podman"
args = ["run", "-i", "--rm",
  "-e", "UYUNI_SERVER=<server-name>",
  "-e", "UYUNI_USER=<user-name>",
  "-e", "UYUNI_PASS=<user-password>",
  "ghcr.io/uyuni-project/mcp-server-uyuni:latest"
]
```

Alternatively there is a CLI for managing MCP servers:

```
codex mcp --help
```
```
codex mcp add uyuni --env UYUNI_SERVER=<server-name> --env UYUNI_USER=<user-name> UYUNI_PASS=<user-password> -- podman
```

For all the configuration options please refer to the main [README file](https://github.com/uyuni-project/mcp-server-uyuni/blob/main/README.md).

## Run

Run it in your favorite terminal:
```
codex
```