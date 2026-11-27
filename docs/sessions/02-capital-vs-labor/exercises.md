# Session 2 · Exercises

!!! abstract "Lab goal"
    Ingest and filter a table of large companies with `pandas`; compute market caps.

[:simple-googlecolab: Open the lab in Colab](https://colab.research.google.com/github/Mrxxxx-1/fintech-labs/blob/main/notebooks/02-capital-vs-labor.ipynb){ .md-button .md-button--primary target="_blank" }

Click **File → Save a copy in Drive** first so your work is saved. Other options are in the [Setup Guide](../../resources/setup.md).

## Lab Tasks

- Load the company table, computes market caps, filters and ranks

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
# 1. Load the company table (name, ticker, price, shares outstanding) into a DataFrame.
# 2. Create a new column: market cap = price x shares outstanding.
# 3. Sort from largest to smallest and keep the top 10.
# 4. Compare: what fraction of the top-10 total does the #1 company hold?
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

- [ ] Explain to a friend why owning one share of SPY means owning a sliver of 500 companies.
- [ ] Show the top-10 table and explain how market cap is calculated and why price alone is misleading.
- [ ] I changed one input and correctly predicted the result.

??? success "Instructor reference solution"

    ```python
    # TODO: tested reference solution
    ```
