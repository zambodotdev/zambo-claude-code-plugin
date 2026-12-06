# zambo-claude-code-plugin

Zambo for Claude Code: 153 tools, cross-AI handover, and a verifiable
receipt for every job.

## What you get

- The Zambo MCP server (https://zambo.dev/mcp) wired in as `zambo`.
- The `zambo-receipts` skill: when you finish work that will be handed
  to someone else, Claude runs it through Zambo and gives you the
  receipt URL, a public record of the call, its inputs, and its saved
  output that anyone can check at https://zambo.dev/verify/ . When work
  moves to another AI, the skill uses Zambo handover for a clean
  transfer instead of a copy-pasted summary.

## Install

```
/plugin marketplace add zambodotdev/zambo-claude-code-plugin
/plugin install zambo@zambo
```

## A job, then its receipt

Ask Claude to check a price, audit a page, or research a question
"through Zambo", and the answer comes back with its receipt:

```
BTC - $46,698.46 USD ... Receipt: https://zambo.dev/run/<id>
```

Open the receipt: the tool that ran, its inputs, and its output,
checkable by anyone. That is the point. You do not ask a client to
trust a summary; you hand them the receipt.

## Keys and the free trial

Work tools need a Zambo trial or pass key. The first refused call
returns the trial instructions in the result: the **free 72-hour
trial** starts at https://zambo.dev/pricing/#free-trial (no card, one
email confirmation; the timer starts after your first successful work
tool). After the trial, a Day Pass is $0.99 for 24 hours or the Zambo
Pass is $29 for 30 days. One payment, no auto-renewal.

## What Zambo is

Zambo is the verifiable work layer for AI: 153 tools (research, prices,
audits, memory, cross-AI handover, and more), a clean handover when
work moves between AIs, and a verifiable receipt for every job, built
on AER-1, the open agent execution receipt standard.

Created by Brennan Zambo. https://zambo.dev
