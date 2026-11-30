# Session 1 · Exercises: Build a Digital Ledger

!!! abstract "Lab goal"
    Build a mini bank in Python using a ==dictionary== as the ==ledger==. Every transfer must check the balance first, so money can never be ==double-spent==, created, or destroyed.

[:simple-googlecolab: Open the lab in Colab](https://colab.research.google.com/github/Mrxxxx-1/fintech-labs/blob/main/notebooks/01-money-and-fintech.ipynb){ .md-button .md-button--primary target="_blank" }

Click **File → Save a copy in Drive** first so your work is saved. Other options are in the [Setup Guide](../../resources/setup.md).

## Lab Tasks

- Write a `transfer()` function that validates every payment
- Prove a double-spend attempt gets declined
- Print the ledger and transaction history clearly

```mermaid
flowchart LR
    R[Transfer request] --> V{Amount > 0?}
    V -- No --> X1[Reject]
    V -- Yes --> B{Sender balance ≥ amount?}
    B -- No --> X2[Decline: double-spend blocked]
    B -- Yes --> U[Subtract from sender<br/>Add to receiver]
    U --> H[Write to history]
```

## Starter Code

```python
# A ledger maps each account name to its balance in dollars.
ledger = {"Alice": 100.00, "Bob": 50.00, "CoffeeShop": 0.00, "Stripe": 0.00}

# Every approved transfer gets recorded here.
history = []
```

---

## AI Lab Challenge: Describe → Generate → Understand

See the full [AI Lab Protocol](../../resources/ai-lab-protocol.md).

### Step 1 · Describe (no AI yet)

Together, finish these plain-English comments. Don't write any code yet.

```python
# DESCRIBE: transfer(sender, receiver, amount)
# 1. If the amount is zero or negative, ...
# 2. Look up the sender's balance. If it is less than the amount, ...
# 3. Otherwise, subtract ... and add ...
# 4. Record the transfer in ... so we have an audit trail.
# 5. Return True if it worked, False if it didn't.
```

!!! tip "Quality check"
    Read your comments aloud. Could someone who has never seen Python code it from your description alone?

### Step 2 · Generate

Paste your comments into the AI assistant using the prompt template:

```text
I'm a high school student learning Python for finance.
Here is my plan in plain English:

<paste your # DESCRIBE comments>

Please write a Python function that follows my plan step by step.
Use the existing `ledger` dictionary and `history` list.
Print APPROVED or DECLINED with the amounts for each transfer.
Do not add features I didn't ask for.
```

Then run these tests:

```python
transfer("Alice", "Bob", 80)   # should be APPROVED
transfer("Alice", "Bob", 80)   # should be DECLINED: double-spend blocked
transfer("Bob", "Alice", -5)   # should be REJECTED
print(ledger)
```

### Step 3 · Understand

Fill in this table, then explain each row aloud to the instructor.

| Name in code | What it holds (type) | Why it matters for money | Explained by |
|--------------|----------------------|--------------------------|--------------|
| `ledger` | | | |
| `history` | | | |
| `sender` / `receiver` | | | |
| `amount` | | | |
| The balance check (`if … < amount`) | | | |
| `return True` / `False` | | | |

---

## Stretch Challenges

=== "Card fees & conservation"

    1. **Describe** a `card_payment(customer, merchant, amount)` function that charges the merchant ==2.9% + $0.30== and sends the fee to `"Stripe"`.
    2. Prove ==money conservation==: the total of all balances must be the same before and after any number of transfers.

    ```python
    start_total = sum(ledger.values())
    # ... run transfers ...
    print("Money conserved:", round(sum(ledger.values()), 2) == round(start_total, 2))
    ```

=== "Receipt & money map"

    1. Print the `history` list as a neat receipt table: `#`, `From`, `To`, `Amount`.
    2. On paper or in a Mermaid diagram, draw arrows for every transfer in your test run. Label each arrow with its dollar amount.

---

## Check Yourself

- [ ] I can explain why the balance check stops ==double-spending==.
- [ ] I can show that the total money in the ledger never changed.
- [ ] I can say how much a coffee shop really receives from a $100 card payment.
- [ ] I can name one way a real bank ledger is more complicated than ours.
