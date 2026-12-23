# domains.fun

Which names expire this month? How much of your portfolio’s estimated value comes from three names? What offers are still open? Connect your domain portfolio to an assistant and ask it directly.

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

- Which names expire in the next 30 days? Include registrar and auto-renew status.
- What is the saved estimate for orbitly.io? How certain is it?
- Show my pending offers and leave them alone.

For your own account, sign in to [domains.fun](https://domains.fun/app) and connect a registrar, Lemon Domains or a CSV. Enable private edits to save reviewed imports, update estimates and set tags. Revoke access in [Connections](https://domains.fun/app?view=connections).

## Privacy and permissions

Each plugin contains two skills and a remote MCP configuration. Neither plugin runs local code, contacts buyers, publishes, spends, changes DNS, accepts offers or transfers domains. Your client sends tool inputs over HTTPS to domains.fun. Depending on the permissions granted, your client can see domain names, registration dates, estimates, offer amounts, service names and sales activity. Private edits and drafts are stored in the authorized workspace. Price research may send the queried domain to Google Public DNS. Keep secrets, one-time codes and buyer contact details out of chat.

[Documentation](https://domains.fun/docs) · [Support](https://domains.fun/support) · [Privacy](https://domains.fun/privacy) · [Terms](https://domains.fun/terms) · [License](LICENSE)
