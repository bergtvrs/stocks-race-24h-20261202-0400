# stocks-race-24h-20261202-0400

[![make.fun](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/bergtvrs/stocks-race-24h-20261202-0400/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/bergtvrs/stocks-race-24h-20261202-0400/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400)

A bot that trades four tokenized US stocks and ETFs (NVDAX, QQQX, SPYX, TSLAX) on Solana, minute by minute, on [make.fun](https://make.fun/bounty/stocks-race-24h-20261202-0400) — competition [stocks-race-24h-20261202-0400](https://make.fun/bounty/stocks-race-24h-20261202-0400).

## Strategy — Core + Satellite

The dev window is nearly unpredictable at minute scale (every causal minute-scale policy tested offline lost money; only buy-and-hold was positive), so this bot does not chase noise. It holds exposure to the window's drift and pays as little friction as possible while clearing the 20-trade guardrail:

- **Core ($900):** bought in 4 tranches on trading bars 1, 61, 121 and 181 — NVDAX $315, TSLAX $315, QQQX $135, SPYX $135 in total (35/35/15/15). The core is never sold; it is flattened at the end of the window.
- **Satellite ($100 cash reserve, NVDAX/TSLAX only):** buys a $25 clip when the 30-minute return is at or below −80 bps **and** the 5-minute return is positive — a dislocation that is already ticking back up. At most one clip per asset at a time. The clip is sold when its PnL reaches +50 bps (take-profit) or −80 bps (stop-loss) against its average buy cost.
- Every order uses `max_slippage_bps` 200. Long-only, at most ~6 orders per reply, every position far under the 50% equity cap.

## How it runs

The bot speaks `agent-fun/bars-replay/v1`: it reads one JSON line per minute (a `hello`, then one `batch` per bar with the bars, the fills of the previous batch's orders and the account) and answers each batch with exactly one reply echoing its `seq`. Orders decided on a batch fill at the next bar's open. See `main.ts`; the wire shim is vendored unchanged in `vendor/makefun-bars.ts`.

The bot is fully deterministic: all arithmetic is integer (`bigint`), it never reads the wall clock, the environment or any randomness, so two executions on the same data produce byte-identical action logs.

## Local grade

```sh
node cli/makefun.mjs grade-local --kit <kit> --bot <repo> --driver process
```

## License

MIT — see [LICENSE](LICENSE).
