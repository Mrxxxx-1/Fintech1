# Session 1 · What is Money & How Does FinTech Move It?

!!! abstract "Session at a glance"
    | | |
    |---|---|
    | **Phase** | Foundations |
    | **Big idea** | Money is a shared agreement, and moving it costs a fee that FinTech companies compete to shrink |
    | **Key terms** | ==fiat currency==, ==fractional-reserve banking==, ==payment rails==, ==interchange fee== |
    | **Anchor case** | Stripe, PayPal, Apple Pay |
    | **Lab** | Build a digital ledger in Python → [Exercises](exercises.md) |

## Today's Plan

| Block | What happens |
|-------|--------------|
| Concept Intro & Socratic Discussion | Money-evolution timeline, reserve-lending table, card-swipe journey |
| Anchor Case Teardown | Stripe / PayPal / Apple Pay teardown; fee split on a $100 purchase |
| Break | Screens off |
| Guided Python & AI Lab | Build a ledger with `transfer()` logic and a double-spend check |
| Teach-Back & Preview | Each student explains one idea in 3 minutes |

---

## 1 · Concept Intro

### From Barter to Fiat

Money solves the problem of trading without a perfect match: I have eggs, you want shoes. Societies moved from ==barter== to ==commodity money== (gold, silver) to ==fiat currency==, which is valuable only because a government declares it ==legal tender== and people trust it. Today most money is just numbers in a bank's database.

```mermaid
flowchart LR
    A["Barter<br/>eggs ⇄ shoes"] --> B["Commodity money<br/>gold & silver coins"]
    B --> C["Representative money<br/>paper backed by gold"]
    C --> D["Fiat currency<br/>backed by trust in government"]
    D --> E["Digital money<br/>database entries & card swipes"]
```

### How Banks Create Money

Under ==fractional-reserve banking==, a bank keeps only a slice of your deposit as ==reserves== and lends out the rest. That loan gets deposited at another bank, which lends again, so one deposit grows into much more money circulating in the economy. This chain is called the ==money multiplier==.

| Round | New deposit | Kept as reserve (10%) | Lent out (90%) |
|------:|------------:|----------------------:|---------------:|
| 1 | $1,000.00 | $100.00 | $900.00 |
| 2 | $900.00 | $90.00 | $810.00 |
| 3 | $810.00 | $81.00 | $729.00 |
| … | … | … | … |
| **Total** | **≈ $10,000** | **$1,000** | **≈ $9,000** |

!!! tip "Teaching simplification"
    The 10% reserve is a classroom model. In the U.S. the formal reserve requirement has been 0% since March 2020; banks are now limited mainly by ==capital requirements== and how much demand there is for loans.

### Payment Rails

When you tap a card, the money doesn't teleport. It travels along ==payment rails==: a chain of companies that each check, approve, and record the transaction. ==Authorization== takes about two seconds; ==settlement== (the actual money moving between banks) takes a day or two.

```mermaid
sequenceDiagram
    participant C as Customer
    participant M as Merchant
    participant G as Gateway (Stripe)
    participant N as Card Network (Visa)
    participant I as Issuing Bank
    C->>M: Tap card ($100)
    M->>G: Send payment request
    G->>N: Route transaction
    N->>I: "Can this customer pay $100?"
    I-->>N: Approved ✔
    N-->>G: Approved ✔
    G-->>M: Approved ✔ (≈ 2 seconds)
    Note over I,M: Settlement: money actually moves 1–2 days later
```

### Who Takes a Cut?

Every company on the rails charges a slice, and the merchant pays for all of it. The biggest slice is the ==interchange fee==, paid to the customer's bank. The gateway's total price (for Stripe online, 2.9% + 30¢) is called the ==merchant discount rate==.

| Slice of a $100 card purchase | Goes to | Approx. amount |
|-------------------------------|---------|---------------:|
| ==Interchange fee== | Issuing bank (customer's bank) | ~$1.80 |
| Network / assessment fee | Visa or Mastercard | ~$0.15 |
| Processor markup | Stripe | ~$1.25 |
| **Total fee (2.9% + $0.30)** | | **$3.20** |
| **Merchant receives** | Coffee shop | **$96.80** |

*Splits are illustrative; real interchange varies by card type and merchant category.*

### Socratic Questions

1. If a $20 bill costs a few cents to print, why is it worth $20?
2. What would happen if every customer of one bank asked for their cash on the same day?
3. The merchant pays the fee, so who *really* pays it in the end?

??? success "Sample answers"
    1. The paper is almost worthless; the $20 comes from trust. Everyone expects others to accept it, and the government declares it ==legal tender== and takes it for taxes. If that trust breaks (as in hyperinflations), the same bill buys almost nothing.
    2. The bank can't pay everyone, because most deposits were lent out and only the ==reserves== sit in the vault. This is a ==bank run==: the bank must sell assets fast or fail, even if its loans are good. Silicon Valley Bank failed this way in March 2023.
    3. Customers do. Shops build the fee into their prices, so everyone pays a little more, including people paying cash. Cash payers end up helping fund card rewards.

---

## 2 · Anchor Case Teardown

Use the four-question teardown on each company, then compare.

```mermaid
flowchart LR
    Q1["1 · Who is the customer?"] --> Q2["2 · What friction is removed?"]
    Q2 --> Q3["3 · Who pays, and how much?"]
    Q3 --> Q4["4 · What stops competitors? (moat)"]
```

| | Stripe | PayPal | Apple Pay |
|---|--------|--------|-----------|
| **Customer** | Online businesses & developers | Shoppers and sellers who don't trust each other | iPhone owners |
| **Friction removed** | Accepting cards takes a few lines of code instead of months of bank paperwork | Pay a stranger without sharing your card number | Tap the phone instead of digging out a card |
| **Who pays** | Merchant: ~2.9% + 30¢ per online charge | Merchant fees; Venmo instant-transfer fees | Card-issuing banks pay Apple a small slice of each purchase |
| **Revenue model** | ==Transaction fee== on every payment | Transaction fees + interest on held balances | Fee from banks, plus iPhone ==ecosystem lock-in== |
| **Moat** | Developer tools; switching is painful | Two-sided network of buyers + sellers | Hardware control (only Apple's chip can tap) |

### Discussion Prompts

- All three are "tollbooths" on the payment rails. Which tollbooth is hardest to remove? Why?
- Apple Pay doesn't charge merchants. How does Apple still make money?
- If Stripe processed $1 trillion in a year at a ~0.5% net take, what's its revenue?

??? success "Sample answers"
    - **Hardest to remove:** the card network (Visa/Mastercard). You can swap Stripe for another gateway, or skip Apple Pay and tap the card, but almost every card payment still crosses Visa or Mastercard. Banks and merchants are both locked in, which is a two-sided ==network effect==. A strong student might argue for Apple instead: it controls the only tap chip on the iPhone.
    - **Apple Pay:** card-issuing banks pay Apple a small slice of each purchase (reported at about 0.15% on credit cards). It also keeps people buying iPhones, because their cards and payments live there (==ecosystem lock-in==).
    - **Stripe revenue:** $1,000,000,000,000 × 0.005 = **$5 billion**. A tiny fee on huge volume adds up to a big business.

---

## 3 · Break

:material-coffee: Screens off.

---

## 4 · Guided Python & AI Lab

Build a ==digital ledger== with a Python dictionary: track balances, move money, and block ==double-spending==. Full instructions are on the [Exercises](exercises.md) page.

```mermaid
flowchart LR
    R[Transfer request] --> V{Amount > 0?}
    V -- No --> X1[Reject]
    V -- Yes --> B{Sender balance ≥ amount?}
    B -- No --> X2[Decline: double-spend blocked]
    B -- Yes --> U[Subtract from sender<br/>Add to receiver]
    U --> H[Write to history]
```

---

## 5 · Teach-Back & Preview

Each student picks one prompt and explains it in 3 minutes, without notes.

| # | Teach-back prompt |
|---|-------------------|
| 1 | "Walk me through a $100 coffee purchase. Who touches the money, and where does the $3.20 go?" |
| 2 | "Show me your ledger. Prove that Alice can't spend the same $80 twice, and that no money was created or destroyed." |

??? success "Sample answers"
    1. I tap my card, and the coffee shop sends the request to Stripe. Stripe routes it to Visa, and Visa asks my bank whether I can pay $100. The bank approves in about 2 seconds, but the money actually settles 1–2 days later. Of the $3.20 fee, about $1.80 goes to my bank (==interchange fee==), $0.15 to Visa and $1.25 to Stripe, so the shop keeps **$96.80**.
    2. Alice starts with $100. Her first $80 transfer is approved, leaving her $20. The second is declined because $20 < $80, so the double-spend is blocked. The ledger only ever moves money: the total starts at $150 (100 + 50 + 0 + 0) and ends at $150 (20 + 30 + 96.80 + 3.20).

!!! question "Preview: Session 2 · Capital vs. Labor"
    You can earn money by working an hour, or by *owning* a piece of the coffee shop. Next time: why owners usually win over decades.

!!! info "Go deeper (optional)"
    :material-youtube: **Watch:** [The Money Squeeze That's Choking the Economy](https://youtube.com/watch?v=9eBM5IF_bco) (Casual Finance)

    Watch for three things: What is his main claim? What evidence does he show? How does it connect to banks creating money through loans?
