# 08 · Budget guard

Every paid call goes through `BudgetGuard.run(adapter, request)`. No exception.

## Steps
1. `est = adapter.estimate_cost(request)` — an upper bound.
2. **Reserve**: in one transaction, check all caps (workspace hour/day/month, global day) and the kill switches; if `spent + reserved + est > cap` → refuse with `BudgetRefused(cap, remaining)`. Else insert a `reserved` ledger row.
3. Call the adapter (retries for `rate_limit` reuse the same reservation).
4. **Settle**: write `actual_usd` from usage; state `settled`. If the call failed before the provider did work → `released`. If the result is unknown (timeout after send) → `unknown`, counted as spent at the reserved amount.
5. Warnings at 50 % and 80 % of a daily cap (UI banner; e-mail optional).
6. Hourly rate guard: if spend in the last hour > hourly cap → turn on the workspace kill switch automatically; an adult turns it off.
7. Daily settlement job: compare the ledger with provider usage where an API exists; log differences.

## Defaults (change in config)
- Workspace: 2 USD/day, 1 USD/hour, 20 USD/month.
- Per video: 1 USD; above this the run waits for the adult's decision (`waiting_approval`, gate `budget`).
- Day boundary: workspace timezone.

## Request hash
`sha256(adapter + "\n" + model + "\n" + canonical_body)`. With a cache in `Storage`, the same paid request is not paid twice.

## Origin
Kerahat `ortak/ucret_kapisi.py` + Studio BLOK `src/harcama/` (reserve-first, caps in one query, 50/80 % warnings, hourly auto-stop, daily settlement).
