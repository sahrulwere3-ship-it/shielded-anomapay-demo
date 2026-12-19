# Shielded — Private Payments, Made Easy to Understand

**BNB Chain Privacy Hackathon · AnomaPay track ("Onchain Privacy Made Easy") · $10,000 prize pool**
Deadline: 15 January 2027, 23:59 UTC · Submitted via HackQuest

## What this is

An interactive, zero-build web app that makes onchain privacy *understandable* for
non-technical users. It simulates one payment in two worlds, side by side:

- **Transparent transfer** — what any block-explorer visitor sees: sender, receiver,
  amount, memo, remaining balance, full history, forever.
- **Shielded transfer (AnomaPay model)** — what the public sees once funds are inside
  the shielded pool: the pool total and a valid zero-knowledge proof. Sender, receiver,
  amount and balances stay private.

### Features

1. **Payment simulator** — enter sender, receiver, amount, token/network, memo
   (or pick a random real-life example: payroll, rent, supplier invoice, medical bill,
   donation) and compare the two explorer views instantly.
2. **Honest privacy score** — 88/100 for the shielded transfer itself, with the
   deposit/withdrawal edges explicitly called out as still-public. No hype.
3. **Why it matters** — payroll, rent & bills, merchants, personal safety.
4. **How AnomaPay works, in plain words** — shield → Pay Address → encrypted
   resources → ZK proof verified by the Anoma Protocol Adapter; gas paid in the
   token you send.
5. **Demo Pay Address generator** — produces a 180-character Base64URL string with
   the same shape as a real Pay Address (Web Crypto API, fully local), clearly
   labelled **mock only — controls no keys, never send funds to it**.
6. **Selective-disclosure playground** — toggle what you would reveal (amount /
   counterparty / memo / history) to show privacy is a choice you control, not
   secrecy from everyone.
7. **Builder path** — the documented `@anomaorg/anoma-app-sdk` quick-start
   (`initWasm`, `createUserKeyring`, `encodePayAddress`, `isValidPayAddress`,
   backend clients), shown for learning and intentionally not executed.
8. **60-second quiz** — 4 questions that check the core mental model.

## Honest scope (important)

This is an **educational simulator**, not a wallet and not a live AnomaPay
integration:

- It moves **no real funds**, connects **no wallet**, sends **nothing onchain**,
  and collects **no data** (everything runs locally in the browser).
- Real AnomaPay transfers settle on mainnet with real assets. This entry was built
  under a free-only constraint, so instead of faking a live integration it teaches
  the real model accurately and points to the official app + SDK for the real thing.
- All names, addresses, hashes and amounts on the page are fictional demo data.
- Not affiliated with Anoma or BNB Chain. Not financial advice.

The AnomaPay track explicitly welcomes technical builds, LLM-assisted projects and
non-code entries that make onchain privacy "easier to use **or understand**" — this
project targets the *understand* half, with working interactive code.

## Verified facts used (official sources)

| Fact | Source |
|---|---|
| AnomaPay = privacy-preserving payments network on the Anoma DOS; shielded ERC-20 transfers on EVM chains via the Anoma Resource Machine | docs.anoma.net/anoma-pay-introduction |
| Live on Ethereum Mainnet, **BNB Smart Chain**, Arbitrum, Monad, Stable; app at anomapay.app | docs.anoma.net/anoma-pay-introduction |
| Tokens: USDC, USDT, USDT0, ETH, XAUm, MON, STABLE, WBTC, XAN | docs.anoma.net/anoma-pay-introduction |
| Shielded pool: pool total public, ownership inside private; internal transfers visible only to involved users | docs.anoma.net/anoma-pay-introduction |
| Gas abstraction: pay gas in any token as part of the payment | docs.anoma.net/anoma-pay-introduction |
| SDK `@anomaorg/anoma-app-sdk`, Node ≥ 22; `initWasm()`, `createUserKeyring()`, `encodePayAddress()` (180-char Base64URL), `isValidPayAddress()`, keyring serialize/deserialize | docs.anoma.net/getting-started |
| SDK areas: private wallets, shielded payment flows, deposit/withdrawal UIs, multi-receiver transfers; clients `TransferBackendClient`, `IndexerClient`, `EnvioClient`, `FeedbackClient`; resources encrypted onchain, decryptable only by owner | docs.anoma.net/sdk-overview, /api-clients, /resources |
| Hackathon: 15 Dec 2026 – 15 Jan 2027 23:59 UTC; AnomaPay track $10,000; submit codebase + app website + X intro post + video pitch via HackQuest; judging ends 22 Jan 2027 | bnbchain.org blog, 15 Dec 2026 |

No API was invented: every SDK name on the page and in this README appears in the
official docs above.

## Run it

No build step, no dependencies. Either open `index.html` directly, or:

```bash
cd project
python3 -m http.server 8080
# open http://localhost:8080
```

Deploy: any static host (e.g. GitHub Pages — push this folder, enable Pages).

## Files

- `index.html` — the entire app (HTML/CSS/JS, single file, ~19 KB)
- `README.md` — this file

## Roadmap if this were taken further

1. Wire the documented SDK behind a testnet/demo mode once a public AnomaPay
   testnet backend is available, keeping the simulator as the onboarding layer.
2. Guided "first shielded payment" checklist with edge-privacy warnings
   (deposit/withdrawal correlation) at each step.
3. Payroll batch simulator: 40 salaries, one shielded batch, per-employee views.
4. Localization (Bahasa Indonesia first) for the users who need stablecoin
   privacy most and read the least English documentation.
