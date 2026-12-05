# Labs: Instructor Notes

One lab per two-session meeting, at the end of the meeting. Some Exercises pages also end with one optional "Go deeper" video or reading for home; its sample answer is under the lab below. Each notebook has one or two `# TODO` cells, a test cell that prints `All tests passed!`, a few ready-made cells that use the student's code, a Your Turn cell, and one closing question. Students may use Gemini in Colab for the TODOs; ask them to explain their code before moving on.

Expected numbers below come from the Nov 27, 2026 data snapshot. With live Yahoo data the last digits can differ slightly.

## Lab 1 · Build a Digital Ledger (Session 2 page, covers Sessions 1–2)

**TODO, `transfer()`:**

```python
def transfer(sender, receiver, amount):
    if amount <= 0:
        print(f"REJECTED: amount must be positive (got {amount})")
        return False
    balance = ledger.get(sender, 0)
    if balance < amount:
        print(f"DECLINED: {sender} has ${balance:.2f}, needs ${amount:.2f}")
        return False
    ledger[sender] -= amount
    ledger[receiver] = ledger.get(receiver, 0) + amount
    history.append({"from": sender, "to": receiver, "amount": amount})
    print(f"APPROVED: {sender} -> {receiver} ${amount:.2f}")
    return True
```

Expected after Cell 4: the coffee shop keeps $96.80 of $100 and money is conserved.

**Your Turn, rank the biggest companies:**

```python
companies["market_cap"] = companies["price"] * companies["shares_outstanding"]
top10 = companies.sort_values("market_cap", ascending=False).head(10)
print(top10[["name", "price", "market_cap"]])
print(f"{top10['name'].iloc[0]}: {top10['market_cap'].iloc[0] / top10['market_cap'].sum():.1%} of the top 10")
```

Apple is #1 at about $5.21 trillion, 20.2% of the top-10 total. Eli Lilly has the highest share price ($1,392) but is only #9.

**Closing question (sample answer):** One ledger run by one party is a single point of failure: that party could change balances, or a hacker could. A blockchain gives every participant a copy and only accepts a new page when the network agrees, so no single bank has to be trusted. This sets up Session 6.

**Go deeper, Casual Finance video:** no sample answer yet. Watch it and add one here.

## Lab 2 · Market vs. Mattress (Session 4 page, covers Sessions 3–4)

**TODO, `simulate()`:**

```python
def simulate(start_age, monthly, annual_return, retire_age=65):
    rows = []
    market = mattress = 0.0
    for month in range(1, (retire_age - start_age) * 12 + 1):
        market += monthly
        mattress += monthly
        market *= 1 + annual_return / 12
        rows.append({"age": start_age + month / 12, "market": market, "mattress": mattress})
    return pd.DataFrame(rows)
```

Expected with the default inputs: market $1,596,921, mattress $120,000, $364,269 in today's dollars. Start-age race: $1,596,921 / $702,856 / $300,059. The lesson table shows $1,586,345 at 15 because it adds each deposit at the end of the month; mention it if a student compares.

**Your Turn, the $1 million question:** about **$125.24 a month** from 15. A binary search over `simulate()`:

```python
low, high = 0, 1000
while high - low > 0.01:
    mid = (low + high) / 2
    if simulate(15, mid, annual_return).iloc[-1]["market"] < 1_000_000:
        low = mid
    else:
        high = mid
print(f"${high:,.2f} per month")
```

**Closing question (sample answer):** The first dollars have the most years to compound. A dollar invested at 15 doubles about five and a half times by 65 at 8%; a dollar invested at 25 has ten fewer years, so it misses the last, biggest doublings.

**Go deeper, Paul Graham's "Startup = Growth" (sample answer):** At 6% a week, 72 ÷ 6 ≈ 12 weeks to double (5% ≈ 14 weeks, 7% ≈ 10). That is about four doublings a year, which is why Graham's table shows 5% a week turning into about 12.6× in a year. Investors pay for where that growth leads, not today's profit: a small share of a company that keeps doubling can end up worth far more than any profit it makes now. SpaceX's valuation is a bet on Starlink and future launches, not on this year's earnings.

## Lab 3 · Crypto vs. Stocks (Session 6 page, covers Sessions 5–6)

**TODO, returns and volatility:**

```python
returns = prices.pct_change().dropna()
volatility = returns.rolling(30).std() * np.sqrt(252)
```

Expected: average volatility about BTC 0.58, ETH 0.77, SPY 0.16. $1,000 on Jan 2, 2018 became about $4,000 in BTC, $1,900 in ETH and $3,100 in SPY.

**Your Turn, the worst days:**

```python
for ticker in returns.columns:
    print(ticker)
    print(returns[ticker].nsmallest(3).round(3))
```

All three had their worst days in March 2020 (BTC −37% and ETH −42% on Mar 12; SPY −11% on Mar 16). In a panic, people sell everything at once, so crypto did not protect anyone.

**Closing question (sample answer):** Money you need next year should not be in Bitcoin: it can easily be down 50% when you need it. Money you won't touch for 20 years can ride out swings, but even then most people keep crypto to a small slice they can afford to lose.

**Go deeper, Bitcoin white paper (sample answer):** Paying someone online needs a trusted middleman (a bank or card network) to stop double-spending. Bitcoin lets two people pay each other directly, with a shared public ledger that the network agrees on instead of a middleman.

## Lab 4 · Crashes and Recovery (Session 8 page, covers Sessions 7–8)

**TODO, `drawdown()`:**

```python
def drawdown(values):
    return values / values.cummax() - 1
```

Expected with `stocks_weight = 0.6`: all stocks worst −55%, stocks + bonds worst −35%, both on Mar 9, 2009.

**Your Turn, recovery time:**

```python
for name in portfolios:
    values = portfolios[name]
    low_day = drawdowns[name].loc[:"2010"].idxmin()
    old_peak = values.loc[:low_day].max()
    back = values.loc[low_day:][values.loc[low_day:] >= old_peak].index[0]
    print(f"{name}: low on {low_day.date()}, back on {back.date()} ({(back - low_day).days} days)")
```

All stocks took 1,256 days (back Aug 16, 2012); stocks + bonds took 603 days (back Nov 2, 2010).

**Closing question (sample answer):** Diversification lowers risk but doesn't remove it. Bonds usually cushion stock crashes, but in 2022 rising interest rates hit both at once (all stocks fell about 25% from its peak, the mix about 21%). Owning different things helps most when they don't all react to the same cause.

**Go deeper, Howard Marks on investing through 2008 (sample answer):** Prices fall because people sell in fear, not because the businesses suddenly became worthless, so the same dollar buys more future earnings. It feels like the worst time because the news is terrible, nobody knows where the bottom is, and what you already own is down too. The S&P 500 fell about 55% into March 2009 (with dividends) and was back at its old peak by August 2012: $10,000 invested at the March 2009 low became about $147,000 by Nov 2026. Marks's firm raised money before 2008 so it had cash to invest during the panic. This answer follows the chapter topic; check it against the clip (10:21 to 20:22).

## Lab 5 · Stock & Crypto Explorer (Session 10 page, covers Sessions 9–10)

Runs in GitHub Codespaces (`apps/10-explorer/`). Students write a plain-English plan in the DESCRIBE comments, then have an AI assistant generate the code. Check the plan before they generate: it should name the widgets, the data function, what happens on a bad ticker, and the chart.

**Reference solution, `app.py`** (tested with Streamlit's `AppTest`: AAPL and BTC-USD draw a candlestick chart; a bad ticker shows the friendly error; a start date after the end date shows an error):

```python
import sys
from datetime import date
from pathlib import Path

import plotly.graph_objects as go
import streamlit as st

sys.path.insert(0, str(Path(__file__).resolve().parents[2]))  # find fintech_data.py
from fintech_data import load_ohlcv  # noqa: E402

st.set_page_config(page_title="Stock & Crypto Explorer", page_icon="📈", layout="wide")
st.title("📈 Stock & Crypto Explorer")

ticker = st.text_input("Ticker", "AAPL").strip().upper()
start = st.sidebar.date_input("Start date", date(2024, 1, 1))
end = st.sidebar.date_input("End date", date.today())


@st.cache_data
def get_data(ticker, start, end):
    return load_ohlcv(ticker, start=str(start), end=str(end))


if start >= end:
    st.error("Start date must be before end date.")
    st.stop()

try:
    df = get_data(ticker, start, end)
except Exception as err:
    st.error(f"Couldn't load {ticker}: {err}")
    st.stop()

if df.empty:
    st.warning(f"No data for {ticker} in that date range.")
    st.stop()

fig = go.Figure(go.Candlestick(
    x=df.index, open=df["Open"], high=df["High"], low=df["Low"], close=df["Close"], name=ticker,
))
fig.update_layout(title=f"{ticker} daily price", xaxis_rangeslider_visible=False, height=600)
st.plotly_chart(fig, width="stretch")
```

Run it with `streamlit run apps/10-explorer/app.py`; Codespaces opens port 8501 in a preview tab.

Things to look for:

- **Caching:** without `@st.cache_data`, every click re-downloads the data. Have students add a `print()` inside `get_data` and watch the terminal to see it run only once per ticker and date range.
- **Errors:** AI-generated code often skips the `try/except`. Try a ticker like `NOTREAL` together; the app should show a message, not a red traceback.
- **Deprecated arguments:** older AI answers use `use_container_width=True`; current Streamlit wants `width="stretch"`. A good moment to say "AI code can be out of date."
- **Stretch ideas** for fast students: a moving-average line (`df["Close"].rolling(50).mean()` as a `go.Scatter`), a volume bar chart below, or a `st.metric` with the period's return.

**Go deeper, Steve Eisman interview (sample answer):** A technology can win while its stocks still lose: the internet changed everything, but many internet stocks crashed in 2000 because prices had run far ahead of profits. Eisman also says AI companies have no moat and that much of the boom rests on two companies still losing money (OpenAI and Anthropic). For young people he recommends skipping stock picking and investing steadily in an S&P 500 index fund (see the episode's chapters "Why the Dot-Com Bubble Is the Real Lesson for AI" and "What Should You Do With $1,000 Today?"; check the details against the video).
