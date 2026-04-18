# Module 06: Model Context Protocol (MCP)

> The universal protocol connecting AI assistants to Microsoft Fabric

---

## 1. What is MCP?

**Model Context Protocol (MCP)** is an open standard that defines how AI assistants communicate with external services, APIs, and data sources. Created by **Anthropic** in late 2024 and rapidly adopted across the industry, MCP provides a **universal, standardized interface** that allows any compatible AI tool — GitHub Copilot, Claude, Cursor, Codex, and more — to discover, connect to, and interact with external systems without custom integration code.

### The Problem MCP Solves

Before MCP, every AI tool needed **bespoke integration code** for every external service:

```
                    WITHOUT MCP (N × M integrations)
 ┌──────────────┐
 │ GitHub       │──── Custom Plugin ──── Fabric
 │ Copilot      │──── Custom Plugin ──── Azure SQL
 │              │──── Custom Plugin ──── Postgres
 └──────────────┘
 ┌──────────────┐
 │ Claude       │──── Custom Plugin ──── Fabric
 │              │──── Custom Plugin ──── Azure SQL
 │              │──── Custom Plugin ──── Postgres
 └──────────────┘
 ┌──────────────┐
 │ Cursor       │──── Custom Plugin ──── Fabric
 │              │──── Custom Plugin ──── Azure SQL
 │              │──── Custom Plugin ──── Postgres
 └──────────────┘

 Total integrations needed: 3 AI tools × 3 services = 9 custom plugins
```

With MCP, each service implements the protocol **once**, and every compatible AI tool can connect:

```
                     WITH MCP (N + M integrations)
 ┌──────────────┐
 │ GitHub       │─┐
 │ Copilot      │ │
 └──────────────┘ │
 ┌──────────────┐ │     ┌──────────┐     ┌──────────────┐
 │ Claude       │─┼─────│   MCP    │─────│ Fabric       │
 │              │ │     │ Protocol │     │ MCP Server   │
 └──────────────┘ │     └──────────┘     └──────────────┘
 ┌──────────────┐ │     ┌──────────┐     ┌──────────────┐
 │ Cursor       │─┼─────│   MCP    │─────│ Azure SQL    │
 │              │ │     │ Protocol │     │ MCP Server   │
 └──────────────┘ │     └──────────┘     └──────────────┘
                  │     ┌──────────┐     ┌──────────────┐
                  └─────│   MCP    │─────│ Postgres     │
                        │ Protocol │     │ MCP Server   │
                        └──────────┘     └──────────────┘

 Total integrations needed: 3 AI tools + 3 servers = 6 implementations
```

### The "USB-C for AI Agents" Analogy

MCP is often described as **"USB-C for AI agents"** — and the analogy is remarkably precise:

| Aspect | USB-C | MCP |
|---|---|---|
| **Before** | Every device had a unique cable (Mini USB, Micro USB, Lightning, barrel connectors) | Every AI tool needed unique plugins for each service |
| **After** | One universal connector works with every device | One universal protocol works with every AI tool and service |
| **Discovery** | USB-C negotiates power, data speed, and display capabilities automatically | MCP servers advertise their tools, resources, and prompts automatically |
| **Backwards compatibility** | USB-C adapters work with older connectors | MCP can wrap existing REST APIs and CLIs |
| **Industry adoption** | USB-C became mandatory across the EU | MCP is being adopted by GitHub, Anthropic, Google, and the broader AI ecosystem |

Just as USB-C eliminated the "cable drawer" problem for hardware, MCP eliminates the "integration maze" problem for AI tools. You write one MCP server for your service, and **every MCP-compatible AI tool can use it immediately**.

### Industry Adoption

MCP has seen rapid, broad adoption since its release:

| Adopter | Integration |
|---|---|
| **GitHub Copilot** | Native MCP support in VS Code, CLI, and Copilot Chat |
| **Anthropic Claude** | MCP built into Claude Desktop and Claude Code |
| **Cursor** | MCP support for extending the editor's AI capabilities |
| **Google** | MCP support in Gemini and ADK (Agent Development Kit) |
| **OpenAI** | MCP support in the Agents SDK, Codex, and ChatGPT Desktop |
| **Microsoft** | MCP support in Copilot Studio, Fabric Data Agents |
| **Block (Square)** | Early MCP adopter for internal tooling |
| **Community** | Thousands of open-source MCP servers on GitHub |

> [!NOTE]
> MCP is an **open specification** maintained at [modelcontextprotocol.io](https://modelcontextprotocol.io/). Anyone can implement an MCP server or client without licensing fees or restrictions.

---

## 2. MCP Architecture

Understanding MCP's architecture is essential for working with it effectively. This section breaks down every component, from the high-level concepts to the wire protocol.

### 2.1 Core Components

MCP follows a **client-server architecture** with three primary components:

```
┌───────────────────────────────────────────────────────────────────────┐
│                        MCP Architecture                              │
│                                                                      │
│  ┌─────────────────┐     JSON-RPC 2.0      ┌──────────────────┐     │
│  │   MCP Client    │ ◄──────────────────► │   MCP Server     │     │
│  │ (GitHub Copilot)│     (over stdio       │ (Fabric Server)  │     │
│  │                 │      or HTTP/SSE)     │                  │     │
│  │  - Discovers    │                       │  - Fabric APIs   │     │
│  │    available    │   Tools:              │  - Azure AD Auth │     │
│  │    tools        │   - query_sql         │  - OneLake       │     │
│  │  - Calls tools  │   - create_table      │    Access        │     │
│  │  - Displays     │   - list_schemas      │  - Workspace     │     │
│  │    results      │   - run_spark_job     │    Management    │     │
│  │                 │                       │                  │     │
│  │                 │   Resources:          │                  │     │
│  │                 │   - workspace info    │                  │     │
│  │                 │   - table schemas     │                  │     │
│  │                 │   - pipeline status   │                  │     │
│  │                 │                       │                  │     │
│  │                 │   Prompts:            │                  │     │
│  │                 │   - analyze_dataset   │                  │     │
│  │                 │   - optimize_query    │                  │     │
│  └─────────────────┘                       └──────────────────┘     │
│                                                                      │
│  Transport Layer: stdio (local) │ HTTP + SSE (remote/streamable)    │
└───────────────────────────────────────────────────────────────────────┘
```

#### MCP Server

The **MCP Server** is a program or service that exposes capabilities to AI tools. It:

1. **Advertises** what it can do (tools, resources, prompts) when a client connects
2. **Executes** tool calls when the AI decides to use them
3. **Returns** structured results back to the client

In the Fabric context, the MCP server wraps Fabric REST APIs, SQL endpoints, and workspace operations into tools that AI assistants can call.

#### MCP Client

The **MCP Client** is the AI application (or its host) that connects to MCP servers. It:

1. **Discovers** available servers from configuration files
2. **Connects** to servers and retrieves their capability lists
3. **Presents** available tools to the AI model during conversations
4. **Invokes** tools on behalf of the AI model when it decides to use them

Examples of MCP clients: VS Code (for GitHub Copilot), Claude Desktop, Cursor, GitHub Copilot CLI.

#### Transport Layer

MCP supports two primary transport mechanisms:

| Transport | Use Case | How It Works |
|---|---|---|
| **stdio** | Local servers (most common) | Client spawns server as a child process; communication over stdin/stdout |
| **HTTP + SSE** | Remote/cloud servers | Client connects to a URL; server sends events via Server-Sent Events |

> [!TIP]
> For local development and most Fabric scenarios, **stdio** transport is the standard choice. The client launches the MCP server process and communicates directly through standard I/O streams. HTTP/SSE is used when the server runs remotely (e.g., a cloud-hosted MCP service).

### 2.2 Key Concepts

MCP servers expose three types of capabilities:

#### Tools

**Tools** are functions that the AI can call to perform actions. They are the most commonly used MCP capability.

```json
{
  "name": "query_fabric_warehouse",
  "description": "Execute a SQL query against a Fabric warehouse and return results",
  "inputSchema": {
    "type": "object",
    "properties": {
      "workspace_id": {
        "type": "string",
        "description": "The Fabric workspace ID"
      },
      "warehouse_name": {
        "type": "string",
        "description": "Name of the warehouse to query"
      },
      "sql_query": {
        "type": "string",
        "description": "The SQL query to execute"
      }
    },
    "required": ["workspace_id", "warehouse_name", "sql_query"]
  }
}
```

When the AI model determines it needs to query Fabric, it generates a tool call with the appropriate parameters, and the MCP server executes the query and returns results.

**Example tools a Fabric MCP server might expose:**

| Tool Name | Description |
|---|---|
| `query_sql` | Execute a SQL query against a Fabric warehouse or SQL analytics endpoint |
| `list_workspaces` | List all accessible Fabric workspaces |
| `list_tables` | List tables in a specific lakehouse or warehouse |
| `get_table_schema` | Get column names, types, and metadata for a table |
| `create_table` | Create a new table in a lakehouse |
| `run_notebook` | Trigger execution of a Fabric notebook |
| `get_pipeline_status` | Check the status of a Data Factory pipeline run |
| `search_knowledge_base` | Query an Azure AI Search index (Foundry IQ) |

#### Resources

**Resources** are data that the AI can read — think of them as contextual information the model can reference. Unlike tools, resources are **read-only** and do not perform actions.

```json
{
  "uri": "fabric://workspace/sales-analytics/tables",
  "name": "Sales Analytics Tables",
  "description": "List of all tables in the Sales Analytics workspace",
  "mimeType": "application/json"
}
```

**Example resources:**
- Workspace metadata (name, ID, capacity)
- Table schemas and sample data
- Pipeline definitions
- Semantic model descriptions

#### Prompts

**Prompts** are pre-built templates for common interactions. They guide the AI to ask the right questions and structure its responses appropriately.

```json
{
  "name": "analyze_dataset",
  "description": "Analyze a Fabric dataset and provide insights",
  "arguments": [
    {
      "name": "table_name",
      "description": "The table to analyze",
      "required": true
    }
  ]
}
```

### 2.3 The MCP Communication Flow

Here is how a typical MCP interaction flows from start to finish:

```
 User                  MCP Client              MCP Server
  │                   (VS Code /               (Fabric)
  │                    Copilot)
  │                      │                        │
  │  "Show me sales      │                        │
  │   from last month"   │                        │
  │─────────────────────►│                        │
  │                      │                        │
  │                      │  1. Initialize         │
  │                      │───────────────────────►│
  │                      │                        │
  │                      │  2. List tools         │
  │                      │◄───────────────────────│
  │                      │  [query_sql,           │
  │                      │   list_tables, ...]    │
  │                      │                        │
  │                      │  3. AI decides to      │
  │                      │     call query_sql     │
  │                      │                        │
  │                      │  4. Tool call:         │
  │                      │  query_sql(            │
  │                      │   "SELECT * FROM       │
  │                      │    sales WHERE         │
  │                      │    date >= ...")        │
  │                      │───────────────────────►│
  │                      │                        │
  │                      │                        │  5. Execute
  │                      │                        │     against
  │                      │                        │     Fabric API
  │                      │                        │
  │                      │  6. Results            │
  │                      │◄───────────────────────│
  │                      │  [{row1}, {row2}, ...] │
  │                      │                        │
  │  7. "Here are your   │                        │
  │   sales from last    │                        │
  │   month: ..."        │                        │
  │◄─────────────────────│                        │
  │                      │                        │
```

### 2.4 Protocol Details: JSON-RPC 2.0

Under the hood, MCP uses **JSON-RPC 2.0** for all communication. Every message is a JSON object with a standard structure:

**Request (client → server):**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "query_sql",
    "arguments": {
      "workspace_id": "abc-123",
      "warehouse_name": "SalesWarehouse",
      "sql_query": "SELECT TOP 10 * FROM sales ORDER BY date DESC"
    }
  }
}
```

**Response (server → client):**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "| date | product | revenue |\n|---|---|---|\n| 2025-04-15 | Widget A | $12,500 |..."
      }
    ]
  }
}
```

**Capability discovery (tools/list):**
```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/list"
}
```

> [!NOTE]
> You rarely need to interact with JSON-RPC directly. MCP clients (VS Code, Claude, etc.) handle all protocol details automatically. Understanding the protocol is helpful for debugging and building custom servers.

---

## 3. MCP in the Fabric Ecosystem

MCP connects to Fabric in three primary ways. Each serves a different purpose and target audience.

```
┌───────────────────────────────────────────────────────────────────────┐
│                  MCP in the Fabric Ecosystem                         │
│                                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐ │
│  │  1. Fabric MCP Server (skills-for-fabric)                      │ │
│  │     → Direct access to Fabric APIs from AI tools               │ │
│  │     → SQL queries, workspace operations, Spark jobs            │ │
│  └─────────────────────────────────────────────────────────────────┘ │
│                                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐ │
│  │  2. IQ Series MCP (Foundry IQ Knowledge Base)                  │ │
│  │     → Connect Copilot Chat to Azure AI Search                  │ │
│  │     → Query deployed knowledge bases through Copilot           │ │
│  └─────────────────────────────────────────────────────────────────┘ │
│                                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐ │
│  │  3. Copilot Studio MCP                                         │ │
│  │     → Agent-to-agent orchestration                             │ │
│  │     → Fabric Data Agents as MCP-accessible tools               │ │
│  └─────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────────────────────┘
```

### 3.1 Fabric MCP Server (skills-for-fabric)

The **skills-for-fabric** repository (`microsoft/skills-for-fabric`) includes MCP registration scripts that register Fabric as an MCP server, enabling AI tools to directly access Fabric APIs.

#### What It Is

The Fabric MCP Server is a bridge between AI assistants and the Microsoft Fabric platform. When registered, it allows tools like GitHub Copilot, Claude, and Cursor to:

- Execute SQL queries against Fabric warehouses and SQL analytics endpoints
- List and inspect workspaces, lakehouses, and warehouses
- Retrieve table schemas and metadata
- Trigger notebook and pipeline executions
- Access OneLake data

#### What It Exposes

| Capability | Description |
|---|---|
| **Workspace operations** | List workspaces, get workspace details, manage workspace items |
| **SQL queries** | Run T-SQL queries against warehouses and SQL analytics endpoints |
| **Table management** | List tables, get schemas, preview data |
| **Spark jobs** | Submit and monitor Spark job executions |
| **Pipeline operations** | Trigger pipelines, check run status |
| **Lakehouse access** | Browse and manage lakehouse files and tables |

#### Registration Process

The skills-for-fabric repo provides registration scripts that configure your local environment to recognize Fabric as an MCP server:

```bash
# Step 1: Clone the skills-for-fabric repository
git clone https://github.com/microsoft/skills-for-fabric.git
cd skills-for-fabric

# Step 2: Run the registration script

# Linux / macOS
./mcp-setup/register-fabric-mcp.sh

# Windows (PowerShell)
.\mcp-setup\register-fabric-mcp.ps1
```

#### What Happens When You Register

The registration script performs these actions:

1. **Checks prerequisites** — Verifies Node.js, npm, and Azure CLI are installed
2. **Installs dependencies** — Runs `npm install` for the MCP server package
3. **Configures authentication** — Sets up Azure AD token acquisition
4. **Writes MCP configuration** — Adds the Fabric server entry to your MCP config file
5. **Verifies connectivity** — Tests the connection to your Fabric workspace

After registration, your MCP configuration file (e.g., `~/.vscode/mcp.json` or the project-level `.vscode/mcp.json`) will include an entry similar to:

```json
{
  "servers": {
    "fabric": {
      "type": "stdio",
      "command": "node",
      "args": [
        "/path/to/skills-for-fabric/mcp-server/dist/index.js"
      ],
      "env": {
        "FABRIC_WORKSPACE_ID": "<your-workspace-id>",
        "FABRIC_TENANT_ID": "<your-tenant-id>"
      }
    }
  }
}
```

#### How AI Tools Discover Fabric Capabilities

Once the server is registered:

1. When you open VS Code (or another MCP client), it reads the MCP configuration
2. It spawns the Fabric MCP server process
3. The client sends a `tools/list` request
4. The server responds with all available Fabric tools
5. These tools appear in the AI assistant's context — for Copilot, they show as available tools in Agent Mode
6. When you ask a Fabric-related question, the AI can call these tools automatically

#### Fabric MCP Servers: Core vs Pro-Dev

Microsoft provides **two distinct MCP servers** for Fabric, each optimized for different workflows:

| Aspect | Core MCP Server | Pro-Dev MCP Server |
|---|---|---|
| **Hosting** | Cloud-hosted by Microsoft | Local development server |
| **Endpoint** | `https://api.fabric.microsoft.com/v1/mcp/core` | Local process (configured per project) |
| **Primary Use** | Workspace and item management, permission operations | Local development, file system operations, OneLake access |
| **Target User** | Workspace admins, solution architects | Developers, data engineers |
| **Operations** | List/create/manage workspaces, items, permissions | Local file operations, OneLake read/write, dev workflows |
| **Setup** | Add URL to MCP client configuration | Install and run local server process |
| **Status** | Preview | Preview |

**Core MCP Server — Cloud Operations:**
- Cloud-hosted at `https://api.fabric.microsoft.com/v1/mcp/core`
- Operations: workspace listing, item creation, permission management, capacity operations
- Recommended MCP client: VS Code with GitHub Copilot (as per Microsoft quick start)
- Use when: you need to manage Fabric resources from your AI assistant
- Example: "List all workspaces I have access to", "Create a new Lakehouse called SalesData in my dev workspace"

**Configuration example (VS Code `.vscode/mcp.json`):**

```json
{
  "servers": {
    "fabric-core": {
      "type": "http",
      "url": "https://api.fabric.microsoft.com/v1/mcp/core",
      "headers": {
        "Authorization": "Bearer ${env:FABRIC_TOKEN}"
      }
    }
  }
}
```

**Pro-Dev MCP Server — Local Development:**
- Runs as a local process on the developer's machine
- Operations: local file system access, OneLake file operations, development workflow automation
- Use when: building solutions locally, working with Fabric item definitions, generating code/notebooks
- Example: "Read the notebook definition from my local repo", "Upload this CSV to my OneLake lakehouse"

**When to Use Which:**

| Scenario | Recommended Server |
|---|---|
| Managing Fabric workspaces and items | **Core** |
| Creating/modifying Fabric item definitions locally | **Pro-Dev** |
| Setting permissions and access control | **Core** |
| Working with local files and OneLake | **Pro-Dev** |
| Workshop: "list my workspaces, create a Lakehouse" | **Core** |
| Workshop: "generate a notebook, upload sample data" | **Pro-Dev** |
| Building demos with Copilot Agent Mode | **Both** (Core for Fabric ops, Pro-Dev for local files) |

> [!NOTE]
> Both Fabric MCP Servers are currently in **preview**. Configuration formats, available operations, and feature sets may change before general availability. Always refer to the [official documentation](https://learn.microsoft.com/en-us/fabric/) for the latest setup instructions.

> [!TIP]
> For comprehensive Fabric development workflows, **use both servers simultaneously**. Core handles cloud-side workspace management while Pro-Dev handles local development tasks. GitHub Copilot can route requests to the appropriate server automatically based on the operation type.

### 3.1.2 Remote Power BI MCP Server

The **remote Power BI MCP Server** provides direct access to **Power BI semantic models** from any MCP-compatible client. Unlike Core and Pro-Dev which focus on workspace management and development, the Power BI MCP server is optimized for **analytical queries and DAX execution** against semantic models.

| Attribute | Detail |
|-----------|--------|
| **Endpoint** | `https://api.fabric.microsoft.com/v1/mcp/powerbi` |
| **Hosting** | Cloud-hosted by Microsoft (remote MCP) |
| **Primary Use** | Query semantic models, execute DAX, explore measures and dimensions |
| **Authentication** | Entra ID; tenant admin must enable remote MCP; user needs **Build** permissions on the semantic model |
| **Status** | Preview |

**Configuration example:**
```json
{
  "servers": {
    "powerbi-remote": {
      "type": "http",
      "url": "https://api.fabric.microsoft.com/v1/mcp/powerbi"
    }
  }
}
```

**Example prompts:**
- *"Show me total revenue by region for Q4 2025"*
- *"What are the top 10 customers by lifetime value?"*
- *"Execute this DAX: EVALUATE SUMMARIZECOLUMNS(...)"*

> [!IMPORTANT]
> The remote Power BI MCP server requires **tenant admin enablement** and the user must have **Build permissions** on the target semantic model. This is different from the Data Agent MCP, which uses Read-based access.

### 3.1.3 GraphQL Local MCP Server

The **GraphQL local MCP Server** enables GitHub Copilot to query Fabric data through the **Fabric API for GraphQL** using natural language. This is the most API-first approach to conversational queries against Fabric data.

| Attribute | Detail |
|-----------|--------|
| **Hosting** | Local Node.js process on the developer's machine |
| **Primary Use** | Natural language → GraphQL queries against Fabric Warehouse, SQL Database, or Lakehouse |
| **Authentication** | Service principal; workspace admin must **enable introspection** on the GraphQL API |
| **Tutorial** | Official Microsoft Learn tutorial available |
| **Status** | Preview |

**How it works:**
1. Workspace admin creates a **Fabric API for GraphQL** item and enables introspection
2. Developer sets up a **service principal** with access to the GraphQL endpoint
3. Developer runs a local Node.js MCP server that wraps the GraphQL API
4. GitHub Copilot connects to the local MCP server and translates natural language to GraphQL

**Configuration example:**
```json
{
  "servers": {
    "fabric-graphql": {
      "type": "http",
      "url": "http://localhost:3000/mcp"
    }
  }
}
```

**Example:** Ask Copilot *"Show me all sales from last quarter"* — it introspects the GraphQL schema, generates the appropriate query, and returns structured results.

> [!NOTE]
> GraphQL introspection is **disabled by default**. A workspace admin must explicitly enable it for each GraphQL API item. The local MCP server requires Node.js 18+ and a configured service principal.

### 3.1.4 Additional Fabric MCP Surfaces

Beyond the four primary MCP servers, Microsoft also provides:

| MCP Surface | Description | Status |
|------------|-------------|--------|
| **Data Agent MCP** | Exposes a Fabric Data Agent as an MCP tool for business-grounded Q&A (see Module 04) | Preview |
| **Data Factory MCP** | Natural language to create, test, and deploy Dataflow Gen2 | Preview |
| **OneLake MCP tools** | 19 commands for workspace discovery, file operations, and table operations | Preview |
| **Activator remote MCP** | Trigger alerts and monitoring rules from AI assistants | Preview |

### 3.1.5 Complete Multi-Server Configuration

In practice, you use **multiple MCP servers simultaneously**. GitHub Copilot routes requests to the appropriate server based on context. Here is a complete configuration combining all primary surfaces:

```json
{
  "servers": {
    "fabric-core": {
      "type": "http",
      "url": "https://api.fabric.microsoft.com/v1/mcp/core"
    },
    "powerbi-remote": {
      "type": "http",
      "url": "https://api.fabric.microsoft.com/v1/mcp/powerbi"
    },
    "fabric-graphql": {
      "type": "http",
      "url": "http://localhost:3000/mcp"
    },
    "sales-data-agent": {
      "type": "http",
      "url": "<copy-from-data-agent-settings-mcp-tab>"
    }
  }
}
```

> [!NOTE]
> The Data Agent MCP URL is **not a fixed public endpoint**. You must copy it from the Data Agent's settings page (MCP tab) in the Fabric Portal. Each Data Agent has its own unique MCP URL.

### 3.1.6 Authentication and Permissions by Surface

Each MCP server has **different authentication and authorization requirements**. This is critical for workshop setup and enterprise deployment:

| MCP Surface | Auth Method | Key Requirements | Permission Model |
|------------|------------|-----------------|-----------------|
| **Core MCP** | Entra ID + OAuth 2.0 | RBAC roles, audit logs enabled | User's Fabric workspace roles |
| **Pro-Dev MCP** | Local process (npm) | Fabric VS Code extension signed in | User's Fabric permissions |
| **Remote Power BI MCP** | Entra ID | Tenant admin enables remote MCP | **Build** permissions on semantic model |
| **GraphQL Local MCP** | Service principal | Workspace admin enables introspection | Service principal access to GraphQL API |
| **Data Agent MCP** | Entra ID (user auth only) | Data Agent published and MCP enabled | User identity — **service principal NOT supported** |
| **Foundry Fabric Tool** | Entra ID | **Same tenant** required | User auth — service principal not supported |
| **Copilot Studio** | Entra ID | **Same tenant**; user auth or agent author auth | Connected agent authentication mode |

> [!WARNING]
> **Service principals are NOT supported for Data Agent MCP connections.** All Data Agent MCP queries run under the calling user's identity. This means Row-Level Security (RLS) and Column-Level Security (CLS) are enforced per user, but it also means service-to-service automation scenarios require different approaches (e.g., Foundry Agent Service or direct API calls).

### 3.2 IQ Series MCP (Foundry IQ Knowledge Base)

The **microsoft/iq-series** repository uses MCP to connect GitHub Copilot Chat to deployed Azure AI Search knowledge bases (Foundry IQ). This enables developers to query organizational knowledge directly from their IDE.

#### What It Is

The IQ Series MCP configuration creates a bridge between Copilot Chat and Azure AI Search indexes that have been populated with Fabric-related data — documentation, best practices, organizational knowledge, and dataset metadata. This is the **Foundry IQ** integration.

#### Configuration Format

The IQ Series uses a `.vscode/mcp.json` file to define the MCP server connection:

```json
{
  "servers": {
    "foundry-iq": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y",
        "@anthropic/mcp-server-azure-search"
      ],
      "env": {
        "AZURE_SEARCH_ENDPOINT": "https://<your-search-service>.search.windows.net",
        "AZURE_SEARCH_INDEX": "<your-index-name>",
        "AZURE_SEARCH_API_KEY": "<your-search-api-key>"
      }
    }
  }
}
```

#### How It Works

```
 Developer              VS Code / Copilot         Azure AI Search
     │                       │                         │
     │ "What's the best      │                         │
     │  practice for         │                         │
     │  partitioning in      │                         │
     │  Fabric?"             │                         │
     │──────────────────────►│                         │
     │                       │                         │
     │                       │  MCP tool call:         │
     │                       │  search_knowledge_base( │
     │                       │    "Fabric partitioning │
     │                       │     best practices")    │
     │                       │────────────────────────►│
     │                       │                         │
     │                       │  Search results with    │
     │                       │  relevant documents     │
     │                       │◄────────────────────────│
     │                       │                         │
     │ "Based on your org's  │                         │
     │  knowledge base:      │                         │
     │  1. Use date-based    │                         │
     │     partitioning..."  │                         │
     │◄──────────────────────│                         │
```

#### Enabling the Tool in Copilot Chat

1. Ensure `.vscode/mcp.json` exists in your project root (or is configured globally)
2. Open VS Code and navigate to the Copilot Chat panel
3. The MCP tools appear automatically in Agent Mode
4. You may need to click the **tools icon** (🔧) in Copilot Chat to verify the Foundry IQ tools are listed and enabled
5. Ask questions — Copilot will automatically use the knowledge base when relevant

### 3.3 Copilot Studio MCP

**Copilot Studio** supports MCP for **agent-to-agent orchestration**, allowing Fabric Data Agents (Module 04) to be exposed as MCP-accessible tools within broader multi-agent workflows.

#### What It Enables

| Capability | Description |
|---|---|
| **Agent-to-agent calls** | One AI agent can invoke another agent's capabilities through MCP |
| **Fabric Data Agent exposure** | Data Agents built in Fabric can be called from Copilot Studio agents |
| **Multi-agent workflows** | Complex scenarios where specialized agents collaborate on tasks |
| **Unified orchestration** | Single orchestrator agent delegates to specialized Fabric agents |

#### Multi-Agent Workflow Example

```
┌──────────────────┐
│  Orchestrator    │
│  Agent           │
│  (Copilot        │
│   Studio)        │
└───────┬──────────┘
        │
        │  MCP tool calls
        │
   ┌────┴────────────────────────────────┐
   │              │                      │
   ▼              ▼                      ▼
┌──────────┐  ┌──────────┐  ┌──────────────────┐
│ Sales    │  │ Inventory│  │ Customer         │
│ Data     │  │ Data     │  │ Insights         │
│ Agent    │  │ Agent    │  │ Agent            │
│ (Fabric) │  │ (Fabric) │  │ (Fabric)         │
└──────────┘  └──────────┘  └──────────────────┘
```

In this pattern:
1. A user asks the orchestrator: *"What's our top product by revenue, and is it in stock?"*
2. The orchestrator calls the **Sales Data Agent** via MCP to find the top product
3. It then calls the **Inventory Data Agent** via MCP to check stock levels
4. Finally, it calls the **Customer Insights Agent** to add context
5. The orchestrator combines all results into a single, coherent answer

> [!IMPORTANT]
> Copilot Studio MCP support is actively evolving. Check the [Copilot Studio documentation](https://learn.microsoft.com/en-us/microsoft-copilot-studio/) for the latest capabilities and configuration options.

### 3.4 Foundry Agents as MCP Servers

While you typically use MCP servers to **connect AI assistants to external tools**, Azure AI Foundry enables the reverse — **wrapping your Foundry agents as MCP servers** so they can be consumed by any MCP-compatible client.

#### What This Means

| Direction | Description | Example |
|-----------|-------------|---------|
| **Agent → MCP (consuming)** | Your agent calls external tools via MCP | Foundry agent calls Fabric MCP to query data |
| **Agent ← MCP (exposing)** | Your agent IS the MCP server, called by others | GitHub Copilot calls your Foundry agent as an MCP tool |

#### How It Works

A Foundry agent's runtime is wrapped in an MCP endpoint, supporting:
- **JSON-RPC communication** — standard MCP protocol
- **Tool discovery** — agent capabilities advertised as MCP tools
- **Azure API Management** — enterprise-grade routing, throttling, and monitoring
- **Authentication** — Entra ID integration for secure access

```
GitHub Copilot / Claude / Cursor / Custom App
  ↓ (MCP Protocol — JSON-RPC)
Azure API Management (optional — routing, throttling, monitoring)
  ↓
Foundry Agent (wrapped as MCP Server)
  ↓ (internal tool calls)
Fabric Data Agent / Azure AI Search / Logic Apps / Custom Tools
```

#### Use Case: Cross-Tool Agent Access

By exposing your Foundry agent as an MCP server, developers using **any** MCP-compatible tool can access your enterprise agent:
- **GitHub Copilot** users can query your agent from VS Code
- **Claude Desktop** users can access the same agent
- **Custom applications** can integrate via the MCP protocol
- **Other Foundry agents** can call your agent via A2A or MCP

> [!NOTE]
> Foundry agent MCP exposure is available in **select Azure regions** (e.g., West US, Switzerland North) as of mid-2025. Region availability is expanding. Check the [official documentation](https://learn.microsoft.com/en-us/azure/ai-studio/) for current region support.

#### Foundry IQ vs Foundry Agent: MCP Clarification

| MCP Role | What It Is | What It Does |
|----------|-----------|-------------|
| **Foundry IQ MCP** (consuming) | IQ Series knowledge base connected via MCP | Provides knowledge retrieval to GitHub Copilot (search documents, query knowledge bases) |
| **Foundry Agent MCP** (exposing) | Full Foundry agent wrapped as MCP endpoint | Provides complete agent capabilities (reasoning, tool use, multi-step workflows) to any MCP client |

### 3.5 Fabric MCP Server Ecosystem

Microsoft Fabric does not expose a single monolithic MCP server. Instead, it provides a **family of specialized MCP servers**, each targeting a specific Fabric workload. This is a critical architectural detail — the Fabric MCP ecosystem is purpose-built so that each server is tightly scoped to a particular data service, keeping tool surfaces small, discoverable, and secure.

```
┌─────────────────────────────────────────────────────────────────┐
│                    AI Assistant (MCP Client)                     │
│          GitHub Copilot / Claude / Cursor / Codex               │
└──────┬──────────┬──────────┬──────────┬──────────┬──────────────┘
       │          │          │          │          │
       ▼          ▼          ▼          ▼          ▼
 ┌──────────┐ ┌────────┐ ┌─────────┐ ┌──────────┐ ┌───────────┐
 │ OneLake  │ │Eventhse│ │Activator│ │Data Fctry│ │ Foundry   │
 │ MCP      │ │MCP     │ │MCP      │ │MCP       │ │ IQ MCP    │
 │ (remote) │ │(remote)│ │(remote) │ │(remote)  │ │ (local)   │
 └────┬─────┘ └───┬────┘ └────┬────┘ └────┬─────┘ └─────┬─────┘
      │           │           │           │              │
      ▼           ▼           ▼           ▼              ▼
 ┌──────────┐ ┌────────┐ ┌─────────┐ ┌──────────┐ ┌───────────┐
 │ OneLake  │ │Eventhse│ │Activator│ │Data      │ │ Azure AI  │
 │ Storage  │ │KQL DB  │ │Service  │ │Factory   │ │ Search    │
 └──────────┘ └────────┘ └─────────┘ └──────────┘ └───────────┘
```

#### 3.4.1 OneLake MCP Server

- **Purpose**: Explore and interact with OneLake storage — files, folders, schemas, Lakehouse tables, and mirrored databases
- **Capabilities**:
  - Browse OneLake file hierarchy
  - List tables and their schemas
  - Read sample data
  - Generate documentation from data structure
  - Audit data assets
- **Use cases**: Data discovery, documentation generation, schema exploration, data auditing
- **Example interaction**: *"List all CSV files in my Lakehouse"* → MCP returns file listing with paths, sizes, and last-modified timestamps
- **Connection type**: Remote MCP server (connects to OneLake APIs over HTTP/SSE)

#### 3.4.2 Eventhouse MCP Server

- **Purpose**: Real-time analytics via KQL on Eventhouse data
- **Capabilities**:
  - Schema discovery (tables, columns, data types)
  - KQL query generation and execution
  - Sample data retrieval
  - Time-series analysis assistance
- **Use cases**: IoT monitoring, log analysis, clickstream analytics, operational dashboards
- **Example interaction**: *"Show me all error events from the last 24 hours grouped by service"* → MCP generates and runs a KQL query, returns aggregated results
- **Connection type**: Remote MCP server

#### 3.4.3 Activator MCP Server

- **Purpose**: Monitoring rule creation and alert management
- **Capabilities**:
  - Create monitoring rules from natural language
  - Define alert thresholds and conditions
  - Configure notification channels (Teams, Email)
  - Manage existing rules
- **Use cases**: Business threshold monitoring, SLA alerting, anomaly detection
- **Example interaction**: *"Create an alert when daily revenue drops below $10,000 and notify the sales-team Teams channel"*
- **Connection type**: Remote MCP server

> [!NOTE]
> The Activator MCP server is a **preview feature** — use with caution in production environments.

#### 3.4.4 Data Factory MCP Server

- **Purpose**: Pipeline and dataflow operations
- **Capabilities**:
  - Pipeline creation and management
  - Dataflow Gen2 operations
  - Expression generation for transformations
  - Pipeline monitoring and troubleshooting
- **Use cases**: ETL/ELT automation, data pipeline management
- **Example interaction**: *"Create a pipeline that copies data from Azure SQL to my Lakehouse daily at 2 AM"*
- **Connection type**: Remote MCP server

> [!NOTE]
> The Data Factory MCP server is a **preview feature** — capabilities and API surface may change.

### 3.6 Local vs Remote MCP Servers

Understanding the distinction between **local** and **remote** MCP servers is essential for configuring your environment, reasoning about latency, and choosing the right authentication strategy.

| Aspect | Local MCP Server | Remote MCP Server |
|---|---|---|
| **Where it runs** | On your machine (stdio transport) | Cloud-hosted (HTTP/SSE transport) |
| **Connection** | stdio — launched as a child process by the MCP client | HTTP — connects over the network to a cloud endpoint |
| **Examples** | IQ Series knowledge base MCP (Foundry IQ) | OneLake MCP, Eventhouse MCP, Activator MCP, Data Factory MCP |
| **Auth** | Local credentials (environment variables, local config) | Azure AD / OAuth tokens |
| **Latency** | Very low (in-process communication) | Network-dependent (cloud round-trip) |
| **Use case** | Local dev, personal tools, offline access | Enterprise data access, shared services, production workloads |

Key points:

- Most Fabric MCP servers are **remote** — they connect to Fabric's cloud APIs over HTTP/SSE transport
- The IQ Series MCP (Foundry IQ) is **local** — it runs as a local process on your machine and connects to Azure AI Search
- The `skills-for-fabric` MCP registration sets up the connection configuration for remote servers, including endpoint URLs and authentication parameters
- You can run **both** local and remote MCP servers simultaneously — your AI assistant discovers and uses all configured servers together

---

## 4. Setting Up MCP for Fabric

This section provides a complete, step-by-step guide to getting MCP working with Microsoft Fabric on your local machine.

### 4.1 Prerequisites

Before setting up MCP for Fabric, ensure you have the following installed and configured:

| Prerequisite | Minimum Version | How to Check | Install Guide |
|---|---|---|---|
| **Git** | 2.30+ | `git --version` | [git-scm.com](https://git-scm.com/) |
| **Node.js** | 18.0+ (LTS recommended) | `node --version` | [nodejs.org](https://nodejs.org/) |
| **npm** | 9.0+ | `npm --version` | Included with Node.js |
| **Azure CLI** | 2.50+ | `az --version` | [Install Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) |
| **VS Code** | Latest stable | `code --version` | [code.visualstudio.com](https://code.visualstudio.com/) |
| **GitHub Copilot extension** | Latest | Check VS Code extensions | VS Code Marketplace |

**Azure requirements:**

- An Azure account with an active subscription
- A Microsoft Fabric workspace (F64+ capacity for Copilot features)
- Appropriate permissions to access the Fabric workspace via API
- Azure AD authentication configured (`az login` completed)

```bash
# Verify all prerequisites
echo "=== Checking prerequisites ==="
echo "Git:     $(git --version 2>/dev/null || echo 'NOT FOUND')"
echo "Node.js: $(node --version 2>/dev/null || echo 'NOT FOUND')"
echo "npm:     $(npm --version 2>/dev/null || echo 'NOT FOUND')"
echo "Az CLI:  $(az --version 2>/dev/null | head -1 || echo 'NOT FOUND')"
echo "VS Code: $(code --version 2>/dev/null | head -1 || echo 'NOT FOUND')"
```

### 4.2 Registration Walkthrough

#### Step 1: Authenticate with Azure

```bash
# Log in to Azure (opens a browser window)
az login

# Verify your identity
az account show --query '{name:name, id:id, tenantId:tenantId}' -o table

# Expected output:
# Name              Id                                    TenantId
# ----------------  ------------------------------------  ------------------------------------
# My Subscription   xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx  yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy
```

#### Step 2: Clone the skills-for-fabric Repository

```bash
# Clone the repository
git clone https://github.com/microsoft/skills-for-fabric.git

# Navigate to the repository
cd skills-for-fabric

# Verify the MCP setup scripts exist
ls -la mcp-setup/

# Expected output:
# register-fabric-mcp.sh
# register-fabric-mcp.ps1
# ... (other files)
```

#### Step 3: Run the Registration Script

```bash
# Make the script executable (Linux/macOS)
chmod +x ./mcp-setup/register-fabric-mcp.sh

# Run the registration
./mcp-setup/register-fabric-mcp.sh

# The script will:
# 1. Check that Node.js and npm are installed
# 2. Install MCP server dependencies (npm install)
# 3. Prompt for your Fabric workspace ID (or detect from environment)
# 4. Configure Azure AD authentication
# 5. Write the MCP server configuration
# 6. Verify the connection
```

On Windows:
```powershell
# Run the PowerShell registration script
.\mcp-setup\register-fabric-mcp.ps1
```

#### Step 4: Verify the Configuration

```bash
# Check that the MCP configuration was created
# Location varies by tool:

# VS Code (project-level):
cat .vscode/mcp.json

# VS Code (user-level):
cat ~/.vscode/mcp.json

# GitHub Copilot CLI:
cat ~/.config/github-copilot/mcp.json

# Claude Desktop:
# macOS: cat ~/Library/Application\ Support/Claude/claude_desktop_config.json
# Windows: cat %APPDATA%\Claude\claude_desktop_config.json
# Linux: cat ~/.config/Claude/claude_desktop_config.json
```

### 4.3 Configuration File Explained

MCP configuration files follow a standard JSON format. Here is a detailed breakdown:

```jsonc
{
  // "servers" is the top-level key containing all MCP server definitions
  "servers": {

    // Each key is a unique identifier for the server
    "fabric": {
      // Transport type: "stdio" (local) or "sse" (remote)
      "type": "stdio",

      // The command to launch the MCP server process
      "command": "node",

      // Arguments passed to the command
      "args": [
        "/path/to/skills-for-fabric/mcp-server/dist/index.js"
      ],

      // Environment variables passed to the server process
      "env": {
        "FABRIC_WORKSPACE_ID": "your-workspace-id",
        "FABRIC_TENANT_ID": "your-azure-tenant-id",
        "FABRIC_CLIENT_ID": "your-app-client-id"
      }
    },

    // You can define multiple servers
    "foundry-iq": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-azure-search"],
      "env": {
        "AZURE_SEARCH_ENDPOINT": "https://my-search.search.windows.net",
        "AZURE_SEARCH_INDEX": "fabric-knowledge",
        "AZURE_SEARCH_API_KEY": "your-api-key"
      }
    },

    // Example: adding a local database MCP server alongside Fabric
    "local-postgres": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres"],
      "env": {
        "POSTGRES_CONNECTION_STRING": "postgresql://user:pass@localhost:5432/mydb"
      }
    }
  }
}
```

> [!WARNING]
> **Never commit API keys or secrets** to version control. Use environment variables, `.env` files (added to `.gitignore`), or a secrets manager for sensitive values. The configuration above shows placeholder values for illustration.

#### Configuration File Locations

| Tool | Configuration File Location |
|---|---|
| **VS Code (project)** | `.vscode/mcp.json` in the project root |
| **VS Code (user)** | `~/.vscode/mcp.json` |
| **GitHub Copilot CLI** | `~/.config/github-copilot/mcp.json` or `.copilot/mcp-config.json` |
| **Claude Desktop (macOS)** | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| **Claude Desktop (Windows)** | `%APPDATA%\Claude\claude_desktop_config.json` |
| **Claude Desktop (Linux)** | `~/.config/Claude/claude_desktop_config.json` |
| **Cursor** | Project-level `.cursor/mcp.json` or global settings |

### 4.4 Verification

After registration, verify that MCP is working correctly:

#### Check 1: Server Process Starts

```bash
# Manually start the MCP server to verify it launches
node /path/to/skills-for-fabric/mcp-server/dist/index.js

# You should see output indicating the server is ready
# (Press Ctrl+C to stop after verifying)
```

#### Check 2: Tool Discovery in VS Code

1. Open VS Code in a project with the MCP configuration
2. Open the **Copilot Chat** panel (`Ctrl+Shift+I` or `Cmd+Shift+I`)
3. Switch to **Agent Mode** (select from the mode dropdown)
4. Click the **tools icon** (🔧) in the chat input area
5. You should see the Fabric MCP tools listed (e.g., `query_sql`, `list_workspaces`)

#### Check 3: Test a Simple Tool Call

In Copilot Chat (Agent Mode), try:

```
List all tables in my Fabric workspace
```

If MCP is configured correctly, Copilot will:
1. Identify the `list_tables` (or similar) MCP tool
2. Ask for your confirmation before calling it
3. Execute the tool and display the results

#### Troubleshooting Common Issues

| Issue | Possible Cause | Solution |
|---|---|---|
| Tools don't appear in Copilot | MCP config not found | Verify `.vscode/mcp.json` exists and has correct syntax |
| Server fails to start | Missing Node.js dependencies | Run `npm install` in the MCP server directory |
| Authentication errors | Azure AD token expired | Run `az login` again |
| Connection timeout | Incorrect workspace ID | Double-check `FABRIC_WORKSPACE_ID` in config |
| "Permission denied" | Insufficient Fabric permissions | Verify your Azure AD account has workspace access |
| Tools listed but calls fail | Wrong API endpoint | Verify tenant ID and workspace ID are correct |

---

## 5. Using MCP with Different AI Tools

One of MCP's greatest strengths is that a single server works with **every compatible client**. Here is how to use the Fabric MCP server with the most popular AI tools.

### 5.1 GitHub Copilot (VS Code)

GitHub Copilot in VS Code is the most common MCP client for Fabric development.

**Setup:**
1. Install the **GitHub Copilot** and **GitHub Copilot Chat** extensions
2. Place your `mcp.json` in `.vscode/mcp.json` (project) or configure globally
3. Open Copilot Chat and switch to **Agent Mode**

**Using MCP tools:**
- Tools are automatically available in Agent Mode
- Copilot will suggest tool usage based on your questions
- You can explicitly request tool use: *"Use the Fabric MCP tools to list my warehouses"*
- Copilot asks for confirmation before each tool call (you can approve individually or enable auto-approval)

**Example interaction:**
```
You: Show me the schema of the 'customers' table in my SalesWarehouse

Copilot: I'll use the Fabric MCP tools to get that information.

[🔧 Calling: get_table_schema(warehouse="SalesWarehouse", table="customers")]

The 'customers' table has the following schema:

| Column          | Type         | Nullable |
|-----------------|--------------|----------|
| customer_id     | INT          | No       |
| first_name      | NVARCHAR(50) | No       |
| last_name       | NVARCHAR(50) | No       |
| email           | NVARCHAR(100)| Yes      |
| created_at      | DATETIME2    | No       |
| lifetime_value  | DECIMAL(10,2)| Yes      |
```

### 5.2 GitHub Copilot CLI

The **GitHub Copilot CLI** (`gh copilot` or the standalone `copilot` command) also supports MCP.

**Setup:**
- Configure MCP in `~/.config/github-copilot/mcp.json` or `.copilot/mcp-config.json`
- The CLI discovers MCP servers on startup

**Example:**
```bash
$ copilot "What tables are in my Fabric workspace?"
# Copilot CLI will use the Fabric MCP tools to answer
```

### 5.3 Claude Code

**Claude Code** (Anthropic's CLI coding assistant) supports MCP natively.

**Setup:**
- Add server configuration to `~/.claude/claude_code_config.json` or project-level `.mcp.json`
- Claude Code discovers and connects to servers automatically

```json
{
  "mcpServers": {
    "fabric": {
      "command": "node",
      "args": ["/path/to/fabric-mcp-server/dist/index.js"],
      "env": {
        "FABRIC_WORKSPACE_ID": "your-workspace-id"
      }
    }
  }
}
```

### 5.4 Cursor

**Cursor** supports MCP through its settings.

**Setup:**
1. Open Cursor Settings → MCP
2. Add the Fabric MCP server configuration
3. Or place a `.cursor/mcp.json` file in your project root

```json
{
  "mcpServers": {
    "fabric": {
      "command": "node",
      "args": ["/path/to/fabric-mcp-server/dist/index.js"],
      "env": {
        "FABRIC_WORKSPACE_ID": "your-workspace-id"
      }
    }
  }
}
```

### 5.5 Codex / Jules

**OpenAI Codex** and **GitHub Jules** also support MCP through their respective configuration mechanisms. As these tools evolve, MCP provides a stable integration point — you configure Fabric once and it works across tools as they add MCP support.

> [!TIP]
> The beauty of MCP is that you maintain **one server implementation** for Fabric and configure it in each tool's config file. When Fabric APIs change, you update the server once, and all tools benefit.

---

## 6. Building Custom MCP Servers for Fabric (Advanced)

While the skills-for-fabric MCP server covers many common scenarios, you may want to build a **custom MCP server** for specialized Fabric workflows.

### 6.1 When to Build a Custom Server

| Scenario | Example |
|---|---|
| **Domain-specific operations** | A server that only exposes your team's specific Fabric pipelines |
| **Custom business logic** | Combining multiple Fabric API calls into a single high-level tool |
| **Data transformation** | Pre-processing query results before returning to the AI |
| **Access control** | Restricting which Fabric operations the AI can perform |
| **Additional data sources** | Combining Fabric data with other internal systems in one server |

### 6.2 Basic Structure of an MCP Server

An MCP server is a program that:
1. Reads JSON-RPC requests from **stdin**
2. Processes them (tool calls, resource reads, etc.)
3. Writes JSON-RPC responses to **stdout**

### 6.3 TypeScript Example Skeleton

Here is a minimal MCP server in TypeScript using the official `@modelcontextprotocol/sdk`:

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";

// Create the MCP server
const server = new McpServer({
  name: "fabric-custom",
  version: "1.0.0",
});

// Define a tool: query_fabric_sql
server.tool(
  "query_fabric_sql",
  "Execute a SQL query against a Fabric warehouse",
  {
    sql: z.string().describe("The SQL query to execute"),
    warehouse: z.string().describe("Name of the Fabric warehouse"),
  },
  async ({ sql, warehouse }) => {
    // In a real implementation, this would call the Fabric REST API
    // using Azure AD authentication
    const result = await executeFabricQuery(warehouse, sql);

    return {
      content: [
        {
          type: "text",
          text: JSON.stringify(result, null, 2),
        },
      ],
    };
  }
);

// Define a tool: list_fabric_tables
server.tool(
  "list_fabric_tables",
  "List all tables in a Fabric lakehouse or warehouse",
  {
    workspace_id: z.string().describe("Fabric workspace ID"),
    item_name: z.string().describe("Lakehouse or warehouse name"),
  },
  async ({ workspace_id, item_name }) => {
    const tables = await listFabricTables(workspace_id, item_name);

    return {
      content: [
        {
          type: "text",
          text: tables.map((t) => `- ${t.schema}.${t.name}`).join("\n"),
        },
      ],
    };
  }
);

// Placeholder: Fabric API integration functions
async function executeFabricQuery(
  warehouse: string,
  sql: string
): Promise<object> {
  // TODO: Implement using Fabric REST API
  // POST https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/...
  return { message: "Query executed", warehouse, sql };
}

async function listFabricTables(
  workspaceId: string,
  itemName: string
): Promise<Array<{ schema: string; name: string }>> {
  // TODO: Implement using Fabric REST API
  return [
    { schema: "dbo", name: "customers" },
    { schema: "dbo", name: "orders" },
  ];
}

// Start the server with stdio transport
async function main() {
  const transport = new StdioServerTransport();
  await server.connect(transport);
  console.error("Fabric Custom MCP Server running on stdio");
}

main().catch(console.error);
```

#### Project Setup

```bash
# Initialize the project
mkdir fabric-custom-mcp && cd fabric-custom-mcp
npm init -y

# Install dependencies
npm install @modelcontextprotocol/sdk zod
npm install -D typescript @types/node

# Create tsconfig.json
npx tsc --init --target ES2022 --module nodenext --outDir dist

# Build
npx tsc

# Test locally
echo '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' | node dist/index.js
```

### 6.4 Testing with MCP Inspector

The **MCP Inspector** is a development tool for testing MCP servers interactively:

```bash
# Install and run MCP Inspector
npx @modelcontextprotocol/inspector node dist/index.js
```

This opens a web UI where you can:
- See all tools, resources, and prompts the server exposes
- Call tools with custom parameters
- View raw JSON-RPC messages
- Debug response formatting

---

## 7. MCP vs REST APIs vs GraphQL

MCP is **not a replacement** for REST or GraphQL — it is a **layer on top** that makes these APIs accessible to AI tools. Here is how they compare:

| Feature | REST API | GraphQL | MCP |
|---|---|---|---|
| **Primary consumer** | Applications, scripts | Applications, scripts | AI assistants |
| **Discovery** | OpenAPI/Swagger docs (manual) | Introspection query | Automatic tool discovery |
| **Schema** | OpenAPI specification | GraphQL schema | JSON Schema for tool inputs |
| **Transport** | HTTP | HTTP | stdio or HTTP/SSE |
| **Authentication** | Bearer tokens, API keys | Bearer tokens, API keys | Delegated to server implementation |
| **Interaction model** | Request-response | Request-response | AI decides when/how to call |
| **Error handling** | HTTP status codes | Errors in response body | JSON-RPC error objects |
| **Batch operations** | Multiple requests | Single request with multiple queries | AI chains tool calls as needed |
| **Best for** | App-to-app integration | Flexible data fetching | AI-to-service communication |

### How They Work Together

```
┌──────────────────────────────────────────────────────┐
│                 AI Assistant (Copilot)                │
│  "Show me sales data from last quarter"              │
└──────────────────┬───────────────────────────────────┘
                   │ MCP tool call
                   ▼
┌──────────────────────────────────────────────────────┐
│                  MCP Server                          │
│  Receives: query_sql({ sql: "SELECT ..." })          │
│                                                      │
│  Internally calls:                                   │
│  ┌──────────────────────────────────────────────┐    │
│  │  Fabric REST API                             │    │
│  │  POST /v1/workspaces/{id}/warehouses/query   │    │
│  │  Authorization: Bearer {azure-ad-token}      │    │
│  └──────────────────────────────────────────────┘    │
│                                                      │
│  Returns: formatted results to AI                    │
└──────────────────────────────────────────────────────┘
```

MCP servers typically **wrap existing REST APIs** (like the Fabric REST API), adding:
- Tool descriptions that help AI understand when and how to use them
- Parameter schemas that guide the AI to provide correct inputs
- Result formatting optimized for AI consumption

---

## 8. Security Considerations

Security is paramount when connecting AI tools to production data platforms like Fabric. MCP provides several security mechanisms, and you should implement additional safeguards.

### 8.1 Authentication Flow

MCP servers for Fabric use **Azure AD (Microsoft Entra ID)** authentication:

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│ User     │    │ MCP      │    │ MCP      │    │ Fabric   │
│          │    │ Client   │    │ Server   │    │ APIs     │
└────┬─────┘    └────┬─────┘    └────┬─────┘    └────┬─────┘
     │               │               │               │
     │ 1. az login   │               │               │
     │──────────────►│               │               │
     │               │               │               │
     │               │ 2. Spawn      │               │
     │               │    server     │               │
     │               │──────────────►│               │
     │               │               │               │
     │               │ 3. Tool call  │               │
     │               │──────────────►│               │
     │               │               │               │
     │               │               │ 4. Acquire    │
     │               │               │    token from │
     │               │               │    Azure AD   │
     │               │               │───────────────│
     │               │               │               │
     │               │               │ 5. API call   │
     │               │               │    with token │
     │               │               │──────────────►│
     │               │               │               │
     │               │               │ 6. Results    │
     │               │               │◄──────────────│
     │               │               │               │
     │               │ 7. Response   │               │
     │               │◄──────────────│               │
     │               │               │               │
     │ 8. Display    │               │               │
     │◄──────────────│               │               │
```

### 8.2 Security Best Practices

| Practice | Description |
|---|---|
| **Least privilege** | Grant the MCP server only the Fabric permissions it needs. Use read-only roles when possible |
| **Token rotation** | Azure AD tokens expire automatically. The MCP server should use the Azure Identity SDK for automatic token refresh |
| **No hardcoded secrets** | Never put API keys, tokens, or passwords in MCP configuration files that are committed to git |
| **Environment variables** | Store secrets in environment variables or a secrets manager (Azure Key Vault) |
| **Audit logging** | Enable Fabric audit logs to track all API calls made through MCP |
| **Network restrictions** | Use Azure Private Endpoints to restrict Fabric API access to known networks |
| **Tool confirmation** | In VS Code, Copilot asks for user confirmation before each MCP tool call. Keep this enabled |
| **Scope limitation** | Design MCP servers to expose only the tools users need — don't expose destructive operations unless necessary |

### 8.3 MCP Approval Model

MCP clients provide a human-in-the-loop safety mechanism:

```
┌─────────────────────────────────────────────────────────────┐
│  Copilot Chat                                               │
│                                                             │
│  You: "Delete the staging_temp table"                       │
│                                                             │
│  Copilot: I'll need to call the drop_table tool.            │
│                                                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  🔧 Tool Call: drop_table                             │  │
│  │  Parameters:                                          │  │
│  │    table: "staging_temp"                               │  │
│  │    workspace: "production"                             │  │
│  │                                                       │  │
│  │  [✅ Allow]  [❌ Deny]  [⚙️ Always Allow]             │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

> [!WARNING]
> Be cautious with **"Always Allow"** for destructive operations. It is recommended to keep manual approval for any tool that modifies or deletes data in production environments.

---

## 9. Hands-On Exercises

### Exercise 1: Register the Fabric MCP Server

**Objective:** Install and register the Fabric MCP server from the skills-for-fabric repository.

**Steps:**

1. **Clone the repository:**
   ```bash
   git clone https://github.com/microsoft/skills-for-fabric.git
   cd skills-for-fabric
   ```

2. **Ensure prerequisites are installed:**
   ```bash
   node --version   # Should be 18+
   npm --version    # Should be 9+
   az account show  # Should show your Azure account
   ```

3. **Run the registration:**
   ```bash
   # Linux/macOS
   chmod +x ./mcp-setup/register-fabric-mcp.sh
   ./mcp-setup/register-fabric-mcp.sh

   # Windows
   .\mcp-setup\register-fabric-mcp.ps1
   ```

4. **Verify the output** — the script should confirm successful registration.

**✅ Success criteria:** The registration script completes without errors and creates an MCP configuration entry for Fabric.

---

### Exercise 2: Configure .vscode/mcp.json

**Objective:** Manually create an MCP configuration file for a project.

**Steps:**

1. **Create a project directory:**
   ```bash
   mkdir fabric-mcp-demo && cd fabric-mcp-demo
   mkdir .vscode
   ```

2. **Create the configuration file:**
   ```bash
   cat > .vscode/mcp.json << 'EOF'
   {
     "servers": {
       "fabric": {
         "type": "stdio",
         "command": "node",
         "args": [
           "../skills-for-fabric/mcp-server/dist/index.js"
         ],
         "env": {
           "FABRIC_WORKSPACE_ID": "YOUR_WORKSPACE_ID_HERE"
         }
       }
     }
   }
   EOF
   ```

3. **Replace `YOUR_WORKSPACE_ID_HERE`** with your actual Fabric workspace ID. You can find this in the Fabric portal URL: `https://app.fabric.microsoft.com/groups/YOUR_WORKSPACE_ID/...`

4. **Open the project in VS Code:**
   ```bash
   code .
   ```

5. **Verify** that the Fabric MCP tools appear in Copilot Chat (Agent Mode → 🔧 tools icon).

**✅ Success criteria:** The `.vscode/mcp.json` file is created and VS Code recognizes the MCP server configuration.

---

### Exercise 3: Enable and Use MCP Tools in Copilot Chat

**Objective:** Use Fabric MCP tools through GitHub Copilot Chat in VS Code.

**Steps:**

1. Open VS Code with a project that has MCP configured (from Exercise 2)
2. Open **Copilot Chat** (`Ctrl+Shift+I` / `Cmd+Shift+I`)
3. Switch to **Agent Mode** using the mode dropdown at the top of the chat panel
4. Click the **🔧 tools icon** to see available MCP tools
5. Verify that Fabric tools are listed (e.g., `query_sql`, `list_workspaces`, `list_tables`)
6. Try these prompts:

   ```
   Prompt 1: "List all available workspaces in my Fabric tenant"
   Prompt 2: "What tables exist in my workspace?"
   Prompt 3: "Show the schema for the customers table"
   ```

7. When Copilot requests tool approval, click **Allow** to execute

**✅ Success criteria:** Copilot successfully calls at least one Fabric MCP tool and returns real data from your workspace.

---

### Exercise 4: Query Fabric Data Through MCP

**Objective:** Execute SQL queries against Fabric through MCP tool calls.

**Steps:**

1. In Copilot Chat (Agent Mode), use natural language to query your data:

   ```
   "Run a SQL query on my SalesWarehouse: SELECT TOP 5 * FROM customers ORDER BY created_at DESC"
   ```

2. Copilot will:
   - Identify the appropriate MCP tool (e.g., `query_sql`)
   - Construct the tool call with your SQL query
   - Ask for your approval
   - Execute the query and display results

3. Try progressively complex queries:
   ```
   "How many orders were placed last month?"
   "What's the average order value by product category?"
   "Show me customers who haven't ordered in 90 days"
   ```

4. Observe how Copilot translates natural language into SQL and uses MCP to execute it.

**✅ Success criteria:** You can query Fabric data using natural language through Copilot, with MCP handling the actual API calls.

---

### Exercise 5: Set Up IQ Series MCP (Foundry IQ)

**Objective:** Configure the IQ Series MCP to connect Copilot to an Azure AI Search knowledge base.

**Steps:**

1. **Prerequisites:** An Azure AI Search service with an index populated with Fabric documentation or organizational knowledge.

2. **Clone the IQ Series repository:**
   ```bash
   git clone https://github.com/microsoft/iq-series.git
   cd iq-series
   ```

3. **Examine the existing MCP configuration:**
   ```bash
   cat .vscode/mcp.json
   ```

4. **Update with your Azure AI Search details:**
   ```json
   {
     "servers": {
       "foundry-iq": {
         "type": "stdio",
         "command": "npx",
         "args": ["-y", "@anthropic/mcp-server-azure-search"],
         "env": {
           "AZURE_SEARCH_ENDPOINT": "https://YOUR-SEARCH-SERVICE.search.windows.net",
           "AZURE_SEARCH_INDEX": "YOUR-INDEX-NAME",
           "AZURE_SEARCH_API_KEY": "YOUR-API-KEY"
         }
       }
     }
   }
   ```

5. **Open in VS Code and test:**
   ```
   "Search the knowledge base for best practices on Fabric lakehouse partitioning"
   ```

**✅ Success criteria:** Copilot queries your Azure AI Search knowledge base through MCP and returns relevant results.

---

## 10. Key Takeaways

| # | Takeaway |
|---|---|
| 1 | **MCP is the "USB-C for AI agents"** — a universal, open protocol that connects any AI tool to any service |
| 2 | **Three components**: MCP Servers expose tools/resources/prompts; MCP Clients (AI tools) consume them; JSON-RPC ties them together |
| 3 | **Fabric integrates with MCP** in three ways: skills-for-fabric server, IQ Series knowledge bases, and Copilot Studio agent orchestration |
| 4 | **One server, many clients** — configure the Fabric MCP server once, and use it from Copilot, Claude, Cursor, and any MCP-compatible tool |
| 5 | **Registration is straightforward** — the skills-for-fabric repo provides scripts that handle setup automatically |
| 6 | **Security is built-in** — Azure AD authentication, user approval for tool calls, and least-privilege principles protect your data |
| 7 | **You can build custom servers** — the MCP SDK makes it straightforward to create specialized servers for unique Fabric workflows |
| 8 | **MCP complements, not replaces** — MCP wraps REST APIs to make them AI-accessible; your existing Fabric APIs continue to work unchanged |

---

## 11. What's Next?

In **Module 07: Fabric IQ**, you will learn:

- What **Fabric IQ** is — Microsoft Fabric's semantic intelligence layer
- How IQ enriches Fabric metadata with business context and meaning
- The **IQ engine** and how it powers smarter AI interactions with your data
- How MCP and Fabric IQ work together to give AI tools deep understanding of your data
- The relationship between Fabric IQ and the **IQ Series** learning modules

👉 [Continue to Module 07: Fabric IQ →](./07-fabric-iq.md)

---

## 12. Resources

| Resource | URL |
|---|---|
| **MCP Specification** | [https://modelcontextprotocol.io/](https://modelcontextprotocol.io/) |
| **MCP GitHub Repository** | [https://github.com/modelcontextprotocol](https://github.com/modelcontextprotocol) |
| **MCP TypeScript SDK** | [https://github.com/modelcontextprotocol/typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk) |
| **Skills for Fabric (MCP Setup)** | [https://github.com/microsoft/skills-for-fabric](https://github.com/microsoft/skills-for-fabric) |
| **IQ Series Repository** | [https://github.com/microsoft/iq-series](https://github.com/microsoft/iq-series) |
| **MCP Inspector** | [https://github.com/modelcontextprotocol/inspector](https://github.com/modelcontextprotocol/inspector) |
| **VS Code MCP Documentation** | [https://code.visualstudio.com/docs/copilot/chat/mcp-servers](https://code.visualstudio.com/docs/copilot/chat/mcp-servers) |
| **Copilot Studio MCP** | [https://learn.microsoft.com/en-us/microsoft-copilot-studio/](https://learn.microsoft.com/en-us/microsoft-copilot-studio/) |
| **Fabric REST API Reference** | [https://learn.microsoft.com/en-us/rest/api/fabric/](https://learn.microsoft.com/en-us/rest/api/fabric/) |
| **Azure AI Search** | [https://learn.microsoft.com/en-us/azure/search/](https://learn.microsoft.com/en-us/azure/search/) |
| **Awesome MCP Servers** | [https://github.com/punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) |
| **Fabric Community** | [https://community.fabric.microsoft.com/](https://community.fabric.microsoft.com/) |

---

> **Module 06 Complete** — You now understand the Model Context Protocol and how it connects AI assistants to Microsoft Fabric. Proceed to Module 07 to learn about Fabric IQ, the semantic intelligence layer that makes your data truly AI-ready.
