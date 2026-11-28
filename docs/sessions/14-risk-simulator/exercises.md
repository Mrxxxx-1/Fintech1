# Session 14 · Exercises

!!! abstract "Lab goal"
    Code drawdown charts and an asset-allocation slider in Streamlit.

[:simple-github: Open your Codespace](https://codespaces.new/Mrxxxx-1/fintech-labs?quickstart=1){ .md-button .md-button--primary target="_blank" }

Reopen the same Codespace each session so your work carries over. Details are in the [Setup Guide](../../resources/setup.md).

## Lab Tasks

- Add the interactive allocation sliders (e.g., S&P 500 / Tech / Crypto) and the risk-return display
- Write the drawdown and rolling-volatility functions and the weighted portfolio return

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
# 1. Read the user's slider weights and make sure they add up to 100%.
# 2. Compute the weighted daily portfolio return.
# 3. Build the portfolio value line, its drawdown line, and its 30-day rolling volatility.
# 4. Show max drawdown and annualized volatility as metric cards.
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

- [ ] Move the crypto slider from 0% to 30% live and narrate what happens to risk.
- [ ] Explain the drawdown formula using the worst day on your chart.
- [ ] I changed one input and correctly predicted the result.

??? success "Instructor reference solution"

    ```python
    # TODO: tested reference solution
    ```
