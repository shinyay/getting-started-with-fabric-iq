# Module 03: GitHub Copilot for Fabric Development

> Accelerate your Fabric development with AI-powered coding assistance

---

## Table of Contents

1. [Why GitHub Copilot for Fabric?](#1-why-github-copilot-for-fabric)
2. [Prerequisites and Setup](#2-prerequisites-and-setup)
3. [Understanding Copilot Modes](#3-understanding-copilot-modes)
4. [Connecting to Fabric from VS Code](#4-connecting-to-fabric-from-vs-code)
5. [Practical Workflows](#5-practical-workflows)
6. [Copilot CLI for Fabric](#6-copilot-cli-for-fabric-bonus-section)
7. [Tips and Best Practices](#7-tips-and-best-practices)
8. [Hands-On Exercises](#8-hands-on-exercises)
9. [Key Takeaways](#9-key-takeaways)
10. [What's Next?](#10-whats-next)
11. [Resources](#11-resources)

---

## 1. Why GitHub Copilot for Fabric?

Microsoft Fabric development spans an unusually broad set of languages, formats, and tools. In a single project you might write **Python/PySpark** for lakehouse transformations, **T-SQL** for warehouse queries, **KQL** for real-time analytics, **DAX** for Power BI measures, **YAML** for CI/CD pipelines, and **JSON** for REST API payloads. Keeping all of those languages in your head — and writing production-quality code in each — is a tall order.

**GitHub Copilot** is an AI-powered coding assistant that lives inside your editor (VS Code, JetBrains, Neovim) and your terminal (Copilot CLI). It understands every language used in Fabric development and provides real-time suggestions, conversational coding, and — with **Agent Mode** — fully autonomous multi-step code generation.

> [!NOTE]
> This module covers **GitHub Copilot** — the developer tool in VS Code and the CLI. It is **not** about "Copilot in Fabric," the portal-based AI assistant covered in [Module 02](./02-copilot-in-fabric.md). The distinction matters: GitHub Copilot works in your code editor; Copilot in Fabric works inside the Fabric portal.

### What GitHub Copilot Brings to Fabric Development

| Capability | Without Copilot | With Copilot |
|---|---|---|
| Write a PySpark ETL notebook | Search docs, trial-and-error with DataFrame APIs | Describe the transformation → get working code |
| Author T-SQL for a Fabric warehouse | Hand-write joins, window functions, CTEs | Provide table context → get optimized SQL |
| Create CI/CD pipeline YAML | Copy from templates, debug indentation errors | Describe deployment steps → get valid YAML |
| Explore an unfamiliar schema | Run `INFORMATION_SCHEMA` queries one at a time | Agent Mode inspects every table in seconds |
| Build a Data Agent | Manually inspect tables, write instructions, compose JSON | Agent Mode generates everything end-to-end |
| Automate Fabric REST API calls | Read API docs, write boilerplate HTTP code | Describe the goal → get `requests` code |

### The Productivity Multiplier

Tasks that used to take **a full day** — such as creating a Data Agent from scratch — can be accomplished in **under an hour** when GitHub Copilot Agent Mode handles the schema exploration, instruction drafting, and example-query generation.

**Key use cases for this module:**

- **Data Agent creation** — schema exploration, AI-instruction authoring, and example-query JSON generation
- **ETL scripts** — PySpark and Spark SQL transformations for lakehouse pipelines
- **Pipeline YAML** — GitHub Actions workflows for Fabric CI/CD
- **API automation** — Python scripts that call the Fabric REST API
- **SQL development** — T-SQL queries against Fabric warehouses and SQL analytics endpoints

---

## 2. Prerequisites and Setup

### 2.1 GitHub Copilot Subscription

GitHub Copilot requires a paid subscription (or a free tier with limited usage). There are three plan levels:

| Plan | Best For | Key Features |
|---|---|---|
| **Copilot Free** | Individual developers getting started | Limited completions and chat messages per month |
| **Copilot Pro** | Individual developers | Unlimited completions, chat, Agent Mode |
| **Copilot Business** | Teams and organizations | Admin controls, policy management, IP indemnity |
| **Copilot Enterprise** | Large organizations | All Business features + knowledge bases, Bing search |

**How to check your subscription status:**

1. Go to [github.com/settings/copilot](https://github.com/settings/copilot)
2. Verify that your plan shows as **Active**
3. If you don't have a subscription, click **Start free trial** or ask your organization admin

> [!TIP]
> If your organization uses **GitHub Copilot Business** or **Enterprise**, your admin may have already enabled Copilot for your account. Check your organization settings or ask your admin.

---

### 2.2 VS Code Setup (Step-by-Step)

#### Step 1: Install Visual Studio Code

Download and install VS Code from the official site:

- **URL:** [https://code.visualstudio.com/](https://code.visualstudio.com/)
- Choose the installer for your OS (Windows, macOS, or Linux)
- Follow the installation wizard

Verify the installation:

```bash
code --version
# Expected output: 1.96.x or later
```

#### Step 2: Install the GitHub Copilot Extension

1. Open VS Code
2. Click the **Extensions** icon in the sidebar (or press `Ctrl+Shift+X` / `Cmd+Shift+X`)
3. Search for **"GitHub Copilot"**
4. Click **Install** on the extension published by **GitHub**

The extension ID is: `GitHub.copilot`

#### Step 3: Install the GitHub Copilot Chat Extension

1. In the Extensions panel, search for **"GitHub Copilot Chat"**
2. Click **Install** on the extension published by **GitHub**

The extension ID is: `GitHub.copilot-chat`

> [!NOTE]
> In recent versions of VS Code, installing **GitHub Copilot** automatically installs **GitHub Copilot Chat** as well. If you already see both extensions, you're good to go.

#### Step 4: Sign In to GitHub

1. After installing, VS Code will show a **"Sign in to GitHub"** prompt in the bottom-right corner
2. Click **Sign in**
3. A browser window opens — log in to your GitHub account
4. Authorize the VS Code application
5. Return to VS Code — you should see a Copilot icon (✨) in the status bar

#### Step 5: Verify That Copilot Is Working

1. Create a new file called `test.py`
2. Type the following comment:

```python
# Function to calculate the factorial of a number
```

3. Press **Enter** and wait 1–2 seconds
4. Copilot should suggest a function implementation in gray (ghost text)
5. Press **Tab** to accept the suggestion

If you see suggestions appearing, **Copilot is active and working**.

---

### 2.3 MSSQL Extension for Fabric

The **MSSQL extension** connects VS Code directly to Fabric SQL analytics endpoints, Fabric warehouses, and Fabric lakehouses (via the SQL endpoint). This is critical because it lets Copilot Agent Mode "see" your Fabric schema.

#### Why You Need It

- Directly query Fabric warehouses and lakehouses from VS Code
- Browse database objects (tables, views, stored procedures) in a tree view
- Copilot Agent Mode uses the connection to explore schemas autonomously
- Write and test T-SQL queries without leaving your editor

#### Step 1: Install the Extension

1. Open the Extensions panel (`Ctrl+Shift+X` / `Cmd+Shift+X`)
2. Search for **"SQL Server (mssql)"**
3. Install the extension published by **Microsoft**

The extension ID is: `ms-mssql.mssql`

#### Step 2: Find Your SQL Analytics Endpoint in Fabric

1. Open the [Microsoft Fabric portal](https://app.fabric.microsoft.com/)
2. Navigate to your **Workspace**
3. Click on your **Lakehouse** or **Warehouse**
4. Look for **SQL analytics endpoint** in the settings or details pane
5. Copy the **Server** value — it looks like:

```
your-workspace-name.datawarehouse.fabric.microsoft.com
```

> [!TIP]
> For a **Lakehouse**, the SQL analytics endpoint is a read-only SQL interface that Fabric creates automatically. For a **Warehouse**, you get a read-write SQL endpoint.

#### Step 3: Connection String Format

The connection details you'll need:

| Property | Value |
|---|---|
| **Server** | `your-workspace.datawarehouse.fabric.microsoft.com` |
| **Database** | Your lakehouse or warehouse name |
| **Authentication** | Microsoft Entra ID (Azure AD) |
| **Encrypt** | `Yes` (mandatory) |
| **Trust Server Certificate** | `No` |

#### Step 4: Authentication

Fabric SQL endpoints use **Microsoft Entra ID** (formerly Azure Active Directory) authentication. You will sign in with your organizational Microsoft account — the same account you use for the Fabric portal.

> [!WARNING]
> SQL authentication (username/password) is **not supported** for Fabric SQL endpoints. You must use Microsoft Entra ID. Make sure you are signed into VS Code with the correct Microsoft account.

---

### 2.4 GitHub Copilot CLI (Optional)

GitHub Copilot CLI brings Copilot assistance to your terminal. It's optional for this module but extremely useful for quick queries and automation.

#### What Is It?

Copilot CLI is a terminal-based AI assistant that can:

- Explain commands
- Suggest shell commands based on natural-language descriptions
- Answer questions about your codebase
- Run multi-step agentic workflows from the command line

#### Installation

```bash
# Install via npm (requires Node.js 18+)
npm install -g @githubnext/github-copilot-cli

# Or, if you use the GitHub CLI (gh):
gh extension install github/gh-copilot
```

#### Authentication

```bash
# Authenticate with your GitHub account
gh auth login
gh copilot --version
```

#### Basic Usage

```bash
# Ask Copilot to explain a command
gh copilot explain "az fabric capacity create --sku F2"

# Ask Copilot to suggest a command
gh copilot suggest "list all Fabric workspaces using the REST API"
```

---

### 2.5 Fabric VS Code Extension

The **Microsoft Fabric VS Code Extension** is a dedicated extension — separate from the MSSQL extension — that brings full Fabric item management into VS Code. While the MSSQL extension focuses on SQL queries and database connectivity, the Fabric extension enables a complete Application Lifecycle Management (ALM) workflow for all Fabric items.

#### What It Enables

- **Create and edit Fabric items directly in VS Code** — notebooks, data pipelines, semantic models, SQL databases, and more
- **Clone Git-enabled Fabric workspaces** to your local machine for offline editing
- **Edit item definitions as code** — every Fabric item has a JSON/code-based definition that you can edit locally
- **Push changes back to Fabric** through Git integration — commit, push, and sync with your Fabric workspace
- **Full ALM within VS Code** — branch, merge, review PRs, and promote changes across environments (dev → staging → prod)

#### Installation

1. Open the Extensions panel (`Ctrl+Shift+X` / `Cmd+Shift+X`)
2. Search for **"Microsoft Fabric"**
3. Install the extension published by **Microsoft**

The extension ID is: `ms-fabric.fabric-vscode`

> [!TIP]
> After installing, sign in with the same Microsoft Entra ID account you use for the Fabric portal. The extension will discover your Fabric workspaces automatically.

#### How It Differs from the MSSQL Extension

The Fabric extension and MSSQL extension serve complementary but distinct purposes:

| Feature | MSSQL Extension | Fabric Extension |
|---|---|---|
| **Purpose** | SQL queries and database operations | Full Fabric item management and ALM |
| **Scope** | SQL analytics endpoints only | All Fabric items (notebooks, pipelines, models, etc.) |
| **Git Integration** | No | Yes — clone and push workspace items via Git |
| **Item Editing** | SQL queries only | Notebooks, pipelines, semantic models, reports, etc. |
| **Use Case** | Run T-SQL queries, browse schemas, Copilot schema exploration | Treat Fabric items as code, PR-based workflows |
| **Authentication** | Microsoft Entra ID (SQL connections) | Microsoft Entra ID (Fabric workspace access) |

> [!NOTE]
> You should install **both** extensions for a complete Fabric development experience. Use the MSSQL extension when writing and testing SQL, and the Fabric extension when managing item definitions and Git workflows.

---

## 3. Understanding Copilot Modes

GitHub Copilot provides three distinct interaction modes, each suited to different stages of your workflow. Understanding when to use each mode is key to maximizing productivity.

### 3.1 Inline Suggestions (Ghost Text)

Inline suggestions are the most basic and most frequently used Copilot feature. As you type, Copilot predicts the next lines of code and shows them as gray "ghost text" in your editor.

**How it works:**

1. Start typing code — a function signature, a comment, or a partial line
2. Copilot analyzes the context (open files, comments, variable names) and generates a suggestion
3. The suggestion appears as dimmed text after your cursor
4. Press **Tab** to accept, **Esc** to dismiss, or **Alt+]** / **Option+]** to see alternative suggestions

**Example — PySpark for Fabric:**

```python
# Read a Delta table from the Fabric lakehouse
df = spark.read.format("delta").load("Tables/customers")

# Filter customers who signed up in the last 30 days
# ← Copilot suggests: df_recent = df.filter(col("signup_date") >= date_sub(current_date(), 30))
```

**Example — T-SQL for Fabric Warehouse:**

```sql
-- Get the top 10 customers by total order value
-- ← Copilot suggests a complete SELECT with JOIN, GROUP BY, and ORDER BY
```

**Supported languages for Fabric development:**

| Language | Fabric Context |
|---|---|
| Python / PySpark | Notebook code, ETL scripts, API automation |
| T-SQL | Warehouse queries, lakehouse SQL endpoint |
| KQL (Kusto) | Real-Time Analytics, Eventhouse queries |
| DAX | Power BI measures and calculated columns |
| YAML | GitHub Actions CI/CD pipelines |
| JSON | REST API payloads, configuration files |
| PowerShell | Azure resource management scripts |

---

### 3.2 Copilot Chat (Side Panel)

Copilot Chat opens a conversational interface in the VS Code sidebar. Unlike inline suggestions, Chat lets you ask questions, request explanations, and get step-by-step guidance.

**How to open Copilot Chat:**

- Click the **Chat** icon (💬) in the VS Code sidebar
- Or press `Ctrl+Shift+I` / `Cmd+Shift+I`

**Key features:**

| Feature | Description | Example |
|---|---|---|
| **Ask questions** | Get explanations for code or concepts | *"What does this PySpark `explode` function do?"* |
| **Generate code** | Ask for code snippets | *"Write a T-SQL query to find duplicate rows"* |
| **Refactor** | Request improvements to existing code | *"Refactor this function to use parameterized queries"* |
| **Debug** | Get help with errors | *"Why am I getting a `AnalysisException` in this Spark code?"* |
| **@workspace** | Ask about the entire project | *"@workspace How is the ETL pipeline structured?"* |

**Chat participants (@ mentions):**

| Participant | What It Does |
|---|---|
| `@workspace` | Includes your entire open project as context |
| `@vscode` | Asks about VS Code features and settings |
| `@terminal` | References your terminal output |

**Example conversation for Fabric development:**

```
You: I have a Fabric lakehouse with a "sales" table containing columns: 
     order_id, customer_id, product_id, quantity, unit_price, order_date.
     Write a PySpark transformation that calculates monthly revenue.

Copilot: Here's a PySpark transformation for monthly revenue...
         [generates complete code with groupBy, sum, and date formatting]

You: Now add a 3-month moving average column.

Copilot: Here's the updated code with a window function...
         [generates refined code with Window and avg]
```

---

### 3.3 Agent Mode (The Game-Changer)

Agent Mode is the most powerful Copilot capability and the **core focus of this module**. It transforms Copilot from a suggestion engine into an autonomous coding agent that can plan, execute, and iterate.

#### What Is Agent Mode?

Agent Mode is a multi-step, autonomous mode where Copilot can:

- **Plan** a sequence of actions to accomplish a goal
- **Read** and explore files, databases, and project structure
- **Write** code across multiple files
- **Run** terminal commands (with your approval)
- **Iterate** by reviewing results and making corrections

#### How Agent Mode Differs from Chat

| Aspect | Copilot Chat | Agent Mode |
|---|---|---|
| **Interaction** | You ask, it responds | It plans and executes autonomously |
| **File editing** | Suggests code in the chat panel | Directly creates and edits files |
| **Terminal** | Cannot run commands | Can run commands (with approval) |
| **Iteration** | One response at a time | Multi-step: plan → execute → review → fix |
| **Context** | Manually provided or @workspace | Autonomously explores project + databases |
| **Best for** | Quick questions, explanations | End-to-end feature implementation |

#### How to Activate Agent Mode

1. Open the **Copilot Chat** panel (`Ctrl+Shift+I` / `Cmd+Shift+I`)
2. At the top of the chat panel, look for the **mode selector** dropdown
3. Switch from **"Chat"** or **"Edit"** to **"Agent"**
4. You'll see the label change to indicate Agent Mode is active

> [!TIP]
> You can also type your request and then select "Agent" from the mode dropdown before sending. The keyboard shortcut `Ctrl+Shift+Enter` in the chat input often sends the message in Agent Mode directly.

#### Agent Mode Capabilities for Fabric Development

1. **Explore database schemas automatically**
   - Agent Mode can use the MSSQL extension connection to query `INFORMATION_SCHEMA`
   - It lists all tables, columns, data types, and relationships
   - It can sample data from each table to understand the contents

2. **Generate multi-file solutions**
   - Create a Python script, a SQL file, and a JSON configuration — all in one pass
   - Organize files into proper directory structures

3. **Run and test code**
   - Execute Python scripts, SQL queries, and shell commands
   - Review output, diagnose errors, and fix them automatically

4. **Create Data Agents end-to-end**
   - The flagship use case: connect to a Fabric SQL endpoint, explore every table, draft AI instructions, and generate categorized example queries — all autonomously

#### Agent Mode Workflow (Typical)

```
You provide a high-level goal
        ↓
Agent plans a sequence of steps
        ↓
Agent executes Step 1 (e.g., explore schema)
        ↓
Agent reviews results
        ↓
Agent executes Step 2 (e.g., generate code)
        ↓
Agent reviews results, fixes issues
        ↓
Agent presents final output
        ↓
You review and approve
```

> [!WARNING]
> Agent Mode can run terminal commands. VS Code will prompt you to **approve** each command before execution. Always review commands — especially those that modify data or connect to production systems.

---

## 4. Connecting to Fabric from VS Code

### 4.1 Connecting to a SQL Analytics Endpoint

This step-by-step guide walks you through connecting VS Code to your Fabric SQL analytics endpoint.

#### Step 1: Open the MSSQL Extension

1. Click the **SQL Server** icon in the VS Code sidebar (it looks like a database cylinder)
2. If you don't see it, press `Ctrl+Shift+P` → type **"MSSQL"** → select **"MS SQL: Add Connection"**

#### Step 2: Click "Add Connection"

1. In the SQL Server panel, click the **"+"** button (Add Connection)
2. A connection dialog opens at the top of the editor

#### Step 3: Enter Connection Details

Fill in the following fields:

| Field | Value |
|---|---|
| **Server name** | `your-workspace.datawarehouse.fabric.microsoft.com` |
| **Authentication type** | Microsoft Entra ID - Universal with MFA support |
| **Database name** | Your lakehouse or warehouse name (e.g., `sales_lakehouse`) |
| **Profile name** | A friendly name (e.g., `Fabric - Sales Lakehouse`) |

#### Step 4: Authenticate

1. A browser window opens for Microsoft Entra ID authentication
2. Sign in with your organizational account
3. Complete any MFA challenges
4. Return to VS Code — the connection is established

#### Step 5: Verify the Connection

Once connected, you should see:

- Your database appears in the **SQL Server** sidebar under the connection profile
- Expanding the database shows **Tables**, **Views**, and other objects
- You can right-click a table and select **"Select Top 1000"** to verify data access

> [!NOTE]
> If the connection fails, verify that:
> - Your Fabric workspace has the SQL analytics endpoint enabled
> - Your Microsoft Entra account has access to the workspace
> - Your network/VPN allows connections to `*.datawarehouse.fabric.microsoft.com` on port 1433

---

### 4.2 Exploring Schemas with Copilot

Once you have an active connection to Fabric, Copilot gains the ability to see your database schema. This is where the real power begins.

#### Basic Schema Exploration

Open Copilot Chat (or switch to Agent Mode) and try these prompts:

**List all tables:**

```
What tables are available in the dbo schema of my connected database?
```

**Describe a specific table:**

```
Show me the columns and data types in the dbo.customers table.
```

**Sample data:**

```
Show me 5 sample rows from the dbo.orders table.
```

**Explore relationships:**

```
What are the foreign key relationships between dbo.orders 
and dbo.customers?
```

**Comprehensive schema overview:**

```
Give me a complete overview of the database schema, including all 
tables, their columns, data types, and any relationships between them.
```

#### Agent Mode Schema Exploration

In Agent Mode, you can ask Copilot to perform a full autonomous exploration:

```
Explore the entire database schema of my connected Fabric SQL endpoint.
For each table:
1. List all columns with data types
2. Show 3 sample rows
3. Identify primary keys and foreign keys
4. Note any interesting patterns in the data

Summarize the schema in a markdown table at the end.
```

Agent Mode will:
1. Query `INFORMATION_SCHEMA.TABLES` to list all tables
2. Query `INFORMATION_SCHEMA.COLUMNS` for each table
3. Run `SELECT TOP 3 *` on each table
4. Query `INFORMATION_SCHEMA.KEY_COLUMN_USAGE` for keys
5. Present a comprehensive summary

---

## 5. Practical Workflows

### 5.1 Creating a Fabric Data Agent with Copilot Agent Mode

This is the **flagship use case** for this module. A Fabric Data Agent is an AI-powered conversational interface that lets business users ask natural-language questions about their data. Creating one involves understanding the schema, writing AI instructions, and crafting example queries — all of which Copilot Agent Mode can do autonomously.

#### Overview of the Process

```
Connect to SQL Endpoint → Explore Schema → Draft AI Instructions → 
Generate Example Queries → Export as JSON → Import into Fabric
```

#### Step 1: Connect to Your SQL Analytics Endpoint

Follow the connection steps in [Section 4.1](#41-connecting-to-a-sql-analytics-endpoint) to establish a live connection to your Fabric lakehouse or warehouse.

#### Step 2: Enable Agent Mode

Switch Copilot Chat to **Agent Mode** using the mode selector dropdown.

#### Step 3: Ask Copilot to Read All Tables

Prompt:

```
Using my connected SQL endpoint, list every table in the dbo schema. 
For each table, show me the table name, column names, and data types.
```

Agent Mode will run queries like:

```sql
SELECT TABLE_NAME, COLUMN_NAME, DATA_TYPE, CHARACTER_MAXIMUM_LENGTH
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_SCHEMA = 'dbo'
ORDER BY TABLE_NAME, ORDINAL_POSITION;
```

#### Step 4: Ask Copilot to Sample Data

Prompt:

```
Now sample 5 rows from each table to understand the data content. 
Show the results in a formatted way.
```

Copilot will run `SELECT TOP 5 * FROM dbo.<table_name>` for each table and present the results.

#### Step 5: Ask Copilot to Draft AI Instructions

Prompt:

```
Based on the schema and sample data you just explored, draft a set of 
AI instructions for a Fabric Data Agent. The instructions should:

1. Describe what the database contains (in business-friendly language)
2. Explain the relationships between tables
3. List key business metrics that can be calculated
4. Include guidelines for handling ambiguous questions
5. Specify the SQL dialect (T-SQL) and any Fabric-specific syntax notes

Format the output as a markdown document.
```

Copilot will generate instructions like:

```markdown
## Data Agent Instructions

You are an AI assistant that helps business users query the Sales Database.

### Available Data
This database contains information about customer orders, products, 
and sales performance across regions.

### Table Relationships
- `orders` links to `customers` via `customer_id`
- `orders` links to `products` via `product_id`
- `customers` links to `regions` via `region_id`

### Key Metrics
- **Total Revenue**: SUM(quantity * unit_price) from the orders table
- **Average Order Value**: AVG(quantity * unit_price)
- **Customer Lifetime Value**: Total revenue per customer

### SQL Guidelines
- Use T-SQL syntax compatible with Microsoft Fabric
- Always use table aliases for readability
- Include ORDER BY for ranking queries
- Use TOP instead of LIMIT
```

#### Step 6: Ask Copilot to Generate Example Queries

Prompt:

```
Generate a comprehensive set of example queries for the Data Agent, 
organized into 4 categories:

1. **Core Queries** (5 queries) - Essential daily questions
2. **Leadership Queries** (5 queries) - Executive-level insights
3. **Advanced Analytics** (5 queries) - Complex analysis
4. **Quick Stats** (5 queries) - Simple count/sum questions

For each query, provide:
- A natural-language question (what the user would ask)
- The corresponding T-SQL query
- A brief description

Format the output as a JSON file.
```

Copilot will generate JSON like:

```json
{
  "example_queries": {
    "core": [
      {
        "question": "What were the total sales last month?",
        "sql": "SELECT SUM(o.quantity * o.unit_price) AS total_sales FROM dbo.orders o WHERE o.order_date >= DATEADD(MONTH, -1, CAST(GETDATE() AS DATE))",
        "description": "Calculates total revenue for the previous calendar month"
      },
      {
        "question": "Who are our top 10 customers by revenue?",
        "sql": "SELECT TOP 10 c.customer_name, SUM(o.quantity * o.unit_price) AS total_revenue FROM dbo.orders o JOIN dbo.customers c ON o.customer_id = c.customer_id GROUP BY c.customer_name ORDER BY total_revenue DESC",
        "description": "Ranks customers by their lifetime purchase value"
      }
    ],
    "leadership": [
      {
        "question": "What is our quarter-over-quarter revenue growth?",
        "sql": "WITH quarterly AS (SELECT DATEPART(QUARTER, order_date) AS quarter, DATEPART(YEAR, order_date) AS year, SUM(quantity * unit_price) AS revenue FROM dbo.orders GROUP BY DATEPART(QUARTER, order_date), DATEPART(YEAR, order_date)) SELECT year, quarter, revenue, LAG(revenue) OVER (ORDER BY year, quarter) AS prev_quarter, ROUND((revenue - LAG(revenue) OVER (ORDER BY year, quarter)) * 100.0 / NULLIF(LAG(revenue) OVER (ORDER BY year, quarter), 0), 2) AS growth_pct FROM quarterly ORDER BY year, quarter",
        "description": "Calculates quarter-over-quarter revenue growth percentage"
      }
    ],
    "advanced": [
      {
        "question": "What is the customer retention rate by cohort?",
        "sql": "WITH first_purchase AS (SELECT customer_id, MIN(CAST(order_date AS DATE)) AS cohort_date FROM dbo.orders GROUP BY customer_id) SELECT FORMAT(fp.cohort_date, 'yyyy-MM') AS cohort, COUNT(DISTINCT fp.customer_id) AS cohort_size, COUNT(DISTINCT CASE WHEN DATEDIFF(MONTH, fp.cohort_date, o.order_date) BETWEEN 1 AND 3 THEN o.customer_id END) AS returned_3m FROM first_purchase fp JOIN dbo.orders o ON fp.customer_id = o.customer_id GROUP BY FORMAT(fp.cohort_date, 'yyyy-MM') ORDER BY cohort",
        "description": "Analyzes customer retention by first-purchase cohort"
      }
    ],
    "quick_stats": [
      {
        "question": "How many orders did we process today?",
        "sql": "SELECT COUNT(*) AS order_count FROM dbo.orders WHERE CAST(order_date AS DATE) = CAST(GETDATE() AS DATE)",
        "description": "Simple count of today's orders"
      }
    ]
  }
}
```

#### Step 7: Save the JSON File

Copilot Agent Mode will have created the file directly. Verify it exists and review its contents.

#### Step 8: Import into Fabric Data Agent

1. Open the **Fabric portal** → navigate to your workspace
2. Open your **Data Agent** (or create a new one)
3. In the Data Agent configuration, find the **Example Queries** section
4. Import or paste the JSON content
5. Save and test the Data Agent

> [!TIP]
> After importing, test the Data Agent by asking each example question and verifying the SQL executes correctly against your Fabric SQL endpoint.

---

### 5.2 Writing Spark ETL Code

Copilot excels at generating PySpark code for data transformations — one of the most common Fabric development tasks.

#### Example: Bronze-to-Silver Transformation

Open a new Python file and start with a comment describing your goal:

```python
# Bronze-to-Silver transformation for the sales lakehouse
# Read raw CSV data from the bronze layer, clean it, 
# and write to the silver layer as Delta tables
```

Copilot will suggest code like:

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import (
    col, trim, upper, when, current_timestamp, to_date
)
from pyspark.sql.types import DoubleType, IntegerType

spark = SparkSession.builder.appName("BronzeToSilver").getOrCreate()

# Read raw data from bronze layer
df_raw = (
    spark.read
    .format("csv")
    .option("header", "true")
    .option("inferSchema", "true")
    .load("Files/bronze/sales/*.csv")
)

# Data quality transformations
df_clean = (
    df_raw
    # Remove rows with null order IDs
    .filter(col("order_id").isNotNull())
    # Trim whitespace from string columns
    .withColumn("customer_name", trim(col("customer_name")))
    # Standardize region codes to uppercase
    .withColumn("region", upper(col("region")))
    # Cast quantity to integer (handle nulls)
    .withColumn("quantity", col("quantity").cast(IntegerType()))
    # Cast unit_price to double
    .withColumn("unit_price", col("unit_price").cast(DoubleType()))
    # Parse order_date from string to date
    .withColumn("order_date", to_date(col("order_date"), "yyyy-MM-dd"))
    # Add processing timestamp
    .withColumn("processed_at", current_timestamp())
    # Handle negative quantities
    .withColumn(
        "quantity",
        when(col("quantity") < 0, 0).otherwise(col("quantity"))
    )
)

# Write to silver layer as Delta table
(
    df_clean.write
    .format("delta")
    .mode("overwrite")
    .option("overwriteSchema", "true")
    .save("Tables/silver_sales")
)

print(f"Processed {df_clean.count()} rows to silver layer")
```

#### Iterative Refinement

After the initial generation, ask Copilot to refine:

```
Add SCD Type 2 handling for the customers table so we preserve 
historical changes to customer addresses.
```

```
Add data quality checks that log rejected rows to a quarantine table.
```

```
Optimize this for large datasets — add repartitioning and Z-ordering.
```

---

### 5.3 Building CI/CD Pipelines

Copilot can generate GitHub Actions workflow files for automating Fabric deployments.

#### Example Prompt

```
Create a GitHub Actions workflow that:
1. Triggers on push to the main branch
2. Authenticates to Microsoft Fabric using a service principal
3. Deploys notebooks from the /notebooks directory to a Fabric workspace
4. Uses the Fabric REST API for deployment
```

#### Generated Workflow

```yaml
name: Deploy to Microsoft Fabric

on:
  push:
    branches: [main]
    paths:
      - 'notebooks/**'
      - 'pipelines/**'

permissions:
  id-token: write
  contents: read

env:
  FABRIC_WORKSPACE_ID: ${{ vars.FABRIC_WORKSPACE_ID }}
  AZURE_TENANT_ID: ${{ vars.AZURE_TENANT_ID }}
  AZURE_CLIENT_ID: ${{ vars.AZURE_CLIENT_ID }}

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Azure Login
        uses: azure/login@v2
        with:
          client-id: ${{ env.AZURE_CLIENT_ID }}
          tenant-id: ${{ env.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}

      - name: Get Fabric Access Token
        id: token
        run: |
          TOKEN=$(az account get-access-token \
            --resource "https://api.fabric.microsoft.com" \
            --query "accessToken" -o tsv)
          echo "::add-mask::$TOKEN"
          echo "access_token=$TOKEN" >> "$GITHUB_OUTPUT"

      - name: Deploy Notebooks
        run: |
          for notebook in notebooks/*.ipynb; do
            NOTEBOOK_NAME=$(basename "$notebook" .ipynb)
            echo "Deploying $NOTEBOOK_NAME..."

            # Create or update notebook via Fabric REST API
            curl -s -X POST \
              "https://api.fabric.microsoft.com/v1/workspaces/${FABRIC_WORKSPACE_ID}/notebooks" \
              -H "Authorization: Bearer ${{ steps.token.outputs.access_token }}" \
              -H "Content-Type: application/json" \
              -d "{\"displayName\": \"${NOTEBOOK_NAME}\"}"
          done

      - name: Verify Deployment
        run: |
          curl -s \
            "https://api.fabric.microsoft.com/v1/workspaces/${FABRIC_WORKSPACE_ID}/notebooks" \
            -H "Authorization: Bearer ${{ steps.token.outputs.access_token }}" \
            | jq '.value[] | {name: .displayName, id: .id}'
```

> [!WARNING]
> Never store secrets (client secrets, tokens) directly in workflow files. Use **GitHub Secrets** (`${{ secrets.MY_SECRET }}`) or — better — **OIDC federated credentials** for passwordless authentication.

---

### 5.4 Fabric REST API Automation

Copilot can generate Python scripts for automating Fabric operations via the REST API.

#### Example: List All Items in a Workspace

Prompt Copilot:

```
Write a Python script that authenticates to the Fabric REST API 
using a service principal and lists all items in a workspace.
```

Generated code:

```python
import requests
from azure.identity import ClientSecretCredential

TENANT_ID = "your-tenant-id"
CLIENT_ID = "your-client-id"
CLIENT_SECRET = "your-client-secret"  # Use env vars in production!
WORKSPACE_ID = "your-workspace-id"

FABRIC_API_BASE = "https://api.fabric.microsoft.com/v1"

def get_access_token() -> str:
    """Authenticate using service principal and get access token."""
    credential = ClientSecretCredential(
        tenant_id=TENANT_ID,
        client_id=CLIENT_ID,
        client_secret=CLIENT_SECRET,
    )
    token = credential.get_token("https://api.fabric.microsoft.com/.default")
    return token.token

def list_workspace_items(token: str) -> list:
    """List all items in the specified Fabric workspace."""
    url = f"{FABRIC_API_BASE}/workspaces/{WORKSPACE_ID}/items"
    headers = {"Authorization": f"Bearer {token}"}
    response = requests.get(url, headers=headers)
    response.raise_for_status()
    return response.json().get("value", [])

if __name__ == "__main__":
    token = get_access_token()
    items = list_workspace_items(token)

    print(f"\nFound {len(items)} items in workspace:\n")
    for item in items:
        print(f"  [{item['type']:>15}] {item['displayName']}")
```

> [!TIP]
> Use `azure-identity` with **`DefaultAzureCredential`** instead of `ClientSecretCredential` for code that runs both locally (with your Azure CLI login) and in production (with managed identity).

---

### 5.5 Working with Item Definitions (Infrastructure as Code)

Fabric items — notebooks, data pipelines, semantic models, SQL databases — all have underlying **JSON-based definitions** that can be exported, edited, and imported. This enables treating Fabric items as code, unlocking version control, PR-based reviews, and automated deployments.

#### What Are Item Definitions?

Every Fabric item has a machine-readable definition that describes its structure and configuration. These definitions can be managed through the Fabric REST API or Git integration, enabling Infrastructure as Code (IaC) workflows.

- **Notebooks** — cell contents, metadata, language info, and Spark configuration
- **Data pipelines** — activity definitions, connections, parameters, and scheduling
- **Semantic models** — tables, relationships, measures, and DAX expressions
- **SQL databases** — schema definitions and configuration

#### The Workflow

```
Create item in Fabric portal (or via API)
        ↓
Export the item definition via REST API
        ↓
Edit the definition in VS Code (with Copilot assistance)
        ↓
Import the modified definition back to Fabric
        ↓
Or use Git integration to sync automatically
```

**Step 1: Create an item** in the Fabric portal or via the REST API.

**Step 2: Export the item definition:**

```bash
# Get the definition of a specific item
curl -X POST \
  "https://api.fabric.microsoft.com/v1/workspaces/{workspace_id}/items/{item_id}/getDefinition" \
  -H "Authorization: Bearer $TOKEN"
```

**Step 3: Edit the definition in VS Code** — Copilot helps with JSON structure and content generation.

**Step 4: Import the modified definition:**

```bash
# Update the item with a modified definition
curl -X POST \
  "https://api.fabric.microsoft.com/v1/workspaces/{workspace_id}/items/{item_id}/updateDefinition" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d @updated_definition.json
```

**Step 5: Or use Git integration** — if your workspace is connected to a Git repo, changes sync automatically on commit/push.

#### Example: Notebook Definition Structure

A simplified Fabric notebook definition looks like this:

```json
{
  "definition": {
    "parts": [
      {
        "path": "notebook-content.py",
        "payload": "IyBGYWJyaWMgTm90ZWJvb2s...",
        "payloadType": "InlineBase64"
      },
      {
        "path": ".platform",
        "payload": "eyJtZXRhZGF0YSI6eyJ0eXBlIjoiTm90ZWJvb2siLCJkaXNwbGF5TmFtZSI6Ik15Tm90ZWJvb2sifX0=",
        "payloadType": "InlineBase64"
      }
    ]
  }
}
```

The content is Base64-encoded. When decoded, the notebook content contains the PySpark or SQL code, and the `.platform` file contains metadata like the display name and item type.

#### Using Copilot to Generate and Modify Item Definitions

Copilot can help you create and edit item definitions in VS Code:

```
Generate a Fabric notebook definition that reads from the sales table 
and aggregates revenue by region and month. Output the definition JSON 
with the notebook content Base64-encoded.
```

```
Update this pipeline definition to add an error handling activity 
that sends an email notification on failure.
```

```
Create a semantic model definition with a "Sales" table containing 
measures for Total Revenue, Average Order Value, and YoY Growth.
```

#### Why This Matters

Working with item definitions as code is the foundation for:

- **PR-based review of Fabric changes** — review notebook and pipeline changes in GitHub pull requests
- **Automated testing of Fabric definitions** — validate definitions in CI/CD before deploying
- **Environment promotion** — promote identical definitions from dev → staging → prod
- **Disaster recovery** — restore Fabric items from version-controlled definitions
- **Team collaboration** — multiple developers can work on the same Fabric items without conflicts

---

### 5.6 Git Integration with Fabric Extension

The Fabric VS Code Extension enables a Git-based development workflow where you clone an entire Fabric workspace to your local machine, edit items with Copilot assistance, and push changes back — just like software development.

#### Prerequisites

- Fabric VS Code Extension installed ([Section 2.5](#25-fabric-vs-code-extension))
- A Fabric workspace with **Git integration enabled**
- A connected GitHub (or Azure DevOps) repository

#### The Workflow

**Step 1: Enable Git integration in your Fabric workspace**

1. Open the Fabric portal → navigate to your workspace
2. Go to **Workspace settings** → **Git integration**
3. Connect the workspace to a GitHub repository
4. Select the branch and folder for syncing

**Step 2: Connect workspace to a GitHub repository**

Configure the repository URL, branch, and authentication. Fabric supports both GitHub and Azure DevOps Git repositories.

**Step 3: Clone the workspace to VS Code using the Fabric extension**

1. Open VS Code with the Fabric extension installed
2. Use the Fabric extension panel to browse your workspaces
3. Clone the Git-connected workspace to a local directory
4. The workspace items appear as files — notebooks as `.py` files, pipelines as JSON, etc.

**Step 4: Edit items locally with Copilot assistance**

With the workspace cloned locally, you can use all of Copilot's capabilities:

- **Inline suggestions** for notebook code edits
- **Agent Mode** for multi-file refactoring across pipelines and notebooks
- **Chat** for understanding existing item definitions

```
@workspace How does the daily_etl pipeline handle failures? 
What retry policy is configured?
```

**Step 5: Commit and push changes**

```bash
git add .
git commit -m "feat: add error handling to daily ETL pipeline"
git push origin feature/etl-error-handling
```

**Step 6: Changes sync back to the Fabric workspace**

Once merged to the connected branch, Fabric automatically syncs the changes into the workspace. Your edits appear in the Fabric portal as if you'd made them in the browser.

#### Key Benefits

| Benefit | Description |
|---|---|
| **PR reviews for data engineering** | Review notebook and pipeline changes in GitHub pull requests before they reach Fabric |
| **Branch-based development** | Work on features in isolated branches without affecting the shared workspace |
| **Copilot-powered editing** | Full Copilot assistance (inline, chat, agent) for every Fabric item type |
| **Audit trail** | Git history provides a complete record of who changed what and when |

#### How Copilot Helps with Git Workflows

Copilot enhances every stage of the Git workflow:

- **Generating commit messages** — *"Summarize the changes I made to the ETL notebook as a conventional commit message"*
- **Reviewing diffs** — *"@workspace Explain what changed in the pipeline definition and whether it could affect downstream jobs"*
- **Creating PR descriptions** — *"Write a PR description that explains the new error handling logic I added to the daily_etl pipeline"*
- **Resolving merge conflicts** — *"Help me resolve the conflict in the notebook definition — keep my version of the Spark config but accept theirs for the cell outputs"*

---

## 6. Copilot CLI for Fabric (Bonus Section)

GitHub Copilot CLI extends the Copilot experience to your terminal. For Fabric developers, this opens up powerful command-line workflows.

### Using Copilot CLI for Fabric Tasks

#### Query Fabric from the Terminal

```bash
# Ask Copilot to generate a command for querying Fabric
gh copilot suggest "query a Fabric SQL endpoint using sqlcmd"

# Ask for help with Azure CLI commands for Fabric
gh copilot suggest "create a Fabric workspace using az cli"
```

#### Explain Complex Commands

```bash
# Understand a complex Fabric API call
gh copilot explain "curl -X POST https://api.fabric.microsoft.com/v1/workspaces/{id}/items -H 'Authorization: Bearer token' -d '{\"type\":\"Notebook\"}'"
```

### Copilot CLI Agent Mode

Copilot CLI also supports an agentic mode that can:

- Explore your project directory and understand context
- Generate and edit files
- Run commands and iterate on the results
- Leverage Skills (plugins) for specialized capabilities

```bash
# Start an agentic session
gh copilot

# Then type your request:
> Explore my Fabric project and create a deployment script 
  that deploys all notebooks to my workspace
```

### MCP and Skills for Fabric

The Copilot CLI supports a plugin architecture called **Skills** and **MCP (Model Context Protocol)** servers that extend its capabilities:

- **Custom Skills** can add Fabric-specific workflows
- **MCP servers** can connect to external data sources, including Fabric endpoints
- You can configure MCP servers in `.github/copilot/mcp.json` or `~/.copilot/mcp-config.json`

---

## 7. Tips and Best Practices

### Prompting Strategies

| Strategy | Example | Why It Works |
|---|---|---|
| **Be specific** | *"Write a T-SQL query for Fabric Warehouse that joins orders and customers on customer_id"* | Specificity reduces ambiguity |
| **Provide schema context** | *"Given tables: orders(order_id, customer_id, amount, date), customers(customer_id, name, region)..."* | Copilot generates accurate queries |
| **Use @workspace** | *"@workspace How does our ETL pipeline handle null values?"* | Scans your entire project for context |
| **Iterate, don't restart** | *"Now add error handling to the script above"* | Builds on established context |
| **Specify the target** | *"Generate PySpark code for a Fabric notebook"* vs. just *"Generate code"* | Ensures the right runtime assumptions |

### SQL-Specific Tips

- **Always specify the SQL dialect:** *"Use T-SQL syntax compatible with Microsoft Fabric"*
- **Mention Fabric limitations:** Some T-SQL features (like certain system procedures) are not available in Fabric. Tell Copilot about known constraints.
- **Review generated SQL carefully:** Copilot may use `LIMIT` (MySQL/PostgreSQL syntax) instead of `TOP` (T-SQL). Always verify.
- **Use `TOP` not `LIMIT`:** Fabric SQL endpoints use T-SQL, which uses `SELECT TOP N` instead of `LIMIT N`.

### Security Best Practices

> [!WARNING]
> **Never paste credentials into Copilot Chat.** Even though conversations are not stored permanently, it's a bad habit. Use environment variables, Azure Key Vault, or `DefaultAzureCredential` patterns instead.

- **Don't include connection strings in code** — use environment variables or config files
- **Review Agent Mode commands before approving** — especially `DELETE`, `DROP`, or API calls that modify data
- **Test in non-production first** — always validate generated SQL against a development workspace

### Maximizing Agent Mode Effectiveness

1. **Start with a clear, comprehensive prompt** — Agent Mode works best when it has a complete picture upfront
2. **Let it run** — don't interrupt Agent Mode mid-step; let it complete its plan
3. **Provide feedback** — if the first attempt isn't right, explain what's wrong and let it iterate
4. **Keep the MSSQL connection active** — Agent Mode uses it to validate queries

---

## 8. Hands-On Exercises

### Exercise 1: Set Up VS Code for Fabric Development

**Objective:** Configure VS Code with all necessary extensions for Fabric development with GitHub Copilot.

**Steps:**

1. **Install VS Code** from [code.visualstudio.com](https://code.visualstudio.com/) (if not already installed)

2. **Install required extensions** — open the terminal and run:

   ```bash
   code --install-extension GitHub.copilot
   code --install-extension GitHub.copilot-chat
   code --install-extension ms-mssql.mssql
   code --install-extension ms-fabric.fabric-vscode
   code --install-extension ms-python.python
   code --install-extension ms-toolsai.jupyter
   ```

3. **Sign in to GitHub:**
   - Open VS Code → click the Accounts icon (bottom-left) → Sign in with GitHub
   - Authorize the application

4. **Verify Copilot is active:**
   - Create a file `test_copilot.py`
   - Type: `# Function to connect to a Fabric SQL endpoint`
   - Wait for ghost text to appear — if it does, Copilot is working

5. **Verify MSSQL extension:**
   - Press `Ctrl+Shift+P` → type `MSSQL` → you should see MSSQL commands

**Verification checklist:**

- [ ] VS Code is installed and running
- [ ] GitHub Copilot extension is installed and active (✨ icon in status bar)
- [ ] GitHub Copilot Chat extension is installed
- [ ] MSSQL extension is installed
- [ ] Fabric VS Code extension is installed (recommended — enables Git-based ALM workflows)
- [ ] Python extension is installed
- [ ] Jupyter extension is installed
- [ ] Signed in to GitHub account

---

### Exercise 2: Connect to a Fabric SQL Analytics Endpoint

**Objective:** Establish a live connection from VS Code to a Fabric SQL analytics endpoint.

**Prerequisites:** A Fabric workspace with at least one lakehouse or warehouse containing data.

**Steps:**

1. **Get your SQL endpoint URL:**
   - Open [app.fabric.microsoft.com](https://app.fabric.microsoft.com/)
   - Navigate to your workspace → click your lakehouse or warehouse
   - Find the SQL analytics endpoint URL (format: `*.datawarehouse.fabric.microsoft.com`)

2. **Create a new connection in VS Code:**
   - Click the SQL Server icon in the sidebar
   - Click **"+"** to add a new connection
   - Enter:
     - **Server:** your endpoint URL
     - **Auth type:** Microsoft Entra ID - Universal with MFA
     - **Database:** your database name
   - Click **Connect**

3. **Authenticate:**
   - Complete the browser-based authentication flow
   - Return to VS Code

4. **Verify the connection:**
   - Expand your connection in the sidebar
   - You should see your database with Tables, Views, etc.
   - Right-click any table → **Select Top 1000** to run a test query

**Verification checklist:**

- [ ] SQL endpoint URL is correct
- [ ] Connection established successfully
- [ ] Database objects are visible in the sidebar
- [ ] Test query returns data

---

### Exercise 3: Explore a Schema with Copilot Agent Mode

**Objective:** Use Copilot Agent Mode to autonomously explore and document a Fabric database schema.

**Prerequisites:** Completed Exercise 2 (active connection to a Fabric SQL endpoint).

**Steps:**

1. **Switch to Agent Mode:**
   - Open Copilot Chat → change the mode dropdown to **Agent**

2. **Run the exploration prompt:**

   ```
   Explore the entire database schema of my connected Fabric SQL 
   endpoint. For every table in the dbo schema:
   
   1. List all columns with their data types
   2. Show 3 sample rows
   3. Identify primary key columns
   4. Count the total number of rows
   
   Present the results as a well-formatted markdown document and 
   save it as "schema_report.md" in my project.
   ```

3. **Let Agent Mode work:**
   - Approve any terminal commands it wants to run
   - Watch as it queries each table systematically

4. **Review the output:**
   - Open `schema_report.md` and verify the information is accurate
   - Check that sample data looks correct
   - Verify row counts are reasonable

**Verification checklist:**

- [ ] Agent Mode explored all tables
- [ ] Schema report was generated
- [ ] Column names and data types are accurate
- [ ] Sample data is present for each table
- [ ] Row counts are included

---

### Exercise 4: Generate a Spark ETL Script

**Objective:** Use Copilot to create a PySpark data transformation script for a Fabric notebook.

**Steps:**

1. **Create a new file** called `etl_transform.py`

2. **Write a descriptive comment** at the top:

   ```python
   # Fabric Notebook: Bronze-to-Silver ETL Transformation
   # 
   # Source: bronze layer CSV files (Files/bronze/transactions/)
   # Target: silver layer Delta table (Tables/silver_transactions)
   #
   # Transformations:
   # - Parse dates from string to date type
   # - Standardize currency codes to ISO 4217
   # - Remove duplicate transaction IDs
   # - Calculate transaction_amount_usd using exchange rates
   # - Add data quality flags for suspicious transactions
   ```

3. **Let Copilot generate the code:**
   - Press Enter after the comments
   - Copilot will suggest the complete ETL script
   - Accept suggestions with Tab

4. **Refine with Chat or Agent Mode:**
   - *"Add logging to track the number of rows processed at each step"*
   - *"Add a unit test function that validates the schema of the output"*

5. **Review the generated code:**
   - Verify it uses PySpark APIs correctly
   - Check that Delta write options are appropriate for Fabric
   - Ensure date parsing handles edge cases

**Verification checklist:**

- [ ] PySpark script is syntactically correct
- [ ] All specified transformations are implemented
- [ ] Delta write is configured correctly
- [ ] Error handling is present
- [ ] Code is well-commented and readable

---

### Exercise 5: Build a Data Agent with Copilot Agent Mode

**Objective:** Use Copilot Agent Mode to create a complete Fabric Data Agent, including AI instructions and example queries.

This is the **capstone exercise** — it combines schema exploration, instruction generation, and query creation into a single end-to-end workflow.

**Prerequisites:** Active SQL endpoint connection (Exercise 2).

**Steps:**

1. **Create a project directory:**

   ```bash
   mkdir -p data-agent && cd data-agent
   ```

2. **Switch to Agent Mode** in Copilot Chat

3. **Run the comprehensive prompt:**

   ```
   I want to create a Fabric Data Agent for my connected database. 
   Please do the following:
   
   1. EXPLORE: Query every table in the dbo schema. For each table, 
      get all columns, data types, sample data (3 rows), and row count.
   
   2. ANALYZE: Identify relationships between tables (foreign keys, 
      common columns). Determine the key business entities and metrics.
   
   3. INSTRUCTIONS: Draft AI instructions for the Data Agent that 
      describe the database in business-friendly language. Include 
      table relationships, available metrics, and SQL guidelines.
      Save as "agent_instructions.md".
   
   4. QUERIES: Generate 20 example queries organized into categories:
      - Core (5): Everyday business questions
      - Leadership (5): Executive dashboard queries  
      - Advanced (5): Complex analytical queries
      - Quick Stats (5): Simple count/sum lookups
      
      For each query, include the natural-language question, the T-SQL, 
      and a description. Save as "example_queries.json".
   
   5. SUMMARY: Create a README.md for this data-agent directory 
      summarizing what was created and how to import it into Fabric.
   ```

4. **Monitor and approve:** Watch Agent Mode work through each step. Approve terminal commands as they appear.

5. **Review the outputs:**
   - `agent_instructions.md` — Are the instructions clear and accurate?
   - `example_queries.json` — Do the SQL queries use correct T-SQL syntax?
   - `README.md` — Does it explain the import process?

6. **Import into Fabric:**
   - Open the Fabric portal
   - Create or open a Data Agent
   - Copy the AI instructions and example queries into the Data Agent configuration
   - Test with sample questions

**Verification checklist:**

- [ ] All tables were explored
- [ ] Table relationships were correctly identified
- [ ] AI instructions are business-friendly and accurate
- [ ] Example queries use valid T-SQL syntax
- [ ] Queries span all 4 categories with 5 queries each
- [ ] JSON file is valid and well-formatted
- [ ] Data Agent responds correctly to example questions

---

## 9. Key Takeaways

1. **GitHub Copilot is a developer tool**, not a portal tool — it lives in VS Code and your terminal, complementing (not replacing) Copilot in Fabric.

2. **Agent Mode is the star.** It transforms Copilot from a suggestion engine into an autonomous coding agent that can explore schemas, generate multi-file solutions, and iterate on its own output.

3. **The MSSQL extension is essential.** Connecting VS Code to your Fabric SQL endpoint gives Copilot direct access to your schema — enabling autonomous exploration and query generation.

4. **The Fabric VS Code Extension enables ALM workflows.** Clone Git-connected workspaces, edit item definitions as code, and push changes through PR-based review processes — all within VS Code.

5. **Item definitions are code.** Every Fabric item (notebook, pipeline, semantic model) has a JSON-based definition that can be version-controlled, reviewed in PRs, and promoted across environments.

6. **Data Agent creation is the flagship use case.** What used to take a full day (manually inspecting tables, writing instructions, composing example queries) now takes under an hour with Agent Mode.

7. **Copilot speaks all Fabric languages.** Python, PySpark, T-SQL, KQL, DAX, YAML, JSON — Copilot generates code in every language used across the Fabric ecosystem.

8. **Always review generated output.** Copilot is powerful but not infallible. Review SQL for dialect correctness (TOP vs. LIMIT), verify schema assumptions, and test in non-production environments first.

9. **Iterate, don't restart.** Copilot builds on context. Refine your output by asking follow-up questions rather than starting a new conversation.

---

## 10. What's Next?

In **[Module 04: Fabric Data Agents](./04-fabric-data-agents.md)**, we'll take a deep dive into Fabric Data Agents — the AI-powered conversational interfaces we started building in this module. You'll learn:

- How Data Agents work under the hood
- Advanced configuration options
- Grounding instructions and guardrails
- Testing and evaluation strategies
- Publishing Data Agents for end users

The Data Agent you created in Exercise 5 will serve as the foundation for Module 04's hands-on exercises.

---

## 11. Resources

### Official Documentation

| Resource | Link |
|---|---|
| GitHub Copilot Documentation | [docs.github.com/copilot](https://docs.github.com/copilot) |
| GitHub Copilot in VS Code | [code.visualstudio.com/docs/copilot](https://code.visualstudio.com/docs/copilot/overview) |
| GitHub Copilot CLI | [docs.github.com/copilot/github-copilot-in-the-cli](https://docs.github.com/en/copilot/github-copilot-in-the-cli) |
| VS Code MSSQL Extension | [learn.microsoft.com/sql/tools/visual-studio-code-mssql](https://learn.microsoft.com/en-us/sql/tools/visual-studio-code/mssql-extensions?view=sql-server-ver16) |
| Fabric VS Code Extension | [marketplace.visualstudio.com/ms-fabric](https://marketplace.visualstudio.com/items?itemName=ms-fabric.fabric-vscode) |
| Microsoft Fabric Documentation | [learn.microsoft.com/fabric](https://learn.microsoft.com/en-us/fabric/) |
| Fabric REST API Reference | [learn.microsoft.com/rest/api/fabric](https://learn.microsoft.com/en-us/rest/api/fabric/articles/) |

### Community Resources

| Resource | Link |
|---|---|
| Microsoft Fabric Blog | [blog.fabric.microsoft.com](https://blog.fabric.microsoft.com/) |
| GitHub Copilot Community | [github.com/community/copilot](https://github.com/orgs/community/discussions/categories/copilot) |
| Fabric Community Forums | [community.fabric.microsoft.com](https://community.fabric.microsoft.com/) |

### Related Modules in This Curriculum

| Module | Topic |
|---|---|
| [Module 01](./01-introduction-to-fabric.md) | Introduction to Microsoft Fabric |
| [Module 02](./02-copilot-in-fabric.md) | Copilot in Fabric (Portal AI) |
| **Module 03** (this module) | **GitHub Copilot for Fabric Development** |
| [Module 04](./04-fabric-data-agents.md) | Fabric Data Agents (Deep Dive) |
