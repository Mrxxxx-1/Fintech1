# Session 12 · Exercises

!!! abstract "Lab goal"
    Build the interactive multi-asset growth tab.

[:simple-github: Open your Codespace](https://codespaces.new/Mrxxxx-1/fintech-labs?quickstart=1){ .md-button .md-button--primary target="_blank" }

Reopen the same Codespace each session so your work carries over. Details are in the [Setup Guide](../../resources/setup.md).

## Lab Tasks

- Connect the output to a Plotly line chart with hover tooltips and a log/linear toggle
- Write the normalized-return and CAGR functions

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
# 1. Take the price table from the Session 11 loader.
# 2. Divide every row by the first row and multiply by 100.
# 3. Compute each asset's CAGR over the chosen period.
# 4. Plot all normalized lines; add a toggle between linear and log scale.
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

- [ ] Explain why the log-scale view tells a fairer story for long time periods.
- [ ] Explain the difference between total growth % and CAGR using your chart.
- [ ] I changed one input and correctly predicted the result.

??? success "Instructor reference solution"

    ```python
    # TODO: tested reference solution
    ```
