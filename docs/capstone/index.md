# Final Project

Pick one project and build it with any tools you like, AI included. The projects below are only ideas: change them or pitch your own.

## Start With a Question

A project starts with a question you can answer with data. Vague questions lead to vague apps; a specific question tells you exactly which chart to build.

| Too vague | Specific |
|-----------|----------|
| "Is crypto good?" | "Did $1,000 in Bitcoin since 2018 beat $1,000 in SPY, and how far did each fall?" |
| "Tell me about Netflix." | "How does Netflix make money, and how much of each dollar does it keep?" |
| "Saving is important." | "How much more do I have at 65 if I start saving $200 a month at 15 instead of 25?" |

## Pick a Project

| Project | The question it answers | Builds on |
|---------|-------------------------|-----------|
| **Portfolio Dashboard** | "If I'd put $1,000 into my picks, how would it have grown, and how bad were the drops?" | Sessions 2, 3, 7, 10 |
| **Company Teardown** | "How does this company make money, and is its price reasonable?" | Sessions 4, 5, 8 |
| **Start-Early Money App** | "How much does starting to invest at 15 instead of 25 change my future?" | Session 3 |
| **Crypto vs. Stocks** | "Is Bitcoin worth the ride compared with the stock market?" | Sessions 6, 7 |

## Project Ideas

=== "Portfolio Dashboard"

    | Could include | Go further |
    |-----------|---------------|
    | Pick 3–5 assets and a start date | A ==portfolio weight== slider that combines the picks into one line |
    | Line chart of $1,000 growing in each asset (==normalized return==) | ==Log scale== toggle |
    | Table of total return and ==maximum drawdown== per asset | ==CAGR== for each asset |
    | A 2–3 sentence takeaway | Mark a crash (2008, 2020, 2022) on the chart |

    Data: daily prices from Yahoo Finance, e.g. `SPY`, `NVDA`, `BTC-USD`

=== "Company Teardown"

    | Could include | Go further |
    |-----------|---------------|
    | One company you're curious about | Compare it side by side with a second company |
    | Business-model card: customer, friction removed, who pays, ==moat== | ==P/S ratio== from market cap and revenue |
    | Price chart and ==market capitalization== | Add SpaceX (`SPCX`) or Unitree (`688836.SS`) |
    | Revenue and ==gross margin== bar chart, plus a takeaway | Show how the price reacted to the last earnings report |

    Data: the company's annual report and its price history on Yahoo Finance

=== "Start-Early Money App"

    | Could include | Go further |
    |-----------|---------------|
    | Inputs for monthly savings, yearly return and years invested | Goal mode: "How much per month to reach $1 million?" |
    | Line chart of the balance for three starting ages (15, 25, 35) | Compare with a savings account rate |
    | Metric cards with each final amount | Show how much was saved vs. how much was ==compound growth== |
    | The result in today's dollars, after ==inflation== | Let the user type their own starting age |

    Data: none needed. It's all the compounding formula from Session 3.

=== "Crypto vs. Stocks"

    | Could include | Go further |
    |-----------|---------------|
    | Growth chart of $1,000 in `BTC-USD`, `ETH-USD` and `SPY` | A mix slider, e.g. 90% SPY + 10% BTC |
    | Rolling ==volatility== chart | Date picker to zoom in on a crash such as 2022 |
    | Table of total return and ==maximum drawdown== | Add gold or bonds (`TLT`) as a fourth line |
    | A verdict: is the extra return worth the extra risk? | A "worst month" for each asset |

    Data: daily prices from Yahoo Finance for `BTC-USD`, `ETH-USD` and `SPY`

## Your Project Repo

Your project lives in its own public repo in the course's GitHub organization, [Mindset-Fintech](https://github.com/Mindset-Fintech){ target="_blank" }, next to every other student's project. Accept the invite link from your instructor and the repo is created for you, with a README to fill in. Someone who only reads your README should come away knowing your question and your answer.

| Your README needs | Why |
|-------------------|-----|
| The question | It's the first thing a visitor reads |
| A live link | People click before they read code |
| A screenshot | Shows the result even if the link breaks |
| The answer, with a number | Shows the project did its job |

| You built | Get a live link from |
|-----------|----------------------|
| A Streamlit app | [Streamlit Community Cloud](https://share.streamlit.io){ target="_blank" }, free, deploys straight from your repo |
| A web page | GitHub Pages, in your repo's Settings → Pages |
| A notebook | An "Open in Colab" badge at the top of your README |

Use a GitHub username that isn't your full name, and keep personal details out of the repo. When you finish, fork the repo to your own profile so you keep a copy.
