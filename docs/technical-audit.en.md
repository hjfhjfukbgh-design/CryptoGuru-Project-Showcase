# CryptoGuru — Technical Audit (English)

**Audit snapshot:** 15 December 2026  
**Private source repository:** `hjfhjfukbgh-design/walletbot-mcp`  
**Reviewed branch and commit:** `main` — `54d1621314a2695791a3bc835e0e2608612d2603`  
**Public showcase:** `hjfhjfukbgh-design/CryptoGuru-Project-Showcase`

> This is a source-code and repository-state review. It is not a penetration test, a production deployment attestation, a financial performance report, or proof that every feature is currently running in a deployed environment. The private source repository remains private.

## 1. Executive summary

CryptoGuru is a Telegram-oriented crypto application with a Mini App, a rule-based virtual grid-trading path, a virtual trading engine, AI-assisted decision generation, an AI Companion, market-data adapters, and an integration layer for Walt MCP/OAuth.

The repository contains substantial implementation across backend, frontend, trading simulation, AI, persistence, and engineering automation. Its components have different readiness levels:

| Area | Source-code assessment | Current buyer-facing status |
|---|---|---|
| Telegram bot / Worker entry point | Implemented | Deployment and current availability must be checked separately |
| Telegram Mini App | Broad UI and API integration code present | Device-level end-to-end verification still required |
| DEMO / Grid | Virtual grid, tick processing, risk checks, history and manual virtual trading code present | Most mature trading track; current runtime smoke test not established by this audit |
| Virtual Trading Engine | Durable Object / SQLite state, virtual positions, ledger and accounting primitives present | Simulation infrastructure, not exchange execution |
| AI PAPER | Gemini decision generation and durable decision journal present | Decision workflow exists; autonomous position lifecycle is not complete |
| AI Companion | General, learning and research modes; persistent conversations and quotas | Implemented in source; provider/deployment behavior requires runtime validation |
| LIVE / Walt | OAuth/MCP integration groundwork and guarded API paths present | Not enabled or ready for real-money trading |
| 14 engineering agents | A–N shared-queue workflow infrastructure present | Owner reports all 14 agents were functioning; new GitHub Actions runs are currently blocked by exhausted included Actions quota |

The central distinction is between code being present, code being tested, code being deployed, and a feature being operational in production. This audit does not conflate those states.

## 2. Repository and codebase inventory

The reviewed private `main` tree contains:
- 169 tracked tree entries;
- 26 source files under `src/` (28 tree entries including the `src/strategy` and `src/trading` directories);
- 29 files under `test/` (including one shared test helper);
- 17 GitHub Actions workflow files.

The root package defines:
- `npm run dev` — Wrangler local development;
- `npm run deploy` — Wrangler deployment;
- `npm test` — Vitest test suite;
- `npm run typecheck` — TypeScript type check.

The package manifest does not define a separate production build script. The presence of test files and scripts is not evidence that they passed on the reviewed commit. The current Actions run associated with the reviewed commit failed before deployment; this audit did not execute the tests locally.

### Main source modules

| Module | Responsibility |
|---|---|
| `src/index.ts` | Cloudflare Worker entry point; Telegram webhook; API and Companion routing; OAuth callback; setup endpoint; scheduled tenant processing |
| `src/api.ts` | Mini App API authentication and routing; DEMO, AI PAPER, LIVE, market, chart, history and manual-trade endpoints |
| `src/bot.ts` | Grid tick, price retrieval, virtual PnL, TP/SL, daily-loss checks and recentering |
| `src/trading/engine.ts` | Durable trading coordinator; accounts, positions, ledger, LIVE operation records, AI PAPER account/decision storage |
| `src/trading/money.ts` | Fixed-point financial arithmetic and fee/PnL helpers |
| `src/trading/positions.ts` | Virtual position calculations and lifecycle primitives |
| `src/ai-paper.ts` | Gemini-backed structured decision generation, market snapshot validation, quota use and decision persistence |
| `src/companion.ts` | AI Companion API, conversation modes, history and request controls |
| `src/companion-conversations.ts` | Durable conversation storage |
| `src/companion-quota.ts` | Durable quota coordination |
| `src/ai-context.ts` | Context assembly for AI features |
| `src/oauth.ts` | Walt OAuth flow, token handling and encryption |
| `src/mcp.ts` / `src/walt.ts` | MCP transport and Walt provider adapter |
| `src/tenants.ts` | Per-Telegram-user state scoping and scheduled tenant routing |
| `src/prices.ts` | Public Hyperliquid market data and contract metadata |
| `src/risk.ts` / `src/env.ts` | Risk configuration and validation helpers |
| `src/commands.ts` / `src/telegram.ts` | Telegram command handling and Bot API integration |
| `src/manual.ts` / `src/history.ts` | Manual virtual positions and trade/equity history |
| `src/service.ts` / `src/state.ts` | Application services and persisted bot state |

## 3. Runtime architecture and infrastructure

The application targets Cloudflare Workers. The reviewed Wrangler configuration declares:
- Worker entry point: `src/index.ts`;
- static Mini App assets from `miniapp/web`;
- Durable Objects: `TradingEngine`, `CompanionQuota`, and `CompanionConversation`;
- Durable Object SQLite migrations;
- KV namespace binding `STATE`;
- a five-minute scheduled trigger;
- Walt MCP and OAuth issuer URLs;
- configurable trading-risk variables.

The scheduled Worker enumerates registered Telegram tenants and runs the tenant-scoped grid tick and manual-trade monitor. This is application scheduling; it is separate from GitHub Actions engineering-agent scheduling.

The repository configuration contains variable names and non-secret settings. It does not prove that the deployed Cloudflare account currently has the required secrets, bindings, migrations, or latest code version.

## 4. Telegram bot and Mini App

### Implemented in source
- Telegram webhook route with secret-token validation.
- Telegram setup route for webhook, bot commands and Mini App menu button configuration.
- Telegram Mini App static asset serving.
- API authentication using Telegram Mini App `initData` validation for user-facing routes.
- API routes for account state, markets, prices, charts, trade history and product mode.
- Frontend source for Wallet, Trading, Agents and AI areas, with styles, components and chart/trading UI modules.
- Russian/English UI implementation is present in the frontend codebase.

### Not certified by this audit
- Current Telegram bot uptime.
- Current deployed Worker version.
- Every screen and interaction working on current iOS Telegram WebView.
- Complete English translation coverage across every state and error message.
- Live chart provider behavior, freshness and fallback under real network conditions.

A UI component or API route being present is not proof of a successful end-to-end user journey. A device-level Telegram smoke test remains necessary.

## 5. DEMO / Grid and virtual trading

### Code-level capabilities
- Grid configuration and price-range handling.
- Scheduled grid tick processing.
- Public market-price fallback through Hyperliquid.
- Virtual position and trade history handling.
- Manual virtual open/close routes.
- Take-profit and stop-loss logic.
- Daily-loss pause logic and resume behavior.
- Configurable market allowlist and minimum 24-hour volume.
- Automatic grid recentering configuration.
- Virtual equity and PnL tracking.
- Separate manual-trade monitoring.

The reviewed `wrangler.toml` source configuration includes these values:
- `MAX_ORDER_PCT = 25`;
- `MAX_TOTAL_EXPOSURE_PCT = 50`;
- `MAX_DAILY_LOSS_PCT = 5`;
- `STOP_LOSS_PCT = 5`;
- `AUTO_RECENTER = true`;
- recenter range settings of 6% down and 2% up;
- minimum 24-hour market volume of USD 1,000,000;
- all active markets selected by the configured wildcard.

These are repository configuration values, not independently verified production settings. Actual behavior depends on the deployed environment and validated API paths.

**Assessment:** DEMO/Grid is the most developed trading track in the reviewed source. It is virtual trading and must not be described as proof of live exchange execution or profitability.

## 6. Virtual Trading Engine

The Durable Object engine creates persistent SQLite tables for accounts, positions, ledger entries, engine metadata, LIVE operation tracking, OAuth state claims, AI PAPER accounts, AI PAPER ledger entries, AI PAPER positions, AI PAPER decisions, market snapshots and decision-run coordination.

The code includes:
- persistent virtual account balances;
- position records and status;
- operation-level ledger entries and unique operation IDs;
- fixed-point monetary values;
- position/PnL/fee/slippage calculation primitives;
- AI PAPER decision persistence and duplicate-run coordination;
- recovery-oriented state and quote handling.

The engine is a simulation and application-state component. The existence of LIVE operation tables does not mean external exchange execution is enabled.

## 7. AI PAPER

### Implemented
The reviewed `src/ai-paper.ts`:
1. validates the Telegram user identifier and stable request ID;
2. checks for an existing durable decision to prevent duplicate work;
3. verifies the AI PAPER mode and active virtual session;
4. obtains Walt contract metadata and builds a market snapshot;
5. validates market symbols, prices and volume thresholds;
6. stores a snapshot hash and retrieval timestamp;
7. claims a durable decision run with a fencing token;
8. applies global, per-user and per-minute request quotas;
9. requests structured JSON output from Gemini;
10. validates the model response and selected market;
11. persists the decision and its provenance.

### Explicit limitation
The source comment states: **“Generate and persist one AI PAPER decision. Never opens or closes positions.”** The function records an analytical decision; it does not itself execute a complete virtual position lifecycle.

Although the engine has AI PAPER account, ledger and position tables, the presence of those tables is not proof that the full autonomous signal → risk evaluation → open → monitor → close workflow is integrated and accepted.

**Assessment:** AI PAPER decision generation and durable journaling are implemented. Autonomous paper trading must be listed as in development / not yet verified end to end.

## 8. AI Companion

The reviewed source supports:
- general, learning and research modes;
- Telegram-authenticated access;
- persistent conversations and message history;
- conversation listing, retrieval and deletion;
- request status retrieval;
- per-message length limits;
- bounded conversation history and context;
- request rate limiting and quotas;
- Gemini integration;
- context assembly through a dedicated module.

The current source defines limits including 8 messages per 60-second window, 4,000 characters per message, a bounded stored history and a maximum output-token setting. These are source defaults and should be rechecked against deployment configuration.

Provider credentials, current Gemini availability, attachment behavior in the deployed Mini App, retention configuration and real user experience require runtime verification.

## 9. Walt MCP and OAuth / LIVE

### Implemented groundwork
- Walt MCP client and provider adapter.
- OAuth authorization-server metadata discovery.
- Dynamic client registration where supported.
- OAuth callback routing.
- Per-tenant OAuth state mapping.
- Token encryption/decryption using AES-GCM with tenant-specific additional authenticated data.
- Account and position read paths.
- LIVE preview/operation state and guarded API structure.

### Blocking limitations visible in source
- The grid tick explicitly pauses and blocks LIVE operation.
- `POST /api/live/close` returns HTTP 409 and states that the exact provider close schema is not confirmed; it does not modify the position.
- The API code explicitly avoids guessing a provider position identifier or invoking an unverified write operation.
- Prior engineering records identify unresolved provider-schema, accounting, risk-gate and close-path work.

**Assessment: LIVE is not available for real-money trading and is not production-ready.** Do not advertise it as enabled, tested with real funds, or capable of safely opening and closing exchange positions.

## 10. Fourteen engineering agents (A–N)

The private repository contains a GitHub Actions-based engineering-worker system. The reviewed workflow configuration includes:
- shared issue-based task queue;
- dispatch and plan-decomposition workflows;
- universal team fan-out workflow;
- queue recovery workflow;
- role-specific worker workflows;
- QA and architecture workflows;
- scheduled and event-driven triggers;
- concurrency controls designed to serialize the fourteen-worker batch and prevent overlapping claims;
- task labels for teams A–N and role categories such as backend, frontend, architect, QA, security and analyst.

The workflow explicitly describes claiming up to fourteen ready tasks from one shared queue. The fourteen workers are task-execution workers, not fourteen permanently running server processes.

### Current operating constraint
The project owner confirms that all fourteen agents were functioning correctly before the current pause. The current issue is exhaustion of the repository's included GitHub Actions execution quota, which prevents additional workflow jobs from launching. This is an execution-budget constraint, not evidence that the fourteen agent implementations are broken.

### Evidence from the reviewed commit
For commit `54d1621314a2695791a3bc835e0e2608612d2603`, GitHub reports:
- `deploy` workflow: completed with failure; the test job failed and deployment was skipped;
- universal fourteen-bot shared-queue workflow: completed with failure; the queue-claim job failed and downstream worker jobs were skipped.

The run metadata alone does not establish a code defect in the workers. The owner-reported exhausted Actions quota is the current operational explanation. No new Actions run was triggered during this audit.

## 11. Tests and CI evidence

The private repository contains 29 test-related files, including suites covering:
- API behavior and market selection;
- AI PAPER and signal generation;
- Companion and conversation persistence;
- Durable Object quota and conversation behavior;
- daily risk tick and grid strategy;
- LIVE execution guards;
- manual trading;
- OAuth encryption;
- product mode;
- risk and service risk;
- trading engine, money and positions;
- Walt integration;
- Mini App components and API contracts;
- agent-worker guard behavior.

The package exposes Vitest and TypeScript type-check commands. This audit inspected the test inventory and scripts but did not execute the tests locally. The current Actions run for the reviewed commit did not provide a green full-suite result.

**Therefore, no claim is made that all tests pass on the reviewed commit.** A buyer should request a fresh test report generated from the exact commit being transferred.

## 12. Known gaps and buyer due-diligence checklist

Before describing the product as production-ready, a buyer should:
1. Run the full Vitest suite and TypeScript type check against the pinned source commit.
2. Perform a Telegram iOS Mini App end-to-end smoke test.
3. Verify current Cloudflare deployment, bindings, migrations and secrets without disclosing secret values.
4. Demonstrate DEMO/Grid behavior and accounting with a controlled virtual account.
5. Complete and test the AI PAPER position lifecycle and risk evaluation.
6. Verify Companion provider credentials, conversation persistence and data-retention behavior.
7. Keep LIVE disabled until provider schemas, accounting, risk controls, close semantics, kill switch and independent security review are complete.
8. Restore GitHub Actions execution capacity or move the worker orchestration to a separately provisioned runner.
9. Review third-party dependency licenses, external service terms, repository history and credential-rotation requirements.
10. Confirm transfer of source code, Cloudflare configuration, Telegram bot ownership and external provider access as separate handover items.

## 13. Buyer-facing description of what is being acquired

CryptoGuru is a substantial Telegram-based crypto software project with:
- a Mini App frontend and Telegram bot integration;
- a rule-based virtual grid-trading component;
- a persistent virtual trading engine and accounting primitives;
- AI-assisted market decision generation and decision journaling;
- an AI Companion with multiple conversation modes;
- Hyperliquid market-data integration;
- Walt MCP/OAuth integration groundwork;
- a fourteen-worker GitHub Actions engineering automation system;
- a broad test inventory and modular TypeScript codebase.

The strongest demonstrated code-level value is the application architecture, DEMO/virtual-trading foundation, persistent engine, AI Companion implementation and engineering automation.

The project should **not** be represented as a proven profitable strategy, a live-money trading service, a self-custody wallet, a certified financial product, or a currently deployed system with verified uptime. Customer, revenue and performance claims require separate evidence.

---
*Prepared from a read-only review of the private source repository and the project owner's operational clarification. Last reviewed source commit: `54d1621314a2695791a3bc835e0e2608612d2603`.*
