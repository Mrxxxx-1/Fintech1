# Session 6 · Digital Assets: Decentralized Money

## Big Ideas

### Digital Money That Can't Be Copied

Anything digital can usually be copied for free, so how can a digital coin be worth anything? ==Digital scarcity== means a digital item has a fixed, limited supply that nobody can copy. Bitcoin's code allows only 21 million coins, ever, and no government or company can print more.

| | Who controls the supply? | Maximum supply |
|---|---|---|
| U.S. dollars | The Federal Reserve | No limit |
| Gold | Nature (and miners) | Whatever is in the ground |
| Bitcoin | Its code | 21 million coins |

### A Ledger Nobody Owns

A ==blockchain== is a shared ledger copied across thousands of computers, so no single bank or company owns it. Transactions are grouped into blocks, and each block stores a ==cryptographic hash== of the block before it: a digital fingerprint that changes completely if even one digit changes. Editing an old block would break every fingerprint after it, so cheating is easy to spot.

```mermaid
flowchart LR
    B1["Block 1<br/>prev: 0000"] --> B2["Block 2<br/>prev: a7f3"]
    B2 --> B3["Block 3<br/>prev: 91c0"]
    B3 --> B4["Block 4<br/>prev: 5e2d"]
```

### Who Adds the Next Block?

Thousands of computers must agree on the next block without trusting each other. With ==Proof of Work==, computers race to solve a hard puzzle, and the winner adds the block and earns new coins. With ==Proof of Stake==, people lock up their own coins as a deposit and lose some if they cheat.

| | Proof of Work | Proof of Stake |
|---|---|---|
| **Used by** | Bitcoin | Ethereum (since 2022) |
| **You put up** | Computing power & electricity | Your own coins |
| **Cheating costs you** | Wasted electricity | Your locked coins |
| **Energy use** | Very high | About 99.9% less |

### Money With Code Attached

Ethereum lets anyone run programs on its blockchain. A ==smart contract== is code that moves money automatically when its conditions are met, with no company in the middle. One popular use is the ==stablecoin==: a token like USDC, backed by dollars and U.S. government bonds held in reserve, that stays worth $1 while moving on a blockchain.

```mermaid
flowchart LR
    A["You send<br/>100 USDC"] --> S["Smart contract<br/>checks the rules"]
    S --> B["Friend gets<br/>100 USDC"]
```

### Wild Swings

==Volatility== measures how wildly a price swings, as the standard deviation of its returns. To turn daily swings into a yearly number, multiply by the square root of the trading days in a year: crypto trades every day, stocks only on weekdays.

\[
\sigma_{\text{annual}} = \sigma_{\text{daily}} \times \sqrt{N} \qquad (N = 252 \text{ for stocks},\; 365 \text{ for crypto})
\]

| | Typical daily swing | Yearly volatility |
|---|---:|---:|
| S&P 500 (SPY) | 1.2% | 1.2% × √252 ≈ 19% |
| Bitcoin | 3.3% | 3.3% × √365 ≈ 63% |

*Daily returns, 2018 to Nov 2026.*

### Think About It

1. You can copy a photo a million times for free. How could a digital coin be scarce?
2. In Session 1, banks stopped double-spending. If no bank runs Bitcoin, who stops you from spending the same coin twice?
3. If you send Bitcoin to the wrong address by mistake, who can you call to get it back?

---

## Case Study

Bitcoin and Ethereum are the two biggest cryptocurrencies, but they were built for different jobs.

| | Bitcoin (BTC) | Ethereum (ETH) |
|---|---|---|
| **Launched** | 2009 | 2015 |
| **Created by** | "Satoshi Nakamoto" (identity unknown) | Vitalik Buterin and co-founders |
| **Main job** | Digital gold: hold value | A computer for apps, smart contracts & stablecoins |
| **Supply** | Capped at 21 million | No fixed cap |
| **Secured by** | Proof of Work | Proof of Stake |
| **Price, Nov 27, 2026** | about $59,800 | about $1,660 |

Both have crashed hard, again and again, and so far recovered each time. Bitcoin's biggest falls:

| Peak | Price | Low | Price | Drop |
|------|------:|-----|------:|-----:|
| Dec 2017 | $19,500 | Dec 2018 | $3,200 | −83% |
| Nov 2021 | $67,600 | Nov 2022 | $15,800 | −77% |
| Oct 2025 | $124,800 | Jun 2026 | $58,600 | −53% |

*Daily closing prices. Data: fintech-labs snapshot, Nov 27, 2026.*

```mermaid
flowchart LR
    A["2017 peak<br/>$19,500"] --> B["2018 low<br/>$3,200"]
    B --> C["2021 peak<br/>$67,600"]
    C --> D["2022 low<br/>$15,800"]
    D --> E["2025 peak<br/>$124,800"]
```

### Discussion

- Bitcoin has fallen more than 75% twice and recovered both times. Does that make it safe to hold through the next crash?
- A stablecoin is always worth about $1 and barely moves. Why would anyone hold one instead of dollars in a bank?
- Is Bitcoin a currency, an investment, or a gamble? What would change your mind?
