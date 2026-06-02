# My Shopify Sync — Project Brain

Distilled intelligence layer. Updated at each version release via rollup.
Claude reads this at the start of every session to understand the project's history.

Project: Syncs Shopify orders to a local SQLite database
Stack: Python 3.11, requests, SQLite

---

## v0.1.0 — [2025-11-13]

### Patterns noticed
- `src/api/orders.py` is the most-touched file across all commits so far. Any change to the API client ripples into tests and the main sync loop.
- Config and env loading (`config/config.py`) was touched in early commits but not since — treat it as stable but check env var names if adding new integrations.

### Fragile areas
- **DB write atomicity** — `upsert_order()` is not wrapped in a transaction. A failure mid-order leaves partial line_item rows. Flagged in `4bc0e7f`. Not yet fixed.
- **Rate limit retry latency** — Retry logic (added in `a3f91bc`) introduces up to ~30s latency on failure paths. If the sync job runs under a tight timeout (cron, Lambda, etc.) this could cause job-level timeouts while the API client is still retrying.
- **Missing DB index** — `orders` table has no index on `order_id`. Full table scans on lookup. Low impact at current data volume but will degrade as order count grows.

### Decisions made
- `INSERT OR REPLACE` chosen for upserts — intentionally overwrites on re-sync. Manual DB edits will not survive a re-sync. Documented in `4bc0e7f`.
- Retry jitter uses `random` not `secrets` — acceptable for backoff delay, not cryptographic.
- Webhook receiver uses Flask — chosen for simplicity, not for production scale. May need to revisit if webhook volume grows.

### Carry forward to v0.2.0
- Wrap `upsert_order()` in a SQLite transaction to prevent partial writes on failure
- Add `order_id` index to `orders` table
- Add startup validation for all required env vars (not just `SHOPIFY_WEBHOOK_SECRET`)
- Review job timeout settings if deployed to Lambda or similar — retry latency may exceed function timeout
