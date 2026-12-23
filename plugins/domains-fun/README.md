# domains.fun

Bring registrations, renewals, price research and incoming offers into one conversation. Find out which names need attention this month, compare estimates with past sales and prepare a private listing for review.

## Try it with a sample portfolio

In Claude Code, run the following command.

```text
/plugin install domains-fun --marketplace markeljan/domains-fun-plugins
```

Open `/mcp` and authorize domains.fun. In other clients, use the [connection guide](https://domains.fun/agents) or add `https://domains.fun/mcp` as a remote Streamable HTTP server with OAuth.

Choose **Explore a demo workspace** at sign-in, then **View your portfolio**. The demo lasts 24 hours. It contains eight sample domains and one example offer. No email or registrar account is required.

Try asking these questions.

- What’s my annual renewal estimate? Include the number of prices that are missing.
- Which of my domains expire in the next 30 days?
- Show the estimate and evidence for orbitly.io. How confident should I be?
- Do I have any open offers? Leave them untouched.

## Connect your own portfolio

Sign in to [domains.fun](https://domains.fun/app). Connect Lemon Domains, add a registrar or paste a list. To import through chat, allow **Import and organize privately** and ask for an import preview. Check the names and expiry dates before confirming. **Prepare sales drafts** is optional. It lets you draft copy and propose promotions for review.

The connector cannot publish a listing, email buyers, spend money, accept a bid, make a transfer or change DNS. Estimated values are uncertain. Review each decision yourself.

## Data and permissions

The plugin contains two skills and a remote MCP configuration. It runs no local commands. The client sends tool arguments, such as a domain, import list, tag or draft, to domains.fun over HTTPS. Granted access can return domain records, estimates, offer amounts, activity and service names to your client. Portfolio edits and drafts are stored in your workspace. An appraisal may send the queried domain to Google Public DNS.

Keep registrar keys, passwords, buyer contact details and one-time codes out of chat. To disconnect an assistant, revoke its access under [Connections](https://domains.fun/app?view=connections).

[Documentation](https://domains.fun/docs) · [Support](https://domains.fun/support) · [Privacy](https://domains.fun/privacy) · [Terms](https://domains.fun/terms)
