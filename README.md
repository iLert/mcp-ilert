# ilert MCP server

The official [Model Context Protocol](https://modelcontextprotocol.io/introduction) (MCP) server for [ilert](https://www.ilert.com/). It lets Claude, ChatGPT and other AI agents work with your ilert account: they look up who is on call, work on alerts and incidents, and change your setup.

ilert hosts the server, so there is nothing to install.

| Setting | Value |
| --- | --- |
| URL | `https://mcp.ilert.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | An ilert API key, sent as `Authorization: Bearer YOUR_API_KEY`, or a sign-in with OAuth |

## Connect your client

There are three ways to connect. All three give your agent the same tools.

### Claude

ilert is listed in Claude's Connectors Directory. Add it there and sign in with your ilert account. You need no API key.

### Any client with an API key

1. [Create an API key](https://docs.ilert.com/developer-docs/rest-api/api-keys#create-an-api-key) in ilert. All three permissions start selected. Clear **Write permission** and **Delete permission** unless your agent should change or delete things.

2. Add the server to your client. Many clients take the settings as JSON:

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

   The key you copy from ilert starts with `Bearer `. Replace `YOUR_API_KEY` with only the part after it. Field names differ between clients, above all the value of `type`, so check your client's documentation.

If your client only starts local servers, use the [`mcp-remote` configuration](https://docs.ilert.com/developer-docs/mcp-server/connect-ilert-to-an-llm#clients-without-remote-servers).

### Any client with OAuth

If your client signs in with OAuth and lets you enter a client ID, register it as an app in ilert and enter the app's client ID and secret in your client. [Connect your client](https://docs.ilert.com/developer-docs/mcp-server/connect-ilert-to-an-llm#connect-your-client) has the steps.

### Claude Code

For Claude Code, we recommend the [ilert CLI](https://docs.ilert.com/developer-docs/client-libraries/ilert-cli).

## Check that it works

Ask your agent: *Show my ilert profile.* It answers with your ilert user.

## What your agent can do with it

Your agent has dedicated tools for what on-call and DevOps engineers need every day: working on alerts and incidents, and looking up who is on call. For everything beyond that, it uses generic tools, which reach most of the rest of the ilert API.

- **Alerts:** list and read alerts, create, accept, resolve, escalate and reroute them, add responders and comments
- **Incidents:** list, declare and update incidents
- **On-call and setup:** look up who is on call, schedules, escalation policies, alert sources, services and users
- **The rest of the ilert API:** generic tools let your agent look up an operation of the [ilert REST API](https://docs.ilert.com/developer-docs/rest-api/api-reference), read its parameters and call it. That includes creating, changing and deleting your setup

Your client lists the tools with their descriptions.

## Documentation

[Connect ilert to an LLM](https://docs.ilert.com/developer-docs/mcp-server/connect-ilert-to-an-llm) has every step, what the tools can't do, and troubleshooting.
