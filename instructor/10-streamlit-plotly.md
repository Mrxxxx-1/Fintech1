# Session 10 · Streamlit & Plotly: Instructor Notes

Not published on the site. Sample answers for the [Session 10 lesson](../docs/sessions/10-streamlit-plotly/lesson.md). The Lab 5 reference app and the Go deeper answer are in [labs.md](labs.md).

## Think About It

1. Streamlit reruns your whole script every time someone moves a slider. What could go wrong if the script downloads ten years of data at the top?
2. A candle has a long bottom wick and a small green body. What happened that day?
3. Why would a charting app be more useful to an investor than a table of prices?

**Sample answers**

1. Every click triggers a fresh download: the app feels slow, and the data source (Yahoo) may start blocking you for too many requests. Fix: wrap the download in a function with `@st.cache_data` so it runs once per ticker and date range.
2. Sellers pushed the price far down during the day, then buyers pushed it back up, and it closed a little above where it opened. Traders read that as buyers winning the day.
3. A chart shows the shape at a glance: trends, crashes, how volatile it is. Spotting a 50% drawdown in 2,500 rows of numbers is almost impossible; on a chart it jumps out. Widgets let you explore instead of re-running code.

## Case Study discussion

- Streamlit's investors put in about $62M and the company sold for about $800M. Using Session 4's ideas, what did those investors earn?
- Streamlit is free. How does that connect to Session 8's ideas about lock-in and attach rate?
- If you built a finance app for your friends, which one chart would you put on the first screen, and why?

**Sample answers**

- As a group, roughly 13 times their money ($800M ÷ $62M), before fees and before the founders' and employees' shares are counted. The real split depends on what share each investor owned at what valuation; early (seed) investors earned far more than later ones because they bought at lower prices.
- Streamlit is like a free accessory that makes Snowflake's main product stickier: once a company's dashboards are Streamlit apps on Snowflake data, moving to a rival means rebuilding them. Free tools that attach to a paid product are a classic lock-in strategy.
- Any answer with a reason. Common good ones: a growth chart of $1,000 invested (shows compounding, Session 3); a drawdown chart (shows risk, Session 7); a candlestick chart for traders.

## Notes

- The OHLCV example is Apple's row for Nov 27, 2026 from the fintech-labs snapshot (a half trading day, so volume is low).
- Lab 5 starts from a plain-English plan, then AI-generated code. Spend the first minutes checking plans: vague plans make bad code. See [labs.md](labs.md) for the reference app and common AI mistakes.
- The $62M was raised in several rounds from 2019 to 2021; reports differ on the round count. The acquisition closed in 2022; Snowflake's later filing valued the deal at about $651M at closing because part was paid in Snowflake stock, which had fallen. "About $800M" is the announced price.

## Sources

- [TechCrunch, Mar 2, 2022](https://techcrunch.com/2022/03/02/snowflake-acquires-streamlit-for-800m-to-help-customers-build-data-based-apps/): $800M acquisition.
- [HPCwire, Mar 4, 2022](https://www.hpcwire.com/bigdatawire/2022/03/04/snowflake-nabs-streamlit-for-data-science-apps/): $62M raised.
- Snowflake [Form 10-K, FY2022](https://www.sec.gov/Archives/edgar/data/1640147/000164014722000023/snow-20220131.htm) and [Form 10-Q](https://www.sec.gov/Archives/edgar/data/1640147/000164014722000044/snow-20220430.htm): about $800M announced, $650.8M fair value at closing.
