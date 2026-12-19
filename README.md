# Sphere Vault

Sphere Vault is one secure vault for connectors and credentials shared across AI assistants.

Users connect their accounts once, control read and write access for each connector, and let their chosen AI act through Sphere MCP without seeing raw credentials. The remote MCP server exposes 411 tools over OAuth.

## MCP endpoint

`https://mcp.getsphere.xyz/mcp`

Transport is Streamable HTTP. Authentication uses OAuth (scopes `connectors:read` and `connectors:write`). Users sign in to Sphere Vault and approve access during connection. There is no local process to run and no API key to configure.

## Install

### Cline

Add to `cline_mcp_settings.json` (MCP Servers → Configure → Configure MCP Servers), or use MCP Servers → Remote Servers with Server Name `sphere-vault`, Server URL `https://mcp.getsphere.xyz/mcp`, and Transport Type **Streamable HTTP**:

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

Then click **Authenticate** and complete the Sphere Vault OAuth sign-in in the browser. Agent-oriented setup notes are in [`llms-install.md`](llms-install.md).

### Kiro and other MCP clients

```json
{
  "mcpServers": {
    "sphere-vault": {
      "url": "https://mcp.getsphere.xyz/mcp"
    }
  }
}
```

Then complete the OAuth sign-in when prompted.

## Website

https://getsphere.xyz

## Privacy Policy

https://getsphere.xyz/consumer/privacy-policy

## Terms of Service

https://getsphere.xyz/consumer/terms-of-service

## Support

contact@getsphere.xyz
