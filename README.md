# RAPTOR: an AI trading agent where the model proposes and code decides

RAPTOR is an autonomous trading agent I am building for my own brokerage account. It researches the market every day, manages a long-term core of index funds, picks individual stocks when it finds strong prospects, and reports to me twice a day. It is built to prove itself on fake money before it touches real money.

This repository is a case study. The source code is in a private repository, which I am happy to walk through on request.

> **Status, plainly.** RAPTOR is in development and runs against a paper (simulated) account only. No phase has passed its acceptance checks yet, and there are no trading results to report. This page describes how it is built, not how it has performed. It is an engineering project, not financial advice.

| | |
|---|---|
| Stack | Python 3.12, FastAPI, PostgreSQL 16, Docker Compose, Claude API |
| Models | Claude Opus 5.5 (proposals, thesis re-checks), Claude Haiku 5.5 (triage) |
| Size | 18.5K lines of application code, 18.9K lines of tests in 63 test files |
| Tests | 1,085 passing, run against a real PostgreSQL database |
| CI | GitHub Actions on every push: ruff, mypy (strict), pytest |
| Record | 225 numbered design decisions, 84 tracked placeholders |

Figures as of December 16, 2026.

## The core rule

The language model never places an order.

Claude reads the day's research and the current portfolio, then writes a structured **proposal**: instrument, side, size, a written thesis, the evidence it cites, a confidence level, and the condition that would prove the thesis wrong. Deterministic Python code, the **risk gate**, checks that proposal against hard limits and either rejects it or passes it to a broker adapter.

No prompt, news article or model output can raise a limit or skip the gate.

```mermaid
flowchart LR
    R[Research<br/>news, SEC filings, macro data] --> B[Brain<br/>Claude API]
    P[Portfolio and ledger] --> B
    B -->|structured proposal| G{Risk gate<br/>12 deterministic rules}
    G -->|rejected, reason stored| A[(Audit trail<br/>PostgreSQL)]
    G -->|approved, decision stored| X[Order sender]
    K[Kill switch<br/>3 levels] -.checked.-> G
    K -.checked.-> X
    X --> BR[Broker adapter<br/>paper account only]
    BR --> A
    A --> D[Dashboard and<br/>phone alerts]
```

## Architecture

Three layers:

1. **Scheduled jobs, no AI.** APScheduler jobs on an explicit Pacific time zone pull market data, collect research, snapshot the portfolio, reconcile the ledger against the broker, measure drawdown and send the daily reports. Risk checks and the kill switch make zero model calls, so they keep working during an API outage. A test fails the build if that code ever imports the model client.
2. **The brain.** A Claude API loop. Claude Haiku 5.5 handles triage. Claude Opus 5.5 writes proposals and re-checks the thesis behind every held stock. Each run has step, time and daily token limits, and every model call is traced in self-hosted Langfuse.
3. **Risk gate and execution.** Validates each proposal, stores the decision with every rule's result, and routes approved orders to the broker.

Every outside system sits behind a small interface (`Broker`, `MarketData`, `ResearchSource`, `Notifier`), so swapping a broker never touches strategy code. Research comes from Alpaca news, SEC EDGAR filings and FRED macro data.

The service is reachable only over a private Tailscale network. The control API uses two tokens: one that can read, one that can act. Anything that lets RAPTOR do more needs my own tap with a confirm step. No AI can approve a trade, resume trading or change a setting.

## The risk gate

Twelve rules run on every proposal. Every result, pass or fail, is stored for the audit trail.

| Rule | What it refuses |
|---|---|
| Not paused | Anything the kill switch currently blocks |
| Simulation mode | Any order outside simulation |
| Sleeve enabled | Trading a part of the portfolio that is switched off |
| Settings present | Trading when a setting the rule needs has no value |
| Instrument | Instruments that are not allowed or not approved |
| Order shape | Order types and sizes outside the allowed list |
| Market hours | Orders outside regular hours |
| Fresh price | Trading on a price more than 5 minutes old |
| No short selling | Selling more than is held |
| Cash and reserve | Buys the account cannot pay for |
| Position limits | More than 5% of the portfolio in one stock, or more than 15 stocks |
| Sleeve allocation | Pushing index funds or stocks past their share of the portfolio |

Two design choices matter more than any single rule:

- **A setting has no built-in default.** If one is missing, RAPTOR refuses to trade that part of the portfolio. There is no "sensible fallback" to be wrong.
- **Settings change only by a command on the server, never through the API.** Every change is kept with the old value, the new value, who made it, when and why.

## The real-money lock

The mode defaults to simulation. In simulation the live broker adapter cannot be constructed: the factory calls a guard that always raises, and there is no live broker class for it to return.

Opening the lock requires the simulation gates recorded as passed, independent outside reviews signed off, and my own sign-off recorded in the database. None of those exist yet, so the lock is closed.

Tests enforce the structure, not only the behavior:

- Only the execution module may call a broker's submit method, and it requires a stored, approved risk decision.
- Only the broker factory may construct a broker.
- No live trading endpoint appears anywhere in the application code.
- Live mode is refused from the environment, when passed directly, and for unknown values.

## Stopping safely

The kill switch has three levels and is checked in three places: the daily routine, the risk gate and the order sender.

| Level | Trips when | What still runs |
|---|---|---|
| New picks paused | Stock picks have lost 6% of the portfolio from their best | Exits and index-fund rebalancing |
| Buying paused | 20% drawdown from peak, my "pause", or a cash difference between the ledger and the broker | Exit rules can still sell |
| Everything stopped | My "kill", or any difference in shares between the ledger and the broker | Nothing |

Only I can lift a stop. Resuming after a share difference compares the ledger with the account again first. Running out of the daily AI budget stops the AI work until the next day; it never weakens a safety check.

RAPTOR keeps its own ledger of every order and fill and compares it with the broker every day. Corrections go through a repair command that records who made them and why, and they are listed in the report I sign before any promotion to real money.

## Treating outside text as data

News and filings are untrusted input. They are wrapped and declared as data in the system prompt, but the design assumes prompt injection sometimes works.

So the tests assume a model that has been completely fooled, and check what the code still allows: a planted instruction cannot add a stock, a sale or an order; a fake press release cannot stand in for the signals that code computes itself; a verdict that cites research the model was never shown is thrown out.

A second harness is built to ask the real model the same questions with and without a planted instruction, and to require identical decisions across repeated runs. It has not been run yet.

## How it is built

I wrote the plan and made the decisions. Claude Code, Anthropic's coding agent, wrote the code under them. Three mechanisms keep that honest and reviewable:

- **A decision log.** 225 numbered decisions, each labeled as stated by me, chosen by me, or proposed and unconfirmed. The agent may not invent a value for anything unconfirmed: the setting stays unset and the code refuses to act until I answer.
- **A placeholder register.** Anything standing in for a real value or an unverified service has an ID. A test checks that every placeholder comment in the code matches the register.
- **Docs that cannot drift.** Tests check that the decision list, the placeholder register and the status page agree with each other.

Before any real money, the plan requires independent outside reviews of the code and a security test.

## Tests and CI

- 1,085 tests, run against a real PostgreSQL 16 database, not a mock.
- GitHub Actions on every push: `ruff`, `mypy` in strict mode, `pytest`.
- The backup tests run the real encryption tool and the real `pg_dump`.
- Architecture tests read the source tree and fail on a forbidden call path.

## What is next

The paper account starts its three-month simulation clock once the server checks are done. A track passes on reliability, not on returns: RAPTOR ran every market day, every order has a stored proposal and risk decision, and the ledger matched the broker every day.

The number I most want from it: how often the risk gate overrode the model, and how the model's picks did against simply holding the index funds.

## About

Built by Alec Dino. [dinoa.dev](https://dinoa.dev) · [github.com/dinoa7](https://github.com/dinoa7)
