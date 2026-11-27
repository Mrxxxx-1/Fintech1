# Setup Guide

Install everything once, before Session 1. We use ==Python 3.10+==, a ==virtual environment== to keep packages tidy, and JupyterLab or VS Code as the editor. Total time: about 15 minutes.

```mermaid
flowchart LR
    A[Install Python 3.10+] --> B[Create a virtual environment]
    B --> C[Install lab packages]
    C --> D[Run the smoke test]
    D --> E[Ready for Session 1]
```

## 1 · Install Python

| OS | How |
|----|-----|
| Windows | Download from [python.org](https://www.python.org/downloads/) and tick **"Add python.exe to PATH"** |
| macOS | Download from [python.org](https://www.python.org/downloads/) or `brew install python` |

## 2 · Create the Lab Environment

=== "Windows (PowerShell)"

    ```powershell
    mkdir fintech-labs; cd fintech-labs
    python -m venv .venv
    .venv\Scripts\Activate.ps1
    pip install pandas numpy yfinance plotly streamlit jupyterlab
    ```

=== "macOS / Linux"

    ```bash
    mkdir fintech-labs && cd fintech-labs
    python3 -m venv .venv
    source .venv/bin/activate
    pip install pandas numpy yfinance plotly streamlit jupyterlab
    ```

## 3 · Smoke Test

Paste this into a new notebook cell (`jupyter lab`) and run it.

```python
import pandas as pd
import yfinance as yf
import plotly.express as px

prices = yf.download("SPY", period="1y", auto_adjust=True)["Close"].squeeze()
print(f"Rows downloaded: {len(prices)}")
px.line(prices, title="SPY — last 12 months").show()
```

!!! success "You're ready"
    If you see a row count and a line chart, everything works.

## Toolkit at a Glance

| Package | Job in this course |
|---------|--------------------|
| `pandas` | Tables of prices and company data |
| `numpy` | Fast math: returns, ==volatility==, ==compounding== |
| `yfinance` | Free historical prices for stocks, ETFs and crypto |
| `plotly` | Interactive charts you can hover and zoom |
| `streamlit` | Turn a script into a web app with sliders and dropdowns |
