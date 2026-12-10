"""Brent-WTI spread and freight analysis.

Reproduces the calculations in the Excel workbook from the daily spot data in
data/brent_wti_spot.csv (EIA Europe Brent spot and WTI Cushing spot, via FRED,
1 Dec 2025 to 1 Dec 2026, accessed 7 Dec 2026).

Question: when the Brent-WTI spread is wide, is it a signal to ship US crude
to Europe once freight is counted?

Usage:
    python brent_wti_analysis.py                 # base case, tables and charts
    python brent_wti_analysis.py --freight 6     # change base freight ($/bbl)
    python brent_wti_analysis.py --no-charts

Everything here mirrors the workbook's Inputs tab; change the defaults below
or pass command-line flags.
"""
from __future__ import annotations

import argparse
from pathlib import Path

import numpy as np
import pandas as pd
from scipy import stats

HERE = Path(__file__).resolve().parent
DATA = HERE / "data" / "brent_wti_spot.csv"
OUT = HERE / "output"

# Inputs (same as the workbook's Inputs tab)
BASE_FREIGHT = 4.50      # $/bbl, flat assumption
ALT_FREIGHT = 8.00       # $/bbl, September record scenario (about $16m / 2m bbl)
POSITION_BBL = 100_000   # static long Brent / short WTI spread
LAG_DAYS = 10            # trading days, USGC to NW Europe voyage
OUTLIER_SD = 3.0         # flag daily spread changes beyond this many std devs


def load(path: Path = DATA) -> pd.DataFrame:
    df = pd.read_csv(path, parse_dates=["date"]).sort_values("date")
    df = df.dropna(subset=["brent", "wti"]).reset_index(drop=True)
    df["spread"] = df["brent"] - df["wti"]
    df["month"] = df["date"].dt.to_period("M")
    return df


def validate(df: pd.DataFrame) -> None:
    """Fail loudly on bad input before any analysis is run."""
    assert df["date"].is_unique, "duplicate dates"
    assert df["date"].is_monotonic_increasing, "dates not sorted"
    assert df[["brent", "wti"]].gt(0).all().all(), "non-positive price"
    assert len(df) > LAG_DAYS + 2, "not enough rows"


def open_share(df: pd.DataFrame, freight: float) -> float:
    """Share of days the spread exceeds freight."""
    return float((df["spread"] > freight).mean())


def lagged_open_share(df: pd.DataFrame, freight: float, lag: int):
    """Brent is taken `lag` days after WTI; only days with a later Brent count.

    Returns (share with lag, share without lag on the same days, n days).
    """
    brent_later = df["brent"].shift(-lag)
    lagged_spread = (brent_later - df["wti"]).dropna()
    same_days = df.loc[lagged_spread.index, "spread"]
    return (
        float((lagged_spread > freight).mean()),
        float((same_days > freight).mean()),
        int(len(lagged_spread)),
    )


def signal_test(df: pd.DataFrame, freight: float, position: int) -> dict:
    """Hold the spread only on days after an 'open' reading (no look-ahead)."""
    d = df.copy()
    d["open"] = d["spread"] > freight
    d["prev_open"] = d["open"].shift(1)
    d["chg"] = d["spread"].diff()
    d = d.dropna(subset=["chg", "prev_open"])  # first day has no change/signal
    d["prev_open"] = d["prev_open"].astype(bool)

    static_pnl = float((d["chg"] * position).sum())
    signal_pnl = float((d.loc[d["prev_open"], "chg"] * position).sum())

    after_open = d.loc[d["prev_open"], "chg"]
    after_closed = d.loc[~d["prev_open"], "chg"]
    t_stat, p_val = stats.ttest_ind(after_open, after_closed, equal_var=False)
    diff = after_open.mean() - after_closed.mean()
    se = np.sqrt(after_open.var(ddof=1) / len(after_open)
                 + after_closed.var(ddof=1) / len(after_closed))
    return {
        "days_open_share": open_share(df, freight),  # all days, as in the workbook
        "static_pnl": static_pnl,
        "signal_pnl": signal_pnl,
        "n_after_open": int(len(after_open)),
        "n_after_closed": int(len(after_closed)),
        "mean_after_open": float(after_open.mean()),
        "mean_after_closed": float(after_closed.mean()),
        "difference": float(diff),
        "std_error": float(se),
        "t_stat": float(t_stat),
        "p_value": float(p_val),
    }


def monthly_table(df: pd.DataFrame, freight: float) -> pd.DataFrame:
    g = df.assign(open=df["spread"] > freight).groupby("month")
    out = g.agg(days=("spread", "size"), avg_brent=("brent", "mean"),
                avg_wti=("wti", "mean"), avg_spread=("spread", "mean"),
                share_open=("open", "mean"))
    out["freight"] = freight
    return out.round(3)


def freight_sensitivity(df: pd.DataFrame, lo: int = 2, hi: int = 15) -> pd.DataFrame:
    rows = [(f, open_share(df, f)) for f in range(lo, hi + 1)]
    return pd.DataFrame(rows, columns=["freight", "share_open"]).round(4)


def flag_outliers(df: pd.DataFrame, n_sd: float) -> pd.DataFrame:
    """Daily spread changes beyond n_sd sample std devs (check against source)."""
    chg = df["spread"].diff()
    sd = chg.iloc[1:].std(ddof=1)
    flagged = df.loc[chg.abs() > n_sd * sd, ["date", "brent", "wti", "spread"]].copy()
    flagged["change"] = chg[flagged.index]
    flagged.attrs["threshold"] = n_sd * sd
    return flagged


def make_charts(df: pd.DataFrame, freight: float, alt: float, position: int) -> None:
    import matplotlib
    matplotlib.use("Agg")
    import matplotlib.pyplot as plt

    OUT.mkdir(exist_ok=True)

    fig, ax = plt.subplots(figsize=(9, 4))
    ax.plot(df["date"], df["brent"], label="Brent (Europe, spot)")
    ax.plot(df["date"], df["wti"], label="WTI (Cushing, spot)")
    ax.set_ylabel("$/bbl"); ax.set_title("Daily spot prices"); ax.legend()
    fig.tight_layout(); fig.savefig(OUT / "fig1_prices.png", dpi=150); plt.close(fig)

    fig, ax = plt.subplots(figsize=(9, 4))
    colours = np.where(df["spread"] > freight, "#2a7f62", "#b0b0b0")
    ax.bar(df["date"], df["spread"], color=colours, width=1.0)
    ax.axhline(freight, ls=":", color="black", label=f"Freight ${freight:.2f}/bbl")
    ax.set_ylabel("Spread, $/bbl"); ax.set_title("Spread vs freight (green = arbitrage open)")
    ax.legend(); fig.tight_layout()
    fig.savefig(OUT / "fig2_spread_vs_freight.png", dpi=150); plt.close(fig)

    d = df.copy()
    d["chg"] = d["spread"].diff()
    d["prev_open"] = (d["spread"] > freight).shift(1).fillna(False).astype(bool)
    d = d.iloc[1:]
    cum_static = (d["chg"] * position).cumsum()
    cum_signal = (d["chg"].where(d["prev_open"], 0.0) * position).cumsum()
    fig, ax = plt.subplots(figsize=(9, 4))
    ax.plot(d["date"], cum_static / 1e6, label="Held all year")
    ax.plot(d["date"], cum_signal / 1e6, color="#c0392b", label="Held only after an open day")
    ax.set_ylabel("Cumulative P&L, $m")
    ax.set_title(f"{position:,} bbl long Brent / short WTI"); ax.legend()
    fig.tight_layout(); fig.savefig(OUT / "fig3_pnl.png", dpi=150); plt.close(fig)

    sens = freight_sensitivity(df)
    fig, ax = plt.subplots(figsize=(9, 4))
    ax.plot(sens["freight"], sens["share_open"] * 100, marker="o")
    ax.axvline(alt, ls=":", color="black", label=f"${alt:.0f} (Sept record scenario)")
    ax.set_xlabel("Freight, $/bbl"); ax.set_ylabel("% of days spread beats freight")
    ax.set_title("Freight sensitivity"); ax.legend()
    fig.tight_layout(); fig.savefig(OUT / "fig4_sensitivity.png", dpi=150); plt.close(fig)


def main() -> None:
    ap = argparse.ArgumentParser(description=__doc__.split("\n")[0])
    ap.add_argument("--freight", type=float, default=BASE_FREIGHT)
    ap.add_argument("--alt-freight", type=float, default=ALT_FREIGHT)
    ap.add_argument("--position", type=int, default=POSITION_BBL)
    ap.add_argument("--lag", type=int, default=LAG_DAYS)
    ap.add_argument("--no-charts", action="store_true")
    a = ap.parse_args()

    df = load()
    validate(df)
    OUT.mkdir(exist_ok=True)

    print(f"{len(df)} trading days, {df['date'].min().date()} to {df['date'].max().date()}")

    base = signal_test(df, a.freight, a.position)
    alt = signal_test(df, a.alt_freight, a.position)
    lag_share, same_share, n_lag = lagged_open_share(df, a.freight, a.lag)
    open_days = df[df["spread"] > a.freight]
    avg_margin = float((open_days["spread"] - a.freight).mean())

    print(f"\n--- Base case: freight ${a.freight:.2f}/bbl ---")
    print(f"Days arb open:               {base['days_open_share']:.1%} "
          f"({len(open_days)} of {len(df)})")
    print(f"With {a.lag}-day lag:             {lag_share:.1%} "
          f"(no lag, same {n_lag} days: {same_share:.1%})")
    print(f"Avg gross margin, open days: ${avg_margin:.2f}/bbl")
    print(f"Held all year:               ${base['static_pnl']:,.0f}")
    print(f"Signal-driven (after open):  ${base['signal_pnl']:,.0f}")
    print(f"Next-day change after open:  {base['mean_after_open']:+.3f} (n={base['n_after_open']})")
    print(f"Next-day change after closed:{base['mean_after_closed']:+.3f} (n={base['n_after_closed']})")
    print(f"Difference {base['difference']:+.3f}, SE {base['std_error']:.3f}, "
          f"t = {base['t_stat']:.2f}, p = {base['p_value']:.3f} (Welch)")

    print(f"\n--- Alternative freight ${a.alt_freight:.2f}/bbl ---")
    print(f"Days arb open:               {alt['days_open_share']:.1%}")
    print(f"Signal-driven P&L:           ${alt['signal_pnl']:,.0f}")

    print("\n--- Outlier days (3 sd on daily spread change) ---")
    out = flag_outliers(df, OUTLIER_SD)
    print(f"Threshold: ${out.attrs['threshold']:.2f}/bbl")
    print(out.to_string(index=False))

    monthly_table(df, a.freight).to_csv(OUT / "monthly_table.csv")
    freight_sensitivity(df).to_csv(OUT / "freight_sensitivity.csv", index=False)
    out.to_csv(OUT / "outliers.csv", index=False)
    pd.DataFrame([{"case": "base", "freight": a.freight, **base},
                  {"case": "alt", "freight": a.alt_freight, **alt}]
                 ).to_csv(OUT / "signal_test.csv", index=False)
    print(f"\nTables written to {OUT}")

    if not a.no_charts:
        make_charts(df, a.freight, a.alt_freight, a.position)
        print("Charts written to", OUT)


if __name__ == "__main__":
    main()
