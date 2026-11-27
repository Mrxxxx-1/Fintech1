# Session 10 · Exercises

!!! abstract "Lab goal"
    Build a 1-page stock & crypto explorer with a ticker box and date filter.

[:simple-github: Open your Codespace](https://codespaces.new/Mrxxxx-1/fintech-labs?quickstart=1){ .md-button .md-button--primary target="_blank" }

Reopen the same Codespace each session so your work carries over. Details are in the [Setup Guide](../../resources/setup.md).

## Lab Tasks

- Layout: title, sidebar, chart placement, colors and labels
- Data: `yfinance` download, caching, and the candlestick figure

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
# 1. Show a text box where the user types a ticker (default AAPL).
# 2. Show a date range picker in the sidebar.
# 3. Download OHLCV data for that ticker and range; show a friendly error if it's empty.
# 4. Draw an interactive candlestick chart with Plotly.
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

- [ ] Demo the app live and explain each control from a user's point of view.
- [ ] Explain what happens, line by line, when the user changes the ticker.
- [ ] I changed one input and correctly predicted the result.

??? success "Instructor reference solution"

    ```python
    # TODO: tested reference solution
    ```
