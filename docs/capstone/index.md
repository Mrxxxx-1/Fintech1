# Phase 2 · Capstone Sprint: "My Future Tech & Investment Lab"

Across Sessions 11–16 each student (or team) builds **one** browser-based research dashboard in ==Streamlit==. It compares a ==multi-asset portfolio==, tears down SpaceX and Unitree, and shows the ==risk== behind every return. The sprint ends with a 15-minute live ==thesis defense==.

## Sprint Milestones

```mermaid
flowchart LR
    S11["S11<br/>Universe &<br/>Data Pipeline"] --> S12["S12<br/>Growth &<br/>Compounding Tab"]
    S12 --> S13["S13<br/>Case Study<br/>Teardown Tab"]
    S13 --> S14["S14<br/>Risk & Allocation<br/>Tab"]
    S14 --> S15["S15<br/>Stress-Test &<br/>Slides"]
    S15 --> S16["S16<br/>Live Showcase &<br/>Defense"]
```

| Session | Objective | Interface & story | Data & math |
|---------|-----------|-------------------|-------------|
| [11](../sessions/11-investment-universe/lesson.md) | Define the research question and set up the repo | Streamlit sidebar: tickers + date range | `yfinance` loader for ==OHLCV== data |
| [12](../sessions/12-growth-explorer/lesson.md) | Show how assets grow wealth over years | Plotly line chart, hover tooltips, log/linear toggle | ==Normalized return== function ($100 at Day 0) |
| [13](../sessions/13-case-teardown/lesson.md) | Embed SpaceX & Unitree analysis | Segment charts & business model cards | Valuation ratio calculators |
| [14](../sessions/14-risk-simulator/lesson.md) | Show that return always comes with risk | Portfolio allocation slider | ==Drawdown== & rolling ==volatility== formulas |
| [15](../sessions/15-polish-defense-prep/lesson.md) | Stress-test and craft the narrative | "Investment Takeaways" section, 8-slide deck | End-to-end data checks |
| [16](../sessions/16-final-showcase/lesson.md) | Present and defend | Business narrative & UX walkthrough | Data & math walkthrough |

## Two Workstreams, One Dashboard

Every dashboard needs both workstreams. A solo student does both; a team can split them, but everyone must be able to explain the whole app at the defense.

| Dimension | Interface & story | Data & math |
|-----------|-------------------|-------------|
| **Focus** | User experience, case studies & business narrative | Data pipelines, multi-asset calculations & metric engine |
| **Key pieces** | Streamlit tabs, layout, Plotly charts, SpaceX & Unitree teardowns, slide deck | `yfinance` loader, compound growth models, drawdown & return math, metric cards |
| **Quality bar** | Visually engaging, intuitive, explains *why* businesses succeed | Accurate, robust to missing dates, cleanly structured |

## Suggested Asset Basket

| Slot | Example ticker | Represents |
|------|----------------|------------|
| Broad market | `SPY` | The whole U.S. large-cap economy |
| Tech mega-cap | `NVDA` | AI hardware leader |
| Frontier space / AI | `SPCX` | SpaceX (post-IPO) |
| Embodied AI | `688836.SS` | Unitree Robotics |
| Digital asset | `BTC-USD` | Bitcoin |

## Assessment

| Evaluation area | Weight | Focus |
|-----------------|--------|-------|
| Classroom participation & labs | ==TBD== | Discussion engagement, weekly notebook exercises |
| Case study insights | ==TBD== | Explaining SpaceX, Unitree, Stripe business models & valuation |
| Capstone dashboard prototype | ==TBD== | Working Streamlit app covering compounding, risk & corporate financials |
| Final showcase & defense | ==TBD== | Clear 15-minute presentation + conceptual Q&A |

!!! todo "Fill in weights"
    The source plan's assessment weights didn't survive extraction. Add the percentages here.

## Sample Defense Questions

1. Why did Unitree's stock surge on day one, and what are the risks of buying at a very high ==P/E multiple==?
2. How does Starlink's ==recurring revenue== model support SpaceX's long-term valuation?
3. Why is ==compounding== over 30 years more powerful than trying to ==time the market==?
