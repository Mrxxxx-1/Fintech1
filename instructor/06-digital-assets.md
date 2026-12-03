# Session 6 · Digital Assets: Instructor Notes

Not published on the site. Sample answers for the [Session 6 lesson](../docs/sessions/06-digital-assets/lesson.md) questions. Lab 3 and the Go deeper answer are in [labs.md](labs.md).

## Think About It

1. You can copy a photo a million times for free. How could a digital coin be scarce?
2. In Session 1, banks stopped double-spending. If no bank runs Bitcoin, who stops you from spending the same coin twice?
3. If you send Bitcoin to the wrong address by mistake, who can you call to get it back?

**Sample answers**

1. The coin isn't a file you hold; it's an entry in a shared ledger. You can copy your wallet file, but the ledger still says the coin belongs to one address, and the code caps the total at 21 million.
2. Everyone does. Thousands of computers keep a copy of the ledger and check every transaction against it; a second spend of the same coin is rejected because the ledger already shows it was spent. Proof of Work makes rewriting history too expensive to try.
3. Nobody. There's no bank or help desk, and confirmed transactions can't be reversed. That is the price of having no middleman: no one can block you, but no one can rescue you either.

## Case Study discussion

- Bitcoin has fallen more than 75% twice and recovered both times. Does that make it safe to hold through the next crash?
- A stablecoin is always worth about $1 and barely moves. Why would anyone hold one instead of dollars in a bank?
- Is Bitcoin a currency, an investment, or a gamble? What would change your mind?

**Sample answers**

- No. Past recoveries don't guarantee the next one, and many other coins that crashed 80% never came back. It also matters whether you could hold on: a −77% drop turns $10,000 into $2,300. Ties into Session 7 (drawdowns and panic selling).
- To use dollars on a blockchain: send money worldwide in minutes at any hour, use it in smart contracts, or hold dollars where banking is hard. The risk is trusting the issuer's reserves; a stablecoin is only as good as what backs it (TerraUSD, which had no real reserves, collapsed in 2022).
- Any answer with a reason. Few people buy coffee with it, so it works poorly as a currency today; it behaves more like a very risky investment. A good answer names evidence that would shift it, e.g., stable prices and wide use for payments.

## Notes

- The volatility table uses the standard deviation of all daily returns from 2018 to Nov 27, 2026 in the fintech-labs snapshot (BTC 3.30%/day → 63%, SPY 1.20%/day → 19%). Lab 3 averages a 30-day rolling volatility instead, so it shows lower numbers (BTC about 0.58, SPY 0.16). Mention it if a student compares.
- The crash table comes from the same snapshot (daily closes): Dec 16, 2017 $19,497 → Dec 15, 2018 $3,237; Nov 8, 2021 $67,567 → Nov 21, 2022 $15,787; Oct 6, 2025 $124,753 → Jun 30, 2026 $58,559. Ethereum fell even harder: −94% (2018), −79% (2022), −68% (2025–26).
- Ethereum moved to Proof of Stake in "The Merge" on Sep 15, 2022; ethereum.org estimates energy use fell about 99.95%.
- Prices change daily; check BTC and ETH before class and update the case table if they've moved a lot.

## Sources

- Price and crash data: `data/BTC-USD.csv`, `data/ETH-USD.csv`, `data/SPY.csv` in the fintech-labs repo (snapshot ends Nov 27, 2026).
- 21 million cap and the original design: [Bitcoin white paper](https://bitcoin.org/bitcoin.pdf) and Bitcoin's source code.
- Proof of Stake and energy use: [ethereum.org, The Merge](https://ethereum.org/en/roadmap/merge/).
- USDC reserves (cash and short-term U.S. Treasuries): [Circle, USDC transparency](https://www.circle.com/transparency).
