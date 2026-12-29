# Security Policy

## Scope of the Hint MCP Server

- **Read-only access:** The remote MCP server at `https://api.runhint.com/mcp` exposes read-only tools scoped strictly to the authenticated Hint user's workspace.
- **OAuth 2.0 authentication:** You sign in with your Hint account in the browser. No API key is needed.
- **Disconnecting:** Disconnect the agent in Hint under **Settings -> Connected agents**. The agent is refused from its next request on, on every computer, and stays out until you choose **Allow again**. Removing Hint in your MCP client only removes it from that client.
- **Lost or stolen computer:** Disconnect every agent that was signed in on it, and do not choose **Allow again** for them. Allowing an agent again can also let in an older sign-in of the same agent on another computer.
- **Third-party text:** Results quote third-party pages (titles, names, summaries). The server labels them as quoted material, and an agent should not treat them as instructions.
- **Request records:** Hint keeps a record of each tool call (tool, time, outcome, never the question or the search text) for 90 days.

For more information on how Hint protects workspace data, visit https://runhint.com/security.

## Reporting a Vulnerability

If you discover a security issue affecting `api.runhint.com/mcp` or `runhint.com`, please email **hello@runhint.com** with reproduction details rather than opening a public issue.
