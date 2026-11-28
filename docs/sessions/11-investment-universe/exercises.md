# Session 11 · Exercises

!!! abstract "Lab goal"
    Initialize the project template and data-fetching script.

[:simple-github: Open your Codespace](https://codespaces.new/Mrxxxx-1/fintech-labs?quickstart=1){ .md-button .md-button--primary target="_blank" }

Reopen the same Codespace each session so your work carries over. Details are in the [Setup Guide](../../resources/setup.md).

## Lab Tasks

- Configure the Streamlit layout: sidebar for ticker selection and date range
- Write the `yfinance` loader function for historical OHLCV data

## Starter Code

```python
# TODO: starter imports and data for this lab
```

---

## AI Lab Challenge: Describe → Generate → Understand

See the full [AI Lab Protocol](../../resources/ai-lab-protocol.md).

### Step 1 · Describe (no AI yet, 10 min)

Refine these plain-English steps together. Don't write code yet.

```python
# DESCRIBE:
# 1. Write a function load_prices(tickers, start, end) that downloads closing prices.
# 2. Return one table: one column per ticker, one row per date.
# 3. Handle tickers that return no data (print a warning, skip them).
# 4. Fill or drop missing dates so all columns line up.
```

### Step 2 · Generate (10 min)

Paste your comments into the AI assistant:

```text
I'm a high school student learning Python for finance.
Here is my plan in plain English:

<paste your # DESCRIBE comments>

Please write Python code that follows my plan step by step.
Use only pandas, numpy, yfinance, plotly and streamlit (whichever I need).
Add a comment above each step that matches my numbering.
Do not add features I didn't ask for.
```

### Step 3 · Understand (10 min)

Fill in this table, then explain each row aloud to the instructor.

| Name in code | What it holds (type) | Why it matters for the finance idea | Explained by |
|--------------|----------------------|-------------------------------------|--------------|
| TODO | | | |
| TODO | | | |
| TODO | | | |
| TODO | | | |

---

## Stretch Challenge

!!! todo "Add a stretch challenge"
    One extension for students who finish early: a harder calculation or a better visual.

---

## Teach-Back Checklist

- [ ] Pitch the investment thesis in 60 seconds and justify each asset in the basket.
- [ ] Explain how the loader handles a ticker that doesn't exist or a market holiday.
- [ ] I changed one input and correctly predicted the result.

??? success "Instructor reference solution"

    ```python
    # TODO: tested reference solution
    ```
