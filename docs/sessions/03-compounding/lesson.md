# Session 3 · Compounding: The 8th Wonder of the World

!!! abstract "Session at a glance"
    | | |
    |---|---|
    | **Phase** | Foundations |
    | **Big idea** | Time is the most powerful input in the compounding formula, and inflation quietly shrinks idle cash |
    | **Key terms** | ==compound growth==, ==interest rate==, ==inflation==, ==real return==, ==time horizon== |
    | **Anchor case** | 10-, 20-, and 40-year wealth simulations (starting at 15 vs. 25 vs. 35) |
    | **Lab** | Code an interactive compounding & inflation calculator → [Exercises](exercises.md) |

## Session Timeline

| Time | Block | What happens |
|------|-------|--------------|
| 0:00–0:25 | Concept Intro & Socratic Discussion | Opening question, then each key idea with one diagram or table |
| 0:25–0:55 | Anchor Case Teardown | 10-, 20-, and 40-year wealth simulations (starting at 15 vs. 25 vs. 35) |
| 0:55–1:05 | Break | Screens off |
| 1:05–1:45 | Guided Python & AI Lab | Code an interactive compounding & inflation calculator |
| 1:45–2:00 | Teach-Back & Preview | Each student explains one idea in 3 minutes |

---

## 1 · Concept Intro (0:00–0:25)

Concept path for today:

```mermaid
flowchart LR
    C0["compound growth"]
    C1["interest rate"]
    C2["inflation"]
    C3["real return"]
    C4["time horizon"]
    C5["dollar-cost averaging"]
    C0 --> C1 --> C2 --> C3 --> C4 --> C5
```

### Key Formula

\[
FV = P(1+r)^{t} \qquad FV_{\text{monthly}} = PMT \times \frac{(1 + r/12)^{12t} - 1}{r/12}
\]

### Start Early vs. Start Late

| Age started | Monthly investment | Assumed annual return | Total invested by 65 | Portfolio value at 65 |
|------------:|-------------------:|----------------------:|---------------------:|----------------------:|
| 15 | $200 | 8% | $120,000 | $1,586,345 |
| 25 | $200 | 8% | $96,000 | $698,202 |
| 35 | $200 | 8% | $72,000 | $298,072 |

*Assumes $200/month, 8% annual return compounded monthly, no inflation adjustment. Starting at 15 instead of 25 adds $24,000 in contributions but ends with 2.3× the wealth. Adjust inputs to match the source plan.*

### Compound growth

!!! todo "Write this concept"
    2–4 sentences explaining ==compound growth==, then a `mermaid` diagram or a compact table.

### Interest rate

!!! todo "Write this concept"
    2–4 sentences explaining ==interest rate==, then a `mermaid` diagram or a compact table.

### Inflation

!!! todo "Write this concept"
    2–4 sentences explaining ==inflation==, then a `mermaid` diagram or a compact table.

### Real return

!!! todo "Write this concept"
    2–4 sentences explaining ==real return==, then a `mermaid` diagram or a compact table.

### Time horizon

!!! todo "Write this concept"
    2–4 sentences explaining ==time horizon==, then a `mermaid` diagram or a compact table.

### Dollar-cost averaging

!!! todo "Write this concept"
    2–4 sentences explaining ==dollar-cost averaging==, then a `mermaid` diagram or a compact table.

### Socratic Questions

!!! todo "Add 3 questions"
    Questions that make students predict or argue *before* the explanation.

---

## 2 · Anchor Case Teardown (0:25–0:55)

**Case:** 10-, 20-, and 40-year wealth simulations (starting at 15 vs. 25 vs. 35)

!!! todo "Build the teardown"
    Use the four-question frame (customer → friction → who pays → moat) or a case-specific table. End with 2–3 discussion prompts, one tagged for each student.

---

## 3 · Break (0:55–1:05)

:material-coffee: Screens off. Ten minutes.

---

## 4 · Guided Python & AI Lab (1:05–1:45)

Code an interactive compounding & inflation calculator. Full instructions are on the [Exercises](exercises.md) page.

---

## 5 · Teach-Back & Preview (1:45–2:00)

Each student picks one prompt and explains it in 3 minutes, without notes.

| # | Teach-back prompt |
|---|-------------------|
| 1 | "Use the chart to explain why starting at 15 beats starting at 25, even with the same monthly amount." |
| 2 | "Walk through one loop iteration and explain what changes when the return goes from 6% to 10%." |

!!! question "Preview: Session 4 · Unicorns & Private Capital: SpaceX"
    TODO: one-sentence hook for next session.
