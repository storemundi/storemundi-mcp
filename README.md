# StoreMundi MCP

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-storemundi-storemundi-mcp-e5b5eef2/badge.svg)](https://www.tensorblock.co/mcp/servers/github-storemundi-storemundi-mcp-e5b5eef2)

Search European webshops by country, ecommerce platform and installed tools from your AI assistant. Track technology changes and enrich lists of domains.

[Documentation](https://storemundi.eu/api-docs/mcp/) · [StoreMundi](https://storemundi.eu/) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=storemundi)

## Connect

Add `https://storemundi.eu/mcp` as a remote **Streamable HTTP** server. Sign in with your StoreMundi account when prompted. StoreMundi hosts the service. This repository provides client settings and registry metadata.

### Claude Code

~~~sh
claude mcp add --transport http storemundi https://storemundi.eu/mcp
~~~

Open `/mcp` in Claude Code, select StoreMundi and authenticate.

### Cursor

The [StoreMundi plugin](.cursor-plugin/plugin.json) includes the remote MCP connection and six reusable skills for ecommerce market research, prospecting, company enrichment, customer lookalikes, technology intelligence and platform migration monitoring. Sign in with your StoreMundi account when prompted.

**Manual installation:**

Merge this into `.cursor/mcp.json` in your project, preserving existing servers.

~~~json
{
  "mcpServers": {
    "storemundi": { "url": "https://storemundi.eu/mcp" }
  }
}
~~~

### VS Code

Merge this into `.vscode/mcp.json` and start StoreMundi from the MCP server list.

~~~json
{
  "servers": {
    "storemundi": { "type": "http", "url": "https://storemundi.eu/mcp" }
  }
}
~~~

## Check the connection

Ask your assistant to **use StoreMundi to list the available countries**. If it cannot find `list_countries`, check the endpoint and restart the connection. If authentication fails, reconnect your account.

## Try these prompts

- Count Dutch Shopify stores using Klaviyo. Return only the count.
- Show five Belgian WooCommerce stores. Include domain and detected marketing tools.
- Find recent ecommerce platform changes in Germany. Include the previous platform when available.
- Find shops similar to a domain I provide and explain what they share.

## Access and usage

For clients without OAuth, store a [StoreMundi API key](https://storemundi.eu/account/#api) in your client's secret store and pass it in the `Authorization` header as `Bearer <API_KEY>`. Keep credentials out of Git and shared prompts.

Your plan's API limits apply. Review exports, saved list changes, watches and webhooks before approving them.

Registry ID: `eu.storemundi/mcp`

## Kiro

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=storemundi&config=%7B%22url%22%3A%22https%3A%2F%2Fstoremundi.eu%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)

Sign in when Kiro requests authorization. For task-specific guidance, see the [StoreMundi Power for Kiro](kiro/README.md).

## Plugin license

The Cursor plugin configuration and bundled skills are [MIT-licensed](.cursor-plugin/LICENSE). The hosted StoreMundi service, database and private server source code are not licensed by this repository.

## Privacy and support

[Privacy Policy](https://storemundi.eu/privacy/) · Support: info@storemundi.eu

