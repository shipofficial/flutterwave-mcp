# Quality Scorecard: Flutterwave MCP Server

Generated 2026-12-14 00:25 IST by mcp-harness against a local mock API built from the vendor's OpenAPI spec (no vendor keys used).

**Readiness: 100.0/100**  |  Tests: **101/101 passed**  |  Tools: **22** ({'read': 15, 'write': 5, 'destructive': 2})  |  Annotation coverage: **100.0%**

| Metric | Value |
|---|---|
| Spec | Flutterwave v3 1.0.0 (openapi-3.0.0, 88 operations, sha256 `63aae2970842…`) |
| Avg tool definition size (est. tokens) | 130.4 |
| Largest tool definition (est. tokens) | 329 |
| All tool definitions (bytes) | 12850 |

## Score components
| Component | Points |
|---|---|
| tests_pass_rate (40) | 40.0 |
| annotation_coverage (15) | 15.0 |
| schema_compactness (15) | 15.0 |
| description_quality (10) | 10.0 |
| tool_count_in_10_25 (5) | 5 |
| packaging (15) | 15.0 |

## Tests by category
| Category | Passed | Failed |
|---|---|---|
| packaging | 14 | 0 |
| safety | 4 | 0 |
| schema | 24 | 0 |
| invoke | 44 | 0 |
| reliability | 8 | 0 |
| validation | 2 | 0 |
| auth | 2 | 0 |
| transport | 3 | 0 |

## All tests
| Result | Category | Test |
|---|---|---|
| PASS | packaging | pyproject.toml present |
| PASS | packaging | Dockerfile present |
| PASS | packaging | server.json present |
| PASS | packaging | .env.example present |
| PASS | packaging | README.md present |
| PASS | packaging | LICENSE present |
| PASS | packaging | mcpgen.lock.json present |
| PASS | packaging | server.json registry metadata valid |
| PASS | packaging | README has Claude Desktop snippet |
| PASS | packaging | README has Cursor snippet |
| PASS | packaging | README has Windsurf snippet |
| PASS | packaging | README has Docker snippet |
| PASS | packaging | Dockerfile runs non-root HTTP transport w/ healthcheck |
| PASS | packaging | .env.example lists all credential vars |
| PASS | safety | default mode exposes only read-only tools |
| PASS | safety | every default-mode tool has readOnlyHint=true |
| PASS | safety | ENABLE_WRITES exposes writes but not destructive |
| PASS | schema | all manifest tools listed in full mode |
| PASS | schema | tool names unique |
| PASS | schema | flutterwave_list_transactions: name/schema/annotations/description |
| PASS | schema | flutterwave_verify_transaction: name/schema/annotations/description |
| PASS | schema | flutterwave_verify_transaction_by_reference: name/schema/annotations/description |
| PASS | schema | flutterwave_list_transaction_events: name/schema/annotations/description |
| PASS | schema | flutterwave_list_refunds: name/schema/annotations/description |
| PASS | schema | flutterwave_list_settlements: name/schema/annotations/description |
| PASS | schema | flutterwave_get_settlement: name/schema/annotations/description |
| PASS | schema | flutterwave_list_subscriptions: name/schema/annotations/description |
| PASS | schema | flutterwave_list_transfers: name/schema/annotations/description |
| PASS | schema | flutterwave_get_transfer: name/schema/annotations/description |
| PASS | schema | flutterwave_list_beneficiaries: name/schema/annotations/description |
| PASS | schema | flutterwave_get_wallet_balances: name/schema/annotations/description |
| PASS | schema | flutterwave_get_wallet_balance: name/schema/annotations/description |
| PASS | schema | flutterwave_list_banks: name/schema/annotations/description |
| PASS | schema | flutterwave_resolve_bank_account: name/schema/annotations/description |
| PASS | schema | flutterwave_create_transfer: name/schema/annotations/description |
| PASS | schema | flutterwave_retry_transfer: name/schema/annotations/description |
| PASS | schema | flutterwave_create_beneficiary: name/schema/annotations/description |
| PASS | schema | flutterwave_create_refund: name/schema/annotations/description |
| PASS | schema | flutterwave_create_payment_plan: name/schema/annotations/description |
| PASS | schema | flutterwave_cancel_subscription: name/schema/annotations/description |
| PASS | schema | flutterwave_delete_beneficiary: name/schema/annotations/description |
| PASS | invoke | flutterwave_list_transactions (required args) -> GET /v3/transactions |
| PASS | invoke | flutterwave_list_transactions (full args) -> GET /v3/transactions |
| PASS | invoke | flutterwave_verify_transaction (required args) -> GET /v3/transactions/{id}/verify |
| PASS | invoke | flutterwave_verify_transaction (full args) -> GET /v3/transactions/{id}/verify |
| PASS | invoke | flutterwave_verify_transaction_by_reference (required args) -> GET /v3/transactions/verify_by_reference |
| PASS | invoke | flutterwave_verify_transaction_by_reference (full args) -> GET /v3/transactions/verify_by_reference |
| PASS | invoke | flutterwave_list_transaction_events (required args) -> GET /v3/transactions/{id}/events |
| PASS | invoke | flutterwave_list_transaction_events (full args) -> GET /v3/transactions/{id}/events |
| PASS | invoke | flutterwave_list_refunds (required args) -> GET /v3/refunds |
| PASS | invoke | flutterwave_list_refunds (full args) -> GET /v3/refunds |
| PASS | invoke | flutterwave_list_settlements (required args) -> GET /v3/settlements |
| PASS | invoke | flutterwave_list_settlements (full args) -> GET /v3/settlements |
| PASS | invoke | flutterwave_get_settlement (required args) -> GET /v3/settlements/{id} |
| PASS | invoke | flutterwave_get_settlement (full args) -> GET /v3/settlements/{id} |
| PASS | invoke | flutterwave_list_subscriptions (required args) -> GET /v3/subscriptions |
| PASS | invoke | flutterwave_list_subscriptions (full args) -> GET /v3/subscriptions |
| PASS | invoke | flutterwave_list_transfers (required args) -> GET /v3/transfers |
| PASS | invoke | flutterwave_list_transfers (full args) -> GET /v3/transfers |
| PASS | invoke | flutterwave_get_transfer (required args) -> GET /v3/transfers/{id} |
| PASS | invoke | flutterwave_get_transfer (full args) -> GET /v3/transfers/{id} |
| PASS | invoke | flutterwave_list_beneficiaries (required args) -> GET /v3/beneficiaries |
| PASS | invoke | flutterwave_list_beneficiaries (full args) -> GET /v3/beneficiaries |
| PASS | invoke | flutterwave_get_wallet_balances (required args) -> GET /v3/balances |
| PASS | invoke | flutterwave_get_wallet_balances (full args) -> GET /v3/balances |
| PASS | invoke | flutterwave_get_wallet_balance (required args) -> GET /v3/balances/{currency} |
| PASS | invoke | flutterwave_get_wallet_balance (full args) -> GET /v3/balances/{currency} |
| PASS | invoke | flutterwave_list_banks (required args) -> GET /v3/banks/{country} |
| PASS | invoke | flutterwave_list_banks (full args) -> GET /v3/banks/{country} |
| PASS | invoke | flutterwave_resolve_bank_account (required args) -> POST /v3/accounts/resolve |
| PASS | invoke | flutterwave_resolve_bank_account (full args) -> POST /v3/accounts/resolve |
| PASS | invoke | flutterwave_create_transfer (required args) -> POST /v3/transfers |
| PASS | invoke | flutterwave_create_transfer (full args) -> POST /v3/transfers |
| PASS | invoke | flutterwave_retry_transfer (required args) -> POST /v3/transfers/{id}/retries |
| PASS | invoke | flutterwave_retry_transfer (full args) -> POST /v3/transfers/{id}/retries |
| PASS | invoke | flutterwave_create_beneficiary (required args) -> POST /v3/beneficiaries |
| PASS | invoke | flutterwave_create_beneficiary (full args) -> POST /v3/beneficiaries |
| PASS | invoke | flutterwave_create_refund (required args) -> POST /v3/transactions/{id}/refund |
| PASS | invoke | flutterwave_create_refund (full args) -> POST /v3/transactions/{id}/refund |
| PASS | invoke | flutterwave_create_payment_plan (required args) -> POST /v3/payment-plans |
| PASS | invoke | flutterwave_create_payment_plan (full args) -> POST /v3/payment-plans |
| PASS | invoke | flutterwave_cancel_subscription (required args) -> PUT /v3/subscriptions/{id}/cancel |
| PASS | invoke | flutterwave_cancel_subscription (full args) -> PUT /v3/subscriptions/{id}/cancel |
| PASS | invoke | flutterwave_delete_beneficiary (required args) -> DELETE /v3/beneficiaries/{id} |
| PASS | invoke | flutterwave_delete_beneficiary (full args) -> DELETE /v3/beneficiaries/{id} |
| PASS | reliability | 429 then success: retried with Retry-After, succeeds |
| PASS | reliability | 503 x2 then success: exponential backoff recovers |
| PASS | reliability | persistent 500: structured upstream_error, retryable, bounded retries |
| PASS | reliability | persistent 429: structured rate_limited error with hint |
| PASS | reliability | 404: structured not_found error, no retry |
| PASS | reliability | non-idempotent write (flutterwave_create_transfer) NOT retried on 5xx (no duplicate side effects) |
| PASS | reliability | non-idempotent write retried on 429 (request was rejected) |
| PASS | reliability | slow upstream: request timeout -> structured timeout error |
| PASS | validation | missing required args rejected locally (no upstream call) |
| PASS | validation | unknown args rejected (additionalProperties=false) |
| PASS | auth | bad credentials -> auth_error naming env vars, not retried |
| PASS | auth | missing credentials -> auth_missing before any upstream call |
| PASS | safety | write tool call refused in read-only mode (no upstream call) |
| PASS | transport | HTTP /healthz responds |
| PASS | transport | HTTP /mcp without bearer token -> 401 |
| PASS | transport | Streamable HTTP: initialize + tools/list + tools/call |
