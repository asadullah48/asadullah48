<img src="assets/banner.svg" alt="Asadullah Shafique — Agentic AI Systems Engineer" width="100%" />

<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=2800&pause=1100&color=00E5FF&center=true&vCenter=true&width=760&height=52&lines=Engineering+AI+systems+that+actually+ship;Deterministic+routing+%C2%B7+Governed+tools+%C2%B7+Auditable+runs;Harness+%C3%97+Loop+%C3%97+Graph;Turn+AI+into+reliable+business+capacity)](https://asadullahshafique-devunity.vercel.app/)

<br/>

[![Portfolio](https://img.shields.io/badge/EXPLORE_PORTFOLIO-00E5FF?style=for-the-badge&logo=vercel&logoColor=071014)](https://asadullahshafique-devunity.vercel.app)
[![LinkedIn](https://img.shields.io/badge/CONNECT-7C3AED?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/asadullah-shafique-a00679325)
[![Repositories](https://img.shields.io/badge/INSPECT_SYSTEMS-161B22?style=for-the-badge&logo=github&logoColor=white)](https://github.com/asadullah48?tab=repositories)

<br/>

![Orchestration](https://img.shields.io/badge/ORCHESTRATION-41_TESTS-00E5FF?style=flat-square&labelColor=161B22)
![Interoperability](https://img.shields.io/badge/MCP_%C3%97_A2A-65_TESTS-8B5CF6?style=flat-square&labelColor=161B22)
![Guardrails](https://img.shields.io/badge/GUARDRAILS-42_TESTS-22C55E?style=flat-square&labelColor=161B22)
![Focus](https://img.shields.io/badge/FOCUS-AGENTIC_AI-F59E0B?style=flat-square&labelColor=161B22)

`Agent Orchestration` · `MCP` · `A2A` · `Guardrails` · `Evaluation` · `Kubernetes`

</div>

---

## What I build

I design agentic systems around a simple engineering principle:

> A model generates intelligence. The system determines whether that intelligence can be trusted.

My work connects **AI engineering, full-stack systems, cloud-native infrastructure, and real business operations**. I focus on the parts that make agents useful beyond a demo: deterministic routing, governed tool access, typed state, evaluation, fallbacks, observability, and human approval boundaries.

Through the **Panaversity hackathon series (H0 to H5)**, I evolved a file watcher into an event-driven, Kubernetes-orchestrated agent platform.

I also lead **Texcot Embroidery Sourcing House**, which gives me direct experience with production, inventory, orders, customers, deadlines, and the realities software must survive outside the codebase.

---

## Ask your AI about me

My portfolio is also a live **MCP server**. Add it to Claude Code, then ask about my skills, projects, or how to reach me:

```bash
claude mcp add --transport http asadullah-portfolio https://asadullahshafique-devunity.onrender.com/mcp/server
```

Six read-only tools, served over Streamable HTTP. In Claude on desktop or the web, add the same URL as a custom connector. It runs on a free tier that sleeps, so the first request can take about a minute. [Setup and source →](https://asadullahshafique-devunity.vercel.app/#connect-mcp)

---

## Verified engineering evidence

Every claim below links to inspectable source code or a live system.

| Discipline | Evidence | Inspect |
|---|---:|---|
| Deterministic orchestration | **41 tests · 0 API keys** | [OrchestratorX tests](https://github.com/asadullah48/orchestratorx/tree/main/tests) |
| MCP × A2A interoperability | **65 tests · protocol-level transport** | [ProtoBridge protocols](https://github.com/asadullah48/protobridge/tree/main/src/protobridge/protocols) |
| Deterministic guardrails | **42 tests · 3 compliance domains** | [GuardrailAI controls](https://github.com/asadullah48/guardrailai/tree/main/guardrailai/guardrails) |
| Portfolio agent runtime | **Typed routes · tools · fallbacks** | [Source](https://github.com/asadullah48/asadullahshafique_devunity) · [Live](https://asadullahshafique-devunity.vercel.app/) |
| Live MCP server | **6 read-only tools · Streamable HTTP** | [Server](https://github.com/asadullah48/asadullahshafique_devunity/blob/main/backend/mcp_server.py) · [Connect](https://asadullahshafique-devunity.vercel.app/#connect-mcp) |
| Portfolio service tests | **49 tests · blocking CI gate** | [Tests](https://github.com/asadullah48/asadullahshafique_devunity/tree/main/backend/tests) |

> Test counts verified 21 Oct 2026 on main: OrchestratorX 1ca950a, ProtoBridge 3449d8d, GuardrailAI 69dd5d9, portfolio 6bd3c45.

<details>
<summary>Test rerun commands (run from each repository root)</summary>

- **OrchestratorX**: `pytest -q`
- **ProtoBridge**: `uv run --extra dev pytest -q`
- **GuardrailAI**: `pytest -q`
- **Portfolio backend**: `cd backend && python -m pytest` (PowerShell: `cd backend; python -m pytest`)
- **Portfolio leads tests**: `npm run test:leads`

Rerun these commands before updating any test count or date.

</details>

---

## Flagship agentic systems

<table>
<tr>
<td width="33%" valign="top">

### [OrchestratorX](https://github.com/asadullah48/orchestratorx)

**Deterministic multi-agent orchestration**

A supervisor-pattern framework that keeps routing in typed state and plain Python. Required specialists, termination, failure handling, and audit traces are enforced as testable invariants.

`LangGraph` `Pydantic` `FastAPI` `pytest`

</td>
<td width="33%" valign="top">

### [ProtoBridge](https://github.com/asadullah48/protobridge)

**MCP × A2A interoperability**

A governed protocol layer implementing real JSON-RPC over MCP stdio and A2A HTTP while preserving identity, sensitivity, and correlation context across boundaries.

`MCP` `A2A` `JSON-RPC` `Python`

</td>
<td width="33%" valign="top">

### [GuardrailAI](https://github.com/asadullah48/guardrailai)

**Deterministic agent governance**

Pre-flight controls, bounded execution, post-flight enforcement, circuit breakers, and SHA-256 hash-chained audit records around probabilistic agents.

`Guardrails` `Circuit Breakers` `Auditability`

</td>
</tr>
</table>

[**Read the full architecture case studies →**](https://asadullahshafique-devunity.vercel.app/#flagship-case-studies)

---

## Harness × Loop × Graph

| Layer | Engineering question | What I implement |
|---|---|---|
| **Harness** | What can the agent see and do? | Scoped tools, memory, permissions, typed state, protocol boundaries |
| **Loop** | How does the system know the work is correct? | Evidence, trace assertions, evaluations, retries, verification |
| **Graph** | Who acts next, and what happens on failure? | Deterministic routing, approvals, termination, fallback paths |

**Model → Harness → Loop → Graph → Tools & Protocols → Guardrails → Evaluation → Observability**

---

## Agent system architecture

<div align="center">

> One governed request path—from intent to verified, auditable execution.

</div>

```mermaid
flowchart TD
    A["Request"] --> B["Input guardrails"]
    B --> C["Supervisor"]
    C --> D["Specialist agents"]
    D --> E["Governed tools"]
    E --> F["Observation"]
    F --> G{"Verified?"}
    G -->|Retry or fallback| C
    G -->|Pass| H["Audited result"]

    C -. typed route .-> I["Shared state"]
    D -. evidence .-> I
    E -. tool calls .-> I
    I --> H
```

| Control | Engineering guarantee |
|---|---|
| **Supervisor routing** | One deterministic decision point controls every handoff |
| **Guardrails** | Policy checks run before and after probabilistic execution |
| **Verification loop** | Evidence—not confidence—decides whether work passes |
| **Typed shared state** | Routes, observations, tool calls, and failures remain inspectable |
| **Audit result** | The final response can be traced back to the execution path |

<div align="center">

[**Inspect the interactive nine-stage agent trace →**](https://asadullahshafique-devunity.vercel.app/#agent-trace)

</div>

---

## Selected systems

| System | Outcome | Evidence |
|---|---|---|
| [Agentic OS Portfolio](https://asadullahshafique-devunity.vercel.app/) | A portfolio that exposes its architecture, agent runtime, trace model, and source evidence | [Repository](https://github.com/asadullah48/asadullahshafique_devunity) |
| [Agent Failure Atlas](https://github.com/asadullah48/agent-failure-atlas) | Deterministic synthetic simulation of a duplicate-purchase failure after a lost response, repaired by reconciling before retrying with a stable operation ID (static recording; no live model or real purchases) | [Repository](https://github.com/asadullah48/agent-failure-atlas) |
| [Muraqib](https://github.com/asadullah48/muraqib) | Synthetic invoice-exception workflow where an agent investigates and proposes while a deterministic commit gate controls protected actions and records evidence | [Repository](https://github.com/asadullah48/muraqib) |
| [Textile ERP Platform](https://github.com/asadullah48/textile-erp-platform) | Multi-tenant fabric inventory SaaS with PostgreSQL row-level security | [Repository](https://github.com/asadullah48/textile-erp-platform) |
| [CMT Stitching System](https://github.com/asadullah48/cmt-stitching-system) | Garment production management: orders through dispatch, bills generated on dispatch, party ledgers with oldest-first payment allocation | [Repository](https://github.com/asadullah48/cmt-stitching-system) |
| [Hackathon Completion Engine](https://github.com/asadullah48/hackathon-completion-engine) | Event-driven AI platform using FastAPI, Kafka, Dapr, Kubernetes, and safety middleware | [Repository](https://github.com/asadullah48/hackathon-completion-engine) |
| [Agentic Reference Platforms](https://github.com/asadullah48?tab=repositories) | Open-source domain implementations with agent architectures, gateways, and test suites | [Explore GitHub](https://github.com/asadullah48?tab=repositories) |

---

## Claude Academy course badges

Completion badges from Claude Academy, Anthropic's learning platform. Each course title links to its public verification page.

- [AI Fluency: Framework and foundations](https://academy.claude.com/verify/20a54be8bbdcfa54f1ffee06f6c45082)
- [Introduction to Claude Cowork](https://academy.claude.com/verify/e14c137e39659a99fb79e7afc1394c09)
- [Claude Code 101](https://academy.claude.com/verify/64b43e3f91ee11516e562d2c35801e3a)
- [AI Fluency for builders](https://academy.claude.com/verify/2cfb8dd802a841177aba39028ef6cf4e)
- [AI capabilities and limitations](https://academy.claude.com/verify/e5f7a0e1a35e7d3e6626241402d556be)
- [Claude 101](https://academy.claude.com/verify/6d808a4f90c00a98b326959280f5c280)
- [Claude Code in action](https://academy.claude.com/verify/f8192381a00c3d85b011b7cd94673286)
- [Introduction to Model Context Protocol](https://academy.claude.com/verify/881db997d7957558e2d108c9ab9d174e)

---

## Engineering stack

```text
AI systems       Agent orchestration · MCP · A2A · RAG · evaluation · guardrails
Backend          Python · FastAPI · Pydantic · async services
Frontend         TypeScript · Next.js · React · Tailwind CSS · shadcn/ui
Data             PostgreSQL · Redis · vector databases
Infrastructure   Docker · Kubernetes · Dapr · Kafka · GitHub Actions
Observability    OpenTelemetry · Prometheus · Grafana · Jaeger · Loki
Method           Specification-first · evidence-driven · human-governed
```

---

## Current direction

I am building toward **AI operating systems that turn AI into business capacity**: supervised agents with durable context, governed tools, deterministic progression, auditable decisions, and clear human approval gates.

The goal is not more isolated prompts. It is reliable systems that help small teams research, prepare, execute, verify, and report work at greater scale.

## Engineering activity

<div align="center">

<img src="https://github-readme-activity-graph.vercel.app/graph?username=asadullah48&theme=react-dark&hide_border=true&area=true&bg_color=0D1117&color=00E5FF&line=8B5CF6&point=FFFFFF&area_color=7C3AED&custom_title=Engineering%20Activity" width="100%" alt="Asadullah Shafique engineering activity graph" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/asadullah48/asadullah48/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/asadullah48/asadullah48/output/github-snake.svg" />
  <img alt="Contribution activity animation" src="https://raw.githubusercontent.com/asadullah48/asadullah48/output/github-snake-dark.svg" />
</picture>

</div>

---

<div align="center">

### Explore the systems, then inspect the evidence.

[**Portfolio**](https://asadullahshafique-devunity.vercel.app/) · [**GitHub repositories**](https://github.com/asadullah48?tab=repositories) · [**LinkedIn**](https://www.linkedin.com/in/asadullah-shafique-a00679325)

![Profile views](https://komarev.com/ghpvc/?username=asadullah48&color=00E5FF&style=flat-square&label=Profile+Views)

</div>
