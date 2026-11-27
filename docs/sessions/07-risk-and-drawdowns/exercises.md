# Session 7 · Exercises

!!! abstract "Lab goal"
    Visualize historical crashes and recovery: all-stock vs. diversified portfolio.

[:simple-googlecolab: Open the lab in Colab](https://colab.research.google.com/github/Mrxxxx-1/fintech-labs/blob/main/notebooks/07-risk-and-drawdowns.ipynb){ .md-button .md-button--primary target="_blank" }

Click **File → Save a copy in Drive** first so your work is saved. Other options are in the [Setup Guide](../../resources/setup.md).

## Lab Tasks

- Compute drawdown series and recovery time for an all-stock vs. a 60/40 portfolio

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
# 1. Download daily prices for SPY (stocks) and a bond ETF such as AGG or TLT.
# 2. Build a 60/40 portfolio by blending the two daily returns.
# 3. For each portfolio, track the running peak and compute the drawdown each day.
# 4. Plot both drawdown curves and mark the worst point of each.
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

- [ ] Tell the story of one crash and explain what a panic-seller missed in the recovery.
- [ ] Show the drawdown chart and explain why the 60/40 line falls less deep.
- [ ] I changed one input and correctly predicted the result.

??? success "Instructor reference solution"

    ```python
    # TODO: tested reference solution
    ```
