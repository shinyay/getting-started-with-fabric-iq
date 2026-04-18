# Module 02: Copilot in Fabric

> The native AI assistant inside the Microsoft Fabric portal

---

## Table of Contents

1. [What is Copilot in Fabric?](#1-what-is-copilot-in-fabric)
2. [Copilot in Fabric vs GitHub Copilot](#2-copilot-in-fabric-vs-github-copilot)
3. [Supported Workloads](#3-supported-workloads)
4. [How to Enable Copilot in Fabric](#4-how-to-enable-copilot-in-fabric)
5. [Using Copilot Effectively](#5-using-copilot-effectively)
6. [Privacy and Security](#6-privacy-and-security)
7. [FabCon 2025 Updates](#7-fabcon-2025-updates)
8. [Hands-On Exercises](#8-hands-on-exercises)
9. [Key Takeaways](#9-key-takeaways)
10. [What's Next?](#10-whats-next)
11. [Resources](#11-resources)

---

## 1. What is Copilot in Fabric?

**Copilot in Fabric** is a generative AI assistant built directly into the **Microsoft Fabric portal** — the web-based interface you use to manage lakehouses, warehouses, notebooks, reports, and pipelines. It is not a separate tool you install; it lives inside the browser experience and is available as a side panel or inline feature across multiple Fabric workloads.

### Core Characteristics

| Characteristic | Description |
|---|---|
| **Interface** | Chat panel inside the Fabric portal (web browser) |
| **AI model** | Powered by Azure OpenAI large language models (GPT-4 family) |
| **Input** | Natural language prompts typed by the user |
| **Output** | Generated code (SQL, DAX, Python, KQL, M), explanations, visualizations, and reports |
| **Context awareness** | Automatically understands your workspace, schemas, tables, semantic models, and relationships |
| **Target audience** | Business users, data analysts, data engineers, report creators — no coding expertise required |

### How It Works (Simplified)

```
┌──────────────────────────────────────────────────────────┐
│                   Microsoft Fabric Portal                │
│                                                          │
│  ┌──────────────────┐    ┌─────────────────────────────┐ │
│  │                  │    │       Copilot Panel          │ │
│  │   Your           │◄──►  "Show me total sales by     │ │
│  │   Notebook /     │    │   region for Q1 2025"       │ │
│  │   Warehouse /    │    │                             │ │
│  │   Report         │    │   → Generated SQL / DAX     │ │
│  │                  │    │   → Explanation              │ │
│  │                  │    │   → Visualization            │ │
│  └──────────────────┘    └─────────────────────────────┘ │
│            ▲                        ▲                    │
│            │                        │                    │
│            ▼                        ▼                    │
│  ┌──────────────────────────────────────────────────────┐│
│  │     Your Data: Lakehouse / Warehouse / Models        ││
│  └──────────────────────────────────────────────────────┘│
└──────────────────────────────────────────────────────────┘
```

When you type a prompt, Copilot reads the **metadata** of your workspace (table names, column names, data types, relationships) and uses that context — along with the Azure OpenAI model — to generate a response tailored to your specific data.

> [!IMPORTANT]
> Copilot in Fabric is a **portal-side** experience. It runs in your web browser inside `app.fabric.microsoft.com`. It does **not** run in VS Code, a terminal, or any IDE. If you are looking for the IDE-based AI coding assistant, that is **GitHub Copilot**, covered in [Module 03](./03-github-copilot-for-fabric.md).

---

## 2. Copilot in Fabric vs GitHub Copilot

One of the most common sources of confusion is the difference between **Copilot in Fabric** and **GitHub Copilot**. They share the "Copilot" brand name and are both powered by large language models, but they serve very different purposes and run in entirely different environments.

### Detailed Comparison

| Feature | Copilot in Fabric | GitHub Copilot |
|---|---|---|
| **Where it runs** | Microsoft Fabric portal (web browser) | VS Code, Visual Studio, JetBrains IDEs, Neovim, CLI |
| **Primary audience** | Business analysts, data analysts, data engineers, report creators | Software developers, DevOps engineers |
| **Context awareness** | Knows your Fabric workspace: schemas, tables, columns, semantic models, relationships | Knows your codebase: open files, project structure, language context |
| **Primary languages** | SQL (T-SQL), DAX, KQL, M (Power Query), Python/PySpark | Any programming language (Python, JavaScript, TypeScript, Java, Go, C#, etc.) |
| **Primary tasks** | Generate analytics queries, create reports, build pipelines, explore data | Write code, debug, refactor, generate tests, explain code |
| **How you access it** | Built-in side panel or inline button in the Fabric portal | Editor extension, chat panel, inline completions, CLI tool |
| **Licensing** | Requires paid Fabric capacity (F2 or higher) | Requires GitHub Copilot subscription (Individual, Business, or Enterprise) |
| **Data source** | Your Fabric lakehouse, warehouse, semantic models | Your local/remote code repository |
| **Output format** | SQL queries, DAX measures, KQL queries, reports, visualizations, narratives | Code completions, code blocks, explanations, terminal commands |
| **AI model** | Azure OpenAI (GPT-4 family) | OpenAI models (GPT-4, Claude, Gemini — model selection available) |
| **Customization** | Prompt engineering within the Fabric UI | Custom instructions, `.github/copilot-instructions.md`, extensions |
| **Offline support** | No — requires browser and internet | Partial — some features require internet |
| **Training on your data** | No — Microsoft does not train on customer data | No — GitHub does not train on your private code (Business/Enterprise) |

> [!NOTE]
> These two tools are **complementary**, not competing. A typical workflow might use **Copilot in Fabric** to explore data and build reports in the portal, then switch to **GitHub Copilot in VS Code** to write production-grade Spark notebooks or pipeline code.

### When to Use Which?

| Scenario | Use This |
|---|---|
| "I want to quickly explore a dataset in my lakehouse" | **Copilot in Fabric** |
| "I need to write a Spark notebook and commit it to Git" | **GitHub Copilot** (in VS Code) |
| "I want to create a Power BI report from a semantic model" | **Copilot in Fabric** |
| "I need to debug a complex PySpark transformation" | **GitHub Copilot** (in VS Code) |
| "I want to generate a KQL query for real-time logs" | **Copilot in Fabric** |
| "I need to refactor my Data Factory pipeline YAML" | **GitHub Copilot** (in VS Code) |
| "I want to write a DAX measure for my report" | **Copilot in Fabric** |
| "I need to write unit tests for my data transformation logic" | **GitHub Copilot** (in VS Code) |

---

## 3. Supported Workloads

Copilot in Fabric is not a single feature — it is available across multiple **workloads** within the Fabric portal. Each workload has its own Copilot experience tailored to the tasks and languages of that workload.

---

### 3.1 Copilot in Data Engineering (Notebooks)

The **Data Engineering** workload in Fabric uses notebooks for interactive data processing with Apache Spark. Copilot in this context acts as an AI coding assistant directly within the Fabric notebook editor.

#### Capabilities

| Capability | Description |
|---|---|
| **Code generation** | Generate Python/PySpark code from natural language descriptions |
| **Code explanation** | Select existing code and ask Copilot to explain what it does |
| **Bug fixing** | Paste error messages or highlight broken code and ask for a fix |
| **Documentation** | Auto-generate docstrings, comments, and markdown cells |
| **Code completion** | Suggest the next line or block of code as you type |
| **Data exploration** | Ask questions about your data and get code that answers them |

#### How to Access

1. Open a **Notebook** in a Fabric workspace
2. Look for the **Copilot** button in the notebook toolbar (ribbon)
3. Click it to open the Copilot chat panel on the right side
4. Alternatively, start typing a comment like `# Load sales data and filter for 2025` and Copilot may suggest code inline

#### Example Prompts

```text
"Write a Spark job to clean the sales data and remove nulls from the revenue column"

"Read the CSV files from the lakehouse Files section and load them into a Delta table"

"Explain what this PySpark transformation does"
  (select code first, then ask)

"Add error handling and logging to this notebook cell"

"Create a chart showing monthly revenue trends from the sales_fact table"

"Write a function that deduplicates records based on customer_id, keeping the most recent"
```

#### Example Generated Code

When you prompt: *"Read data from the sales table and show the top 5 customers by total revenue"*

Copilot might generate:

```python
# Read sales data from the lakehouse
df_sales = spark.read.table("lakehouse1.sales")

# Aggregate revenue by customer and get top 5
top_customers = (
    df_sales
    .groupBy("customer_name")
    .agg(F.sum("revenue").alias("total_revenue"))
    .orderBy(F.desc("total_revenue"))
    .limit(5)
)

display(top_customers)
```

> [!TIP]
> Copilot in notebooks works best when your lakehouse tables have **descriptive column names**. Columns named `col1`, `col2`, `col3` will produce less accurate results than `customer_name`, `order_date`, `total_revenue`.

---

### 3.2 Copilot in Data Warehouse

The **Data Warehouse** workload provides a full T-SQL experience for structured data analytics. Copilot here focuses on SQL query generation and data exploration.

#### Capabilities

| Capability | Description |
|---|---|
| **Natural language to SQL** | Type a question in plain English, get a T-SQL query |
| **Query explanation** | Ask Copilot to explain a complex SQL query in plain language |
| **Query optimization** | Ask for suggestions to improve query performance |
| **Schema exploration** | Ask "What tables do I have?" or "What columns are in the orders table?" |
| **Query modification** | Refine a generated query: "Now add a WHERE clause for 2025" |
| **Quick actions** | One-click actions like "Explain this query" or "Fix this query" |

#### How to Access

1. Open a **Warehouse** in your Fabric workspace
2. Open the **SQL query editor**
3. Click the **Copilot** button in the toolbar
4. The Copilot chat panel opens on the right
5. Type your question in natural language

#### Example Prompts

```text
"Show me total revenue by region for last quarter"

"List all customers who placed more than 10 orders in 2024"

"What are the top 5 selling products by quantity?"

"Create a query that joins orders with customers and shows the average order value per state"

"Explain this query to me"
  (highlight a SQL query, then ask)

"Optimize this query for better performance"

"Create a view that summarizes monthly sales by product category"
```

#### Example Generated SQL

When you prompt: *"Show me total revenue by region for last quarter"*

Copilot might generate:

```sql
SELECT
    c.region,
    SUM(o.total_amount) AS total_revenue
FROM
    dbo.orders AS o
    INNER JOIN dbo.customers AS c
        ON o.customer_id = c.customer_id
WHERE
    o.order_date >= DATEADD(QUARTER, -1, GETDATE())
    AND o.order_date < GETDATE()
GROUP BY
    c.region
ORDER BY
    total_revenue DESC;
```

> [!NOTE]
> Copilot uses the **schema metadata** of your warehouse (table names, column names, data types, relationships) to generate accurate queries. It does **not** read your actual data rows — only the structure.

---

### 3.3 Copilot in Power BI

The **Power BI** workload is where Copilot truly shines for business users. It can create entire reports, generate DAX measures, and add narrative summaries — all from natural language.

#### Capabilities

| Capability | Description |
|---|---|
| **Report creation** | Generate a complete multi-page report from a natural language description |
| **DAX measure generation** | Create complex DAX formulas by describing what you want to calculate |
| **Narrative summaries** | Add AI-generated text summaries that explain the data on a report page |
| **Visualization suggestions** | Copilot recommends the best chart type for your data |
| **Report editing** | Modify an existing report conversationally: "Change the bar chart to a line chart" |
| **Synonym generation** | Generate synonyms for Q&A so users can ask questions in different ways |
| **Page creation** | Add new pages to an existing report with a single prompt |
| **Formatting** | Adjust colors, themes, and layouts through conversation |

#### How to Access

**For report creation:**

1. Open a **semantic model** (dataset) in your Fabric workspace
2. Click **Create a report** → select **Create a report with Copilot** (preview)
3. Describe what kind of report you want
4. Copilot generates a multi-page report
5. Refine and customize with follow-up prompts

**For DAX and narratives (in an existing report):**

1. Open a report in **Edit mode**
2. Click the **Copilot** button in the ribbon
3. Use the chat panel to request DAX measures, narratives, or modifications

#### Example Prompts

```text
"Create a report showing sales trends by month with a regional breakdown"

"Add a DAX measure that calculates year-over-year growth percentage"

"Create a narrative summary for this page that highlights the top-performing products"

"Add a page that shows customer segmentation by purchase frequency"

"Change the color theme to match our corporate branding (blue and gray)"

"Generate synonyms for the Q&A feature on the revenue column"

"Show me a matrix of revenue by product category and quarter"

"Add a slicer for the region field"
```

#### Example DAX Generation

When you prompt: *"Create a measure that calculates year-over-year revenue growth as a percentage"*

Copilot might generate:

```dax
YoY Revenue Growth % =
VAR CurrentYearRevenue =
    CALCULATE(
        SUM(Sales[Revenue]),
        DATESYTD(Calendar[Date])
    )
VAR PreviousYearRevenue =
    CALCULATE(
        SUM(Sales[Revenue]),
        DATEADD(DATESYTD(Calendar[Date]), -1, YEAR)
    )
RETURN
    IF(
        NOT ISBLANK(PreviousYearRevenue),
        DIVIDE(
            CurrentYearRevenue - PreviousYearRevenue,
            PreviousYearRevenue,
            0
        ),
        BLANK()
    )
```

> [!TIP]
> When creating reports with Copilot, be as **specific** as possible. Instead of "Create a sales report," try "Create a report with 3 pages: page 1 for revenue trends by month as a line chart, page 2 for top 10 products as a bar chart, page 3 for regional performance as a map."

---

### 3.4 Copilot in Data Factory

The **Data Factory** workload handles data integration — moving and transforming data between sources. Copilot helps you build pipelines and dataflows more quickly.

#### Capabilities

| Capability | Description |
|---|---|
| **Pipeline generation** | Describe a data movement scenario and get pipeline activities |
| **Dataflow transformations** | Generate Power Query (M language) transformations from natural language |
| **Step explanation** | Ask Copilot to explain what each pipeline activity does |
| **Expression generation** | Create Data Factory expressions for dynamic parameters |
| **Error troubleshooting** | Describe a pipeline error and get suggested fixes |

#### How to Access

1. Open a **Data Pipeline** or **Dataflow Gen2** in your Fabric workspace
2. Click the **Copilot** button in the toolbar
3. Describe what you want to build

#### Example Prompts

```text
"Create a pipeline that copies data from Azure SQL Database to my Lakehouse daily"

"Add a transformation step that filters out rows where the status column is 'cancelled'"

"Explain what this pipeline does step by step"

"Create an expression that generates a file name with today's date"

"Add an email notification activity that triggers when the pipeline fails"

"Create a dataflow that merges the customers and orders tables on customer_id"
```

> [!NOTE]
> Copilot in Data Factory is particularly helpful for users who are new to data integration. Instead of learning the full Data Factory activity model, you can describe what you want in plain English and iteratively refine the result.

---

### 3.5 Copilot in Real-Time Intelligence

The **Real-Time Intelligence** workload (formerly Real-Time Analytics) uses **Kusto Query Language (KQL)** to analyze streaming and time-series data. Copilot in this workload helps you write and understand KQL queries.

#### Capabilities

| Capability | Description |
|---|---|
| **Natural language to KQL** | Convert questions about your data into KQL queries |
| **KQL explanation** | Explain complex KQL queries in plain language |
| **KQL function creation** | Generate reusable KQL functions from descriptions |
| **Time-series analysis** | Ask about trends, anomalies, and patterns in streaming data |
| **Result interpretation** | Ask Copilot to summarize query results |

#### How to Access

1. Open a **KQL Queryset** in your Fabric workspace
2. Click the **Copilot** button in the toolbar
3. Type your question about the data

#### Example Prompts

```text
"Show me all error events in the last hour grouped by severity"

"What is the average response time per service over the last 24 hours?"

"Create a KQL function that detects anomalies in CPU usage"

"Show me the trend of login events over the past 7 days, broken down by hour"

"Find the top 10 IP addresses generating the most traffic"

"Explain this KQL query to me"
  (highlight query, then ask)
```

#### Example Generated KQL

When you prompt: *"Show me all error events in the last hour grouped by severity"*

Copilot might generate:

```kql
Events
| where Timestamp > ago(1h)
| where Level == "Error"
| summarize EventCount = count() by Severity
| order by EventCount desc
| render columnchart
```

---

### Workload Support Summary

| Workload | Copilot Feature | Primary Language | Status |
|---|---|---|---|
| Data Engineering (Notebooks) | Code generation, explanation, debugging | Python / PySpark | Generally Available |
| Data Warehouse | SQL generation, explanation, optimization | T-SQL | Generally Available |
| Power BI | Report creation, DAX, narratives | DAX / Natural language | Generally Available |
| Data Factory | Pipeline and dataflow generation | M / Expressions | Preview |
| Real-Time Intelligence | KQL generation, explanation | KQL | Generally Available |

> [!IMPORTANT]
> Feature availability and status may change. Always check the [official Microsoft Fabric documentation](https://learn.microsoft.com/fabric/) for the latest status of Copilot features in each workload.

---

## 4. How to Enable Copilot in Fabric

Copilot in Fabric is **not enabled by default**. A Fabric administrator must configure several settings before users can access it. This section walks through the complete setup process.

### Prerequisites

Before you begin, ensure you have:

- **Microsoft Fabric capacity**: F2 or higher (paid SKU)
- **Tenant administrator access**: You need admin permissions to change tenant settings
- **Supported region**: Your Fabric capacity must be in a region where Copilot is available

> [!IMPORTANT]
> Copilot is **NOT available** on Fabric trial capacities or Power BI Pro/Premium Per User licenses alone. You need a **paid Fabric capacity** of F2 or higher. Check the [Fabric pricing page](https://www.microsoft.com/microsoft-fabric/pricing) for details.

### Step 1: Open the Fabric Admin Portal

1. Go to [app.fabric.microsoft.com](https://app.fabric.microsoft.com)
2. Click the **Settings** gear icon (⚙️) in the top-right corner
3. Select **Admin portal** from the dropdown

```
┌─────────────────────────────────────────────┐
│  ⚙️ Settings                                │
│  ├── Admin portal          ◄── Click here   │
│  ├── Manage connections and gateways        │
│  └── ...                                    │
└─────────────────────────────────────────────┘
```

### Step 2: Enable Copilot Tenant Settings

1. In the Admin portal, navigate to **Tenant settings**
2. Scroll down to the **Copilot and Azure OpenAI Service** section
3. Configure the following settings:

| Setting | Description | Recommended Value |
|---|---|---|
| **Users can use Copilot and other features powered by Azure OpenAI** | Master toggle — enables or disables Copilot for the entire tenant | **Enabled** |
| **Data sent to Azure OpenAI can be processed outside your capacity's geographic region** | Allows cross-geo processing if your capacity is in a region without local AI processing | **Review based on compliance requirements** |

4. For each setting, you can choose:
   - **Enabled for the entire organization** — all users get access
   - **Enabled for specific security groups** — only selected groups get access
   - **Disabled** — no one gets access

```
┌──────────────────────────────────────────────────────────┐
│  Tenant settings > Copilot and Azure OpenAI Service      │
│                                                          │
│  ☑ Users can use Copilot and other features              │
│    powered by Azure OpenAI                               │
│    ┌──────────────────────────────────────┐               │
│    │ ○ Enabled for the entire org        │               │
│    │ ● Enabled for specific groups       │               │
│    │ ○ Disabled                          │               │
│    └──────────────────────────────────────┘               │
│                                                          │
│  ☐ Data sent to Azure OpenAI can be processed            │
│    outside your capacity's geographic region              │
└──────────────────────────────────────────────────────────┘
```

### Step 3: Configure Cross-Geo Processing (If Needed)

Azure OpenAI processing for Copilot is available in specific regions. If your Fabric capacity is in a region **without** local AI processing:

- You must **enable** the cross-geo setting to use Copilot
- Data will be sent to the nearest region with AI processing capabilities
- Data is encrypted in transit and at rest
- No customer data is stored outside your tenant

**Regions with local AI processing** (as of 2025):

| Region | AI Processing Available |
|---|---|
| US East / US West | ✅ Yes |
| West Europe | ✅ Yes |
| UK South | ✅ Yes |
| Australia East | ✅ Yes |
| Other regions | Requires cross-geo enabled |

> [!NOTE]
> Region availability changes over time. Check the [Fabric Copilot availability documentation](https://learn.microsoft.com/fabric/get-started/copilot-fabric-overview) for the current list.

### Step 4: Verify at the Workspace Level

1. Open a **Fabric workspace** (must be on a paid Fabric capacity)
2. Open a supported item (Notebook, Warehouse, Report, etc.)
3. Look for the **Copilot** button in the toolbar
4. If the button is visible and clickable, Copilot is enabled

### Troubleshooting

| Issue | Possible Cause | Solution |
|---|---|---|
| Copilot button is missing | Tenant setting is disabled | Ask your admin to enable the Copilot tenant setting |
| Copilot button is grayed out | Workspace is not on paid capacity | Move workspace to F2+ capacity |
| "Copilot is not available in your region" | Cross-geo processing is disabled | Enable the cross-geo tenant setting |
| Copilot is enabled but not working | Capacity may be paused or suspended | Check capacity status in Azure portal |
| Only some users can see Copilot | Enabled for specific security groups only | Ask admin to add your group |

---

## 5. Using Copilot Effectively

Getting the most out of Copilot in Fabric requires understanding how to write effective prompts and knowing the tool's strengths and limitations.

### Prompt Writing Best Practices

#### Be Specific

| ❌ Vague Prompt | ✅ Specific Prompt |
|---|---|
| "Show me sales data" | "Show me total revenue by product category for Q1 2025, ordered by revenue descending" |
| "Create a report" | "Create a 3-page report: page 1 with revenue trends, page 2 with top customers, page 3 with regional heatmap" |
| "Fix this code" | "Fix the null pointer error in line 15 where customer_name is sometimes missing" |

#### Provide Context

When Copilot doesn't know your intent, add context:

```text
Good:  "Using the sales_fact and dim_customer tables, show me the average 
        order value per customer segment for the last 12 months"

Good:  "In the events KQL database, find all login failures in the last 
        24 hours grouped by username"

Good:  "Create a DAX measure for the Revenue semantic model that calculates 
        rolling 3-month average revenue"
```

#### Iterate and Refine

Copilot conversations are **stateful** within a session. You can build on previous responses:

```text
Prompt 1: "Show me total revenue by region"
Prompt 2: "Now add a filter for only Q1 2025"
Prompt 3: "Also include the customer count per region"
Prompt 4: "Sort by revenue descending and limit to top 10 regions"
```

#### Use Action Words

Start your prompts with clear action verbs:

| Action Word | Use Case |
|---|---|
| **Create** | "Create a report / measure / query / pipeline" |
| **Show** | "Show me data / trends / results" |
| **Explain** | "Explain this code / query / error" |
| **Fix** | "Fix this error / bug / issue" |
| **Optimize** | "Optimize this query for performance" |
| **Add** | "Add a filter / column / visualization" |
| **Compare** | "Compare revenue between Q1 and Q2" |
| **Summarize** | "Summarize the key metrics on this page" |

### Understanding Response Types

Copilot can return different types of responses depending on the workload:

| Response Type | Example | Workload |
|---|---|---|
| **Code block** | A SQL query, PySpark code, DAX measure, or KQL query | All workloads |
| **Explanation** | Plain-text description of what code does | All workloads |
| **Visualization** | A chart, table, or report page | Power BI, Notebooks |
| **Narrative** | A text summary describing data insights | Power BI |
| **Pipeline activities** | A visual pipeline with connected activities | Data Factory |
| **Suggested actions** | Quick-action buttons like "Run this query" or "Add to report" | All workloads |

### Limitations — What Copilot Cannot Do

> [!IMPORTANT]
> Copilot in Fabric is powerful, but it has clear limitations. Understanding these helps you set realistic expectations.

| Limitation | Details |
|---|---|
| **No real data access** | Copilot reads schema metadata (table/column names, types) but does NOT read your actual data rows during query generation |
| **No cross-workspace awareness** | Copilot only knows about items in the current workspace |
| **Accuracy is not guaranteed** | Generated code may have errors — always review before running |
| **No multi-turn memory across sessions** | Closing and reopening Copilot resets the conversation |
| **Complex business logic** | Copilot may struggle with highly nuanced business rules |
| **Performance tuning** | It can suggest general optimizations but may not understand your specific workload patterns |
| **Data governance** | It will not enforce your organization's data governance policies |
| **Real-time data** | Generated queries reflect schema at the time of the request; schema changes require a new session |

> [!TIP]
> **Always review generated code before running it.** Copilot is an assistant, not an expert. Treat its output as a **first draft** that you verify, test, and refine.

---

## 6. Privacy and Security

Data privacy and security are critical concerns when using AI tools with enterprise data. Microsoft has designed Copilot in Fabric with several safeguards.

### Key Principles

| Principle | Description |
|---|---|
| **Data stays in your tenant** | Your data is processed within the Microsoft cloud boundary and is not shared with other customers |
| **No training on customer data** | Microsoft does **not** use your data, prompts, or responses to train the foundational AI models |
| **Encryption** | Data is encrypted in transit (TLS 1.2+) and at rest |
| **Responsible AI** | Microsoft's Responsible AI principles are applied, including fairness, reliability, safety, privacy, inclusiveness, transparency, and accountability |
| **Compliance** | Copilot in Fabric inherits the compliance certifications of the underlying Fabric and Azure services |

### What Data Does Copilot See?

| Data Type | Does Copilot Access It? | Purpose |
|---|---|---|
| Table names | ✅ Yes | To understand your schema and generate accurate queries |
| Column names and data types | ✅ Yes | To build correct SQL/DAX/KQL |
| Relationships between tables | ✅ Yes | To generate proper JOINs and measures |
| Actual data rows | ❌ No (in most workloads) | Copilot uses schema, not row-level data |
| Your prompts | ✅ Yes | To understand your request and generate a response |
| Previous prompts in session | ✅ Yes | To maintain conversation context |
| Prompts from other users | ❌ No | Each user's session is isolated |

### Audit and Monitoring

- **Admin audit logs**: Tenant admins can review Copilot usage through the Microsoft Fabric admin portal
- **Usage metrics**: Track how many Copilot interactions are happening across the organization
- **Content filtering**: Azure OpenAI content safety filters are applied to block harmful or inappropriate content

### Data Residency and Cross-Geo Processing

If you enable cross-geo processing (required for some regions):

- Your **prompts and schema metadata** are sent to the nearest Azure OpenAI processing region
- The **AI response** is returned to your region
- **No data is stored** outside your tenant permanently
- The transfer is encrypted and complies with Microsoft's data handling policies

> [!NOTE]
> If your organization has strict data residency requirements, work with your compliance team before enabling cross-geo processing. You can limit Copilot to specific security groups while you evaluate.

---

## 7. FabCon 2025 Updates

At **FabCon 2025** (Microsoft's annual Fabric conference), several significant updates to Copilot in Fabric were announced. These updates expand access and capabilities.

### Major Announcements

#### 1. Copilot Available to All Fabric Users

Previously, Copilot in Fabric required **Premium or F64+ capacity** for some features. Starting in 2025:

- Copilot is now available on **F2+ capacity** (the lowest paid tier)
- This dramatically lowers the barrier to entry
- More organizations can now experiment with AI-assisted analytics

#### 2. Write-Back Capabilities in Power BI

A landmark feature — users can now **modify data directly from within Power BI reports**:

- Edit cell values in a report table visual
- Changes are written back to the underlying data source
- Copilot assists with the write-back process: "Update the Q1 forecast for North America to $2.5M"
- Governance controls ensure only authorized users can write back

#### 3. Enhanced Natural Language Understanding

- Copilot now better understands **ambiguous prompts** and asks clarifying questions
- Improved handling of **business terminology** and **industry jargon**
- Better support for **multi-language prompts** (not just English)

#### 4. Agent Builder Integration

- Create custom **Copilot agents** tailored to your organization's specific needs
- Agents can be trained on your organization's terminology and business rules
- Deploy agents that answer domain-specific questions using your Fabric data

#### 5. Improved Report Generation

- More sophisticated **multi-page report layouts**
- Better understanding of **corporate branding** (colors, fonts, logos)
- Automatic **insight generation** that highlights anomalies and trends

> [!TIP]
> To stay current with Copilot in Fabric updates, follow the [Microsoft Fabric Blog](https://blog.fabric.microsoft.com/) and the [Fabric Community](https://community.fabric.microsoft.com/).

---

## 8. Hands-On Exercises

These exercises walk you through using Copilot in Fabric. Each exercise assumes you have access to a Fabric workspace with Copilot enabled.

> [!IMPORTANT]
> To complete these exercises, you need:
> - A Microsoft Fabric workspace on **F2+ paid capacity**
> - Copilot **enabled** by your tenant administrator
> - At least one **lakehouse or warehouse** with sample data loaded
>
> If you don't have admin access, refer to Exercise 1 for what to request from your administrator.

---

### Exercise 1: Enable Copilot in Your Fabric Tenant

**Objective**: Ensure Copilot is available in your Fabric workspace.

**If you are a tenant administrator:**

1. Navigate to [app.fabric.microsoft.com](https://app.fabric.microsoft.com)
2. Click the **⚙️ Settings** gear icon → **Admin portal**
3. Go to **Tenant settings** in the left navigation
4. Search for "Copilot" in the search bar
5. Under **Copilot and Azure OpenAI Service**:
   - Enable **"Users can use Copilot and other features powered by Azure OpenAI"**
   - Set to **"Enabled for the entire organization"** (or specific security groups for a pilot)
6. If prompted, review the **cross-geo processing** setting and enable if your region requires it
7. Click **Apply**
8. Wait a few minutes for the settings to propagate

**If you are NOT a tenant administrator:**

1. Identify your Fabric tenant administrator (usually IT admin)
2. Send them this request:

   ```text
   Subject: Enable Copilot in Microsoft Fabric

   Hi [Admin Name],

   Could you please enable Copilot in our Microsoft Fabric tenant?

   Steps:
   1. Admin portal → Tenant settings → Copilot and Azure OpenAI Service
   2. Enable "Users can use Copilot and other features powered by Azure OpenAI"
   3. Consider enabling cross-geo processing if needed for our region

   Reference: https://learn.microsoft.com/fabric/get-started/copilot-fabric-overview

   Thank you!
   ```

**Verification:**

1. Open any **Notebook** or **Warehouse** in your Fabric workspace
2. Look for the **Copilot** button (✨ icon) in the toolbar
3. Click it — if the Copilot panel opens, you're ready!

✅ **Done!** Copilot is enabled and ready to use.

---

### Exercise 2: Generate SQL Queries with Natural Language

**Objective**: Use Copilot in a Fabric Warehouse to generate SQL queries from natural language.

**Prerequisites**: A Fabric Warehouse with at least one table containing data (e.g., sales data, customer data).

**Steps:**

1. **Open your Warehouse**
   - Navigate to your Fabric workspace
   - Click on your warehouse item

2. **Open a new SQL query**
   - Click **New SQL query** in the toolbar
   - An empty query editor opens

3. **Open Copilot**
   - Click the **Copilot** button (✨) in the query editor toolbar
   - The Copilot chat panel opens on the right side

4. **Ask your first question**
   - Type: `Show me the top 10 customers by total revenue`
   - Press **Enter** or click **Send**
   - Copilot generates a SQL query

5. **Review the generated SQL**
   - Read through the query Copilot generated
   - Check that the table and column names match your schema
   - Click **Insert** to add the query to your editor (or **Copy** to clipboard)

6. **Run the query**
   - Click the **▶ Run** button
   - Review the results

7. **Refine with a follow-up prompt**
   - In the Copilot panel, type: `Now filter to only include orders from Q1 2025`
   - Copilot modifies the previous query with a `WHERE` clause
   - Insert and run the updated query

8. **Ask for an explanation**
   - Highlight the generated SQL
   - Type in Copilot: `Explain this query in simple terms`
   - Copilot provides a plain-language breakdown

**Expected Outcome**: You should have a working SQL query that shows top customers by revenue, filtered by Q1 2025, and you should understand what the query does.

✅ **Done!** You've used Copilot to generate, refine, and understand SQL queries.

---

### Exercise 3: Create a Power BI Report with Copilot

**Objective**: Use Copilot to create a Power BI report from a semantic model using natural language.

**Prerequisites**: A semantic model (dataset) in your Fabric workspace connected to your data.

**Steps:**

1. **Open your semantic model**
   - Navigate to your Fabric workspace
   - Find your semantic model item
   - Click on it to open

2. **Start report creation with Copilot**
   - Click the dropdown arrow on **Create a report**
   - Select **Create a report with Copilot** (preview)
   - A new report canvas opens with the Copilot panel

3. **Describe your report**
   - In the Copilot panel, type:
     ```
     Create a report with 3 pages:
     - Page 1: Revenue overview with a line chart showing monthly trends
     - Page 2: Top 10 customers by total purchases as a bar chart
     - Page 3: Regional performance with a map visualization
     ```
   - Press **Enter**
   - Wait for Copilot to generate the report (this may take 15-30 seconds)

4. **Review the generated report**
   - Browse through the generated pages
   - Check if the visualizations match your request
   - Note any adjustments needed

5. **Refine with follow-up prompts**
   - `Change the color theme to blue and gray`
   - `Add a date slicer to page 1`
   - `Add a card visual showing total revenue at the top of page 1`

6. **Add a narrative summary**
   - Navigate to page 1
   - Type in Copilot: `Add a narrative summary that highlights the key revenue trends`
   - Copilot inserts a smart narrative visual with auto-generated text

7. **Save the report**
   - Click **File** → **Save**
   - Give your report a name
   - Select the workspace to save to

**Expected Outcome**: A multi-page Power BI report with visualizations, a narrative summary, and a custom color theme — all created from natural language prompts.

✅ **Done!** You've created a complete Power BI report using Copilot.

---

### Exercise 4: Practice Prompts Collection

**Objective**: Try these prompts across different Fabric workloads to build familiarity with Copilot.

#### Data Engineering (Notebooks) Prompts

| # | Prompt | What to Expect |
|---|--------|---------------|
| 1 | "Read data from the `sales` table in my lakehouse and display the first 10 rows" | PySpark code to load and display data |
| 2 | "Write a function that calculates the total revenue per product category" | A Python function with groupBy and aggregation |
| 3 | "Clean this dataframe by removing nulls and duplicates" | PySpark code with `dropna()` and `dropDuplicates()` |
| 4 | "Create a bar chart showing revenue by month using matplotlib" | Python visualization code |
| 5 | "Explain what this code does" (select code first) | Plain-language explanation |

#### Data Warehouse (SQL) Prompts

| # | Prompt | What to Expect |
|---|--------|---------------|
| 6 | "List all tables in my warehouse with their row counts" | SQL query using system views |
| 7 | "Show me revenue trends by quarter for the last 2 years" | SQL with GROUP BY and date functions |
| 8 | "Create a view that joins orders with customers and products" | CREATE VIEW statement with JOINs |
| 9 | "Find customers who haven't placed an order in the last 6 months" | SQL with NOT EXISTS or LEFT JOIN |
| 10 | "What are the most common product categories in orders?" | SQL with COUNT and GROUP BY |

#### Power BI (Reports and DAX) Prompts

| # | Prompt | What to Expect |
|---|--------|---------------|
| 11 | "Create a DAX measure for running total of revenue" | DAX using CALCULATE and FILTER |
| 12 | "Add a page showing customer demographics breakdown" | New report page with visualizations |
| 13 | "Create a narrative summary for the executive team" | Smart narrative visual with AI-generated text |
| 14 | "What insights can you find in this data?" | A summary of notable patterns and anomalies |
| 15 | "Generate synonyms for the Q&A feature" | List of alternative terms for columns |

#### Real-Time Intelligence (KQL) Prompts

| # | Prompt | What to Expect |
|---|--------|---------------|
| 16 | "Show me error rates over the last 24 hours by hour" | KQL query with time bucket aggregation |
| 17 | "Find the top 5 slowest API endpoints by average response time" | KQL with summarize and top operators |
| 18 | "Create a KQL function that detects sudden traffic spikes" | KQL function definition with anomaly logic |
| 19 | "Show me all events from user 'admin@contoso.com' today" | KQL with where clause on user field |
| 20 | "Compare error counts between this week and last week" | KQL with time range comparison |

> [!TIP]
> As you try these prompts, notice how Copilot uses your **actual table and column names** in the generated code. The more descriptive your schema is, the better the results.

---

## 9. Key Takeaways

1. **Copilot in Fabric is a portal experience** — it runs inside the Fabric web interface (`app.fabric.microsoft.com`), not in an IDE or terminal. It is different from GitHub Copilot.

2. **It works across multiple workloads** — Data Engineering, Data Warehouse, Power BI, Data Factory, and Real-Time Intelligence all have Copilot support, each tailored to the workload's language and tasks.

3. **Context awareness is its superpower** — Copilot automatically reads your workspace schemas, table structures, and relationships to generate accurate, relevant output without you having to describe your data manually.

4. **Good prompts yield good results** — Be specific, provide context, and use iterative refinement. Treat Copilot as a knowledgeable assistant that needs clear instructions.

5. **Always review generated output** — Copilot is an AI assistant, not an infallible expert. Always verify generated code, queries, and reports before using them in production.

6. **Setup requires admin action** — A Fabric tenant administrator must enable Copilot in the admin portal, and the workspace must be on paid capacity (F2+).

7. **Your data is protected** — Microsoft does not train on your data, your prompts are processed securely within the Microsoft cloud, and enterprise compliance standards apply.

---

## 10. What's Next?

In the next module, we shift from the **portal-based** Copilot experience to the **developer-focused** experience:

📘 **[Module 03: GitHub Copilot for Fabric](./03-github-copilot-for-fabric.md)**

In Module 03, you will learn how to use **GitHub Copilot inside VS Code** to write Fabric notebooks, build pipeline definitions, and create production-grade data engineering code with AI assistance — the developer's perspective on the same platform.

---

## 11. Resources

### Official Documentation

| Resource | Link |
|---|---|
| Copilot in Fabric Overview | [learn.microsoft.com/fabric/get-started/copilot-fabric-overview](https://learn.microsoft.com/fabric/get-started/copilot-fabric-overview) |
| Copilot in Fabric FAQ | [learn.microsoft.com/fabric/get-started/copilot-faq-fabric](https://learn.microsoft.com/fabric/get-started/copilot-faq-fabric) |
| Enable Copilot in Fabric | [learn.microsoft.com/fabric/get-started/copilot-enable-fabric](https://learn.microsoft.com/fabric/get-started/copilot-enable-fabric) |
| Copilot in Power BI | [learn.microsoft.com/power-bi/create-reports/copilot-introduction](https://learn.microsoft.com/power-bi/create-reports/copilot-introduction) |
| Copilot in Data Warehouse | [learn.microsoft.com/fabric/data-warehouse/copilot](https://learn.microsoft.com/fabric/data-warehouse/copilot) |
| Copilot in Data Engineering | [learn.microsoft.com/fabric/data-engineering/copilot-notebooks-overview](https://learn.microsoft.com/fabric/data-engineering/copilot-notebooks-overview) |
| Copilot in Real-Time Intelligence | [learn.microsoft.com/fabric/real-time-intelligence/copilot-real-time-intelligence](https://learn.microsoft.com/fabric/real-time-intelligence/copilot-real-time-intelligence) |
| Privacy and Security | [learn.microsoft.com/fabric/get-started/copilot-privacy-security](https://learn.microsoft.com/fabric/get-started/copilot-privacy-security) |

### Blog Posts and Community

| Resource | Link |
|---|---|
| Microsoft Fabric Blog | [blog.fabric.microsoft.com](https://blog.fabric.microsoft.com/) |
| Fabric Community Forum | [community.fabric.microsoft.com](https://community.fabric.microsoft.com/) |
| FabCon 2025 Announcements | [ignite.microsoft.com/sessions](https://ignite.microsoft.com/sessions) |
| Microsoft Learn — Fabric Learning Path | [learn.microsoft.com/training/fabric](https://learn.microsoft.com/training/fabric) |

### Video Resources

| Resource | Description |
|---|---|
| [Microsoft Fabric YouTube Channel](https://www.youtube.com/@MicrosoftFabric) | Official tutorials and demos |
| FabCon 2025 Keynotes | Announcements and deep dives on new features |
| Guy in a Cube | Community content on Power BI and Fabric |

---

> **Module 02 Complete** — You now understand the native Copilot experience inside the Microsoft Fabric portal, how it differs from GitHub Copilot, and how to use it across all supported workloads.
