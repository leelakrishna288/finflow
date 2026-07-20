# FinFlow

**Real-time payment processing platform with an agentic AI fraud-investigation service.**

![Java](https://img.shields.io/badge/Java-21-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3-brightgreen)
![Python](https://img.shields.io/badge/Python-3.12-blue)
![LangGraph](https://img.shields.io/badge/LangGraph-Agent-purple)
![MCP](https://img.shields.io/badge/MCP-Tools-black)
![Kafka](https://img.shields.io/badge/Kafka-KRaft-231F20)
![License](https://img.shields.io/badge/License-MIT-yellow)
![Status](https://img.shields.io/badge/Status-In%20Development-red)

---

## What is this?

FinFlow is a distributed payment platform that solves the fraud-operations triad every
real payment processor faces:

1. **Correctness under concurrency** — a double-entry ledger where money is never
   created, destroyed, or double-spent, enforced by idempotency keys, database
   constraints, optimistic locking, and the transactional outbox pattern.
2. **Real-time fraud detection** — a deterministic rules tier (velocity, amount
   anomaly, payee risk) scores every transaction in-line using Redis, holding
   suspicious payments *before* settlement. No LLM sits in the synchronous
   payment path — by design (see ADR-011).
3. **Investigation cost** — an autonomous **AI Fraud Investigation Agent**
   (Python, LangGraph) triages flagged transactions asynchronously: it plans an
   investigation, gathers evidence by calling tools over **MCP** (Model Context
   Protocol), retrieves fraud-policy sections via **RAG** (pgvector), and produces
   a structured, policy-cited verdict for a human analyst to act on.

## Architecture at a glance

```
Next.js UI ──► API Gateway ──► Identity │ Payment │ Fraud   (Java 21 / Spring Boot 3)
                                            │ outbox    │
                                          ══ Kafka (KRaft) ══
                                            │            │
                                  Notification Svc   AI Investigation Svc (Python)
                                  (virtual threads)  LangGraph ◄─MCP─► MCP Server
                                                     RAG: pgvector + Ollama (local LLM)
                        PostgreSQL 16 (+pgvector) · Redis 7
```

Full diagrams: [`docs/diagrams/`](docs/diagrams/) · Architecture:
[`docs/architecture.md`](docs/architecture.md) · Decisions: [`docs/adr/`](docs/adr/)

## Quickstart

Prerequisites: Docker (Compose v2), ~16 GB RAM recommended (8 GB works with the
small-model profile — see below), ports 5432/6379/9092/8080-8091/11434/3000 free.

```bash
./scripts/check-prereqs.sh   # verifies Docker, RAM, free ports
./scripts/dev-up.sh          # infra up → healthy → pull LLM models → migrate → seed
./scripts/demo-fraud-flow.sh # fire a velocity burst, watch the agent investigate
```

Demo logins (seeded): `customer@finflow.dev` / `analyst@finflow.dev` /
`admin@finflow.dev` — passwords in `scripts/seed-data.sh`.

**Low-RAM machines:** set `OLLAMA_MODEL=qwen2.5:3b-instruct` in `.env`.
Verdict quality degrades with smaller models; the architecture is identical.
A GitHub Codespaces fallback is documented in `docs/deployment.md`.

## Honest scope notes

- Bank/card-network integration, multi-currency FX, and trained ML models are
  **out of scope** — the fraud tier is rules + statistics and is described as such.
- The agent **recommends**; a human analyst always executes APPROVE/BLOCK.
  Auto-resolution exists behind a flag, disabled by default (ADR-011).
- The RAG corpus is 8 policy documents — demonstrative at this size; the
  architecture is what scales.
- Kubernetes manifests (`infra/k8s/`) are a deployment artifact with a `kind`
  demo script; day-to-day development uses Docker Compose (ADR-012).

## Build status

| Milestone | Tag | Status |
|---|---|---|
| Scaffold + infra | v0.1.0 | 🔨 in progress |
| Identity + Gateway | v0.2.0 | ⬜ |
| Payments + ledger | v0.3.0 | ⬜ |
| Fraud pipeline | v0.4.0 | ⬜ |
| AI investigation | v0.5.0 | ⬜ |
| Frontend | v0.6.0 | ⬜ |
| Reviewed release | v1.0.0 | ⬜ |

Progress log: [`docs/progress.md`](docs/progress.md)

## Documentation

[Developer guide](docs/developer-guide.md) · [Security](docs/security.md) ·
[Scaling](docs/scaling.md) · [Deployment](docs/deployment.md) ·
[Learning guide](docs/learning-guide.md) · [Interview guide](docs/interview-guide.md)

## License

[MIT](LICENSE)
