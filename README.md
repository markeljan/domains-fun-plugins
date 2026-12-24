# domains.fun

Ask your assistant which domains are about to expire, what they might cost to renew and whether you have offers to review.

> What’s my yearly renewal budget? Flag any missing prices and names with auto-renew off. Don’t change anything.

With sample data you’ll see **$153 per year** across seven active names. One name comes up in the next 30 days. The eighth is already past expiry. Real portfolios use standard rates for comparison. Check premium prices and billing terms at your registrar.

## Free domain research skill

> Use domain-research on roastclub.com as a fictional example. Explain the price range, show two similar sales if available and suggest two audiences.

[Run a sample](https://domains.fun/agents#public) · [Read the skill](skills/domain-research/SKILL.md) · [Download the ZIP](https://domains.fun/downloads/domain-research.zip)

The skill sends one public name to domains.fun through public MCP or an HTTPS request when your assistant has those tools. It needs no account. It cannot contact buyers or change your portfolio. With no network access, it offers a link to the web tool.

In a project using Node.js 22.20 or later, choose your assistant when prompted. Add `--list` to preview the choices. Set `DISABLE_TELEMETRY=1` in your environment to opt out of Skills CLI telemetry.

```sh
npx --ignore-scripts skills@1.12.2 add markeljan/domains-fun-plugins --skill domain-research
```

In Claude, download the ZIP and use **Customize → Skills → Upload a skill** where available. [Setup and other clients](https://domains.fun/agents#skills).

To compare a portfolio, [find buyer ideas in your browser](https://domains.fun/bulk-domain-buyer-finder). Your list stays on your device. Choose a single name before opening a company search.

## Connect the public MCP server

Add the server to one client to get the estimate, audience ideas and public listings as tools.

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
