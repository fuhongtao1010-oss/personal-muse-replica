# Muse Replica — a personal AI agent system

A self-hosted, single-user AI agent built from scratch in Python: a personal assistant with a formal task state machine, long-term memory, permission gates for every tool call, multi-agent delegation, and entry points on Telegram, the web, the API and the CLI. It runs on the owner's own hardware and servers, talks to an LLM through a configurable provider layer, and is designed so that **safety properties are structural** — enforced by the architecture and proven by tests, not by prompts.

> Status: milestones **M1–M7 and E1 delivered**. The system survived a **168-hour continuous stress test at ~99.2% task success**, and its Telegram entry point is live in daily use.

> **Public showcase repo.** This page is the architecture and verification overview of the system. The production deployment, its real memory pack, persona and all credentials run privately and are not published — by design.


## Why build this?

Off-the-shelf agent frameworks optimise for demos. This project asks a different question: *what does it take for one person to trust an agent with real work, every day, on their own machine?* The answers are engineered in:

- **A real state machine, not a loop.** Every task moves through a pure-function state calculator (states P0–P9) with an explicit transition matrix. Retries, pauses, budget blocks and wake-ups are states, not flags.
- **A hard red line between thinking and acting.** Model-layer retries (timeout / 429 / 5xx, exponential backoff + jitter, circuit breaker, per-call cost accounting) can **never** re-dispatch a tool step that has already been sent. This isolation is structural and covered by dedicated tests.
- **Permissions before tools.** Write-class tools go through an approval gateway with a global STOP control; read-only tools run freely. Approvals, stops and their reasons are first-class records (`stop_reason` carries *why a state took effect*, never input signals — a distinction enforced by its own migration and tests).
- **Memory that behaves like memory.** Layered long-term memory (pinned / long-term / working) with full-text search, write auditing, quotas, time-expression parsing and recall evaluation — imported from a portable, human-readable memory pack format.
- **Personality as config.** The agent's identity and conversational rules live in one YAML persona file, loaded every turn — behaviour changes never touch code.

## Architecture

```
entries/            Telegram bot · Web console · REST API · CLI
core/               orchestrator · state machine (P0–P9) · executor
                    approvals & STOP · memory (store/recall/writer/index)
                    model layer (timeouts, retry, circuit breaker, billing)
                    scheduler · patrol · recovery · backup (encrypted)
                    credentials & SSRF guards · persona loader
tools/              declarative tool packages (fs_*, memory_*, web_*, browser_task)
workers/            out-of-process tool worker & browser runner (supervised, socket protocol)
migrations/         versioned, idempotent SQLite migrations with mandatory pre-backup
config/             non-secret config + policy; secrets live outside the repo, always
tests/              ~100 test modules, incl. red-line, canary and acceptance suites
```

Design rules that hold across the codebase:

- **SQLite (WAL) as the single store** — 21 tables/virtual tables created up front, including step attempts, memory writes, migrations and backup jobs; snapshots are multi-versioned (`seq` / `reason` / `supersedes_id`).
- **A six-piece migrator** — version checks, idempotent scripts, a migration lock, mandatory confirmed backup before migrating, single-transaction apply with rollback, and recovery-style downgrade.
- **Event-sourced operation** — the full loop (session → task → context assembly → model → tools → write-back → state persistence) leaves an event trail for audit and replay.
- **Credential hygiene** — API keys are read only from environment variables or permission-restricted local files outside the repo; a canary-based leak scanner runs in the test suite to prove secrets never reach logs, memory or replies.

## Features

- **Task state machine** — P0–P9 lifecycle with step/attempt tracking, controlled wake-ups, orphan-run recovery and budget caps (steps / tokens / cost, accounted in integer micro-dollars) that block cleanly for a human decision instead of dying mid-task.
- **Long-term memory** — layered store with FTS index (with its own quota, independent of the memory body), audited writes, forget support, proactive capture of durable facts, and a scored recall-evaluation set.
- **Permission gateway & STOP** — per-tool risk classes, approval flows (including from Telegram), low-risk-write fast paths, and a global stop whose semantics are pinned by tests.
- **Multi-agent delegation** — sub-agents with hard concurrency limits (excess work queues, never spawns unboundedly) and isolation tests; tool execution can be offloaded to a supervised worker process over a socket protocol.
- **Scheduling & patrol** — cron-like schedules, event-triggered routines, health patrols with long-outage alerting, and maintenance windows integrated with the migration lock.
- **Multi-format ingestion** — PDF (dual-parser fallback), images (metadata + model vision), and structured parsers for common artifacts.
- **Entries everywhere** — Telegram (text + photos, approval buttons), a web console, a REST API and a CLI, all driving the same core.
- **Encrypted backups** — manifest-based backups with encryption and verified restore round-trips.

## Tech stack

Python 3.12 · asyncio · FastAPI + uvicorn · SQLite (WAL) · APScheduler · httpx · PyYAML · pypdf / PyMuPDF / Pillow (parsing only) · pytest / pytest-asyncio

The model provider is configuration, not code: the reference deployment runs a DeepSeek-family model, and the provider layer (base URL, model ID, key source) is set in `config/app.yaml`.

## Testing & verification

- **207 tests passing at M1 alone** (including a 26-case semantic-separation patch suite); the suite has since grown to ~100 test modules covering the state machine, memory, migrations, credentials, red lines and every entry point.
- **Canary hygiene scans** — planted fake credentials (clearly fake canary values) are swept for in logs, memory and outputs to prove the redaction pipeline works.
- **168-hour stress run** — ~99.2% task success over a full week of continuous operation, with keep-alive, metering and post-run audits.
- **Real-entry acceptance** — final acceptance (E1) was performed through the real Telegram entry point, not mocks.

## Quick start

```bash
pip install -r requirements.txt

# 1) Provide a model API key — it is NEVER written into the repo.
#    Either set the environment variable:
export MODEL_API_KEY="sk-..."            # your provider key here
#    …or point config at a permission-restricted file outside the repo
#    (see config/local.example.yaml and copy it to config/local.yaml,
#     which is git-ignored).

# 2) Create the schema (asks you to confirm a backup exists first)
python -m core.migrate up --confirm-backup

# 3) Run the test suite (consumes no model quota)
python -m pytest tests -q --ignore=tests/bench

# 4) Run the closed-loop demo against the real API
python scripts/demo_closed_loop.py

# 5) Serve the local API / console
python -m entries.cli serve
```

Configuration lives in `config/app.yaml` (model, concurrency, budget caps) and `config/policy.yaml` (model policy, tool risk classes). The persona in `config/persona.yaml` and the starter memory pack are examples — replace them with your own.

## Repository layout

| Path | What it is |
|---|---|
| `core/` | The agent core: orchestration, state machine, memory, model layer, security controls |
| `entries/` | Telegram bot, web console, API routes, CLI |
| `tools/` | Declarative tool packages the agent can call |
| `workers/` | Supervised out-of-process workers (tools, browser) |
| `migrations/` | Versioned SQLite migrations |
| `config/` | Non-secret configuration and policy (secrets are never committed) |
| `tests/` | Unit, red-line, canary and acceptance tests |

## Notes

This is a personal system, built for one user and published for reference. Test fixtures that look like credentials are deliberate **fake canaries** used by the leak-detection suite. Runtime data, real memory packs, real personas and all secrets live outside this repository by design.
