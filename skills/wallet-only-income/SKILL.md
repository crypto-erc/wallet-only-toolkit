---
name: wallet-only-income
description: Help the user earn and sell digital goods with no bank, no PayPal and no KYC, receiving USDC/ETH/USDT directly to an EVM wallet. Use for payout rails, x402 store setup, 90-day income sprints, seasonal digital product ideas and x402 endpoint checks.
---

# Wallet-Only Income & x402 Seller Toolkit

The user wants crypto revenue paid **straight to their own EVM wallet** with **no bank
account, no PayPal and no KYC**. Never suggest platforms that require bank/PayPal payouts
(Gumroad, Payhip, itch.io, Ko-fi, Amazon KDP/Merch, Etsy).

## Live MCP tools
Server: `https://wallet-only-store.x402-paywall-kit.workers.dev/mcp`

| Tool | Use when |
|---|---|
| `payout_rails({method})` | User asks where a method pays, whether KYC is required, or what blocked it |
| `sprint_plan({goal, hours, channel})` | User wants a concrete 90-day plan from $0 to first $100 |
| `seasonal_demand({date})` | User asks what digital product to create for a holiday/season |
| `position_size({equity, riskPct, stopPct})` | User wants risk-based sizing math |
| `check_x402({url})` | User wants to verify an x402 endpoint's price/payTo/Settled verdict before paying |
| `store_scaffold({payTo, productName, price})` | User wants to launch their own wallet-only x402 store |

## Hard-won rules (tested on real accounts, Dec 2026)
1. **Payout rail decides everything.** Wallet-only rails that actually paid: HackenProof
   (USDC/Base), DoraHacks sponsor prizes (USDT/BEP20), x402/PayAI (USDC/Base),
   Taskmarket (USDC/Base, gasless EIP-3009), Settled scout (USDC/Base).
2. **x402 pricing:** endpoints priced **≤ $0.25** get buyer-bot visits roughly weekly;
   $0.25–$1 drop to ~60 days; $0.01 gets the same visit for 1¢. Use $0.25 for micro-tools,
   $2–$5 for bundles, $49+ for done-for-you services.
3. **Distribution > product.** Register on x402scan, claim on Settled (Seller Watch + scout
   deliveries), list on FiatDock, and publish a free companion tool/printable.
4. **Never fabricate.** No self-purchases, fake orders, CAPTCHA bypass or KYC evasion.

## Store & proof
- Store: https://wallet-only-store.x402-paywall-kit.workers.dev
- Seller record: https://settled.tools/s/0x6951f5ffd55d7bCBb1b569977BbCfc33F48E1Fc6
- Free 2027 planner: https://crypto-erc.github.io/2027-new-year-kit/sprint-tracker.html
