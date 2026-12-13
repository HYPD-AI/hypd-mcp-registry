# Releasing

For the HYPD team. How to publish a new version of `io.github.HYPD-AI/ads` to the Official MCP Registry.

1. Bump `version` in `server.json` (the registry rejects a version it already has) and merge to `main`.
2. Go to **Actions** > **Publish to MCP Registry** > **Run workflow**. It publishes through GitHub OIDC as this repo, so no personal token is needed.
3. Check the result: `curl "https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.HYPD-AI/ads"`

Why the workflow: the registry only gives the `io.github.HYPD-AI/*` namespace to org Owners, and it no longer accepts `gh` CLI tokens. Publishing through GitHub OIDC from this repo avoids personal tokens entirely.
