<h1 align="center">Leonardo Escossio</h1>

<p align="center">
  <strong>Telecommunications & Network Engineering · SRE · Observability · Distributed Systems · Agentic AI</strong>
</p>

<p align="center">
  I build systems that turn network, operational and conversational context into controlled, observable action.
</p>

---

## About

I have **16+ years of experience across telecom, networking, infrastructure and operations**. Today I work at the intersection of networks and software: routing intelligence, observability, automation, distributed systems and controlled autonomous agents.

My projects are usually built around the same idea: **make complex systems observable, auditable and safe to change**.

## Selected engineering

| Project | What it is | Core areas |
| --- | --- | --- |
| **[Attention Router / Andy](https://github.com/escossio/attention-router)** | Contextual agent runtime with policy-aware autonomy, human control, memory, voice, versioned SDKs and auditable delivery boundaries. | Python · FastAPI · PostgreSQL · Docker · Agentic AI |
| **[RouteBrain](https://github.com/escossio/routebrain)** | Demand-driven network intelligence and routing observability prototype. Its first experiment processed **more than one million real BGP records** from RouteViews. | BGP · RouteViews/MRT · PostgreSQL · FastAPI · Network observability |
| **[REGEN Protocol](https://github.com/escossio/regen-protocol)** | Stateless protocol for regenerative incident reasoning with structured decisions and a hard separation between reasoning, authorization and execution. | Python · Structured contracts · Policy guards · Incident reasoning |
| **[Observabilidade](https://github.com/escossio/observabilidade)** | Reproducible monitoring stack with Zabbix as the collection/alerting backend and Grafana as the operational visualization layer. | Zabbix · Grafana · Linux · HTTP/DNS · Automation |
| **[Andy Android](https://github.com/escossio/andy-android)** | Native Android client for Andy, built around versioned Client API / SDK boundaries and explicit identity/authentication flows. | Kotlin · Android · SDK/API contracts · Identity |
| **[TCP Brain](https://github.com/escossio/tcp-brain)** | TCP intelligence layer that consolidates detector output, exposes an HTTP API and serves an operational dashboard. | Python · FastAPI · Linux · Observability · Production operations |

## Distributed CI & reliability engineering

I also build the infrastructure around the software. For Attention Router, I designed a **heterogeneous distributed CI control plane** that ties validation to exact commit SHAs and explicit worker placement.

```mermaid
flowchart TB
    S["Exact commit SHA"] --> C["CI control plane"]
    C --> D["distributed-python and distributed-postgres"]
    S --> G["GitHub Actions and CodeQL"]
    D --> M["Protected merge gates"]
    G --> M
```

**Historical benchmark — 19 September 2026.** A measured PostgreSQL integration suite of **403 tests across 41 files** was distributed across two bare-metal workers and one KVM virtualized worker. Worker wall time fell from a **286 s** initial single-worker baseline to **99 s**; the complete control-plane invocation finished in about **103 s** — roughly **64% less elapsed time / 2.78× faster** in that measured scenario. These figures describe that benchmark, not current PostgreSQL scheduling or a general performance guarantee.

**Current documented policy.** PostgreSQL validation uses one designated worker, with no automatic fallback. Full Python and PostgreSQL suite results are reported through the required `distributed-python` and `distributed-postgres` checks. GitHub Actions provides lightweight Python/SDK preflight and repository-native gates such as transport, Docker and secret scanning; CodeQL supplies static analysis. These gates have separate scopes, and the PostgreSQL suite is not rerun on a GitHub-hosted runner.

The lab uses exact-SHA execution, disposable worktrees, synthetic PostgreSQL instances and persistent dependency caches. Verified test-selection changes require re-profiling instead of silently reducing coverage. A successful check applies to its identified commit and environment; it is not production certification.

Architecture, benchmark context and current boundaries: **[Engineering evidence](https://github.com/escossio/attention-router/blob/main/docs/engineering-evidence.md)** · **[Distributed CI lab](https://github.com/escossio/attention-router/tree/main/ops/provisioning/distributed-ci-lab)**.

## Tools & technologies

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana" />
  <img src="https://img.shields.io/badge/Zabbix-D40000?style=for-the-badge&logo=zabbix&logoColor=white" alt="Zabbix" />
  <img src="https://img.shields.io/badge/BGP_%26_Routing-111111?style=for-the-badge" alt="BGP and Routing" />
</p>

## Engineering principles

- **Evidence before automation.** Runtime truth, reproducible checks and explicit failure modes matter more than optimistic assumptions.
- **Trust boundaries are part of the architecture.** Reasoning, authorization and execution should not silently collapse into one layer.
- **Observability is product behavior.** Health, state, delivery evidence and operational history must be inspectable.
- **Changes should preserve what already works.** Validate the delta, look for regressions and keep rollback paths clear.

## Ongoing research

- [Web discovery and agent-ready engineering](research/web-discovery-agent-readiness/README.md) — measuring how public technical projects are discovered by search and AI systems, and studying reproducible operational knowledge for compatible agents.

## GitHub activity

<p>
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=escossio&show_icons=true&hide_title=true&hide_border=true&theme=transparent&rank_icon=github" alt="Leonardo Escossio GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=escossio&layout=compact&hide_border=true&theme=transparent" alt="Most used languages" />
</p>

---

<p align="center">
  <sub>Networks taught me that the interesting failures are rarely inside a single box.</sub>
</p>
