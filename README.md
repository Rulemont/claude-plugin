# Rulemont for Claude

[![M8ven Score](https://m8ven.ai/badge/mcp/rulemont-claude-plugin-ud8fmx?v=c554a5e34d4ef6a6f373c0a9b10e7fae)](https://m8ven.ai/mcp/rulemont-claude-plugin-ud8fmx?s=readme)

Ask Claude which of your AI agent's actions should wait for a person's yes. Rulemont answers with an approval plan: for each kind of action, when to hold it and who should decide, plus four rules that apply to every held action. In apps that support MCP Apps, the plan appears as an interactive view you can adjust.

## What it adds

One remote MCP server, `https://mcp.rulemont.com/mcp`, with one read-only tool, `get_approval_plan`. It knows five kinds of action: payments, regulated records, data leaving the company, decisions about people, and changes to production systems. It cannot change anything in your systems.

## Install in Claude Code

```bash
claude plugin marketplace add Rulemont/claude-plugin
claude plugin install rulemont@rulemont
```

Then ask: "Which of my AI agent's actions need human approval? It sends payments and shares customer data."

## Privacy

No sign-in. The server receives only the kinds of action your chat app sends it, such as "payments", and saves nothing. Full details: https://rulemont.com/privacy

## Help

Setup guide: https://rulemont.com/connect. Questions: hello@rulemont.com. The plan is a starting point, not legal advice.
