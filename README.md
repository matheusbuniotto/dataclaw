# DataClaw 🦀
### Crash-Resilient Autonomous Data Analyst, Skeptical Statistical Auditor & Clustered Eval Harness

[![CI](https://github.com/matheusbuniotto/dataclaw/actions/workflows/ci.yml/badge.svg)](https://github.com/matheusbuniotto/dataclaw/actions/workflows/ci.yml)
[![Runtime](https://img.shields.io/badge/runtime-Bun%20v1.2+-000000?logo=bun)](https://bun.sh)
[![TypeScript](https://img.shields.io/badge/types-TypeScript%20strict-3178C6?logo=typescript)](https://www.typescriptlang.org)
[![Pi Durable](https://img.shields.io/badge/engine-Pi%20Durable%201.3-6366F1)](https://github.com/earendil-works/pi-durable)
[![Unity Catalog](https://img.shields.io/badge/adapter-Databricks%20SQL%20MCP-FF3621?logo=databricks&logoColor=white)](docs/DATABRICKS_APPS.md)
[![License](https://img.shields.io/badge/license-Apache%202.0-10B981)](LICENSE)

**DataClaw** is an open-source, crash-resilient autonomous data analysis engine built on **Bun**, **SQLite WAL**, and **Pi Durable 1.3**. Instead of wrapping an LLM in an ephemeral chat loop, DataClaw models analytical work as **atomic state-machine sagas**, gates every claim through a **skeptical Statistical Auditor subagent**, and ships with a **clustered statistical evaluation harness** (task-level bootstrap, ICC/VIF power analysis, blind Cohen's $\kappa$ calibration, and deterministic stuck-loop detection).

It runs source-neutrally across local tabular files (CSV, TSV, JSON, JSONL via in-memory SQLite) and connects to **Databricks Unity Catalog** as a first-class read-only adapter over Managed SQL MCP, with optional Databricks Apps deployment.

---

> 🔬 **Architecture & Statistical Deep-Dive**: See [**docs/ARCHITECTURE_DOSSIER.md**](docs/ARCHITECTURE_DOSSIER.md) for the full engineering dossier, 4 real runtime bugs uncovered by synthetic fault injection, clustered statistical power analysis ($ICC = 0.150$), and blind Cohen's $\kappa$ auditor calibration.
>
> 🚀 **Databricks Apps Deployment Guide**: See [**docs/DATABRICKS_APPS.md**](docs/DATABRICKS_APPS.md) for Databricks Asset Bundle (DAB) deployment, Unity Catalog Volume persistence, and Service Principal M2M / OBO authentication.

---

## Why DataClaw?

Conventional LLM data assistants fail in production for four predictable reasons: they lose analytical state across restarts, report spurious correlations without checking sample sizes or confounders, burn tokens in unbounded SQL retry loops, and evaluate prompt changes with naive independent t-tests that underestimate variance.

| Capability | Ephemeral LLM Chatbots | Static BI Dashboards | DataClaw |
| :--- | :--- | :--- | :--- |
| **State & Crash Recovery** | Lost on refresh or restart | Static snapshots | **Pi Durable SQLite WAL sagas (`harness.resume()`)** |
| **Statistical Rigor** | P-hacking & unverified claims | Fixed aggregations | **Skeptical Auditor subagent (blind Cohen's $\kappa = 0.701$)** |
| **SQL Safety Boundary** | Prompt-only guardrails | Managed BI queries | **Code-enforced regex/keyword read-only SQL guard** |
| **Loop Prevention** | Unbounded SQL retry loops | N/A | **Deterministic stuck detector (`repeated_call`, `error_streak`, `tool_budget`)** |
| **Offline Evaluation** | Ad-hoc vibes or naive t-tests | None | **Clustered task bootstrap, SRM ($\chi^2$), ICC/VIF power gate** |
| **Data Sources** | Single connector or file upload | JDBC/ODBC | **Source-neutral engine: Local SQLite + Databricks Unity Catalog MCP (+ Genie, MLflow, `system.ai`, Federation)** |
| **Institutional Memory** | Session amnesia | Manual analyst notes | **Closed-loop versioned `PlaybookDoc` distillation** |

---

## Core Architecture

```mermaid
flowchart TD
    subgraph UI ["Web Console & CLI"]
        Console["React 19 Console (src/frontend)\nOverview · Agents · Durable Runs · Data Health · Evals"]
        Server["Bun.serve API Server (src/backend/api/server.ts)\nZero-port declarative route table (/api/*)"]
    end

    subgraph Core ["Durable Analysis & Governance Core"]
        Engine["Pi Durable 1.3 State Engine\nAnalysisWorkflowTask · AutoImprovementTask\nAnalystPlanDoc · FindingsDoc · PlaybookDoc"]
        WAL["SQLite WAL State Store\nLocal file or Unity Catalog Volume"]
        Auditor["Statistical Auditor Subagent\nN < 30 · Effect Size · Simpson's Paradox · Cohen's κ"]
        Evals["Clustered Eval & Stuck-Detection Harness\nTask Bootstrap · Power (ICC/VIF) · LangWatch Traces"]
    end

    subgraph Sources ["Source-Neutral Read-Only Data Engine (src/datasource/)"]
        Guard["Regex/Keyword Read-Only SQL Guard\nDialects: ANSI · Databricks · Snowflake · BigQuery"]
        Local["Local SQLite Adapter\nCSV · TSV · JSON · JSONL"]
        DBX["Databricks Unity Catalog Adapter\nManaged SQL MCP (/api/2.0/mcp/sql)\nGenie · system.ai · MLflow · Federation"]
    end

    Console --> Server
    Server --> Engine
    Engine --> WAL
    Engine --> Auditor
    Engine --> Evals
    Engine --> Guard
    Guard --> Local
    Guard --> DBX
```

---

## 30-Second Quickstart

### Run Locally (Local Data + Interactive Console)

```bash
# 1. Clone and install dependencies
git clone https://github.com/matheusbuniotto/dataclaw.git
cd dataclaw
bun install

# 2. Run the 5-pillar interactive CLI showcase (Durability, Auditor, Evals, Power Gate, Traces)
bun run showcase

# 3. Start the web console
bun run server
# Open http://localhost:3000/console
```

### Connect to Databricks Unity Catalog (First-Class Read-Only Adapter)

```bash
# Authenticate with Databricks CLI (browser PKCE or Service Principal M2M)
databricks auth login --profile DEFAULT

# Start the console and connect via Settings or Data Health
bun run server
```

To deploy as a serverless **Databricks App** via Databricks Asset Bundles (DAB), see [docs/DATABRICKS_APPS.md](docs/DATABRICKS_APPS.md).

---

## Core Pillars

### 1. Crash-Resilient Durable Sagas (`src/tasks/`, `src/docs/`)
- Every analysis runs as an atomic state machine (`AnalysisWorkflowTask`: Intake → Query → Audit → Memo) backed by **Pi Durable 1.3** and **SQLite WAL**.
- Durable documents (`AnalystPlanDoc`, `FindingsDoc`, `PlaybookDoc`, `AgentRosterDoc`) commit atomically; if the process crashes mid-analysis, `harness.resume()` rehydrates the exact plan and verified findings.
- `AutoImprovementTask` distills post-session telemetry and auditor pushbacks into versioned institutional playbooks (`PlaybookDoc`) injected into future prompts.

### 2. Skeptical Statistical Auditor (`src/agents/`, `evals/calibrate.ts`)
- Every analytical finding is reviewed by an independent Auditor subagent before commitment.
- Checks for underpowered sample sizes ($N < 30$), missing queries, effect sizes (Cohen's $h$), confounders, and Simpson's Paradox.
- **Blind Human Calibration**: `evals/calibrate.ts` strips auditor verdicts for blind human labeling and computes **Cohen's kappa ($\kappa = 0.701$)** with percentile bootstrap confidence intervals.

### 3. Clustered Statistical Eval Harness & Stuck Detection (`evals/`)
DataClaw avoids naive independent Bernoulli assumptions when evaluating repeated agent trials:
- **Deterministic Stuck Detector (`evals/trace.ts`)**: Flags `repeated_call` ($\ge 3$ identical tool calls), `error_streak` ($\ge 3$ consecutive errors), `tool_budget` ($> 25$ calls/turn), and `no_final_answer` without needing ground truth.
- **Clustered Bootstrap & Power Gate (`evals/stats.ts`, `evals/power.ts`)**: Resamples *tasks (clusters)* rather than individual runs, estimating intra-cluster correlation ($ICC = 0.150$), Variance Inflation Factor ($VIF = 1.60\times$), Sample Ratio Mismatch ($\chi^2$), and Minimum Detectable Effect (MDE) before shipping prompt or model changes.
- **Synthetic Fault-Injection & Illustrative Modeling**: `evals/results/scripted-report.md` demonstrates offline fault-injection benchmarking (which uncovered 4 real runtime bugs), and `evals/growth-funnel.ts` (`bun run evals:growth`) provides an **illustrative unit-economics and conversion funnel simulator** mapping trace reliability to Cost per Successful User Outcome (CPSUO) scenarios.

### 4. Source-Neutral Read-Only Data Engine & Databricks MCP Adapter (`src/datasource/`, `src/mcp/`)
- **Regex/Keyword Read-Only SQL Guard**: Every query passes through code-enforced read-only validation (`execute_sql_read_only`) across 4 SQL dialects (`ansi`, `databricks`, `snowflake`, `bigquery`), rejecting `INSERT`, `UPDATE`, `DELETE`, `DROP`, `ALTER`, and multi-statement mutations before execution.
- **Databricks Unity Catalog MCP**: Connects over streamable HTTP to `/api/2.0/mcp/sql` for sub-second schema profiling (`corr()`, `percentile_approx()`, `APPROX_COUNT_DISTINCT()`), plus optional tools for **AI/BI Genie spaces**, **Unity Catalog `system.ai` SQL functions**, **workspace MLflow eval logging**, and **Lakehouse Federation** discovery.

---

## Repository Architecture

```
dataclaw/
├── src/
│   ├── backend/                     # Server & Declarative Domain API
│   │   ├── api/server.ts            # Bun.serve HTTP server (dynamic $PORT, 0.0.0.0 binding)
│   │   ├── api/routes.ts            # Zero-port declarative /api/* route table
│   │   ├── api/databricks-api.ts    # Databricks OAuth, status, Genie, Connections & MLflow APIs
│   │   ├── api/workspace.ts         # Agent sessions, reports, and source tracking
│   │   ├── api/observability-api.ts # Eval summaries, power gate, and LangWatch traces
│   │   └── api/capabilities-api.ts  # Dynamic plugins, skills, and catalog management
│   │
│   ├── frontend/                    # Interactive Console UI (React 19 + TypeScript)
│   │   ├── pages/                   # Overview, Agents, Runs, Data Health, Capabilities, Evals, Settings
│   │   ├── components/              # Squad sidebar, workspace inspector, composer, auth, chat views
│   │   └── DurableAgentConsole.tsx  # Console shell
│   │
│   ├── datasource/                  # Source-Neutral Data Session & SQL Dialects
│   │   ├── session.ts               # Unified read-only data session registry
│   │   ├── dialects/                # ansi, databricks, snowflake, bigquery
│   │   └── providers/               # local SQLite and Databricks MCP providers
│   │
│   ├── adapters/                    # Execution Adapters
│   │   ├── databricks-adapter.ts    # Unity Catalog SQL MCP adapter (regex/keyword read-only guard)
│   │   └── sqlite-adapter.ts        # Local CSV/TSV/JSON/JSONL/SQLite engine
│   │
│   ├── mcp/                         # Databricks Platform Clients
│   │   ├── mcp-sql-client.ts        # Streamable HTTP MCP JSON-RPC client
│   │   ├── databricks-oauth.ts      # Browser PKCE & Service Principal M2M OAuth
│   │   ├── databricks-genie.ts      # AI/BI Genie spaces client
│   │   ├── databricks-mlflow.ts     # MLflow experiments, runs, and eval scores client
│   │   ├── databricks-system-ai.ts  # Unity Catalog system.ai functions client
│   │   └── databricks-connections.ts# Lakehouse Federation connections discovery
│   │
│   ├── tools/                       # Replayable Pi Durable Agent Tools
│   │   ├── datasource-tools.ts      # Source-neutral profiling, discovery, and read-only SQL tools
│   │   ├── analyst-tools.ts         # Plan, finding, and auditor review tools
│   │   ├── databricks-features-tools.ts # Genie, system.ai, MLflow & Federation tools
│   │   ├── agent-tools.ts           # Specialist creation, delegation, and inspection
│   │   └── feature-tools.ts         # Runtime skill & plugin management
│   │
│   ├── docs/                        # Durable Document Schemas (defineDoc)
│   │   ├── plan.ts                  # AnalystPlanDoc (active goal, hypotheses)
│   │   ├── findings.ts              # FindingsDoc (verified insights & audit verdicts)
│   │   ├── playbook.ts              # PlaybookDoc (versioned heuristics & rules)
│   │   └── agents.ts                # AgentRosterDoc (specialist profiles & delegated runs)
│   │
│   ├── tasks/                       # State Machine Sagas (defineTask)
│   │   ├── analysis-workflow.ts     # AnalysisWorkflowTask (Intake -> Query -> Audit -> Memo)
│   │   └── auto-improvement.ts      # AutoImprovementTask (Feedback -> Distill -> Upgrade)
│   │
│   └── observability/               # OpenTelemetry-compatible LangWatch tracer & logger
│
├── evals/                           # Clustered Statistical Eval Harness & Illustrative Models
│   ├── run.ts                       # Episode runner (offline scripted & live model modes)
│   ├── stats.ts                     # Cluster bootstrap, Wilson/Newcombe CIs, SRM, Cohen's h & κ
│   ├── power.ts                     # ICC, VIF/Design Effect, and MDE shipping gate
│   ├── trace.ts                     # Deterministic stuck-loop & error-streak detector
│   ├── calibrate.ts                 # Blind human labeling export & Cohen's κ scorer
│   └── growth-funnel.ts             # Illustrative funnel & CPSUO sensitivity simulator
│
├── deploy/databricks/               # Optional Databricks Apps deployment scripts
├── app.yaml                         # Databricks Apps runtime manifest
├── databricks.yml                   # Databricks Asset Bundle (DAB) declaration
└── tests/                           # Unit & integration test suite (CI verified)
```

---

## Verification & Testing

```bash
# 1. Typecheck entire codebase
bun run typecheck

# 2. Run unit and integration test suite
bun test

# 3. Run offline evaluation & statistical power checks
bun run evals
bun run evals:power

# 4. Run 5-pillar interactive showcase
bun run showcase
```

---

## License

Licensed under the [Apache-2.0 License](LICENSE). Contributions and PRs welcome!
