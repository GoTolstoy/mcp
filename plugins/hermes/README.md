# Tolstoy for Hermes Agent

Tolstoy is the agentic platform for AI-native ecommerce brands. This Agent Plugins v1 package connects Hermes Agent to your Tolstoy workspace through Tolstoy's hosted MCP server, `https://apilb.gotolstoy.com/mcp/v1/mcp`. It holds configuration only (`plugin.json` and `mcp.json`) and no local code.

## What you can do

- Search your store's products and read your brand profile.
- Search your media library, read a media item's details, and upload images and videos.
- Ask the Tolstoy Agent to create images and videos from your products, and read the generations it saves.
- Find your saved models, templates and projects.
- Read your workspace's credit usage and your store's analytics report.

The full tool list is in the [repository README](https://github.com/GoTolstoy/mcp#tools).

## Sign-in

The server uses OAuth 2.1 with PKCE, and a package's `mcp.json` can't turn OAuth on. After installing the plugin, add the same server to your Hermes `config.yaml` with OAuth, which replaces the package's entry:

```yaml
mcp_servers:
  tolstoy:
    url: https://apilb.gotolstoy.com/mcp/v1/mcp
    auth: oauth
    trust: untrusted
```

Hermes then opens your browser to sign in to Tolstoy. There's no API key to paste. See the Hermes [MCP config reference](https://hermes-agent.nousresearch.com/docs/reference/mcp-config-reference) for the OAuth options. If you don't have a Tolstoy workspace yet, create one at [platform.gotolstoy.com](https://platform.gotolstoy.com).

## Disclosure

- Every tool call goes to Tolstoy's hosted server (`apilb.gotolstoy.com`) and acts on the workspace you signed in to. The tool set is served by that server and can change without a new version of this package.
- Hermes stores and refreshes the OAuth token. The package reads no files and runs no commands.
- Some tools change your workspace or spend its credits: uploads, saving a model, Tolstoy Agent requests, generations and media analysis. The package marks the server `untrusted`, so Hermes asks before each tool call the server doesn't mark read-only. Keep `trust: untrusted` in your `config.yaml` entry to keep that behavior.

## Privacy, terms and support

- [Privacy policy](https://www.gotolstoy.com/privacy-policy)
- [Terms of use](https://www.gotolstoy.com/terms-of-use)
- Support: [support@gotolstoy.com](mailto:support@gotolstoy.com)
