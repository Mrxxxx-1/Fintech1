# Session 6 · Digital Assets: Decentralized Money

!!! abstract "Session at a glance"
    | | |
    |---|---|
    | **Phase** | Case Analysis |
    | **Big idea** | Crypto solves digital scarcity without a central bank, but its price swings demand separate risk rules |
    | **Key terms** | ==digital scarcity==, ==blockchain==, ==cryptographic hash==, ==Proof of Work==, ==Proof of Stake== |
    | **Anchor case** | Bitcoin (BTC) & Ethereum (ETH) |
    | **Lab** | Fetch BTC-USD, ETH-USD and SPY with `yfinance` and plot rolling volatility → [Exercises](exercises.md) |

## Session Timeline

| Time | Block | What happens |
|------|-------|--------------|
| 0:00–0:25 | Concept Intro & Socratic Discussion | Opening question, then each key idea with one diagram or table |
| 0:25–0:55 | Anchor Case Teardown | Bitcoin (BTC) & Ethereum (ETH) |
| 0:55–1:05 | Break | Screens off |
| 1:05–1:45 | Guided Python & AI Lab | Fetch BTC-USD, ETH-USD and SPY with `yfinance` and plot rolling volatility |
| 1:45–2:00 | Teach-Back & Preview | Each student explains one idea in 3 minutes |

---

## 1 · Concept Intro (0:00–0:25)

Concept path for today:

```mermaid
flowchart LR
    C0["digital scarcity"]
    C1["blockchain"]
    C2["cryptographic hash"]
    C3["Proof of Work"]
    C4["Proof of Stake"]
    C5["smart contract"]
    C6["stablecoin"]
    C7["volatility"]
    C0 --> C1 --> C2 --> C3 --> C4 --> C5 --> C6 --> C7
```

### Key Formula

\[
\sigma_{\text{annual}} = \sigma_{\text{daily}} \times \sqrt{N} \qquad (N = 252 \text{ for stocks},\; 365 \text{ for crypto})
\]

### Digital scarcity

!!! todo "Write this concept"
    2–4 sentences explaining ==digital scarcity==, then a `mermaid` diagram or a compact table.

### Blockchain

!!! todo "Write this concept"
    2–4 sentences explaining ==blockchain==, then a `mermaid` diagram or a compact table.

### Cryptographic hash

!!! todo "Write this concept"
    2–4 sentences explaining ==cryptographic hash==, then a `mermaid` diagram or a compact table.

### Proof of Work

!!! todo "Write this concept"
    2–4 sentences explaining ==Proof of Work==, then a `mermaid` diagram or a compact table.

### Proof of Stake

!!! todo "Write this concept"
    2–4 sentences explaining ==Proof of Stake==, then a `mermaid` diagram or a compact table.

### Smart contract

!!! todo "Write this concept"
    2–4 sentences explaining ==smart contract==, then a `mermaid` diagram or a compact table.

### Stablecoin

!!! todo "Write this concept"
    2–4 sentences explaining ==stablecoin==, then a `mermaid` diagram or a compact table.

### Volatility

!!! todo "Write this concept"
    2–4 sentences explaining ==volatility==, then a `mermaid` diagram or a compact table.

### Socratic Questions

!!! todo "Add 3 questions"
    Questions that make students predict or argue *before* the explanation.

---

## 2 · Anchor Case Teardown (0:25–0:55)

**Case:** Bitcoin (BTC) & Ethereum (ETH)

!!! todo "Build the teardown"
    Use the four-question frame (customer → friction → who pays → moat) or a case-specific table. End with 2–3 discussion prompts, one tagged for each student.

---

## 3 · Break (0:55–1:05)

:material-coffee: Screens off. Ten minutes.

---

## 4 · Guided Python & AI Lab (1:05–1:45)

Fetch BTC-USD, ETH-USD and SPY with `yfinance` and plot rolling volatility. Full instructions are on the [Exercises](exercises.md) page.

---

## 5 · Teach-Back & Preview (1:45–2:00)

Each student picks one prompt and explains it in 3 minutes, without notes.

| # | Teach-back prompt |
|---|-------------------|
| 1 | "Explain how the Session 1 double-spend problem is solved without a bank in Bitcoin." |
| 2 | "Show the volatility chart and explain what it means that BTC's line sits far above SPY's." |

!!! question "Preview: Session 7 · Risk vs. Reward: How to Survive Bear Markets"
    TODO: one-sentence hook for next session.
