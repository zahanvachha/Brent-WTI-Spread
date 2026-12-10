# Brent–WTI Spread & Freight Dashboard

An Excel workbook that asks one question: **when the Brent–WTI spread is wide, is it a signal to ship US crude to Europe?**

Prepared by Zahan Vachha, December 2026. Data: EIA daily spot prices via FRED, 1 Dec 2025 to 1 Dec 2026 (248 trading days), accessed 7 Dec 2026.

## Headline results

| Measure | Result |
|---|---|
| Days the spread covered freight at $4.50/bbl | 73% (182 of 248 days) |
| Same, with a 10-day voyage lag | 71% |
| Same, at $8/bbl freight (the September record scenario) | 38% |
| Average gross margin on open days | $7.31/bbl |
| P&L from holding the spread only after an open day (100,000 bbl) | −$2.75m |
| P&L from holding the spread all year | +$681k |
| Same signal strategy at $8/bbl freight | −$4.2m |

Next-day spread change was −$0.15 after an open day and +$0.52 after a closed day. The gap is −$0.67 with a standard error of $0.34 (Welch t = −1.96, p = 0.051). That is borderline, so the workbook treats it as a lead and not a result.

**Reading:** a wide spread was normal this year, but an open arbitrage was a poor guide to what the spread did next. At record freight, the spread covered the cost on well under half of days.

## What is in the workbook

| Tab | Contents |
|---|---|
| Dashboard | Headline cards, four charts, month-by-month table, conclusion, what happened this year, method and limitations, references, commercial reality check |
| Inputs | Every assumption: base freight, position size, voyage lag, outlier threshold, alternative freight, freight by month. Blue-on-yellow cells are the ones to change |
| Analysis | Monthly averages, freight sensitivity table, signal test, Welch t-test |
| Checks | Review of the three outlier days against FRED, and a table of each claim against what its source says |
| Data | The daily Brent and WTI series |

Everything on the Dashboard and Analysis tabs recalculates from the Inputs tab.

## Method

- **Spread:** EIA Europe Brent spot (FOB) minus WTI spot at Cushing, Oklahoma. These are spot prices, not futures.
- **"Arbitrage open":** the day's spread exceeds the freight assumption. Gross margin is spread minus freight, before financing, insurance, fees and lag risk.
- **Voyage lag:** a 10-trading-day transit is tested by comparing the WTI price with the Brent price ten days later (238 days with a matching Brent observation).
- **Signal test:** the strategy holds a 100,000 bbl long Brent / short WTI spread, marked daily, only on days after an open reading. It uses the previous day's signal, so there is no look-ahead.
- **Outliers:** daily spread changes larger than three standard deviations (28 Sep, 2 Oct, 16 Oct) were each checked against FRED. All matched the source, so none were removed.
- **Statistics:** the difference in next-day spread changes is tested with a Welch t-test, which allows each group its own variance.

## Limitations

- **Freight is a flat assumption.** $4.50/bbl is my own figure. The $8/bbl scenario comes from one day's record VLCC rate ($16m for a 270,000 t USGC to UK-Continent run on 4 Sep 2026, about 2m bbl at roughly 7.3 bbl/t). It is a scenario, not a monthly series. A sourced monthly freight series would replace the flat figure.
- **Cushing is not the export price.** A cargo for Europe loads on the US Gulf Coast and is priced off WTI Houston or Midland, which trade at their own differentials to Cushing.
- **Spot is not a hedged cargo.** A cargo bought today arrives weeks later, so today's spread is not the price it sells at. Traders lock the margin by hedging with futures or swaps, which this workbook does not model.
- **The P&L is a spread position, not an arbitrage P&L.** No barrels move, and it ignores financing, insurance, roll and fees.
- **One year of data.** There is no multi-year comparison, so nothing here says whether 2026 was unusual.
- **The signal result is borderline.** p = 0.051 across 247 observations is a lead for further work, not a finding.

## Sources

1. FRED (2026) *Crude Oil Prices: Brent – Europe* (DCOILBRENTEU). Accessed 7 Dec 2026.
2. FRED (2026) *Crude Oil Prices: WTI – Cushing, Oklahoma* (DCOILWTICO). Accessed 7 Dec 2026.
3. Trading Economics (2026) "Brent set for record monthly surge", 30 Mar.
4. OilPrice.com (2026) "Dated Brent above $120 signals a serious oil squeeze", 2 Oct.
5. S&P Global (2026) "Physical Brent sinks to five-month low against futures", 10 Nov.
6. S&P Global (2026) "Americas VLCC rates spike to record highs", 4 Sep.

## Possible extensions

- Replace flat freight with a sourced monthly series.
- Reprice using WTI Houston or Midland instead of Cushing.
- Add several years of history to see whether 2026 is unusual.
- Model the forward curve and a hedged cargo.
