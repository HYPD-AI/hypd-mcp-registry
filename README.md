# HYPD AI - Paid Ads & Analytics

Analyze and manage your paid marketing in plain language, from any MCP client. HYPD connects your **Google Ads**, **Meta (Facebook) Ads**, **Google Analytics (GA4)** and **Merchant Center** accounts, then answers questions about them using your real account data.

HYPD changes nothing on its own: any change is a draft you approve, and only on accounts where Actions are turned on in the HYPD app.

This repo holds HYPD's entry in the [Official MCP Registry](https://registry.modelcontextprotocol.io), `io.github.HYPD-AI/ads`.

## Connect

HYPD is a remote MCP server. Nothing runs locally.

- **Server URL:** `https://mcp.hypd.ai/mcp/latest`
- **Transport:** streamable HTTP
- **Sign-in:** OAuth 2 with PKCE, the first time you use it. No API keys.

Add the server URL in any MCP client that supports remote servers. Ready-made plugins:

| Client | Install |
| - | - |
| Claude Code and Claude Cowork | [HYPD-AI/ads-mcp-plugin](https://github.com/HYPD-AI/ads-mcp-plugin) |
| Grok Build | `grok plugin install HYPD-AI/hypd-grok-plugin --trust` ([repo](https://github.com/HYPD-AI/hypd-grok-plugin)) |
| Cursor | [HYPD-AI/hypd-cursor-plugin](https://github.com/HYPD-AI/hypd-cursor-plugin) |

Guides: [docs.hypd.ai](https://docs.hypd.ai)

## What you can do

- **Google Ads:** campaign performance, spend, ROAS and CPA, account overviews, custom queries across any date range
- **Meta (Facebook) Ads:** campaign, ad set and ad performance, creative details, audience insights, catalogs, lead forms
- **Meta Ad Library:** search competitors' live and past ads across Facebook and Instagram
- **Google Analytics (GA4):** ecommerce and campaign performance, landing pages, funnels, conversion paths, attribution comparison
- **Merchant Center:** feed diagnostics, disapproved products, product performance, price competitiveness, competitive visibility
- **Research:** keyword ideas and search volume, competitor ads via Google Ads Transparency, live SERP and Shopping data
- **Landing pages:** instant quality audits, performance scores, resource breakdowns, screenshots
- **Prompt templates, marketing skills and saved business context**, so every answer reflects your accounts, brand and goals

Try:

```
Audit my account and tell me where budget is being wasted.
How are my Meta ads performing, and which creatives are fatiguing?
Compare attribution between Google Analytics and Google Ads.
Show the ads a competitor is running on Facebook and Instagram.
```

## Requirements

A HYPD account. Sign up at [app.hypd.ai](https://app.hypd.ai) and connect at least one ad account on the **Sources** page.

## Safety, data and privacy

- **Changes are drafts.** HYPD proposes changes as Change Drafts that you approve, and only on accounts where an owner turned on Actions in the HYPD app.
- **One destination.** The only network destination is HYPD's own API (`mcp.hypd.ai`), reached through the MCP connection you authorize.
- **No local code.** No hooks, scripts or executables. Ad-platform credentials stay with HYPD, not in your client.

## Links

**Product:** [Dashboard](https://app.hypd.ai) · [Google Ads MCP](https://www.hypd.ai/google-ads-mcp) · [Meta Ads MCP](https://www.hypd.ai/meta-ads-mcp) · [Documentation](https://docs.hypd.ai) · [Support](mailto:contact@hypd.ai)

**Company:** [Website](https://www.hypd.ai) · [Privacy Policy](https://www.hypd.ai/privacy) · [Terms](https://www.hypd.ai/terms)

## Publishing a new version (HYPD team)

1. Bump `version` in `server.json` (the registry rejects a version it already has) and merge to `main`.
2. Go to **Actions** > **Publish to MCP Registry** > **Run workflow**. It publishes through GitHub OIDC as this repo, so no personal token is needed.
3. Check the result: `curl "https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.HYPD-AI/ads"`

## License

MIT. See [LICENSE](./LICENSE).
