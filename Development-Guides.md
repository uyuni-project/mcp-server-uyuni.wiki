



-----

### Debugging with MCP Inspector

You can inspect the server's tools and responses interactively using the MCP Inspector.

**Docker:**

```bash
npx @modelcontextprotocol/inspector docker run -i --rm --env-file /path/to/config ghcr.io/uyuni-project/mcp-server-uyuni:latest
```

**Local (`uv`):**

```bash
npx @modelcontextprotocol/inspector uv run --env-file=.venv/config --directory . mcp-server-uyuni
```



## Use with Open WebUI

Open WebUI is an extensible, feature-rich, and user-friendly self-hosted AI platform designed to operate entirely offline. It supports various LLM runners like Ollama and OpenAI-compatible APIs, with built-in inference engine for RAG, making it a powerful AI deployment solution. More at https://docs.openwebui.com/

> [!NOTE]
> The following instructions describe how to set up Open WebUI and the MCP proxy for **local development and testing purposes**. For production deployments, please refer to the official [Open WebUI documentation](https://docs.openwebui.com/) for recommended setup procedures.

### Start the Uyuni MCP Server

### Setup Open WebUI

You need `uv` installed. See https://docs.astral.sh/uv

Start v0.6.10 (for MCP support we need a version >= 0.6.7)

```
 uv tool run open-webui@0.6.10 serve
```

Configure the OpenAI API URL by following these instructions:

https://docs.openwebui.com/getting-started/quick-start/starting-with-openai

For gemini, use the URL https://generativelanguage.googleapis.com/v1beta/openai and get the token API from the Google AI Studio https://aistudio.google.com/

### Setup Open WebUI MCP Support

First, ensure you have your `config` file ready as described in the Usage section.

Then, you need a `config.json` for the MCP to OpenAPI proxy server.

### Start the MCP to OpenAPI proxy server


Then, you can start the Model Context Protocol to Open API proxy server:

```
uvx mcpo --port 9000  --config ./config.json
```

### Add the tool

And then you can add the tool to the Open Web UI. See https://docs.openwebui.com/openapi-servers/open-webui#step-2-connect-tool-server-in-open-webui .  

Note the url should be http://localhost/mcp-server-uyuni as explained in https://docs.openwebui.com/openapi-servers/open-webui#-optional-using-a-config-file-with-mcpo
<img width="904" alt="example_openwebui_gemini" src="https://github.com/user-attachments/assets/48840408-4c82-4dc7-ab23-47336d1f0596" />

<img width="904" alt="example_openwebui_gpt" src="https://github.com/user-attachments/assets/9a8ad883-f4c8-406e-9d5e-2ffd339643c2" />

### Testing Advanced Capabilities (Elicitation)

> [!NOTE]
> The Model Context Protocol (MCP) includes advanced features like **Elicitation**, which  allows tools to interactively prompt the user for missing information or confirmation.
>
> As of this writing, not all MCP clients support this capability. For example, **Open WebUI does not currently implement elicitation**.
>
> To test tools that leverage elicitation (like the `add_system` tool when an activation key is missing), you need a compatible client. The official **MCP extension for Visual Studio Code** is a reference client that fully supports elicitation and is recommended for developing  and testing these features.


## Local Development Build

To build the Docker image locally for development or testing purposes:
```bash
docker build -t  mcp-server-uyuni .
```

Then, you can use `docker run -i --rm  --env-file .venv/config mcp-server-uyuni` at any of the mcp-client configurations explained above.

## Release Process

To create a new release for `mcp-server-uyuni`, follow these steps.

1. **Create a release branch:** `git fetch upstream && git checkout upstream/main -b release-x.y.z`. Assuming upstream is the remote alias for the upstream git
2.  **Update Documentation (`README.md`):**
    *   Ensure the list of available tools under the "## Tools" section is current and reflects all implemented tools in `srv/mcp-server-uyuni/server.py`.
    *   Review and update any screenshots in the `docs/` directory and their references in this `README.md` to reflect the latest UI or functionality, if necessary.
    *   Verify all usage instructions and examples are still accurate.
3.  **Update Test Cases (`TEST_CASES.md`):**
    *   Refer to the "How to Update for a New Tag/Release" section within `TEST_CASES.md`.
4.  **Commit Changes:** Commit all the updates to `README.md`, `TEST_CASES.md`, and any other changed files.
5.  **Update version in pyproject.toml:** Use semantic versioning to set the new version.
6.  **Update uv.lock:** Run `uv lock` to update uv.lock file with the version set in pyproject.toml
6.  **Update release/packages/ files**:
    * Update version and package dependencies in release/packages/mlm/python-mcp-server-mlm/python-mcp-server-mlm.spec
7.  **Commit Changes:** Commit with message "Bump version to vX.Y.Z"
7.  **Update CHANGELOG.md:**
    *   Generate the changelog using `conventional-changelog-cli`. If you don't have it installed globally, you can use `npx`.
    *   The command to generate the changelog using the `conventionalcommits` preset and output it to `CHANGELOG.md` (prepending the new changes) is:
        ```bash
        npx conventional-changelog-cli -p conventionalcommits -i CHANGELOG.md -s
        ```
    *   Get the full commit history since latest tag with "git log vVERSION..HEAD", where VERSION is the last released version.
    *   Ask gemini to review the CHANGELOG.md file with the commit history.
    *   Commit the updated `CHANGELOG.md`.
8. **Push the branch and create a new Draft Pull Request** `git push upstream release-x.y.z` . Assuming upstream is the remote alias for `git@github.com:uyuni-project/**mcp-server-uyuni.git`.
9. **Update the list of issues** at [https://github.com/uyuni-project/mcp-server-uyuni/issues](https://github.com/uyuni-project/mcp-server-uyuni/issues)
10. Test the container: Run the tests with the release branch and open new issues.
11. **DECISION POINT**: Look at the list of open issues and decide if it is "good enough" to release with this known issues. As a general rule, you need to understand what is more important: time vs quality. If this is a planned "beta" or "tech preview" or "prototype", unless the issues break an important feature you want to demonstrate, you should continue with the release, as time is more important at this point to get feedback asap. If this is the base for a supported product, then quality is more important and you should stop the release at this point.
12.  **Create Git Tag:** Create a new Git tag for the release (e.g., `git tag vX.Y.Z`). Follow [semantic versioning rules](https://semver.org/).
```
git tag -a v1.0.0 -m "Release v1.0.0"
```
13. **Push your tag** `git push upstream v1.0.0`.
14. **Merge into the main branch**: Merge the PR with a **MERGE COMMIT** to preserve commit history. Never merge with rebase option!!!
15.  **Automated Build and Push:** Pushing the tag to GitHub will automatically trigger the "Docker Publish" GitHub Action. This action builds the Docker image and pushes it to the GitHub Container Registry (`ghcr.io`) with tags for the specific version (e.g., `v0.3.0`) and major.minor (e.g., `v0.3`). Pushing to `main` will update the `latest` tag.
16.  **Test the container:** Pull the newly published image from `ghcr.io` and run the tests in `TEST_CASES.md` against it.
    `docker run -i --rm --env-file .venv/config ghcr.io/uyuni-project/mcp-server-uyuni:VERSION` (replace VERSION with the new tag).
17. Write an Announcement text to be shared with email or social networks
18. Announce it