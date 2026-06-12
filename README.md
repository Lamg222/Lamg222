# Luis Alberto Méndez Gasca

**AI Manager** · Economist · Data Scientist · AI/ML Engineer → Architect

Building enterprise-grade AI systems for the pharmaceutical sector: LLM pipelines, multi-agent orchestration and MCP-based integrations running on AWS across full DEV → QA → PROD lifecycles.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-mendezgasca-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/mendezgasca)
[![Email](https://img.shields.io/badge/Email-alberto__22295%40hotmail.com-EA4335?logo=gmail&logoColor=white)](mailto:alberto_22295@hotmail.com)
![Location](https://img.shields.io/badge/Mexico%20City%20%2F%20Toluca-MX-2ea44f)

---

## What I do

I direct enterprise AI engineering for pharma: LLM-powered knowledge synthesis, recommendation and strategic-analytics pipelines, grounded in 7+ years across research (European Institute of Consciousness Research, The Beckley Foundation), international organizations (UN/UNDP — 2030 Agenda) and regulated industry.

```text
Architecture I work in daily:

  ┌─ DEV ──────┐   ┌─ QA ───────┐   ┌─ PROD ─────┐
  │ Docker     │ → │ Docker     │ → │ Docker     │     AWS EC2 · RDS
  │ feature    │   │ release    │   │ main       │     Bitbucket pipelines
  └────────────┘   └────────────┘   └────────────┘     Linux · CLI-first
        ▲                                  │
   Git / Bitbucket                   MCP servers · agents · OAuth
```

## Current work — private portfolio (Laboratorios Silanes)

Most of my production code is private (regulated industry). What it does:

### 🧬 Molecular search radars with automated hooks
Pharmacological surveillance system: scheduled **radars** sweep molecular and clinical data sources; **automatic hooks** trigger downstream analysis and alerting when matches cross defined criteria. Python · AWS (EC2/RDS) · event-driven jobs across DEV/QA/PROD.

### 📋 Scientific research report generation under established standards
LLM pipelines that draft pharmacological research reports constrained by predefined scientific criteria — structured extraction, citation discipline and validation gates before anything reaches a reviewer. RAG + multi-agent orchestration (LangGraph) with deterministic post-checks.

### 🔌 MCP servers with a Skills system
Model Context Protocol servers exposing enterprise data and tooling to LLMs, organized as composable **skills** — each skill encapsulates a capability (query, transform, report) the model can invoke safely. Includes OAuth-secured access and per-role data scoping.

### 🤖 AI enablers for analytics platforms
Bridges that give LLMs access to enterprise analytics software and return **structured, programmable prompts** — copy-ready artifacts users paste to reproduce and automate analyses. Prompt engineering as an interface contract, not an afterthought.

### 🎙️ Audio-to-text agents
Clinical transcription pipelines: speech → structured medical documentation, with terminology normalization for pharma workflows.

### 🔐 OAuth & identity plumbing
Device-code and delegated OAuth flows for Microsoft 365 / Graph integrations; token lifecycle handling for headless agents.

## Open source

- [microsoftgraph/msgraph-sdk-python-core#1089](https://github.com/microsoftgraph/msgraph-sdk-python-core/pull/1089) — cut ~20-25% of `GraphServiceClient` cold-import time by deferring an undeclared `requests` import (profiled with `python -X importtime`).
- [msgraph-sdk-python#904](https://github.com/microsoftgraph/msgraph-sdk-python/issues/904) — import-time profiling and workaround for the SDK's slow startup.
- Active in community support: root-cause analysis in [Positron discussions](https://github.com/posit-dev/positron/discussions/14071) (interpreter discovery in containerized pixi environments).

## Stack

**AI / LLM** — LangChain · LangGraph · MCP · RAG · multi-agent systems · OpenAI API · Anthropic/Claude · prompt engineering · NLP · computer vision
**ML / Stats** — PyTorch · TensorFlow · scikit-learn · Bayesian inference · time series · econometrics · Monte Carlo
**Cloud / Infra** — AWS (EC2 · RDS) · Azure · Docker · FastAPI · Linux · CLI/terminal-first workflow (WSL2, tmux, nvim)
**Data** — Python · R · SQL/MySQL · NoSQL · ETL · Power BI (DAX/M) · Tableau · Plotly · ArcGIS/GIS
**Engineering practice** — Git (GitHub/Bitbucket) · 3-environment delivery (DEV/QA/PROD) · OOP/functional · code review · OAuth2

## Background

- 🎓 **Engineering in AI** (foundational program) — TecNM, 2025–2026 · Applied AI, ML/DL/RL, Generative & Agentic AI
- 🎓 **M.Sc. Data Science, Statistics & Probability** — UCJC Madrid (EU-recognized, research focus). Thesis: ML for consciousness-state classification from multimodal neuroimaging
- 🎓 **B.Sc. Economics** — top 5% nationally (CENEVAL EGEL-ECO)
- 📜 24 professional certifications: IBM (ML with Python, Honors), DeepLearning.AI, Microsoft (Azure Data Fundamentals), DataCamp, Meta, Packt
- 🌍 Collaborations: UN/UNDP (official SDG report, State of Mexico) · European Institute of Consciousness Research · The Beckley Foundation · INAWE Observatory

---

![GitHub stats](https://github-readme-stats.vercel.app/api?username=Lamg222&show_icons=true&theme=default&hide_border=true)
