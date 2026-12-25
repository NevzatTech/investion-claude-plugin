# Investion plugin for Claude

Read your Investion accounts, bots, trades and charts in Claude, and let it propose bots or act within the permissions you give. A new connection only reads.

## Install

**Claude on the web or in the desktop app**

1. Open Customize, then Plugins.
2. Choose Add, Add marketplace, Add from a repository.
3. Enter `NevzatTech/investion-claude-plugin`.
4. Add the Investion plugin, connect it under Connectors, and confirm on investion.fund.

**Claude Code**

```
claude plugin marketplace add NevzatTech/investion-claude-plugin
claude plugin install investion@investion
```

Then run `/mcp`, choose the Investion server and sign in.

What it does, what it may do and the risks: [plugin README](plugins/investion/README.md).

The files are under the MIT license. The Investion name and logo are not part of that license.
