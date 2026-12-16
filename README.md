# ilert MCP server

The official [Model Context Protocol](https://modelcontextprotocol.io/introduction) (MCP) server for [ilert](https://www.ilert.com/). It lets Claude, ChatGPT and other AI agents work with your ilert account.

ilert hosts the server at `https://mcp.ilert.com/mcp`, so there is nothing to install.

## Connect your agent

Connect from your agent's official listing where there is one. Every other agent connects with an API key or with OAuth. For the full steps, see [Connect ilert to an LLM](https://docs.ilert.com/developer-docs/mcp-server/connect-ilert-to-an-llm#connect-your-client).

<details>
<summary>Claude</summary>

ilert is in Claude's [Connectors Directory](https://claude.ai/directory/ilert). Add it there and sign in with your ilert account. You need no API key.

For a team, an owner adds ilert under **Organization settings** → **Connectors**. Each person then signs in with their own ilert account.

</details>

<details>
<summary>Claude Code</summary>

For Claude Code, we recommend the [ilert CLI](https://docs.ilert.com/developer-docs/client-libraries/ilert-cli). Install it and sign in:

```bash
curl -sL https://raw.githubusercontent.com/iLert/ilert-cli/master/install.sh | bash -
ilert auth login
```

Then tell Claude Code once that the CLI is there, for example in `CLAUDE.md`:

```
The ilert CLI is installed, use it for anything alert- and incident-management related, see `ilert --help`.
```

Claude Code can also use the ilert connector from Claude. Once you have added it there, it is available in Claude Code when you are signed in with the same Claude account. Run `/mcp` to see it.

</details>

<details>
<summary>Other agents, with an API key</summary>

1. [Create an API key](https://docs.ilert.com/developer-docs/rest-api/api-keys#create-an-api-key) in ilert. All three permissions start selected. Clear **Write permission** and **Delete permission** unless your agent should change or delete things.

2. Add the server to your agent. Many agents take the settings as JSON:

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

   The key you copy from ilert starts with `Bearer `. Replace `YOUR_API_KEY` with only the part after it. Field names differ between agents, above all the value of `type`, so check your agent's documentation.

</details>

<details>
<summary>Other agents, with OAuth</summary>

If your agent signs in with OAuth and lets you enter a client ID, register it as an app in ilert:

1. In ilert, click your avatar and choose **Marketplace**. On the **Applications** tab, create an application.

2. In the app's settings, enter your agent's redirect URL. Then copy the client ID and the client secret.

3. Add the server `https://mcp.ilert.com/mcp` to your agent with both values, and sign in to ilert.

[Connect ilert to an LLM](https://docs.ilert.com/developer-docs/mcp-server/connect-ilert-to-an-llm#connect-your-client) has the details.

</details>

## Getting started

Once your agent is connected, ask in plain language and let it pick the tools.

**Example prompts:**

```
Who is on call right now?
```

```
Show me the open alerts and accept the one about the checkout API.
```

```
Declare an incident for the payment outage and link the alert to it.
```

## What your agent can do with it

Your agent has dedicated tools for what on-call and DevOps engineers need every day: working on alerts and incidents, and looking up who is on call. For everything beyond that, it uses generic tools, which reach most of the rest of the ilert API.

- **Alerts:** list and read alerts, create, accept, resolve, escalate and reroute them, add responders and comments
- **Incidents:** list, declare and update incidents
- **On-call and setup:** look up who is on call, schedules, escalation policies, alert sources, services and users
- **The rest of the ilert API:** generic tools let your agent look up an operation of the [ilert REST API](https://docs.ilert.com/developer-docs/rest-api/api-reference), read its parameters and call it. That includes creating, changing and deleting your setup

Your agent lists the tools with their descriptions.

---

#### Documentation

[Connect ilert to an LLM](https://docs.ilert.com/developer-docs/mcp-server/connect-ilert-to-an-llm) has every step, what the tools can't do, and troubleshooting.

#### License

[MIT](./LICENSE)
