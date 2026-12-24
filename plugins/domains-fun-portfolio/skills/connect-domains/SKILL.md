---
name: connect-domains
description: Set up or reconnect the domains.fun portfolio plugin and verify access. Use when the user asks to connect an account, try sample data or add a portfolio source.
---

# Connect a domain portfolio

Use the plugin’s registered server at https://domains.fun/mcp/portfolio. If the client needs manual setup, follow the [connection guide](https://domains.fun/agents). OAuth runs in the browser. Keep passwords, private keys, API tokens and login codes out of chat.

Use this flow only for setup or a requested connection check. Explain unsupported actions and credential boundaries without opening a workspace or calling tools.

1. Suggest **View your portfolio** for read access. Only ask for **Import and organize privately** if the user wants to import names, edit a tag or refresh saved estimates.
2. For a sample account, select **Explore a demo workspace** at sign-in or **Use sample data only** during consent. Call `portfolio_summary` to verify the account type. A demo uses fictional data and expires within 24 hours. Do not import private names into it.
3. For an empty personal portfolio, suggest a registrar, Lemon Domains or a CSV in [Connections](https://domains.fun/app?view=connections). Store credentials only in the provider or domains.fun connection form. For a one-time import, preview the registrations, show the result and wait for approval before saving.
4. For a permission or account mismatch, explain the missing access. The user can revoke the grant in Connections and authorize the correct account. Do not retry a write whose outcome is unclear. Read the record first.

End with a relevant first result such as upcoming renewals. Distinguish sample results from the user’s registrations.
