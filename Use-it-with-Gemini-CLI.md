# How to use it with Gemini CLI

1. Download and install Gemini CLI:

    Run `zypper install gemini-cli`.

2. Configure it in `~/.gemini/settings.json`:

    There is different ways to authenticate with Gemini, especially `oauth-personal` (mainly for personal accounts, redirects to the browser for login) and `gemini-api-key` (expects your API key in a `~/.gemini/.env` file). API keys can generally be downloaded from [here](https://aistudio.google.com/api-keys). Examples here are using `oauth-personal`.

    Use it with an already running instance of the MCP server via HTTP:

    ```json
    {
      "security": {
        "auth": {
          "selectedType": "oauth-personal"
        }
      },
      "mcpServers": {
        "uyuni": {
          "url": "...",
          "type": "http"
        }
      }
    }
    ```

    Run it locally against your Uyuni / MLM server (using `stdio` mode), requires `podman` to be installed on your system:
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
            "-e", "UYUNI_MCP_SSL_VERIFY=false",
            "-e", "UYUNI_MCP_WRITE_TOOLS_ENABLED=true",
            "ghcr.io/uyuni-project/mcp-server-uyuni:latest"
          ]
        }
      }
    }
    ```

3. Run it

    Run `gemini` in your favorite terminal.