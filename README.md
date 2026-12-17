# solvehub-mcp

[![seencxy/solvehub-mcp MCP server](https://glama.ai/mcp/servers/seencxy/solvehub-mcp/badges/score.svg)](https://glama.ai/mcp/servers/seencxy/solvehub-mcp)

MCP server for the [SolveHub](https://www.tiam.codes) CAPTCHA and anti-bot solver API.
Gives Claude, Cursor, VS Code and any other MCP client eight tools to solve a challenge and
get the token or cookies back - Cloudflare Turnstile and challenge page, DataDome, Akamai,
PerimeterX, Imperva, AWS WAF, Alibaba Cloud CAPTCHA 2.0, Arkose FunCaptcha, hCaptcha,
reCAPTCHA v2/v3 (and Enterprise), GeeTest v4 and more through a single REST endpoint.
Live prices: [tiam.codes/docs/prices](https://www.tiam.codes/docs/prices).

Zero dependencies, one `npx` command, Node 18 or newer.

## Tools

| Tool | What it does |
| --- | --- |
| `solve_captcha` | Create a task and wait for it, returning the solution (token, cookies or text). |
| `create_task` | Create a task and return its id immediately, for work you finish later. |
| `get_task` | Status of one task, plus its solution once done. |
| `wait_for_task` | Poll an existing task until it is done, failed or cancelled. |
| `cancel_task` | Cancel a task that is still queued; the reserved amount is refunded. |
| `list_tasks` | Recent tasks, newest first. |
| `get_balance` | Available and reserved balance in USD. |
| `get_prices` | Live per-task price for every challenge type. |

## Install

Get an API key from the [SolveHub console](https://www.tiam.codes); new accounts get a
$0.10 trial credit after Telegram verification.

### Claude Desktop

Edit `claude_desktop_config.json` and restart the app:

```json
{
  "mcpServers": {
    "solvehub": {
      "command": "npx",
      "args": ["-y", "github:seencxy/solvehub-mcp"],
      "env": { "SOLVEHUB_API_KEY": "sh_live_xxx" }
    }
  }
}
```

### Cursor, VS Code, Cline, Windsurf

Most clients read the same JSON in `mcp.json` (VS Code and Cursor use the `servers` key):

```json
{
  "servers": {
    "solvehub": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "github:seencxy/solvehub-mcp"],
      "env": { "SOLVEHUB_API_KEY": "sh_live_xxx" }
    }
  }
}
```

### From a clone

```bash
git clone https://github.com/seencxy/solvehub-mcp
cd solvehub-mcp
SOLVEHUB_API_KEY=sh_live_xxx node index.mjs
```

### Docker

A public image is built from this repo on every push to `main`, so no local Node install is needed:

```bash
docker run -i --rm -e SOLVEHUB_API_KEY=sh_live_xxx ghcr.io/seencxy/solvehub-mcp:latest
```

Claude Desktop (or any stdio client) can launch the same image:

```json
{
  "mcpServers": {
    "solvehub": {
      "command": "docker",
      "args": ["run", "-i", "--rm", "-e", "SOLVEHUB_API_KEY=sh_live_xxx", "ghcr.io/seencxy/solvehub-mcp:latest"]
    }
  }
}
```

## What it looks like in use

> Solve the Cloudflare Turnstile on https://example.com/login. The site key is 0x4AAAAAAA...
> and I am allowed to test this site.

The model calls `solve_captcha` with `type: turnstile` and the challenge fields, then answers
with the token. Types that need a proxy (DataDome, Akamai, PerimeterX, the Cloudflare
challenge page, Alibaba Cloud, FunCaptcha, reCAPTCHA, GeeTest) take a `proxy` argument,
for example `http://user:pass@host:port`; the server converts it into the fields the API
expects.

## Environment variables

| Variable | Default | Meaning |
| --- | --- | --- |
| `SOLVEHUB_API_KEY` | - | Console API key. Required for every tool except `get_prices`. |
| `SOLVEHUB_BASE_URL` | `https://www.tiam.codes` | Override for a self-hosted or staging endpoint. |
| `SOLVEHUB_TIMEOUT_MS` | `30000` | Per-request socket timeout. |

## Billing behaviour you should know

- The price is **frozen when the task is created**, charged **only when it completes**, and
  **refunded** if the task fails or is cancelled. A failed challenge costs nothing.
- The server sends an `Idempotency-Key` on every create, and retries 429/5xx and
  network errors with exponential backoff, so a retry cannot bill the same task twice.
- `get_balance` and `get_prices` are there so an agent can check the cost before
  spending anything.
- `uncertain` is not a failure: the result or its cost is still being confirmed and can
  still resolve, so `wait_for_task` keeps polling the same task instead of giving up.
  Never create a replacement task for an `uncertain` one.

## Supported challenge types

| Type | Required fields (in `task`) |
| --- | --- |
| `turnstile` | `websiteURL`, `websiteKey`; optional `action`, `cdata`, proxy |
| `interstitial` | `websiteURL` + proxy; returns the clearance cookie and user agent |
| `datadome` | `websiteURL`, `captchaUrl` + proxy |
| `akamai` | `websiteURL` + proxy; returns `_abck`, `bm_sz` |
| `perimeterx` | `websiteURL`, `websiteKey` + proxy |
| `imperva` | `websiteURL` + `reeseScriptUrl` (reese84) or `isUtmvc: true` + `scriptURL` |
| `awswaf` | `websiteURL`, `WafScriptUrl` |
| `aliyun` | `websiteURL`, `websiteKey`, `prefix` + proxy |
| `funcaptcha` | `challengeInfo.publicKey`, `challengeInfo.site` + proxy; `platform` `wr` / `tw` for Microsoft / X |
| `hcaptcha` | `websiteURL`, `websiteKey`; `platform` `steam` / `razer` |
| `recaptcha_v2`, `recaptcha_v2_enterprise` | `websiteURL`, `websiteKey` + proxy |
| `recaptcha_v3`, `recaptcha_v3_enterprise` | `websiteURL`, `websiteKey` + proxy; optional `action`, `minScore` |
| `geetest_v4` | `captchaId` + proxy |
| `botguard` | `email`; no proxy |
| `roblox_captcha` | `challengeId`; no proxy |

Availability changes: call `get_prices` first; a type with `available: false` returns
`503 TYPE_UNAVAILABLE`. Exact field names per type are in the [API reference](https://www.tiam.codes/docs).

## Development

```bash
npm test
```

The tests run the JSON-RPC dispatcher, the tool schemas and the polling state machine
against a mocked HTTP layer, so they need no API key and no network.

## Related

- [solvehub-python](https://github.com/seencxy/solvehub-python) - Python SDK, also dependency free
- [solvehub-node](https://github.com/seencxy/solvehub-node) - Node SDK
- [API documentation](https://www.tiam.codes/docs)
- [Anti-bot cookie glossary](https://seencxy.github.io/glossary/) - what `_abck`, `reese84`, `_px3` and `cf_clearance` each contain, and why they expire. In English, 日本語 and Bahasa Indonesia.

## Legal

Use it on systems you own or have written permission to test. That is what the API is for,
and the terms say the same thing.

MIT licensed.
