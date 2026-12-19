# Sphere Vault — installation instructions for AI agents (Cline / Kiro / any MCP client)

Sphere Vault is a **remote** MCP server. There is nothing to clone, build, or run locally, and no API key, token, or environment variable to configure. Do not ask the user for a password, API key, or raw credential at any point — authentication is OAuth in the browser, and the AI never sees the user's raw credentials.

- **Endpoint:** `https://mcp.getsphere.xyz/mcp`
- **Transport:** Streamable HTTP
- **Auth:** OAuth (scopes `connectors:read`, `connectors:write`). The server answers unauthenticated requests with `401` and a `WWW-Authenticate` challenge pointing at its OAuth protected-resource metadata; the client then runs the browser sign-in flow.
- **Tools:** 411 read/write tools across the connectors and credentials in the user's one Sphere Vault, shared across AI assistants. The user connects accounts once and controls read/write access per connector.

## Cline

Add this entry to `cline_mcp_settings.json` (MCP Servers → Configure → Configure MCP Servers), merging into any existing `mcpServers` object. The `"type": "streamableHttp"` field is required — omitting it makes Cline fall back to legacy SSE, which this server does not use. Do not add an `Authorization` header; a static header prevents Cline from starting the OAuth flow.

```json
{
  "mcpServers": {
    "sphere-vault": {
      "type": "streamableHttp",
      "url": "https://mcp.getsphere.xyz/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Equivalent UI path: MCP Servers → Remote Servers → Server Name `sphere-vault`, Server URL `https://mcp.getsphere.xyz/mcp`, Transport Type **Streamable HTTP** → Add Server. Then click **Authenticate** on the server row and complete the Sphere Vault OAuth sign-in in the browser.

## Kiro and other MCP clients

Use the standard remote-server config (this repository's `mcp.json`):

```json
{
  "mcpServers": {
    "sphere-vault": {
      "url": "https://mcp.getsphere.xyz/mcp"
    }
  }
}
```

Then complete the OAuth sign-in when the client prompts.

## Verify

After OAuth completes, the server `sphere-vault` should connect and list its tools. A first check is to ask which accounts are connected in Sphere Vault. If the server shows an Authenticate button or a 401, that is expected before sign-in — run the OAuth flow rather than adding headers or keys.

## Support

- Website: https://getsphere.xyz
- Support: contact@getsphere.xyz
- Contact: vince@getsphere.xyz
