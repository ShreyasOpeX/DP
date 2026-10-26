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

    int hold=-prices[0], cash=0;
    for (int i=1; i<prices.length; i++) {
        int oldHold=hold, oldCash=cash;
        hold=Math.max(oldHold,oldCash-prices[i]);
        cash=Math.max(oldCash,oldHold+prices[i]);
    }
    return cash;

## LC 309 — Cooldown

- States: hold, sold (sold today), rest (not holding and not sold today).
- Conceptual size n×3; compressed storage is three values.
- Initialization: hold=-prices[0], sold=-INF, rest=0.
- Transitions: hold=max(oldHold,oldRest-price); sold=oldHold+price; rest=max(oldRest,oldSold).
- Return max(sold,rest). Buying from oldRest enforces cooldown.

    int hold=-prices[0], sold=Integer.MIN_VALUE/4, rest=0;
    for (int i=1; i<prices.length; i++) {
        int oldHold=hold, oldSold=sold, oldRest=rest;
        hold=Math.max(oldHold,oldRest-prices[i]);
        sold=oldHold+prices[i];
        rest=Math.max(oldRest,oldSold);
    }
    return Math.max(sold,rest);

## LC 714 — Transaction fee

Same two states and initialization as LC 122. Charge fee on one transition only, usually sell:

    cash=Math.max(oldCash,oldHold+price-fee);

Do not charge fee on both buy and sell.

## LC 123 — At most two transactions

Track stages:
- buy1 = best profit after first buy
- sell1 = best profit after first sell
- buy2 = best profit after second buy
- sell2 = best profit after second sell

Initialize buy states to -INF and sell states to 0. Using old values makes day semantics explicit:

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
