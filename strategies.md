# Scanner strategies

These are two separate **paper-testing** strategies. Keep their alerts, trade logs, and results separate. In both, the entry reference and stop are prices of the **stock**, not the price of an option.

## 1. Timed GEX tag-and-hold

![SPCX replay: a rejection at the $142 GEX level confirms a put signal, but the stock stays above the halfway level and triggers the time exit.](docs/assets/gex-timed-example.svg)

At **10:00 a.m. ET**, freeze the GEX map. The **MVC** is the strongest absolute net GEX level in the map window and sets the direction and target. The **reaction node** is the level on the other side of spot that the stock needs to tag and reject. No entry until a second five-minute candle stays entirely on the trade side of that node.

- **Stock stop:** One cent beyond the extreme of the two setup candles: below the lower low for a call, above the higher high for a put.
- **Exit:** Stop or exact MVC first. If still open at **45 minutes**, exit if the stock closes short of halfway from entry to the MVC. Otherwise, the deadline is **two hours after the signal or five minutes before the regular close**, whichever comes first. Halfway is a check, not a take-profit.

**Example — SPCX, November 2, 2026:** At 10:00 ET, spot was **$140.69**, the reaction was **$142**, and the MVC was **$135**. The first candle tagged $142.02 and closed back below $142; the next stayed below it. The scanner signaled a put at **10:35 ET**, with a **$141.84** stock reference and a **$142.03** stock stop. At **11:20 ET**, the stock was **$141.09**, still above the **$138.42** halfway level for a put. The scanner signaled a time exit.

See the [full GEX rules](strategy-timed-exit.md) and [scanner replay instructions](scanner.md).

## 2. Benchmark pullback

![Illustrative long setup: the dashed SMH benchmark ends up 0.40%; AMD ends up 0.80% after a five-minute pullback and a five-minute turn back up.](docs/assets/benchmark-pullback-example.svg)

**The benchmark sets the direction. The stock is the one that pulls back.** No GEX map or MVC is used.

1. Starting at **10:30 a.m. ET**, check on the half-hour. Over the preceding 30 minutes the benchmark must have moved at least **0.25%** up or down. Use **SMH** for NVDA, AMD, AVGO, MU, and ALAB; use **QQQ** for NBIS, IREN, AAOI, and BE.
2. The stock must move **more than the benchmark in the same direction** over those 30 minutes.
3. In the final ten minutes, the first five-minute move must go against that direction and the next five-minute move must resume it. If the stock is still moving against the trend at the check, there is no alert.

**Example — AMD long, illustrative:** At **10:30 ET**, SMH is up **0.40%** and AMD is up **0.80%** since 10:00. AMD fell from **10:20–10:25**, then rose from **10:25–10:30**. The benchmark confirms the direction, AMD is stronger, and the pullback has started to reverse. The stock-only replay entered at the next minute bar’s open and exited at **11:00 ET**. Reverse the comparisons for a short setup.

**Proposed paper-alert stop:** One cent below the lowest low of the pullback and resumption candles for a long, or one cent above their highest high for a short. Exit at the stop or after 30 minutes, whichever comes first. This is a **separate variant**: the original 30-minute stock test had no stop, and its profit depended on November.

The [paper scanner](scanner.md) checks every five minutes in live mode and logs the benchmark-only, relative-strength, and pullback signals separately, in both directions. The default alerts on benchmark-only long and put/short signals; the other two variants can be selected explicitly. The original half-hour test covered both directions, while the five-minute AMD comparison was long-only. The new bearish alert is a paper rule, not evidence that buying puts is profitable.
