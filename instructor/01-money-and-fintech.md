# Session 1 · Money & FinTech: Instructor Notes

Not published on the site. Sample answers for the [Session 1 lesson](../docs/sessions/01-money-and-fintech/lesson.md) questions, and the reference solution for the [exercises](../docs/sessions/01-money-and-fintech/exercises.md).

## Think About It

1. If a $20 bill costs a few cents to print, why is it worth $20?
2. What would happen if every customer of one bank asked for their cash on the same day?
3. The merchant pays the fee, so who *really* pays it in the end?

**Sample answers**

1. The paper is almost worthless; the $20 comes from trust. Everyone expects others to accept it, and the government declares it legal tender and takes it for taxes. If that trust breaks (as in hyperinflations), the same bill buys almost nothing.
2. The bank can't pay everyone, because most deposits were lent out and only the reserves sit in the vault. This is a bank run: the bank must sell assets fast or fail, even if its loans are good. Silicon Valley Bank failed this way in March 2023.
3. Customers do. Shops build the fee into their prices, so everyone pays a little more, including people paying cash. Cash payers end up helping fund card rewards.

## Case Study discussion

- All three are "tollbooths" on the payment rails. Which tollbooth is hardest to remove? Why?
- Apple Pay doesn't charge merchants. How does Apple still make money?
- If Stripe processed $1 trillion in a year at a ~0.5% net take, what's its revenue?

**Sample answers**

- **Hardest to remove:** the card network (Visa/Mastercard). You can swap Stripe for another gateway, or skip Apple Pay and tap the card, but almost every card payment still crosses Visa or Mastercard. Banks and merchants are both locked in, which is a two-sided network effect. A strong student might argue for Apple instead: it controls the only tap chip on the iPhone.
- **Apple Pay:** card-issuing banks pay Apple a small slice of each purchase (reported at about 0.15% on credit cards). It also keeps people buying iPhones, because their cards and payments live there (ecosystem lock-in).
- **Stripe revenue:** $1,000,000,000,000 × 0.005 = **$5 billion**. A tiny fee on huge volume adds up to a big business.

## Extra check questions (optional)

These were the old Explain It Back prompts. Use them if there's time left, or as homework.

1. "Walk me through a $100 coffee purchase. Who touches the money, and where does the $3.20 go?"
2. "Show me your ledger. Prove that Alice can't spend the same $80 twice, and that no money was created or destroyed."

**Sample answers**

1. I tap my card, and the coffee shop sends the request to Stripe. Stripe routes it to Visa, and Visa asks my bank whether I can pay $100. The bank approves in about 2 seconds, but the money actually settles 1–2 days later. Of the $3.20 fee, about $1.80 goes to my bank (interchange fee), $0.15 to Visa and $1.25 to Stripe, so the shop keeps **$96.80**.
2. Alice starts with $100. Her first $80 transfer is approved, leaving her $20. The second is declined because $20 < $80, so the double-spend is blocked. The ledger only ever moves money: the total starts at $150 (100 + 50 + 0 + 0) and ends at $150 (20 + 30 + 96.80 + 3.20).

## Lab reference solution

Tested. The last two prints show the final ledger and that money was conserved.

```python
ledger = {"Alice": 100.00, "Bob": 50.00, "CoffeeShop": 0.00, "Stripe": 0.00}
history = []


def transfer(sender, receiver, amount):
    # 1. Reject zero or negative amounts
    if amount <= 0:
        print(f"REJECTED: amount must be positive (got {amount})")
        return False
    # 2. Check the sender has enough money (no double-spending)
    balance = ledger.get(sender, 0)
    if balance < amount:
        print(f"DECLINED: {sender} has ${balance:.2f}, needs ${amount:.2f}")
        return False
    # 3. Move the money
    ledger[sender] -= amount
    ledger[receiver] = ledger.get(receiver, 0) + amount
    # 4. Record it
    history.append({"from": sender, "to": receiver, "amount": amount})
    print(f"APPROVED: {sender} -> {receiver} ${amount:.2f}")
    return True


def card_payment(customer, merchant, amount, pct=0.029, flat=0.30):
    fee = round(amount * pct + flat, 2)
    if not transfer(customer, merchant, amount):
        return False
    transfer(merchant, "Stripe", fee)
    print(f"  Merchant keeps ${amount - fee:.2f} after a ${fee:.2f} fee")
    return True


start_total = sum(ledger.values())
transfer("Alice", "Bob", 80)          # APPROVED
transfer("Alice", "Bob", 80)          # DECLINED (Alice has $20)
card_payment("Bob", "CoffeeShop", 100)  # Coffee shop keeps $96.80
print(ledger)  # {'Alice': 20.0, 'Bob': 30.0, 'CoffeeShop': 96.8, 'Stripe': 3.2}
print("Money conserved:", round(sum(ledger.values()), 2) == round(start_total, 2))
```
