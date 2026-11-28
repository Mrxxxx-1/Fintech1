# Session 3 · Exercises

!!! abstract "Lab goal"
    Code an interactive compounding & inflation calculator.

[:simple-googlecolab: Open the lab in Colab](https://colab.research.google.com/github/Mrxxxx-1/fintech-labs/blob/main/notebooks/03-compounding.ipynb){ .md-button .md-button--primary target="_blank" }

Click **File → Save a copy in Drive** first so your work is saved. Other options are in the [Setup Guide](../../resources/setup.md).

## Lab Tasks

- Design the slider layout and the "mattress vs. market" chart story
- Code the month-by-month future-value loop with contributions and inflation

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
# 1. Ask for: starting age, monthly contribution, yearly return, yearly inflation.
# 2. Each month until age 65: add the contribution, then grow the balance by one month of return.
# 3. Track a second 'mattress' balance that only gets contributions, no growth.
# 4. Plot both lines, plus the market line adjusted for inflation.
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

- [ ] Use the chart to explain why starting at 15 beats starting at 25, even with the same monthly amount.
- [ ] Walk through one loop iteration and explain what changes when the return goes from 6% to 10%.
- [ ] I changed one input and correctly predicted the result.

??? success "Instructor reference solution"

    ```python
    # TODO: tested reference solution
    ```
