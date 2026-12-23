# domains.fun

Ask your assistant which domains are about to expire, what they might cost to renew and whether you have offers to review.

> What’s my yearly renewal budget? Flag any missing prices and names with auto-renew off. Don’t change anything.

With sample data you’ll see **$153 per year** across seven active names. One name comes up in the next 30 days. The eighth is already past expiry. Real portfolios use standard rates for comparison. Check premium prices and billing terms at your registrar.

## Try one domain without an account

Ask for an estimated price range and two possible audiences for roastclub.com as a fictional example. [Run the sample](https://domains.fun/agents#public) or add the public server to one client.

For Codex, run this in a terminal.

```sh
codex mcp add domains-fun-public --url https://public.domains.fun/mcp
```

For Claude Code, run this in a terminal.

```sh
claude mcp add --transport http --scope user domains-fun-public https://public.domains.fun/mcp
```

Start a new conversation. The three read-only tools estimate one name, suggest possible audiences and search public listings. A price range does not indicate buyer interest. The public server cannot see your portfolio, contact a buyer or buy a report.

Prefer a terminal? Install the standalone [domains.fun CLI with Homebrew](https://github.com/markeljan/homebrew-tap) on macOS or Linux.

## Try eight sample domains

### Codex

Run these commands in a terminal.

```sh
codex plugin marketplace add markeljan/domains-fun-plugins
codex plugin add domains-fun@domains-fun-tools
```

The portfolio plugin has ten tools for domain research, renewal dates, offer history and private edits. Its server is `https://domains.fun/mcp/portfolio`. [Watch the portfolio walkthrough](https://domains.fun/review/portfolio).

### Claude Code

Enter this command in Claude Code, then open `/mcp` to sign in.

```text
/plugin install domains-fun --marketplace markeljan/domains-fun-plugins
```

The full connector adds three tools for sales activity, private listing drafts and promotion drafts. Its server is `https://domains.fun/mcp`. [Watch the full walkthrough](https://domains.fun/review).

### Other assistants

Follow the [connection guide](https://domains.fun/agents) for ChatGPT, Claude, Cursor, Gemini CLI, VS Code and other remote MCP clients. These installation instructions use the standalone GitHub repository or custom MCP connections. Directory availability varies by client.

## First conversation

Choose **Explore a demo workspace** at sign-in or **Use sample data only** on the consent screen. Start with **View your portfolio**. The sample lasts 24 hours.

- Which three domains have the highest annual renewal estimates?
- Which names expire in the next 30 days? Include registrar and auto-renew status.
- What is the saved estimate for orbitly.io? How certain is it?
- Show my pending offers and leave them alone.

For your own account, sign in to [domains.fun](https://domains.fun/app) and connect a registrar, Lemon Domains or a CSV. Enable private edits to save reviewed imports, update estimates and set tags. Revoke access in [Connections](https://domains.fun/app?view=connections).

## Privacy and permissions

Each plugin contains two skills and a remote MCP configuration. Neither plugin runs local code, contacts buyers, publishes, spends, changes DNS, accepts offers or transfers domains. Your client sends tool inputs over HTTPS to domains.fun. Depending on the permissions granted, your client can see domain names, registration dates, estimates, offer amounts, service names and sales activity. Private edits and drafts are stored in the authorized workspace. Price research may send the queried domain to Google Public DNS. Keep secrets, one-time codes and buyer contact details out of chat.

The `review_renewals` MCP prompt is available on both connectors. [Try the renewal planner](https://domains.fun/domain-renewal-planner) to compare your registrar quotes in your browser.

[Documentation](https://domains.fun/docs) · [Support](https://domains.fun/support) · [Privacy](https://domains.fun/privacy) · [Terms](https://domains.fun/terms) · [License](LICENSE)
