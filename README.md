# ilert MCP server

The official [Model Context Protocol](https://modelcontextprotocol.io/introduction) (MCP) server for [ilert](https://www.ilert.com/). It lets Claude, ChatGPT and other AI agents work with your ilert account.

ilert hosts the server at `https://mcp.ilert.com/mcp`, so there is nothing to install. For details, see the [documentation](https://docs.ilert.com/developer-docs/mcp-server/connect-ilert-to-an-llm).

## Connect your agent

- **Claude:** [add ilert](https://claude.ai/directory/ilert) from the Connectors Directory.
- **Other agents:** connect with an [API key](https://docs.ilert.com/developer-docs/mcp-server/connect-ilert-to-an-llm#any-client-with-an-api-key), or with OAuth through [an app that you register in ilert](https://docs.ilert.com/developer-docs/mcp-server/connect-ilert-to-an-llm#any-client-with-oauth).
- **Coding agents:** for coding agents such as Claude Code or Codex, we recommend the [ilert CLI](https://docs.ilert.com/developer-docs/client-libraries/ilert-cli). They can still use the MCP server if you prefer it or your organization requires it.

[Connect ilert to an LLM](https://docs.ilert.com/developer-docs/mcp-server/connect-ilert-to-an-llm) has the steps for each.

## What your agent can do with it

The server gives your agent dedicated tools for what on-call and DevOps engineers need every day: working on alerts and incidents, and looking up who is on call. For everything beyond that, it adds generic tools, which reach most of the rest of the ilert API.

- **Alerts:** list and read alerts, create, accept, resolve, escalate and reroute them, add responders and comments
- **Incidents:** list, declare and update incidents
- **On-call and setup:** look up who is on call, schedules, escalation policies, alert sources, services and users
- **The rest of the ilert API:** generic tools let your agent look up an operation of the [ilert REST API](https://docs.ilert.com/developer-docs/rest-api/api-reference), read its parameters and call it.

## License

[MIT](./LICENSE)
