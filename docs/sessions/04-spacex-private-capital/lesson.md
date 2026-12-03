# Session 4 · Unicorns & Private Capital: SpaceX

## Big Ideas

### Funding a Rocket Before It Flies

A young company with no profits can't get a bank loan, so it sells slices of ownership instead. ==Venture capital== investors buy those slices, knowing most startups fail but a few return 100 times the money. Each sale is a ==funding round==: the first is usually the ==seed round==, then Series A, B, C and so on.

```mermaid
flowchart LR
    S["Seed<br/>friends & angels"] --> A["Series A<br/>first VC"]
    A --> B["Series B, C…<br/>bigger VCs"]
    B --> T["Tender offers<br/>insiders sell"]
    T --> I["IPO<br/>anyone can buy"]
```

### What Is a Startup Worth?

With no share price on an exchange, the company and its investors agree on a value in each round. The ==pre-money valuation== is what the company is worth just before the new money arrives; the ==post-money valuation== adds that money in. The investor's ownership is their money divided by the post-money value.

\[
\text{Post-money} = \text{Pre-money} + \text{New Money} \qquad \text{Investor owns} = \frac{\text{New Money}}{\text{Post-money}}
\]

| | Amount |
|---|---:|
| Pre-money valuation | $8M |
| New money invested | $2M |
| Post-money valuation | $10M |
| Investor owns | 20% |

### Smaller Slice, Bigger Pie

Every round creates new shares, so the founder's percentage shrinks. This is ==share dilution==. It's a good deal when each round happens at a higher value: the founder owns less of the company, but that smaller slice is worth more.

| After round | Company value | Founder owns | Founder's slice worth |
|-------------|--------------:|-------------:|----------------------:|
| Start | $1M | 100% | $1M |
| Seed (sells 20%) | $10M | 80% | $8M |
| Series A (sells 20%) | $50M | 64% | $32M |
| Series B (sells 20%) | $250M | 51% | $128M |

### Cashing Out While Private

Employees are often paid partly in shares, but private shares can't be sold on an exchange. In a ==secondary tender offer==, new investors buy existing shares from employees and early investors at a set price. No new shares are created, so nobody is diluted, and the money goes to the sellers, not the company.

| | Funding round | Tender offer |
|---|---|---|
| **Who sells** | The company (new shares) | Employees & early investors (old shares) |
| **Money goes to** | The company | The sellers |
| **Dilution?** | Yes | No |
| **Sets a new price?** | Yes | Yes |

### Going Public

An ==IPO== (initial public offering) is the first time a company sells shares to the public on a stock exchange. First it files an ==S-1 filing== with the SEC: a public document that shows its revenue, losses and risks, often for the first time. After the IPO, anyone with a brokerage app can buy a share.

```mermaid
flowchart LR
    P["Private<br/>insiders only"] --> F["Files S-1<br/>financials go public"]
    F --> R["IPO price set<br/>shares sold"]
    R --> T["Trades on Nasdaq<br/>anyone can buy"]
```

### Think About It

1. A startup has no profit yet and needs $10M to build its first rocket. Why won't a bank lend it the money? Who would?
2. You started a company and owned 100% of it. After three funding rounds you own 51%. Are you richer or poorer?
3. SpaceX stayed private for 24 years. Why would a company avoid the stock market for so long?

---

## Case Study

SpaceX was founded in 2002 and stayed private until 2026. Instead of an IPO, it held tender offers about twice a year, letting employees sell shares. Each one set a new price for the whole company.

| Date | Event | Valuation |
|------|-------|----------:|
| Jan 2023 | Funding round ($750M raised) | $137B |
| Dec 2023 | Tender offer at $97/share | $180B |
| Jun 2024 | Tender offer at $112/share | $210B |
| Dec 2024 | Tender offer at $185/share | $350B |
| Jul 2025 | Tender offer at $212/share | $400B |
| Dec 2025 | Tender offer at $421/share | $800B |
| Feb 2026 | Merges with xAI (Grok, X) | $1.25T |
| Jun 2026 | Nasdaq IPO at $135/share (SPCX) | $1.77T |

*From press reports and the S-1. Share prices before Jun 2026 are before a 5-for-1 split, so $421 then is about $84 in today's shares.*

```mermaid
flowchart LR
    A["2023<br/>$137B"] --> B["2024<br/>$350B"]
    B --> C["2025<br/>$800B"]
    C --> D["2026 IPO<br/>$1.77T"]
```

The S-1 showed SpaceX's numbers to the public for the first time. Starlink, its satellite internet business, earns most of the money. The rockets and the AI business both lost money in 2025.

| Business | What it sells | 2025 revenue | 2025 profit (loss) |
|----------|---------------|-------------:|-------------------:|
| Starlink | Internet from satellites | $11.4B | $4.4B |
| Space | Rocket launches, Dragon, Starship | $4.1B | ($0.7B) |
| AI (xAI) | Grok chatbot, X | $3.2B | ($6.4B) |
| **Total** | | **$18.7B** | **($2.6B)** |

*Profit (loss) from operations. Source: SpaceX S-1 filed with the SEC, 2026.*

### Discussion

- SpaceX employees could sell shares in tender offers twice a year. How did that let SpaceX wait so long to go public?
- Starlink made $4.4B while xAI lost $6.4B. As a shareholder, would you rather own Starlink on its own or the whole combined company?
- At the IPO, investors valued SpaceX at about 95 times its 2025 revenue, even though it lost money. What are they betting on?
