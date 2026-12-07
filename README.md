# @agentsearchhq/ai-sdk

[Vercel AI SDK](https://ai-sdk.dev) tools for [AgentSearch](https://agentsearchhq.com/?utm_source=agentsearchhq-ai-sdk&utm_medium=package): live web search, page extraction and a headless browser for agents. **Search is free with no API key**, extract and render have a small no-wallet free trial, and everything else is pay-per-call in USDC on Base via x402 (no account, no API key).

**Need more than the free tier? Get a card key.** Buy a prepaid AgentSearch API key by card (Stripe; $5, $10 or $25 packs; no crypto wallet needed) at [agentsearchhq.com/pricing#card](https://agentsearchhq.com/pricing?utm_source=agentsearchhq-ai-sdk&utm_medium=readme&utm_campaign=cardkey-first#card), set `AGENTSEARCH_CARD_KEY=as_live_…`, and every tool pays from the key's balance at the same per-call prices (charged only on success). Details: [Pay by card](#pay-by-card-prepaid-api-key-no-wallet-030).

Works with `generateText`, `streamText` and agents in AI SDK 5, 6 and 7.

| Tool name | Cost |
|---|---|
| `agentsearch_search` | **Free** with no wallet (25 free searches per IP in total, then pay per call, subject to shared daily capacity; up to 5 results; no key). With a wallet configured, $0.003/call (from 0.2.0; `mode: "free"` or `AGENTSEARCH_MODE=free` keeps it free) |
| `agentsearch_extract` | URL to clean markdown/text. **Free trial** with no wallet (5 calls/day per IP), then $0.002/call |
| `agentsearch_render` | Headless browser for JavaScript pages. **Free trial** with no wallet (3 calls/day per IP, no screenshots), then $0.005/call |
| `agentsearch_search_and_read` | Search plus the top pages' text in one call, $0.005 (charged only when at least one page returns text) |
| `agentsearch_news_search` | Recent news with publish dates, $0.003 (not charged when there are no results) |
| `agentsearch_screenshot` | PNG/JPEG page screenshot, $0.004. The image bytes stay in the tool result; the model only sees the metadata |

## Install

```bash
npm install @agentsearchhq/ai-sdk ai zod
```

## Quick start (free, no key)

```ts
import { generateText, stepCountIs } from "ai";
import { openai } from "@ai-sdk/openai";
import { agentSearchFreeTools } from "@agentsearchhq/ai-sdk";

const { text } = await generateText({
  model: openai("gpt-4.1-mini"),
  tools: agentSearchFreeTools(),   // agentsearch_search (free) + extract/render (free trial)
  stopWhen: stepCountIs(5),        // AI SDK 7: isStepCount(5)
  prompt: "What changed in the latest Vercel AI SDK release? Read the release notes and cite URLs.",
});
console.log(text);
```

All six tools (paid ones answer with a setup hint until a wallet is configured):

```ts
import { agentSearchTools } from "@agentsearchhq/ai-sdk";

const tools = agentSearchTools();   // { agentsearch_search, agentsearch_extract, agentsearch_render, agentsearch_search_and_read, agentsearch_news_search, agentsearch_screenshot }
```

Or pick single tools: `webSearch()`, `extractPage()`, `renderPage()`, `searchAndRead()`, `newsSearch()`, `screenshot()`.

```ts
import { webSearch, extractPage } from "@agentsearchhq/ai-sdk";

const tools = { search: webSearch(), read: extractPage() };
```

Tool results are JSON objects. A failed call returns `{ error: "..." }` instead of throwing, so the model can recover (for example, the free-search limit message explains how to continue).

## Search modes

The model only sees `agentsearch_search({ query, max_results })`; it can never choose paid search. The mode is a developer setting, for example `webSearch({ mode: "free" })` or `agentSearchTools({ mode: "free" })`.

- `auto` (default since 0.2.0): paid search ($0.003/call via x402 to AgentSearch) when a wallet is configured, otherwise the free relay.
- `free`: the free relay, even with a wallet (the opt-out).
- `paid`: paid search. Falls back to free with a console warning if no wallet is set.

`AGENTSEARCH_MODE` (`auto` / `free` / `paid`) takes precedence over the `mode` option. Every search result has an `agentsearch_mode` field (`"free: …"` or `"paid: …"`), `searchModeLabel()` returns the same text, and when search will pay, one line is written to stderr when the tool is created. Before 0.2.0 the default was `free`.

**Search filters** (paid search, news and search-and-read; the free tier ignores them): `freshness` (`day`, `week`, `month`, `year`) or `date_from`/`date_to` (YYYY-MM-DD), `country` (e.g. `us`), `language` (e.g. `en`), `include_domains` and `exclude_domains` (up to 5 each).

`agentsearch_extract` accepts `formats` (`markdown`, `text`, `html`, `links`), `max_chars` (up to 50000 on the direct API), `include_links` and `render_fallback` (retry thin, JavaScript-heavy pages with render; that is a second call).

**Free trial (no wallet):** extract and render work without a wallet through the AgentSearch free relay: 5 extracts and 3 renders per day per IP (resets 00:00 UTC, subject to shared daily capacity, no screenshots). Set `AGENTSEARCH_FREE_TRIAL=0` to turn it off.

## Pay by card: prepaid API key, no wallet (0.3.0+)

No crypto wallet? Buy a prepaid AgentSearch API key by card at [agentsearchhq.com/pricing#card](https://agentsearchhq.com/pricing?utm_source=agentsearchhq-ai-sdk&utm_medium=readme#card). Payments are processed by Stripe; the key starts with `as_live_` and is shown once, so store it like a password.

| Pack | Credit | Buy |
|---|---|---|
| $5 | $5.00 (about 1,666 searches) | [Pay by card](https://buy.stripe.com/14A9AM4NycLLdXTfkbfrW00) |
| $10 | $10.50 (+5% bonus) | [Pay by card](https://buy.stripe.com/4gM28kbbW4ffbPLeg7frW01) |
| $25 | $27.50 (+10% bonus) | [Pay by card](https://buy.stripe.com/cNi7sE4NycLLg612xpfrW02) |

```bash
export AGENTSEARCH_CARD_KEY=as_live_YOUR_KEY
```

```ts
import { generateText } from "ai";
import { agentSearchTools } from "@agentsearchhq/ai-sdk";

const { text } = await generateText({
  model,
  tools: agentSearchTools(),                       // uses AGENTSEARCH_CARD_KEY
  // tools: agentSearchTools({ apiKey: "as_live_..." }),  // or pass it explicitly (alias cardKey)
  prompt: "What changed in the latest Vercel AI SDK release? Cite URLs.",
});
```

- Every tool then calls `https://api.agentsearchhq.com/v1/{search,news,extract,render,search_and_read,screenshot}` with `Authorization: Bearer <key>` and pays from the key's balance at the same per-call prices as x402 (search $0.003, news $0.003, extract $0.002, render $0.005, search-and-read $0.005, screenshot $0.004), charged only on success. No wallet, no x402 signing.
- Each result includes `billing` (`charged_usd`, `balance_usd`, `low_balance`, and `top_up` when the balance is low); search results say `agentsearch_mode: "paid: AgentSearch API key …"`. Fields the `/v1` API does not accept are dropped before the call (listed in `billing.droppedFields`) instead of causing an HTTP 400.
- Errors say what to do and never contain the key: 401 fix or replace the key, 402 top up (the same key keeps working), 403 suspended, 429 back off, other 4xx fix the input (not retryable). Failed calls are not charged.
- The key is never logged (one stderr line shows only its source and a short `sha256:` fingerprint) and is sent only to `api.agentsearchhq.com` over HTTPS (`AGENTSEARCH_API_URL` / `apiUrl` overrides the host; https only, http only for localhost).
- `AGENTSEARCH_MODE=free` (or `mode: "free"`) keeps search, news, search-and-read and screenshot on the free tier while extract/render use the key. `AGENTSEARCH_API_KEY=as_live_...` also works when `AGENTSEARCH_BASE_URL` is unset.
- Precedence: `AGENTSEARCH_BASE_URL` > card key (`apiKey` option > `AGENTSEARCH_CARD_KEY` > `AGENTSEARCH_API_KEY=as_live_...`) > wallet (x402) > free tier. With no key set, nothing changes.
- Docs: [API keys (pay by card)](https://agentsearchhq.com/docs/api-key?utm_source=agentsearchhq-ai-sdk&utm_medium=package).

## Paid tools (x402, no account)

Set `AGENTSEARCH_WALLET_PRIVATE_KEY` to the private key of a **new wallet made only for this**, funded with a little USDC on Base (e.g. $1; no ETH needed). Calls are paid per request over x402 directly to AgentSearch's own API (`https://api.agentsearchhq.com`), settled only on success: search $0.003, news $0.003, extract $0.002, render $0.005, screenshot $0.004, search-and-read $0.005 ([pricing](https://agentsearchhq.com/pricing?utm_source=agentsearchhq-ai-sdk&utm_medium=package), [x402 docs](https://agentsearchhq.com/docs/x402?utm_source=agentsearchhq-ai-sdk&utm_medium=package)). Wallet setup takes about two minutes: [guide](https://agentsearchhq.com/wallet-setup?utm_source=agentsearchhq-ai-sdk&utm_medium=package). With a wallet, search pays too unless you set `mode: "free"` or `AGENTSEARCH_MODE=free`.

**Reuse a wallet you already have (0.2.0+).** Instead of pasting a key, set `AGENTSEARCH_WALLET_FILE` to a file holding a 64-hex private key, or JSON with a `privateKey` field. `AGENTSEARCH_WALLET_FILE=agentcash` reuses AgentCash's `~/.agentcash/wallet.json`. The file is read only when signing and its contents are never logged. Encrypted keystores and remote signers (CDP server wallets) are not supported yet.

| Env var | Default |
|---|---|
| `AGENTSEARCH_CARD_KEY` | unset (card-paid prepaid API key `as_live_…`; when set every tool pays from the key via `https://api.agentsearchhq.com/v1/{tool}`, ahead of any wallet) |
| `AGENTSEARCH_API_KEY` | unset (a value starting with `as_live_` is used as the card key when `AGENTSEARCH_BASE_URL` is unset) |
| `AGENTSEARCH_API_URL` | `https://api.agentsearchhq.com` (host for the card key; https only) |
| `AGENTSEARCH_WALLET_PRIVATE_KEY` / `POCKET_PRIVATE_KEY` | unset (paid tools disabled; extract/render use the free trial) |
| `AGENTSEARCH_MAX_TOTAL_ATOMIC` | `1000000` ($1.00 per process) |
| `AGENTSEARCH_MAX_PER_CALL_ATOMIC` | `20000` on the direct route (can only be lowered) |
| `AGENTSEARCH_PAYMENT_ROUTE` | `direct`; `pocket` = Pocket Network Agentic Portal at $0.005/call (search, extract, render only) |
| `AGENTSEARCH_WALLET_FILE` | unset (path to a wallet file instead of a pasted key; `agentcash` = `~/.agentcash/wallet.json`) |
| `AGENTSEARCH_MODE` | unset = `auto` (`auto`, `free` or `paid`) |
| `AGENTSEARCH_FREE_TRIAL` | on; `0` turns off the no-wallet trial |
| `AGENTSEARCH_TIMEOUT_MS` | `30000` |
| `AGENTSEARCH_NO_CLIENT_TAG` | unset (`1` = don't send the anonymous `X-Agent-Client: @agentsearchhq/ai-sdk/<version>` header) |

Spending caps are checked before anything is signed. The key is only used to sign and never appears in tool output or errors. Paid results include a `payment` object (amount, transaction, explorer link). Track spend with `sessionSpentAtomic()` and reset it with `resetSessionBudget()`.

**Screenshots:** `agentsearch_screenshot` returns `{ summary, result }`. The model sees only `summary` (metadata, no image bytes); your app reads `result.screenshot.base64` from the tool result.

## Input checks

Inputs are checked before any request: an empty `query`, or a URL that isn't a full public `http(s)` URL (no credentials, localhost, private IPs or single-label hosts), returns an error without a request, so it never counts against the free limit and nothing is signed.

## Links

- Guide: [Add web search to the Vercel AI SDK](https://agentsearchhq.com/blog/add-web-search-to-vercel-ai-sdk?utm_source=agentsearchhq-ai-sdk&utm_medium=package)
- Agent guide: https://agentsearchhq.com/agents.md?utm_source=agentsearchhq-ai-sdk&utm_medium=package
- MCP server (Claude, Cursor): `npx -y @agentsearchhq/agentsearch-mcp`

MIT. Release notes: [CHANGELOG.md](CHANGELOG.md).
