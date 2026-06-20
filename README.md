<div align="center">

![Header](https://capsule-render.vercel.app/api?type=waving&height=200&color=0:0f2027,50:203a43,100:2c5364&text=Luis%20Alberto%20M%C3%A9ndez%20Gasca&fontColor=ffffff&fontSize=42&fontAlignY=35&desc=AI%20Manager%20%C2%B7%20Economist%20%C2%B7%20Data%20Scientist%20%C2%B7%20AI/ML%20Engineer%20%E2%86%92%20Architect&descSize=16&descAlignY=55)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-mendezgasca-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/mendezgasca)
[![Email](https://img.shields.io/badge/Email-contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:alberto_22295@hotmail.com)
![Location](https://img.shields.io/badge/Mexico%20City%20·%20Toluca-MX-2ea44f?style=for-the-badge)

</div>

Enterprise-grade AI systems for the pharmaceutical sector: LLM pipelines, multi-agent orchestration and MCP-based integrations on AWS, delivered across full **DEV → QA → PROD** lifecycles.

7+ years translating complex information into high-impact decisions across research (European Institute of Consciousness Research · The Beckley Foundation), international organizations (UN/UNDP — 2030 Agenda) and regulated industry.

## ⚙️ Architecture I work in daily

```mermaid
flowchart TB
    subgraph cicd["⚙️ Delivery pipeline — 3 environments"]
        direction LR
        git["📦 Git · Bitbucket"] -->|PR + code review| dev["🔧 DEV<br/>Docker · feature"]
        dev -->|integration tests| qa["🧪 QA<br/>Docker · release"]
        qa -->|approval gate| prod["🚀 PROD<br/>Docker · main"]
    end

    subgraph aws["☁️ AWS"]
        direction LR
        ec2["🖥️ EC2<br/>compute · containers"] --- rds[("🗄️ RDS<br/>relational data")]
        etl["🔄 ETL jobs<br/>scheduled · event-driven"] --> rds
    end

    subgraph integration["🔌 Integration layer"]
        direction LR
        oauth["🔐 OAuth 2.0<br/>M365 · Graph · device-code"] --> mcp["⚙️ MCP servers"]
        mcp --> skills["🧩 Skills system<br/>query · transform · report"]
        skills --> scoping["🛡️ Per-role<br/>data scoping"]
    end

    subgraph ai["🤖 AI layer"]
        direction LR
        agents["🕸️ LangGraph<br/>multi-agent orchestration"] --- rag["📚 RAG<br/>knowledge synthesis"]
        rag --- stt["🎙️ Audio → text<br/>clinical transcription"]
        guard["✅ Validation gates<br/>deterministic post-checks"]
    end

    subgraph products["📤 Products"]
        direction LR
        radars["🧬 Molecular radars<br/>automated surveillance"]
        reports["📋 Scientific reports<br/>standards-gated"]
        prompts["⚡ Programmable prompts<br/>analytics automation"]
    end

    sources["🌐 Molecular & clinical<br/>data sources"] --> etl
    prod -->|deploys to| ec2
    ec2 --> mcp
    rds --> rag
    scoping --> agents
    agents --> guard
    guard --> radars & reports & prompts
    radars -->|criteria match| hooks["🪝 Automatic hooks<br/>alerts · downstream triggers"]
    reports --> users["👥 Reviewers & analysts"]
    prompts --> users
    hooks --> users
```

## 🧪 Current work — private portfolio

Production code is private (regulated industry). What it does:

| Domain | Project | Description |
|---|---|---|
| ![Data Pipeline](https://img.shields.io/badge/Data%20Pipeline-00E5FF?style=for-the-badge&logo=python&logoColor=0a0a0a&labelColor=00E5FF) | **Molecular search radars** | Scheduled radars sweep molecular and clinical data sources; **automatic hooks** trigger downstream analysis and alerting on criteria matches. Python · AWS EC2/RDS · event-driven across DEV/QA/PROD |
| ![LLM and RAG](https://img.shields.io/badge/LLM%20%C2%B7%20RAG-1DE9B6?style=for-the-badge&logo=langchain&logoColor=0a0a0a&labelColor=1DE9B6) | **Scientific report generation** | LLM pipelines drafting pharmacological research reports under established scientific criteria — structured extraction, citation discipline, validation gates. RAG + LangGraph with deterministic post-checks |
| ![AI Platform](https://img.shields.io/badge/AI%20Platform-D500F9?style=for-the-badge&logo=protocolsdotio&logoColor=white) | **MCP servers + Skills system** | Model Context Protocol servers exposing enterprise data/tooling as composable **skills** — safe, scoped capabilities (query, transform, report) with OAuth and per-role data scoping |
| ![Analytics](https://img.shields.io/badge/Analytics-FFC400?style=for-the-badge&logo=plotly&logoColor=0a0a0a&labelColor=FFC400) | **AI enablers for analytics** | Bridges giving LLMs access to enterprise analytics software, returning **structured programmable prompts** — copy-ready artifacts that reproduce and automate analyses |
| ![Speech AI](https://img.shields.io/badge/Speech%20AI-FF1744?style=for-the-badge&logo=openai&logoColor=white) | **Audio-to-text agents** | Clinical transcription pipelines: speech → structured medical documentation with terminology normalization |
| ![Security](https://img.shields.io/badge/Security-76FF03?style=for-the-badge&logo=auth0&logoColor=0a0a0a&labelColor=76FF03) | **OAuth & identity** | Device-code and delegated flows for Microsoft 365 / Graph; token lifecycle for headless agents |

## 🌐 Open source

- **[microsoftgraph/msgraph-sdk-python-core#1089](https://github.com/microsoftgraph/msgraph-sdk-python-core/pull/1089)** — cut ~20-25% of `GraphServiceClient` cold-import time by deferring an undeclared `requests` import (profiled with `python -X importtime`)
- **[msgraph-sdk-python#904](https://github.com/microsoftgraph/msgraph-sdk-python/issues/904)** — import-time profiling and startup workaround for the SDK
- **[Positron discussions](https://github.com/posit-dev/positron/discussions/14071)** — root-cause analysis: interpreter discovery in containerized pixi environments

## 🛠️ Stack

<div align="center">

[![Skills](https://skillicons.dev/icons?i=py,r,pytorch,tensorflow,sklearn,aws,azure,docker,fastapi,linux,bash,git,github,bitbucket,mysql,mongodb&perline=8)](https://skillicons.dev)

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-multi--agent-1C3C3C?style=for-the-badge)
![MCP](https://img.shields.io/badge/MCP-Model%20Context%20Protocol-7C3AED?style=for-the-badge)
![RAG](https://img.shields.io/badge/RAG-retrieval--augmented-0EA5E9?style=for-the-badge)
![OpenAI](https://img.shields.io/badge/OpenAI%20API-412991?style=for-the-badge&logo=openai&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-Anthropic-D97706?style=for-the-badge&logo=anthropic&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-DAX%20·%20M-F2C811?style=for-the-badge)
![ArcGIS](https://img.shields.io/badge/ArcGIS-GIS-2C7AC3?style=for-the-badge)

</div>

**Engineering practice** — 3-environment delivery (DEV/QA/PROD) · Git (GitHub/Bitbucket) · OOP/functional · code review · OAuth2 · CLI-first workflow (WSL2 · tmux · nvim)

**Statistics & economics** — Bayesian inference · multivariate · time series · econometrics · Monte Carlo · forecasting · spatial analysis

## 🎓 Background

- **Engineering in AI** (foundational program) — TecNM, 2025–2026 · Applied AI, ML/DL/RL, Generative & Agentic AI
- **M.Sc. Data Science, Statistics & Probability** — UCJC Madrid (EU-recognized, research focus) · Thesis: ML for consciousness-state classification from multimodal neuroimaging
- **B.Sc. Economics** — top 5% nationally (CENEVAL EGEL-ECO)
- **24 professional certifications** — IBM (ML with Python, Honors) · DeepLearning.AI · Microsoft · DataCamp · Meta · Packt
- **Collaborations** — UN/UNDP (official SDG report, State of Mexico) · European Institute of Consciousness Research · The Beckley Foundation · INAWE Observatory

## 📊 Activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=Lamg222&show_icons=true&theme=tokyonight&hide_border=true&bg_color=00000000">
  <img src="https://github-readme-stats.vercel.app/api?username=Lamg222&show_icons=true&theme=default&hide_border=true" alt="GitHub stats">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-activity-graph.vercel.app/graph?username=Lamg222&theme=tokyo-night&hide_border=true&bg_color=00000000&area=true">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=Lamg222&hide_border=true&area=true" alt="Activity graph">
</picture>

![Footer](https://capsule-render.vercel.app/api?type=waving&height=100&color=0:2c5364,50:203a43,100:0f2027&section=footer)

</div>
