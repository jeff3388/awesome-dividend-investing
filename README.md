# Awesome Dividend Investing [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated guide to dividend growth investing (DGI) — Python tools, data sources, screening frameworks, and key metrics for building a reliable income portfolio.

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
![Last Updated](https://img.shields.io/badge/Updated-2026--04-green)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)

**Why this list exists**: Dividend Growth Investing (DGI) has one of the largest, most active communities in retail investing (r/dividends: 600k+ members), yet Python tools for systematic DGI analysis are almost entirely absent from GitHub. This list bridges that gap: open-source tools, free data sources, and reproducible analysis for income-focused investors.

> **Disclaimer**: Nothing here is financial advice. Dividend history does not guarantee future payments. Always verify data from official company filings.

---

## Table of Contents

- [DGI Philosophy & Key Concepts](#dgi-philosophy--key-concepts)
- [Essential Dividend Metrics](#essential-dividend-metrics)
- [Free Data Sources for Dividend Data](#free-data-sources-for-dividend-data)
- [Python Tools & Scripts](#python-tools--scripts)
- [Screening Criteria & Frameworks](#screening-criteria--frameworks)
- [Dividend Aristocrats & Kings Reference](#dividend-aristocrats--kings-reference)
- [Dividend Reinvestment (DRIP) Modeling](#dividend-reinvestment-drip-modeling)
- [Tax Considerations for Dividend Investors](#tax-considerations-for-dividend-investors)
- [Libraries & Further Resources](#libraries--further-resources)

---

## DGI Philosophy & Key Concepts

Dividend Growth Investing is a strategy centered on buying companies that consistently **raise their dividends over time** — not necessarily those with the highest current yield.

**Core insight**: A stock bought at a 3% yield that grows its dividend at 10%/year will yield 7.8% on your original cost after 10 years. This "yield on cost" compounding is the engine of DGI.

```
Year  Dividend/Share  Yield on $30 Cost Basis
  0       $0.90              3.0%
  5       $1.45              4.8%
 10       $2.33              7.8%
 20       $6.05             20.2%

(Assumes 10% annual dividend growth, $30/share purchase price)
```

**DGI vs. High-Yield Investing**:
| Approach | Current Yield | Dividend Growth | Risk Profile |
|----------|-------------|----------------|-------------|
| DGI | 2–4% | 6–12%/year | Lower (quality bias) |
| High-Yield | 5–10%+ | Flat or declining | Higher (yield trap risk) |
| Balanced | 3–5% | 4–7%/year | Moderate |

**The Yield Trap**: A very high dividend yield (8%+) often signals a dividend that is about to be cut. Always verify the payout ratio and free cash flow coverage before chasing yield.

---

## Essential Dividend Metrics

### Dividend Yield
```
Yield = Annual Dividend Per Share / Current Stock Price
```
- Context matters: 3% in a low-rate environment is attractive; 3% with 10-year Treasury at 5% is less so.
- Trailing yield vs. forward yield — always check which one is quoted.

### Payout Ratio
```
Payout Ratio = Annual Dividends Per Share / EPS
```
- <60%: Sustainable for most companies
- 60–80%: Acceptable if earnings are stable
- >80%: Elevated risk of cut, especially in downturns
- For REITs: Use FFO payout ratio, not EPS (see [awesome-reit-analysis](../awesome-reit-analysis/README.md))
- For MLPs: Use DCF (Distributable Cash Flow) payout ratio

### Dividend Growth Rate (DGR)
```python
def dgr(dividends: list, years: int) -> float:
    """Compound Annual Growth Rate of dividends over N years."""
    return (dividends[-1] / dividends[0]) ** (1 / years) - 1

# Example: Dividend grew from $1.00 to $1.61 over 5 years
print(f"5-Year DGR: {dgr([1.00, 1.61], 5):.1%}")  # → 10.0%
```

### Chowder Number
A quick combined metric: Yield + 5-Year DGR. Higher is generally better.
```
Chowder Number = Current Yield + 5-Year Dividend Growth Rate

Rule of thumb:
  Yield ≥ 3%: Chowder Number > 12 is attractive
  Yield < 3%: Chowder Number > 15 is attractive
```

### Dividend Coverage Ratio (Free Cash Flow Based)
```
FCF Coverage = Free Cash Flow Per Share / Dividend Per Share
```
EPS can be gamed by accounting; FCF is harder to manipulate. A coverage ratio > 1.5 is generally comfortable.

### Years of Consecutive Dividend Growth
The most important qualitative filter:
- **Dividend King**: 50+ consecutive years of increases (e.g., Coca-Cola, Johnson & Johnson, Procter & Gamble)
- **Dividend Aristocrat**: 25+ years in S&P 500 (eligible for NOBL ETF)
- **Dividend Achiever**: 10+ years (Vanguard VIG tracks this)
- **Contender**: 10–24 years
- **Challenger**: 5–9 years

---

## Free Data Sources for Dividend Data

### Dividend History & Growth

**[SEC EDGAR — Dividend History](https://www.sec.gov/cgi-bin/browse-edgar)**
- Source: 8-K filings, DEF 14A, annual reports
- Authoritative for exact ex-dividend dates and amounts
- No structured API for dividends specifically; use XBRL data

**[yfinance](https://github.com/ranaroussi/yfinance)**
- Fastest way to pull dividend history for US stocks
- Data quality: Generally accurate but can have gaps around special dividends

```python
import yfinance as yf
import pandas as pd

def get_dividend_history(ticker: str, years: int = 10) -> pd.DataFrame:
    """Fetch dividend history and compute annual totals."""
    stock = yf.Ticker(ticker)
    divs = stock.dividends
    if divs.empty:
        return pd.DataFrame()

    divs.index = divs.index.tz_localize(None)
    divs = divs[divs.index >= pd.Timestamp.now() - pd.DateOffset(years=years)]
    annual = divs.resample('YE').sum()
    annual.index = annual.index.year
    annual.name = 'Annual Dividend'
    return annual.to_frame()

# Example
history = get_dividend_history('KO', years=10)
print(history)
```

**[Tiingo](https://www.tiingo.com/)**
- Adjusted price data includes clean dividend history
- Free tier: 500 req/hour
- Often more reliable than yfinance for historical accuracy

**[Nasdaq (nasdaq.com/market-activity/stocks/TICKER/dividend-history)](https://www.nasdaq.com)**
- Official Nasdaq dividend history pages — no API, but scrapeable
- Useful for verification

### Fundamental Data (Payout Ratio, FCF)

**[SEC EDGAR XBRL API](https://data.sec.gov/api/xbrl/)**
```python
import requests

def get_dividends_per_share(cik: str) -> dict:
    """Get dividends per share from SEC XBRL data."""
    cik_padded = str(cik).zfill(10)
    url = f"https://data.sec.gov/api/xbrl/companyfacts/CIK{cik_padded}.json"
    data = requests.get(url, headers={"User-Agent": "research@example.com"}).json()
    try:
        return data['facts']['us-gaap']['CommonStockDividendsPerShareDeclared']['units']['USD/shares']
    except KeyError:
        return {}
```

**[SimFin](https://simfin.com/)**
- Free bulk download of income statements and cash flow (includes FCF calculation)
- `pip install simfin`

---

## Python Tools & Scripts

### Script 1: Multi-Stock DGI Screener

```python
import yfinance as yf
import pandas as pd
from datetime import datetime

def dgi_screen(tickers: list, min_years_growth: int = 5, max_payout: float = 0.80) -> pd.DataFrame:
    """
    Screen stocks for DGI quality metrics.

    Args:
        tickers: List of stock tickers to screen
        min_years_growth: Minimum consecutive years with dividend increase
        max_payout: Maximum acceptable payout ratio

    Returns:
        DataFrame with DGI metrics for passing stocks
    """
    results = []

    for ticker in tickers:
        try:
            stock = yf.Ticker(ticker)
            info = stock.info
            divs = stock.dividends

            if divs.empty or info.get('dividendRate', 0) == 0:
                continue

            # Current metrics
            price = info.get('currentPrice') or info.get('regularMarketPrice', 0)
            annual_div = info.get('dividendRate', 0)
            yield_pct = (annual_div / price * 100) if price > 0 else 0
            payout = info.get('payoutRatio', None)
            eps = info.get('trailingEps', None)

            # Dividend growth rate (5-year)
            divs.index = divs.index.tz_localize(None)
            annual = divs.resample('YE').sum()
            dgr_5y = None
            if len(annual) >= 6:
                dgr_5y = (annual.iloc[-1] / annual.iloc[-6]) ** (1/5) - 1

            # Consecutive growth years
            consec = 0
            for i in range(len(annual) - 1, 0, -1):
                if annual.iloc[i] >= annual.iloc[i-1]:
                    consec += 1
                else:
                    break

            # Chowder Number
            chowder = yield_pct + (dgr_5y * 100 if dgr_5y else 0)

            # Filter
            if consec < min_years_growth:
                continue
            if payout and payout > max_payout:
                continue

            results.append({
                'Ticker': ticker,
                'Price': f"${price:.2f}",
                'Yield': f"{yield_pct:.2f}%",
                'Annual Div': f"${annual_div:.2f}",
                'Payout Ratio': f"{payout:.0%}" if payout else "N/A",
                '5Y DGR': f"{dgr_5y:.1%}" if dgr_5y else "N/A",
                'Consec. Years': consec,
                'Chowder #': f"{chowder:.1f}" if dgr_5y else "N/A",
            })

        except Exception as e:
            print(f"Error processing {ticker}: {e}")

    if not results:
        print("No stocks passed the screen.")
        return pd.DataFrame()

    df = pd.DataFrame(results)
    return df.sort_values('Yield', ascending=False)


# Example: Screen classic DGI candidates
watchlist = ['KO', 'JNJ', 'PG', 'MMM', 'ABT', 'T', 'VZ', 'ABBV', 'MO', 'O', 'MSFT', 'AAPL']
result = dgi_screen(watchlist, min_years_growth=10, max_payout=0.85)
print(result.to_string(index=False))
```

---

### Script 2: Dividend Growth Rate Calculator

```python
import pandas as pd
import numpy as np

def analyze_dividend_growth(ticker: str) -> dict:
    """
    Analyze dividend growth consistency and trajectory.
    Returns CAGR at 3, 5, 10 year intervals plus a consistency score.
    """
    import yfinance as yf

    stock = yf.Ticker(ticker)
    divs = stock.dividends.copy()
    if divs.empty:
        return {"error": "No dividend data"}

    divs.index = divs.index.tz_localize(None)
    annual = divs.resample('YE').sum()
    annual = annual[annual > 0]

    def cagr(series, years):
        if len(series) < years + 1:
            return None
        return (series.iloc[-1] / series.iloc[-(years+1)]) ** (1/years) - 1

    # Consistency: % of years with a dividend increase
    increases = sum(1 for i in range(1, len(annual)) if annual.iloc[i] > annual.iloc[i-1])
    consistency = increases / (len(annual) - 1) if len(annual) > 1 else 0

    return {
        'Ticker': ticker,
        '3Y DGR':  f"{cagr(annual, 3):.1%}"  if cagr(annual, 3)  else "N/A",
        '5Y DGR':  f"{cagr(annual, 5):.1%}"  if cagr(annual, 5)  else "N/A",
        '10Y DGR': f"{cagr(annual, 10):.1%}" if cagr(annual, 10) else "N/A",
        'Consistency': f"{consistency:.0%} of years increased",
        'Current Annual': f"${annual.iloc[-1]:.2f}" if len(annual) > 0 else "N/A",
        'Years of Data': len(annual),
    }

# Example
for ticker in ['KO', 'MSFT', 'T']:
    result = analyze_dividend_growth(ticker)
    print(result)
```

---

### Script 3: DRIP Projection (Dividend Reinvestment)

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

def drip_projection(
    initial_investment: float,
    current_yield: float,       # e.g., 0.035 for 3.5%
    dividend_growth_rate: float, # e.g., 0.08 for 8% annual
    price_growth_rate: float,    # e.g., 0.06 for 6% annual capital appreciation
    years: int = 30,
    annual_contribution: float = 0.0,
) -> pd.DataFrame:
    """
    Project portfolio value and income with dividend reinvestment (DRIP).

    Assumptions:
    - Dividends are reinvested quarterly at prevailing price
    - Price grows at a constant rate (simplification)
    - Dividend grows at a constant rate
    """
    rows = []
    shares = initial_investment  # Start in dollar terms, convert to shares below
    price = 100.0  # Normalize to $100
    shares = initial_investment / price
    annual_div_per_share = price * current_yield

    for year in range(1, years + 1):
        price *= (1 + price_growth_rate)
        annual_div_per_share *= (1 + dividend_growth_rate)

        # Quarterly DRIP
        for q in range(4):
            q_dividend = shares * (annual_div_per_share / 4)
            new_shares = q_dividend / price
            shares += new_shares

        # Annual contribution
        if annual_contribution > 0:
            shares += annual_contribution / price

        portfolio_value = shares * price
        annual_income = shares * annual_div_per_share
        yield_on_cost = annual_income / initial_investment

        rows.append({
            'Year': year,
            'Portfolio Value': portfolio_value,
            'Annual Dividend Income': annual_income,
            'Yield on Cost': yield_on_cost,
            'Shares Owned': shares,
        })

    df = pd.DataFrame(rows).set_index('Year')

    # Print key milestones
    print(f"\nDRIP Projection: ${initial_investment:,.0f} initial | {current_yield:.1%} yield | {dividend_growth_rate:.1%} DGR\n")
    print(f"{'Year':<6} {'Portfolio':>12} {'Annual Income':>14} {'Yield on Cost':>14}")
    print("-" * 50)
    for y in [5, 10, 15, 20, 25, 30]:
        if y <= years:
            row = df.loc[y]
            print(f"{y:<6} ${row['Portfolio Value']:>11,.0f} ${row['Annual Dividend Income']:>13,.0f} {row['Yield on Cost']:>13.1%}")

    return df


# Example: $50,000 in a 3.5% yielder with 8% DGR, adding $500/month
projection = drip_projection(
    initial_investment=50_000,
    current_yield=0.035,
    dividend_growth_rate=0.08,
    price_growth_rate=0.06,
    years=30,
    annual_contribution=6_000,   # $500/month
)
```

---

## Screening Criteria & Frameworks

### The Basic DGI Checklist

```
Minimum quality criteria (adjust to your risk tolerance):
□ Dividend yield: 1.5% – 6% (avoid yield traps above 6%)
□ Payout ratio: < 75% (EPS-based) or < 85% (FCF-based)
□ Consecutive years of dividend growth: ≥ 5 years (ideally ≥ 10)
□ 5-year Dividend Growth Rate: ≥ 5% (beats inflation)
□ FCF coverage ratio: ≥ 1.3×
□ Revenue trend: stable or growing (not shrinking)
□ Debt/Equity: sector-appropriate (utilities can carry more)

Quality enhancers (nice to have):
□ Chowder Number ≥ 12 (for stocks yielding ≥ 3%)
□ Chowder Number ≥ 15 (for stocks yielding < 3%)
□ Dividend King or Aristocrat status
□ Sector diversification across ≥ 4 sectors
□ S&P credit rating: BBB+ or above
```

### Sectors Most Represented in DGI Portfolios

| Sector | Why Common in DGI | Representative Stocks |
|--------|------------------|----------------------|
| Consumer Staples | Recession-resistant, stable cash flows | KO, PG, CL, MKC |
| Healthcare | Aging demographics, pricing power | JNJ, ABT, MDT, BMY |
| Industrials | Diversified, long dividend histories | MMM, EMR, GWW, ITW |
| Utilities | Regulated, predictable revenue | SO, DUK, AWK, WEC |
| Financials | Banks + insurers with strong FCF | JPM, BLK, CB, AFL |
| Technology | Growing dividends from cash-rich leaders | MSFT, AAPL, TXN, AVGO |
| REITs | High current yield, REIT-specific rules | O, MAIN, NNN, WPC |

---

## Dividend Aristocrats & Kings Reference

### Dividend Kings (50+ Years of Consecutive Growth, as of 2026)

```python
# Reference data — always verify against official sources
dividend_kings = [
    {"ticker": "KO",   "name": "Coca-Cola",           "streak": 64},
    {"ticker": "PG",   "name": "Procter & Gamble",     "streak": 70},
    {"ticker": "MMM",  "name": "3M",                   "streak": 66},  # Watch for cuts
    {"ticker": "JNJ",  "name": "Johnson & Johnson",    "streak": 63},
    {"ticker": "CL",   "name": "Colgate-Palmolive",    "streak": 61},
    {"ticker": "EMR",  "name": "Emerson Electric",     "streak": 68},
    {"ticker": "GPC",  "name": "Genuine Parts",        "streak": 70},
    {"ticker": "LOW",  "name": "Lowe's",               "streak": 62},
    {"ticker": "CINF", "name": "Cincinnati Financial", "streak": 66},
    # ... verify full list at suredividend.com or dripinvesting.org
]
```

> **Source**: The most maintained public lists are at [SureDividend.com](https://www.suredividend.com/dividend-kings/) and [DRIPinvesting.org](http://www.dripinvesting.org/). Always cross-reference with SEC filings.

### ETFs for Dividend Growth Exposure

| ETF | Index | Criterion | Expense Ratio | Yield (approx 2026) |
|-----|-------|-----------|--------------|-------------------|
| NOBL | S&P 500 Dividend Aristocrats | 25+ yr growth, S&P 500 | 0.35% | ~2.0% |
| VIG | Nasdaq US Dividend Achievers Select | 10+ yr growth | 0.06% | ~1.8% |
| DGRO | Morningstar US Dividend Growth | Payout < 75%, 5+ yr growth | 0.08% | ~2.3% |
| SCHD | Dow Jones US Dividend 100 | Quality + yield composite | 0.06% | ~3.5% |
| HDV | Morningstar Dividend Yield Focus | High yield + quality | 0.08% | ~3.8% |

---

## Dividend Reinvestment (DRIP) Modeling

### The Math of Yield on Cost

The concept that makes DGI compelling is that your effective yield grows over time:

```
Yield on Cost (Year N) = (Initial Yield) × (1 + DGR)^N

Example: 3% initial yield, 8% DGR
Year 5:  3% × 1.08^5  = 4.41%
Year 10: 3% × 1.08^10 = 6.47%
Year 20: 3% × 1.08^20 = 13.98%
```

### DRIP vs. No-DRIP Comparison

```python
def compare_drip_vs_no_drip(investment: float, yield_pct: float,
                              dgr: float, price_growth: float, years: int = 20):
    """Compare DRIP vs. taking dividends as cash."""
    price = 100.0
    shares_drip = investment / price
    shares_no_drip = investment / price
    annual_div = price * yield_pct

    drip_values, cash_values, cumulative_cash = [], [], 0

    for yr in range(1, years + 1):
        price *= (1 + price_growth)
        annual_div *= (1 + dgr)

        # DRIP: reinvest all dividends
        q_div = shares_drip * (annual_div / 4)
        for _ in range(4):
            shares_drip += (shares_drip * (annual_div / 4)) / price

        drip_values.append(shares_drip * price)

        # No DRIP: collect dividends as cash
        cash_div = shares_no_drip * annual_div
        cumulative_cash += cash_div
        cash_values.append(shares_no_drip * price + cumulative_cash)

    print(f"{'Year':<6} {'DRIP Total':>12} {'No-DRIP Total':>14} {'DRIP Advantage':>15}")
    for i, yr in enumerate([5, 10, 15, 20]):
        if yr <= years:
            adv = drip_values[yr-1] - cash_values[yr-1]
            print(f"{yr:<6} ${drip_values[yr-1]:>11,.0f} ${cash_values[yr-1]:>13,.0f} ${adv:>14,.0f}")
```

---

## Tax Considerations for Dividend Investors

**Qualified vs. Ordinary Dividends**:
- **Qualified**: Taxed at long-term capital gains rates (0%, 15%, or 20%). Most US common stock dividends qualify if held 61+ days.
- **Ordinary**: Taxed as ordinary income. REITs, MLPs, money market dividends are typically ordinary.

**Tax-Efficient Account Placement**:
```
Taxable account:     Growth stocks (Aristocrats with low current yield, high DGR)
                     → Minimize current dividend tax drag
IRA / 401(k):        High-yield dividend stocks (utilities, REITs, high-yield)
                     → Defer or eliminate dividend taxation
Roth IRA:            Highest-growth dividend growers (MSFT, AAPL)
                     → Tax-free compounding on highest-growth assets
```

**Foreign Dividend Withholding**:
- Foreign stocks (ADRs) withhold taxes at source (often 15-30%)
- US investors may claim a Foreign Tax Credit on Form 1116
- In taxable accounts, this credit is usable; in IRAs, it is permanently lost

---

## Libraries & Further Resources

### Python Libraries

| Library | Purpose | Install |
|---------|---------|---------|
| `yfinance` | Dividend history, stock data | `pip install yfinance` |
| `simfin` | Fundamental data including FCF | `pip install simfin` |
| `tiingo` | Clean adjusted price + dividend data | `pip install tiingo` |
| `pandas` | Time series analysis of dividend streams | `pip install pandas` |
| `matplotlib` | Dividend growth visualization | `pip install matplotlib` |

### Reference Communities

- **r/dividends** — Largest retail DGI community; wiki has screener resources
- **r/dividendgang** — Higher-yield focus, different philosophy from pure DGI
- **Bogleheads Forum** — DGI debated vs. total return; good critical analysis
- **[DRIPinvesting.org](http://www.dripinvesting.org/)** — David Fish's CCC list (Contenders, Challengers, Champions) is the gold standard DGI reference spreadsheet

### Essential Reading

- **Lowell Miller, *The Single Best Investment*** (2006) — The foundational DGI book; aging but philosophically sound
- **Josh Peters, *The Ultimate Dividend Playbook*** (2008) — Morningstar analyst's practical DGI guide
- **Jeremy Siegel, *Stocks for the Long Run*** — Empirical foundation for dividend reinvestment compounding
- **Research**: Hartford Funds publishes annual "Power of Dividends" research showing dividend contribution to total return (freely downloadable)

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Most welcome:
- Verified dividend king/aristocrat status updates (annual changes happen in January)
- Scripts for specific broker dividend import formats
- Non-US dividend investing frameworks (Canadian DRIP, UK dividend investing)

---

## License

[CC0 1.0 Universal](LICENSE) — Public domain.
