# Vault Intelligence — Production Strategy Platform

**File:** `vault-intelligence.html`  
**Type:** Single-file SPA · zero dependencies · drag-and-drop deployable  
**Stack:** Vanilla HTML/CSS/JS · no build step · Netlify-ready

## What it is

An institutional-grade DeFi vault strategy reference and live calculator tool covering:

- **Delta-Neutral** — perp funding harvesting, live rebalancer, hedge ratio math
- **Basis Trade (Cash-and-Carry)** — calendar table, APR formula, break-even calc
- **RWA Vaults** — protocol landscape (Ondo, BUIDL, Maple, Centrifuge, MakerDAO)
- **AI-Driven Quant** — RL policy objective, ensemble signal stacks, circuit breakers
- **Novel Structures** — vol vaults, concentrated LP, MEV capture, cross-chain basis

## Features

- Live Delta-Neutral Rebalancer (all inputs wired, real math)
- AI Strategy Architecture Builder (calls `/api/generate` or rich demo fallback)
- Risk comparison matrix across all 5 strategy types
- 8 production formula reference cards
- Bloomberg Terminal × DeFi aesthetic
- Market simulation ticker + UTC clock

## Deploy

1. Drag `vault-intelligence.html` onto [netlify.com/drop](https://netlify.com/drop)
2. (Optional) Set `ANTHROPIC_API_KEY` in Netlify env vars to enable live AI generation

## Usage note

All calculations are illustrative. Not financial advice. Verify all parameters
independently before deployment.






# Ranger Basis Guard Vault — Verification Proof Package

**File:** `ranger-verification-package.html`  
**Type:** Single-file · zero external dependencies · fully offline  
**Standard:** Gov-grade · deterministic · WCAG AA · print-safe · audit-ready

## What it does

A fully functional offline verification and proof-package builder for the Ranger Basis Guard Vault V4 submission. Every field is hashed, validated, and tracked in an audit log.

## Features

| Layer | Capability |
|-------|-----------|
| Evidence Ingestion | Vault address, manager wallet, submission window, repo URL, realized PnL, unlimited positions |
| Proof Schema | Content hashes (FNV-32a deterministic), integrity chain, position lifecycle |
| Placeholder Control | Demo mode permits placeholders · Submission mode blocks export if any placeholder present |
| Validation Engine | 9 field checks + 4 policy compliance checks · confidence score · pass/fail/incomplete/placeholder |
| Audit Trail | Full tamper-evident log of all field changes, mode switches, validation runs, exports |
| Export | HTML artifact (print-safe, self-contained) · JSON schema · Audit log (.txt) |
| Print | A4 CSS print layout, all interactive elements hidden, evidence tables fully rendered |
| Offline | Zero network requests · LocalStorage persistence · works with no internet connection |

## Modes

- **Demo Mode** — placeholder data permitted, example export allowed
- **Submission Mode** — blocks export if any placeholder data present

## PnL Formula (embedded)

```
Net PnL = funding income + basis capture + reserve yield
        − trading fees − borrow costs − slippage − unwind costs
```

## No-Fabrication Policy

In Submission Mode, every required field must contain real, onchain-checkable data from the hackathon window. The tool enforces this at export time.

## Deploy

Open directly in any browser. No server required. No dependencies. Works offline.


# Ranger Basis Guard Vault — V4 Deploy Guide

**Main file:** `ranger-basis-guard-vault.html`  
**Type:** Single-file SPA · zero external dependencies  
**Runtime:** Vanilla HTML/CSS/JS · cross-browser normalized  

## Quick deploy

Drag `ranger-basis-guard-vault.html` onto [netlify.com/drop](https://netlify.com/drop)

## AI Builder (optional)

To enable live AI architecture generation:
1. Set `ANTHROPIC_API_KEY` in Netlify → Site Settings → Environment Variables
2. Deploy `netlify/edge-functions/generate.js` (see Wa! Language package for edge function)
3. Add to `netlify.toml`: `[[edge_functions]] path="/api/generate" function="generate"`

Without the API key, the builder uses a full deterministic demo fallback for all 7 vault types.

## Source documents included

| File | Purpose |
|------|---------|
| `Strategy_Deep_Spec.md` | Three-sleeve architecture, capital flow, signal logic |
| `Execution_Mechanics.md` | State machine, pseudo-code, admission gates |
| `Risk_Framework.md` | Policy parameters, controls, trust boundary |
| `Failure_Analysis.md` | Four failure modes, stress scenarios, permanent lesson |
| `Proof_and_Verification.md` | Five-step verification path, proof methodology |
| `Proof_Schema.json` | Position lifecycle schema template |
| `Production_Runbook.md` | Daily ops, rebalance process, emergency procedures |
| `Demo_Script.txt` | Timestamped 3-minute presentation script |
| `Seeding_Case.md` | Allocator pitch — why capital should be allocated |
| `ENDERS_Audit.txt` | V4 audit summary — gaps patched |
| `Assumptions_and_Compliance.md` | Compliance notes, unconfirmed assumptions |

## Cross-browser compatibility

Normalized for: Chrome · Firefox · Safari · Edge · iOS Safari · Android Chrome  
- System-native fonts (no Google Fonts dependency)
- `-webkit-backdrop-filter` + solid fallback
- Full `-webkit-appearance:none` on all form elements
- Ticker: 120s rotation
- Print-safe CSS with A4 layout
- Reduced-motion support
- WCAG AA focus indicators


