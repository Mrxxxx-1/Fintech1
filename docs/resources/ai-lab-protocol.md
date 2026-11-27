# AI Lab Protocol: Describe → Generate → Understand

AI coding assistants are ==learning accelerants==, not shortcuts. You write the logic in plain English **first**, let AI draft the code, and then explain every line back. If you can't explain a variable, it doesn't go in the project.

```mermaid
flowchart LR
    D["1 · DESCRIBE<br/>Plain-English comments<br/>(no AI yet)"] --> G["2 · GENERATE<br/>Paste comments into AI<br/>with the prompt template"]
    G --> U["3 · UNDERSTAND<br/>Explain every variable<br/>to the instructor"]
    U -->|"Can't explain it?"| D
    U -->|"Explained ✔"| K[Keep the code]
```

## The Three Steps

| Step | You do | AI does | Done when… |
|------|--------|---------|------------|
| **Describe** | Write numbered `# comments` stating inputs, steps, and output | Nothing | A classmate could code it from your comments alone |
| **Generate** | Paste your comments into the prompt template | Drafts code, UI layout, chart styling | The code runs without errors |
| **Understand** | Fill the variable table; walk the instructor through it | Nothing | Every row of the table is filled and spoken aloud |

## Prompt Template

```text
I'm a high school student learning Python for finance.
Here is my plan in plain English:

<paste your numbered # comments here>

Please write Python code that follows my plan step by step.
- Use only: pandas, numpy, yfinance, plotly, streamlit (whichever I need).
- Keep variable names descriptive.
- Add a short comment above each step that matches my plan's numbering.
- Do not add features I didn't ask for.
```

## Understand Checklist

- [ ] I can say what every variable **holds** (a number? a table? a list?).
- [ ] I can say **why** each calculation is needed for the finance idea.
- [ ] I changed one input and correctly predicted what would happen.
- [ ] I can point to the line that would break if the data had a missing date.

!!! warning "Red flags"
    Code you can't explain, packages you didn't ask for, or a "trading strategy" the AI invented. Delete and go back to **Describe**.
