---
name: review-trading
description: Reviews the person's Investion bots, open positions and closed trades. Use when they ask how their bots are doing, why a bot is not trading, what is open now, or what they earned or lost.
---

# Review bots and trades

1. Call `list_accounts`, then `list_bots`. Keep live and demo accounts apart in everything you say.
2. For what is open now, call `get_positions` for each account that has a bot, or the one they named. It works only while a bot is running on that account; if it is not available, say that instead of saying nothing is open.
3. For results, call `get_trade_history` with the period the person asked for, or 7 days. It counts days back from now, so say which dates you covered. Keep trades opened by a bot apart from the others, and say so when a trade does not name its bot. Report net profit, and name commission and swap or funding separately.
4. For one bot, call `get_bot` and explain its settings in plain words.

Answer in the person's language. Lead with the result, then what stands out: the largest loss, losses in a row, a bot that is switched on but not running.

- Add up only trades the tool returned. If the list reached its limit, say the total may be incomplete.
- Do not add amounts in different currencies together.
- A few trades prove nothing about a strategy. Say so when the sample is small.
- You cannot start, stop or change a bot, and you cannot open or close a position. For that, point the person to Investion.
