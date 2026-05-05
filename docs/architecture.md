# BASISLEX architecture

## Module map

```
   ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
   │  BLXEOD      │───▶│  BASISVR     │───▶│  POSMST      │
   │  (driver)    │    │  lot relief  │    │  LOTMST      │
   └──────┬───────┘    └──────┬───────┘    │  LOTHST      │
          │                   │            └──────────────┘
          ▼                   ▼
   ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
   │  CORPVR      │    │  WASHVR      │───▶│  WASHQ       │
   │  CA adjust   │    │  §1091 scan  │    └──────────────┘
   └──────┬───────┘    └──────┬───────┘
          │                   │
          ▼                   ▼
   ┌──────────────────────────────────┐
   │  GLPSTVR  (journal entries)      │
   └────────────┬─────────────────────┘
                ▼
        ┌──────────────┐
        │   TAX99VR    │  (year-end)
        └──────────────┘
```

## Lot-relief algorithm

1. On a sell, `BASISVR` selects open lots in the account/security according
   to the account's `RELIEF_METHOD` (FIFO / LIFO / SPEC / AVGC).
2. Each candidate lot is partially or fully consumed; partial relief
   creates a residual `LOTMST` row and a closed `LOTHST` row.
3. `WASHVR` is invoked synchronously when the realized PnL of the closed
   lot is negative; it scans the prior 30 calendar days **and** following
   30 calendar days for replacement purchases in the same security
   (CUSIP-level identity).
4. Disallowed loss is added to the cost basis of the matched replacement
   lot (§1091(d)) and the holding-period start of the replacement lot is
   adjusted to the original lot's acquisition date.

## Average cost

When `RELIEF_METHOD = 'AVGC'`, all open lots in the security collapse
into a single synthetic running average. New buys update the running
average; sells relieve at the running average; when position goes flat
the running totals are reset. (See `BASISVR.AVGC_RELIEF`.)

## Wash-sale window

The wash window is **30 days before the loss sale, the loss sale day,
and 30 days after** — a 61-day window total per §1091. Replacement
purchases are matched in chronological order; disallowance is allocated
proportionally when the replacement lot quantity is less than the loss
lot quantity.

## FX translation

Foreign-currency lots are stored in their natural currency. Realized
PnL is translated at the **settlement-date** WM/Reuters 4 p.m. London
fix. (Section 988 functional-currency taxpayers can override via the
account-level `FUNC_CCY` field.)

## Corporate actions

| CA type        | Effect                                                       |
|----------------|--------------------------------------------------------------|
| Forward split  | Lot quantity × ratio; cost per share / ratio                 |
| Reverse split  | Lot quantity / ratio; cost per share × ratio; cash-in-lieu   |
| Spin-off       | Allocate basis pro-rata using fair-value ratio               |
| Merger (cash)  | Treated as sale at deal price; full lot relief               |
| Merger (stock) | Substitute target CUSIP, preserve basis & holding period     |
| RoC            | Reduce cost basis; if basis < 0 record gain                  |
| Stock dividend | Add zero-basis lot at ex-date *unless* taxable               |

## GL feed

Each closed lot produces a balanced JE: debit cash/clearing, credit
position-at-cost, plus a realized P/L plug. Wash-sale disallowance
produces a memo-only journal (no cash impact) reclassifying the
disallowed amount into the replacement lot's "deferred basis" subaccount.
