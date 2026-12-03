# Session 9 · Market Psychology & AI: Instructor Notes

Not published on the site. Sample answers for the [Session 9 lesson](../docs/sessions/09-market-psychology-ai/lesson.md). Lab 5 (on the Session 10 page) is in [labs.md](labs.md).

## Think About It

1. A company reports record profits and its stock falls 10% the same day. How is that possible?
2. Two companies both earned $50 billion in cash this year. Why might one of them be in much better shape than the other?
3. You ask an AI chatbot for Apple's revenue last year and it answers instantly. How would you know if it's right?

**Sample answers**

1. The price already assumed great results. If investors expected even more, or the forecast for next quarter is weaker, "record profits" is a disappointment. Stocks move on results compared with expectations.
2. What they do with the cash. If one spends $10B on equipment and the other $60B, the first has $40B of free cash flow and the second is $10B short. Spending can be a smart bet on the future, but the business has less cash to show for it today.
3. Check the source: Apple's 10-K on SEC EDGAR or Apple's investor-relations site. Make sure the AI used the right fiscal year (Apple's ends in September). If the AI can't name a source, treat the number as a guess.

## Watch & Discuss

Clips from [Howard Marks on My First Million](https://www.youtube.com/watch?v=Kp__G0eUyIc). These answers follow the chapter topics; check them against the clips before class. Background reading: Marks's memo [AI Hurtles Ahead](https://www.oaktreecapital.com/insights/memo/ai-hurtles-ahead).

**If good news is already expected, why can a stock fall on it?** (Second-level thinking, 8:26)

A stock price already reflects what investors expect. If everyone expected great results, that is "priced in", so results that are good but not as good as hoped are a letdown. Second-level thinking asks "is this better than what the price already assumes?" instead of "is this a good company?" NVIDIA in the case study is a live example.

**Is today's AI excitement hype, fundamentals, or both?** (AI hurtles ahead, 0:00)

A strong answer says both, and separates them. Fundamentals: some companies earn real, growing revenue and profit from AI today (Microsoft's cloud grew 43%). Hype: prices that assume every AI company will win. A technology can be real and still overpriced: the internet changed everything, yet the Nasdaq-100 fell about 83% after 2000 (Session 7).

## Case Study discussion

- NVIDIA beat expectations by about $7 billion and its stock still fell. What did investors already believe before the report?
- Alphabet's revenue grew 25%, yet it lost about an eighth of its value in a day. Was the market reacting to the quarter or to the future?
- Pick one of these companies. What two questions would you ask an AI to research it, and how would you check the answers?

**Sample answers**

- That NVIDIA would beat by a lot. Analysts' published estimates are only part of the picture; many investors expect NVIDIA to beat them, so a beat that matches those private hopes adds nothing new. There were also worries about how long AI spending can last.
- Mostly the future. The quarter was fine; what scared investors was $51B of equipment spending in three months, free cash flow below zero, and slower search ad growth. Investors were asking whether the AI spending will ever pay off.
- Good questions are specific: "What were Microsoft's capital expenditures for the last four quarters?" or "What does Alphabet's 10-K list as its top risks?" Check numbers in the 10-K or the earnings release, and confirm the quarter and year.

## Notes

- Next-day moves are close-to-close from the fintech-labs snapshot: MSFT +15.5% on Jul 30, 2026; GOOGL −12.6% on Oct 29; NVDA −2.9% on Nov 18. News reports sometimes quote intraday or after-hours moves (Microsoft "up as much as 17%", NVIDIA "up 4% after hours"), which is itself a lesson in checking the source.
- NVIDIA's stock then fell another 3.3% and 14.0% over the next two days and jumped 31.5% on Nov 23, on news unrelated to earnings. If students look at the chart, keep the case to the day after the report.
- Microsoft: fiscal Q4 2026 (ended Jun 30). Azure grew 43% vs. guidance of 39–40%; EPS $4.74 vs. about $4.24 expected; Azure passed $100B a year. Some analysts noted part of the EPS beat came from revaluing a private investment, a nice "read the fine print" point.
- Alphabet: Q3 2026 revenue $127.6B (+25%) vs. about $127.9B expected; EPS also missed; capex $51.4B vs. $24B a year earlier; free cash flow about −$9.1B. Google Cloud grew 103%.
- NVIDIA: fiscal Q3 2027 revenue about $115.8B vs. about $109B expected.
- The free cash flow table uses made-up round numbers.

## Sources

- Daily prices: fintech-labs `data/MSFT.csv`, `GOOGL.csv`, `NVDA.csv` (snapshot ending Nov 27, 2026).
- Microsoft: [The Motley Fool, Aug 4, 2026](https://www.fool.com/investing/2026/08/04/msft-stock-up-july-earnings-ai-cloud/); [Fortune, Jul 30, 2026](https://fortune.com/2026/07/30/microsoft-stock-biggest-one-day-gain-since-2008-480-billion-market-value-cloud-growth/); [Axios](https://axios.com/2026/07/29/microsoft-earnings-azure-2026).
- Alphabet: [Yahoo Finance](https://finance.yahoo.com/news/alphabet-q3-earnings-123119768.html); [Finviz](https://finviz.com/news/411373/why-are-alphabet-shares-falling-more-than-10-despite-growth-in-google-cloud); [AP via News4Jax, Oct 28, 2026](https://www.news4jax.com/business/2026/10/28/google-misses-revenue-expectations-alphabet-stock-sinks-in-early-after-hours-trading/).
- NVIDIA: [Shacknews](https://www.shacknews.com/article/151384/nvidia-nvda-q3-2027-earnings-results); [IBTimes](https://www.ibtimes.com/nvidia-record-revenue-130-billion-outlook-china-3809889). Confirm against [NVIDIA's investor relations](https://investor.nvidia.com/financial-info/financial-reports) before class.
