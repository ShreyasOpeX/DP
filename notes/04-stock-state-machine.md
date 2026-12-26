# 04 — Stock DP / State Machine DP

## Shared idea

State represents the situation after processing a day. Every transition must use valid prior-day states. When compressing space, save old values before updating.

## LC 121 — One transaction

Track minimum price so far and best profit. Initialize minPrice=INF, profit=0. For each price, update minPrice then profit=max(profit, price-minPrice). O(n) time, O(1) space.

## LC 122 — Unlimited transactions

- States: hold = best profit after today while holding; cash = best profit after today while not holding.
- Conceptual size n×2; compressed storage is two integers.
- Initialization: hold=-prices[0], cash=0.
- Transition using previous-day values: hold=max(oldHold,oldCash-price); cash=max(oldCash,oldHold+price).
- Order: days forward. Return cash.

**Intuition:** The future actions depend on whether a share is held, not on the full sequence of earlier transactions. Keep the best profit for each state and advance by days using only yesterday's values.

```java
int hold=-prices[0], cash=0;
for (int i=1; i<prices.length; i++) {
    int oldHold=hold, oldCash=cash;
    hold=Math.max(oldHold,oldCash-prices[i]);
    cash=Math.max(oldCash,oldHold+prices[i]);
}
return cash;
```

**Dry run — prices=[7,1,5,3,6,4].**

| Day | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|---:|
| Price | 7 | 1 | 5 | 3 | 6 | 4 |
| Hold | -7 | -1 | -1 | 1 | 1 | 3 |
| Cash | 0 | 0 | 4 | 4 | 7 | 7 |

Return cash=7. A positive hold state can include earlier realized profit.

## LC 309 — Cooldown

- States: hold, sold (sold today), rest (not holding and not sold today).
- Conceptual size n×3; compressed storage is three values.
- Initialization: hold=-prices[0], sold=-INF, rest=0.
- Transitions: hold=max(oldHold,oldRest-price); sold=oldHold+price; rest=max(oldRest,oldSold).
- Return max(sold,rest). Buying from oldRest enforces cooldown.

**Intuition:** Not holding is insufficient information after a sale; sold-today and rest have different legal next actions. The previous-day rest state is the only state from which buying is allowed, so advance in chronological order.

```java
int hold=-prices[0], sold=Integer.MIN_VALUE/4, rest=0;
for (int i=1; i<prices.length; i++) {
    int oldHold=hold, oldSold=sold, oldRest=rest;
    hold=Math.max(oldHold,oldRest-prices[i]);
    sold=oldHold+prices[i];
    rest=Math.max(oldRest,oldSold);
}
return Math.max(sold,rest);
```

**Dry run — prices=[1,2,3,0,2].** NEG is the unreachable sold state on day 0.

| Day | 0 | 1 | 2 | 3 | 4 |
|---|---:|---:|---:|---:|---:|
| Price | 1 | 2 | 3 | 0 | 2 |
| Hold | -1 | -1 | -1 | 1 | 1 |
| Sold | NEG | 1 | 2 | -1 | 3 |
| Rest | 0 | 0 | 1 | 2 | 2 |

Return max(3,2)=3; buying on day 3 can use profit from resting on day 2, not from selling on day 2.

## LC 714 — Transaction fee

Same two states and initialization as LC 122. Charge fee on one transition only, usually sell:

**Intuition:** The fee changes the profit of a legal trade, not the set of states. Continue to use previous-day hold/cash values, charging the fee once per completed transaction.

```java
cash=Math.max(oldCash,oldHold+price-fee);
```

**Dry run — prices=[1,3,2,8,4,9], fee=2.**

| Day | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|---:|
| Price | 1 | 3 | 2 | 8 | 4 | 9 |
| Hold | -1 | -1 | -1 | -1 | 1 | 1 |
| Cash | 0 | 0 | 0 | 5 | 5 | 8 |

Return 8, from profits 5 and 3 after fees.

Do not charge fee on both buy and sell.

## LC 123 — At most two transactions

Track stages:
- buy1 = best profit after first buy
- sell1 = best profit after first sell
- buy2 = best profit after second buy
- sell2 = best profit after second sell

Initialize buy states to -INF and sell states to 0. Using old values makes day semantics explicit:

**Intuition:** The transaction budget limits the future, so preserve separate first- and second-trade stages. Copy older values before updating to keep the transitions between days explicit; zero sell baselines represent the at-most budget.

```java
int negInf=Integer.MIN_VALUE/4;
int buy1=negInf, sell1=0, buy2=negInf, sell2=0;
for (int price : prices) {
    int ob1=buy1, os1=sell1, ob2=buy2, os2=sell2;
    buy1=Math.max(ob1,-price);
    sell1=Math.max(os1,ob1+price);
    buy2=Math.max(ob2,os1-price);
    sell2=Math.max(os2,ob2+price);
}
return sell2;
```

**Dry run — prices=[3,2,6,5,0,3].** Values shown after each day; sell states are initialized to 0 for at-most semantics.

| Price | Buy1 | Sell1 | Buy2 | Sell2 |
|---:|---:|---:|---:|---:|
| 3 | -3 | 0 | -3 | 0 |
| 2 | -2 | 0 | -2 | 0 |
| 6 | -2 | 4 | -2 | 4 |
| 5 | -2 | 4 | -1 | 4 |
| 0 | 0 | 4 | 4 | 4 |
| 3 | 0 | 4 | 4 | 7 |

Return 7: first trade 2→6, second trade 0→3.

## General at-most-K transactions

Conceptual state dp[day][transaction][holding], size n×(k+1)×2 (exact dimensions depend on when transaction count increments). A common compressed form uses hold[t] and cash[t]. Pick one convention:
- count transaction on buy, or
- count transaction on sell.
Then consistently advance t at that transition. Don't mix conventions. For SDE-1, master LC 123's stages and recognize the extra transaction dimension.

## State machine design template

1. List legal states.
2. Draw allowed transitions.
3. Define each state as best answer after day i.
4. Initialize only day-0 states that are possible; unreachable states use -INF.
5. Write transitions from prior-day states.
6. Compute days forward.
7. Return only valid terminal states.

| Variant | State / change |
|---|---|
| LC 121 | minimum-so-far; one transaction |
| LC 122 | hold, cash |
| LC 309 | hold, sold, rest |
| LC 714 | hold, cash, fee on one transition |
| LC 123 | first/second buy/sell stages |
| General K | day × transaction count × holding |

Common mistake: using newly updated hold to compute today's cash. Save old values so both transitions use the intended previous-day states.
