# BASISLEX

Brokerage cost-basis subledger and IRS Form 1099-B reporting for IBM i (OS/400)
written in ILE RPG (free-format) with embedded SQL.

`BASISLEX` is the back-office system of record for taxable lot relief on
brokerage accounts. It maintains tax lots, applies corporate-action
adjustments (splits, spin-offs, mergers, return-of-capital, cash-in-lieu),
performs wash-sale detection across the §1091 30-day window, computes
realized gain/loss using FIFO / LIFO / specific-ID / average-cost methods,
and produces the 1099-B/8949 tax forms and a daily journal feed to the
general ledger.

## Library / object layout

| Object        | Type     | Description                                       |
|---------------|----------|---------------------------------------------------|
| `BASLEXLIB`   | *LIB     | Application library                               |
| `LOTMST`      | *FILE    | Open-tax-lot master (acquisition lots)            |
| `LOTHST`      | *FILE    | Closed-lot history (relieved lots)                |
| `TXNJRN`      | *FILE    | Trade and corporate-action journal                |
| `WASHQ`       | *FILE    | Wash-sale candidate queue (replacement search)    |
| `POSMST`      | *FILE    | Position master (account / symbol)                |
| `FXRATE`      | *FILE    | Daily reference FX (settlement-date rates)        |
| `BASISVR`     | *SRVPGM  | Lot-relief & basis math                           |
| `WASHVR`      | *SRVPGM  | Wash-sale detection / disallowance allocation     |
| `CORPVR`      | *SRVPGM  | Corporate-action adjustment engine                |
| `TAX99VR`     | *SRVPGM  | 1099-B / 8949 box mapping & file builder          |
| `GLPSTVR`     | *SRVPGM  | GL posting (real./unreal., wash adj.)             |
| `BLXEOD`      | *PGM     | End-of-day driver                                 |
| `BLXY1099`    | *PGM     | Year-end 1099-B extract                           |

## Build

`CRTBASLEX` (see `src/cl/CRTBASLEX.CLLE`) compiles the DDS, modules,
service programs and binding directories into `BASLEXLIB`.

## Inputs

* Trade feed: TLM (Trade Lifecycle Mgmt) flat file, fixed 384-byte record.
* Corporate-action feed: DTCC CA Web XML, pre-converted to a fixed record.
* FX feed: WM/Reuters 4 p.m. London fix, settlement-date keyed.

## Outputs

* `1099B` / `1099BCOR` IRS Pub 1220 fixed-format file.
* `GLFEED` general-ledger journal entry file.
* `WASHRPT` wash-sale disallowance report (per account / per security).

## Calendar

All dates are stored as packed decimal `YYYYMMDD`. Holding-period and
wash-sale window calculations use ISO calendar days. Settlement is T+1.

## Conventions

* Money is `15P 2` (USD) unless otherwise noted; FX-translated PnL carries
  the original currency in `LOT_CCY`.
* Quantities are `15P 4` (four decimal places of share precision).
* Rounding: half-to-even ("banker's rounding") on all monetary results.
* Decimal data errors abort the job (`*INLR` set on, `EXCP` written to
  `QSYSOPR`); upstream feeds are expected to be clean.

## License

Proprietary. Internal use only.
