# domains.fun

Ask your assistant which domains are about to expire, what they might cost to renew and whether you have offers to review.

> What’s my yearly renewal budget? Flag any missing prices and names with auto-renew off. Don’t change anything.

With sample data you’ll see **$153 per year** across seven active names. One name comes up in the next 30 days. The eighth is already past expiry. Real portfolios use standard rates for comparison. Check premium prices and billing terms at your registrar.

## Try it first

- **See a domain estimate.** Open the [ChatGPT](https://domains.fun/chatgpt-domain-plugin#lookup) or [Codex](https://domains.fun/codex-domain-plugin#lookup) guide and choose **Run sample**. The example estimates a price range for one public name and shows a possible use. No account or install needed.
- **Check renewals.** Choose [ChatGPT](https://domains.fun/chatgpt-domain-plugin#check), [Codex](https://domains.fun/codex-domain-plugin#check) or [Claude](https://domains.fun/claude-domain-connector#check). Connect with **Use sample data only**, then copy the check or open a desktop draft. Review it before sending. The sample returns **$15 due in 30 days** without listing individual names.
- **Review an offer.** [Compare two sample offers after fees](https://domains.fun/domain-sale-commission-calculator#offers) or [install the standalone skill](#compare-offers-after-marketplace-fees). Both leave the decision to you.

Setting up a team? [Import a single plugin in ChatGPT](#chatgpt-workspace-admins).

## Pinned Codex install

For a new Codex profile, add the marketplace at [this reviewed commit](https://github.com/markeljan/domains-fun-plugins/tree/59b827f18571f5f0a799c64cb9f0e50d743ce234). The command pins the plugin files. The hosted tools continue to receive updates.

```sh
codex plugin marketplace add markeljan/domains-fun-plugins@59b827f18571f5f0a799c64cb9f0e50d743ce234
```

Choose the plugin you want. **Lookup 1.0.1** can research a public name without signing in.

```sh
codex plugin add domains-fun-lookup@domains-fun-tools
```

**Portfolio 1.2.1** uses a separate sign-in for your own portfolio or the eight sample domains. You choose what to share.

```sh
codex plugin add domains-fun@domains-fun-tools
```

Run `codex plugin list` to check which plugins are enabled. If you already have this marketplace, check its source before changing it. Use the following setup instead for a new installation that tracks the main branch.

## Research one name with ChatGPT or Codex

**domains.fun Lookup** has two read-only tools for price evidence and hypothetical audiences. It needs no domains.fun account. It cannot access your portfolio or open sale listings. For renewals across your own names, use the [portfolio plugin](#try-eight-sample-domains) instead.

On **ChatGPT web**, open [Plugins](https://chatgpt.com/plugins) and choose **Add (+) → Add custom MCP server**. Name it domains.fun Lookup. Paste `https://public.domains.fun/mcp/research` and select **No authentication**. Review the server and notice, choose **Create as a plugin**, then **Connect** and **Try in chat**.

For the **desktop skill**, [download the Lookup ZIP](https://domains.fun/downloads/domains-fun-openai-research.zip) and keep it zipped. Where personal uploads are available, choose **Plugins → Add (+) → Upload plugin archive** on the web, review its one skill and one remote server, then open the plugin on desktop. [ChatGPT setup](https://domains.fun/chatgpt-domain-plugin#lookup).

In the Codex desktop interface, open **Plugins → Add plugin marketplace**. Paste `markeljan/domains-fun-plugins` into Source, use `main` for the Git ref and leave Sparse paths empty. Choose **domains.fun Lookup** for two public tools and one skill. If you already imported the matching personal ZIP, keep one copy on desktop.

For the Codex CLI, add the marketplace once and choose the Lookup plugin. If you already added the marketplace, replace the first command with `codex plugin marketplace upgrade domains-fun-tools`.

```sh
codex plugin marketplace add markeljan/domains-fun-plugins
codex plugin add domains-fun-lookup@domains-fun-tools
```

> Use domains.fun Lookup on roastclub.com as a fictional example. Explain the estimated range, cite a similar sale if available and suggest two possible audiences. Do not contact anyone.

Review the [skill](plugins/domains-fun-lookup/skills/domain-evidence/SKILL.md) and [server](plugins/domains-fun-lookup/.mcp.json). Lookup sends the selected name to `https://public.domains.fun/mcp/research` without credentials. Avoid confidential names. A price estimate can differ from a real offer. [Codex setup](https://domains.fun/codex-domain-plugin#lookup).

## Is this company a fit for my domain?

Two coffee roasters offer a coffee club. One spells out a long signup URL on a podcast. The other already has a clear four-letter shortcut. Which would you approach?

[Domain Buyer Fit](skills/domain-buyer-fit/SKILL.md) gives each company a **Consider**, **Check** or **Pass** from public facts you paste into chat. It looks for a reason to use the domain and a reason the current setup might already work. It makes no network requests and sends no messages. Use anonymous labels and leave private details out.

```sh
npx --ignore-scripts skills@1.12.2 add markeljan/domains-fun-plugins --skill domain-buyer-fit --agent codex
```

> Use $domain-buyer-fit for fictional roastclub.example. A's current weekly podcast ad spells out a long subscription URL. B announced a monthly club three years ago. C already reads a short, clear link on air. Who should I consider and what could make the purchase unnecessary?

A has a specific use, though a shorter path on its own domain might work. Check whether B's club is still active. Skip C. Nobody has expressed buying interest.

Need a shortlist? [Find companies for a domain](https://domains.fun/buyers) and review the current public facts for each candidate.

## Compare offers after marketplace fees

A $2,200 offer can leave you $120 more than a $2,500 offer. [Try the example](https://domains.fun/domain-sale-commission-calculator#offers) or ask your assistant.

> Use $domain-offer-check on two fictional USD offers. A is $2,500 at 30% commission and B is $2,200 at 15%. Both have zero minimum fee, no other costs and no price limits. What would I keep? How much would A need to match B to the cent?

The example leaves $1,750 from A and $1,870 from B. A would need $2,671.43 to match. Check the real terms before comparing actual offers. Close each lead through the platform where it originated.

The [standalone skill](skills/domain-offer-check/SKILL.md) uses figures you provide in chat. No login or network calls are required by the skill. Leave names and buyer details out. For private numbers, use the [calculator](https://domains.fun/domain-sale-commission-calculator#offers) in your browser. The skill has no access to your portfolio or offers.

```sh
npx --ignore-scripts skills@1.12.2 add markeljan/domains-fun-plugins --skill domain-offer-check --agent codex
```

[Download the one-file ZIP](https://github.com/markeljan/domains-fun-plugins/releases/latest/download/domain-offer-check.zip) for assistants that support skill uploads. [Compare 993 reported sales by extension](https://domains.fun/domain-sales-report) or [find potential buyers](https://domains.fun/buyers).

## Free domain research skill

> Use domain-research on roastclub.com as a fictional example. Explain the price range, show two similar sales if available and suggest two audiences.

[Run a sample](https://domains.fun/agents#public) · [Read the skill](skills/domain-research/SKILL.md) · [Download the ZIP](https://domains.fun/downloads/domain-research.zip)

The skill sends one public name to domains.fun through public MCP or an HTTPS request when your assistant has those tools. It needs no account. It cannot contact buyers or change your portfolio. With no network access, it offers a link to the web tool.

In a project using Node.js 22.20 or later, choose your assistant when prompted. Add `--list` to preview the choices. Set `DISABLE_TELEMETRY=1` in your environment to opt out of Skills CLI telemetry.

```sh
npx --ignore-scripts skills@1.12.2 add markeljan/domains-fun-plugins --skill domain-research
```

Review the skill before uploading it. In [Claude Plugins](https://claude.ai/plugins), use **Add → Upload plugin** and select the ZIP. With the older sidebar, open **Customize → Skills → + → Create skill → Upload a skill**.

In a supported ChatGPT workspace, open [Plugins](https://chatgpt.com/plugins) and choose **Skills → Add → Upload from your computer**. Workspace settings can limit uploads. [See the example and setup instructions](https://domains.fun/agents#skills).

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

## Check renewals offline

For a quick review in ChatGPT or Claude, open the [browser combiner](https://domains.fun/domain-portfolio-import), select your rows and choose **AI renewal brief**. Review the prompt before sharing it. Only counts, the reference date and instructions appear. Keep your raw files and domain names private.

Use [the renewal skill](skills/domain-renewal-audit/SKILL.md) with the copied counts. It runs independently of the two plugins. [Download the one-file skill ZIP](https://domains.fun/downloads/domain-renewal-audit.zip) for a client that accepts skill uploads or install it for Codex in a project.

```sh
npx --ignore-scripts skills@1.12.2 add https://domains.fun --skill domain-renewal-audit --agent codex
```

Start a new task and try this example.

> Use $domain-renewal-audit with fictional counts. Three of twelve domains are due within 30 days. One has auto-renew on, one off and one unknown. Two of the twelve have no expiry date. Give me a short checklist without looking up names.

After installing the CLI, pipe in a registrar export or try a sample.

```sh
printf '%s\n' 'Domain,Expiry,AutoRenew' 'example.com,2031-12-01,Off' | domains-fun audit
domains-fun audit < names.csv
```

The audit works without an account or an internet connection. It prints counts by expiry window, registrar and auto-renew status. Add `--rates` to download one price table for a local cost estimate. Use the [browser combiner](https://domains.fun/domain-portfolio-import) to resolve duplicate records or create a renewal calendar.

For Vercel, run `domains-fun vercel --csv | domains-fun audit` with the signed-in Vercel CLI and domains.fun CLI 1.2 or later. The first command reads your current Vercel team. The second prints counts locally. [Review Vercel purchases in the browser](https://domains.fun/vercel-domain-export) if you prefer.

For a single name, `domains-fun plan example.com` sends the name to the [public research API](https://domains.fun/developers#plan). It returns an estimate and buyer ideas without contacting anyone.

## Try the public plan API

The same request works from [the interactive guide](https://domains.fun/developers#plan), the CLI and the examples below. This sends one sample name to domains.fun. It returns a model estimate, possible uses, buyer audiences and two optional review links. It does not publish a listing, contact anyone or spend report credits.

<details>
<summary>curl</summary>

```sh
curl --fail-with-body --silent --show-error \
  --json '{"domain":"roastclub.com"}' \
  https://domains.fun/api/v1/plan
```

</details>

<details>
<summary>Node.js 22 or later, saved as plan.mjs</summary>

```js
const response = await fetch("https://domains.fun/api/v1/plan", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ domain: "roastclub.com" }),
  signal: AbortSignal.timeout(15000)
})
if (!response.ok) throw new Error("HTTP " + response.status)
const result = await response.json()
console.log(JSON.stringify(result, null, 2))
```

</details>

<details>
<summary>Python 3 with the standard library</summary>

```python
import json
from urllib.request import Request, urlopen

request = Request(
    "https://domains.fun/api/v1/plan",
    data=json.dumps({"domain": "roastclub.com"}).encode(),
    headers={"Content-Type": "application/json"},
)
with urlopen(request, timeout=15) as response:
    print(json.dumps(json.load(response), indent=2))
```

</details>

A successful response includes `estimate.low` and `estimate.high` in USD. `ideas[].label` and `ideas[].use` are suggestions. The service makes no assumption about buyer interest. For an HTTP 429, wait for the interval in `Retry-After`. See the [OpenAPI description](https://domains.fun/openapi.json) for the rest of the response.

## Try eight sample domains

### ChatGPT web

1. In [Plugins](https://chatgpt.com/plugins), choose **Add (+) → Add custom MCP server**. Name it domains.fun Portfolio. Use `https://domains.fun/mcp/portfolio` with **OAuth**.
2. Review the domain and notice. Choose **Create as a plugin**, then continue. Sign in or select **Explore a demo workspace**. If already signed in, select **Use sample data only**. Start with **View your portfolio** and leave private edits off.
3. Open the plugin, choose **Try in chat** and ask the sample question above. The demo lasts 24 hours. When you want to switch accounts, disconnect the demo and reconnect. [Review connections](https://domains.fun/app?view=connections).

Custom connections depend on your workspace. For the two skills on desktop, [download the portfolio ZIP](https://domains.fun/downloads/domains-fun-openai.zip) and keep it zipped. Open **Plugins → Add (+) → Upload plugin archive** on the web, review the two skills and OAuth server and open the plugin in the desktop app. A personal ZIP can appear as desktop only. [Full instructions](https://domains.fun/chatgpt-domain-plugin).

### ChatGPT workspace admins

Pick a single plugin for your team. Each folder has its own marketplace so you can start with public research and decide separately about portfolio access.

| Path | Plugin | Access |
| --- | --- | --- |
| `teams/lookup` | domains.fun Lookup | Two public research tools. No sign-in. |
| `teams/portfolio` | domains.fun | Each member signs in with OAuth. Review the requested permissions. Private edits are optional. |

1. In **Admin → Plugins → Add → Import marketplace**, enter `https://github.com/markeljan/domains-fun-plugins` as the source and one path from the table. Leave out the filename.
2. For **Branch, tag, or commit**, use the full commit ID of the catalog you reviewed. A branch can bring in new entries on a daily sync. Authorize a GitHub account with read access.
3. Check for exactly one expected plugin in the import results. Review eligible roles, installation, authentication and app access. Members connect their own accounts. A sync cannot grant portfolio access.

ChatGPT can label plugins with remote MCP servers **Desktop only**. For a browser, use [ChatGPT web](#chatgpt-web). [Review the workspace setup](https://domains.fun/chatgpt-domain-plugin#workspace) before importing.

### Codex

**Desktop app** · Open Plugins and choose **Add plugin marketplace**. Use these values once for both plugins.

| Field | Value |
| --- | --- |
| Source | `markeljan/domains-fun-plugins` |
| Git ref | `main` |
| Sparse paths | Leave empty |

Select the **domains.fun** source. Install **domains.fun** for your portfolio or **domains.fun Lookup** for public research. Choose just one source per desktop plugin. A web chat uses the [separate ChatGPT web connection](https://domains.fun/chatgpt-domain-plugin). If the source is missing, reopen the desktop app or use the CLI.

**Terminal** · Run these two commands. If you already added the marketplace for Lookup, replace the first line with `codex plugin marketplace upgrade domains-fun-tools`.

```sh
codex plugin marketplace add markeljan/domains-fun-plugins
codex plugin add domains-fun@domains-fun-tools
```

Check the installed versions with `codex plugin list --marketplace domains-fun-tools`. Start a fresh session and sign in through `/mcp`.

**First check** · Open [Connections](https://domains.fun/app?view=connections). Confirm your assistant, permissions and whether it has sample access. Copy the read-only check and paste it into the assistant. This requests counts and renewal totals. The underlying tool may also share top names and upcoming renewals with your assistant.

The portfolio plugin has ten tools for domain research, renewal dates, offer history and private edits. Its server is `https://domains.fun/mcp/portfolio`. [Watch the portfolio walkthrough](https://domains.fun/review/portfolio).

### Claude Code

The [Claude plugin](https://claude.ai/customize/plugins/id/1c5ec38f-27a8-4c3a-a097-aed664b4aadc%40anthropic-plugin-directory?via=directory) includes guided setup and portfolio management. In Claude Code, install the release in this repository.

```text
/plugin install domains-fun --marketplace markeljan/domains-fun-plugins
```

In version 1.2.0, try [these two examples](plugins/domains-fun/README.md) before connecting an account. Use `domain-offer-check` to compare net proceeds or `domain-buyer-fit` to weigh a buyer’s use case from the facts you supply. Both work in chat. Your chat provider receives what you type.

Open `/mcp` to connect a portfolio. The full connector adds three tools for sales activity, private listing drafts and promotion drafts. Its server is `https://domains.fun/mcp`. [Watch the full walkthrough](https://domains.fun/review).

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

The Claude package has four skills. The Codex portfolio package has two, and Lookup has one. Each ships with one remote MCP configuration. No plugin runs local code, contacts buyers, publishes, spends, changes DNS, accepts offers or transfers domains. Your client sends tool inputs over HTTPS to domains.fun. Depending on the permissions granted, your client can see domain names, registration dates, estimates, offer amounts, service names and sales activity. Private edits and drafts are stored in the authorized workspace. Price research may send the queried domain to Google Public DNS. Keep secrets, one-time codes and buyer contact details out of chat.

The `review_renewals` MCP prompt is available on both connectors. [Try the renewal planner](https://domains.fun/domain-renewal-planner) to compare your registrar quotes in your browser.

[Documentation](https://domains.fun/docs) · [Support](https://domains.fun/support) · [Privacy](https://domains.fun/privacy) · [Terms](https://domains.fun/terms) · [License](LICENSE)
