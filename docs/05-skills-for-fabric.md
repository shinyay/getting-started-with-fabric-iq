# Module 05: Skills for Fabric (Agent Skills)

> Production-ready AI agent skills for Microsoft Fabric development

---

## Table of Contents

1. [What are Skills for Fabric?](#1-what-are-skills-for-fabric)
2. [Skills vs Prompts vs Agents](#2-skills-vs-prompts-vs-agents)
3. [Supported Personas and Scenarios](#3-supported-personas-and-scenarios)
4. [Complete Skill Catalog](#4-complete-skill-catalog)
5. [Pre-Built Agents](#5-pre-built-agents)
6. [Installation](#6-installation)
7. [Authentication](#7-authentication)
8. [Cross-Tool Compatibility](#8-cross-tool-compatibility)
9. [Example Use Cases](#9-example-use-cases)
10. [Security and Responsible AI](#10-security-and-responsible-ai)
11. [Repository Structure](#11-repository-structure)
12. [Hands-On Exercises](#12-hands-on-exercises)
13. [Key Takeaways](#13-key-takeaways)
14. [What's Next?](#14-whats-next)
15. [Resources](#15-resources)

---

## 1. What are Skills for Fabric?

### Definition

**Skills for Fabric** (also known as **Agent Skills**) is an open-source project maintained by Microsoft at [`microsoft/skills-for-fabric`](https://github.com/microsoft/skills-for-fabric). It provides a collection of **production-ready, first-party agent skills** that enable AI coding assistants to safely **author, query, operate, and govern** Microsoft Fabric workloads.

Think of agent skills as the **hands and eyes** of an AI coding assistant inside the Microsoft Fabric platform. Without skills, an AI assistant can only generate text suggestions. With skills, it can actually *interact* with Fabric—creating warehouses, running Spark jobs, querying KQL databases, and managing Power BI semantic models—all through authenticated, validated API calls.

### Why Do Skills for Fabric Exist?

Microsoft Fabric is an enterprise-grade unified analytics platform that spans data engineering, data warehousing, real-time analytics, data science, and business intelligence. It brings together multiple engines:

- **SQL Data Warehouse (SQLDW)** — T-SQL analytics
- **Apache Spark** — Big data processing
- **Eventhouse (KQL)** — Real-time analytics with Kusto Query Language
- **Power BI** — Semantic models, DAX queries, and reporting

AI coding assistants like GitHub Copilot are excellent at generating code, but they traditionally lack the ability to *interact* with enterprise platforms like Fabric. Skills for Fabric bridges this gap by giving AI agents:

1. **Authenticated API access** — Skills connect to Fabric through Azure AD-secured APIs, not just text prompts
2. **Fabric-aware context** — Skills understand Fabric concepts like workspaces, Lakehouses, capacities, and semantic models
3. **Safe operation boundaries** — Skills enforce validation rules, preventing dangerous operations
4. **Enterprise compliance** — Skills are built with security, governance, and Responsible AI principles

### The Key Differentiator: API-Based, Not Prompt-Based

This is the most critical distinction to understand:

```
┌──────────────────────────────────────────────────────────────────┐
│                     PROMPT-ONLY APPROACH                        │
│                                                                  │
│   User → AI → "Here's some SQL you could run" → User runs it   │
│                                                                  │
│   • AI generates text only                                       │
│   • User must copy/paste and execute manually                    │
│   • No validation or safety checks                               │
│   • No awareness of actual Fabric environment                    │
└──────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────┐
│                   SKILL-BASED APPROACH                           │
│                                                                  │
│   User → AI → Skill → Fabric API → Result → AI → User          │
│                                                                  │
│   • AI calls authenticated Fabric APIs                           │
│   • Operations are validated before execution                    │
│   • Skills understand Fabric resource types and boundaries       │
│   • Results are deterministic and auditable                      │
└──────────────────────────────────────────────────────────────────┘
```

With skills, the AI assistant becomes a **Fabric-aware agent** that can take real actions, not just suggest them.

---

## 2. Skills vs Prompts vs Agents

Understanding the hierarchy of AI-assisted development is essential. Here is a detailed comparison:

| Concept | What It Is | How It Works | Enterprise-Ready? | Example |
|---------|-----------|-------------|-------------------|---------|
| **Prompt** | A text instruction given to an AI model | AI generates a response based on its training data; no external system interaction | ❌ No validation, no auth, no audit trail | *"Write a SQL query to aggregate sales by region in Fabric"* |
| **Skill** | An authenticated, validated API operation | AI invokes a specific capability that connects to Fabric APIs with Azure AD authentication | ✅ Authenticated, validated, auditable | *Run a validated SQL query against a Fabric Warehouse endpoint and return results* |
| **Agent** | An orchestrator that combines multiple skills | AI selects and sequences skills to accomplish complex, multi-step goals | ✅ Full workflow automation with governance | *FabricDataEngineer uses spark + sqldw skills to build a complete medallion architecture* |

### Why Skills Are Better Than Prompts for Enterprise Use

| Concern | Prompt-Only | Skill-Based |
|---------|------------|-------------|
| **Authentication** | None — AI has no identity | Azure AD — every call is authenticated |
| **Authorization** | None — AI suggests anything | Fabric RBAC — skills respect permissions |
| **Validation** | None — AI may generate invalid SQL | Pre-execution validation of syntax and schema |
| **Safety** | Risk of destructive operations | Skills enforce safe operation boundaries |
| **Auditability** | No record of what was executed | Every skill invocation is logged |
| **Prompt Injection** | Vulnerable to manipulation | Built-in prompt-injection protection |
| **Reproducibility** | Output varies between runs | Deterministic, API-based results |
| **Data Privacy** | AI may send data to 3rd parties | Data stays in authenticated Fabric APIs |

### The Agent Composition Model

```
┌─────────────────────────────────────────────────┐
│              FabricDataEngineer Agent            │
│                                                   │
│   ┌─────────────┐  ┌──────────────────────┐     │
│   │ spark-       │  │ sqldw-               │     │
│   │ authoring-cli│  │ authoring-cli        │     │
│   └──────┬──────┘  └──────────┬───────────┘     │
│          │                     │                  │
│   ┌──────┴──────┐  ┌──────────┴───────────┐     │
│   │ spark-       │  │ sqldw-               │     │
│   │ consumption- │  │ consumption-cli      │     │
│   │ cli          │  │                      │     │
│   └─────────────┘  └──────────────────────┘     │
│                                                   │
│   Skills are composed into agents that handle     │
│   multi-step workflows end to end                 │
└─────────────────────────────────────────────────┘
```

---

## 3. Supported Personas and Scenarios

Skills for Fabric is designed around **personas**—the different roles that interact with the Fabric platform. Each persona has distinct needs, and skills are organized to match.

### 3.1 Developers & Data Engineers (Authoring)

**Who they are:** Software developers, data engineers, and DevOps engineers who build and maintain Fabric artifacts.

**What they do with skills:**

| Task | Skill Used | Example Command |
|------|-----------|----------------|
| Create a Lakehouse table | `spark-authoring-cli` | *"Create a Delta table called dim_customer in the Lakehouse"* |
| Build a Spark ETL pipeline | `spark-authoring-cli` | *"Write a PySpark notebook that transforms raw CSV data into curated Delta tables"* |
| Author a SQL Warehouse view | `sqldw-authoring-cli` | *"Create a view in my Warehouse that joins dim_customer with fact_sales"* |
| Set up KQL tables and ingestion | `eventhouse-authoring-cli` | *"Create a KQL table for IoT sensor data with streaming ingestion"* |
| Deploy a semantic model | `powerbi-authoring-cli` | *"Create a Power BI semantic model with measures for revenue analysis"* |
| Automate CI/CD deployments | Multiple authoring skills | *"Deploy all changes from dev to prod workspace"* |

**Typical workflow:**
1. Authenticate with `az login`
2. Use authoring skills to create or modify Fabric objects
3. Use consumption skills to validate the results
4. Commit pipeline definitions to source control

### 3.2 Consumers & Analysts (Consumption)

**Who they are:** Business analysts, data analysts, report consumers, and data scientists who query and explore data.

**What they do with skills:**

| Task | Skill Used | Example Command |
|------|-----------|----------------|
| Query Lakehouse tables | `spark-consumption-cli` | *"Show me the top 10 customers by revenue from the gold layer"* |
| Run SQL analytics | `sqldw-consumption-cli` | *"What are the monthly sales trends for the last 12 months?"* |
| Execute DAX queries | `powerbi-consumption-cli` | *"Run a DAX query to calculate year-over-year growth"* |
| Run KQL queries | `eventhouse-consumption-cli` | *"Query the last 24 hours of IoT sensor anomalies"* |
| Explore metadata | Multiple consumption skills | *"List all tables in the Lakehouse with their row counts"* |
| Monitor usage patterns | Multiple consumption skills | *"Show query performance statistics for the past week"* |

**Key advantage:** Consumers can interact with Fabric data using natural language without needing to install SQL drivers, configure ODBC connections, or know the exact query syntax. The AI agent + skill handles translation.

### 3.3 Admins & Platform Owners

**Who they are:** Fabric administrators, platform engineers, and governance teams who manage the Fabric environment.

**What they do with skills:**

| Task | Agent/Skill Used | Example Command |
|------|-----------------|----------------|
| Review capacity utilization | `FabricAdmin` agent | *"Show me capacity utilization for the last 30 days"* |
| Validate governance policies | `FabricAdmin` agent | *"Check that all workspaces have proper access controls"* |
| Analyze cost trends | `FabricAdmin` agent | *"What is the CU (Capacity Unit) burn rate by workspace?"* |
| Security audit | `FabricAdmin` agent | *"List all users with admin access across workspaces"* |
| Performance monitoring | `FabricAdmin` agent | *"Identify the top 10 slowest queries this week"* |
| Observability dashboards | `FabricAdmin` agent | *"Generate a summary of system health metrics"* |

### 3.4 Cross-Workload Agents

**Who they are:** Teams running end-to-end data workflows that span multiple Fabric engines.

**Scenarios:**

#### Medallion Architecture (Bronze → Silver → Gold)

```
┌──────────┐    ┌──────────┐    ┌──────────┐
│  Bronze  │───▶│  Silver  │───▶│   Gold   │
│  (Raw)   │    │ (Curated)│    │(Business)│
│          │    │          │    │          │
│ Spark    │    │ Spark +  │    │ SQL DW + │
│ Ingest   │    │ Transform│    │ Power BI │
└──────────┘    └──────────┘    └──────────┘
```

The `FabricDataEngineer` agent combines Spark and SQL skills to build this architecture end to end:

1. **Bronze:** Ingest raw data into Lakehouse Delta tables using `spark-authoring-cli`
2. **Silver:** Transform and cleanse data with `spark-authoring-cli` notebooks
3. **Gold:** Create business-ready views with `sqldw-authoring-cli`
4. **Semantic:** Build Power BI models with `powerbi-authoring-cli`

#### Migration and Modernization

- Analyze legacy SQL Server or Azure SQL workloads
- Generate migration plans for Fabric
- Create equivalent Fabric artifacts using authoring skills

#### Data Quality and Observability

- Run data quality checks across layers
- Monitor pipeline execution metrics
- Generate data lineage documentation

---

## 4. Complete Skill Catalog

### Authoring Skills

Authoring skills allow AI agents to **create, modify, and manage** Fabric resources.

| Skill Name | Engine | Purpose | Key Capabilities |
|-----------|--------|---------|-----------------|
| `sqldw-authoring-cli` | SQL Data Warehouse | Author Warehouses, Lakehouse SQL Endpoints, and Mirrored Databases | Create/alter tables, views, stored procedures; manage schemas; deploy DDL changes |
| `spark-authoring-cli` | Apache Spark | Build Fabric Spark and Data Engineering workflows | Create notebooks, define pipelines, manage Delta tables, configure Spark settings |
| `eventhouse-authoring-cli` | Eventhouse (KQL) | Manage KQL tables, ingestion, policies, and functions | Create KQL databases, define tables, set retention policies, configure streaming ingestion |
| `powerbi-authoring-cli` | Power BI | Create and deploy Power BI semantic models | Define measures, calculated columns, relationships; create and publish datasets |

### Consumption Skills

Consumption skills allow AI agents to **query, explore, and analyze** Fabric data in read-only mode.

| Skill Name | Engine | Purpose | Key Capabilities |
|-----------|--------|---------|-----------------|
| `sqldw-consumption-cli` | SQL Data Warehouse | Query Warehouses and SQL Endpoints | Execute T-SQL queries, explore metadata, view query statistics |
| `spark-consumption-cli` | Apache Spark | Analyze Lakehouse tables interactively | Read Delta tables, run Spark SQL, inspect schemas and row counts |
| `eventhouse-consumption-cli` | Eventhouse (KQL) | Run read-only KQL queries | Execute Kusto queries, explore time-series data, aggregate streaming data |
| `powerbi-consumption-cli` | Power BI | Query semantic models and execute DAX | Run DAX queries, explore measures and dimensions, retrieve report metadata |

### Utility Skills

| Skill Name | Purpose | How to Invoke |
|-----------|---------|---------------|
| `check-updates` | Automatically checks for marketplace updates at session start | `/skills-for-fabric:check-updates` |

### How the Update Check Works

The `check-updates` utility runs automatically at the beginning of each Copilot CLI session:

1. Checks GitHub releases for `microsoft/skills-for-fabric`
2. Compares the latest release version against your locally installed version
3. If an update is available, displays the changelog and update instructions
4. The check runs **once per session** and is **non-blocking** (it doesn't slow you down)

---

## 5. Pre-Built Agents

Agents are higher-level orchestrators that combine multiple skills to accomplish complex, multi-step workflows. Agent definitions live in the `agents/` directory of the repository.

### 5.1 FabricDataEngineer Agent

**Purpose:** End-to-end data engineering workflows within Microsoft Fabric.

**Skills it combines:**
- `spark-authoring-cli` — Build and manage Spark pipelines
- `spark-consumption-cli` — Query and validate Spark results
- `sqldw-authoring-cli` — Create warehouse objects
- `sqldw-consumption-cli` — Query and validate warehouse data

**Core use cases:**

| Use Case | Description |
|----------|-------------|
| **Medallion Architecture** | Build Bronze → Silver → Gold data layers using Spark ingestion and SQL views |
| **ETL/ELT Pipelines** | Design and implement Extract-Transform-Load workflows across Lakehouse and Warehouse |
| **Data Migration** | Migrate data from legacy systems into Fabric Lakehouses and Warehouses |
| **Data Quality** | Implement quality checks, validation rules, and data profiling across layers |

**Example interaction:**

```
You: Build a medallion architecture for NYC taxi data in my workspace

FabricDataEngineer:
1. [spark-authoring-cli] Creating Bronze layer: raw taxi data ingestion notebook
2. [spark-authoring-cli] Creating Silver layer: cleansing and standardization notebook
3. [sqldw-authoring-cli] Creating Gold layer: business-ready views and aggregations
4. [spark-consumption-cli] Validating row counts across layers
5. [sqldw-consumption-cli] Running quality checks on Gold views
```

### 5.2 FabricAdmin Agent

**Purpose:** Platform administration, governance, and operational management of Fabric environments.

**Skills it combines:**
- Capacity management APIs
- Workspace governance APIs
- Security and access control APIs
- Usage and performance monitoring APIs

**Core use cases:**

| Use Case | Description |
|----------|-------------|
| **Capacity Management** | Monitor CU utilization, identify overprovisioned or throttled workloads, plan scaling |
| **Governance** | Validate access controls, audit workspace permissions, enforce naming conventions |
| **Security** | Review admin access, check data sensitivity labels, validate network configurations |
| **Cost Analysis** | Track CU consumption by workspace, identify cost optimization opportunities |
| **Observability** | Monitor query performance, pipeline success rates, and system health metrics |

**Example interaction:**

```
You: Give me a governance health check for my Fabric tenant

FabricAdmin:
1. Scanning all workspaces for access control configuration...
2. Checking capacity utilization across regions...
3. Reviewing admin role assignments...
4. Analyzing cost trends for the last 30 days...
5. Generating governance health report...

Results:
- 3 workspaces have overly permissive access (Member role for all users)
- East US capacity is at 87% utilization (consider scaling)
- 2 service principals have unused admin access
- Monthly CU cost increased 15% — driven by Spark workloads in workspace "analytics-dev"
```

---

## 6. Installation

There are multiple ways to install Skills for Fabric. Choose the method that best fits your environment.

### 6.1 Via GitHub Copilot CLI (Recommended)

This is the fastest and most maintainable approach. The Copilot CLI plugin system handles versioning, updates, and configuration automatically.

#### Step 1: Connect to the Skills for Fabric Marketplace

Open your terminal and run:

```bash
/plugin marketplace add microsoft/skills-for-fabric
```

**What this does:**
- Registers the `microsoft/skills-for-fabric` repository as a plugin source
- Downloads the plugin manifest (list of available skills and agents)
- Makes the skill collection available for installation

**Expected output:**
```
✓ Added marketplace source: microsoft/skills-for-fabric
  Available collections: fabric-collection
  Available skills: 9
  Available agents: 2
```

#### Step 2: Install the Full Skill Collection

```bash
/plugin install skills-for-fabric@fabric-collection
```

**What this does:**
- Downloads and installs all 9 skills and 2 agents
- Configures MCP (Model Context Protocol) server registration
- Sets up cross-tool compatibility files

**Expected output:**
```
✓ Installed skills-for-fabric@fabric-collection
  Skills: sqldw-authoring-cli, sqldw-consumption-cli, spark-authoring-cli,
          spark-consumption-cli, eventhouse-authoring-cli, eventhouse-consumption-cli,
          powerbi-authoring-cli, powerbi-consumption-cli, check-updates
  Agents: FabricDataEngineer, FabricAdmin
```

#### Step 3 (Optional): Install by Persona

If you only need a subset of skills, install by persona:

```bash
# For developers and data engineers (authoring skills only)
/plugin install fabric-authoring@fabric-collection

# For analysts and consumers (consumption skills only)
/plugin install fabric-consumption@fabric-collection
```

#### Step 4 (Optional): Filter by Engine

If you work with a specific Fabric engine, filter the installation:

```bash
# Spark skills only
/plugin install skills-for-fabric@fabric-collection --filter "spark-*"

# SQL Data Warehouse skills only
/plugin install skills-for-fabric@fabric-collection --filter "sqldw-*"

# Eventhouse (KQL) skills only
/plugin install skills-for-fabric@fabric-collection --filter "eventhouse-*"

# Power BI skills only
/plugin install skills-for-fabric@fabric-collection --filter "powerbi-*"
```

#### Verifying the Installation

After installation, verify that skills are loaded:

```bash
/skills list
```

Expected output:
```
Installed Skills:
  ✓ sqldw-authoring-cli        Author Warehouses & SQL Endpoints
  ✓ sqldw-consumption-cli      Query Warehouses & SQL Endpoints
  ✓ spark-authoring-cli         Build Spark & Data Engineering workflows
  ✓ spark-consumption-cli       Analyze Lakehouse tables
  ✓ eventhouse-authoring-cli    Manage KQL databases & tables
  ✓ eventhouse-consumption-cli  Run read-only KQL queries
  ✓ powerbi-authoring-cli       Create Power BI semantic models
  ✓ powerbi-consumption-cli     Query semantic models & DAX
  ✓ check-updates               Check for marketplace updates
```

### 6.2 Manual Installation

If you prefer manual control or need to customize the installation, clone the repository directly.

#### Step 1: Clone the Repository

```bash
git clone https://github.com/microsoft/skills-for-fabric.git
cd skills-for-fabric
```

#### Step 2: Run the Installer

**On macOS or Linux:**

```bash
chmod +x ./install.sh
./install.sh
```

**On Windows (PowerShell):**

```powershell
.\install.ps1
```

**What the installer does:**

1. Detects your operating system and shell environment
2. Copies skill definitions to the appropriate config directory
3. Sets up cross-tool compatibility files (`.cursorrules`, `CLAUDE.md`, etc.)
4. Registers the MCP server configuration
5. Verifies that Azure CLI is installed for authentication

#### Step 3: Verify the Installation

```bash
ls -la ~/.config/github-copilot/skills/
```

You should see the skill files installed in your local configuration directory.

### 6.3 MCP Server Registration

The Model Context Protocol (MCP) server is what enables AI tools to discover and invoke skills at runtime. Registration is typically handled automatically by the installer, but you can also do it manually.

#### On macOS or Linux:

```bash
chmod +x ./mcp-setup/register-fabric-mcp.sh
./mcp-setup/register-fabric-mcp.sh
```

#### On Windows:

```powershell
.\mcp-setup\register-fabric-mcp.ps1
```

**What MCP registration does:**

1. **Registers the skill server** — Tells your AI tool where to find the Fabric skills
2. **Configures tool metadata** — Exposes skill names, descriptions, and parameter schemas
3. **Sets up authentication hooks** — Connects the Azure AD token flow to skill invocations
4. **Enables discovery** — Allows AI agents to list and select available skills dynamically

**Why it matters:** Without MCP registration, your AI tool won't know that Fabric skills exist. MCP is the standard protocol that connects AI agents to external tools and services.

See `mcp-setup/README.md` in the repository for advanced configuration options.

---

## 7. Authentication

All Fabric operations require **Azure AD authentication**. Skills for Fabric never stores credentials—it relies on your existing Azure AD session.

### 7.1 Interactive Login (Development)

For local development and exploration, use the Azure CLI:

```bash
# Step 1: Log in to Azure
az login

# Step 2: Verify your account
az account show --query '{name:name, id:id, tenantId:tenantId}' -o table

# Step 3: Get a Fabric API token (for verification)
az account get-access-token --resource https://api.fabric.microsoft.com
```

**Expected output for token request:**
```json
{
  "accessToken": "eyJ0eXAiOiJKV1QiLCJhbGci...",
  "expiresOn": "2025-01-15 14:30:00.000000",
  "subscription": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "tenant": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "tokenType": "Bearer"
}
```

### 7.2 How Skills Use Authentication

When a skill is invoked:

```
┌────────────┐    ┌──────────────┐    ┌─────────────┐    ┌──────────┐
│  AI Agent  │───▶│    Skill     │───▶│  Azure AD   │───▶│  Fabric  │
│            │    │              │    │  Token      │    │  API     │
│  "Run this │    │ Validates    │    │  Provider   │    │          │
│   query"   │    │ request,     │    │             │    │ Executes │
│            │    │ gets token   │    │ Returns     │    │ and      │
│            │◀───│              │◀───│ JWT token   │◀───│ returns  │
│  Results   │    │ Returns      │    │             │    │ results  │
└────────────┘    └──────────────┘    └─────────────┘    └──────────┘
```

1. The AI agent decides to invoke a skill (e.g., `sqldw-consumption-cli`)
2. The skill validates the request parameters
3. The skill obtains an Azure AD token using your existing session (`az account get-access-token`)
4. The skill calls the Fabric REST API with the token
5. Results are returned to the AI agent, which formats them for you

### 7.3 Service Principal for Automation

For CI/CD pipelines and automated scenarios, use a service principal instead of interactive login:

```bash
# Step 1: Create a service principal
az ad sp create-for-rbac --name "fabric-skills-automation" --role Contributor

# Step 2: Log in with the service principal
az login --service-principal \
  --username <app-id> \
  --password <client-secret> \
  --tenant <tenant-id>

# Step 3: Get a Fabric API token
az account get-access-token --resource https://api.fabric.microsoft.com
```

**Required permissions for the service principal:**
- Fabric workspace access (Contributor or higher)
- Azure AD application registration
- Appropriate Fabric item-level permissions (read, write, execute)

### 7.4 Security Principles

| Principle | Implementation |
|-----------|---------------|
| **No stored secrets** | Skills never persist tokens or credentials |
| **Token-based auth** | Every API call uses a short-lived Azure AD JWT |
| **Least privilege** | Skills only request the permissions they need |
| **Session-scoped** | Tokens are scoped to the current session |
| **Audit trail** | All API calls are logged in Azure AD audit logs |

---

## 8. Cross-Tool Compatibility

Skills for Fabric is optimized for **GitHub Copilot CLI** but designed to work across multiple AI coding tools. Each tool has a specific configuration file that translates the skill definitions into the tool's native format.

### Compatibility Matrix

| AI Tool | Primary Use | Setup Method | Configuration File | Notes |
|---------|-----------|-------------|-------------------|-------|
| **GitHub Copilot CLI** | Terminal-based AI coding | Automatic via plugin system | Managed by plugin installer | Primary platform; full feature support |
| **VS Code Copilot** | IDE-based AI coding | Copy skills to project | `.github/skills/` directory | Skills appear in Copilot Chat |
| **Claude Code** | Terminal-based AI coding | Copy compatibility file | `compatibility/CLAUDE.md` | Instructions for Claude's agent system |
| **Cursor** | IDE-based AI coding | Copy rules file | `compatibility/.cursorrules` | Cursor reads rules from project root |
| **Codex / Jules** | Autonomous AI agents | Copy agents file | `compatibility/AGENTS.md` | Agent-level instructions |
| **Windsurf** | IDE-based AI coding | Copy rules file | `compatibility/.windsurfrules` | Windsurf reads rules from project root |

### How Compatibility Works

Each AI tool has its own convention for discovering and loading external skills:

```
skills-for-fabric/
├── .github/
│   └── skills/                    ← VS Code Copilot reads from here
│       ├── sqldw-authoring.md
│       ├── spark-authoring.md
│       └── ...
├── compatibility/
│   ├── CLAUDE.md                  ← Claude Code reads this
│   ├── .cursorrules               ← Cursor reads this
│   ├── AGENTS.md                  ← Codex/Jules reads this
│   └── .windsurfrules             ← Windsurf reads this
└── skills/                        ← GitHub Copilot CLI reads from here
    ├── sqldw-authoring-cli/
    ├── spark-authoring-cli/
    └── ...
```

### Setting Up for VS Code Copilot

If you want skills available in VS Code Copilot Chat:

```bash
# From your project root
cp -r skills-for-fabric/.github/skills/ .github/skills/
```

Then in VS Code, Copilot Chat will automatically detect and offer the Fabric skills.

### Setting Up for Claude Code

```bash
# From your project root
cp skills-for-fabric/compatibility/CLAUDE.md ./CLAUDE.md
```

Claude Code reads the `CLAUDE.md` file at the project root for tool instructions.

### Setting Up for Cursor

```bash
# From your project root
cp skills-for-fabric/compatibility/.cursorrules ./.cursorrules
```

Cursor reads `.cursorrules` from the project root to understand available tools.

### Setting Up for Codex / Jules

```bash
# From your project root
cp skills-for-fabric/compatibility/AGENTS.md ./AGENTS.md
```

### Setting Up for Windsurf

```bash
# From your project root
cp skills-for-fabric/compatibility/.windsurfrules ./.windsurfrules
```

> **Note:** The install scripts (`install.sh` / `install.ps1`) handle most of this configuration automatically. Manual setup is only needed if you want to customize the configuration or use a tool that wasn't detected during installation.

---

## 9. Example Use Cases

### 9.1 Analytics PDF Report

**Scenario:** You need to analyze Fabric data and produce a formatted PDF report for stakeholders.

**What the agent does:**

1. Connects to your Fabric Warehouse or Lakehouse using `sqldw-consumption-cli` or `spark-consumption-cli`
2. Runs analytical queries to gather metrics, trends, and KPIs
3. Generates visualizations and summary tables
4. Compiles the results into a production-ready PDF report

**Example prompt:**

```
Generate a quarterly sales analytics PDF report from the gold layer
in my Fabric Warehouse. Include:
- Revenue trends by region (monthly)
- Top 10 products by units sold
- Year-over-year growth comparison
- Executive summary with key insights
```

**Skills involved:** `sqldw-consumption-cli`, `powerbi-consumption-cli`

### 9.2 Document My Workspace

**Scenario:** You need to create structured documentation of all artifacts in a Fabric workspace for onboarding or compliance.

**What the agent does:**

1. Inspects the Fabric workspace using consumption skills
2. Catalogs all artifacts: Lakehouses, Warehouses, Notebooks, Pipelines, Semantic Models
3. Documents schemas, relationships, and data flows
4. Produces structured Markdown documentation

**Example prompt:**

```
Document everything in my "analytics-prod" Fabric workspace.
For each artifact, include:
- Name and type
- Schema/structure
- Row counts (for tables)
- Last modified date
- Dependencies on other artifacts
```

**Skills involved:** `sqldw-consumption-cli`, `spark-consumption-cli`, `powerbi-consumption-cli`

### 9.3 NYC Taxi Medallion Project

**Scenario:** Build a complete medallion architecture using the public NYC Taxi dataset—a common data engineering reference project.

**What the agent does:**

1. **Bronze Layer:** Ingests raw NYC taxi parquet files into a Lakehouse using `spark-authoring-cli`
2. **Silver Layer:** Cleanses and standardizes the data (date formats, null handling, deduplication)
3. **Gold Layer:** Creates business-ready aggregations using `sqldw-authoring-cli`
4. **Semantic Layer:** Builds a Power BI semantic model using `powerbi-authoring-cli`

**Example prompt:**

```
Build a medallion architecture for NYC taxi data in my Fabric workspace:
1. Ingest the raw parquet files into a Bronze Lakehouse table
2. Create a Silver notebook that cleanses dates, removes nulls, and
   standardizes column names
3. Create Gold SQL views for trip analytics: trips by hour, revenue
   by zone, average trip duration
4. Build a Power BI semantic model with DAX measures for reporting
```

**Skills involved:** `spark-authoring-cli`, `spark-consumption-cli`, `sqldw-authoring-cli`, `sqldw-consumption-cli`, `powerbi-authoring-cli`

### 9.4 Dashboard App

**Scenario:** Create an interactive dashboard application connected to Fabric data.

**What the agent does:**

1. Queries Fabric data sources to understand available metrics
2. Creates an interactive dashboard layout
3. Connects dashboard components to live Fabric data
4. Configures refresh schedules and interactivity

**Example prompt:**

```
Create an interactive dashboard app that shows:
- Real-time sales metrics from my Fabric Warehouse
- Filterable by region, product category, and time period
- Auto-refreshing every 15 minutes
- Executive summary card at the top
```

**Skills involved:** `sqldw-consumption-cli`, `powerbi-authoring-cli`, `powerbi-consumption-cli`

---

## 10. Security and Responsible AI

Skills for Fabric is built with enterprise-grade security and Responsible AI principles from the ground up.

### 10.1 Security Measures

| Security Layer | Implementation | Description |
|---------------|---------------|-------------|
| **Secret Scanning** | TruffleHog + Gitleaks | All code is continuously scanned for accidentally committed secrets, API keys, and tokens |
| **Prompt-Injection Protection** | Built-in filters | Skills validate inputs to prevent prompt injection attacks that could hijack the AI agent |
| **No Arbitrary Code Execution** | Sandboxed operations | Skills execute only predefined, validated operations—never arbitrary user code |
| **Input Validation** | Schema-based validation | Every input parameter is validated against a strict schema before execution |
| **Output Sanitization** | Secret redaction | Any secrets or sensitive data are redacted from skill outputs |
| **Dependency Scanning** | Automated CVE checks | All dependencies are scanned for known vulnerabilities |

### 10.2 Responsible AI Principles

Skills for Fabric follows Microsoft's Responsible AI framework:

| Principle | How It's Applied |
|-----------|-----------------|
| **Instruction/Data Separation** | Clear boundaries between skill instructions and user-provided data prevent confusion and manipulation |
| **Input Validation & Sanitization** | All user inputs are validated and sanitized before being used in API calls |
| **Secret Redaction** | Outputs are scanned and sanitized to prevent accidental exposure of sensitive information |
| **OWASP LLM Top 10** | Skills are tested against the OWASP Top 10 for LLM Applications, including prompt injection, data leakage, and insecure output handling |
| **Deterministic Actions** | Skills produce predictable, repeatable results—not probabilistic AI-generated outputs |
| **Audit Logging** | All skill invocations are logged for compliance and troubleshooting |

### 10.3 OWASP LLM Top 10 Coverage

The skills are specifically tested against:

1. **LLM01: Prompt Injection** — Input sanitization and instruction/data separation
2. **LLM02: Insecure Output Handling** — Output validation and secret redaction
3. **LLM03: Training Data Poisoning** — Skills use APIs, not training data
4. **LLM04: Model Denial of Service** — Rate limiting and resource controls
5. **LLM05: Supply Chain Vulnerabilities** — Dependency scanning and signed releases
6. **LLM06: Sensitive Information Disclosure** — Secret scanning and output sanitization
7. **LLM07: Insecure Plugin Design** — Schema validation and least privilege
8. **LLM08: Excessive Agency** — Skills have bounded capabilities
9. **LLM09: Overreliance** — Skills produce verifiable, API-based results
10. **LLM10: Model Theft** — No model artifacts are included or exposed

### 10.4 Data Handling and Privacy

| Aspect | Policy |
|--------|--------|
| **Data Processing** | Data is processed locally or via authenticated Fabric APIs — never sent to third-party services |
| **Credential Management** | Azure AD tokens and GitHub Secrets are used; no credentials stored by skills |
| **Audit Logging** | All executions are logged through Azure AD and Fabric audit systems |
| **Data Residency** | Data stays within your Azure tenant and Fabric capacity region |

---

## 11. Repository Structure

The `microsoft/skills-for-fabric` repository is organized as follows:

```
skills-for-fabric/
│
├── agents/                        # Pre-built agent definitions
│   ├── FabricDataEngineer/        #   Data engineering agent (medallion, ETL, migration)
│   └── FabricAdmin/               #   Admin agent (capacity, governance, security)
│
├── skills/                        # Individual skill implementations
│   ├── sqldw-authoring-cli/       #   SQL DW authoring skill
│   ├── sqldw-consumption-cli/     #   SQL DW consumption skill
│   ├── spark-authoring-cli/       #   Spark authoring skill
│   ├── spark-consumption-cli/     #   Spark consumption skill
│   ├── eventhouse-authoring-cli/  #   Eventhouse authoring skill
│   ├── eventhouse-consumption-cli/#   Eventhouse consumption skill
│   ├── powerbi-authoring-cli/     #   Power BI authoring skill
│   ├── powerbi-consumption-cli/   #   Power BI consumption skill
│   └── check-updates/             #   Update checker utility
│
├── compatibility/                 # Cross-tool configuration files
│   ├── CLAUDE.md                  #   Claude Code compatibility
│   ├── .cursorrules               #   Cursor compatibility
│   ├── AGENTS.md                  #   Codex/Jules compatibility
│   └── .windsurfrules             #   Windsurf compatibility
│
├── .github/
│   └── skills/                    #   VS Code Copilot compatibility
│
├── docs/                          # Documentation
│   ├── compliance/                #   Security and compliance docs
│   └── assets/                    #   Images and diagrams
│
├── mcp-setup/                     # MCP server registration scripts
│   ├── register-fabric-mcp.sh     #   Linux/macOS registration
│   ├── register-fabric-mcp.ps1   #   Windows registration
│   └── README.md                  #   MCP setup documentation
│
├── install.ps1                    # Windows installer
├── install.sh                     # Linux/macOS installer
├── SECURITY.md                    # Security policy and vulnerability reporting
├── CONTRIBUTING.md                # Contribution guidelines
├── LICENSE                        # MIT License
└── README.md                      # Project documentation
```

### Key Directories Explained

| Directory | Purpose | When You Need It |
|-----------|---------|-----------------|
| `agents/` | Pre-built agent definitions that combine multiple skills | When you want multi-step, cross-workload automation |
| `skills/` | Individual, focused skill implementations | When you want to use a specific capability |
| `compatibility/` | Configuration files for non-Copilot-CLI tools | When using Claude Code, Cursor, Codex, or Windsurf |
| `docs/` | Documentation, compliance artifacts, and diagrams | When you need to understand or audit the project |
| `mcp-setup/` | MCP server registration scripts | When setting up the connection between your AI tool and skills |

---

## 12. Hands-On Exercises

### Exercise 1: Clone and Install Skills for Fabric

**Objective:** Set up Skills for Fabric on your local machine using the manual installation method.

**Steps:**

```bash
# 1. Clone the repository
git clone https://github.com/microsoft/skills-for-fabric.git

# 2. Navigate to the directory
cd skills-for-fabric

# 3. Review the repository structure
ls -la

# 4. Run the installer (macOS/Linux)
chmod +x ./install.sh
./install.sh

# 5. Verify the installation completed successfully
echo "Installation complete. Check the output above for any errors."
```

**Expected result:** The installer copies skill definitions to your configuration directory and registers the MCP server.

**Verification:**

```bash
# Check that skill files were installed
ls -la ~/.config/github-copilot/skills/ 2>/dev/null || echo "Check your tool's config directory"
```

---

### Exercise 2: Authenticate with Azure AD

**Objective:** Set up Azure AD authentication so skills can interact with your Fabric environment.

**Prerequisites:** Azure CLI installed (`az --version`), an active Azure subscription, and a Fabric workspace.

**Steps:**

```bash
# 1. Log in to Azure
az login

# 2. List your subscriptions and select the correct one
az account list --query '[].{Name:name, ID:id, IsDefault:isDefault}' -o table

# 3. Set the correct subscription (if needed)
az account set --subscription "<your-subscription-id>"

# 4. Verify you can get a Fabric token
az account get-access-token --resource https://api.fabric.microsoft.com --query 'accessToken' -o tsv | head -c 50
echo "... (token truncated for security)"

# 5. Verify the token expiration
az account get-access-token --resource https://api.fabric.microsoft.com --query 'expiresOn' -o tsv
```

**Expected result:** You should see a truncated JWT token and an expiration timestamp in the future.

**Troubleshooting:**

| Issue | Solution |
|-------|----------|
| `az: command not found` | Install Azure CLI: `curl -sL https://aka.ms/InstallAzureCLIDeb \| sudo bash` |
| `AADSTS50076` | Multi-factor authentication required — complete the MFA prompt in your browser |
| `AADSTS700016` | App not found — ensure your tenant has Fabric enabled |
| Token expires quickly | Tokens last ~1 hour by default; re-run `az login` when expired |

---

### Exercise 3: Use an Authoring Skill

**Objective:** Use the `sqldw-authoring-cli` skill to create a table in a Fabric Warehouse.

**Prerequisites:** Exercises 1 and 2 completed, a Fabric Warehouse in your workspace.

**Steps:**

1. Open GitHub Copilot CLI in your terminal
2. Verify skills are loaded:
   ```
   /skills list
   ```
3. Ask Copilot to create a table:
   ```
   Create a dim_date dimension table in my Fabric Warehouse with columns:
   date_key (INT, primary key), full_date (DATE), year (INT),
   quarter (INT), month (INT), month_name (VARCHAR(20)),
   day_of_week (INT), day_name (VARCHAR(20)), is_weekend (BIT)
   ```
4. Review the generated DDL before approving execution
5. Verify the table was created:
   ```
   List all tables in my Fabric Warehouse
   ```

**Expected result:** The skill generates and executes a `CREATE TABLE` statement through the Fabric SQL API, creating the `dim_date` table.

---

### Exercise 4: Use a Consumption Skill

**Objective:** Use the `sqldw-consumption-cli` skill to query data from a Fabric Warehouse.

**Prerequisites:** Exercise 3 completed (or any existing tables in your Warehouse).

**Steps:**

1. Open GitHub Copilot CLI in your terminal
2. Query your Warehouse:
   ```
   Show me all tables in my Fabric Warehouse with their row counts
   ```
3. Run an analytical query:
   ```
   Query the top 10 rows from the dim_date table, ordered by date_key
   ```
4. Explore metadata:
   ```
   Show me the column definitions and data types for the dim_date table
   ```

**Expected result:** The skill executes read-only T-SQL queries against your Warehouse and returns formatted results.

---

### Exercise 5: Install via Copilot CLI Plugin Marketplace

**Objective:** Install Skills for Fabric using the recommended plugin marketplace method.

**Steps:**

1. Open GitHub Copilot CLI in your terminal

2. Add the marketplace source:
   ```
   /plugin marketplace add microsoft/skills-for-fabric
   ```

3. Install the full collection:
   ```
   /plugin install skills-for-fabric@fabric-collection
   ```

4. Verify installed skills:
   ```
   /skills list
   ```

5. Check for updates:
   ```
   /skills-for-fabric:check-updates
   ```

**Expected result:** All 9 skills and 2 agents are installed and ready to use.

---

### Exercise 6: Try the FabricDataEngineer Agent

**Objective:** Use the FabricDataEngineer agent to build a simple data pipeline.

**Prerequisites:** Exercises 1-5 completed, a Fabric workspace with a Lakehouse.

**Steps:**

1. Open GitHub Copilot CLI in your terminal

2. Ask the FabricDataEngineer agent to build a pipeline:
   ```
   @FabricDataEngineer Create a simple medallion architecture for
   sample customer data:
   - Bronze: A table with columns (id, name, email, signup_date, raw_json)
   - Silver: Cleansed version with validated emails and parsed dates
   - Gold: A summary view showing signups by month
   ```

3. Review each step as the agent works through the pipeline

4. Validate the results:
   ```
   Show me the row counts for the bronze, silver, and gold layers
   ```

**Expected result:** The agent uses `spark-authoring-cli` and `sqldw-authoring-cli` to create the complete medallion architecture, then uses consumption skills to validate the results.

---

## 13. Key Takeaways

1. **Skills ≠ Prompts:** Skills for Fabric provides authenticated, API-based operations—not just text suggestions. This makes AI interactions with Fabric reliable, secure, and auditable.

2. **Organized by Persona:** Skills are grouped into authoring (create/modify), consumption (query/explore), and utility categories, matching the way teams actually work with Fabric.

3. **Agents Compose Skills:** Pre-built agents like `FabricDataEngineer` and `FabricAdmin` combine multiple skills to handle complex, multi-step workflows end to end.

4. **Enterprise Security:** Every operation uses Azure AD authentication, prompt-injection protection, input validation, and secret scanning. Skills are tested against the OWASP LLM Top 10.

5. **Cross-Tool Compatible:** While optimized for GitHub Copilot CLI, skills work with VS Code Copilot, Claude Code, Cursor, Codex/Jules, and Windsurf through compatibility configuration files.

6. **Easy Installation:** Install via the Copilot CLI plugin marketplace (`/plugin install`) for automatic updates, or clone the repository for manual control.

7. **No Stored Secrets:** Skills never persist credentials. Authentication flows through Azure AD with short-lived tokens.

8. **Automatic Updates:** The `check-updates` utility keeps your installation current with zero manual effort.

9. **Open Source (MIT):** The project is open source, welcoming community contributions with clear guidelines for tests, security scans, and code review.

10. **Production Ready:** These are first-party Microsoft skills designed for production use—not experimental prototypes.

---

## 14. What's Next?

In **[Module 06: MCP (Model Context Protocol)](./06-mcp.md)**, we'll dive deeper into:

- What MCP is and how it enables tool-agent communication
- How Skills for Fabric uses MCP under the hood
- Setting up and configuring MCP servers
- Building custom MCP integrations for Fabric
- Advanced MCP patterns for enterprise workflows

MCP is the foundation that makes skills discoverable and invocable by AI agents. Understanding MCP will give you the complete picture of how AI coding assistants interact with external tools like Microsoft Fabric.

---

## 15. Resources

### Official Documentation

| Resource | URL |
|----------|-----|
| Skills for Fabric Repository | [github.com/microsoft/skills-for-fabric](https://github.com/microsoft/skills-for-fabric) |
| Microsoft Fabric Documentation | [learn.microsoft.com/fabric](https://learn.microsoft.com/fabric) |
| Azure AD Authentication | [learn.microsoft.com/azure/active-directory](https://learn.microsoft.com/azure/active-directory) |
| Model Context Protocol (MCP) | [modelcontextprotocol.io](https://modelcontextprotocol.io) |
| OWASP LLM Top 10 | [owasp.org/www-project-top-10-for-large-language-model-applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) |

### Related Tools

| Tool | Purpose | URL |
|------|---------|-----|
| Azure CLI | Authentication and Azure management | [learn.microsoft.com/cli/azure](https://learn.microsoft.com/cli/azure/) |
| GitHub Copilot CLI | Terminal-based AI coding assistant | [githubnext.com/projects/copilot-cli](https://githubnext.com/projects/copilot-cli) |
| GitHub Copilot for VS Code | IDE-based AI coding assistant | [marketplace.visualstudio.com](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot) |

### Community

| Channel | Link |
|---------|------|
| Report a Bug | [github.com/microsoft/skills-for-fabric/issues](https://github.com/microsoft/skills-for-fabric/issues/new?template=bug_report.md) |
| Security Issues | See `SECURITY.md` in the repository |
| Contributing | See `CONTRIBUTING.md` in the repository |

---

> **Module 05 Complete** — You now understand how Skills for Fabric enables AI coding assistants to interact with Microsoft Fabric through authenticated, validated, enterprise-grade agent skills. Next up: [Module 06: MCP](./06-mcp.md)
