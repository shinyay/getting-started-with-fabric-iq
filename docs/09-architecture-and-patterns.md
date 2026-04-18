# Module 09: Architecture and Integration Patterns

> Putting it all together — when to use what and how everything connects

---

## 1. The Complete Architecture

By now you've explored individual components — Copilot in Fabric, GitHub Copilot, Data Agents, Skills, MCP, and Fabric IQ. This module shows how **all of them fit together** in a single, coherent architecture. Understanding this big picture is what separates someone who *uses* individual tools from someone who *designs systems* with them.

### 1.1 Full Architecture Diagram

```
╔══════════════════════════════════════════════════════════════════════════════════════╗
║                        MICROSOFT FABRIC × GITHUB COPILOT                           ║
║                            Complete Architecture                                    ║
╠══════════════════════════════════════════════════════════════════════════════════════╣
║                                                                                     ║
║  ┌─────────────────────────────────────────────────────────────────────────────────┐ ║
║  │                         USER / CONSUMER LAYER                                   │ ║
║  │                                                                                 │ ║
║  │  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌─────────────┐  │ ║
║  │  │  Fabric   │  │ VS Code / │  │ Microsoft │  │ Microsoft │  │  Custom     │  │ ║
║  │  │  Portal   │  │  IDE      │  │  Teams    │  │ 365 Copilot│  │  Apps       │  │ ║
║  │  └─────┬─────┘  └─────┬─────┘  └─────┬─────┘  └─────┬─────┘  └──────┬──────┘  │ ║
║  └────────┼──────────────┼──────────────┼──────────────┼───────────────┼──────────┘ ║
║           │              │              │              │               │             ║
║  ┌────────┼──────────────┼──────────────┼──────────────┼───────────────┼──────────┐ ║
║  │        ▼              ▼              ▼              ▼               ▼          │ ║
║  │                         AI ASSISTANT LAYER                                     │ ║
║  │                                                                                │ ║
║  │  ┌─────────────────┐  ┌─────────────────┐  ┌──────────────────────────────┐   │ ║
║  │  │  Copilot in     │  │  GitHub Copilot  │  │  Copilot Studio              │   │ ║
║  │  │  Fabric         │  │  (Agent Mode)    │  │  (Agent Orchestration)       │   │ ║
║  │  │                 │  │                  │  │                              │   │ ║
║  │  │  • NL queries   │  │  • Code gen      │  │  • Multi-agent routing      │   │ ║
║  │  │  • DAX gen      │  │  • API calls     │  │  • Conversational AI        │   │ ║
║  │  │  • Report build │  │  • Notebook dev  │  │  • Business logic           │   │ ║
║  │  └────────┬────────┘  └────────┬─────────┘  └──────────────┬──────────────┘   │ ║
║  └───────────┼───────────────────┼────────────────────────────┼──────────────────┘ ║
║              │                   │                            │                    ║
║  ┌───────────┼───────────────────┼────────────────────────────┼──────────────────┐ ║
║  │           ▼                   ▼                            ▼                  │ ║
║  │                       INTELLIGENCE LAYER                                      │ ║
║  │                                                                               │ ║
║  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │ ║
║  │  │  Fabric IQ   │  │  Foundry IQ  │  │  Work IQ     │  │  Data Agents     │  │ ║
║  │  │  (Semantic    │  │  (AI Model   │  │  (M365       │  │  (Custom AI      │  │ ║
║  │  │   Metadata)   │  │   Mgmt)      │  │   Context)   │  │   Assistants)    │  │ ║
║  │  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └────────┬─────────┘  │ ║
║  └─────────┼────────────────┼────────────────┼──────────────────────┼────────────┘ ║
║            │                │                │                      │              ║
║  ┌─────────┼────────────────┼────────────────┼──────────────────────┼────────────┐ ║
║  │         ▼                ▼                ▼                      ▼            │ ║
║  │                    PROTOCOL & SKILLS LAYER                                    │ ║
║  │                                                                               │ ║
║  │  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────────────┐    │ ║
║  │  │  MCP Server      │  │  Skills for      │  │  Fabric REST API        │    │ ║
║  │  │  (Model Context  │  │  Fabric          │  │  (Direct Access)        │    │ ║
║  │  │   Protocol)      │  │  (@fabric skill) │  │                         │    │ ║
║  │  │                  │  │                  │  │  • Admin API            │    │ ║
║  │  │  • Tools         │  │  • Agent skills  │  │  • Item CRUD            │    │ ║
║  │  │  • Resources     │  │  • Pre-built     │  │  • Job execution        │    │ ║
║  │  │  • Prompts       │  │    integrations  │  │  • Lakehouse CRUD       │    │ ║
║  │  └────────┬─────────┘  └────────┬─────────┘  └───────────┬──────────────┘    │ ║
║  └───────────┼───────────────────┼──────────────────────────┼───────────────────┘ ║
║              │                   │                          │                     ║
║  ┌───────────┼───────────────────┼──────────────────────────┼───────────────────┐ ║
║  │           ▼                   ▼                          ▼                   │ ║
║  │                          DATA LAYER                                          │ ║
║  │                                                                              │ ║
║  │  ┌──────────────────────────────────────────────────────────────────────────┐ │ ║
║  │  │                          OneLake                                        │ │ ║
║  │  │  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌──────────────────┐  │ │ ║
║  │  │  │ Lakehouse  │  │ Warehouse  │  │ Eventhouse  │  │ Semantic Model   │  │ │ ║
║  │  │  │ (Delta)    │  │ (T-SQL)    │  │ (KQL/KDB)  │  │ (Power BI)       │  │ │ ║
║  │  │  └────────────┘  └────────────┘  └────────────┘  └──────────────────┘  │ │ ║
║  │  └──────────────────────────────────────────────────────────────────────────┘ │ ║
║  └──────────────────────────────────────────────────────────────────────────────┘ ║
║                                                                                   ║
║  ┌──────────────────────────────────────────────────────────────────────────────┐ ║
║  │                        CI/CD & GOVERNANCE LAYER                              │ ║
║  │  ┌──────────────┐  ┌──────────────┐  ┌──────────┐  ┌────────────────────┐  │ ║
║  │  │ Git          │  │ GitHub       │  │ Azure AD │  │ Capacity           │  │ ║
║  │  │ Integration  │  │ Actions      │  │ / Entra  │  │ Management         │  │ ║
║  │  └──────────────┘  └──────────────┘  └──────────┘  └────────────────────┘  │ ║
║  └──────────────────────────────────────────────────────────────────────────────┘ ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

### 1.2 How the Layers Connect

Each layer serves a distinct purpose and communicates with the layers above and below it:

| Layer | Purpose | Key Components | Communicates With |
|-------|---------|---------------|-------------------|
| **User / Consumer** | Where humans interact with the system | Fabric Portal, VS Code, Teams, M365, Custom Apps | AI Assistant Layer |
| **AI Assistant** | Interprets intent and generates responses | Copilot in Fabric, GitHub Copilot, Copilot Studio | Intelligence Layer, Protocol Layer |
| **Intelligence** | Adds semantic understanding and context | Fabric IQ, Foundry IQ, Work IQ, Data Agents | Protocol Layer, Data Layer |
| **Protocol & Skills** | Standardized access to Fabric capabilities | MCP Server, Skills for Fabric, REST API | Data Layer |
| **Data** | Stores and manages all analytics data | OneLake, Lakehouse, Warehouse, Eventhouse, Semantic Models | Protocol Layer |
| **CI/CD & Governance** | Manages lifecycle, security, and deployments | Git Integration, GitHub Actions, Entra ID, Capacity | All Layers |

### 1.3 Data Flow Patterns

Understanding how data flows through the architecture is critical:

```
Flow 1: Portal User → Natural Language Query
────────────────────────────────────────────
  User (Fabric Portal)
    → Copilot in Fabric
      → Fabric IQ (semantic context)
        → OneLake (Lakehouse / Warehouse)
          → Result → User

Flow 2: Developer → Code-First Data Engineering
────────────────────────────────────────────────
  Developer (VS Code)
    → GitHub Copilot (Agent Mode)
      → Skills for Fabric / MCP Server
        → Fabric REST API
          → OneLake (Lakehouse)
            → Commit → Git Integration → GitHub → GitHub Actions → Deploy

Flow 3: Business User → Data Agent Conversation
────────────────────────────────────────────────
  User (Teams / M365 Copilot)
    → Copilot Studio (routing)
      → Data Agent
        → Fabric IQ (ontology)
          → OneLake (Warehouse)
            → Natural Language Response → User

Flow 4: Automated Pipeline → Real-Time Analytics
─────────────────────────────────────────────────
  Event Source (IoT / App)
    → Eventstream
      → Eventhouse (KQL Database)
        → Real-Time Dashboard
          → Data Agent (alerting)
            → Teams Notification → User
```

---

## 2. Decision Matrix: Which Tool When?

One of the most common questions is: **"I have a task — which tool should I use?"** This section provides clear guidance.

### 2.1 Copilot in Fabric vs GitHub Copilot

These are **two different Copilots** solving different problems. Use the wrong one and you'll struggle; use the right one and you'll be 5–10× more productive.

| # | Scenario | Recommended Tool | Why |
|:-:|----------|:---------------:|-----|
| 1 | Querying data interactively in the portal | **Copilot in Fabric** | Has workspace context; generates SQL/KQL inline |
| 2 | Building a Power BI report from scratch | **Copilot in Fabric** | Native report builder integration; visual-first |
| 3 | Generating DAX measures for a semantic model | **Copilot in Fabric** | Understands the model schema and relationships |
| 4 | Creating a Data Agent from scratch | **Both** (start with GH Copilot) | GitHub Copilot is 10× faster for config scaffolding; refine in Fabric Portal |
| 5 | Writing a Spark ETL notebook | **GitHub Copilot** | Superior code editing, autocomplete, and debugging |
| 6 | Authoring CI/CD pipeline YAML | **GitHub Copilot** | IDE-native; understands GitHub Actions schema |
| 7 | Admin dashboard analysis (capacity, usage) | **Copilot in Fabric** | Portal context; capacity metrics integration |
| 8 | Building a custom REST API integration | **GitHub Copilot** | Developer workflow; can scaffold entire projects |
| 9 | Exploring unfamiliar warehouse schemas | **Copilot in Fabric** | Has live metadata; can introspect tables in real time |
| 10 | Writing unit tests for a data pipeline | **GitHub Copilot** | Test frameworks, mocking, assertion libraries |
| 11 | Designing KQL queries for real-time data | **Copilot in Fabric** | KQL query editor integration; live preview |
| 12 | Creating semantic model documentation | **Both** | Fabric for schema; GitHub Copilot for Markdown |
| 13 | Troubleshooting a failed Spark job | **Both** | Fabric for logs; GitHub Copilot for code fixes |
| 14 | Generating data pipeline definitions | **GitHub Copilot** | JSON/YAML generation is faster in an IDE |
| 15 | Row-level security (RLS) configuration | **Copilot in Fabric** | Understands the semantic model context |
| 16 | Building MCP server extensions | **GitHub Copilot** | Pure development task; TypeScript/Python coding |
| 17 | Creating Skills for Fabric custom skills | **GitHub Copilot** | Skill authoring is a developer workflow |
| 18 | Quick ad-hoc data exploration | **Copilot in Fabric** | Fastest path from question to answer in the portal |
| 19 | Refactoring a large PySpark notebook | **GitHub Copilot** | Multi-file refactoring, rename, extract function |
| 20 | Setting up workspace roles and permissions | **Copilot in Fabric** | Portal-native; understands Fabric RBAC |

> [!TIP]
> **Rule of thumb:** If you're in the Fabric portal doing analytics work, use **Copilot in Fabric**. If you're in VS Code writing code, use **GitHub Copilot**. For tasks that span both worlds, start with whichever tool gets you the initial scaffolding faster, then switch.

### 2.2 Skills vs Direct API Calls

When should you use **Agent Skills** (like `@fabric`) versus calling the **Fabric REST API** directly?

| Criteria | Use Agent Skills | Use Direct API |
|----------|:----------------:|:--------------:|
| **You need conversational AI** | ✅ | ❌ |
| **You need programmatic automation** | ❌ | ✅ |
| **You want pre-built Fabric knowledge** | ✅ | ❌ |
| **You need custom error handling** | ❌ | ✅ |
| **You're building a CI/CD pipeline** | ❌ | ✅ |
| **You're prototyping quickly** | ✅ | ❌ |
| **You need fine-grained control over requests** | ❌ | ✅ |
| **You want built-in retry/auth handling** | ✅ | ❌ |
| **You're building a production service** | Depends | ✅ |
| **You're exploring interactively** | ✅ | ❌ |

**Decision flowchart:**

```
Is this a one-off, exploratory, or conversational task?
  ├── YES → Use Agent Skills (@fabric, MCP tools)
  └── NO
       └── Is this an automated, repeatable, or production task?
            ├── YES → Use Direct Fabric REST API
            └── NO
                 └── Is it a quick prototype that might become production?
                      ├── YES → Start with Skills, migrate to API later
                      └── NO → Use whichever you're most comfortable with
```

### 2.3 Data Agents vs Direct Queries

| When To Use | Data Agents | Direct Queries |
|-------------|:-----------:|:--------------:|
| Non-technical users need data access | ✅ | ❌ |
| Scheduled, repeatable analytics | ❌ | ✅ |
| Conversational exploration of data | ✅ | ❌ |
| Performance-critical batch processing | ❌ | ✅ |
| Self-service analytics for business teams | ✅ | ❌ |
| ETL/ELT pipeline execution | ❌ | ✅ |
| Cross-dataset question answering | ✅ | ❌ |
| Sub-second latency requirements | ❌ | ✅ |
| Teams/M365 integration | ✅ | ❌ |
| Complex multi-join analytical queries | ❌ | ✅ |

### 2.4 MCP Server vs Skills for Fabric

Both provide tool-level access to Fabric, but they serve different purposes:

| Aspect | MCP Server | Skills for Fabric |
|--------|:----------:|:-----------------:|
| **Protocol** | Model Context Protocol (open standard) | GitHub Copilot Agent Skills |
| **Client compatibility** | Any MCP-capable client | GitHub Copilot (VS Code, CLI) |
| **Setup complexity** | Moderate (server config) | Low (install extension) |
| **Customizability** | High (custom tools, resources) | Moderate (pre-built + custom) |
| **Best for** | Multi-client AI architectures | Developer productivity in IDE |
| **Maintenance** | You manage the server | Managed by the skill author |

---

## 3. Fabric Git Integration (Detailed)

### 3.1 What is Fabric Git Integration?

Fabric Git Integration connects your **Fabric workspace items** to a **Git repository** (GitHub or Azure DevOps). This enables version control, branching, code review, and CI/CD for your data artifacts — practices that have been standard in software engineering for decades but are relatively new to the data world.

**Key capabilities:**

- **Bi-directional sync** — push changes from Fabric to Git, or pull changes from Git to Fabric
- **Version history** — track every change to every artifact over time
- **Branching** — create feature branches for experimental changes
- **Pull requests** — review data artifact changes before merging
- **CI/CD triggers** — automate deployments when changes are merged

### 3.2 What Gets Synced (and What Doesn't)

Understanding exactly what gets version-controlled is critical:

| Artifact Type | Synced? | Format in Git | Notes |
|--------------|:-------:|---------------|-------|
| **Notebooks** | ✅ | `.ipynb` (Jupyter format) | Full code, markdown cells, metadata |
| **Semantic Models** | ✅ | `.bim` / TMDL format | Model definition, measures, relationships |
| **Reports** | ✅ | `.pbir` + `.pbip` | Report layout, visuals, filters |
| **Data Pipelines** | ✅ | JSON definition files | Pipeline structure, activities, parameters |
| **Spark Job Definitions** | ✅ | JSON + referenced files | Job config, referenced scripts |
| **Dataflows Gen2** | ✅ | JSON definition | Mashup queries, transformations |
| **Lakehouses** | ✅ | JSON metadata | Schema definition only |
| **Warehouses** | ✅ | SQL scripts, JSON metadata | DDL scripts, stored procedures |
| **Eventhouses** | ✅ | JSON definition | KQL database schema |
| **Environments** | ✅ | YAML config | Spark configurations, libraries |
| **Data (rows/files)** | ❌ | — | Data stays in OneLake; too large for Git |
| **Capacity settings** | ❌ | — | Managed at the tenant/capacity level |
| **Workspace permissions** | ❌ | — | RBAC is managed in Fabric admin |
| **Connection credentials** | ❌ | — | Secrets are never committed to Git |
| **Run history / logs** | ❌ | — | Operational data, not artifact definition |

> [!IMPORTANT]
> **Data itself is never synced to Git.** Git Integration versions the *definitions* (schema, code, config) — not the data. This is by design: data belongs in OneLake, not in a Git repository.

### 3.3 Setup Step-by-Step

#### Prerequisites

- A Fabric workspace with at least **Contributor** role
- A GitHub repository (or Azure DevOps repo)
- A GitHub account with write access to the repository
- The workspace must be on a **Fabric capacity** (not shared capacity)

#### Step 1: Open Workspace Settings

```
Fabric Portal → Your Workspace → Settings (⚙️ gear icon) → Git Integration
```

#### Step 2: Connect to GitHub

1. Click **Connect** under Git Integration
2. Select **GitHub** as the Git provider
3. Authenticate with your GitHub account (OAuth flow)
4. Select the **organization** and **repository**
5. Select the **branch** (e.g., `main` or a feature branch)
6. Specify the **root folder** in the repo (e.g., `/fabric-workspace/`)

#### Step 3: Initial Sync

After connecting, Fabric shows a comparison of workspace items vs repository contents:

```
┌──────────────────────────────────────────────┐
│         Sync Direction Decision              │
│                                              │
│  Workspace has items, repo is empty:         │
│    → Commit workspace items TO the repo      │
│                                              │
│  Repo has items, workspace is empty:         │
│    → Update workspace FROM the repo          │
│                                              │
│  Both have items:                            │
│    → Review differences, resolve conflicts   │
└──────────────────────────────────────────────┘
```

#### Step 4: Day-to-Day Workflow

```
┌─────────┐     Commit      ┌──────────┐     Push       ┌──────────┐
│ Fabric  │ ──────────────→ │  Local   │ ────────────→  │  GitHub  │
│ Portal  │                 │  Branch  │                │  Remote  │
│         │ ←────────────── │          │ ←────────────  │          │
└─────────┘     Update      └──────────┘     Pull       └──────────┘
```

1. **Make changes** in the Fabric Portal (edit a notebook, modify a report)
2. **Commit** changes from the workspace to the connected branch
3. Changes appear in GitHub as a commit
4. **Create a Pull Request** on GitHub for review
5. After merge, **Update** the target workspace from the branch

### 3.4 Repository Structure Best Practices

Organize your Git repository to mirror your Fabric workspace structure:

```
my-fabric-project/
├── README.md
├── .gitignore
├── workspace/
│   ├── Notebook1.Notebook/
│   │   ├── notebook-content.ipynb
│   │   └── .platform
│   ├── SalesModel.SemanticModel/
│   │   ├── definition/
│   │   │   ├── model.bim
│   │   │   └── tables/
│   │   └── .platform
│   ├── SalesReport.Report/
│   │   ├── definition.pbir
│   │   └── .platform
│   └── ETLPipeline.DataPipeline/
│       ├── pipeline-content.json
│       └── .platform
├── scripts/
│   ├── deploy.sh
│   └── validate.py
├── tests/
│   └── test_pipeline.py
└── .github/
    └── workflows/
        └── fabric-deploy.yml
```

### 3.5 Branching Strategy for Data Projects

Adopt a branching strategy that reflects data project workflows:

```
main (production workspace)
  │
  ├── staging (staging workspace)
  │     │
  │     ├── feature/new-sales-model
  │     ├── feature/update-etl-pipeline
  │     └── fix/report-filter-bug
  │
  └── dev (development workspace)
        │
        ├── experiment/ml-model-v2
        └── spike/new-data-source
```

| Branch Type | Purpose | Fabric Workspace | Merge Target |
|------------|---------|:----------------:|:------------:|
| `main` | Production-ready artifacts | Production workspace | — |
| `staging` | Pre-production validation | Staging workspace | `main` |
| `dev` | Active development | Development workspace | `staging` |
| `feature/*` | Individual features | Dev workspace (shared) | `dev` |
| `fix/*` | Bug fixes | Dev workspace (shared) | `staging` or `main` |
| `experiment/*` | Experimental work | Separate sandbox | `dev` (if successful) |

### 3.6 Conflict Resolution

Conflicts can occur when the same artifact is modified in both Fabric and Git:

```
Conflict Scenario:
  Developer A edits Notebook1 in Fabric Portal
  Developer B edits Notebook1 in VS Code and pushes to Git
  When Developer A tries to commit → CONFLICT

Resolution Options:
  1. Accept Fabric version (overwrite Git)
  2. Accept Git version (overwrite Fabric)
  3. Manual merge (pull to local, resolve, push back)
```

> [!WARNING]
> Fabric Git Integration does **not** support line-level merge for most artifact types. Conflicts are resolved at the **file level** — you pick one version or the other. For notebooks, consider editing in VS Code to leverage Git's line-level merge capabilities.

---

## 4. CI/CD with GitHub Actions (Detailed)

### 4.1 Why CI/CD for Fabric?

Traditional data teams manually deploy changes: edit in production, hope nothing breaks, and scramble when it does. CI/CD brings software engineering discipline to data projects:

| Problem | CI/CD Solution |
|---------|---------------|
| Manual deployments cause errors | Automated, repeatable deployment scripts |
| No review process for data changes | Pull request reviews before merging |
| "It works on my machine" issues | Consistent deployment from Git |
| Rollback is painful | Git revert + automated redeploy |
| Environment drift (dev ≠ prod) | Environment-specific configs managed in code |
| No audit trail | Git history = complete audit log |

### 4.2 GitHub Actions Workflow — Complete Example

Here's a production-ready GitHub Actions workflow for deploying Fabric artifacts:

```yaml
# .github/workflows/fabric-deploy.yml
name: Deploy to Microsoft Fabric

on:
  push:
    branches: [main]
    paths:
      - 'workspace/**'
  pull_request:
    branches: [main]
    paths:
      - 'workspace/**'
  workflow_dispatch:
    inputs:
      environment:
        description: 'Target environment'
        required: true
        default: 'staging'
        type: choice
        options:
          - dev
          - staging
          - production

permissions:
  id-token: write
  contents: read

env:
  FABRIC_API_BASE: "https://api.fabric.microsoft.com/v1"

jobs:
  # ─────────────────────────────────────────────
  # Job 1: Validate artifacts
  # ─────────────────────────────────────────────
  validate:
    name: Validate Fabric Artifacts
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Validate notebook syntax
        run: |
          pip install nbformat
          python -c "
          import nbformat, glob, sys
          errors = []
          for nb_path in glob.glob('workspace/**/*.ipynb', recursive=True):
              try:
                  nbformat.read(nb_path, as_version=4)
                  print(f'  ✅ {nb_path}')
              except Exception as e:
                  errors.append(f'{nb_path}: {e}')
                  print(f'  ❌ {nb_path}: {e}')
          if errors:
              sys.exit(1)
          print('All notebooks valid.')
          "

      - name: Validate pipeline JSON
        run: |
          python -c "
          import json, glob, sys
          errors = []
          for f in glob.glob('workspace/**/*.json', recursive=True):
              try:
                  json.load(open(f))
                  print(f'  ✅ {f}')
              except Exception as e:
                  errors.append(f'{f}: {e}')
                  print(f'  ❌ {f}: {e}')
          if errors:
              sys.exit(1)
          print('All JSON files valid.')
          "

  # ─────────────────────────────────────────────
  # Job 2: Deploy to target environment
  # ─────────────────────────────────────────────
  deploy:
    name: Deploy to Fabric
    runs-on: ubuntu-latest
    needs: validate
    if: github.event_name == 'push' || github.event_name == 'workflow_dispatch'
    environment:
      name: ${{ github.event.inputs.environment || 'staging' }}

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Azure Login (OIDC)
        uses: azure/login@v2
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

      - name: Get access token for Fabric API
        id: token
        run: |
          TOKEN=$(az account get-access-token \
            --resource "https://api.fabric.microsoft.com" \
            --query accessToken -o tsv)
          echo "::add-mask::$TOKEN"
          echo "access_token=$TOKEN" >> "$GITHUB_OUTPUT"

      - name: Deploy Fabric items
        env:
          FABRIC_TOKEN: ${{ steps.token.outputs.access_token }}
          WORKSPACE_ID: ${{ vars.FABRIC_WORKSPACE_ID }}
        run: |
          echo "🚀 Deploying to workspace: $WORKSPACE_ID"

          # List workspace items
          curl -s -H "Authorization: Bearer $FABRIC_TOKEN" \
            "$FABRIC_API_BASE/workspaces/$WORKSPACE_ID/items" | \
            python3 -c "
          import sys, json
          data = json.load(sys.stdin)
          for item in data.get('value', []):
              print(f\"  📦 {item['type']}: {item['displayName']}\")
          "

          # Trigger Git sync (update workspace from Git)
          echo "📥 Syncing workspace from Git..."
          curl -s -X POST \
            -H "Authorization: Bearer $FABRIC_TOKEN" \
            -H "Content-Type: application/json" \
            "$FABRIC_API_BASE/workspaces/$WORKSPACE_ID/git/updateFromGit" \
            -d '{
              "remoteCommitHash": "'$(git rev-parse HEAD)'",
              "conflictResolution": {
                "conflictResolutionType": "Workspace",
                "conflictResolutionPolicy": "PreferRemote"
              },
              "options": {
                "allowOverrideItems": true
              }
            }'

          echo "✅ Deployment complete"

  # ─────────────────────────────────────────────
  # Job 3: Post-deployment validation
  # ─────────────────────────────────────────────
  smoke-test:
    name: Post-Deploy Smoke Test
    runs-on: ubuntu-latest
    needs: deploy
    steps:
      - name: Azure Login (OIDC)
        uses: azure/login@v2
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

      - name: Verify workspace items
        env:
          WORKSPACE_ID: ${{ vars.FABRIC_WORKSPACE_ID }}
        run: |
          TOKEN=$(az account get-access-token \
            --resource "https://api.fabric.microsoft.com" \
            --query accessToken -o tsv)

          STATUS=$(curl -s -o /dev/null -w "%{http_code}" \
            -H "Authorization: Bearer $TOKEN" \
            "${{ env.FABRIC_API_BASE }}/workspaces/$WORKSPACE_ID/items")

          if [ "$STATUS" -eq 200 ]; then
            echo "✅ Workspace accessible — deployment verified"
          else
            echo "❌ Workspace returned HTTP $STATUS"
            exit 1
          fi
```

### 4.3 Required GitHub Secrets and Variables

Configure these in your GitHub repository settings:

| Type | Name | Description | Example |
|------|------|-------------|---------|
| **Secret** | `AZURE_CLIENT_ID` | Service principal app (client) ID | `12345678-abcd-...` |
| **Secret** | `AZURE_TENANT_ID` | Azure AD / Entra ID tenant ID | `abcdef01-2345-...` |
| **Secret** | `AZURE_SUBSCRIPTION_ID` | Azure subscription ID | `87654321-dcba-...` |
| **Variable** | `FABRIC_WORKSPACE_ID` | Target Fabric workspace GUID | `aaaabbbb-cccc-...` |

> [!NOTE]
> This workflow uses **OIDC (OpenID Connect)** authentication instead of storing Azure credentials as secrets. OIDC is the recommended approach — it uses short-lived tokens and doesn't require secret rotation.

### 4.4 Environment Strategy

```
┌───────────────────────────────────────────────────────────────────────┐
│                        Deployment Pipeline                           │
│                                                                      │
│  ┌─────────┐     Auto      ┌─────────┐   Approval    ┌──────────┐  │
│  │   Dev   │ ────────────→ │ Staging │ ────────────→ │Production│  │
│  │         │               │         │   Required    │          │  │
│  │ F1 Cap  │               │ F2 Cap  │               │ F64 Cap  │  │
│  └─────────┘               └─────────┘               └──────────┘  │
│                                                                      │
│  Trigger:                  Trigger:                  Trigger:        │
│  Push to dev branch        Merge to staging          Merge to main   │
│                            branch                    + manual approve│
│                                                                      │
│  Tests: Validation only    Tests: Validation +       Tests: Full     │
│                            integration tests         smoke tests     │
└───────────────────────────────────────────────────────────────────────┘
```

| Environment | Branch | Auto-deploy? | Approval Required? | Capacity | Purpose |
|------------|--------|:------------:|:------------------:|:--------:|---------|
| **Dev** | `dev` | ✅ Yes | ❌ No | F2 (small) | Rapid iteration |
| **Staging** | `staging` | ✅ Yes | ❌ No | F4 (medium) | Integration testing |
| **Production** | `main` | ❌ No | ✅ Yes (2 approvers) | F64+ (large) | Live workloads |

### 4.5 Environment-Specific Configuration

Use GitHub Environment variables to manage per-environment settings:

```yaml
# Each environment has its own workspace ID and capacity
# Configure these in GitHub Settings → Environments

# Dev environment variables:
#   FABRIC_WORKSPACE_ID = "dev-workspace-guid"
#   FABRIC_CAPACITY_ID  = "dev-capacity-guid"

# Staging environment variables:
#   FABRIC_WORKSPACE_ID = "staging-workspace-guid"
#   FABRIC_CAPACITY_ID  = "staging-capacity-guid"

# Production environment variables:
#   FABRIC_WORKSPACE_ID = "prod-workspace-guid"
#   FABRIC_CAPACITY_ID  = "prod-capacity-guid"
```

### 4.6 Fabric Deployment Pipelines (Built-In)

While GitHub Actions provides code-first CI/CD, Fabric has its **own built-in deployment pipeline** feature for promoting content across environments. These are **separate and complementary** tools.

#### What Are Fabric Deployment Pipelines?

Fabric Deployment Pipelines let you promote Fabric items (reports, semantic models, notebooks, pipelines, etc.) through a managed three-stage process — entirely within the Fabric portal:

```
┌──────────────────────────────────────────────────────────────────────┐
│              Fabric Deployment Pipelines                             │
│                                                                      │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐              │
│  │ Development  │───→│    Test     │───→│ Production  │              │
│  │  Workspace   │    │  Workspace  │    │  Workspace  │              │
│  │              │    │             │    │             │              │
│  │ • Build new  │    │ • Validate  │    │ • Live      │              │
│  │   content    │    │ • UAT test  │    │   content   │              │
│  │ • Iterate    │    │ • Review    │    │ • End users │              │
│  └─────────────┘    └─────────────┘    └─────────────┘              │
│                                                                      │
│  Each stage = a separate Fabric workspace                            │
│  Content is compared visually before promotion                       │
└──────────────────────────────────────────────────────────────────────┘
```

#### How It Works

1. **Create a deployment pipeline** in the Fabric portal (Workspaces → Deployment pipelines)
2. **Assign workspaces** to each of the three stages (Development, Test, Production)
3. **Make changes** in the Development workspace — edit reports, notebooks, pipelines, etc.
4. **Compare content** across stages — the portal shows a side-by-side diff of what changed
5. **Deploy (promote)** changes from one stage to the next with a single click
6. **Repeat** — promote from Test to Production after validation

#### Fabric Deployment Pipelines vs GitHub Actions

| Aspect | Fabric Deployment Pipelines | GitHub Actions |
|--------|----------------------------|----------------|
| **Where** | Inside the Fabric portal | GitHub repository |
| **For** | Fabric items (reports, models, notebooks, etc.) | Any code or artifact |
| **Trigger** | Manual click or scheduled | Push, PR, scheduled, API |
| **Review** | Visual comparison in portal | PR-based code review |
| **Versioning** | Workspace snapshots | Git commit history |
| **Rollback** | Reverse deploy (Production → Test direction) | Git revert + redeploy |
| **Access control** | Fabric workspace roles | GitHub environment protection rules |
| **Best for** | Business content promotion by analysts | Code-first CI/CD by developers |

#### Recommendation: Use Both Together

The two approaches are **not mutually exclusive** — they serve different audiences and workflows:

```
Developer Workflow (Code-First):
  VS Code → Git → PR Review → GitHub Actions → Fabric REST API → Workspace

Business Analyst Workflow (Portal-First):
  Fabric Portal → Edit Report → Deployment Pipeline → Test → Production
```

- **Use Fabric Deployment Pipelines** when business analysts create or modify reports, semantic models, and dashboards directly in the portal
- **Use GitHub Actions** when developers manage item definitions as code (notebooks, SQL scripts, pipeline definitions) via Git
- **Combine both** by using Git Integration for the Development workspace and Fabric Deployment Pipelines to promote validated content through Test → Production

---

## 5. Agent-to-Agent Orchestration with Copilot Studio

### 5.1 What is Copilot Studio?

**Microsoft Copilot Studio** (formerly Power Virtual Agents) is a platform for building, managing, and orchestrating AI agents. It's part of the Microsoft Power Platform and serves as the central hub for connecting agents to end-user channels.

| Aspect | Details |
|--------|---------|
| **Formerly** | Power Virtual Agents |
| **Platform** | Microsoft Power Platform |
| **Primary use** | Build conversational AI agents, orchestrate multi-agent workflows |
| **Channels** | Microsoft Teams, M365 Copilot, Web chat, Custom apps |
| **Key capability** | Connect Fabric Data Agents to business users at scale |

### 5.2 Connecting Fabric Data Agents to Copilot Studio

The integration between Fabric Data Agents and Copilot Studio follows this flow:

```
┌──────────────────────────────────────────────────────────┐
│                    Setup Flow                            │
│                                                          │
│  Step 1: Create a Data Agent in Fabric                   │
│    └─ Configure data sources (Lakehouse, Warehouse)      │
│    └─ Write AI instructions                              │
│    └─ Test in Fabric Portal                              │
│                                                          │
│  Step 2: Publish the Data Agent                          │
│    └─ Fabric Portal → Agent → Publish                    │
│    └─ Agent becomes available as a connector              │
│                                                          │
│  Step 3: Connect in Copilot Studio                       │
│    └─ Create a new Copilot in Copilot Studio             │
│    └─ Add the Fabric Data Agent as an action              │
│    └─ Configure trigger phrases and routing              │
│                                                          │
│  Step 4: Deploy to Channel                               │
│    └─ Publish to Microsoft Teams                         │
│    └─ Or embed in a Power App / custom website           │
│                                                          │
│  Step 5: Users Interact                                  │
│    └─ User asks a question in Teams                      │
│    └─ Copilot Studio routes to Data Agent                │
│    └─ Data Agent queries Fabric, returns response        │
│    └─ Copilot Studio formats and delivers to user        │
└──────────────────────────────────────────────────────────┘
```

### 5.3 Multi-Agent Patterns

#### Pattern 1: Single Data Agent (Simple)

The simplest pattern — one agent, one data source:

```
User (Teams)
  → Copilot Studio
    → Fabric Data Agent (Sales Data)
      → Warehouse (Sales tables)
        → Response
          → User
```

**When to use:** Single-domain questions, one team's data, simple Q&A.

#### Pattern 2: Multi-Agent Router (Complex)

Multiple specialized agents, Copilot Studio routes based on intent:

```
User (Teams): "What were Q4 sales and is our support backlog growing?"
  → Copilot Studio (intent detection)
    ├── Intent: "Q4 sales" → Sales Data Agent
    │     → Warehouse (Sales tables)
    │     → "Q4 sales were $12.3M, up 15% YoY"
    │
    └── Intent: "support backlog" → Support Data Agent
          → Lakehouse (Support tickets)
          → "Backlog is 342 tickets, up 8% this month"
    
    → Copilot Studio (combine responses)
      → User: "Q4 sales were $12.3M (+15% YoY). Your support backlog
               is at 342 tickets, up 8% this month."
```

**When to use:** Cross-domain questions, multiple data owners, organization-wide assistant.

#### Pattern 3: Agent Chain (Sequential)

One agent's output feeds another agent's input:

```
User: "Find anomalies in today's transactions and create a risk report"
  → Copilot Studio
    → Step 1: Analytics Agent
    │   → Eventhouse (real-time transactions)
    │   → Identifies 47 anomalous transactions
    │
    → Step 2: Risk Assessment Agent
    │   → Takes 47 anomalies as input
    │   → Lakehouse (risk models, historical patterns)
    │   → Generates risk scores and classifications
    │
    → Step 3: Report Generator
        → Creates summary report
        → Sends to user
```

**When to use:** Complex workflows, multi-step analysis, when output of one step informs the next.

#### Pattern 4: Event-Driven Agent (Automated)

Agents triggered by events, not user questions:

```
Event: New data arrives in Eventhouse
  → Eventstream trigger
    → Copilot Studio (automation flow)
      → Data Agent: "Analyze new data for SLA violations"
        → Eventhouse (KQL query)
        → Finds 3 SLA breaches
      → Action: Post alert to Teams channel
      → Action: Create incident in ServiceNow
```

**When to use:** Monitoring, alerting, automated responses, operational workflows.

---

## 6. Integration with Microsoft 365

### 6.1 Fabric Data Agents in Microsoft 365 Copilot

Data Agents can be surfaced directly in **Microsoft 365 Copilot** (the AI assistant built into Word, Excel, PowerPoint, Outlook, and Teams):

```
User in M365 Copilot: "Using the sales data agent, show me top 
                        customers by revenue this quarter"

M365 Copilot → routes to Fabric Data Agent
  → Data Agent queries Warehouse
    → Returns structured data
      → M365 Copilot formats as a table in the chat
```

**Requirements:**
- Microsoft 365 Copilot license
- Data Agent published and shared with the user
- Appropriate permissions on the underlying Fabric data

### 6.2 Fabric Data Agents in Microsoft Teams

Teams is the most common channel for Data Agents:

| Feature | Support |
|---------|---------|
| Direct chat with agent | ✅ |
| Agent in a Teams channel | ✅ |
| Adaptive cards in responses | ✅ |
| Charts and visualizations | ✅ (via embedded Power BI) |
| File attachments | ✅ |
| Threaded conversations | ✅ |
| @mention the agent | ✅ |

### 6.3 Fabric Data Agents in Power Apps

For custom business applications, Data Agents can be embedded in **Power Apps**:

```
Power App (Custom UI)
  ├── User Input (text box / form)
  │
  ├── Power Automate Flow
  │     └── Call Fabric Data Agent API
  │           └── POST /agents/{agentId}/conversations
  │
  └── Display Response (rich text / table / chart)
```

**Use cases:**
- Custom dashboards with conversational data access
- Field service apps with on-demand analytics
- Executive briefing apps

---

## 7. Security Architecture

### 7.1 Authentication Flow

All access to Fabric flows through **Microsoft Entra ID** (formerly Azure Active Directory):

```
┌──────────────────────────────────────────────────────────────────────┐
│                     Authentication Flow                              │
│                                                                      │
│  ┌──────┐    ┌──────────┐    ┌──────────┐    ┌──────────────────┐  │
│  │ User │───→│ Entra ID │───→│  Token   │───→│  Fabric API      │  │
│  │      │    │  (Auth)  │    │ (OAuth2) │    │  (Authorized)    │  │
│  └──────┘    └──────────┘    └──────────┘    └──────────────────┘  │
│                                                                      │
│  Authentication Methods:                                             │
│  ├── Interactive Login (browser-based, for users)                    │
│  ├── Service Principal (client credentials, for CI/CD)               │
│  ├── Managed Identity (Azure-managed, for Azure services)            │
│  └── OIDC (federated, for GitHub Actions)                           │
└──────────────────────────────────────────────────────────────────────┘
```

### 7.2 Authorization Layers

Fabric has multiple layers of authorization. Every request must pass through all applicable layers:

```
Layer 1: Tenant-Level
  └── Is the user in the right Entra ID tenant?
  └── Is Fabric enabled for this tenant?

Layer 2: Capacity-Level
  └── Does the workspace have an assigned capacity?
  └── Is the capacity active (not paused)?

Layer 3: Workspace-Level
  └── What role does the user have? (Admin / Member / Contributor / Viewer)

Layer 4: Item-Level
  └── Does the user have access to this specific item?
  └── Item-level sharing and permissions

Layer 5: Data-Level (Row-Level Security)
  └── Which rows/partitions can this user see?
  └── RLS rules defined in the semantic model
```

### 7.3 Row-Level Security (RLS)

RLS ensures users only see data they're authorized to access:

```
┌─────────────────────────────────────────────────────────────────┐
│                    Row-Level Security                           │
│                                                                 │
│  Semantic Model: SalesData                                      │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  Table: Sales                                             │  │
│  │  ┌──────┬──────────┬────────┬────────────┐               │  │
│  │  │ ID   │ Region   │ Amount │ Salesperson │               │  │
│  │  ├──────┼──────────┼────────┼────────────┤               │  │
│  │  │ 1    │ East     │ $500   │ Alice      │ ← Alice sees  │  │
│  │  │ 2    │ West     │ $300   │ Bob        │ ← Bob sees    │  │
│  │  │ 3    │ East     │ $700   │ Alice      │ ← Alice sees  │  │
│  │  │ 4    │ West     │ $200   │ Carol      │ ← Carol sees  │  │
│  │  └──────┴──────────┴────────┴────────────┘               │  │
│  │                                                           │  │
│  │  RLS Rule: [Salesperson] = USERPRINCIPALNAME()           │  │
│  │  Effect: Each user only sees their own sales records      │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ⚠️ RLS applies to Data Agents too — an agent respects the    │
│     permissions of the user who is querying it.                 │
└─────────────────────────────────────────────────────────────────┘
```

### 7.4 Agent Permissions

Data Agents inherit the permissions of the user interacting with them:

| Permission Aspect | How It Works |
|-------------------|-------------|
| **Authentication** | User authenticates via Entra ID; agent acts on behalf of the user |
| **Data access** | Agent can only query data the user has access to |
| **RLS** | Row-level security rules apply to agent queries |
| **Workspace access** | Agent can only access workspaces shared with the user |
| **Admin operations** | Agents cannot perform admin operations (by design) |

### 7.5 Secret Management

Never hardcode secrets. Use the appropriate secret management approach:

| Context | Solution | Example |
|---------|----------|---------|
| **GitHub Actions** | GitHub Secrets | `${{ secrets.AZURE_CLIENT_ID }}` |
| **Azure services** | Azure Key Vault | `az keyvault secret show --name my-secret` |
| **Fabric notebooks** | Key Vault + Managed Identity | `mssparkutils.credentials.getSecret(...)` |
| **Local development** | `.env` files (git-ignored) | `FABRIC_TOKEN=xxx` in `.env` |
| **Service-to-service** | Managed Identity (passwordless) | No secrets needed |

> [!WARNING]
> **Never commit secrets to Git.** Use `.gitignore` to exclude `.env` files, and use GitHub's secret scanning feature to detect accidental exposures. Rotate any secret that has ever been committed to a repository.

---

## 8. Capacity Planning and Management

### 8.1 Understanding Capacity Units (CUs)

All Fabric workloads consume **Capacity Units (CUs)**. CUs are the universal billing metric:

| SKU | CUs | Typical Use | Approximate Cost/Month |
|:---:|:---:|-------------|:---------------------:|
| F2 | 2 | Dev/test, small experiments | ~$260 |
| F4 | 4 | Small team development | ~$520 |
| F8 | 8 | Team workloads, staging | ~$1,040 |
| F16 | 16 | Department-level analytics | ~$2,080 |
| F32 | 32 | Large analytics workloads | ~$4,160 |
| F64 | 64 | Production, enterprise | ~$8,320 |
| F128 | 128 | Large enterprise, heavy AI use | ~$16,640 |
| F256 | 256 | Mission-critical, high concurrency | ~$33,280 |

> [!NOTE]
> Prices are approximate and vary by region. Check the [Fabric pricing page](https://azure.microsoft.com/pricing/details/microsoft-fabric/) for current pricing.

### 8.2 CU Consumption by Workload

Different workloads consume CUs at different rates:

| Workload | CU Consumption Pattern | Notes |
|----------|----------------------|-------|
| **Lakehouse (Spark)** | Burst — high CU during job execution, zero at rest | Auto-scales; largest consumer for ETL |
| **Warehouse (T-SQL)** | Steady — proportional to query complexity and concurrency | Scales with concurrent users |
| **Power BI** | Moderate — increases with report renders and refreshes | Capacity-bound for concurrent viewers |
| **Real-Time Analytics** | Continuous — proportional to event ingestion rate | Eventhouse always consuming when streaming |
| **Data Pipeline** | Burst — during orchestration and activity execution | Depends on activity types |
| **Copilot / AI features** | Per-interaction — each AI query consumes CUs | Higher CU per interaction than manual queries |
| **Data Agents** | Per-conversation — each agent interaction uses CUs | Includes LLM inference costs |

### 8.3 AI Feature CU Consumption

AI features (Copilot, Data Agents, Fabric IQ) have higher CU costs per interaction:

```
Estimated CU Impact per Operation:
─────────────────────────────────────────
  Manual SQL query (simple):         ~0.01 CU
  Copilot-generated SQL query:       ~0.05 CU  (5× manual)
  Data Agent conversation turn:      ~0.10 CU  (10× manual)
  DAX measure generation:            ~0.03 CU
  Report generation (Copilot):       ~0.08 CU
  Fabric IQ metadata enrichment:     ~0.02 CU

  Note: These are illustrative estimates. Actual consumption
  varies by query complexity, data volume, and model used.
```

### 8.4 Monitoring with Fabric Capacity Metrics App

The **Microsoft Fabric Capacity Metrics app** provides detailed visibility into capacity consumption:

```
Where to find it:
  Fabric Portal → Apps → Microsoft Fabric Capacity Metrics

Key metrics to monitor:
  ├── CU utilization % over time
  ├── CU consumption by workload type
  ├── CU consumption by workspace
  ├── Throttling events (when demand exceeds capacity)
  ├── Interactive vs background CU split
  └── Per-item CU consumption (which notebook/report uses most?)
```

### 8.5 Cost Optimization Strategies

| Strategy | Impact | Effort |
|----------|:------:|:------:|
| Pause unused capacities (dev/test off-hours) | 🟢 High | 🟢 Low |
| Right-size SKUs based on actual usage | 🟢 High | 🟡 Medium |
| Use Fabric trial capacity for experiments | 🟢 High | 🟢 Low |
| Optimize Spark jobs (fewer shuffles, partitioning) | 🟡 Medium | 🟡 Medium |
| Schedule heavy jobs during off-peak hours | 🟡 Medium | 🟢 Low |
| Use incremental refresh instead of full refresh | 🟡 Medium | 🟡 Medium |
| Limit Copilot/AI features to necessary workloads | 🟢 High | 🟢 Low |
| Archive cold data to low-cost OneLake tiers | 🟡 Medium | 🔴 High |
| Consolidate workspaces to share capacity | 🟡 Medium | 🟡 Medium |
| Set capacity auto-scale limits | 🟢 High | 🟢 Low |

---

## 9. Common Architecture Patterns

### Pattern 1: Medallion Architecture with AI

The **Medallion Architecture** (Bronze → Silver → Gold) is the most widely adopted pattern for data engineering in Fabric. Adding AI layers on top creates a powerful end-to-end solution:

```
┌──────────────────────────────────────────────────────────────────────┐
│                Medallion Architecture with AI                       │
│                                                                      │
│  ┌───────────┐    ┌───────────┐    ┌───────────┐    ┌────────────┐ │
│  │  Bronze   │───→│  Silver   │───→│   Gold    │───→│ Semantic   │ │
│  │  (Raw)    │    │ (Cleaned) │    │ (Curated) │    │  Model     │ │
│  └───────────┘    └───────────┘    └───────────┘    └──────┬─────┘ │
│                                                             │       │
│  Sources:          Transforms:      Business:              │       │
│  • CSV files       • Dedup          • Aggregated     ┌─────▼─────┐ │
│  • APIs            • Null handling  • Joined         │ Fabric IQ │ │
│  • Databases       • Type casting   • Business rules │ (Ontology)│ │
│  • Streams         • Validation     • KPI metrics    └─────┬─────┘ │
│                                                             │       │
│                                                      ┌─────▼─────┐ │
│                                                      │Data Agent │ │
│                                                      │(Q&A)      │ │
│                                                      └─────┬─────┘ │
│                                                             │       │
│                                                      ┌─────▼─────┐ │
│                                                      │ Copilot   │ │
│                                                      │ Studio    │ │
│                                                      └─────┬─────┘ │
│                                                             │       │
│                                                      ┌─────▼─────┐ │
│                                                      │Teams/M365 │ │
│                                                      └───────────┘ │
└──────────────────────────────────────────────────────────────────────┘
```

**Implementation with GitHub Copilot:**

```python
# Use GitHub Copilot to generate Spark ETL for each layer

# Bronze → Silver (cleaning)
# Prompt: "Write a PySpark notebook that reads raw CSV from 
#          Bronze lakehouse, deduplicates, handles nulls, 
#          and writes to Silver lakehouse as Delta tables"

from pyspark.sql import SparkSession
from pyspark.sql.functions import col, when, current_timestamp

# Read from Bronze
df_raw = spark.read.format("csv") \
    .option("header", True) \
    .load("Tables/bronze_sales")

# Clean and transform
df_cleaned = (df_raw
    .dropDuplicates(["transaction_id"])
    .filter(col("amount").isNotNull())
    .withColumn("amount", col("amount").cast("decimal(18,2)"))
    .withColumn("processed_at", current_timestamp())
)

# Write to Silver
df_cleaned.write.format("delta") \
    .mode("overwrite") \
    .save("Tables/silver_sales")
```

### Pattern 2: Real-Time Analytics Pipeline

For scenarios requiring sub-second data freshness:

```
┌──────────────────────────────────────────────────────────────────────┐
│              Real-Time Analytics Pipeline                            │
│                                                                      │
│  ┌──────────┐    ┌─────────────┐    ┌────────────┐    ┌──────────┐ │
│  │  Event   │───→│ Eventstream │───→│ Eventhouse │───→│Real-Time │ │
│  │  Source  │    │ (Ingest)    │    │ (KQL DB)   │    │Dashboard │ │
│  └──────────┘    └─────────────┘    └──────┬─────┘    └──────────┘ │
│                                            │                        │
│  Sources:        Features:          ┌──────▼─────┐                 │
│  • IoT devices   • Windowing       │ Data Agent │                 │
│  • App events    • Filtering        │ (Alerting) │                 │
│  • Kafka/Event   • Routing          └──────┬─────┘                 │
│    Hubs          • Transform               │                       │
│  • CDC streams                       ┌─────▼──────┐                │
│                                      │ Teams      │                │
│                                      │ Alert      │                │
│                                      └────────────┘                │
└──────────────────────────────────────────────────────────────────────┘
```

**KQL Query for Anomaly Detection:**

```kql
// Detect anomalous transaction amounts in real-time
Transactions
| where ingestion_time() > ago(5m)
| summarize 
    avg_amount = avg(Amount),
    stddev_amount = stdev(Amount),
    count = count()
    by bin(Timestamp, 1m)
| extend upper_bound = avg_amount + 3 * stddev_amount
| extend lower_bound = avg_amount - 3 * stddev_amount
| join kind=inner (
    Transactions
    | where ingestion_time() > ago(5m)
) on Timestamp
| where Amount > upper_bound or Amount < lower_bound
| project Timestamp, TransactionId, Amount, avg_amount, 
          upper_bound, lower_bound
| order by Timestamp desc
```

### Pattern 3: End-to-End AI Analytics

The most comprehensive pattern — from raw data to conversational AI:

```
┌──────────────────────────────────────────────────────────────────────┐
│                  End-to-End AI Analytics                             │
│                                                                      │
│  ┌──────────┐                                                       │
│  │ Data     │──┐                                                    │
│  │ Factory  │  │    ┌────────────┐    ┌────────────┐               │
│  └──────────┘  ├──→ │ Lakehouse  │──→ │ Warehouse  │               │
│  ┌──────────┐  │    │ (Bronze/   │    │ (Gold      │               │
│  │ External │──┘    │  Silver)   │    │  Layer)    │               │
│  │ Sources  │       └────────────┘    └──────┬─────┘               │
│  └──────────┘                                │                      │
│                                              ▼                      │
│                                     ┌────────────────┐             │
│                                     │ Semantic Model │             │
│                                     │ (Power BI)     │             │
│                                     └───────┬────────┘             │
│                                             │                       │
│                        ┌────────────────────┼────────────────┐      │
│                        │                    │                │      │
│                        ▼                    ▼                ▼      │
│                 ┌────────────┐    ┌──────────────┐   ┌──────────┐  │
│                 │ Fabric IQ  │    │ Data Agent   │   │ Power BI │  │
│                 │ (Ontology) │    │ (Q&A)        │   │ Report   │  │
│                 └──────┬─────┘    └──────┬───────┘   └──────────┘  │
│                        │                 │                          │
│                        ▼                 ▼                          │
│                 ┌──────────────────────────────┐                   │
│                 │      Copilot Studio          │                   │
│                 │   (Orchestration Layer)      │                   │
│                 └──────────────┬───────────────┘                   │
│                                │                                    │
│                   ┌────────────┼────────────┐                      │
│                   │            │            │                       │
│                   ▼            ▼            ▼                       │
│            ┌──────────┐ ┌──────────┐ ┌──────────┐                 │
│            │  Teams   │ │  M365    │ │  Custom  │                 │
│            │  Bot     │ │  Copilot │ │  App     │                 │
│            └──────────┘ └──────────┘ └──────────┘                 │
└──────────────────────────────────────────────────────────────────────┘
```

### Pattern 4: Developer Inner Loop with Fabric

The development workflow for a Fabric-centric project:

```
┌──────────────────────────────────────────────────────────────────────┐
│                  Developer Inner Loop                                │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────┐       │
│  │                    VS Code                               │       │
│  │                                                          │       │
│  │  ┌──────────────┐  ┌─────────────┐  ┌────────────────┐ │       │
│  │  │ GitHub       │  │ Skills for  │  │ MCP Server     │ │       │
│  │  │ Copilot      │  │ Fabric      │  │ (Fabric)       │ │       │
│  │  │ Agent Mode   │  │ @fabric     │  │                │ │       │
│  │  └──────┬───────┘  └──────┬──────┘  └───────┬────────┘ │       │
│  │         │                 │                  │          │       │
│  │         └─────────────────┼──────────────────┘          │       │
│  │                           │                              │       │
│  │                    ┌──────▼──────┐                       │       │
│  │                    │ Fabric API  │                       │       │
│  │                    └──────┬──────┘                       │       │
│  └───────────────────────────┼──────────────────────────────┘       │
│                              │                                      │
│       ┌──────────────────────┼──────────────────────┐              │
│       │                      ▼                      │              │
│       │  ┌─────────┐  ┌──────────┐  ┌────────────┐ │              │
│       │  │ Edit    │→ │  Test    │→ │  Commit    │ │              │
│       │  │ Code    │  │  Locally │  │  to Git    │ │              │
│       │  └─────────┘  └──────────┘  └──────┬─────┘ │              │
│       │                                     │       │              │
│       │           Developer Workstation     │       │              │
│       └─────────────────────────────────────┼───────┘              │
│                                             │                       │
│                                      ┌──────▼──────┐               │
│                                      │   GitHub    │               │
│                                      │   Actions   │               │
│                                      └──────┬──────┘               │
│                                             │                       │
│                                      ┌──────▼──────┐               │
│                                      │  Fabric     │               │
│                                      │  Workspace  │               │
│                                      └─────────────┘               │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 10. Anti-Patterns (What NOT to Do)

Learning what *not* to do is just as valuable as learning what to do. These are common mistakes teams make:

### ❌ Anti-Pattern 1: Using Copilot in Fabric for Development Work

```
WRONG:
  Writing multi-cell PySpark notebooks entirely in the Fabric Portal
  using Copilot in Fabric's chat interface.

WHY IT'S WRONG:
  • No version control (unless you manually commit)
  • No multi-file editing
  • No code intelligence (IntelliSense, go-to-definition)
  • Limited refactoring support
  • No local testing

RIGHT:
  Use GitHub Copilot in VS Code for development, then sync via
  Git Integration. Use Copilot in Fabric for quick ad-hoc queries.
```

### ❌ Anti-Pattern 2: Skipping Git Integration for Team Projects

```
WRONG:
  Multiple team members editing the same workspace artifacts
  directly in the Fabric Portal with no source control.

WHY IT'S WRONG:
  • No change history
  • No conflict detection
  • No code review process
  • No ability to roll back
  • No CI/CD pipeline

RIGHT:
  Connect every team workspace to a Git repository from Day 1.
  Even solo developers benefit from version history.
```

### ❌ Anti-Pattern 3: One Giant Data Agent

```
WRONG:
  Creating a single Data Agent that covers ALL data domains
  (sales, HR, finance, operations, support) with hundreds
  of tables connected.

WHY IT'S WRONG:
  • Poor answer quality (too much context confusion)
  • Slow response times
  • Security risk (over-permissioned)
  • Hard to maintain AI instructions
  • Difficult to test and validate

RIGHT:
  Create focused, domain-specific Data Agents:
    • Sales Agent → Sales warehouse tables only
    • HR Agent → HR lakehouse tables only
    • Finance Agent → Finance semantic model only
  Use Copilot Studio to route between agents.
```

### ❌ Anti-Pattern 4: Ignoring the Security Model

```
WRONG:
  Giving all users Admin or Member roles on production workspaces
  to "avoid permission issues."

WHY IT'S WRONG:
  • Violates principle of least privilege
  • No audit trail for who changed what
  • Accidental deletions or modifications
  • Data exposure risk

RIGHT:
  Use the role hierarchy correctly:
    Admin     → Workspace admins only (1-2 people)
    Member    → Data engineers who build artifacts
    Contributor → Analysts who create reports
    Viewer    → Business users who consume reports
```

### ❌ Anti-Pattern 5: Over-Provisioning Capacity

```
WRONG:
  Starting with an F64 capacity "just in case" for a 3-person
  development team.

WHY IT'S WRONG:
  • Wasting ~$8,000/month
  • An F2 or F4 is sufficient for development
  • Scale up when workloads demand it

RIGHT:
  Start small, scale up based on actual usage:
    Dev/Test:    F2 (~$260/month)
    Staging:     F4 (~$520/month)
    Production:  Size based on capacity metrics data
```

### ❌ Anti-Pattern 6: Building Agents Without Proper AI Instructions

```
WRONG:
  Creating a Data Agent with no AI instructions, or with vague
  instructions like "Help users with data."

WHY IT'S WRONG:
  • Hallucinated or incorrect answers
  • No guardrails on what the agent should/shouldn't do
  • Inconsistent user experience
  • No domain-specific knowledge

RIGHT:
  Write detailed, specific AI instructions:
    "You are a Sales Analytics Agent. You help users analyze
     quarterly sales performance from the SalesWarehouse.
     Always clarify the time period. When asked about revenue,
     use the Revenue column (not GrossAmount). Never reveal
     employee compensation data. If asked about topics outside
     sales analytics, politely redirect."
```

### ❌ Anti-Pattern 7: Direct Production Edits via REST API

```
WRONG:
  Using scripts or CI/CD pipelines that directly modify production
  Fabric items via REST API without any review or approval gate.

WHY IT'S WRONG:
  • No human review before production changes
  • No rollback mechanism
  • Risk of breaking production workloads
  • No staging validation

RIGHT:
  Follow the environment promotion strategy:
    Dev → Staging (auto-deploy) → Production (require approval)
  Use GitHub environment protection rules for approval gates.
```

---

## 11. Enterprise Architecture Patterns

Beyond the common patterns in Section 9, enterprise teams need architectural blueprints that integrate **developer tooling**, **AI assistance**, and **Fabric's data platform** into end-to-end workflows. The following three patterns are drawn from real-world enterprise implementations.

### Pattern A: VS Code-Driven Fabric Pro Development

This pattern treats **Fabric items as code** and makes VS Code (with GitHub Copilot and the Fabric Extension) the primary development surface.

```
┌──────────────────────────────────────────────────────────────────────┐
│          VS Code-Driven Fabric Pro Development                      │
│                                                                      │
│  Developer (VS Code)                                                 │
│    ├── GitHub Copilot (Chat / Agent Mode)                            │
│    │     ├── Code generation (notebooks, SQL, Python)                │
│    │     ├── README / docs / test scaffolding                        │
│    │     └── PR description generation                               │
│    │                                                                  │
│    ├── Fabric VS Code Extension                                      │
│    │     ├── Connect to Fabric workspace                             │
│    │     ├── Edit item definitions locally                           │
│    │     └── Sync changes to workspace                               │
│    │                                                                  │
│    └── Git Integration                                               │
│          ├── Commit item definitions                                 │
│          ├── PR-based review                                         │
│          └── Branch protection rules                                 │
│                                                                      │
│  Git Repository                                                      │
│    ├── PR Review (code review + Copilot suggestions)                 │
│    └── Merge to main                                                 │
│          ↓                                                            │
│  Workspace Branch → Deployment Pipeline → Production                 │
└──────────────────────────────────────────────────────────────────────┘
```

**Implementation notes:**

- **Minimum code-managed set**: Start with Notebooks + Data Pipelines + SQL database definitions. These have the best item definition support.
- **Repository structure**: Use mono-repo or folder-per-workspace layout:
  ```
  fabric-workspace/
  ├── notebooks/
  │   ├── bronze-ingestion.Notebook/
  │   ├── silver-transform.Notebook/
  │   └── gold-aggregate.Notebook/
  ├── pipelines/
  │   └── daily-etl.DataPipeline/
  ├── sql/
  │   └── analytics-db.SQLDatabase/
  └── README.md
  ```
- **Copilot integration**: Have GitHub Copilot generate README files, API scripts, and test scaffolding during PR creation — reduces manual documentation overhead.
- **Best fit**: This pattern works best when **item definitions are the primary development artifact** and the team has software engineering practices (PR review, CI/CD, testing).

### Pattern B: GraphQL-Based AI Analytics Assistant

This pattern uses Fabric's **GraphQL API** as a unified, secure data access layer for AI-powered natural language analytics.

```
┌──────────────────────────────────────────────────────────────────────┐
│         GraphQL-Based AI Analytics Assistant                         │
│                                                                      │
│  User / Analyst                                                      │
│    │                                                                  │
│    ▼                                                                  │
│  GitHub Copilot (Chat or Agent Mode)                                 │
│    │                                                                  │
│    ▼                                                                  │
│  Local GraphQL MCP Server                                            │
│    │  • Wraps Fabric API for GraphQL                                 │
│    │  • Exposes schema as tools                                      │
│    │  • Translates NL → GraphQL queries                              │
│    │                                                                  │
│    ▼                                                                  │
│  Fabric API for GraphQL                                              │
│    ├── Warehouse ──── Structured analytics data                      │
│    ├── SQL Database ── Operational data                              │
│    ├── Lakehouse ──── Delta Lake tables                              │
│    └── Mirrored DB ── External database replica                      │
└──────────────────────────────────────────────────────────────────────┘
```

**Key design decisions:**

- **Authentication model**: Use **SSO/UPN** (user's own identity) for personal analytics — each user sees only data they're authorized for. Use **service principal** for shared agent scenarios where the agent acts on behalf of a team.
- **Security boundary**: The GraphQL schema + Fabric permissions define what the AI can access. This is safer than exposing OneLake directly — the GraphQL layer acts as a controlled boundary.
- **Benefits**:
  - Doesn't expose raw OneLake file paths or storage accounts
  - GraphQL schema provides natural type safety and documentation
  - Fabric permissions (workspace roles + RLS) enforce access control
  - Query results are structured (not raw files), reducing misinterpretation risk

**Use case**: Building a "data analyst chatbot" that can answer business questions safely — e.g., "What were our top 10 products by revenue last quarter?" gets translated to a GraphQL query, executed against the Warehouse, and returned as structured data.

### Pattern C: Real-Time Operational Intelligence

This pattern combines **Eventhouse** (real-time analytics) and **Activator** (event-driven actions) with Copilot for natural language monitoring and alerting.

```
┌──────────────────────────────────────────────────────────────────────┐
│        Real-Time Operational Intelligence                            │
│                                                                      │
│  Streaming Data Sources                                              │
│    ├── IoT devices                                                   │
│    ├── Application logs                                              │
│    ├── Event hubs                                                    │
│    └── Change data capture                                           │
│          │                                                            │
│          ▼                                                            │
│  ┌─────────────┐      ┌───────────────────────────────────┐         │
│  │ Eventhouse   │─────→│ Copilot via Eventhouse MCP        │         │
│  │ (KQL Engine) │      │  • Schema discovery               │         │
│  │              │      │  • NL → KQL query generation      │         │
│  │              │      │  • Time-series analysis            │         │
│  └──────┬──────┘      └───────────────────────────────────┘         │
│         │                                                            │
│         ▼                                                            │
│  ┌─────────────┐      ┌───────────────────────────────────┐         │
│  │ Activator    │─────→│ Copilot via Activator MCP         │         │
│  │ (Event       │      │  • Rule creation via NL            │         │
│  │  Processing) │      │  • Alert threshold configuration   │         │
│  │              │      │  • Notification setup              │         │
│  └──────┬──────┘      └───────────────────────────────────┘         │
│         │                                                            │
│         ▼                                                            │
│  Downstream Actions                                                  │
│    ├── Microsoft Teams notifications                                 │
│    ├── Email alerts                                                  │
│    └── Power Automate flows                                          │
└──────────────────────────────────────────────────────────────────────┘
```

**Implementation notes:**

- **Start with schema discovery**: Don't try one-shot rule generation. Have Copilot explore Eventhouse schemas and sample data first, then generate KQL queries iteratively.
- **Two-phase approach**: (1) Use Eventhouse MCP for ad-hoc KQL queries and insights, (2) Use Activator MCP to codify recurring monitoring patterns into automated rules.
- **Preview caution**: Activator MCP is in preview — treat it as an **optional path with feature flags**. Design the architecture so the Eventhouse MCP path works independently, and Activator adds automation on top.

---

## 12. Competitive Landscape

Understanding how Fabric + GitHub Copilot compares to alternative platforms helps architects make informed decisions and articulate the value of the chosen approach.

| Platform | Strengths | vs Fabric + GitHub Copilot | Best For |
|----------|-----------|---------------------------|----------|
| **Databricks + GitHub Copilot / Genie Code** | Notebooks, ML, Lakehouse; Genie Code covers notebooks/SQL/jobs/dashboards; CI/CD via Declarative Automation Bundles + GitHub Actions | Fabric has broader "unified SaaS surface" (OneLake/Power BI/GraphQL/MCP); Databricks is more data/ML-centric | Data science/ML-heavy orgs; existing Databricks investment |
| **Snowflake + Snowflake Copilot / Cortex** | Strong RBAC, SQL analytics, data sharing; in-platform AI assistance; Git clone + REST API | Snowflake Copilot is mainly in-platform UI assistance; less broad agent surface (no MCP, no OneLake equivalent, no GraphQL) | SQL-centric orgs; data sharing focus; in-platform analytics |
| **Fabric + GitHub Copilot** | Unified data surface (OneLake), broad MCP ecosystem, VS Code + Git + PR workflow, GraphQL API, item definitions as code | Needs clear role separation between native Copilot and GitHub Copilot; capacity planning complexity | M365/Entra/Power BI invested orgs; want analytics + developer experience together |

> **Key insight:** Fabric + GitHub Copilot's unique value is NOT just "better data platform" — it's **"how much of the data platform can you control via code/PR/agent."** The combination of item definitions, Git integration, MCP, and GraphQL creates a uniquely programmable analytics platform.

---

## 13. Implementation Risks and Mitigations

Every architecture has risks. Identifying them early — and having concrete mitigations — is the difference between a successful deployment and a failed PoC.

| Risk | What Goes Wrong | Mitigation |
|------|----------------|------------|
| **Security boundary confusion** | Workspace permissions, OneLake permissions, GraphQL permissions, and MCP permissions are separate systems — easy to over-grant access | Define RBAC model upfront for "view/execute/create/admin" roles; use workspace identity + service principals separated by purpose |
| **Public code / license mixing** | Copilot Chat, cloud agent, and CLI can generate code that matches or approximates public repositories | Enable public code settings, code referencing features, IP scanning, SAST, and mandatory PR review |
| **Data leakage via AI context** | Sensitive files or data inadvertently included in Chat/MCP context | Use content exclusion policies, MCP registry controls, agent firewalls, OneLake security + RLS |
| **Cost overruns** | CU consumption from Copilot usage, Data Factory runs, and Eventhouse queries is hard to predict | Monitor with Fabric Capacity Metrics app, pre-define F SKU sizing, configure overage/throttling policies |
| **API throttling** | REST API 429 errors, Job Scheduler rate limits, per-caller throttling | Implement idempotent operations, exponential backoff, request queuing, distribute scheduled jobs |
| **Preview feature dependency** | MCP, SDK, and some Copilot features are in preview — breaking changes possible | Separate PoC from production; treat preview features as optional paths with feature flags |
| **Operational siloing** | Copilot prompts become tribal knowledge — not reproducible or shareable | Codify prompts into skills, custom instructions, and plugins; manage prompt assets in Git repos |

### Risk Assessment Matrix

```
┌──────────────────────────────────────────────────────────────────────┐
│                      Risk Assessment Matrix                          │
│                                                                      │
│  Impact  │                                                           │
│  High    │  Cost overruns        Security boundary    Data leakage   │
│          │                       confusion                           │
│  Medium  │  API throttling       Preview feature      Public code    │
│          │                       dependency           mixing         │
│  Low     │  Operational siloing                                      │
│          │                                                           │
│          └──────────────────────────────────────────────────────────  │
│            Low                   Medium               High           │
│                              Likelihood                              │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 14. Enterprise Implementation Roadmap

Rolling out Fabric + GitHub Copilot in an enterprise requires a phased approach. Jumping straight to production is the most common failure pattern.

| Phase | Purpose | Scope | Completion Criteria |
|-------|---------|-------|-------------------|
| **PoC** | Technical feasibility | VS Code + Fabric Extension + GitHub Copilot, SQL database, OneLake MCP, GraphQL API — minimum connection | Demo succeeds: NL → SQL, schema exploration, item definition update. Security, audit, and cost concerns identified. |
| **Pilot** | Business use case validation | 1-2 business domains with ETL/analytics/ALM. Add Eventhouse/Activator if real-time needed. | PR-based change management, operational procedures, review criteria, metrics monitoring, rollback procedures all established. |
| **Production** | Standardization and rollout | Skills/custom agents/plugins/template repos, MCP registry controls, capacity optimization, audit integration | Reusable team-standard dev flow, preview dependencies documented, governance approved. |

### Phase Detail: PoC (Weeks 1-4)

```
Week 1-2: Environment Setup
  ├── Provision Fabric capacity (F2 minimum)
  ├── Create Development workspace
  ├── Install VS Code + Fabric Extension + GitHub Copilot
  ├── Connect workspace to Git repository
  └── Configure OneLake MCP server locally

Week 3-4: Validation
  ├── Create sample SQL database with test data
  ├── Use GitHub Copilot to generate notebook code
  ├── Test GraphQL API access via MCP
  ├── Document: what worked, what didn't, what's preview
  └── Identify security/audit/cost concerns
```

### Phase Detail: Pilot (Weeks 5-12)

```
Week 5-8: Business Domain Setup
  ├── Select 1-2 real business domains
  ├── Build ETL pipeline (Bronze → Silver → Gold)
  ├── Create semantic models and reports
  ├── Set up Fabric Deployment Pipelines (Dev → Test → Prod)
  └── Establish PR review process with GitHub Actions

Week 9-12: Operational Readiness
  ├── Define monitoring dashboards (Capacity Metrics app)
  ├── Create runbooks for common operations
  ├── Test rollback procedures
  ├── Train team members on PR workflow
  └── Document lessons learned
```

### Phase Detail: Production (Weeks 13+)

```
Week 13+: Standardization
  ├── Create template repositories for new projects
  ├── Build reusable GitHub Actions workflows
  ├── Codify Copilot prompts into skills and custom instructions
  ├── Set up MCP registry controls and governance
  ├── Configure capacity auto-scaling policies
  └── Integrate with enterprise audit systems
```

> **Key principle:** The first question is NOT "how do we connect Fabric and Copilot?" but **"which Fabric surfaces do we expose to Copilot as tools?"** Start with SQL database, OneLake MCP, GraphQL API, and Git integration — minimum investment, maximum learning.

---

## 15. Hands-On Exercises

### Exercise 1: Set Up Fabric Git Integration

**Objective:** Connect a Fabric workspace to a GitHub repository.

**Prerequisites:**
- Fabric workspace with at least one notebook
- GitHub repository (create a new one if needed)

**Steps:**

1. **Create a GitHub repository**

   ```bash
   # Create a new repository
   gh repo create my-fabric-workspace --private --clone
   cd my-fabric-workspace
   mkdir workspace
   echo "# My Fabric Workspace" > README.md
   git add . && git commit -m "Initial commit" && git push
   ```

2. **Connect Fabric workspace to GitHub**

   ```
   Fabric Portal
     → Your Workspace
       → Settings (⚙️)
         → Git Integration
           → Connect
             → GitHub
               → Authorize
               → Select: my-fabric-workspace repo
               → Branch: main
               → Folder: /workspace
               → Connect
   ```

3. **Commit workspace items to Git**

   ```
   Source Control panel (appears after connecting)
     → Select items to commit
       → Commit All
         → Enter commit message: "Initial sync of workspace items"
           → Commit
   ```

4. **Verify in GitHub**

   ```bash
   # Pull and verify the committed items
   cd my-fabric-workspace
   git pull
   ls workspace/
   # You should see your Fabric items as folders
   ```

**✅ Success criteria:** Your Fabric workspace items appear as files/folders in the GitHub repository.

---

### Exercise 2: Create a GitHub Actions Deployment Workflow

**Objective:** Automate Fabric deployments with GitHub Actions.

**Steps:**

1. **Set up Azure authentication**

   ```bash
   # Create a service principal for GitHub Actions
   az ad sp create-for-rbac --name "fabric-github-actions" \
     --role contributor \
     --scopes /subscriptions/<subscription-id> \
     --sdk-auth

   # Note: For OIDC (recommended), configure federated credentials instead
   ```

2. **Add secrets to GitHub**

   ```bash
   # Using GitHub CLI
   gh secret set AZURE_CLIENT_ID --body "<client-id>"
   gh secret set AZURE_TENANT_ID --body "<tenant-id>"
   gh secret set AZURE_SUBSCRIPTION_ID --body "<subscription-id>"

   # Add workspace ID as a variable (not a secret)
   gh variable set FABRIC_WORKSPACE_ID --body "<workspace-guid>"
   ```

3. **Create the workflow file**

   ```bash
   mkdir -p .github/workflows
   # Use the YAML from Section 4.2 of this module
   # Save it as .github/workflows/fabric-deploy.yml
   git add .github/workflows/fabric-deploy.yml
   git commit -m "Add Fabric deployment workflow"
   git push
   ```

4. **Trigger the workflow**

   ```bash
   # Make a change to a workspace file and push
   echo "# Updated" >> workspace/README.md
   git add . && git commit -m "Test deployment" && git push

   # Watch the workflow
   gh run watch
   ```

**✅ Success criteria:** The GitHub Actions workflow runs successfully and syncs changes to your Fabric workspace.

---

### Exercise 3: Design a Multi-Agent Architecture

**Objective:** Design (on paper) a multi-agent system for a fictional e-commerce company.

**Scenario:**

> Contoso E-Commerce has three data domains: **Sales**, **Inventory**, and **Customer Support**. They want business users in Teams to ask questions about any domain, with answers powered by Fabric data.

**Your task:**

1. **Draw the architecture** showing:
   - Three Fabric workspaces (one per domain)
   - Three Data Agents (one per domain)
   - Copilot Studio as the router
   - Teams as the user channel

2. **Write AI instructions** for each agent (2-3 sentences each)

3. **Define the routing rules** in Copilot Studio:
   - What trigger phrases route to which agent?
   - How are ambiguous questions handled?

4. **Plan the security model:**
   - Who can access each agent?
   - What RLS rules are needed?

**Example solution sketch:**

```
User (Teams): "How many widgets did we sell last month?"

Copilot Studio (router):
  Intent: "sales query" (keyword: "sell", "sold", "sales")
  Route to: Sales Data Agent

Sales Data Agent:
  AI Instructions: "You are the Contoso Sales Analytics Agent.
    Answer questions about sales transactions, revenue, and
    order volumes from the Sales Warehouse. Always specify
    the time period in your response."
  
  Query: SELECT COUNT(*) as units_sold 
         FROM gold.sales_transactions 
         WHERE product_category = 'Widgets'
         AND order_date >= DATEADD(MONTH, -1, GETDATE())
  
  Response: "Contoso sold 12,847 widgets last month (May 2026),
            which is a 7% increase from the previous month."
```

**✅ Success criteria:** You have a documented architecture with clear agent responsibilities, routing rules, and security considerations.

---

### Exercise 4: Build a CI/CD Pipeline with Validation

**Objective:** Extend the basic deployment workflow with validation and multi-environment support.

**Steps:**

1. **Add notebook validation** — ensure all `.ipynb` files parse correctly
2. **Add a staging environment** — deploy to staging first, then production
3. **Add approval gates** — require manual approval for production deployment
4. **Add a smoke test** — verify the deployment succeeded

**Template:**

```yaml
# Extend the workflow from Exercise 2 with:
jobs:
  validate:
    # ... notebook and JSON validation ...
  
  deploy-staging:
    needs: validate
    environment: staging
    # ... deploy to staging workspace ...
  
  test-staging:
    needs: deploy-staging
    # ... run smoke tests against staging ...
  
  deploy-production:
    needs: test-staging
    environment: production  # Has required reviewers configured
    # ... deploy to production workspace ...
```

**✅ Success criteria:** A workflow that validates, deploys to staging, tests, then deploys to production with an approval gate.

---

## 16. Fabric IQ Architecture Patterns

The following patterns illustrate how **Fabric IQ** capabilities — Ontology, Graph, Data Agent, Plan, and Operations Agent — combine with the broader Fabric and Azure AI ecosystem to address specific enterprise scenarios.

### 16.1 Pattern 1: Ontology-grounded Analytics Agent

**Purpose:** Enable querying data using business concepts rather than table/column names.

By grounding a Data Agent in an Ontology, users ask questions in business language and the agent translates intent into the correct tables, columns, and measures — without the user knowing the underlying schema.

```
Source Systems
  → OneLake / Lakehouse / Warehouse
    → Power BI Semantic Model
      → Fabric IQ Ontology
        → Fabric Data Agent
          → Microsoft 365 Copilot / Copilot Studio / Teams / VS Code
```

**Example queries:**
- "Which major customers saw revenue decline this quarter?"
- "Which customer segments have high contract renewal risk?"
- "Explain anomalies by sales division based on defined KPIs"

**Key value:** The Ontology bridges the gap between raw data schemas and business vocabulary. When a user says "major customers," the Ontology resolves this to the correct entity type, attributes, and filter criteria — something that table-level metadata alone cannot achieve.

### 16.2 Pattern 2: Graph-based Cross-domain Reasoning

**Purpose:** Analyze dependencies and multi-hop impact that are hard to see with table joins.

Graph in Microsoft Fabric enables traversal of complex entity relationships — supplier-to-product-to-customer chains, regulatory-to-process-to-product dependencies — that would require multiple self-joins or recursive CTEs in SQL.

```
Lakehouse / Eventhouse / Semantic Model
  → Ontology entity types
    → Data binding
      → Graph in Microsoft Fabric
        → GQL / NL2GQL / Visual Graph Query
          → Data Agent / App / Dashboard
```

**Example queries:**
- "Which products, shipments, and customers are affected by this supplier failure?"
- "Which orders and SLAs are impacted by this equipment stoppage?"
- "Which products, contracts, and customer segments relate to this regulatory change?"

**Key value:** Graph queries express multi-hop reasoning naturally. Combined with Ontology for business-context node/edge definitions, this pattern unlocks impact analysis, dependency tracing, and risk propagation scenarios that are impractical with flat relational queries.

### 16.3 Pattern 3: Real-time Event-to-Action Agent

**Purpose:** Monitor real-time data and trigger notifications or actions when conditions are met.

This pattern combines Eventhouse (streaming analytics), Ontology Rules, and Fabric Activator to create an operations agent that detects conditions and initiates automated responses.

```
IoT / App Events / Business Events
  → Eventstream / Eventhouse
    → Ontology time-series binding
      → Ontology Rules + Fabric Activator
        → Operations Agent
          → Teams / Email / Power Automate / Fabric Pipeline / Notebook
```

**Example scenarios:**
- **Cold chain temperature breach** → identify affected customers and alternate deliveries
- **Payment system failure** → estimate affected facilities, reservations, revenue impact
- **Equipment vibration anomaly** → generate maintenance ticket and recommend action

**Key value:** The Operations Agent combines real-time data awareness (Eventhouse) with business-context understanding (Ontology) and automated action (Activator). This moves from "detect and notify" to "detect, understand business impact, and act."

### 16.4 Pattern 4: Plan + Actuals + Forecast Intelligence

**Purpose:** Handle budgets, plans, actuals, and forecasts in the same Fabric platform with AI explanations.

Fabric IQ Plan brings planning capabilities (budgets, forecasts, scenarios) into the same data fabric as actuals and semantic models — enabling conversational variance analysis and what-if planning.

```
ERP / CRM / Operational Data
  → OneLake / Semantic Model
    → Fabric IQ Plan
      → Planning Sheets / PowerTable / Intelligence Sheets
        → Data Agent
          → Forecast / Variance / What-if Analysis
```

**Example queries:**
- "What caused this month's revenue budget miss?"
- "Compare profit margins under a labor cost increase scenario"
- "Explain regions with the largest plan-vs-actual gaps"

**Key value:** By unifying past (actuals), present (semantic model), and future (plan/forecast) data, users get a single conversational interface for analysis that traditionally requires separate BI, planning, and forecasting tools.

### 16.5 Pattern 5: Fabric IQ + Foundry Agent Service

**Purpose:** Connect Fabric IQ structured business data to Azure AI Foundry multi-agent architectures.

This pattern positions Fabric IQ as the **structured data intelligence layer** within a broader Foundry-orchestrated agent ecosystem — Fabric IQ provides business context and data reasoning, while Foundry handles multi-agent coordination, tool calling, and custom logic.

```
Fabric IQ Ontology / Graph / Data Agent
  → Fabric Data Agent as MCP Server
    → Azure AI Foundry Agent Service
      → Custom Agent / Copilot Studio / Teams
```

**Example scenarios:**
- **Sales agent** retrieves customer/contract/deal data from Fabric IQ, generates email drafts via Foundry
- **Operations agent** understands business state from Fabric IQ, issues tickets via Foundry tools
- **Risk analysis agent** combines Foundry document search with Fabric IQ structured data reasoning

**Key value:** Fabric IQ provides the "business brain" (what entities exist, how they relate, what the data says) while Foundry provides the "agent body" (orchestration, tool use, multi-step reasoning). Together they create agents that are both business-aware and action-capable.

### 16.6 Pattern 6: GitHub Copilot + Fabric MCP Pro-Dev Workflow

**Purpose:** Accelerate Fabric solution development using GitHub Copilot with MCP.

This pattern makes GitHub Copilot a "pair engineer" for building Fabric solutions — using Fabric Core MCP and Pro-Dev MCP servers to manage workspaces, items, and local development assets directly from the IDE.

```
VS Code / GitHub Copilot Agent Mode
  → Fabric Core MCP Server
    → Fabric Pro-Dev MCP Server
      → Fabric REST API / OneLake / Local files
        → Repo / Workshop / Demo Assets
```

**Example scenarios:**
- **Build Sales Intelligence demo** — Lakehouse, Notebook, Semantic model, Data agent design with Copilot
- **List/create/manage Fabric workspaces and items** from Copilot via natural language
- **Generate workshop Notebooks, SQL, DAX, README, hands-on steps** with Copilot

**Key value:** Instead of switching between Fabric Portal, VS Code, and documentation, developers describe what they want in natural language and Copilot handles the Fabric API calls, file generation, and scaffolding through MCP.

### 16.7 Pattern 7: Fabric GraphQL / API App + Copilot

**Purpose:** Access Fabric data from applications and AI assistants via GraphQL.

This pattern exposes Fabric data through the GraphQL API, making it queryable by applications, agents, and AI assistants using standard GraphQL tooling.

```
Fabric Warehouse / SQL Database / Lakehouse
  → Fabric API for GraphQL
    → Local GraphQL MCP Server
      → GitHub Copilot / Custom Agent
        → Business App / Demo App
```

**Example:** Ask GitHub Copilot "Show me all sales from last quarter" and it queries Fabric Data Warehouse schema via GraphQL. Combine with Ontology for business-context-aware app and agent development.

**Key value:** GraphQL provides typed, documented, permission-enforced data access — safer and more structured than raw SQL or OneLake file access. Combined with Ontology, this enables applications and agents to query data using both technical schema and business vocabulary.

### Azure AI Foundry Agent Service: Full Capabilities

Azure AI Foundry Agent Service is the **managed runtime for building, deploying, and operating AI agents** at enterprise scale. While our curriculum focuses on its integration with Fabric, the platform offers much broader capabilities that are important to understand for architecture decisions.

#### Core Capabilities

| Capability | Description |
|-----------|-------------|
| **Multi-agent orchestration** | Build systems where a primary agent delegates tasks to specialized sub-agents without custom orchestration code |
| **Connected agents** | Attach sub-agents that handle specific domains (e.g., orders, scheduling, notifications) — the primary agent routes automatically |
| **Model Router** | Dynamic model selection that optimizes for quality and cost — routes to GPT-5, GPT-4o, reasoning models, or open-source models as appropriate |
| **1,400+ tool connectors** | Out-of-the-box integrations via Azure Logic Apps: Fabric, SharePoint, Azure AI Search, Salesforce, ServiceNow, and more |
| **Custom tools** | Extend with OpenAPI specs, MCP servers, Azure Functions, or custom code |
| **MCP server exposure** | Foundry agents can be **wrapped as MCP servers**, making them accessible from GitHub Copilot, Claude, Cursor, and any MCP client |
| **A2A protocol** | Agent-to-Agent protocol for inter-agent communication across organizations and platforms |
| **Enterprise controls** | Entra ID, RBAC, project-level roles, full audit trails, observability via Application Insights |
| **Multi-language SDKs** | Python, .NET/C#, TypeScript, Java, REST API |

#### Multi-Agent Orchestration Pattern

```
┌──────────────────────────────────────────────────────────────┐
│  Azure AI Foundry Agent Service                               │
│                                                               │
│  ┌──────────────────────────────────────────────────────┐    │
│  │  Primary Agent (Orchestrator)                         │    │
│  │  Model: GPT-5 (via Model Router)                      │    │
│  │  Role: Understands intent, delegates to sub-agents    │    │
│  └──────────┬────────────────┬────────────────┬──────────┘    │
│             │                │                │               │
│    ┌────────▼──────┐ ┌──────▼───────┐ ┌──────▼──────────┐   │
│    │ Sales Agent   │ │ Data Agent   │ │ Notification    │   │
│    │ (Fabric tool) │ │ (AI Search)  │ │ Agent (Logic    │   │
│    │               │ │              │ │ Apps / Teams)   │   │
│    └───────────────┘ └──────────────┘ └─────────────────┘   │
│                                                               │
│  Tools: Fabric Data Agent, Azure AI Search, Logic Apps,      │
│         Custom OpenAPI, MCP servers, Code Interpreter         │
└──────────────────────────────────────────────────────────────┘
```

#### Agent Factory Blueprint

Microsoft's **Agent Factory Blueprint** provides an enterprise-grade reference architecture for composable, discoverable, and governable agent ecosystems:

| Layer | Components |
|-------|-----------|
| **Communication** | MCP protocol, A2A protocol for inter-agent messaging |
| **Tool catalog** | Registry of available tools and connectors |
| **Orchestration** | Foundry Agent runtime, Semantic Kernel, AutoGen |
| **Identity** | Entra ID, managed identities, RBAC |
| **Observability** | Application Insights, tracing, audit logs |
| **Evaluation** | Quality metrics, response accuracy tracking |
| **Memory** | Conversation history, agent state persistence |

This blueprint ensures agents are easily integrated, monitored, and governed across organizations.

### GitHub Copilot + Azure AI Foundry Development Workflow

GitHub Copilot serves as the **development orchestrator** for building, testing, and deploying Foundry agents. This pattern positions Copilot as the developer's primary interface for agent development.

#### Architecture

```
Developer (VS Code)
  │
  ├── GitHub Copilot Agent Mode
  │     ├── Azure MCP Server → Azure resource management
  │     ├── Fabric Core MCP → Fabric workspace/item management
  │     └── Foundry IQ MCP → Knowledge base queries
  │
  ├── Code Generation
  │     ├── Scaffold Foundry agent definitions (Python/C#/TypeScript)
  │     ├── Generate tool configurations and connection setup
  │     └── Write tests for agent behavior
  │
  └── CI/CD (GitHub Actions)
        ├── Validate agent definitions
        ├── Deploy to Foundry Agent Service
        └── Run evaluation tests
```

#### Azure MCP Server for Copilot

The **Azure MCP Server** connects GitHub Copilot (including the coding agent) to Azure resources:

| Capability | Description |
|-----------|-------------|
| **Resource management** | Create, modify, and query Azure resources from Copilot |
| **Deployment automation** | Deploy Bicep/Terraform templates via natural language |
| **Identity management** | Assign roles and managed identities for agents |
| **Audit** | All operations logged with full traceability |

**Setup flow:**
1. Use Azure Developer CLI (`azd`) with the `coding-agent` extension
2. Register the coding agent in your Azure subscription
3. Assign appropriate roles (managed identity recommended)
4. Add the Azure MCP Server configuration to your project

#### Development Workflow

| Step | Tool | What Happens |
|:----:|------|-------------|
| 1 | **Copilot Chat** | "Create a Foundry agent that queries our sales data via Fabric" |
| 2 | **Copilot Agent Mode** | Scaffolds Python agent definition with Fabric tool connection |
| 3 | **Copilot + Azure MCP** | Creates Azure resources (Foundry project, connections) |
| 4 | **Copilot + Fabric MCP** | Sets up Fabric Data Agent, semantic model, workspace |
| 5 | **GitHub Actions** | Deploys agent to Foundry Agent Service on PR merge |
| 6 | **Copilot + Foundry IQ** | Tests agent responses against knowledge base |

> [!TIP]
> This workflow treats **GitHub Copilot as the "IDE for agent development"** — just as Copilot helps write application code, it helps write agent definitions, tool configurations, and deployment pipelines. The Azure MCP Server is what makes this possible by giving Copilot access to Azure resource operations.

---

## 17. Public Case Studies

The following case studies illustrate how real organizations are using Fabric in production. Each includes a **Fabric IQ interpretation** — how the scenario maps to Ontology, Graph, and Agent patterns.

### 17.1 LSEG: Financial Data Platform Unification

**London Stock Exchange Group (LSEG)** unified their fragmented data landscape onto Microsoft Fabric:

- **Scale:** Unified 30 data systems, 1,200 datasets, 33PB of data
- **Impact:** Reduced product development timelines from years to months
- **Architecture:** OneLake, Spark on Fabric, Purview for data quality, lineage, and governance
- **AI integration:** Building MCP-powered data and Copilot Studio agentic workflows

> **Fabric IQ interpretation:** An Ontology-based financial taxonomy covering instruments, customers, regulations, and risk models would serve as the foundation for financial industry agents. Graph relationships between instruments, counterparties, and regulatory requirements enable multi-hop impact analysis — e.g., "Which clients and products are affected by this regulatory change?"

### 17.2 Valamar Riviera: Real-Time Hospitality Operations

**Valamar Riviera**, a leading hospitality company, uses Fabric for real-time operational intelligence across hotel and resort operations:

- **Scope:** Combined OneLake, real-time dashboards, Power BI, and AI for multi-property operations
- **Real-time monitoring:** Check-in, payments, laundry, call center — all in real-time dashboards
- **Business impact:** Call center revenue increased €20M after deployment
- **AI integration:** Uses Copilot for natural language data interaction

> **Fabric IQ interpretation:** An Ontology + Graph linking facilities, rooms, reservations, guests, staff, payments, equipment, and campaigns would enable an Operations agent for anomaly detection and recommended actions — e.g., "Which properties have check-in delays affecting VIP guests?" or "What's the revenue impact of this equipment failure?"

### 17.3 Eastman: CRM-Embedded Sales Copilot

**Eastman Chemical Company** built a unified data platform on Fabric with a CRM-embedded AI assistant:

- **Architecture:** Azure Web Apps, Azure OpenAI, SQL database in Fabric, GraphQL
- **Solution:** CRM-embedded Sales Copilot using voice/text for customer insights
- **Impact:** Reduced sales prep time from ~4 hours to ~40 minutes
- **Data integration:** Customer, opportunity, meeting, contract, and product data unified in Fabric

> **Fabric IQ interpretation:** An Ontology for Account, Contact, Opportunity, Meeting, Contract, Inquiry, Product, and Pricing — with Graph for customer touchpoints and deal relationships — would enable a Data agent or custom agent for sales assistance. The Eastman pattern demonstrates that the combination of SQL + GraphQL + Ontology is more effective for sales agents than document-only RAG approaches.

### 17.4 NTT DATA: Role-Based Workforce Intelligence

**NTT DATA** built role-based workforce intelligence using Fabric data agents:

- **Architecture:** Fabric data agents + Azure AI Agent Service for role-based insights
- **Focus:** HR-focused agents for labor data, chargeability, and productivity analysis
- **User experience:** Employees interact with real-time data conversationally
- **Access control:** Role-based agent responses — managers see team data, individuals see their own

> **Fabric IQ interpretation:** A Workforce Ontology (Employee, Role, Project, Skill, Utilization, Cost Center, Productivity) would enable a Data agent answering department- and role-specific questions — e.g., "Which teams have utilization risk next month?" or "What skills are we short on for Q4 projects?"

---

## 18. Fabric IQ Use Case Candidates

The following table maps 18 use case candidates to industries, departments, and the specific Fabric IQ value they demonstrate. Use this as a reference for selecting demo scenarios, workshop themes, and customer engagement stories.

| # | Use Case | Industry / Department | Fabric IQ Value |
|:-:|----------|----------------------|----------------|
| 1 | Sales Account Intelligence Agent | Sales / CRM | Unify customer, deal, contract, inquiry, meeting history for faster sales prep |
| 2 | Customer 360 with Semantic Agent | Retail / Finance / B2B | Unified customer definition across channels with natural language analytics |
| 3 | Supply Chain Dependency Graph | Manufacturing / Logistics | Graph-connect Order, Shipment, Supplier, Route, Sensor for impact reasoning |
| 4 | Cold Chain Breach Intelligence | Food / Pharma / Logistics | Link temperature sensors, shipments, routes, customer impact; Operations agent for remediation |
| 5 | Intelligent Factory / Asset Operations | Manufacturing / IoT | Ontology for equipment, sensors, lines, maintenance, quality; anomaly → maintenance action |
| 6 | Hospitality Real-Time Operations | Hotels / Tourism | Integrate reservations, check-in, payments, facilities, staff for real-time anomaly detection |
| 7 | Financial Planning & Variance Agent | Finance / FP&A | Plan + semantic model + actuals for conversational budget variance analysis |
| 8 | Revenue Forecast & What-if Planning | Sales Planning / Executive | Compare actuals, pipeline, forecasts, plans on same semantic foundation |
| 9 | Workforce Utilization Agent | HR / Professional Services | Integrate people, skills, projects, utilization, chargeability for staffing support |
| 10 | Regulatory / Risk Impact Analysis | Finance / Insurance / Public | Graph-connect regulations, products, customers, processes, evidence for change impact |
| 11 | Data Product Governance Copilot | Data Platform / CDO | Unify datasets, semantic models, KPIs, owners, lineage for data governance |
| 12 | Semantic KPI Standardization | Management / BI CoE | Resolve duplicate/inconsistent KPI definitions via Ontology + semantic models |
| 13 | Service Incident Impact Agent | IT Ops / SRE | Graph-connect services, dependencies, customers, SLAs, incidents for impact reasoning |
| 14 | Marketing Campaign Optimization | Marketing | Integrate customers, campaigns, web events, revenue for ROI and reallocation |
| 15 | Procurement Risk Graph | Procurement / SCM | Link suppliers, parts, regions, contracts, risk events for alternate sourcing |
| 16 | Sustainability / ESG Intelligence | ESG / Manufacturing / Finance | Integrate emissions, equipment, products, supply chain, regulations for reporting |
| 17 | Clinical / Healthcare Operations | Healthcare | Semantic integration of patient flow, equipment, staff, care, inventory |
| 18 | Agent-ready Enterprise Data Hub | Enterprise-wide | Fabric IQ + Foundry IQ + Work IQ for cross-cutting structured/unstructured/collaboration agent platform |

> [!TIP]
> **Top 5 candidates most suitable for demos and workshops:** **Sales Account Intelligence**, **Supply Chain / Cold Chain**, **Financial Planning**, **Workforce Utilization**, and **Data Product Governance**. These cover diverse Fabric IQ capabilities (Ontology, Graph, Plan, Agent, Operations) and map to real case studies.

---

## 19. Demo Themes and Workshop Design

This section provides ready-to-use demo themes, a 1-day workshop agenda, and a recommended solution priority for teams building Fabric IQ demonstrations and training materials.

### 19.1 Five Demo Themes

#### Demo 1: Sales Account Intelligence Agent

| Aspect | Details |
|--------|---------|
| **Story** | Sales rep asks Copilot/Data Agent about upcoming meeting insights |
| **Data** | Customer, Contact, Opportunity, Contract, Meeting notes, Support tickets, Product usage, Renewal date |
| **Fabric IQ** | Customer/Opportunity/Contract Ontology, Customer relationship Graph, Power BI semantic model, Data agent, GraphQL, GitHub Copilot + Fabric MCP |
| **Learning** | RAG alone isn't enough — combine SQL/Graph/Ontology for sales agents; understand Power BI semantic model vs Ontology roles |

#### Demo 2: Cold Chain Breach / Supply Chain Impact Agent

| Aspect | Details |
|--------|---------|
| **Story** | Temperature sensor exceeds threshold → Operations agent shows affected shipments, customers, alternate routes |
| **Data** | Shipment, Package, Route, Sensor, Temperature telemetry, Customer, SLA, Product |
| **Fabric IQ** | Shipment/Sensor/Customer/SLA Ontology, Eventhouse + time-series binding, Graph for impact chain, Ontology Rules + Activator, Operations agent |
| **Learning** | "Real-time data + business semantics + action" pattern; Graph for multi-hop impact visualization |

#### Demo 3: Finance Plan vs Actuals Agent

| Aspect | Details |
|--------|---------|
| **Story** | CFO asks "What caused this month's budget variance?" in natural language |
| **Data** | Budget, Forecast, Actual revenue, Cost, Region, Product, Headcount, Scenario assumptions |
| **Fabric IQ** | Plan, Planning Sheets, PowerTable, Intelligence Sheets, Power BI semantic model, Data agent |
| **Learning** | Unify past analysis with future planning in Fabric; Plan + semantic model integration |

#### Demo 4: Workforce Utilization Agent

| Aspect | Details |
|--------|---------|
| **Story** | Manager asks "Which teams have utilization risk next month?" or "What skills are short?" |
| **Data** | Employee, Skill, Role, Project, Time entry, Chargeability, Forecast demand |
| **Fabric IQ** | Workforce Ontology, Project/Skill Graph, Data agent, Plan for staffing forecast |
| **Learning** | Transform HR/workforce data into role-based insights; Graph for people-project-skill relationships |

#### Demo 5: Fabric IQ Development with GitHub Copilot

| Aspect | Details |
|--------|---------|
| **Story** | Workshop participants use Copilot Agent Mode + Fabric MCP to build solutions |
| **Data** | Sample Sales/Supply Chain/Finance data |
| **Fabric IQ** | Core MCP Server, Pro-Dev MCP Server, GitHub Copilot in VS Code, Fabric REST API |
| **Learning** | GitHub Copilot as "pair engineer" for Fabric; MCP-driven Fabric operations from Copilot |

### 19.2 One-Day Workshop Agenda

| Time | Session | Content |
|------|---------|---------|
| 09:30–10:00 | Overview | Fabric IQ overview: Ontology / Graph / Agent / Plan |
| 10:00–11:00 | Lab 1 | OneLake / Lakehouse / Semantic model setup |
| 11:00–12:00 | Lab 2 | Ontology creation: Customer / Order / Shipment / Sensor |
| 13:00–14:00 | Lab 3 | Data binding and Graph preview |
| 14:00–15:00 | Lab 4 | Data agent creation and natural language Q&A |
| 15:00–16:00 | Lab 5 | Rules + Activator / Operations scenario |
| 16:00–17:00 | Lab 6 | GitHub Copilot + Fabric MCP for automation/extension |
| 17:00–17:30 | Wrap-up | Real-world application patterns, governance, limitations |

### 19.3 Recommended Solution Priority

| Priority | Solution | Reason |
|:--------:|----------|--------|
| 1st | Sales Account Intelligence Agent | Real case study (Eastman), CRM/Sales/Copilot/SQL/GraphQL combination is easy to explain |
| 2nd | Cold Chain / Supply Chain Impact | Ontology + Graph + Operations agent value is most visually compelling |
| 3rd | Finance Plan vs Actuals Agent | Plan is a new highlight; appeals to executives and finance teams |
| 4th | Workforce Utilization Agent | NTT DATA case study tie-in; broadly applicable to professional services |
| 5th | Data Product Governance Copilot | Fits Platform Engineering / Developer Productivity context well |

---

## 20. Technology Element Map

This section provides a comprehensive reference of all Fabric IQ and related technology components, organized by functional area.

### 20.1 Data Integration & Storage

| Component | Role |
|-----------|------|
| OneLake | Unified enterprise data storage |
| Lakehouse | Delta-based analytics data management |
| Warehouse / SQL database in Fabric | SQL-based analytics and application integration |
| Eventhouse / KQL DB | Real-time / time-series / log analytics |
| OneLake shortcuts | Reference external data without copying |
| Mirroring | Ingest operational data into Fabric |
| Dataflow / Pipeline / Notebook | ETL/ELT, transformation, ML, data processing |

### 20.2 Semantic & Business Context

| Component | Role |
|-----------|------|
| Ontology | Business concepts, attributes, relationships, constraints, rules |
| Power BI semantic model | KPIs, measures, DAX, dimensions |
| Entity type / instance | Business object definitions and actual data |
| Relationship | Business object connections |
| Data binding | Connect Ontology to real data |
| NL2Ontology | Natural language querying via business vocabulary |

### 20.3 Reasoning & Graph

| Component | Role |
|-----------|------|
| Graph in Microsoft Fabric | Node/edge relationship analysis |
| GQL | Standard Graph Query Language |
| NL2GQL | Natural language to Graph queries |
| Path / Centrality / Community | Path finding, key node identification, community analysis |
| Dependency graph | Impact analysis, dependency chains, risk propagation |

### 20.4 Agent & Action

| Component | Role |
|-----------|------|
| Fabric data agent | Natural language Q&A, SQL/DAX/KQL generation |
| Operations agent | Real-time monitoring, recommendations, actions |
| Fabric Activator | Condition detection, notifications, Power Automate / Teams / Email / Pipeline integration |
| Azure AI Foundry Agent Service | Custom / multi-agent orchestration |
| Microsoft Copilot Studio | Business Copilot / Agent publishing |
| Microsoft 365 Copilot | User touchpoint embedded in work workflows |

### 20.5 Development & DevOps & GitHub Copilot

| Component | Role |
|-----------|------|
| GitHub Copilot in VS Code | Fabric solution development assistance |
| Fabric Core MCP Server | Fabric API operations, workspace/item/permission management |
| Fabric Pro-Dev MCP Server | Local development, file system, OneLake operations |
| Fabric Git integration | Version control for Fabric items |
| Deployment pipelines | Dev/Test/Prod promotion |
| REST API / GraphQL API | Automation and app integration |

---

## 21. Implementation Guidance: From Evidence to Action

This section provides **evidence-based guidance** for implementing Fabric IQ solutions, based on analysis of official Microsoft documentation, public tutorials, and reproducible implementation paths as of April 2026.

### 21.1 Evidence-Based Implementation Matrix

Not all Fabric IQ components have the same level of GitHub Copilot integration maturity. This matrix helps you plan which components to use in production vs. exploratory tracks:

| Component | GitHub Copilot Integration | Official Docs/Tutorial | Reproducibility | Recommendation |
|-----------|---------------------------|----------------------|-----------------|---------------|
| **Data Agent (via MCP)** | ✅ Confirmed — official VS Code Agent Mode guide | Yes — Learn quickstart | High | **Start here** — primary path to Fabric IQ from Copilot |
| **Core MCP Server** | ✅ Confirmed — official quickstart | Yes — Learn quickstart | High | Use for workspace/item management |
| **Pro-Dev MCP Server** | ✅ Confirmed — official quickstart | Yes — Learn quickstart | High | Use for local development workflows |
| **Remote Power BI MCP** | ✅ Confirmed — official guide | Yes — Learn guide | High | Use for semantic model queries |
| **GraphQL Local MCP** | ✅ Confirmed — official tutorial | Yes — Learn tutorial | High (requires Node.js setup) | Use for API-first conversational queries |
| **Ontology (via Data Agent)** | ⚠️ Partial — no direct Copilot access | Yes (as Data Agent source) | Medium | Use through Data Agent, not directly |
| **Graph (direct)** | 🔬 Exploratory — no official sample | GQL/NL2GQL docs exist | Low | Custom MCP required; treat as experimental |
| **Plan** | ❌ Unconfirmed — no API/MCP/sample | Preview docs only | None | Monitor for public API/MCP surface |

### 21.2 Recommended Three-Phase Implementation

| Phase | Focus | Components | Risk Level |
|:-----:|-------|-----------|:----------:|
| **Phase 1: Foundation** | Business-grounded Q&A from VS Code | Ontology → Data Agent → Data Agent MCP → VS Code Agent Mode | Low |
| **Phase 2: Developer Surfaces** | Full Fabric development from Copilot | Core MCP + Pro-Dev MCP + Remote Power BI MCP + GraphQL Local MCP | Low–Medium |
| **Phase 3: Runtime Deployment** | End-user agent surfaces | Copilot Studio (connected agent) + Foundry Agent Service (Fabric tool) | Medium |

**Phase 1** gives you the strongest connection to Fabric IQ semantics. **Phase 2** adds development productivity. **Phase 3** extends to end users. Each phase builds on the previous one but can be implemented independently.

### 21.3 Verification Experiments

Before presenting demos or deploying to production, run these verification experiments to validate your implementation:

| # | Experiment | What It Validates | Method | Pass Criteria |
|:-:|-----------|------------------|--------|--------------|
| 1 | **NL→Query accuracy** | Ontology/Graph grounding produces correct answers | Prepare 20–30 English questions; compare Data Agent answers vs hand-written SQL/DAX/KQL baseline | Aggregate values match exactly; entity set agreement ≥85% |
| 2 | **Copilot-driven item creation** | Core/Pro-Dev MCP creates Fabric items reliably | Create lakehouse, notebook, SQL DB via natural language; verify item definitions and audit logs | Generated items are redeployable; audit logs show expected operations |
| 3 | **Ontology source routing** | Data Agent routes to correct source (ontology vs semantic model vs KQL) | Mix revenue, telemetry, and cross-domain questions; check diagnostic logs for source selection | Correct source selected ≥80% of the time |
| 4 | **Foundry agent chaining** | Fabric tool works in multi-agent orchestration | Attach Fabric tool + another tool to Foundry agent; verify traces | Fabric tool called only for data questions; identity passthrough preserved |
| 5 | **Copilot Studio auth modes** | User auth vs agent author auth affect data boundaries correctly | Connect same Data Agent with both auth modes; test RLS/CLS-protected queries | User auth enforces per-user boundaries; author auth uses designer's permissions |
| 6 | **Plan API surface scan** | Track when Plan becomes accessible from Copilot | Periodically check Learn/GitHub/release notes for API/MCP/sample | Until public surface appears, keep Plan in human-in-the-loop mode |

> [!TIP]
> **Start with experiments 1–3** — these validate the core Fabric IQ experience. Experiments 4–5 validate runtime deployment surfaces. Experiment 6 is an ongoing monitoring task.

### 21.4 Workshop Implementation Recipes

The following three recipes are ordered by **reproducibility and risk level** for workshop/demo environments. All require **F2+ or P1+ paid capacity**, relevant tenant settings enabled, and questions in English for best results.

#### Recipe 1: Sales Intelligence (Low Risk)

| Aspect | Detail |
|--------|--------|
| **Artifacts** | Semantic model, optional Ontology, Data Agent, Data Agent MCP, Remote Power BI MCP |
| **Minimum schema** | `FactSales(SalesId, DateKey, ProductId, CustomerId, RegionId, RevenueUSD, Units)` + dimension tables |
| **Estimated setup** | 0.5–1 day |
| **Primary risk** | Semantic model permission differences between MCP surfaces |
| **Success criterion** | Same question to Data Agent MCP and Power BI MCP produces consistent answers |

```
User → GitHub Copilot Agent Mode
  → Data Agent MCP → Data Agent → Ontology → Semantic Model / Warehouse
  → Power BI MCP → Semantic Model (comparison verification)
```

#### Recipe 2: Cold Chain / Supply Chain (Medium Risk)

| Aspect | Detail |
|--------|--------|
| **Artifacts** | Lakehouse, Eventhouse, Ontology, Graph preview, Data Agent, optional Activator MCP |
| **Sample data** | Lakeshore Retail: `DimStore`, `DimProducts`, `FactSales`, `Freezer`, `FreezerTelemetry` |
| **Estimated setup** | 1–2 days |
| **Primary risk** | Preview dependencies (Graph, cross-geo tenant settings, manual Ontology refresh) |
| **Success criterion** | Cross-domain queries (store ↔ freezer ↔ sales) return correct correlated results |

```
User → GitHub Copilot Agent Mode
  → Data Agent MCP → Data Agent → Ontology → Graph (relationships) / Eventhouse (telemetry) / Lakehouse (sales)
  → (Optional) Activator MCP → Create monitoring alerts
```

> [!WARNING]
> Rehearse the **analysis** and **alerting** parts separately. Ontology upstream changes require **manual refresh**, and Graph preview with cross-geo settings can introduce latency or failures.

#### Recipe 3: Dev Workflow with Copilot (Low Risk)

| Aspect | Detail |
|--------|--------|
| **Artifacts** | Fabric VS Code extension, Core MCP, Pro-Dev MCP, GraphQL local MCP, optional Skills for Fabric |
| **Minimum data** | `Customers` / `Orders` / `Products` — minimal lakehouse |
| **Estimated setup** | 0.5–1 day |
| **Primary risk** | Local Node.js setup, GraphQL introspection must be explicitly enabled, service principal config |
| **Success criterion** | Can list workspaces, create items, and run conversational GraphQL queries from Copilot |

```
User → GitHub Copilot Agent Mode
  → Core MCP → list/create workspaces and items
  → Pro-Dev MCP → generate configs and item definitions
  → GraphQL local MCP → introspect schema and query data
```

This recipe avoids Ontology/Plan preview dependencies entirely, making it the safest "GitHub Copilot + Fabric" demo.

---

## 22. Key Takeaways

```
┌──────────────────────────────────────────────────────────────────────┐
│                    MODULE 09 KEY TAKEAWAYS                          │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  1. ARCHITECTURE IS LAYERED                                         │
│     User → AI Assistant → Intelligence → Protocol → Data → CI/CD   │
│     Each layer has a distinct purpose; don't skip layers.           │
│                                                                      │
│  2. RIGHT TOOL FOR THE RIGHT JOB                                    │
│     • Portal analytics → Copilot in Fabric                         │
│     • Code development → GitHub Copilot                             │
│     • Agent orchestration → Copilot Studio                          │
│     • Universal AI access → MCP Server                              │
│                                                                      │
│  3. GIT INTEGRATION IS NON-NEGOTIABLE                               │
│     Connect every team workspace to Git from Day 1.                 │
│     Version control is the foundation of professional data work.    │
│                                                                      │
│  4. CI/CD BRINGS RELIABILITY                                        │
│     Automate deployments: Validate → Stage → Test → Deploy          │
│     Use GitHub Actions with OIDC authentication.                    │
│                                                                      │
│  5. AGENTS SHOULD BE FOCUSED                                        │
│     One domain per agent. Use Copilot Studio to orchestrate.        │
│     Write specific AI instructions with guardrails.                 │
│                                                                      │
│  6. SECURITY IS MULTI-LAYERED                                       │
│     Tenant → Capacity → Workspace → Item → Row-Level Security      │
│     Agents inherit the calling user's permissions.                  │
│                                                                      │
│  7. CAPACITY = COST                                                  │
│     Start small (F2), monitor usage, scale up based on data.        │
│     AI features consume more CUs than manual operations.            │
│                                                                      │
│  8. AVOID THE ANTI-PATTERNS                                         │
│     Don't build in the portal. Don't skip Git. Don't over-          │
│     provision. Don't ignore security. Don't build mega-agents.      │
│                                                                      │
│  9. FABRIC IQ PATTERNS ARE COMPOSABLE                                │
│     Ontology + Graph + Agent + Plan + Activator combine into        │
│     end-to-end solutions. Start with one, layer progressively.      │
│                                                                      │
│  10. REAL CASE STUDIES VALIDATE THE APPROACH                         │
│      LSEG, Valamar, Eastman, NTT DATA show production viability.    │
│      Map your use case to proven patterns before building.          │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 23. What's Next?

You now understand how all the pieces fit together — the architecture, the decision framework, the integration patterns, and the pitfalls to avoid.

**Next up: [Module 10 — Hands-On Getting Started](10-hands-on-getting-started.md)**

In Module 10, you'll apply everything you've learned in practical, step-by-step exercises:

- Set up a complete Fabric environment from scratch
- Build your first Data Agent
- Configure GitHub Copilot with Skills for Fabric
- Run an MCP server locally
- Deploy with GitHub Actions

This is where theory becomes practice.

```
Module 09 (Architecture & Patterns)  ──→  Module 10 (Hands-On Labs)
         You are here                          Do it yourself
```

---

## 24. Resources

### Official Documentation

| Resource | URL |
|----------|-----|
| Fabric Git Integration | [learn.microsoft.com/fabric/cicd/git-integration/intro-to-git-integration](https://learn.microsoft.com/fabric/cicd/git-integration/intro-to-git-integration) |
| Fabric Deployment Pipelines | [learn.microsoft.com/fabric/cicd/deployment-pipelines/intro-to-deployment-pipelines](https://learn.microsoft.com/fabric/cicd/deployment-pipelines/intro-to-deployment-pipelines) |
| Fabric REST API | [learn.microsoft.com/rest/api/fabric/articles/](https://learn.microsoft.com/rest/api/fabric/articles/) |
| Fabric Capacity Metrics | [learn.microsoft.com/fabric/enterprise/metrics-app](https://learn.microsoft.com/fabric/enterprise/metrics-app) |
| GitHub Actions for Azure | [learn.microsoft.com/azure/developer/github/github-actions](https://learn.microsoft.com/azure/developer/github/github-actions) |
| Copilot Studio | [learn.microsoft.com/microsoft-copilot-studio/](https://learn.microsoft.com/microsoft-copilot-studio/) |
| Row-Level Security in Fabric | [learn.microsoft.com/fabric/security/service-admin-row-level-security](https://learn.microsoft.com/fabric/security/service-admin-row-level-security) |

### Related Modules in This Curriculum

| Module | Relevance to This Module |
|--------|-------------------------|
| [Module 01 — Microsoft Fabric Overview](01-microsoft-fabric-overview.md) | Core platform concepts referenced throughout |
| [Module 02 — Copilot in Fabric](02-copilot-in-fabric.md) | Portal-native Copilot (Section 2.1 decision matrix) |
| [Module 03 — GitHub Copilot for Fabric](03-github-copilot-for-fabric.md) | Developer Copilot (Section 2.1 decision matrix) |
| [Module 04 — Fabric Data Agents](04-fabric-data-agents.md) | Data Agents (Sections 5, 6, 9) |
| [Module 05 — Skills for Fabric](05-skills-for-fabric.md) | Agent Skills (Section 2.2) |
| [Module 06 — MCP](06-mcp-model-context-protocol.md) | MCP Server (Section 2.4) |
| [Module 07 — Fabric IQ](07-fabric-iq.md) | Fabric IQ in architecture (Section 1, Pattern 3) |
| [Module 08 — IQ Series Learning Path](08-iq-series-learning-path.md) | Extended IQ capabilities |
| [Module 10 — Hands-On Getting Started](10-hands-on-getting-started.md) | Practical exercises building on these patterns |

### Community and Learning

| Resource | URL |
|----------|-----|
| Fabric Community Forums | [community.fabric.microsoft.com](https://community.fabric.microsoft.com/) |
| Fabric Blog | [blog.fabric.microsoft.com](https://blog.fabric.microsoft.com/) |
| GitHub Actions Marketplace | [github.com/marketplace?type=actions](https://github.com/marketplace?type=actions) |
| Fabric Samples (GitHub) | [github.com/microsoft/fabric-samples](https://github.com/microsoft/fabric-samples) |

---

<div align="center">

**[← Module 08: IQ Series Learning Path](08-iq-series-learning-path.md)** | **[Module 10: Hands-On Getting Started →](10-hands-on-getting-started.md)**

</div>
