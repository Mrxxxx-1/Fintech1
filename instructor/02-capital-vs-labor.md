# Session 2 · Capital vs. Labor: Instructor Notes

Not published on the site. Sample answers for the [Session 2 lesson](../docs/sessions/02-capital-vs-labor/lesson.md) questions, and the reference solution for the [exercises](../docs/sessions/02-capital-vs-labor/exercises.md).

## Think About It

1. A barista and the coffee shop's owner both work 40 hours this week. Who can earn money next week without working, and why?
2. One share of Company A costs $1,000 and one share of Company B costs $100. Is Company A bigger?
3. Would you rather own $1,000 of one company or $1,000 spread across 500 companies? What do you gain, and what do you give up?

**Sample answers**

1. The owner. The shop keeps selling coffee while the owner is away, and the profits belong to the owner. The barista is only paid for hours worked. That is the difference between wage labor and equity.
2. Not necessarily. Size is market cap, price × shares. If A has 1 million shares and B has 100 million, A is worth $1 billion and B $10 billion. Real example: Eli Lilly's share costs about 9× NVIDIA's, yet NVIDIA is worth about 3× more.
3. Spread across 500 gives diversification: one company failing barely hurts you. You give up the chance of a huge win from one stock (NVIDIA-style), but you also avoid the much more common outcome of picking a loser.

## Case Study discussion

- NVIDIA turned $1,000 into more than $300,000. Why not put all your money into one stock? (How did we pick NVIDIA for this table?)
- Would you have kept holding NVIDIA through a 66% drop? What would you have felt?
- Buffett is a professional stock picker. Why does he tell most people to buy an index fund instead?

**Sample answers**

- We picked NVIDIA *because* we already know it won. In 2015 nobody knew which stock would be the winner, and many popular stocks of that time did badly. This is hindsight bias (survivorship bias).
- Most people would not. A −66% drop means $10,000 shows as $3,400, and the news is all bad. People who sell then lock in the loss and miss the recovery. That is exactly what Session 7 is about.
- Most professionals fail to beat the index after fees, and his 10-year bet showed it: the index fund gained about 126%, while the five hedge-fund portfolios gained between about 3% and 88%. An index fund is cheap, diversified, and needs no skill. In his 2013 letter he told the trustee for his wife's inheritance to put 90% in a low-cost S&P 500 index fund and 10% in short-term government bonds.

## Sources

- Case table: fintech-labs data snapshot (Yahoo Finance via yfinance, dividends reinvested), 2015-01-02 to 2026-11-27. SPY $4,303, AAPL $14,844, NVDA $312,285; worst drawdowns −33.7% (2020-03-23), −38.5% (2019-01-03), −66.3% (2022-10-14).
- Market caps: `data/companies.csv`, as of 2026-11-27.
- The bet: [Fortune, Feb 2017](https://fortune.com/2017/02/25/warren-buffett-scorches-the-hedge-funds/); [CNBC, Feb 2018](https://www.cnbc.com/2018/02/24/warren-buffett-on-how-he-turned-a-300000-bet-into-2-million-for-charity-in-10-years.html). Sources differ slightly on the hedge-fund range (2.4–2.8% to 87.7%).
- 90/10 instructions: [CFA Institute, 2014](https://blogs.cfainstitute.org/investor/2014/03/04/warren-buffetts-90-10-rule-of-thumb-for-retirement-investing).

## Lab

The notebook is complete code: students run each cell, change the commented-out line, and predict the result. Expected (Nov 27, 2026 snapshot): Apple is #1 at about $5.21 trillion with 20.2% of the top-10 total; Spotify climbs the most by price (#23 by market cap, #5 by price); with $1,000, about $202 goes to Apple.

**Closing question (sample answer):** Less than "500 companies" sounds. The fund weights by market cap, so the biggest companies move it the most; in our top 10, Apple alone is about a fifth. It is still far safer than one stock, but heavily tied to a few big tech companies.
