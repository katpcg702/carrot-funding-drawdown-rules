# carrot funding drawdown rules: Static Max Loss, the Rolling 24-Hour Daily Limit, and Which Plan to Buy

Carrot Funding’s drawdown rules are straightforward once you separate three things that often get mixed together: the **static Maximum Loss during the challenge**, the **rolling 24-hour Daily Loss Limit**, and the **Loss Floor on a funded account**.

The short version is this:

- In a challenge, Maximum Loss is a fixed equity floor. It does not trail your profits.
- The daily limit has **no midnight reset**. It is a fixed dollar amount below the highest Closed Balance in the previous 24 hours.
- Both limits are tested against **equity**, so open losses count. Touching either limit is a breach; recovering later does not undo it.
- On a funded account, the overall floor rises with your best closed results, including withdrawals in the calculation, but stops rising when it reaches your Starting Balance.
- There is no Best Day Rule or consistency requirement under the current rulebook, but several prohibited-practice and terms clauses still matter.

This article may earn me a commission if you buy through one of the Carrot Funding links. That does not change the examples below. I have not assumed that the link provides a discount; check the final configuration and total in checkout before paying.

👉 [Open Carrot Funding and check the current challenge builder](https://app.carrotfunding.io/join/CASH10)

## Current challenge options and verified fees

Carrot prices challenge configurations individually. The fee changes with the account size, drawdown pair, profit split and optional lifetime payout cap, so there is not one honest price for every 2-Phase or 1-Phase account.

All fees below are **one-time challenge fees**, not monthly subscriptions. Some are recorded preset prices rather than a live quote, and the cheapest options trade away profit split or impose a payout cap. Checkout is the final authority.

| Configuration | Account size and profit target | Maximum Loss / Daily Loss | Split and lifetime payout cap | Fee information | Buy |
| --- | --- | --- | --- | --- | --- |
| 1-Phase Standard preset | $10K: 10%; $50K: 10%; $100K: 10% | 3% / 3% | 80% split; no payout cap | Recorded preset prices: **$79 / $339 / $549**, respectively | [ Check 1-Phase pricing in Carrot Funding](https://app.carrotfunding.io/join/CASH10) |
| 1-Phase custom builder | $5K, $10K, $20K, $50K or $100K; each has a 10% target | Choose 3%/3%, 6%/3% or 8%/4% | Choose 60%, 80% or 90%; choose no cap, 10% or 20% of account size | Priced by configuration; the same account size can cost more with wider limits, a higher split or no cap | [ Build a custom 1-Phase challenge](https://app.carrotfunding.io/join/CASH10) |
| Low-cost 2-Phase configuration | $5K; 5% in Evaluation, then 10% in Verification | 3% / 3% | 60% split; 10% payout cap, or $500 on this size | A **$11** configuration was recorded on November 25; confirm whether it is still offered and at that price | [ Check the lowest-priced 2-Phase setup](https://app.carrotfunding.io/join/CASH10) |
| Standard 2-Phase, $100K | 5%, then 10% | 6% / 3% | 80% split; no cap | **$309** recorded list price | [ Check the $100K 2-Phase setup](https://app.carrotfunding.io/join/CASH10) |
| Standard 2-Phase, $100K, higher split | 5%, then 10% | 6% / 3% | 90% split | **$339** recorded list price; this shows how much the split alone can change the fee | [ Compare profit-split options at checkout](https://app.carrotfunding.io/join/CASH10) |
| Other 2-Phase combinations | $5K, $10K, $20K, $50K, $100K; $200K is listed as “soon” | Same three drawdown pairs | Same split and cap choices | Priced in the builder; I have not assigned an unverified fee to these rows | [ Open the 2-Phase builder and compare totals](https://app.carrotfunding.io/join/CASH10) |

Two prices in old reviews are especially easy to misread. A very low headline fee may buy a 60% split and a lifetime payout cap, not the same product as an 80% or 90% no-cap challenge. Also, some older pages describe trailing drawdown during evaluation or targets such as 8%. Those do not match the current rulebook for challenges bought from **October 28, 2026**.

The 10% lifetime cap means total payouts stop at 10% of the account size; the account closes when the cap is reached. For example, 10% on a $5,000 account is $500. There is conflicting third-party interpretation of whether the cap is measured before or after the profit split, so if you are considering a capped plan, get that point confirmed in writing rather than assuming. The rulebook’s own payout table describes withdrawal amounts **before** the split, which is a reason to be careful, not a reason to guess.

## Maximum Loss in the challenge: the line that never moves

During evaluation, the Maximum Loss Limit is simply:

**Starting Balance − Maximum Loss amount**

On a $100,000 account with a 6% Maximum Loss, that amount is $6,000 and the equity limit is **$94,000**. If you make $10,000 and your balance reaches $110,000, the challenge Maximum Loss Limit still stays at $94,000. A profitable run does not pull this floor upward.

Here is what the three drawdown pairs mean in dollars:

| Starting Balance | 3% max / 3% daily | 6% max / 3% daily | 8% max / 4% daily |
| --- | ---: | ---: | ---: |
| $5,000 | $150 max; $150 daily | $300 max; $150 daily | $400 max; $200 daily |
| $10,000 | $300 max; $300 daily | $600 max; $300 daily | $800 max; $400 daily |
| $20,000 | $600 max; $600 daily | $1,200 max; $600 daily | $1,600 max; $800 daily |
| $50,000 | $1,500 max; $1,500 daily | $3,000 max; $1,500 daily | $4,000 max; $2,000 daily |
| $100,000 | $3,000 max; $3,000 daily | $6,000 max; $3,000 daily | $8,000 max; $4,000 daily |

The dollar amount is fixed as a percentage of the original Starting Balance. It is not recalculated from whatever balance you happen to have after a profitable week.

**Balance** and **equity** are not interchangeable:

- Balance reflects closed trades and realized profit or loss.
- Equity is balance plus unrealized profit or loss on open positions.

The limits are checked continuously against equity. A trade can therefore breach the account while your closed balance still looks safe.

A breach closes all positions, cancels orders and disables the account. Carrot’s wording is effectively “touching is enough.” Breaches are final, with no paid reset or later recovery restoring the account. On a funded account, a breach also makes the account ineligible for a payout.

## The Daily Loss Limit: why “no midnight reset” matters

The daily limit is a **fixed dollar amount below the highest Closed Balance from the last 24 hours**.

It uses Closed Balance to find the reference level, but checks the resulting limit against equity. Those are two different jobs. Closed trades determine where the reference point sits; your open positions can still push equity into the limit.

Suppose you have a $100,000 account with a 6%/3% pair. The daily amount is $3,000.

1. Your balance reaches $104,000 and closes trades there.
2. For the next 24 hours, that $104,000 result remains the relevant Closed Balance reference.
3. The daily limit is therefore **$101,000**.
4. You later close trades down to $102,000. Your balance is $102,000, but your daily limit does not immediately drop to $99,000. It stays at $101,000 while the higher reference remains in the window.
5. After that high rolls out of the 24-hour window, if $102,000 is then the highest Closed Balance still inside it, the limit becomes **$99,000**.

Your current Closed Balance is always inside the window. Because of that, the daily limit cannot sit more than the fixed daily amount below where your current closed balance is.

### The part that catches traders after a winning session

The claim that a good run never reduces your room is true of the **static Maximum Loss**. It is not a complete description of the rolling daily limit.

Using the same example, at a $104,000 balance your room to the $101,000 daily limit is $3,000. If you then fall back to $102,000 while $104,000 still governs the window, your room to the daily limit is only **$1,000**, even though you are still $2,000 above your starting balance.

So a profitable closed trade can temporarily create a higher daily reference point. The protection against an unlimited ratchet is time: older highs drop out of the window. The practical lesson is to judge open-risk capacity from your **current equity**, not from your starting balance and not from the static Maximum Loss line alone.

There is no 00:00 UTC refresh that gives you a fresh allowance. If you lose $2,500 at 14:00 and another $600 at 23:00, the calendar date changing does not rescue you. More precisely, what matters is which Closed Balance highs are inside the trailing 24-hour window and where your equity stands now.

### Choosing between 3%/3%, 6%/3% and 8%/4%

The pairs do not form a simple ladder where one number always rises.

- **3%/3%** gives the tightest overall loss budget. Its daily percentage equals its maximum-loss percentage, although the two limits still work differently because one is static and one references the rolling Closed Balance.
- **6%/3%** doubles the overall loss budget of 3%/3% without increasing the daily amount. This is useful if your strategy needs wider cumulative room but you can operate within a $3,000 daily allowance on $100K.
- **8%/4%** gives both the largest overall loss budget and a larger daily amount. It does not make a 10% profit target automatically sensible; it only gives you more room while pursuing it.

For a strategy with occasional larger stop-outs, 6%/3% is often easier to live with than 3%/3%. For a trader whose real problem is holding positions overnight or across news, the daily reference and floating P&L matter more than the difference between a 6% and 8% maximum.

## Funded accounts: the Loss Floor replaces the static challenge limit

Once funded, Carrot does not have a profit target. The overall equity limit becomes the **Loss Floor**.

Its formula is based on:

1. Take the highest Closed Balance the account has reached.
2. Count money withdrawn as though it were still in the account.
3. Subtract your Maximum Loss amount.

That floor **never goes down** and stops rising when it reaches your Starting Balance. It does not reset after a payout. The Daily Loss Limit continues to apply at the same time, so having a high Loss Floor cushion does not protect you from breaching the rolling daily limit within the same 24-hour window.

Here is Carrot’s official $100,000 example with a 6% Maximum Loss and a $3,000 daily amount. Available-to-withdraw figures are before profit split.

| Stage | Balance | Withdrawn so far | Loss Floor | Available to withdraw |
| --- | ---: | ---: | ---: | ---: |
| Initially funded | $100,000 | $0 | $94,000 | $0 |
| Balance reaches $102,000 | $102,000 | $0 | $96,000 | $2,000 |
| Withdraw $2,000 | $100,000 | $2,000 | $96,000 | $0 |
| Balance reaches $104,000 | $104,000 | $2,000 | $100,000, now capped | $0 |
| Balance reaches $108,000 | $108,000 | $2,000 | $100,000 | $2,000, above the $106,000 withdrawal line |
| Withdraw another $2,000 | $106,000 | $4,000 | $100,000 | $0 |
| Lose steadily for three days to $103,000 | $103,000 | $4,000 | $100,000 | $0, account remains active |

Two withdrawal rules explain that table:

- Your **first payout** can be any profit above your Starting Balance, subject to staying above your loss limits.
- After that, the amount above **Starting Balance + Maximum Loss amount** is available. On this account, that line is $106,000.

That is why the balance reaching $104,000 does not create a second payout, and why $106,000 becomes the relevant later threshold.

### Withdrawals also affect the daily reference calculation

In the official example, after the second withdrawal takes the balance from $108,000 to $106,000, the daily calculation treats the $108,000 high as $106,000. Subtracting the $3,000 daily amount gives an immediate daily limit of **$103,000**.

Falling from $106,000 to $103,000 within that window would touch the limit and end the account. Falling to the same balance over three days does not, because the higher reference has rolled out. That is why the table ends with $3,000 of cushion above the $100,000 Loss Floor.

Payouts are therefore not simply “free money with no effect on risk.” They reduce balance, and the post-withdrawal daily reference matters immediately. Carrot’s statement that payouts never count as losses concerns the Loss Floor logic; it should not be read as saying withdrawals have no effect on your short-term daily-limit position.

## A smaller payout example, including the profit split

For a $10,000 funded account with 6%/3% limits and an 80% split:

- Current balance: $10,400
- Available on the first payout: $400
- Trader’s 80% share: **$320**
- Carrot’s 20% share: $80
- Balance after the $400 withdrawal: $10,000
- Resulting Loss Floor: **$9,800**

You receive $320, but the account balance is reduced by the full $400 withdrawn before the split. That distinction matters when you are calculating your next cushion.

Carrot payouts are requested from the Trader Dashboard once eligible. The recent terms summarized by multiple checks give a **100 USDC minimum**, USDC payment on Arbitrum or HyperEVM, and processing usually within 24 hours. A review can extend processing to as long as 30 days. One newer third-party summary quotes a $125 pre-split minimum, which conflicts with the 100 USDC figure elsewhere; if your available amount is between those numbers, verify the amount displayed by your own dashboard.

## Choosing an account by target and drawdown, not by headline price

A 1-Phase challenge asks for a **10% profit target**. A 2-Phase challenge asks for **5% in Evaluation and then 10% in Verification**.

The passing balances are fixed by the size:

| Account size | 1-Phase target | 2-Phase Evaluation | 2-Phase Verification |
| --- | ---: | ---: | ---: |
| $5,000 | $500 → $5,500 balance | $250 → $5,250 | $500 → $5,500 |
| $10,000 | $1,000 → $11,000 | $500 → $10,500 | $1,000 → $11,000 |
| $20,000 | $2,000 → $22,000 | $1,000 → $21,000 | $2,000 → $22,000 |
| $50,000 | $5,000 → $55,000 | $2,500 → $52,500 | $5,000 → $55,000 |
| $100,000 | $10,000 → $110,000 | $5,000 → $105,000 | $10,000 → $110,000 |

A $100K 1-Phase account with a 3% maximum loss asks you to make $10,000 while never letting equity touch the $3,000 overall loss line and while managing a $3,000 rolling daily allowance. That is a very different task from a $100K 2-Phase account with 6% maximum loss, even though both advertise a 10% target somewhere in the plan.

My practical filter would be:

1. Choose the **loss pair first**, based on the worst equity excursion your normal strategy actually experiences. Do not size from average winning trade or desired monthly return.
2. Decide whether you need 90% split and no payout cap. If not, a cheaper configuration can be rational.
3. Only then compare fees. A low fee attached to a 60% split and 10% cap is not a bargain if you expected unrestricted lifetime payouts.
4. Leave room for execution and floating loss. Setting your internal stop exactly at Carrot’s published limit is not enough, because the rulebook treats touching as a breach.

👉 [Compare drawdown, split and cap combinations in the Carrot builder](https://app.carrotfunding.io/join/CASH10)

## What the freedom rules allow—and where traders can still get caught

Current challenges have **no time limit, no minimum trading days, no inactivity rule and no mandatory stop-loss**. News trading and weekend holding are allowed. Scalping, grid trading and swing trading are allowed.

There is **no Best Day Rule and no consistency score** in the current rulebook. Your equity limits and profit targets are the objectives. Older pages claiming a Best Day Score of 50 on 1-Phase accounts are describing different or outdated terms.

That freedom has several important boundaries.

### The 15-second rule is asymmetric

Profits from positions held for **less than 15 seconds do not count**. Losses from those positions still count.

That rule can distort a backtest or a bot’s economics. A strategy that appears profitable only because of very short holding times can lose its best trades from the evaluation tally while keeping the losses that help push equity toward a limit.

### Bots and AI are allowed, with a terms caveat

The rulebook expressly allows bots, APIs and AI tools. However, Terms clause 9.8(d), as quoted in independent rule checks, prohibits automated software, high-frequency algorithms and AI **“that confer an unfair advantage.”** That phrase is not precisely defined in the quoted material.

So “bots allowed” is accurate, but “any bot or execution method is risk-free” is not. Also, you trade through Carrot’s own terminal; I would not assume there is a public trader API or MT5 support merely because the rulebook mentions APIs. The integration with preferred AI systems was still described as coming soon.

### Hedging and account relationships are stricter than they first sound

You cannot open opposite positions on the same asset across two or more of your challenges, funded accounts or related traders’ accounts. This includes different markets that track the same underlying asset.

You also cannot hedge your Carrot positions by taking the opposite position on another exchange, DEX or prop firm. External hedging remains prohibited even though positions in different, correlated assets can be allowed.

Accounts that share a device, IP address, wallet, payment method or household can be treated as related accounts belonging to one trader unless shown to be operated independently. That makes “my friend traded the other account from my computer” a dangerous explanation to need later.

Penalties for prohibited hedging and related conduct are not limited to a warning. They can include removing trades, restricted access, failing an evaluation, forfeiting payouts or terminating the account.

Copy trading is not clearly blessed by a specific rulebook statement. Sharing strategies to game evaluation rules, coordinated trading across related accounts, trading for others, account management and third-party access are prohibited. If you want to mirror signals or let someone else touch the account, get written confirmation from Carrot first.

### Position sizing can still be reviewed

The absence of a Best Day Rule does not make every sizing pattern acceptable. The terms quoted by reviewers also refer to position sizes that differ materially from your trading history and reserve the firm’s ability to address behavior that is not listed.

There are per-instrument exposure limits set by Carrot across its accounts. When an instrument reaches its limit, new orders adding to that side can be rejected and you may only be able to reduce existing positions. The applicable exposure cap is shown in the Trader Dashboard.

## Challenge accounts are simulated

Both challenge and funded balances and P&L are simulated. Prices and fills follow Hyperliquid market data and order-book mechanics, and payouts are real USDC. Carrot may place matching trades with its own capital, but that does not turn your funded account into a live brokerage account.

Standard leverage is up to **5× per position**, or Hyperliquid’s lower maximum where a particular market caps it below 5×. A higher maximum-leverage add-on was listed as coming soon, so do not budget around it as an available feature.

Available markets can include crypto, forex, commodities, stocks and indices, following Hyperliquid listings. Do not assume every market or every pair shown somewhere on the site is enabled in your chosen challenge preset; check the terminal and the specific preset.

Fees and transaction costs also matter. Standard Hyperliquid maker/taker fees and perpetual funding rates can apply. Challenge fees are generally non-refundable. The narrow stated exception concerns passing but being unable to complete identity verification for reasons outside your control, with an alternative check also failing.

You do not need KYC to buy or trade the evaluation. Funded activation requires KYC, with recent terms stating it must be completed within 30 days of passing. You must be at least 18 and eligible in your jurisdiction; sanctions and other geographic restrictions still apply.

## Old accounts do not all follow the same rules

The rulebook applies to challenges bought from **October 28, 2026**. Challenges bought earlier keep the rules they were sold with, including their payout-related limit reset where applicable.

There is one major exception: **from October 28, 2026, every account uses the rolling 24-hour Daily Loss Limit instead of a midnight reset**. A trader comparing an old account with a new one may therefore be right about different things.

If you are reading this to manage an existing account, check its purchase date and dashboard terms. If you are buying now, use the current structure described above rather than reviews built around midnight resets, trailing evaluation drawdown, 50% Best Day scores or a 5%-then-8% target sequence.

## My buying recommendation

Choose Carrot Funding’s drawdown model if you specifically value a **static challenge maximum**, no time limit and no Best Day Rule. Its funded Loss Floor is also easier to plan around than a floor that keeps trailing without a cap.

The biggest mistake is treating 6%/3% as “6% of room plus another 3% of room.” At any moment, whichever equity limit is higher is the one that can end you first. After a good closed run, that is frequently the rolling daily limit, even though the static Maximum Loss line remains untouched below it.

For a first configuration, I would compare 6%/3% against 3%/3% at the same profit split and payout-cap setting before chasing the lowest fee. Then test whether your strategy can survive the actual daily reference after a profitable session and after a withdrawal.

If you already know your size and settings, 👉 [go to the Carrot Funding checkout and verify the final total](https://app.carrotfunding.io/join/CASH10). Before submitting payment, confirm four lines yourself: **Maximum Loss/Daily Loss pair, profit split, lifetime payout cap and profit target**. Those four determine whether the cheap-looking option on the checkout screen is actually the account you intended to buy.
