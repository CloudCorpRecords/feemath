# feemath

Reseller fee calculators: marketplace fees, payout and profit for one sale, plus fee changes. feemath is a local forwarding client for the hosted MCP service at mcp.fliprofit.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`calculate_fees`** — Exact US marketplace fees, payout and profit for one sale on one platform (eBay, Poshmark, Mercari, Whatnot, Depop, Etsy, Facebook Marketplace, Amazon, Grailed, Reverb, TCGplayer, TikTok Shop, Vinted). Required: `platform`, `price`.
- **`compare_platforms`** — Ranks all 13 supported US resale platforms by profit for the same sale (each platform's default options). Required: `price`.
- **`get_fee_changes`** — Machine-readable log of real, dated US marketplace fee changes (rate changes, new fees, caps, promotions, ending discounts), each with the platform's own source URL and the date Fliprofit last verified it.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/feemath mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "feemath": {
      "command": "npx",
      "args": ["-y", "@reneturcios/feemath", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/feemath
docker run --rm ghcr.io/cloudcorprecords/feemath calculate_fees '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
feemath calculate_fees '{"platform":"ebay","price":1}'
feemath compare_platforms '{"price":1}'
feemath --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `FEEMATH_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://mcp.fliprofit.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so feemath sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `feemath error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 3 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
