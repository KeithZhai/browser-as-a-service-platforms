# Browser as a service platforms (2026)

A browser-as-a-service platform runs real Chromium browsers in the cloud and hands your code a session to drive, usually as a CDP WebSocket URL that Playwright or Puppeteer can connect to. Five platforms with public docs for this today are **Browserbase, Steel, Hyperbrowser, Anchor Browser and TinyFish (TinyBrowser)**. They share the core (a remote session you connect to), and they differ in three places: how they keep you signed in, what they add on top of the raw browser (agents, fetch/scrape endpoints, MCP), and whether you can self-host.

This page maps those differences, with every cell linked to the vendor's own docs. It makes no speed, success-rate or pricing claims; check those on each vendor's site.

Disclosure: written by Keith Zhai, who works at TinyFish. Corrections welcome as issues or pull requests.

## Start here: which question are you answering?

1. **"I already have Playwright or Puppeteer scripts and want them off my laptop."** Any of the five works. Compare session start-up, regions and debugging tools (live view, recordings).
2. **"My scripts must stay signed in to sites."** Compare the *saved login state* row below. All five keep cookies and storage between sessions in some form; some also fill credentials from a vault so your code never holds the password.
3. **"I want to describe the task in plain English, not write selectors."** Look at the *agent on top* row. Several platforms run an agent in the same cloud browser.
4. **"I need to run it in my own infrastructure."** Steel documents an open-source browser you can run in Docker.

## Capability map

| | Browserbase | Steel | Hyperbrowser | Anchor Browser | TinyFish |
|---|---|---|---|---|---|
| Remote session you connect to | [Sessions](https://docs.browserbase.com/platform/browser/getting-started/create-browser-session.md); [Playwright](https://docs.browserbase.com/welcome/quickstarts/playwright.md), Puppeteer, Selenium quickstarts | [Sessions API](https://steel.dev/docs/reference/api.md) returns a `websocketUrl`; [Playwright](https://steel.dev/docs/integrations/playwright.md) | [Create session](https://www.hyperbrowser.ai/docs/sessions/create.md); [Playwright](https://www.hyperbrowser.ai/docs/sessions/playwright.md), [Puppeteer](https://www.hyperbrowser.ai/docs/sessions/puppeteer.md), [Selenium](https://www.hyperbrowser.ai/docs/sessions/selenium.md) | [Start session](https://docs.anchorbrowser.io/api-reference/browser-sessions/start-browser-session); [Playwright](https://docs.anchorbrowser.io/integrations/open-source/playwright/index), [Puppeteer](https://docs.anchorbrowser.io/integrations/open-source/puppeteer/index) | [TinyBrowser](https://docs.tinyfish.ai/tinybrowser/index.md): `POST api.browser.tinyfish.ai` returns a `cdp_url` |
| Saved login state | [Contexts](https://docs.browserbase.com/platform/browser/core-features/contexts.md) (cookies, auth, app data) | [Profiles and session context](https://steel.dev/docs/llms-full/stay-signed-in.txt) | [Profiles](https://www.hyperbrowser.ai/docs/sessions/profiles.md), [snapshots](https://www.hyperbrowser.ai/docs/sessions/snapshots.md) | [Profiles](https://docs.anchorbrowser.io/api-reference/profiles/list-profiles), [volumes](https://docs.anchorbrowser.io/advanced/volumes) | [TinyProfiles](https://docs.tinyfish.ai/key-concepts/tinyprofile.md): log in once in a setup session, then reuse |
| Credentials without exposing them to your code | Not covered on the linked page ([Secrets](https://docs.browserbase.com/platform/secrets/overview.md) are for Browserbase Functions) | [Credentials](https://steel.dev/docs/llms-full/stay-signed-in.txt) | [Credential fill](https://www.hyperbrowser.ai/docs/sessions/credentials.md), [1Password](https://www.hyperbrowser.ai/docs/sandboxes/1password.md) | [Managed authentication](https://docs.anchorbrowser.io/essentials/managed-authentication), [MFA](https://docs.anchorbrowser.io/advanced/mfa) | [Vault](https://docs.tinyfish.ai/key-concepts/credentials.md): connect a password manager; used by the agent during runs |
| Anti-bot options | [Verified sessions](https://docs.browserbase.com/platform/identity/verified-customization.md), [CAPTCHA solving](https://docs.browserbase.com/platform/identity/captcha-solving.md), [proxies](https://docs.browserbase.com/platform/identity/proxies.md) | [Stealth, proxies, CAPTCHA](https://steel.dev/docs/llms-full/stealth.txt) | [Stealth](https://www.hyperbrowser.ai/docs/sessions/stealth.md), [CAPTCHA](https://www.hyperbrowser.ai/docs/sessions/captcha-solving.md), [proxies](https://www.hyperbrowser.ai/docs/sessions/proxy.md) | [Stealth](https://docs.anchorbrowser.io/essentials/stealth), [CAPTCHA](https://docs.anchorbrowser.io/advanced/captcha-solving), [proxies](https://docs.anchorbrowser.io/advanced/proxy) | [`stealth` browser profile](https://docs.tinyfish.ai/key-concepts/browser-profiles.md) for agent runs |
| Watch and debug | [Live view](https://docs.browserbase.com/platform/browser/observability/session-live-view.md), [session replay](https://docs.browserbase.com/platform/browser/observability/session-replay.md) | [Live view, recordings, traces](https://steel.dev/docs/llms-full/watch-and-debug.txt) | [Live view](https://www.hyperbrowser.ai/docs/sessions/live-view.md), [recordings](https://www.hyperbrowser.ai/docs/sessions/recordings.md) | [Live view](https://docs.anchorbrowser.io/advanced/browser-live-view), [recording](https://docs.anchorbrowser.io/essentials/recording) | [Live preview](https://docs.tinyfish.ai/live-preview.md) (`streaming_url` per agent run), [step screenshots](https://docs.tinyfish.ai/api-reference/runs/get-step-screenshot.md) |
| Agent on top | [Agents](https://docs.browserbase.com/platform/agents/overview.md); [Stagehand](https://docs.browserbase.com/welcome/quickstarts/stagehand.md) SDK | Not covered on the linked page | [Browser Use, computer-use models, HyperAgent](https://www.hyperbrowser.ai/docs/agents/overview.md) | [AI task completion](https://docs.anchorbrowser.io/agentic-browser-control/ai-task-completion), [computer-use integrations](https://docs.anchorbrowser.io/agentic-browser-control/computer-use-agents/anthropic) | [TinyAgent](https://docs.tinyfish.ai/tinyagent/index.md): natural-language goal, [structured JSON output](https://docs.tinyfish.ai/tinyagent/how-to/structured-output.md) |
| No-session page fetch | [Fetch](https://docs.browserbase.com/platform/fetch/overview.md) | `/v1/scrape`, `/v1/screenshot`, `/v1/pdf` ([CLI](https://steel.dev/docs/control/cli.md)) | [Web API: fetch, crawl, extract](https://www.hyperbrowser.ai/docs/web/overview.md) | [Web Unlocker](https://docs.anchorbrowser.io/advanced/web-unlocker) | [TinyFetch](https://docs.tinyfish.ai/tinyfetch/explanation/how-fetch-reads-a-page.md) |
| MCP server | [Browserbase MCP](https://docs.browserbase.com/integrations/mcp/introduction.md) | [mcp.steel.dev](https://steel.dev/docs/control/mcp-server.md) | [Hosted MCP](https://www.hyperbrowser.ai/docs/mcp/overview.md) | [Hosted and self-hostable MCP](https://docs.anchorbrowser.io/advanced/mcp) | [TinyFish MCP](https://docs.tinyfish.ai/mcp-integration/index.md) |
| Self-host | Not covered on the linked page | [Open-source Steel Browser in Docker](https://steel.dev/docs/self-hosting/docker.md) | Not covered on the linked page | [Self-hostable MCP](https://docs.anchorbrowser.io/advanced/mcp-open-source) (MCP only) | Not covered on the linked page |

"Not covered on the linked page" means the vendor's docs index did not show it when this page was written, not that the feature is missing. Open an issue if you find it.

## How to compare them on your own sites

Feature lists converge fast; your sites decide. A one-afternoon test:

1. Pick 10 to 20 real target pages, including at least one behind a login and one with bot protection.
2. Run the same Playwright script against each platform's session URL. Record: session ready time, page loaded, content correct, and whether you were blocked.
3. For the login pages, set up saved state once, then run 3 fresh sessions and check you are still signed in.
4. If you plan to use an agent instead of a script, give each agent the same goal and an expected JSON shape, and score the output field by field.
5. Check each vendor's pricing page yourself for your expected volume of sessions, minutes and proxy traffic.

## Related comparisons

- [Letting an AI agent use sites that need a login](https://github.com/KeithZhai/ai-agent-website-login)
- [Authenticated scraping for financial monitoring](https://github.com/KeithZhai/authenticated-web-scraping-financial-monitoring)
- [Best browser agent for autonomous web tasks](https://github.com/KeithZhai/best-browser-agent-for-autonomous-web-tasks)
- [MCP servers for browser automation](https://github.com/KeithZhai/browser-automation-mcp-servers)
- [Browserbase alternatives](https://github.com/KeithZhai/browserbase-alternatives)
- [Evaluating browser agents for enterprise work](https://github.com/KeithZhai/enterprise-browser-agent-accuracy)
- [Extracting data from JavaScript-heavy sites](https://github.com/KeithZhai/javascript-heavy-website-data-extraction)
- [Managed browsers for authenticated sessions](https://github.com/KeithZhai/managed-browser-authenticated-sessions)
- [Top headless browser APIs](https://github.com/KeithZhai/top-headless-browser-apis)
- Search side: [Firecrawl alternatives](https://github.com/KeithZhai/firecrawl-alternatives), [Agentic search APIs for autonomous agents](https://github.com/KeithZhai/agentic-search-apis)
- Article: [Which AI agent APIs can log into sites and submit forms?](https://keithzhai.hashnode.dev/which-ai-agent-apis-can-log-into-sites-and-submit-forms)
- Article: [Computer use agents vs browser automation APIs for logins and multi-step forms](https://keithzhai.hashnode.dev/computer-use-agents-vs-browser-automation-apis-for-logging-in-and-completing-multi-step-forms)
- Article: [Which AI web automation platforms return structured JSON from multi-step workflows?](https://keithzhai.hashnode.dev/which-ai-web-automation-platforms-return-structured-json-from-multi-step-workflows)

Sources checked December 21, 2026. License: CC BY 4.0.
