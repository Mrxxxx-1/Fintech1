# Setup Guide

Labs run in the browser, so nobody installs anything. The first four labs use ==Google Colab== notebooks. The Session 10 lab uses ==GitHub Codespaces==, a full coding workspace that can run Streamlit apps.

```mermaid
flowchart LR
    A["Labs 1–4<br/>Google Colab<br/>(Google account)"] --> B["Session 10<br/>Codespace on the labs repo<br/>(GitHub account)"]
```

| | Google Colab | GitHub Codespaces |
|---|---|---|
| **Used in** | Sessions 2, 4, 6, 8 | Session 10 |
| **Account** | Google account | GitHub account (age 13+) |
| **Cost** | Free | Free personal quota covers the course |
| **Runs** | Notebooks: `pandas`, `plotly`, `yfinance` | Notebooks **and** Streamlit web apps |
| **AI assistant** | Gemini button built in | Any AI chat, or GitHub Copilot if enabled |

## Before the First Lab · Colab

1. Sign in to a Google account.
2. On any Exercises page, click **Open the lab in Colab**.
3. In Colab, click **File → Save a copy in Drive**. Work in *your copy* from now on.
4. Run the cells from the top. When you reach a `# TODO`, write that code, then run the test cell below it.

!!! warning "Save a copy first"
    Changes to the original notebook are not saved. Always work in the copy in your Drive.

## Before Session 10 · Codespaces

1. Create a free account at [github.com](https://github.com/signup).
2. On the Session 10 Exercises page, click **Open your Codespace**, then **Create codespace**.
3. Wait about two minutes for packages to install. `START_HERE.md` opens when it's ready.
4. In the Terminal, run:

    ```bash
    streamlit run apps/10-explorer/app.py
    ```

5. Next session, reopen the **same** Codespace from [github.com/codespaces](https://github.com/codespaces) so your work carries over.

!!! note "Codespaces quota"
    Stop your Codespace when class ends (it also stops by itself after 30 minutes idle). Delete old Codespaces you no longer need from [github.com/codespaces](https://github.com/codespaces).

## When Yahoo Finance Is Blocked

Live prices come from `yfinance`, which can be blocked when many people share one network. Every lab falls back to saved data automatically, and `offline=True` skips Yahoo entirely.

| Helper | Returns |
|--------|---------|
| `load_prices(["SPY", "BTC-USD"], start="2020-01-01")` | Closing prices, one column per ticker |
| `load_ohlcv("AAPL", start="2024-01-01")` | Open, High, Low, Close, Volume for one ticker |
| `load_table("companies")` | Saved table: `companies` or `business_models` |

## Optional · Run Locally

For students who want everything on their own computer:

=== "Windows (PowerShell)"

    ```powershell
    git clone https://github.com/Mrxxxx-1/fintech-labs.git
    cd fintech-labs
    python -m venv .venv
    .venv\Scripts\Activate.ps1
    pip install -r requirements.txt
    jupyter lab
    ```

=== "macOS / Linux"

    ```bash
    git clone https://github.com/Mrxxxx-1/fintech-labs.git
    cd fintech-labs
    python3 -m venv .venv
    source .venv/bin/activate
    pip install -r requirements.txt
    jupyter lab
    ```

## Toolkit at a Glance

| Package | Job in this course |
|---------|--------------------|
| `pandas` | Tables of prices and company data |
| `numpy` | Fast math: returns, ==volatility==, ==compounding== |
| `yfinance` | Free historical prices for stocks, ETFs and crypto |
| `plotly` | Interactive charts you can hover and zoom |
| `streamlit` | Turn a script into a web app with sliders and dropdowns |
