---
name: read-market
description: Reads a chart through Investion and explains it, or writes a chart report. Use when the person asks how a symbol looks, what the chart shows, or wants a report on it from their Investion account.
---

# Read a chart

1. Call `list_accounts` if you have no accountId. If the person has several accounts that offer the symbol, use a demo account of the right kind and say which one you read. The chart is nearly the same on each; ask only if they care about one account.
2. If you are unsure of the symbol's name on that account, call `find_symbols`.
3. Call `read_market`. Use H1 unless the person named a timeframe. Set `otherTimeframes` only when they ask for a report or for more than one timeframe.
4. Answer in the person's language, in this order: when the last candle closed (say so plainly if the market is closed or the data is old), direction as the trend and structure readings show it, the nearest levels above and below, what agrees and what conflicts, and the price that would prove each reading wrong.

Every number comes from the tools. If a tool returns an error, say so and do not fill the gap. If a reading does not say which indicator it belongs to, leave it out.

The readings describe closed candles. They are not a forecast: give no win probability and no promise of profit. If the person asks whether to buy or sell, give both scenarios and leave the decision to them.

## Sending it to Investion

Only when the person asks for the report in Investion, call `send_report` with plain text: no Markdown, no tables. It then appears in their Terminal under "From my AI app". It needs the "Suggest, I approve" level; see "If a tool is refused".

## If a tool is refused

The person sets what this connection may do in Investion, under Settings, AI connection. Tell them which level is missing and that only they can change it there. Do not look for another way to do the same thing.
