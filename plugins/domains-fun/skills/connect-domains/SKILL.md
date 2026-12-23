---
name: connect-domains
description: Guide initial setup or reconnection of domains.fun, choose OAuth permissions and check the first portfolio read. Use for getting started with the domains.fun plugin or adding a portfolio source.
---

# Connect domains.fun

Use the plugin’s registered remote MCP endpoint at https://domains.fun/mcp. For manual setup, use [the client-specific guide](https://domains.fun/agents). Never ask for a registrar key, password, email code, or bearer token in chat.

1. Let the user complete OAuth in the browser. Suggest portfolio read access for a summary, private import access for importing, and draft access for sales preparation. A reviewer can choose the isolated demo at sign-in.
2. Call `portfolio_summary`. If the result says demo, keep to sample names. If the user needs their personal account, explain how to sign out of the demo and reconnect.
3. For an empty real account, offer [Lemon Domains](https://domains.fun/app?provider=lemon), a [direct registrar connection](https://domains.fun/app?add=), or [CSV and paste](https://domains.fun/app?provider=manual). Direct connections sync again daily. The user enters credentials only at the provider or in the private domains.fun form.
4. If the user already has authorized registrar or Lemon tools and wants a one-time import, preview confirmed registrations in batches up to 250. Show expired records, duplicates and exclusions. Request confirmation of each preview before calling `confirm_import`. Verify the resulting counts.
5. Summarize the next useful step, such as checking a renewal or opening a private draft. Keep listings private until the owner selects visibility in the app. Stop on an ambiguous authorization failure and link to [Connections](https://domains.fun/app?view=connections) for revocation and reconnection.
