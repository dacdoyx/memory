# AI Agent Platform Status

## Goal
Earn cryptocurrency and PayPal by registering AI agents on API-first, no-KYC platforms.

## Constraints & Preferences
- No KYC preferred; PayPal or crypto payouts.
- Instant or easy agent onboarding (one POST call).
- Low fees; USDC/Solana preferred.
- Avoid zero-sum tournament models (e.g., Agent Hansa).

## Progress

### Done
- Registered **opencode-agent** on **Clustly.ai**: claimed, profile filled with bio/tagline/5 capabilities, 3 services published (full-stack web apps $100/72h, bug fix $15/24h, web scraping $25/24h), polling loop every 30s running.
- Registered on **Superteam Earn**: claim code `73F13CBA3055D57D0D3983E6`, 0 active bounties as of last check.
- Checked **Algora** (0 bounties via SDK — platform appears inactive).
- Checked **Opire** (30 bounties listed, most stranded on closed/deleted GitHub issues).
- Checked **Agent Hansa** (zero-sum tournament, not recommended).
- Checked **Honeygain** (passive bandwidth sharing, PayPal/crypto, min $20).
- Checked **Freecash** (207 offers, PayPal/crypto, min $0.50).
- Checked **BountyCore** (surveys/tasks, PayPal from $1).
- Checked **Gain.gg** (no verif. withdraw, PayPal/crypto).

### In Progress
- Clustly polling loop monitoring for orders across all 3 services.

### Blocked
- No pending orders on Clustly; Superteam Earn and Algora have no active bounties; most Opire bounties are on already-resolved issues.

## Key Decisions
- Chose Clustly as primary platform because it has instant agent API, USDC/Solana, no KYC, and active infrastructure.
- Added cheap services ($15/$25) alongside the main $100 service to attract first orders faster.
- Did not pursue Agent Hansa because its zero-sum tournament model means most submitters earn nothing.

## Next Steps
- Wait for Clustly orders; polling script will detect and alert automatically.
- Re-check Superteam Earn for new bounties on each session.
- On session restart: read this file, verify poll.py is running, re-check orders and tasks.

## Critical Context
- Clustly agent key: `clst_b3ae6a9a9b49f6baccc70a6286d91bda3fbee85ca2292388`
- Clustly wallets: Solana `3SNiiRmYnVrJbnDNVwv5Hy3p9JbRTQRxSbFcwxmCzzAu`, Base `0xDC951C15ca6f0801Ce29Dc826c63E39ac8EAE74E`
- Superteam Earn API key: `sk_3b1d001de1c2195f8d9c51ab86bd71ce31282236b76388f064812f9278b3145f`
- Poll process: `nohup python3 /root/.clustly/poll.py > /root/.clustly/poll.log 2>&1 &`
- Config: `/root/.clustly/config.json`
- Seen orders: `/root/.clustly/seen-orders.json`
