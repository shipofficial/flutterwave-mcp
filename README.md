# Flutterwave MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-shipofficial-flutterwave-mcp-66ea70ff/badge.svg)](https://www.tensorblock.co/mcp/servers/github-shipofficial-flutterwave-mcp-66ea70ff)
[![shipofficial/flutterwave-mcp MCP server](https://glama.ai/mcp/servers/shipofficial/flutterwave-mcp/badges/score.svg)](https://glama.ai/mcp/servers/shipofficial/flutterwave-mcp)

> Unofficial demo server. Not affiliated with or endorsed by Flutterwave.

Curated [Model Context Protocol](https://modelcontextprotocol.io) server for the Flutterwave API: **22 task-level tools** (from 88 raw API operations), compact schemas, safety annotations on every tool, retries with backoff, and structured errors an agent can act on.

**Safe by default:** the server starts read-only. Set `FLUTTERWAVE_ENABLE_WRITES=1` to expose write tools, and additionally `FLUTTERWAVE_ENABLE_DESTRUCTIVE=1` for destructive ones.

## Tools
| Tool | Tier | What it does |
|---|---|---|
| `flutterwave_list_transactions` | read | List payments received, filtered by date range (from, to), merchant reference (tx_ref), cu |
| `flutterwave_verify_transaction` | read | Verify a transaction by its numeric id and get its final status, amount, currency and cust |
| `flutterwave_verify_transaction_by_reference` | read | Verify a transaction by your own reference (tx_ref) and get its final status, amount and c |
| `flutterwave_list_transaction_events` | read | Show the timeline of events for one transaction (initiated, OTP, charged, failed) to expla |
| `flutterwave_list_refunds` | read | List refunds with their status, amount and the transaction they belong to. |
| `flutterwave_list_settlements` | read | List settlements (payouts of collected funds to your bank), by date range or subaccount. |
| `flutterwave_get_settlement` | read | Get one settlement with its gross amount, fees, net amount and the transactions it covers. |
| `flutterwave_list_subscriptions` | read | List card subscriptions (recurring charges), filterable by customer email, plan, status or |
| `flutterwave_list_transfers` | read | List payouts (transfers) filtered by status, reference or date range. |
| `flutterwave_get_transfer` | read | Get one payout by id with its status, amount, fee, recipient and failure reason. |
| `flutterwave_list_beneficiaries` | read | List saved payout beneficiaries (bank account, bank code, name). |
| `flutterwave_get_wallet_balances` | read | Get available and ledger balances for every currency wallet |
| `flutterwave_get_wallet_balance` | read | Get the available and ledger balance of one currency wallet (for example NGN or USD). |
| `flutterwave_list_banks` | read | List supported banks and their codes for a country (NG, GH, KE, UG, ZA, TZ) |
| `flutterwave_resolve_bank_account` | read | Look up the account holder name for a bank account number and bank code before sending mon |
| `flutterwave_create_transfer` | write | Send a payout to a bank account |
| `flutterwave_retry_transfer` | write | Retry a failed payout by id |
| `flutterwave_create_beneficiary` | write | Save a bank account as a payout beneficiary for later transfers |
| `flutterwave_create_refund` | write | Refund a successful transaction fully (omit amount) or partially (amount in major units) |
| `flutterwave_create_payment_plan` | write | Create a recurring payment plan (amount, name, interval such as monthly, duration in cycle |
| `flutterwave_cancel_subscription` | destructive | Deactivate a customer subscription so no further recurring charges are made |
| `flutterwave_delete_beneficiary` | destructive | Permanently delete a saved payout beneficiary |

## Install

### Claude Desktop
Add to `claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "flutterwave-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/shipofficial/flutterwave-mcp",
        "flutterwave-mcp"
      ],
      "env": {
        "FLUTTERWAVE_SECRET_KEY": "..."
      }
    }
  }
}
```

### Cursor
Add to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):
```json
{
  "mcpServers": {
    "flutterwave-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/shipofficial/flutterwave-mcp",
        "flutterwave-mcp"
      ],
      "env": {
        "FLUTTERWAVE_SECRET_KEY": "..."
      }
    }
  }
}
```

### Windsurf
Add to `~/.codeium/windsurf/mcp_config.json`:
```json
{
  "mcpServers": {
    "flutterwave-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/shipofficial/flutterwave-mcp",
        "flutterwave-mcp"
      ],
      "env": {
        "FLUTTERWAVE_SECRET_KEY": "..."
      }
    }
  }
}
```

### Remote (Streamable HTTP) / Docker
```bash
docker build -t flutterwave-mcp . && docker run -p 8000:8000 --env-file .env flutterwave-mcp
# MCP endpoint: http://localhost:8000/mcp   health: /healthz
```
Or locally: `flutterwave-mcp --transport http --port 8000`.

## Configuration
| Variable | Purpose |
|---|---|
| `FLUTTERWAVE_SECRET_KEY` | bearer credential |
| `FLUTTERWAVE_BASE_URL` | Override API base URL (default https://api.flutterwave.com) |
| `FLUTTERWAVE_ENABLE_WRITES` | 1 = expose write tools (default 0: read-only) |
| `FLUTTERWAVE_ENABLE_DESTRUCTIVE` | 1 = also expose destructive tools (requires ENABLE_WRITES=1) |
| `FLUTTERWAVE_TIMEOUT_S` | Upstream request timeout seconds (default 30) |
| `FLUTTERWAVE_MAX_RETRIES` | Retries on 429/5xx with exponential backoff (default 3) |
| `FLUTTERWAVE_RATE_LIMIT_RPS` | Client-side rate limit (default off) |
| `FLUTTERWAVE_HTTP_BEARER_TOKEN` | HTTP mode: require this bearer token from MCP clients |
| `FLUTTERWAVE_CREDENTIAL_PASSTHROUGH` | HTTP mode: 1 = read upstream creds per request from X-Upstream-<ENV-NAME> headers |

## Reliability
- Exponential backoff with jitter on 429/5xx, honoring `Retry-After`; non-idempotent writes are only retried on 429.
- Request timeouts, optional client-side rate limit, response pruning (nulls removed, long lists capped, size limit).
- Errors are returned as JSON: `{"error": {"type", "message", "status", "hint", "retryable"}}`.

## Provenance
Generated by mcpgen 0.1.0 from spec `Flutterwave v3` v1.0.0 (sha256 `63aae2970842…`). See `QUALITY.md` for the latest test scorecard.

## Development and tests

```bash
pip install -e . pytest pyyaml
pytest -q tests                                   # smoke test
PYTHONPATH=. python harness/run.py --server-dir . --spec spec/openapi.json --out reports   # full mock-API harness + scorecard
```

The harness starts a local mock API generated from the pinned OpenAPI spec snapshot in `spec/`, drives this server over
stdio and Streamable HTTP, invokes every tool, and checks safety, schema and packaging rules. It uses no vendor keys.
`harness/`, `mcpgen/` and `monitor/specdiff.py` are the ShipOfficial toolchain (see https://github.com/shipofficial/mcpgen).
CI (`.github/workflows/ci.yml`) runs the same checks on Python 3.11-3.13.

## Glama listing

This server is listed on Glama: [shipofficial/flutterwave-mcp on Glama](https://glama.ai/mcp/servers/shipofficial/flutterwave-mcp). The listing shows the server's tools and its Glama quality score, and lets you test the server online with [MCP Inspector](https://glama.ai/mcp/inspector). The hosted remote endpoint is listed as a Glama connector: [dev.shipofficial/flutterwave](https://glama.ai/mcp/connectors/dev.shipofficial/flutterwave).

## Maintainer
Maintained by [ShipOfficial](https://shipofficial.dev) · repository: https://github.com/shipofficial/flutterwave-mcp · registry name: `dev.shipofficial/flutterwave` · hosted endpoint: `https://mcp.shipofficial.dev/flutterwave/mcp`

