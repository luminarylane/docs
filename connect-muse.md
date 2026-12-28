# Connect Muse

Add Lane to Muse, Meta's AI app, by telling it to, sign in, and approve the connection on one page. Read [Connect your AI agent](connect-your-ai-agent.md) first for what your agent can and cannot do.

## Before you start

- Muse has no connectors or settings page. You add a connector by chatting with Muse, as below.
- Lane's address:

```
https://mcp.luminarylane.app/mcp
```

## Steps

1. Start a new chat in Muse and send this message:

   > Create a custom connector named Lane. Its MCP server URL is https://mcp.luminarylane.app/mcp. It uses OAuth, so sign me in to Lane when it asks.

2. Muse opens Lane's sign-in. Sign in to your Lane account.
3. On the approval page, check the name and the address it sends you back to (for Muse this is an `agent.meta.ai` address), wait a second for **Allow** to become active, and press **Allow**.
4. Back in Muse, ask something like "List my brands in Lane."

<!-- TODO(screenshot): the approval page showing an agent.meta.ai address -->
<!-- TODO(screenshot): Muse listing brands from a test brand -->

## Good to know

- Muse sets itself up with Lane automatically. You do not need to enter a client ID or a client secret, and you do not need to ask us to set anything up.
- Muse asks Lane for a new sign-in only when it next needs one, so a connector you have not used for a while may take a moment on its first request.
- If you did not just add that connector yourself, press **Cancel** on the approval page.

## Troubleshooting

See [Connect your AI agent](connect-your-ai-agent.md#troubleshooting). If Muse cannot connect, or says it cannot reach Lane, start a new chat and send the message above again.
