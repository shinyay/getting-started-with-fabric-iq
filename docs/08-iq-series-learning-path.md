# Module 08: The IQ Series — Official Learning Path

> Microsoft's hands-on learning resource for Foundry IQ, Work IQ, and Fabric IQ

---

## 1. What is the IQ Series?

The **IQ Series** is Microsoft's official, open-source learning resource that teaches developers how to build intelligent applications powered by the three IQ services — **Foundry IQ**, **Work IQ**, and **Fabric IQ**. It lives on GitHub at [microsoft/iq-series](https://github.com/microsoft/iq-series) and is maintained by Microsoft Developer Advocacy in collaboration with the IQ Product Group.

Unlike traditional documentation that explains concepts in isolation, the IQ Series follows a **show-then-do** model:

1. **Watch** — short, focused video episodes (~17 minutes each)
2. **Deploy** — one-click Azure deployment of all required resources
3. **Code** — Jupyter notebook cookbooks you run step-by-step
4. **Earn** — complete all cookbooks to earn an official badge

### Why the IQ Series Matters

| Aspect | Description |
|---|---|
| **Format** | Video episodes + hands-on Jupyter cookbooks + Azure deployment templates |
| **Source** | Created by Microsoft Developer Advocacy + IQ Product Group |
| **License** | Open-source on GitHub |
| **Cost** | Free to watch; Azure resources incur standard consumption costs |
| **Audience** | Developers, AI engineers, data professionals, and technical decision-makers |
| **Prerequisite** | Azure subscription + GitHub account |
| **Badge** | Official Foundry IQ badge available upon completion |

### How the IQ Series Fits into This Curriculum

This module sits between the conceptual overview of IQ services (Module 07) and the architecture deep-dive (Module 09). By the end of this module you will have:

- Deployed real Azure resources using the IQ Series template
- Run Jupyter notebooks that exercise Foundry IQ end-to-end
- Used GitHub Copilot as a learning partner via MCP tooling
- Earned (or know how to earn) the Foundry IQ badge

> [!NOTE]
> The IQ Series is a living resource. New episodes premiere every **Wednesday at 9:00 AM PT**. The schedule began on **March 18, 2026**, with new episodes dropping weekly. Check the [episode playlist](https://aka.ms/iq-series/episodes) for the latest content.

---

## 2. The Three IQ Services — A Quick Recap

Before diving into the episodes, here is a brief recap of the three IQ services covered by the IQ Series. For a full conceptual overview, refer back to **Module 07**.

| IQ Service | Purpose | Status |
|---|---|---|
| **Foundry IQ** | Managed knowledge layer for AI agents — indexes content from documents, websites, SharePoint, and more into searchable Knowledge Bases | ✅ Available now |
| **Work IQ** | Personalized intelligence from Microsoft 365 — surfaces relevant emails, meetings, documents, and organizational context | 🔜 Coming soon |
| **Fabric IQ** | Business semantics from Microsoft Fabric — connects AI agents to enterprise data models, metrics, and semantic layers | 🔜 Coming soon |

```
 ┌───────────────────────────────────────────────────────────────┐
 │                     The IQ Ecosystem                         │
 │                                                               │
 │   ┌───────────────┐  ┌──────────────┐  ┌──────────────────┐  │
 │   │  Foundry IQ   │  │   Work IQ    │  │    Fabric IQ     │  │
 │   │  (Knowledge)  │  │ (M365 Context)│  │ (Business Data) │  │
 │   │  ✅ Available  │  │ 🔜 Coming    │  │  🔜 Coming      │  │
 │   └───────┬───────┘  └──────┬───────┘  └────────┬─────────┘  │
 │           │                 │                    │             │
 │           └─────────────────┼────────────────────┘             │
 │                             ▼                                  │
 │                    ┌────────────────┐                          │
 │                    │   AI Agents    │                          │
 │                    │  (Copilot /    │                          │
 │                    │   Custom)      │                          │
 │                    └────────────────┘                          │
 │                                                               │
 └───────────────────────────────────────────────────────────────┘
```

The IQ Series currently focuses on **Foundry IQ** with three published episodes. Work IQ and Fabric IQ episodes will be added as those services become generally available.

### Foundry IQ: Beyond Basic RAG

Traditional Retrieval-Augmented Generation (RAG) works like a simple library search — you ask a question, the system finds relevant document chunks, and the AI generates an answer. **Foundry IQ goes significantly further** with an **Agentic RAG engine** that fundamentally changes how knowledge retrieval works.

| Aspect | Basic RAG | Foundry IQ (Agentic RAG) |
|--------|-----------|--------------------------|
| **Query strategy** | Single-pass: one query → one retrieval | Multi-step: breaks complex queries into sub-queries, iterates |
| **Self-reflection** | None — returns whatever it finds | Self-reflective: evaluates if results are sufficient, searches again if needed |
| **Search methods** | Usually vector search only | Hybrid fusion: semantic + keyword (BM25) + vector simultaneously |
| **Source routing** | Fixed pipeline | Intelligent routing across indexed and remote sources |
| **Answer quality** | Raw document chunks | Synthesized, cited, decision-grade extracts |
| **Accuracy improvement** | Baseline | **30–40% better knowledge discovery, 25–40% improved response accuracy** vs basic RAG |

#### How Agentic Retrieval Works

```
User Question: "What are our compliance requirements for EU customers?"
        │
        ▼
┌──────────────────────────────────────────────────────┐
│  Foundry IQ Agentic RAG Engine                        │
│                                                       │
│  Step 1: Decompose query into sub-queries             │
│    → "EU data residency regulations"                  │
│    → "company compliance policies for EU"             │
│    → "customer data handling procedures EU"            │
│                                                       │
│  Step 2: Route each sub-query to best source          │
│    → SharePoint (compliance docs) [keyword + semantic]│
│    → OneLake (customer data catalog) [vector search]  │
│    → Web (latest EU regulations) [federated]          │
│                                                       │
│  Step 3: Evaluate results — sufficient?               │
│    → Missing: internal audit findings → search again  │
│                                                       │
│  Step 4: Synthesize answer with citations             │
│    → Cited, structured response with sources          │
└──────────────────────────────────────────────────────┘
```

This agentic approach means agents using Foundry IQ don't just find documents — they **reason about what information is needed**, **search iteratively**, and **synthesize comprehensive answers** from multiple sources.

### Foundry IQ Data Source Catalog

Foundry IQ connects to diverse enterprise data sources, organized into two categories:

#### Indexed Sources (Managed by Foundry IQ)

| Source | Description |
|--------|-------------|
| **SharePoint** | Documents, wikis, team sites — with permission sync |
| **OneLake** | Fabric data files, Delta tables metadata |
| **Azure Blob Storage** | Documents, images, structured files |
| **Azure AI Search** | Existing search indexes (bring your own index) |
| **Fabric Lakehouse/Warehouse** | Structured data metadata and documentation |

#### Remote Sources (Federated — queried in real time)

| Source | Description |
|--------|-------------|
| **Web** | Current internet content via Bing integration |
| **External APIs** | Custom REST endpoints |
| **MCP endpoints** | Any MCP-compatible data source |

#### Automatic Indexing and Enrichment

When you connect an indexed source, Foundry IQ automatically:
1. **Indexes** all documents (text, images, formatted files)
2. **Vectorizes** content using Azure embeddings for semantic search
3. **Enriches** metadata (titles, dates, authors, document structure)
4. **Syncs permissions** from the source system (Entra ID / Purview)

This means you don't need to build custom ingestion pipelines — Foundry IQ handles the entire indexing lifecycle.

### Enterprise Security: Permission-Aware Retrieval

Foundry IQ's most critical enterprise feature is **document-level permission enforcement**. Every query respects the calling user's access rights:

```
┌────────────────────────────────────────────────┐
│  Permission-Aware Retrieval Flow                │
│                                                 │
│  User A (Sales Manager) asks:                   │
│  "Show me the latest product roadmap"           │
│                                                 │
│  ┌─── Permission Check ───┐                    │
│  │  User A has access to:  │                    │
│  │  ✅ Sales SharePoint    │                    │
│  │  ✅ Product roadmap.pptx│                    │
│  │  ❌ HR policies         │                    │
│  │  ❌ Finance forecasts   │                    │
│  └─────────────────────────┘                    │
│                                                 │
│  Result: Agent returns product roadmap info      │
│  (never sees HR or Finance content)             │
│                                                 │
│  User B (HR Director) asks same question:       │
│  → Gets different results based on THEIR perms  │
└────────────────────────────────────────────────┘
```

| Security Feature | How It Works |
|-----------------|-------------|
| **Permission sync** | Automatically syncs with Microsoft Entra ID and Purview |
| **Document-level enforcement** | Each document's access control is checked at query time |
| **User identity passthrough** | Agent queries run under the calling user's identity |
| **No data leakage** | If you can't see a file in SharePoint, the agent can't see it either |
| **Audit trail** | All queries and access decisions are logged for compliance |

> [!IMPORTANT]
> This is not just "role-based" filtering — it is **document-level, user-specific** permission enforcement. This is what makes Foundry IQ enterprise-ready, unlike many open-source RAG solutions that have no access control.

---

## 3. Available Episodes

The Foundry IQ episodes follow a deliberate progression: first you understand the architecture, then you learn how data flows in, and finally you learn how to query it all.

### Overview Table

| # | Episode Title | Focus Area | Key Concepts |
|---|---|---|---|
| 1 | Unlocking Knowledge for Your Agents | Architecture & foundations | Foundry IQ components, agent knowledge access, Knowledge Sources, Knowledge Bases |
| 2 | Building the Data Pipeline with Knowledge Sources | Data ingestion | Knowledge Sources, content types, ingestion pipelines, indexing |
| 3 | Querying the Multi-Source AI Knowledge Bases | Querying & retrieval | Knowledge Bases, multi-source queries, query paths, grounded responses |

---

### Episode 1: Unlocking Knowledge for Your Agents

📅 **Premiered:** March 18, 2026

**Theme:** Understand the core building blocks of Foundry IQ and how AI agents access knowledge.

#### What You Will Learn

- What Foundry IQ is and where it fits in the Azure AI Foundry ecosystem
- The relationship between **Knowledge Sources** and **Knowledge Bases**
- How an AI agent connects to a Knowledge Base to retrieve grounded answers
- The role of Azure AI Search as the underlying indexing engine

#### Key Concepts

| Concept | Description |
|---|---|
| **Foundry IQ** | A managed knowledge layer that sits between your raw content and your AI agents |
| **Knowledge Source** | A pointer to content (documents, websites, SharePoint sites) that Foundry IQ ingests and indexes |
| **Knowledge Base** | A queryable collection of one or more Knowledge Sources — the thing your agent actually talks to |
| **Agent Architecture** | How Foundry IQ fits into the broader agent stack (LLM → tool → Knowledge Base → grounded answer) |

#### Cookbook Overview

The Episode 1 cookbook walks you through:

1. Connecting to your deployed Foundry IQ resources
2. Listing existing Knowledge Sources and Knowledge Bases
3. Creating a simple query against the sample data
4. Inspecting the response structure (citations, confidence scores, grounding metadata)

#### Links

| Resource | URL |
|---|---|
| Video | [Episode 1 on YouTube](https://aka.ms/iq-series/episodes) |
| Cookbook | `episodes/ep01/cookbook/` in the [IQ Series repo](https://github.com/microsoft/iq-series) |
| GitHub | [1-Foundry-IQ-Unlocking-Knowledge-for-Agents](https://github.com/microsoft/iq-series/tree/main/1-Foundry-IQ-Unlocking-Knowledge-for-Agents) |

---

### Episode 2: Building the Data Pipeline with Knowledge Sources

📅 **Premiered:** March 25, 2026

**Theme:** Learn how content enters Foundry IQ — from raw documents to indexed, searchable knowledge.

#### What You Will Learn

- How to create a Knowledge Source from different content types
- The ingestion pipeline: upload → chunking → embedding → indexing
- Supported content formats (PDF, DOCX, HTML, Markdown, etc.)
- How to monitor ingestion status and troubleshoot failures

#### Key Concepts

| Concept | Description |
|---|---|
| **Knowledge Source** | A declarative pointer to content — defines *what* to index and *where* it lives |
| **Content Types** | Documents (PDF, DOCX, PPTX), web pages, SharePoint sites, Azure Blob Storage containers |
| **Ingestion Pipeline** | The automated process that chunks, embeds, and indexes your content into Azure AI Search |
| **Indexing** | The process of converting chunked content into vector embeddings stored in an Azure AI Search index |

#### Cookbook Overview

The Episode 2 cookbook walks you through:

1. Creating a new Knowledge Source pointing to a Blob Storage container
2. Uploading sample documents (PDFs, Markdown files)
3. Triggering ingestion and monitoring progress
4. Verifying that documents appear in the search index
5. Querying the newly ingested content

#### Links

| Resource | URL |
|---|---|
| Video | [Episode 2 on YouTube](https://aka.ms/iq-series/episodes) |
| Cookbook | `episodes/ep02/cookbook/` in the [IQ Series repo](https://github.com/microsoft/iq-series) |
| GitHub | [2-Foundry-IQ-Building-the-Data-Pipeline-with-Knowledge-Sources](https://github.com/microsoft/iq-series/tree/main/2-Foundry-IQ-Building-the-Data-Pipeline-with-Knowledge-Sources) |

---

### Episode 3: Querying the Multi-Source AI Knowledge Bases

📅 **Premiered:** April 1, 2026

**Theme:** Master querying across multiple Knowledge Sources within a single Knowledge Base.

#### What You Will Learn

- How to create a Knowledge Base that combines multiple Knowledge Sources
- The difference between single-source and multi-source queries
- Query paths: keyword search, vector search, and hybrid search
- How grounding works — connecting LLM responses to source citations

#### Key Concepts

| Concept | Description |
|---|---|
| **Knowledge Base** | An aggregation layer that exposes one or more Knowledge Sources as a single, queryable endpoint |
| **Multi-Source Query** | A query that spans content from multiple Knowledge Sources in one request |
| **Query Paths** | Keyword (BM25), vector (embedding similarity), or hybrid (both combined) search strategies |
| **Grounding** | The process of anchoring an LLM's response to specific source documents with citations |

#### Cookbook Overview

The Episode 3 cookbook walks you through:

1. Creating a Knowledge Base that combines two or more Knowledge Sources
2. Running queries using different search strategies (keyword, vector, hybrid)
3. Inspecting citation metadata in the response
4. Building a simple agent that uses the Knowledge Base as a tool
5. Comparing grounded vs. ungrounded responses

#### Links

| Resource | URL |
|---|---|
| Video | [Episode 3 on YouTube](https://aka.ms/iq-series/episodes) |
| Cookbook | `episodes/ep03/cookbook/` in the [IQ Series repo](https://github.com/microsoft/iq-series) |
| GitHub | [3-Foundry-IQ-Querying-the-Multi-Source-AI-Knowledge-Bases](https://github.com/microsoft/iq-series/tree/main/3-Foundry-IQ-Querying-the-Multi-Source-AI-Knowledge-Bases) |

---

## 4. Episode Format

Every IQ Series episode follows a consistent three-part structure designed to deliver maximum value in minimal time.

```
 ┌─────────────────────────────────────────────────────────────┐
 │                    Episode Structure                         │
 │                                                              │
 │  ┌──────────────┐  ┌───────────────────┐  ┌──────────────┐  │
 │  │ Introduction │  │    Tech Talk      │  │  Close-out   │  │
 │  │   (~1 min)   │→ │    (~15 min)      │→ │   (~1 min)   │  │
 │  │              │  │                   │  │              │  │
 │  │  Executive   │  │  Interactive      │  │   Doodle     │  │
 │  │  speech      │  │  discussion with  │  │   summary    │  │
 │  │              │  │  Product Group +  │  │   of key     │  │
 │  │              │  │  Advocacy         │  │   points     │  │
 │  └──────────────┘  └───────────────────┘  └──────────────┘  │
 │                                                              │
 │              Total runtime: ~17 minutes                      │
 └─────────────────────────────────────────────────────────────┘
```

### Part-by-Part Breakdown

| Part | Duration | What Happens | Why It Matters |
|---|---|---|---|
| **Introduction** | ~1 minute | An executive-level speech sets the context for the episode's topic | Gives you the "why" before diving into the "how" |
| **Tech Talk** | ~15 minutes | An interactive, screen-sharing discussion between Developer Advocacy and the Product Group | You see real demos, real code, and hear directly from the engineers who built the service |
| **Close-out** | ~1 minute | A fun, visual "doodle summary" recaps the key takeaways in illustrated form | Reinforces the main points and gives you a visual reference to return to |

> [!TIP]
> Each episode is intentionally short (~17 minutes). This makes it easy to watch during a lunch break or commute. The deep learning happens in the cookbooks — the videos give you the mental model, the notebooks give you the muscle memory.

---

## 5. Getting Started — Step-by-Step Guide

This section walks you through the complete setup process, from deploying Azure resources to running your first cookbook. Follow these steps in order.

### Prerequisites

Before you begin, make sure you have:

| Prerequisite | Details |
|---|---|
| **Azure Subscription** | A subscription where you can create resources. A [free trial](https://azure.microsoft.com/free/) works. |
| **GitHub Account** | Needed to open Codespaces and fork the repo |
| **Azure CLI** | Installed locally if you want to get your User Object ID (optional for Codespaces) |
| **VS Code** | Only needed if you choose local development instead of Codespaces |
| **GitHub Copilot** | An active Copilot subscription (Free, Pro, Business, or Enterprise) |

---

### Step 1: Deploy Azure Resources

The IQ Series provides a one-click **Deploy to Azure** button that provisions everything you need.

#### 1.1 Navigate to the Repository

Go to [github.com/microsoft/iq-series](https://github.com/microsoft/iq-series) and scroll to the **Getting Started** section in the README.

#### 1.2 Click "Deploy to Azure"

Click the blue **Deploy to Azure** button. This opens the Azure Portal's custom deployment page.

#### 1.3 What Gets Deployed

The ARM/Bicep template deploys the following resources into your Azure subscription:

| Resource | Purpose |
|---|---|
| **Azure AI Search** | Indexes and stores the knowledge base content (vector + keyword) |
| **Azure OpenAI Service** | Provides the embedding model and chat completion model |
| **Azure AI Foundry Project** | The Foundry IQ control plane — manages Knowledge Sources and Knowledge Bases |
| **Azure Blob Storage** | Stores the raw source documents that get ingested |
| **Sample Data** | Pre-seeded sample documents (e.g., NASA Earth at Night dataset) so you can start querying immediately |

#### 1.4 Configure the Deployment

Fill in the deployment form with the following values:

| Field | What to Enter | Example |
|---|---|---|
| **Subscription** | Your Azure subscription | `My Azure Subscription` |
| **Resource Group** | Create a new one with a descriptive name | `iq-series-rg` |
| **Region** | Choose a region that supports Azure OpenAI | `East US`, `West US 2`, `Sweden Central` |
| **User Object ID** | Your Microsoft Entra ID object ID (see below) | `a1b2c3d4-e5f6-...` |
| **Prefix** | A short prefix for resource names (optional) | `iq` |

#### 1.5 Get Your User Object ID

You need your Microsoft Entra ID (formerly Azure AD) Object ID for role assignments. Run this command in your terminal:

```bash
# Login to Azure CLI (if not already logged in)
az login

# Get your User Object ID
az ad signed-in-user show --query id -o tsv
```

This outputs a GUID like `a1b2c3d4-e5f6-7890-abcd-ef1234567890`. Paste this into the **User Object ID** field.

> [!WARNING]
> If you skip the User Object ID field, the deployment will succeed but you will not have the necessary role assignments to access the resources. Always provide your Object ID.

#### 1.6 Review + Create

1. Click **Review + Create**
2. Wait for validation to pass
3. Click **Create**
4. Deployment typically takes **5–10 minutes**

#### 1.7 Copy Deployment Outputs

After deployment completes:

1. Click **Go to resource group**
2. In the left menu, click **Deployments** → click the deployment name
3. Click the **Outputs** tab
4. Copy these values — you will need them for the cookbooks:

```
SEARCH_ENDPOINT=https://<your-search-service>.search.windows.net
SEARCH_API_KEY=<your-admin-api-key>
AZURE_OPENAI_ENDPOINT=https://<your-openai-service>.openai.azure.com/
AZURE_OPENAI_API_KEY=<your-openai-api-key>
AZURE_OPENAI_DEPLOYMENT_NAME=<your-deployment-name>
```

> [!IMPORTANT]
> Save these values somewhere safe. You will use them in Step 2 (Copilot configuration) and Step 3 (cookbook `.env` files).

#### 1.8 Troubleshooting Deployment

| Issue | Cause | Fix |
|---|---|---|
| Deployment fails at data seeding step | Storage account access policy blocking the seeding script | Go to the Storage Account → **Configuration** → set **Allow Blob public access** to **Enabled**, then re-run the deployment |
| "QuotaExceeded" error | Azure OpenAI quota is exhausted in the selected region | Choose a different region or request a quota increase in the Azure Portal |
| "InvalidTemplateDeployment" | Missing required fields | Ensure the **User Object ID** is filled in and the region supports Azure OpenAI |
| Resources deploy but sample data is empty | The post-deployment script timed out | Manually upload the sample data from the `data/` folder in the repo to your Blob Storage container |

---

### Step 2: Learn with GitHub Copilot (Codespaces)

The IQ Series integrates GitHub Copilot via an **MCP (Model Context Protocol) tool** that lets Copilot query your deployed knowledge base directly from the chat panel.

#### 2.1 Open in GitHub Codespaces

1. Go to [github.com/microsoft/iq-series](https://github.com/microsoft/iq-series)
2. Click the green **Code** button → **Codespaces** tab → **Create codespace on main**
3. Wait for the Codespace to build (1–2 minutes)

#### 2.2 Configure the MCP Server

Once the Codespace is running, open the file `.vscode/mcp.json`. It looks like this:

```json
{
  "servers": {
    "foundry-iq": {
      "command": "npx",
      "args": [
        "-y",
        "@anthropic-ai/mcp-server-fetch"
      ],
      "env": {
        "SEARCH_SERVICE_NAME": "<your-search-service>",
        "SEARCH_API_KEY": "<your-search-api-key>"
      }
    }
  }
}
```

Replace the two placeholders with the values from your deployment outputs:

| Placeholder | Replace With | Example |
|---|---|---|
| `<your-search-service>` | Your Azure AI Search service name (not the full URL — just the name) | `iq-series-search` |
| `<your-search-api-key>` | Your Azure AI Search admin API key | `A1B2C3D4E5F6G7H8...` |

Save the file.

#### 2.3 Enable the Foundry IQ Tool in Copilot Chat

1. Open **GitHub Copilot Chat** (click the Copilot icon in the sidebar or press `Ctrl+Shift+I`)
2. In the chat input area, click the **🔧 Tools** icon (wrench icon)
3. Scroll through the list of available tools
4. Find **foundry-iq** and toggle it **ON**

```
 ┌──────────────────────────────────────┐
 │  Copilot Chat                        │
 │                                      │
 │  🔧 Tools                           │
 │  ┌──────────────────────────────┐    │
 │  │ ☑ foundry-iq          ON    │    │
 │  │ ☐ some-other-tool     OFF   │    │
 │  └──────────────────────────────┘    │
 │                                      │
 │  Ask Copilot a question...           │
 └──────────────────────────────────────┘
```

#### 2.4 Try Example Questions

With the tool enabled, ask Copilot questions that exercise the knowledge base. The sample data is about NASA's "Earth at Night" dataset, so try questions like:

| # | Example Question | What It Tests |
|---|---|---|
| 1 | "What does Earth look like at night from space?" | Basic knowledge retrieval |
| 2 | "How do scientists use nighttime lights to study urbanization?" | Concept extraction and synthesis |
| 3 | "What are the brightest regions on Earth at night and why?" | Multi-fact retrieval with reasoning |
| 4 | "Compare light pollution trends between 2012 and 2023" | Temporal reasoning over indexed content |
| 5 | "What satellites capture nighttime imagery of Earth?" | Specific fact retrieval |

Copilot will use the **foundry-iq** MCP tool behind the scenes to query your Azure AI Search index, retrieve relevant chunks, and compose a grounded answer with citations.

> [!TIP]
> When Copilot uses the MCP tool, you will see a "Used foundry-iq" indicator in the response. Click it to see the raw query and response that was sent to your knowledge base.

---

### Step 3: Run the Cookbooks

Each episode has a `cookbook/` folder containing Jupyter notebooks that walk you through the episode's concepts hands-on.

#### 3.1 Navigate to the Cookbook Folder

```bash
# For Episode 1
cd episodes/ep01/cookbook/

# For Episode 2
cd episodes/ep02/cookbook/

# For Episode 3
cd episodes/ep03/cookbook/
```

#### 3.2 Create the `.env` File

Each cookbook needs a `.env` file with your Azure credentials. Create it in the cookbook folder:

```bash
# Create the .env file
cat > .env << 'EOF'
SEARCH_ENDPOINT=https://<your-search-service>.search.windows.net
SEARCH_API_KEY=<your-search-api-key>
AZURE_OPENAI_ENDPOINT=https://<your-openai-service>.openai.azure.com/
AZURE_OPENAI_API_KEY=<your-openai-api-key>
AZURE_OPENAI_DEPLOYMENT_NAME=<your-deployment-name>
EOF
```

Replace each placeholder with the values you saved from the deployment outputs in Step 1.7.

> [!CAUTION]
> The `.env` file contains secrets. It is already listed in `.gitignore`, but double-check that you never commit it to version control.

#### 3.3 Open and Run the Notebook

1. Open the `.ipynb` file in the cookbook folder
2. Select the Python kernel (the Codespace comes pre-configured with the right environment)
3. Run the cells **one at a time**, reading the explanations between cells
4. Use GitHub Copilot to ask questions about any cell:
   - Select the cell code
   - Ask Copilot: "Explain what this cell does"
   - Or: "What would happen if I changed the query to ...?"

#### 3.4 Cookbook Cell Structure

Each cookbook follows a consistent pattern:

```
Cell 1:  Install / import dependencies
Cell 2:  Load environment variables from .env
Cell 3:  Connect to Azure services
Cell 4:  [Episode-specific operations]
  ...
Cell N-1: Run the final query / build the final artifact
Cell N:   Display results and summary
```

#### 3.5 Verifying Cookbook Completion

After running all cells, the final cell typically produces a summary output. **Save the notebook with outputs** — you will need this for the badge program (see Section 8).

---

## 6. Using GitHub Copilot with the IQ Series

GitHub Copilot is not just a code assistant in the IQ Series — it is your **learning partner**. Here are specific ways to use Copilot throughout the learning journey.

### Copilot as a Concept Explainer

When you encounter unfamiliar concepts in the videos or cookbooks, ask Copilot:

| What You Want to Know | What to Ask Copilot |
|---|---|
| Understand a concept | "What is a Knowledge Source in Foundry IQ?" |
| Compare concepts | "What is the difference between a Knowledge Source and a Knowledge Base?" |
| Understand architecture | "How does Foundry IQ use Azure AI Search under the hood?" |
| Understand code | Select a notebook cell → "Explain what this code does step by step" |

### Copilot as a Code Guide

When working through the cookbooks, use Copilot to go beyond the exercises:

```
Example prompts:

"Help me create a new Knowledge Source that indexes a SharePoint site"

"Modify this query to use hybrid search instead of vector search"

"Add error handling to this notebook cell"

"Create a Python function that queries the Knowledge Base and formats 
the response as a table"
```

### Copilot + MCP: Querying Your Knowledge Base

With the MCP tool configured (Step 2), you can have natural conversations with your deployed knowledge base:

```
You:     "What does the Earth at Night dataset tell us about energy 
          consumption patterns?"

Copilot: [Uses foundry-iq MCP tool to query the knowledge base]
         "Based on the Earth at Night data, the dataset reveals 
          several patterns about energy consumption..."
         
         Sources:
         - earth-at-night-chapter-3.pdf (page 12)
         - urbanization-trends.md (section 2.1)
```

This creates a powerful feedback loop: you learn how Foundry IQ works by using it through Copilot, which itself is an AI agent querying a Knowledge Base — exactly the pattern you are learning about.

---

## 7. Local Development (Alternative to Codespaces)

If you prefer to work locally instead of in a GitHub Codespace, follow these steps.

### 7.1 Clone the Repository

```bash
git clone https://github.com/microsoft/iq-series.git
cd iq-series
```

### 7.2 Install Dependencies

```bash
# Create a virtual environment (recommended)
python -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate

# Install Python dependencies
pip install -r requirements.txt
```

### 7.3 Open in VS Code

```bash
code .
```

### 7.4 Configure the MCP Server

Open `.vscode/mcp.json` and update the placeholders with your Azure credentials (same as Step 2.2 above).

### 7.5 Verify MCP Server in Copilot Chat

1. Open Copilot Chat
2. Click the **🔧 Tools** icon
3. You should see **foundry-iq** in the list
4. Toggle it **ON**
5. Ask a test question: "What does the knowledge base contain?"

If the tool does not appear:
- Verify that `.vscode/mcp.json` is valid JSON (no trailing commas, correct quotes)
- Restart VS Code (`Ctrl+Shift+P` → "Developer: Reload Window")
- Check that you have a Copilot subscription that supports MCP tools

### 7.6 Local Environment for Cookbooks

Create `.env` files in each episode's `cookbook/` folder (same as Step 3.2), then open the notebooks in VS Code.

---

## 8. Earning the Foundry IQ Badge

The IQ Series includes a badge program. Complete all three Foundry IQ cookbooks and you can earn an official **Foundry IQ** badge issued by the Global AI Community.

### Badge Earning Process

```
 ┌──────────┐    ┌──────────┐    ┌───────────┐    ┌──────────┐    ┌──────────┐
 │ Complete  │    │ Fork the │    │  Save     │    │ Submit   │    │ Receive  │
 │ all 3    │ →  │ repo &   │ →  │ notebook  │ →  │ badge    │ →  │ your     │
 │ cookbooks │    │ push     │    │ outputs & │    │ request  │    │ badge!   │
 │           │    │ your work│    │ screenshots│    │ issue    │    │          │
 └──────────┘    └──────────┘    └───────────┘    └──────────┘    └──────────┘
```

### Step-by-Step Badge Instructions

#### Step 1: Complete All Three Cookbooks

Run every cell in:
- `episodes/ep01/cookbook/` notebook
- `episodes/ep02/cookbook/` notebook
- `episodes/ep03/cookbook/` notebook

Make sure all cells execute successfully and produce output.

#### Step 2: Fork the Repository

1. Go to [github.com/microsoft/iq-series](https://github.com/microsoft/iq-series)
2. Click **Fork** (top-right)
3. Clone your fork locally or open in a Codespace
4. Push your completed notebooks (with outputs) to your fork

#### Step 3: Capture Evidence

For each cookbook:
- Save the notebook with all cell outputs visible
- Capture a screenshot of the **final output cell** showing successful completion

#### Step 4: Submit a Badge Request Issue

1. Go to the **original** [microsoft/iq-series](https://github.com/microsoft/iq-series) repository
2. Click **Issues** → **New issue**
3. Select the **Badge Request** issue template
4. Fill in the form:

| Field | What to Provide |
|---|---|
| **Your name** | Your full name (for the badge) |
| **GitHub username** | Your GitHub handle |
| **Link to your fork** | URL to your forked repo with completed notebooks |
| **Screenshots** | Attach screenshots of final outputs from all three cookbooks |

#### Step 5: Receive Your Badge

Once your submission is reviewed and approved, you will receive the **Foundry IQ** badge from the **Global AI Community**. The badge can be shared on LinkedIn, GitHub profile, and other platforms.

> [!TIP]
> Make sure your notebook outputs are clearly visible in your fork. Reviewers check that all cells ran successfully and produced the expected results.

---

## 9. Future Content

The IQ Series is designed to grow with the IQ ecosystem. Here is what to expect.

### Work IQ Episodes (Coming Soon)

Work IQ connects AI agents to Microsoft 365 data. Expected episode topics include:

| Expected Topic | Description |
|---|---|
| Introduction to Work IQ | Understanding the M365 Graph-powered intelligence layer |
| Setting Up Work IQ | Configuring permissions, Entra ID, and scopes |
| Querying Work IQ | Accessing emails, meetings, files, and organizational context |
| Building Agents with Work IQ | Creating agents that leverage personal M365 context |

### Fabric IQ Episodes (Coming Soon)

Fabric IQ bridges AI agents to business data in Microsoft Fabric. Expected episode topics include:

| Expected Topic | Description |
|---|---|
| Introduction to Fabric IQ | Understanding the semantic layer for AI agents |
| Connecting to Fabric Workspaces | Linking semantic models, lakehouses, and warehouses |
| Querying Business Data | Natural language queries over enterprise metrics |
| Combining IQ Services | Using Foundry IQ + Work IQ + Fabric IQ together in one agent |

### How to Stay Updated

| Channel | URL | What You Get |
|---|---|---|
| **YouTube** | [aka.ms/iq-series/episodes](https://aka.ms/iq-series/episodes) | New episode videos every Wednesday |
| **Discord** | [aka.ms/iq-series/discord](https://aka.ms/iq-series/discord) | Community Q&A, announcements, live discussions |
| **GitHub** | [github.com/microsoft/iq-series](https://github.com/microsoft/iq-series) | Source code, cookbooks, deployment templates |
| **GitHub Watch** | Star ⭐ and Watch 👁️ the repo | Get notified when new episodes are added |

---

## 10. Hands-On Exercises

These exercises walk you through the complete IQ Series experience from deployment to badge.

### Exercise 1: Deploy Azure Resources

**Objective:** Deploy the IQ Series Azure infrastructure using the one-click template.

**Steps:**

1. Open the [IQ Series repo](https://github.com/microsoft/iq-series)
2. Click the **Deploy to Azure** button
3. Fill in the deployment form:
   - Create a new resource group: `iq-series-rg`
   - Select a supported region (e.g., `East US`)
   - Get your User Object ID:
     ```bash
     az login
     az ad signed-in-user show --query id -o tsv
     ```
   - Paste the Object ID into the form
4. Click **Review + Create** → **Create**
5. Wait for deployment to complete (~5–10 minutes)
6. Navigate to the deployment **Outputs** tab
7. Copy and save the following values:
   - `SEARCH_ENDPOINT`
   - `SEARCH_API_KEY`
   - `AZURE_OPENAI_ENDPOINT`
   - `AZURE_OPENAI_API_KEY`
   - `AZURE_OPENAI_DEPLOYMENT_NAME`

**Verification:** All five resources appear in your resource group and the deployment status shows "Succeeded."

---

### Exercise 2: Launch Codespace and Configure MCP

**Objective:** Set up the GitHub Copilot MCP tool to query your knowledge base.

**Steps:**

1. Go to the [IQ Series repo](https://github.com/microsoft/iq-series)
2. Click **Code** → **Codespaces** → **Create codespace on main**
3. Wait for the Codespace to build
4. Open `.vscode/mcp.json`
5. Replace the placeholders:
   ```json
   {
     "servers": {
       "foundry-iq": {
         "command": "npx",
         "args": ["-y", "@anthropic-ai/mcp-server-fetch"],
         "env": {
           "SEARCH_SERVICE_NAME": "iq-series-search",
           "SEARCH_API_KEY": "YOUR_ACTUAL_API_KEY_HERE"
         }
       }
     }
   }
   ```
6. Save the file
7. Open Copilot Chat → click 🔧 Tools → enable **foundry-iq**
8. Ask: "What does Earth look like at night from space?"

**Verification:** Copilot responds with a grounded answer that references the sample data, and you see the "Used foundry-iq" indicator.

---

### Exercise 3: Complete Episode 1 Cookbook

**Objective:** Run the first cookbook end-to-end to understand Foundry IQ fundamentals.

**Steps:**

1. Navigate to the Episode 1 cookbook:
   ```bash
   cd episodes/ep01/cookbook/
   ```
2. Create the `.env` file with your Azure credentials:
   ```bash
   cat > .env << 'EOF'
   SEARCH_ENDPOINT=https://your-search-service.search.windows.net
   SEARCH_API_KEY=your-api-key
   AZURE_OPENAI_ENDPOINT=https://your-openai.openai.azure.com/
   AZURE_OPENAI_API_KEY=your-openai-key
   AZURE_OPENAI_DEPLOYMENT_NAME=your-deployment
   EOF
   ```
3. Open the `.ipynb` notebook
4. Run each cell sequentially, reading the explanations
5. For any cell you do not understand, select the code and ask Copilot: "Explain this cell"
6. Save the notebook with all outputs visible

**Verification:** All cells run without errors and the final cell displays a query result with citations.

---

### Exercise 4: Ask Copilot Questions About Your Knowledge Base

**Objective:** Practice using the MCP-powered Copilot tool to query your deployed knowledge base.

**Steps:**

1. Make sure the **foundry-iq** MCP tool is enabled in Copilot Chat
2. Ask these questions one at a time and observe the responses:

| # | Question | What to Look For |
|---|---|---|
| 1 | "What does the knowledge base contain?" | Overview of indexed content |
| 2 | "How do scientists use satellite imagery to track deforestation?" | Specific fact retrieval |
| 3 | "Summarize the key findings about urban light patterns" | Synthesis across multiple sources |
| 4 | "What are the limitations of nighttime satellite imagery?" | Nuanced answer with caveats |
| 5 | "Create a table comparing different satellite sensors mentioned in the data" | Structured output from unstructured knowledge |

3. For each response, check:
   - Does the answer cite specific sources?
   - Is the "Used foundry-iq" indicator visible?
   - Are the answers factually grounded in the indexed content?

**Verification:** Copilot produces grounded answers that reference the sample data for at least 4 out of 5 questions.

---

### Exercise 5: Complete All Three Cookbooks and Apply for Badge

**Objective:** Earn the Foundry IQ badge by completing the full program.

**Steps:**

1. Complete the Episode 2 cookbook (`episodes/ep02/cookbook/`)
2. Complete the Episode 3 cookbook (`episodes/ep03/cookbook/`)
3. Fork the [IQ Series repo](https://github.com/microsoft/iq-series) to your GitHub account
4. Push your completed notebooks (with saved outputs) to your fork:
   ```bash
   git add episodes/ep01/cookbook/*.ipynb
   git add episodes/ep02/cookbook/*.ipynb
   git add episodes/ep03/cookbook/*.ipynb
   git commit -m "Complete all three Foundry IQ cookbooks"
   git push origin main
   ```
5. Capture screenshots of the final output cell from each cookbook
6. Go to the original [microsoft/iq-series](https://github.com/microsoft/iq-series) repo
7. Click **Issues** → **New issue** → **Badge Request**
8. Fill in the form with your name, GitHub username, fork URL, and screenshots
9. Submit the issue

**Verification:** You receive a response on your issue confirming badge approval, and you receive the Foundry IQ badge from the Global AI Community.

---

## 11. Key Takeaways

After completing this module, you should be able to:

| # | Takeaway |
|---|---|
| 1 | **Describe the IQ Series** — Microsoft's official learning resource combining video episodes, Jupyter cookbooks, and Azure deployment templates |
| 2 | **Deploy the IQ Series infrastructure** — Use the one-click template to provision Azure AI Search, Azure OpenAI, Foundry project, and Blob Storage |
| 3 | **Configure Copilot MCP tooling** — Set up the foundry-iq MCP tool in VS Code or Codespaces to query your knowledge base from Copilot Chat |
| 4 | **Run Foundry IQ cookbooks** — Execute Jupyter notebooks that demonstrate Knowledge Sources, Knowledge Bases, and multi-source queries |
| 5 | **Use Copilot as a learning partner** — Leverage Copilot to explain code, answer concept questions, and query deployed resources via MCP |
| 6 | **Earn the Foundry IQ badge** — Complete the full program and submit a badge request |
| 7 | **Stay updated** — Follow the IQ Series on YouTube, Discord, and GitHub for new episodes on Work IQ and Fabric IQ |

---

## 12. What's Next?

In **Module 09: Architecture and Patterns**, we will explore:

- Reference architectures for combining Foundry IQ, Work IQ, and Fabric IQ
- Common design patterns for multi-source knowledge agents
- Best practices for production deployments
- Performance optimization and cost management strategies

---

## 13. Resources

### Primary Resources

| Resource | URL |
|---|---|
| **IQ Series GitHub Repository** | [github.com/microsoft/iq-series](https://github.com/microsoft/iq-series) |
| **Episode Videos** | [aka.ms/iq-series/episodes](https://aka.ms/iq-series/episodes) (Microsoft Developer YouTube) |
| **Discord Community** | [aka.ms/iq-series/discord](https://aka.ms/iq-series/discord) |

### Azure Service Documentation

| Resource | URL |
|---|---|
| **Azure AI Foundry** | [learn.microsoft.com/azure/ai-studio/](https://learn.microsoft.com/azure/ai-studio/) |
| **Azure AI Search** | [learn.microsoft.com/azure/search/](https://learn.microsoft.com/azure/search/) |
| **Azure OpenAI Service** | [learn.microsoft.com/azure/ai-services/openai/](https://learn.microsoft.com/azure/ai-services/openai/) |

### GitHub Copilot Resources

| Resource | URL |
|---|---|
| **GitHub Copilot Documentation** | [docs.github.com/copilot](https://docs.github.com/copilot) |
| **MCP in VS Code** | [code.visualstudio.com/docs/copilot/chat/mcp-servers](https://code.visualstudio.com/docs/copilot/chat/mcp-servers) |
| **GitHub Codespaces** | [docs.github.com/codespaces](https://docs.github.com/codespaces) |

### Related Modules in This Curriculum

| Module | Title |
|---|---|
| Module 07 | IQ Services Overview (Foundry IQ, Work IQ, Fabric IQ) |
| **Module 08** | **The IQ Series — Official Learning Path** (this module) |
| Module 09 | Architecture and Patterns |

---

> **Last updated:** Module 08 of the Microsoft Fabric × GitHub Copilot learning curriculum.
