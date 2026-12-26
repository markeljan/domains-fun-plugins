# domains.fun for Claude

Compare offers, check a potential buyer, review renewals and prepare a private listing. In [Claude’s directory](https://claude.ai/customize/plugins/id/1c5ec38f-27a8-4c3a-a097-aed664b4aadc%40anthropic-plugin-directory?via=directory), choose **Add**. In Claude Code, use this command instead.

```text
/plugin install domains-fun --marketplace markeljan/domains-fun-plugins
```

## Start with a question in chat

Version 1.2.0 includes two skills that work from what you type. They don’t need portfolio access or live rates. Use fictional details to try them. Anything you paste goes to your chat provider.

**Which offer leaves more?** Use the `domain-offer-check` skill.

> Compare these independent USD offers for one domain. A offers $2,500 with a 30% fee. B offers $2,200 with a 15% fee. Both pay once, with no minimum, extra costs or price limits. What would A need to match B? Work only in chat.

B leaves $1,870 before tax, $120 more than A. A would need to offer $2,671.43 at cent precision. This example uses hypothetical rates. Confirm the actual terms with each marketplace.

**Which buyer could use the name?** Use the `domain-buyer-fit` skill.

> I’m considering selling roastclub.example. A reads a long coffee subscription link on a weekly podcast. B once ran a coffee club. C already advertises a short link. Who has a reason to switch? Use only these facts. Don’t contact anyone.

A has a possible use for a shorter address. Check whether B still has a club. C already has a short link. None of this establishes demand. To find candidates, try [buyer research](https://domains.fun/buyers).

## Connect only when you need a portfolio

The `connect-domains` skill guides setup. Select **Connect** in Claude or open `/mcp` in Claude Code. The [connector alone](https://claude.ai/directory/domains-fun-connector) provides the same 13 tools without the four skills. Choose a single installation.

For a demo, select **Use sample data only** or **Explore a demo workspace**. Choose **View your portfolio** and leave editing off. The demo lasts 24 hours. Try the `domains-fun` skill.

> Use only the sample connection. Call portfolio_summary with expectedPortfolio set to sample. Stop if the option is unavailable or demo is not true. Which renewals are due in the next 30 days, and what prices are missing?

For your own account, connect Lemon Domains, a registrar or a CSV at [domains.fun](https://domains.fun/app). Check import previews before confirming. Private edits and sales drafts each need a separate grant. Publishing, messaging, spending, accepting an offer, transferring a name and changing DNS stay outside the plugin.

## Data and permissions

The plugin contains four text skills and one remote MCP configuration. It includes no local executables or hooks. The connected client sends tool arguments to `https://domains.fun/mcp` over HTTPS. With your permission it can read domains, offers, estimates, service names and activity or save changes to your workspace. An appraisal can send a name to Google Public DNS.

Keep passwords, registrar keys, buyer contact details and one-time codes out of chat. Revoke access under [Connections](https://domains.fun/app?view=connections).

[Setup](https://domains.fun/claude-domain-connector) · [Support](https://domains.fun/support) · [Privacy](https://domains.fun/privacy) · [Terms](https://domains.fun/terms)
