# Getting Started with Fabric IQ

> **Learn Microsoft Fabric × GitHub Copilot integration — from zero to mastery in 10 modules.**

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/shinyay/getting-started-with-fabric-iq)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://gist.githubusercontent.com/shinyay/56e54ee4c0e22db8211e05e70a63247e/raw/f3ac65a05ed8c8ea70b653875ccac0c6dbc10ba1/LICENSE)

A comprehensive **10-module learning curriculum** that takes you from understanding the Microsoft Fabric platform through Copilot integration, Agent Skills, MCP, and Fabric IQ — all the way to hands-on exercises you can run today. Whether you're a data engineer, analyst, or developer, this guide connects the dots between Fabric's analytics engine and GitHub Copilot's AI capabilities.

> [!NOTE]
> **Built as of April 2026** — Microsoft Fabric and related features (Copilot in Fabric, Skills for Fabric, Fabric IQ) are actively evolving. APIs, UI, and capabilities may change. Always check the official documentation for the latest updates.

---

## 🗺️ Learning Path Map

Follow the phases in order. Each builds on the previous one.

```
╔══════════════════════════════════════════════════════════════════════════╗
║                    GETTING STARTED WITH FABRIC IQ                      ║
║                       Learning Path Curriculum                         ║
╠══════════════════════════════════════════════════════════════════════════╣
║                                                                        ║
║  Phase 1 ─ Foundation                                                  ║
║  ┌─────────────────────────────────┐                                   ║
║  │ 01 Microsoft Fabric Overview    │                                   ║
║  └────────────────┬────────────────┘                                   ║
║                   │                                                    ║
║  Phase 2 ─ AI Assistants                                               ║
║  ┌─────────────────────────────────┬─────────────────────────────────┐  ║
║  │ 02 Copilot in Fabric           │ 03 GitHub Copilot for Fabric    │  ║
║  │    (Portal-native AI)          │    (Developer AI in VS Code)    │  ║
║  └────────────────┬────────────────┴────────────────┬────────────────┘  ║
║                   │                                 │                  ║
║  Phase 3 ─ Data Agents                              │                  ║
║  ┌─────────────────────────────────┐                │                  ║
║  │ 04 Fabric Data Agents          │◄───────────────-┘                  ║
║  └────────────────┬────────────────┘                                   ║
║                   │                                                    ║
║  Phase 4 ─ Skills & MCP                                                ║
║  ┌─────────────────────────────────┬─────────────────────────────────┐  ║
║  │ 05 Skills for Fabric           │ 06 MCP (Model Context Protocol) │  ║
║  │    (Agent Skills)              │    (Universal AI Protocol)      │  ║
║  └────────────────┬────────────────┴────────────────┬────────────────┘  ║
║                   │                                 │                  ║
║  Phase 5 ─ Semantic Intelligence                    │                  ║
║  ┌─────────────────────────────────┬─────────────────────────────────┐  ║
║  │ 07 Fabric IQ                   │ 08 IQ Series Learning Path     │  ║
║  │    (Semantic Layer)            │    (Deep Dives)                 │  ║
║  └────────────────┬────────────────┴────────────────┬────────────────┘  ║
║                   │                                 │                  ║
║  Phase 6 ─ Integration                              │                  ║
║  ┌─────────────────────────────────┬─────────────────────────────────┐  ║
║  │ 09 Architecture & Patterns     │ 10 Hands-On Getting Started    │  ║
║  │    (Reference Designs)         │    (Exercises & Labs)           │  ║
║  └─────────────────────────────────┴─────────────────────────────────┘  ║
║                                                                        ║
╚══════════════════════════════════════════════════════════════════════════╝
```

---

## 📚 Curriculum Overview

| Module | Title | Key Topics | ⏱️ Time |
|:------:|-------|------------|:-------:|
| 01 | [Microsoft Fabric Overview](docs/01-microsoft-fabric-overview.md) | OneLake, lakehouses, warehouses, data pipelines, Spark, real-time analytics | 45 min |
| 02 | [Copilot in Fabric](docs/02-copilot-in-fabric.md) | Portal-native Copilot, natural-language queries, DAX generation, report building | 30 min |
| 03 | [GitHub Copilot for Fabric](docs/03-github-copilot-for-fabric.md) | Agent Mode, VS Code integration, notebook development, Fabric REST APIs | 40 min |
| 04 | [Fabric Data Agents](docs/04-fabric-data-agents.md) | Data Agents (GA), MCP Server exposure, Copilot Studio, Foundry Agent Service, Ontology integration | 40 min |
| 05 | [Skills for Fabric](docs/05-skills-for-fabric.md) | Agent skills, `@fabric` skill, production-ready integrations, skill authoring | 40 min |
| 06 | [MCP – Model Context Protocol](docs/06-mcp-model-context-protocol.md) | 5 MCP surfaces, Foundry agents as MCP servers, auth matrix, multi-server config | 50 min |
| 07 | [Fabric IQ](docs/07-fabric-iq.md) | Ontology, Graph, Plan, IQ Trifecta deep dive, implementation reality, tenant governance | 50 min |
| 08 | [IQ Series Learning Path](docs/08-iq-series-learning-path.md) | Foundry IQ deep dive, agentic RAG, permission-aware retrieval, data source catalog, episodes | 40 min |
| 09 | [Architecture & Patterns](docs/09-architecture-and-patterns.md) | 7+ patterns, Foundry Agent Service, Copilot dev workflows, case studies, implementation guidance | 60 min |
| 10 | [Hands-On Getting Started](docs/10-hands-on-getting-started.md) | Step-by-step labs, exercises, sample projects, end-to-end walkthroughs | 60 min |

> [!TIP]
> **Total estimated time: ~8 hours.** You don't have to complete everything in one sitting — each module is self-contained. Start with Phase 1 and progress at your own pace.

---

## 🔗 Five Integration Points

Understanding **how** Microsoft Fabric and GitHub Copilot connect is the key to this curriculum. There are five distinct integration surfaces:

| # | Integration Point | What It Is | Who It's For | Module |
|:-:|-------------------|------------|:------------:|:------:|
| 1 | **Copilot in Fabric** | Native AI assistant embedded in the Fabric portal — write queries, generate DAX, build reports with natural language | Business Users & Analysts | 02 |
| 2 | **GitHub Copilot Agent Mode** | Developer-focused AI in VS Code that understands Fabric APIs, notebooks, and workspace structure | Developers & Data Engineers | 03 |
| 3 | **Skills for Fabric** | Production-ready agent skills (e.g., `@fabric`) that give Copilot deep knowledge of Fabric operations | Developers & Platform Teams | 05 |
| 4 | **MCP Server** | Universal Model Context Protocol server exposing Fabric as tools any AI client can consume | AI Engineers & Integrators | 06 |
| 5 | **Fabric IQ** | Semantic intelligence layer that enriches AI interactions with business context and metadata | Data Teams & Architects | 07 |

---

## ✅ Prerequisites

Before you begin, make sure you have the following:

- [ ] **Microsoft account** — personal or organizational ([create one](https://account.microsoft.com/))
- [ ] **Microsoft Fabric** — trial or paid capacity ([start a trial](https://learn.microsoft.com/fabric/get-started/fabric-trial))
- [ ] **GitHub account** with Copilot access ([GitHub Copilot](https://github.com/features/copilot))
- [ ] **VS Code** with the GitHub Copilot extension installed ([download](https://code.visualstudio.com/))
- [ ] **Azure CLI** — for resource provisioning and authentication (`az --version`)
- [ ] **Node.js 18+** — required for MCP server components (`node --version`)

---

## 🚀 Quick Start

### 1. Clone this repository

```bash
git clone https://github.com/shinyay/getting-started-with-fabric-iq.git
cd getting-started-with-fabric-iq
```

### 2. Start with the Foundation

Open **[Module 01 — Microsoft Fabric Overview](docs/01-microsoft-fabric-overview.md)** and read through the core concepts. This establishes the vocabulary used throughout the curriculum.

### 3. Follow the Learning Path

Progress through the phases in order:

```
Phase 1 → Phase 2 → Phase 3 → Phase 4 → Phase 5 → Phase 6
```

Each module includes references, diagrams, and key takeaways. By the time you reach **Module 10**, you'll be ready to build end-to-end Fabric + Copilot solutions.

> [!IMPORTANT]
> Modules 02 and 03 cover two different Copilots — don't skip either one. Understanding both the portal-native AI and the developer AI is essential.

---

## 📦 Repository Structure

```
getting-started-with-fabric-iq/
├── README.md                              # You are here
└── docs/
    ├── 01-microsoft-fabric-overview.md    # Platform foundations
    ├── 02-copilot-in-fabric.md            # Portal-native AI
    ├── 03-github-copilot-for-fabric.md    # Developer AI (VS Code)
    ├── 04-fabric-data-agents.md           # Custom AI agents
    ├── 05-skills-for-fabric.md            # Agent skills
    ├── 06-mcp-model-context-protocol.md   # Universal protocol
    ├── 07-fabric-iq.md                    # Semantic intelligence
    ├── 08-iq-series-learning-path.md      # Deep dives
    ├── 09-architecture-and-patterns.md    # Reference designs
    └── 10-hands-on-getting-started.md     # Labs & exercises
```

---

## 🔑 Key Resources

| Resource | Link |
|----------|------|
| Microsoft Fabric Documentation | [learn.microsoft.com/fabric](https://learn.microsoft.com/fabric/) |
| Copilot in Fabric Docs | [learn.microsoft.com/fabric/get-started/copilot-fabric-overview](https://learn.microsoft.com/fabric/get-started/copilot-fabric-overview) |
| GitHub Copilot Docs | [docs.github.com/copilot](https://docs.github.com/copilot) |
| Skills for Fabric (repo) | [github.com/microsoft/skills-for-fabric](https://github.com/microsoft/skills-for-fabric) |
| IQ Series (repo) | [github.com/microsoft/iq-series](https://github.com/microsoft/iq-series) |
| Fabric Community | [community.fabric.microsoft.com](https://community.fabric.microsoft.com/) |
| Fabric Samples | [github.com/microsoft/fabric-samples](https://github.com/microsoft/fabric-samples) |

---

## 🤝 Contributing

Found an error? Have a suggestion? [Open an issue](https://github.com/shinyay/getting-started-with-fabric-iq/issues/new) — contributions, corrections, and feedback are welcome.

---

## Licence

Released under the [MIT license](https://gist.githubusercontent.com/shinyay/56e54ee4c0e22db8211e05e70a63247e/raw/f3ac65a05ed8c8ea70b653875ccac0c6dbc10ba1/LICENSE)

## Author

- github: <https://github.com/shinyay>
- bluesky: <https://bsky.app/profile/yanashin.bsky.social>
- twitter: <https://twitter.com/yanashin18618>
- mastodon: <https://mastodon.social/@yanashin>
- linkedin: <https://www.linkedin.com/in/yanashin/>
