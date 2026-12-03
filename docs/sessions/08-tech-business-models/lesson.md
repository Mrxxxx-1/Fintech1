# Session 8 · How Tech Giants Make Money

## Big Ideas

### Renting Instead of Buying

Software used to be sold once, in a box. With ==SaaS== (software as a service), you rent it by the month or year instead, and the company keeps updating it. That turns one sale into ==recurring revenue==: money that arrives again and again, which makes the business easier to predict and more valuable.

| | Sold once | Subscription |
|---|---:|---:|
| Price | $150 | $10 a month |
| Revenue after 1 year | $150 | $120 |
| Revenue after 5 years | $150 | $600 |

### What Is a Customer Worth?

==Customer lifetime value== is the total profit one customer brings in before they leave. It tells a company how much it can afford to spend to win a new customer. Keeping customers longer raises it as much as raising prices.

\[
\text{Lifetime Value} = \text{Profit per Month} \times \text{Months They Stay}
\]

| Streaming customer | |
|--------------------|---:|
| Pays | $15 a month |
| Profit after costs | $6 a month |
| Stays | 4 years (48 months) |
| Lifetime value | $288 |

### When the Product Is Free

Google Search and YouTube cost you nothing because you aren't the customer. In ==digital advertising==, companies pay to put ads in front of the right people, and the more a platform knows about your interests, the more each ad is worth.

```mermaid
flowchart LR
    U["You<br/>search for free"] --> D["Google learns<br/>what you want"]
    D --> A["Advertisers bid<br/>for your attention"]
    A --> G["Google gets paid<br/>per click"]
```

### Hard to Leave

==Ecosystem lock-in== means a company's products work best together, so switching to a rival means losing more than one device. The ==attach rate== measures how many extra products customers buy with the main one. Every AirPods, Watch or iCloud plan attached to an iPhone makes the next iPhone purchase more likely.

```mermaid
flowchart TB
    P["iPhone"] --> A["AirPods"]
    P --> W["Apple Watch"]
    P --> C["iCloud"]
    P --> S["App Store"]
```

### Why Software Prints Money

==Gross margin== is the share of revenue left after paying the direct cost of what you sold. The key is ==marginal cost==, the cost of serving one more customer. Each new iPhone needs real parts and a factory, while one more Netflix subscriber costs almost nothing.

\[
\text{Gross Margin} = \frac{\text{Revenue} - \text{Cost of Revenue}}{\text{Revenue}}
\]

| Apple, fiscal 2026 | Revenue | Gross margin |
|--------------------|--------:|-------------:|
| Products (iPhone, Mac, …) | $355B | 39% |
| Services (App Store, iCloud, …) | $123B | 76% |

*Source: Apple 10-K, fiscal year ended Sep 2026.*

### Think About It

1. Would you rather own a company that sells a $150 app once, or one that charges $10 a month? What could go wrong with each?
2. Google Search is free. Who are Google's real customers, and what are they buying?
3. Why is it hard for someone with an iPhone, AirPods and an Apple Watch to switch to an Android phone?

---

## Case Study

Four of the world's biggest companies, four different ways of making money.

| Company | Main way money comes in | Yearly revenue | Gross margin |
|---------|-------------------------|---------------:|-------------:|
| Microsoft | Subscriptions & cloud (Office, Azure) | $332B | 68% |
| Alphabet (Google) | Ads on Search & YouTube | $403B | 60% |
| Apple | iPhones and other devices, plus services | $479B | 49% |
| Netflix | Streaming subscriptions | $45B | 48% |

*Latest fiscal year in the fintech-labs snapshot (Microsoft to Jun 2026, Apple to Sep 2026, Alphabet and Netflix to Dec 2025).*

Netflix is the surprise: a subscription business with a margin close to Apple's. The extra subscriber is cheap to serve, but the shows aren't: Netflix spends billions a year making and licensing content, and that cost counts against revenue.

```mermaid
flowchart LR
    S["Subscribers pay<br/>monthly fee"] --> N["Netflix"]
    N --> C["Pays for shows<br/>& movies"]
    C --> B["Better catalog"]
    B --> S
```

### Discussion

- Microsoft keeps about 68 cents of every dollar after direct costs; Apple keeps about 49. Why the difference, and why does Apple keep pushing its services?
- Netflix's costs are mostly shows, not servers. Is that a strength or a weakness compared with Microsoft?
- Which of these four businesses would be hardest for a new company to compete with? What is its ==moat==?
