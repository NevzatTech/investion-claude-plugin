# Investion for Claude

Connects Claude to your [Investion](https://investion.fund) account. Investion runs trading bots on your own cTrader (forex) and crypto exchange accounts.

You need an Investion account. Installing the plugin adds the Investion connector (`https://mcp.investion.fund/mcp`) and four skills. No password or API key is shared: Claude sends you to Investion, and you confirm there while signed in.

## Install

In Claude Code:

```
/plugin install investion --marketplace NevzatTech/investion-claude-plugin
```

On claude.ai or in the desktop app: Customize, Plugins, Add, Add marketplace, then `NevzatTech/investion-claude-plugin`.

## What you can ask

- "How does EURUSD look on H1?"
- "How did my bots do this week?"
- "Propose a bot for BTCUSDT on my demo account."
- "Send that report to my Terminal."
- "Check my SOLUSDT signal bot. Buy only if RSI on M15 crossed above 30 and the H1 trend is up; otherwise send nothing."

## What it may do

A new connection only reads. You choose the level in Investion, under Settings, AI connection:

| Level | What Claude can do |
| --- | --- |
| Only read | See accounts, bots, positions, closed trades and charts |
| Suggest, I approve | Also propose bots and send reports. You open a proposal in Investion and decide |
| Act on its own | Also signal your AI bots or place orders, within the limits you set, after you approve the risk |

You can remove the connection, or stop all AI trading, on the same page at any time.

## Risk

Trading can lose money, and orders on a live account use real money. Investion does not decide to buy or sell and gives no investment advice. The rules you set and your own AI system decide, and the result is your responsibility. Claude can misread a chart. Read the [risk disclosure](https://investion.fund/legal/risk).

## Data

The plugin has no code of its own and collects nothing. When Claude uses a tool, its request goes to Investion's server, and the answer comes back to Claude. Investion keeps a log of these calls, which you can see on the AI connection page. See the [privacy policy](https://investion.fund/legal/privacy).

## Help

[Help Center](https://investion.fund/help/ai) or info@investion.fund
