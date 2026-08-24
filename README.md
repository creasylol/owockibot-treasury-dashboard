# owockibot Treasury Dashboard

A live, single-page dashboard showing the current state of the owockibot Safe treasury on Base.

**Live:** https://creasylol.github.io/owockibot-treasury-dashboard/

## What it shows

- ETH, WETH, USDC, and owockibot token balances (auto-detected by symbol/name — no hardcoded token addresses, so it stays correct even if holdings change)
- Any other tokens the Safe holds, listed separately
- The 12 most recent executed transactions, with links to BaseScan
- Auto-refreshes every 60 seconds

## How it works

Single static HTML file, no build step, no framework — plain JS `fetch()` calls straight to the public [Safe Transaction Service API](https://docs.safe.global/core-api/transaction-service-overview):

- `GET /api/v1/safes/{address}/balances/` — current token balances
- `GET /api/v1/safes/{address}/all-transactions/` — recent transaction history

Safe address: `0x26B7805Dd8aEc26DA55fc8e0c659cf6822b740Be` (Base mainnet)

## Run locally

Just open `index.html` in a browser — no server, no install, no dependencies. It calls the Safe API directly from the browser.

## Deploy elsewhere

It's a single self-contained HTML file — drop it anywhere that serves static files (Vercel, Netlify, Cloudflare Pages, IPFS, or just any web host).
