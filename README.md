# ilert MCP server

The official [Model Context Protocol](https://modelcontextprotocol.io/introduction) (MCP) server for [ilert](https://www.ilert.com/). It lets an AI assistant look up who is on call, work on alerts and incidents, and change your ilert setup.

ilert hosts the server, so there is nothing to install. It works with any MCP client that supports Streamable HTTP and can send an `Authorization` header.

| Setting | Value |
| --- | --- |
| URL | `https://mcp.ilert.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | An ilert API key, sent as `Authorization: Bearer YOUR_API_KEY` |

## Connect your client

1. In [ilert](https://app.ilert.com), click your avatar at the right end of the top bar, choose **API keys** and [create an API key](https://docs.ilert.com/developer-docs/rest-api/api-keys). All three permissions start selected. Clear **Write permission** and **Delete permission** unless the assistant should change or delete things.

2. Add the server to your client. Many clients take the settings as JSON. Field names differ between clients, above all the value of `type`, so check your client's documentation.

   ```json
   {
     "mcpServers": {
       "ilert": {
         "type": "streamableHttp",
         "url": "https://mcp.ilert.com/mcp",
         "headers": {
           "Authorization": "Bearer YOUR_API_KEY"
         }
       }
     }
   }
   ```

   The key you copy from ilert starts with `Bearer `. Replace `YOUR_API_KEY` with only the part after it. If the client asks how to sign in, choose the API key, not OAuth.

3. Ask the assistant: *Show my ilert profile.* It answers with the user your key belongs to.

### Clients without remote servers

If your client only starts local servers, or doesn't send the header, let [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) pass the calls on. It needs Node.js.

```json
{
  "mcpServers": {
    "ilert": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://mcp.ilert.com/mcp",
        "--header",
        "Authorization: Bearer ${ILERT_AUTH_TOKEN}"
      ],
      "env": {
        "ILERT_AUTH_TOKEN": "YOUR_API_KEY"
      }
    }
  }
}
```

## What the assistant can do

- **Alerts:** list and read alerts, create, accept, resolve, escalate and reroute them, add responders and comments
- **Incidents:** list, declare and update incidents
- **On-call and setup:** look up who is on call, schedules, escalation policies, alert sources, services and users
- **The rest of the ilert API:** generic tools look up and call most operations of the [ilert REST API](https://docs.ilert.com/developer-docs/rest-api/api-reference), including creating, changing and deleting your setup

Your client lists the tools with their descriptions.

> [!WARNING]
> Changes apply at once and can notify people, and a deletion can't be undone. The assistant acts as the user who created the API key, so with an admin's key it can also change and delete users and teams. Keep your client's approval prompt on for the tools that change something, or use a key with only **Read permission**.

The server never returns integration keys or alert source credentials, and it can't reach connectors, service accounts or API keys.

## Documentation

- [ilert MCP server](https://docs.ilert.com/ai-and-agents/mcp/ilert-mcp-server-hosted): what the assistant can and can't do, and security
- [Connect ilert to an LLM](https://docs.ilert.com/developer-docs/mcp-server/connect-ilert-to-an-llm): steps for specific clients, and troubleshooting
