# Session 9 · Market Psychology & AI-Powered Research

## Big Ideas

### The Company's Scorecard

Every three months, public companies publish an ==earnings report== with their revenue, profit and a forecast for the next quarter. The same day, executives answer analysts' questions on an ==earnings call==. Once a year they file a ==10-K==: a long, detailed annual report that also lists the company's biggest risks.

| Document | How often | What's in it |
|----------|-----------|--------------|
| Earnings report | Every 3 months | Revenue, profit, next quarter's forecast |
| Earnings call | Same day | Executives explain results, analysts ask questions |
| 10-K | Once a year | Full audited financials and risks, often 100+ pages |

### Beat or Miss?

Before each report, analysts publish ==expectations==: their guesses for revenue and profit. The stock moves on the gap between results and expectations, not on whether the results are good. Great results can sink a stock if investors hoped for even better.

| Results | Compared with expectations | Typical reaction |
|---------|----------------------------|------------------|
| Great | Even better than hoped | Rises |
| Great | Not as great as hoped | Falls |
| Bad | Less bad than feared | Rises |
| Bad | Worse than feared | Falls |

### Moods Move Markets

==Sentiment== is the overall mood of investors, from greedy to scared. When excitement runs ahead of the actual numbers, that's ==hype==, and prices can rise far above what the business earns. Moods swing back and forth much faster than businesses change.

```mermaid
flowchart LR
    O["Optimism"] --> H["Hype<br/>prices too high"]
    H --> D["Disappointment"]
    D --> F["Fear<br/>prices too low"]
    F --> O
```

### The Numbers Underneath

==Fundamentals== are the real business numbers: revenue, profit and cash. One of the most honest is ==free cash flow==, the cash left after the business pays for the equipment it needs. A company can report a big profit and still burn cash if it spends heavily on buildings, chips and data centers.

\[
\text{Free Cash Flow} = \text{Operating Cash Flow} - \text{Capital Expenditures}
\]

| | Company A | Company B |
|---|---:|---:|
| Cash from operations | $50B | $50B |
| Spent on equipment | $10B | $60B |
| Free cash flow | $40B | −$10B |

### Research With AI

AI can read a 200-page 10-K in seconds, summarize an earnings call or explain a confusing term. But it can also state wrong numbers confidently, a mistake called a ==hallucination==. Use AI to find and explain, then check every number against the original filing.

| Good jobs for AI | Always check yourself |
|------------------|-----------------------|
| Summarize a 10-K's risk section | Any number it quotes |
| Explain a term in plain English | Dates and quarter names |
| List questions to ask about a company | Whether its source is real and current |

### Think About It

1. A company reports record profits and its stock falls 10% the same day. How is that possible?
2. Two companies both earned $50 billion in cash this year. Why might one of them be in much better shape than the other?
3. You ask an AI chatbot for Apple's revenue last year and it answers instantly. How would you know if it's right?

### Watch & Discuss

Howard Marks says beating the market takes ==second-level thinking==: asking not just "is this good?" but "what does everyone else already believe, and are they wrong?" Watch the clips, then answer the questions.

| Clip | Ask yourself |
|------|--------------|
| [:simple-youtube: Second-level thinking](https://www.youtube.com/watch?v=Kp__G0eUyIc&t=506s){ target="_blank" } (8:26 to 10:21) | If good news is already expected, why can a stock fall on it? |
| [:simple-youtube: AI hurtles ahead](https://www.youtube.com/watch?v=Kp__G0eUyIc){ target="_blank" } (0:00 to 8:26) | Is today's AI excitement ==hype==, ==fundamentals==, or both? |

---

## Case Study

Three giants reported in 2026. All three grew fast, yet the stocks went in very different directions.

| Company | Report | The news | Stock next day |
|---------|--------|----------|---------------:|
| Microsoft | Jul 2026 | Cloud sales grew 43%, beating its own 39–40% forecast | +15.5% |
| Alphabet | Oct 2026 | Revenue grew 25% but came in just under expectations; spent $51B on AI equipment in one quarter | −12.6% |
| NVIDIA | Nov 2026 | Revenue of $116B, about $7B above expectations | −2.9% |

*Daily closing prices from the fintech-labs snapshot. Earnings figures from news reports.*

Microsoft's stock had fallen 19% that year before its report, so expectations were low and the beat was a big surprise. Alphabet's AI spending pushed its free cash flow below zero for the quarter. NVIDIA beat by billions, but investors had expected a big beat, so it was already in the price.

```mermaid
flowchart LR
    E["Expectations<br/>before"] --> R["Results<br/>announced"]
    R --> G["Gap between<br/>the two"]
    G --> P["Price moves"]
```

### Discussion

- NVIDIA beat expectations by about $7 billion and its stock still fell. What did investors already believe before the report?
- Alphabet's revenue grew 25%, yet it lost about an eighth of its value in a day. Was the market reacting to the quarter or to the future?
- Pick one of these companies. What two questions would you ask an AI to research it, and how would you check the answers?
