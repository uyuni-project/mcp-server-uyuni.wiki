## Download and install

For downloading and installing [Gemini CLI](https://geminicli.com/), run Zypper if you are using openSUSE Linux, or review and use any of the recommended [installation options](https://geminicli.com/docs/get-started/installation/):

* Zypper: `zypper install gemini-cli`
* NPM: `npm install -g @google/gemini-cli`
* Sandboxed: `docker run --rm -it us-docker.pkg.dev/gemini-code-dev/gemini-cli/sandbox:latest`

## Configure

Configuration is mainly done in `~/.gemini/settings.json`. There is different ways to do the authentication, especially:
* `oauth-personal`: mainly for personal accounts, redirects to the browser for login
* `gemini-api-key`: expects your API key defined as an environment variable (`GEMINI_API_KEY="..."`)

API keys can generally be downloaded from [here](https://aistudio.google.com/api-keys). The examples here are using `oauth-personal`, you can change it to use your `gemini-api-key` in case you have a key in your `~/.gemini/.env` file like this.

This is how to configure it for an already running instance of the MCP server using HTTP (this is `~/.gemini/settings.json`):

```json
{
  "security": {
    "auth": {
      "selectedType": "oauth-personal"
    }
  },
  "mcpServers": {
    "uyuni": {
      "url": "http://...",
      "type": "http"
    }
  }
}
```

Alternatively it can run locally against your Uyuni / MLM server (using `stdio` mode), which requires `podman` to be installed on your system (again `~/.gemini/settings.json`):

```json
{
  "security": {
    "auth": {
      "selectedType": "oauth-personal"
    }
  },
  "mcpServers": {
    "uyuni": {
      "command": "podman",
      "args": ["run", "-i", "--rm",
        "-e", "UYUNI_SERVER=...",
        "-e", "UYUNI_USER=...",
        "-e", "UYUNI_PASS=...",
        // Disable SSL cert validation
        // "-e", "UYUNI_MCP_SSL_VERIFY=false",
        // Enable write tools
        // "-e", "UYUNI_MCP_WRITE_TOOLS_ENABLED=true",
        "ghcr.io/uyuni-project/mcp-server-uyuni:latest"
      ]
    }
  }
}
```

For all the configuration options, please refer to the main [README file](https://github.com/uyuni-project/mcp-server-uyuni/blob/main/README.md). Environment variables given to `podman` via `args`, can also be defined in `~/.gemini/.env`.

## Run

Run it in your favorite terminal (it's a CLI):
```
gemini
```