# Wallet-Only Toolkit — Claude Code Plugin + MCP Server

A working plugin for earning and selling digital goods with **no bank, no PayPal, no KYC** —
USDC settles straight to your EVM wallet via x402 on Base.

## Install in Claude Code
```text
/plugin marketplace add crypto-erc/wallet-only-toolkit
/plugin install wallet-only-toolkit@wallet-only-toolkit
```
Or connect only the hosted MCP server:
```bash
claude mcp add --transport http wallet-only https://wallet-only-store.x402-paywall-kit.workers.dev/mcp
```

## Tools (6 live)
- `payout_rails` — verified no-KYC payout rail for a revenue method keyword
- `sprint_plan` — 90-day personalized wallet-only income sprint
- `seasonal_demand` — 2027 seasonal digital product demand window + ideas
- `position_size` — risk-based position size + 2R target
- `check_x402` — inspect any x402 URL unpaid + Settled trust verdict
- `store_scaffold` — Cloudflare Worker x402 store configuration with your `payTo`

## Monetization
- Paid MCP tool on **FiatDock** (`No-KYC Payout Rails Lookup`, $0.25/call, 100% to seller wallet).
- Paid bundle (`Wallet-Only Toolkit — Claude Code Plugin + 100-Method Dataset`, $19) on
  **iamai.markets**, using the clean `/mcp/iamai` endpoint (strips seller links from tool output).
- Direct x402 store: https://wallet-only-store.x402-paywall-kit.workers.dev
