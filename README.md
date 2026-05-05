# OpenClawd x Solana Robotics Hackathon

Submission package for **OpenClawd Robotics Command Layer**: a Solana-native AI agent stack for robotic fleets, field devices, and autonomous services that need verifiable identity, paid tool access, telemetry memory, and permission-gated actions.

## What Is Included

| Artifact | Path | Purpose |
| --- | --- | --- |
| Submission brief | [`SUBMISSION.md`](./SUBMISSION.md) | Judge-facing overview, problem, solution, impact, and module map |
| One-page static site | [`one-page-site/index.html`](./one-page-site/index.html) | Standalone project page that can be opened directly in a browser |
| Pitch deck | [`presentation/pitch-deck.html`](./presentation/pitch-deck.html) | Printable HTML slide deck |
| Speaker notes | [`presentation/speaker-notes.md`](./presentation/speaker-notes.md) | 5-minute talk track |
| Architecture docs | [`docs/architecture.md`](./docs/architecture.md) | How the monorepo pieces combine into the robotics submission |
| Demo guide | [`docs/demo-guide.md`](./docs/demo-guide.md) | Demo flow for judges and local reviewers |
| Technical spec | [`docs/technical-spec.md`](./docs/technical-spec.md) | APIs, data contracts, security model, and integration points |
| Judging checklist | [`docs/judging-checklist.md`](./docs/judging-checklist.md) | Clear mapping to likely hackathon judging criteria |
| Demo scripts | [`demos/`](./demos/) | Offline runnable examples and sample payloads |

## Fastest Review Path

```bash
cd /Users/8bit/fraud/OpenClawd

# 1. Open the submission page in a browser
open hackathon/one-page-site/index.html

# 2. Open the slide deck in a browser
open hackathon/presentation/pitch-deck.html

# 3. Run the offline robotics command demo
node hackathon/demos/robot-command-demo.mjs
```

The demo is read-only and deterministic. It does not require `SOLANA_PRIVATE_KEY`, funded wallets, RPC access, or API keys.

## Live Stack This Submission Combines

- `src/` core agent engine, tool permissioning, memory tiers, and command surface.
- `mcp/` Solana MCP tools for Helius, token data, wallet reads, market data, memory, and transfer scaffolding.
- `agents/` catalog of 50 Solana-native deployable agents with Metaplex-ready metadata.
- `openclawd-framework/` on-chain agent lifecycle: spawn, sense, think, strike, drift.
- `llm-wiki-tang/` live research memory over Helius and Birdeye data.
- `services/attestation-agent/` Solana Attestation Service credential, schema, attestation, and MPL Core birth flows.
- `plugin.delivery/` paid plugin delivery, plugin attestation, and gateway model.
- `clawdrouter/`, `payments/`, and `workers/` payment-aware routing and deployment surfaces.
- `clawd-tui/`, `clawd-code-cli/`, `tailclawd/`, `chrome-extension/`, `site/`, `clawdhub/`, and `moltbook-agent/` user and developer surfaces.
- `api/`, `api-registrar/`, `acp_registry/`, `services/`, and `solana-attestation-service-master/` protocol references and registries.

## Project Claim

OpenClawd turns robots and field agents into accountable Solana actors:

1. A robot gets a wallet, an agent profile, and an on-chain identity.
2. Sensors and operators feed observations into memory.
3. The agent proposes commands through an OODA loop.
4. Risk policies gate physical and financial actions.
5. Commands, credentials, capabilities, and revenue events can be attested or settled on Solana.

For the hackathon, the packaged demo shows a warehouse inspection robot that detects a hazard, checks its policy, requests a paid specialist plugin, and emits a verifiable command receipt.

