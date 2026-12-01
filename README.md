# AI Researcher

**Corrective RAG agent that answers questions about Brazilian listed companies with cited, dated financial data, and never gives investment advice.**

[Português](README.pt-BR.md) · **Live demo:** [ai-researcher-tino.web.app](https://ai-researcher-tino.web.app) · [Engineering log](docs/decisoes-e-achados.md)

![CI](https://github.com/TinoMatos/ai-researcher/actions/workflows/deploy.yml/badge.svg)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178c6)
![LangGraph.js](https://img.shields.io/badge/LangGraph.js-agent-1c3c3c)
![Angular](https://img.shields.io/badge/Angular-22-dd0031)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-Cloud%20Run%20%C2%B7%20Vertex%20AI-4285f4)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

![AI Researcher chat with citation panel and live pipeline](docs/images/chat-demo.png)

> ⚠️ **It informs, it never recommends.** Securities advice is a regulated activity in Brazil (CVM). No answer suggests buying, selling or holding a position, and every answer cites its source and reporting date. This is enforced **in code** (`packages/agent/src/answer/format-resposta.ts`) and covered by a mandatory test, not only by a prompt instruction.

## What it does

A chat assistant over a vector index of quarterly financials (revenue, net income, margin, operating cash flow) for 20 companies listed on B3, collected directly from the official CVM ITR/DFP open-data filings.

For each question the agent:

1. **retrieves** similar documents from Postgres + pgvector,
2. **grades** whether the retrieved context is enough to answer,
3. falls back to **web search** when it isn't, persisting the enrichment with a TTL so the next question benefits,
4. **answers** with deduplicated citations (source + reporting date) and a code-level filter for recommendation language.

The corpus holds numbers only, so qualitative questions (news, guidance, market sentiment) deliberately take the web-search path. That is how the corrective loop proves itself.

## Highlights

| Area | What's in place |
|---|---|
| **Agent** | LangGraph.js graph with a conditional edge and an iteration guard (`MAX_ITERATIONS = 2`); every node gets its LLM/network clients by injection, so the whole graph is testable with fakes |
| **Data pipeline** | Deterministic collector for CVM open data, sector-aware account mapping (banks use a different chart of accounts), template-generated paragraphs (no LLM in the corpus) |
| **Streaming** | `POST /api/chat` streams one SSE event per graph node; the Angular UI shows a live pipeline panel that keeps loop iterations visible |
| **MCP** | `perguntar` tool exposed over stdio (`claude mcp add`) and Streamable HTTP, standalone or as a gateway at `/api/mcp` |
| **Resilience** | Timeout, retry and circuit breaker on the search provider; graceful degradation end to end; errors as `application/problem+json` |
| **Cost control** | Rate limiting and a daily token budget, each returning a typed 429 |
| **Observability** | Langfuse traces with one generation per node (model, tokens, cost); Prometheus `/api/metrics` with exact LLM cost per node; RED dashboard and abuse alert in Grafana Cloud, provisioned from files |
| **Delivery** | GitHub Actions → Cloud Run **canary** (0% traffic, healthcheck, then promote) + Firebase Hosting; keyless auth via Workload Identity Federation; one-command rollback |
| **Quality gates** | 222 unit tests (Vitest), Playwright E2E in CI with a fully offline `DEMO=true` mode, and `pnpm capstone:check`, which audits a production URL from the outside |

## Architecture

```mermaid
flowchart TB
    subgraph client["Client"]
        web["Angular 22<br/>(Firebase Hosting)"]
    end

    subgraph run["Cloud Run — Fastify"]
        api["POST /api/chat<br/>(SSE streaming)"]
        agentGraph["Agent graph<br/>(LangGraph.js)"]
        mcp["/api/mcp<br/>(MCP gateway)"]
    end

    subgraph gcp["Google Cloud"]
        vertex["Vertex AI<br/>grade · answer · embeddings"]
        sql["Cloud SQL<br/>Postgres + pgvector"]
        secrets["Secret Manager"]
    end

    subgraph external["External services"]
        search["Serper<br/>(web search)"]
        langfuse["Langfuse Cloud<br/>(per-node traces)"]
        grafana["Grafana Cloud<br/>(metrics + alert)"]
    end

    web -- "SSE" --> api
    api --> agentGraph
    mcp --> agentGraph
    agentGraph --> vertex
    agentGraph --> sql
    agentGraph -. "insufficient context" .-> search
    api -.-> langfuse
    api -.-> grafana
    secrets -.-> api

    classDef external fill:#f5f5f5,stroke:#999,color:#333
    class search,langfuse,grafana external
```

### The agent graph (corrective RAG)

```mermaid
flowchart LR
    start(["start"]) --> retrieve["retrieve<br/>vector search (pgvector)"]
    retrieve --> grade["grade<br/>is the context enough?"]
    grade -- "yes, or<br/>2nd iteration" --> answer["answer<br/>cite source + date<br/>filter recommendations"]
    grade -- "no" --> webSearch["webSearch<br/>search + upsert with TTL"]
    webSearch --> retrieve
    answer --> done(["end"])
```

### Canary deploy

```mermaid
flowchart LR
    push(["push to main"]) --> test["test<br/>build · unit · lint · E2E"]
    test --> build["build + push<br/>image"]
    build --> canary["Cloud Run deploy<br/>0% traffic, canary tag"]
    canary --> health{"healthcheck<br/>/api/health"}
    health -- "pass" --> promote["update-traffic<br/>100% to new revision"]
    health -- "fail" --> stop(["stop here —<br/>previous revision<br/>keeps 100%"])
    promote --> web["Firebase Hosting deploy"]
```

## Tech stack

| Layer | Technology |
|---|---|
| Monorepo | pnpm workspaces + Turborepo |
| API | Fastify + TypeScript (strict), zod at every boundary |
| Orchestration | LangGraph.js |
| LLMs & embeddings | Vertex AI (`gemini-3.5-flash-lite` for grading, `gemini-3.6-flash` for answers, `gemini-embedding-001`), via LangChain.js, all set by env var |
| Database | Postgres 16 + pgvector (Cloud SQL) |
| Frontend | Angular 22 (standalone, signals, `resource()`) |
| Tools | Model Context Protocol (stdio + Streamable HTTP) |
| Tests | Vitest + Playwright |
| Observability | Langfuse, OpenTelemetry, Prometheus, Grafana Cloud |
| Infra | Cloud Run, Firebase Hosting, Artifact Registry, Secret Manager, Workload Identity Federation |

## Run it locally

**Zero-credential mode.** The whole graph runs on deterministic fixtures, with no Postgres and no GCP:

```bash
nvm use            # Node >= 24.15
corepack enable    # pnpm 11
pnpm install
pnpm build
DEMO=true pnpm --filter @hero/api start   # API on :3000
pnpm --filter @hero/web start           # UI on :4200, proxying /api
```

**Full mode** (real Vertex AI and local Postgres; needs a GCP project, see [`infra/README.md`](infra/README.md)):

```bash
docker compose up -d   # Postgres + pgvector
pnpm db:migrate
pnpm seed              # indexes the versioned CVM corpus (80 documents)
pnpm dev               # api :3000 + web :4200
```

```bash
pnpm test                          # unit tests
pnpm test:e2e                      # Playwright
pnpm lint                          # ESLint + Prettier
pnpm capstone:check --url <url>    # audits a deployment from the outside
```

## Repository layout

```text
apps/
  api/          Fastify: routes, SSE, rate limit, metrics, MCP gateway
  web/          Angular chat UI with live graph panel
packages/
  agent/        graph, nodes, prompts, providers, observability
  mcp-server/   MCP tools (stdio + Streamable HTTP)
  contracts/    shared zod schemas
  corpus/       CVM collection, normalization, paragraph templates
infra/          Dockerfiles, GCP provisioning, Grafana dashboard + alert
evals/          27-question dataset (corpus hit, web fallback, guardrail)
scripts/        capstone:check, rollback, destroy, load test
docs/           plan, task breakdown, engineering log, UI prototype
```

## Engineering notes

Some of the more interesting problems, all documented in the [engineering log](docs/decisoes-e-achados.md):

- **Explicit LangChain callbacks silently broke tracing.** Passing `{ callbacks }` inside a node replaced the ambient callback manager that LangGraph propagates through `AsyncLocalStorage`, so Langfuse generations disappeared without any error. Metrics callbacks now attach only at the graph call site.
- **OpenTelemetry metrics bind early, traces bind late.** A histogram created at module load stayed attached to the no-op provider forever, so the dashboard showed no data and no error. Fixed by creating instruments after registration.
- **A guardrail check that failed when the guardrail worked.** The refusal text itself contained "recomendamos"; the production check now ignores negated verbs.
- **Canary on a service that doesn't exist yet.** `--no-traffic` is rejected when Cloud Run creates a service, which surfaced only during a full destroy-and-rebuild of production. The workflow now detects the first deploy.

## Credits

This project is the reference implementation of the **Capstone module of the AI-Native Engineering graduate program at UniPDS**, originally authored by Alvaro Camillo Neto (the full commit history is preserved). I deployed and operate it on my own Google Cloud account as my capstone, and maintain this fork. Released under the [MIT License](LICENSE).
