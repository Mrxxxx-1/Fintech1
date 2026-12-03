# Session 10 · Visualizing Finance: Streamlit & Plotly

## Big Ideas

### From Script to Web App

A ==web app== is a program you use in a browser, with no install. ==Streamlit== is a Python library that turns an ordinary script into one: you write Python, and it draws the page. Every time someone clicks or types, Streamlit runs the whole script again from the top with the new input.

```mermaid
flowchart LR
    S["app.py<br/>your Python"] --> R["streamlit run"]
    R --> B["Web page<br/>in the browser"]
    B --> C["User clicks"]
    C --> S
```

### Controls on the Page

A ==widget== is an interactive control such as a text box, slider or dropdown. In Streamlit, each widget is one line of code that returns whatever the user picked, so you can use it like any other variable.

| Widget | One line of code | Returns |
|--------|------------------|---------|
| Text box | `st.text_input("Ticker", "AAPL")` | `"AAPL"` |
| Date picker | `st.date_input("Start")` | A date |
| Slider | `st.slider("Years", 1, 20)` | A number |
| Dropdown | `st.selectbox("Asset", ["SPY", "BTC-USD"])` | The chosen item |

### Five Numbers a Day

Price data usually comes as ==OHLCV==: each day's opening price, highest, lowest, closing price, and volume (how many shares traded). Those five numbers tell the story of one trading day.

| Apple, Nov 27, 2026 | |
|---------------------|---:|
| Open | $358.44 |
| High | $359.50 |
| Low | $355.64 |
| Close | $358.54 |
| Volume | 22.7 million shares |

### Reading a Candle

A ==candlestick chart== draws each day as one candle. The thick body runs from open to close, and the thin wicks reach up to the high and down to the low. Green means the price closed higher than it opened; red means it closed lower.

| Part of the candle | Shows |
|--------------------|-------|
| Body | Open to close |
| Top wick | Highest price of the day |
| Bottom wick | Lowest price of the day |
| Green / red | Closed up / closed down |

### Fast and Focused

A ==date range filter== lets the user pick which dates to show, so the chart can zoom from ten years to one month. Because Streamlit reruns the script on every click, re-downloading the data each time would be slow. ==Caching== saves the result the first time and reuses it whenever the same ticker and dates come up again.

```mermaid
flowchart LR
    C["User picks<br/>AAPL, 2025"] --> Q{"Seen this<br/>before?"}
    Q -->|No| D["Download<br/>& save"]
    Q -->|Yes| K["Use the<br/>saved copy"]
```

### Think About It

1. Streamlit reruns your whole script every time someone moves a slider. What could go wrong if the script downloads ten years of data at the top?
2. A candle has a long bottom wick and a small green body. What happened that day?
3. Why would a charting app be more useful to an investor than a table of prices?

---

## Case Study

Streamlit started in 2018 when three engineers wanted an easy way to turn data scripts into apps without learning web development. They made it free and open-source, and data scientists adopted it quickly.

| Year | Event |
|-----:|-------|
| 2019 | Streamlit launches as a free, open-source library |
| 2019–2021 | Raises about $62M from venture capital investors |
| 2022 | Snowflake, a cloud data company, buys it for about $800M |
| Today | Still free to use; it's what you'll use in the lab |

*From TechCrunch and Snowflake's filings with the SEC.*

Why pay $800M for a tool anyone can use for free? Snowflake sells data storage and computing to businesses. Every Streamlit app built on Snowflake data keeps that company using, and paying for, Snowflake.

```mermaid
flowchart LR
    F["Free tool<br/>Streamlit"] --> U["Data apps<br/>built on it"]
    U --> S["Apps run on<br/>Snowflake data"]
    S --> P["Companies pay<br/>Snowflake"]
```

### Discussion

- Streamlit's investors put in about $62M and the company sold for about $800M. Using Session 4's ideas, what did those investors earn?
- Streamlit is free. How does that connect to Session 8's ideas about lock-in and attach rate?
- If you built a finance app for your friends, which one chart would you put on the first screen, and why?
