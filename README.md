# Patronage Loop

Project-scoped marketing operations through Patronage Loop's remote MCP server.

Installing this plugin configures the portable Patronage Loop skill and the remote Patronage Loop MCP endpoint together. Browser authentication is handled by Patronage Loop; never paste API keys into an agent conversation.

## Install in an Agent Plugins client

Install the repository root, `https://github.com/patronage/loop-plugin`, in a client that supports Agent Plugins 1.0.0. The root `plugin.json`, `skills/`, and `mcp.json` are the canonical portable package. The client discovers OAuth from the remote MCP endpoint and owns authorization and credential storage.

## Install in Codex CLI or Desktop

Until Codex can authenticate the portable package directly, add `patronage/loop-plugin` as a marketplace and install `patronage-loop@loop-plugin`. Choose Connect or run:

```bash
codex mcp login patronage-loop
```

Codex selects an available loopback callback port automatically. No global callback-port preference or setup script is required. The OAuth client is the Patronage-published profile `https://loop.patronage.com/oauth/codex-client-metadata.json`; it is not an OpenAI identity or endorsement.

For direct CLI setup instead of plugin installation:

```bash
codex mcp add patronage-loop --url https://loop.patronage.com/mcp --oauth-client-id https://loop.patronage.com/oauth/codex-client-metadata.json
codex mcp login patronage-loop
```

`codex mcp logout patronage-loop` clears local OAuth credentials but does not revoke the Loop Agent Connection.

## Claude and Cursor compatibility

In Claude Code, add `patronage/loop-plugin` as a marketplace and install `patronage-loop@loop-plugin`. In Cursor, add this repository as a private or team marketplace and install Patronage Loop from the marketplace. These host-native manifests are compatibility shims over the same skill and MCP endpoint. Restart the host after installation.

This repository is generated release output. Source changes are managed by Patronage and synchronized through a verified release process. Use [Issues](https://github.com/patronage/loop-plugin/issues) for bugs and feature requests. Public pull requests are not accepted.

- [Product](https://www.patronage.com/loop)
- [Privacy](https://loop.patronage.org/privacy)
- [Terms](https://loop.patronage.org/terms)
- [Support](https://loop.patronage.org/support)
- [Security](SECURITY.md)

Licensed under the MIT License.
