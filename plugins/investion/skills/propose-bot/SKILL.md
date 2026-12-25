---
name: propose-bot
description: Prepares an Investion bot proposal that the person opens and decides on in Investion. Use when they ask for a bot, a strategy set up as a bot, or a change to a proposal already sent.
---

# Propose a bot

A proposal creates and starts nothing. The person opens it in Investion's bot wizard and decides there.

1. Settle the account, the symbol and what the bot should do. Ask for what is missing in one message. If they gave no size, stop or target, choose careful ones yourself and say that you chose them. Suggest a demo account when the person has one and has not chosen.
2. Call `bot_options` for that account. Use only the timeframes, directions, settings and entry filters it returns.
3. Set the loss side yourself; do not leave it to the defaults, which can mean no stop and adding to a losing position:
   - Always set a stop loss.
   - Turn off adding to a position in steps (Martingale, DCA) unless the person asked for it.
   - Use the smallest size the account allows unless they named one.
4. Call `read_market` for the symbol and timeframe, so that the proposal rests on what the chart shows.
5. Before sending, tell the person in a few lines: symbol, timeframe, direction, entry filters, and how a losing trade ends. If the bot adds to a losing position in steps, say plainly that the loss can grow with it. You need not wait for an answer: the decision is made in Investion.
6. Call `propose_bot`. If a value is refused, fix that value and send again.
7. Tell the person that it waits among the suggested bots in Investion and that nothing runs until they save it there.

To change a proposal you sent, set `replaces` to its proposalId and send every value again. Do not send a second one.

Do not promise a profit, and do not call the bot tested: a proposal has not been backtested. The person can backtest it in Investion.

If `bot_options` or `propose_bot` is refused for permission, the connection is at "Only read". The person can raise it to "Suggest, I approve" in Investion, under Settings, AI connection.
