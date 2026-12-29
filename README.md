# Hint Competitive Intelligence MCP Server

**Know what your competitors are doing, and what to do about it, directly inside your AI agent.**

Hint is competitive intelligence for founders, product, sales and marketing teams. Connect Claude, ChatGPT, Claude Code, Codex, or any MCP client to your Hint workspace over a hosted, read-only remote MCP server (`https://api.runhint.com/mcp`) to ask what changed at your competitors, pull dated implications and recommended moves, and verify every claim with cited sources.

- **Website:** [Hint competitive intelligence](https://runhint.com)
- **Claude Directory:** [Hint Competitive Intelligence on Claude](https://claude.ai/directory/hint)
- **Setup guide:** [Hint MCP setup guide](https://runhint.com/connect)
- **Live example output (no sign-up):** [AI coding tools competitive radar](https://runhint.com/radar/ai-coding-tools)
- **Pricing:** [Hint pricing](https://runhint.com/pricing)

## Server Details

| Setting | Value |
|---|---|
| **Server URL** | `https://api.runhint.com/mcp` |
| **Transport** | Streamable HTTP (remote) |
| **Authentication** | OAuth 2.0 in the browser (no API key required) |
| **Access** | Read-only (`competitors`, `insights`, `updates`) |
| **Plan requirement** | Included on Starter, Team, and Business plans |

## Quick Setup

Full per-client instructions (including a one-click Claude connector link and a copyable setup prompt) are available in the [Hint MCP setup guide](https://runhint.com/connect).

### Claude (claude.ai & Desktop)

Install directly from the official **[Claude Directory listing for Hint Competitive Intelligence](https://claude.ai/directory/hint)** and sign in with your Hint account.

Or add it manually:

1. Open **Settings -> Connectors**.
2. Choose **Add custom connector**, name it `Hint`, and paste:
   ```text
   https://api.runhint.com/mcp
   ```
3. Choose **Connect** and sign in with your Hint account when the browser opens.

### Claude Code

```bash
claude mcp add --transport http hint https://api.runhint.com/mcp
```

Then run `/mcp` inside Claude Code, choose `hint`, and sign in with your Hint account.

### ChatGPT

1. Open **Settings -> Apps** and enable **Developer mode** under Advanced settings.
2. Create an app named `Hint`, paste `https://api.runhint.com/mcp` as the MCP server URL, and keep **OAuth** as the sign-in method.
3. Choose **Connect** and sign in with your Hint account.

### Codex

```bash
codex mcp add hint --url https://api.runhint.com/mcp
codex mcp login hint
```

### Antigravity

1. Open **Plugins -> Installed -> MCP Servers**.
2. Choose **Add MCP Server -> Custom**, paste `https://api.runhint.com/mcp` as the Server URL, and click **Authenticate**.

### Hermes

```bash
hermes mcp add hint https://api.runhint.com/mcp
hermes mcp login hint
```

Sign in with the terminal command: the Connect button in the Hermes app does not complete it. Start a new session afterwards.

### Any Other Remote MCP Client

Add a remote **Streamable HTTP** MCP server at `https://api.runhint.com/mcp` with browser **OAuth** authentication. Clients that require a pre-registered client ID before sign-in are not supported yet.

## Available Tools (Read-Only)

All tools operate strictly on the workspace of the signed-in Hint account and never modify workspace state.

| Tool | Description |
|---|---|
| `list_competitors` | Lists the competitors tracked in your Hint workspace, their IDs, domains, and monitoring status. |
| `list_insights` | Lists the newest published insights about your tracked competitors (what changed and why it matters). Supports `competitorId`, `since`, and `limit` filters. |
| `get_insight` | Returns a single insight in full: summary, implications, recommended moves, outlook, what to watch for, and cited updates with source links. |
| `search_updates` | Searches individual competitor updates by `competitorId`, `type`, `query`, `since`, `limit`, and pagination `cursor`. |
| `get_update` | Returns a single update along with its cited sources (publisher, title, link, and date). |

## Example Questions

Once connected, try asking your agent:

- `"List my competitors in Hint and tell me the most recent insight about each."`
- `"What changed at [Competitor] in the last 30 days, and what should we watch for next?"`
- `"Search Hint updates for pricing changes across my tracked competitors and cite every source."`
- `"Draft a one-page sales battlecard update for [Competitor] using the latest Hint insights."`

## FAQ

**What does the Hint MCP server do?**
It connects your AI assistant or coding agent directly to your Hint competitive intelligence workspace so you can read tracked competitors, dated insights, implications, recommended moves, and cited updates without leaving your workflow.

**Do I need an API key?**
No. Your client opens a Hint sign-in page in your browser using OAuth 2.0, and you sign in with your existing Hint account.

**Can my agent change anything in Hint?**
No. All five tools are strictly read-only. Connected agents can read competitors, insights, and updates, and cannot add, edit, or delete anything in your workspace.

**Which Hint plans include MCP access?**
Starter, Team, and Business plans include MCP server access at no extra charge. The Free plan does not. See [Hint pricing](https://runhint.com/pricing) for current plan details.

## Troubleshooting

| What you see | What to do |
|---|---|
| `Your plan does not include agent access. See plans: https://runhint.com/pricing` | Agent access is included on Starter, Team and Business. |
| `Finish setting up Hint at runhint.com, then ask again` | Finish setting up your workspace, then ask again. |
| Your client asks for a client ID before sign-in | Such clients are not supported yet. |
| You signed in but the Hint tools are missing | Start a new session. Hermes needs one after sign-in. |
| Your client asks you to sign in again, or shows `You disconnected this agent in Hint. To use it again, allow it in Hint under Settings, Connected agents` | The agent was disconnected in Hint. Choose **Allow again** under **Settings -> Connected agents** first, then sign in from your client. |
| A message that starts with `Too many calls` | Wait for the time it gives, then ask again. |
| `No insights to show: insights appear once Hint has learned the landscape, and updates are available meanwhile through search_updates.` | No insight exists yet. Ask your agent for recent updates in the meantime. |

## Security & Privacy

- **Read-only by design:** Connected agents can only read competitors, insights, and updates from the authenticated workspace. They cannot add, edit, or delete data.
- **No API key needed:** You sign in with OAuth in your browser.
- **Revocation:** Disconnect the agent in Hint under **Settings -> Connected agents**. The agent is refused from its next request on, and stays out until you choose **Allow again**, even if someone signs in from it. Removing Hint in your client only removes it from that client.

See [SECURITY.md](./SECURITY.md), the [Privacy policy](https://runhint.com/privacy), and the [Security overview](https://runhint.com/security) for details.

## Related Resources

- [How to track competitors](https://runhint.com/resources/how-to-track-competitors) (practical weekly competition tracking routine)
- [Competitive analysis template](https://runhint.com/resources/competitive-analysis-template) (ungated CSV, Markdown, and comparison grid)
- [Sales battlecard template](https://runhint.com/resources/sales-battlecard-template) (one-page, dated battlecard format for sales teams)

## Support

- Questions or setup help: `hello@runhint.com`
- Documentation: [Hint MCP setup guide](https://runhint.com/connect)
