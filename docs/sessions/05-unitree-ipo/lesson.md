# Session 5 · Hardware Economics & IPO Mania: Unitree

## Big Ideas

### Making Money From Machines

Selling robots is not like selling an app: every unit needs motors, chips and assembly before it ships. ==Hardware margin== is the share of each sale left after paying to build the product. A higher margin means each robot pays for more research, salaries and profit.

\[
\text{Hardware Margin} = \frac{\text{Price} - \text{Cost to Build}}{\text{Price}}
\]

| | One robot |
|---|---:|
| Price | $10,000 |
| Parts & assembly | $4,000 |
| Left over | $6,000 |
| Hardware margin | 60% |

### Setting the IPO Price

In ==IPO pricing==, the company and its banks pick the price at which new shares are first sold, after asking big investors what they would pay. Usually only a small slice of the company is sold. The shares the public can actually trade are the ==public float==; founders and early investors are usually locked up and can't sell for months.

```mermaid
flowchart LR
    C["Whole company<br/>100%"] --> F["Sold in the IPO<br/>10%"]
    C --> L["Locked up<br/>90%"]
    F --> T["Public float<br/>trades on day one"]
```

### Too Many Buyers

When far more people want IPO shares than there are shares to sell, the IPO is in ==oversubscription==. The lucky few who get shares at the IPO price can sell to everyone who missed out. If that demand is strong, the price jumps on the first day: an ==IPO pop==.

```mermaid
flowchart LR
    S["Few shares<br/>small float"] --> D["Huge demand<br/>millions apply"]
    D --> P["IPO pop<br/>price jumps"]
```

### Finding the Real Price

The IPO price is a guess. Once trading starts, ==price discovery== begins: millions of buyers and sellers push the price up and down until it settles near what most people think the company is worth. The first days are usually the wildest.

| Stage | Who sets the price |
|-------|--------------------|
| IPO price | The company and its banks |
| First trade | The few holders and a crowd of buyers |
| Weeks later | Many traders, as news and results arrive |

### What Are You Paying For?

Two quick checks compare a company's price with its business. The ==P/E ratio== is how many years of today's profit you are paying for. The ==P/S ratio== is what you pay for each dollar of yearly sales, useful when profits are small or negative.

\[
P/E = \frac{\text{Market Cap}}{\text{Net Income}} \qquad P/S = \frac{\text{Market Cap}}{\text{Revenue}}
\]

| Lemonade stand | |
|----------------|---:|
| Market cap | $1,000 |
| Yearly sales | $500 |
| Yearly profit | $50 |
| P/S | 2× |
| P/E | 20× (20 years of profit) |

### Think About It

1. A company sells only 10% of its shares in an IPO, and ten million people apply to buy them. What happens to the price on day one?
2. You won shares in an IPO lottery and they rose 460% on day one. Do you sell, or hold?
3. Company A's market cap is 200 times its yearly profit; Company B's is 20 times. Which is cheaper? What could make A worth the higher price?

---

## Case Study

Unitree, from Hangzhou, China, builds robot dogs and humanoid robots. In 2025 humanoids became more than half of its sales. It listed on Shanghai's STAR Market, a board for tech companies, on August 19, 2026.

| Year | Revenue | Net profit | Hardware margin |
|-----:|--------:|-----------:|----------------:|
| 2023 | | Loss (¥11M) | about 44% |
| 2024 | ¥393M | ¥95M | about 57% |
| 2025 | ¥1.71B | ¥288M | about 60% |

*From Unitree's IPO prospectus, as reported. ¥ = Chinese yuan; ¥1B is about $145M.*

| Unitree IPO | |
|-------------|---:|
| Offer price | ¥150.80 |
| Shares sold | 10% of the company |
| Money raised | ¥6.1B (about $0.9B) |
| Value at offer price | ¥61B (about $9B) |
| Online lottery win rate | 0.018% (about 1 in 5,500) |
| Day 1 open | ¥1,100 (+629%) |
| Day 1 close | ¥845 (+460%) |
| Within 4 trading days | down to ¥603 |

```mermaid
flowchart LR
    O["Offer<br/>¥151"] --> A["Day 1 open<br/>¥1,100"]
    A --> C["Day 1 close<br/>¥845"]
    C --> D["4 days later<br/>¥603"]
```

| Price paid | P/S (2025 sales) | P/E (2025 profit) |
|------------|-----------------:|------------------:|
| Offer, ¥151 | about 36× | about 220× |
| Day 1 close, ¥845 | about 200× | about 1,200× |

### Discussion

- Only about 1 in 5,500 lottery applications won shares. Who made the most money from the pop, and who bought at the top?
- At the day-one close, buyers paid about 1,200 years of Unitree's 2025 profit. What would Unitree need to do to deserve that price?
- SpaceX rose 19% on its first day; Unitree rose 460%. Why might a small Chinese robot IPO pop so much more than the world's biggest IPO?
