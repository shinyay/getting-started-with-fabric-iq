# Module 04: Fabric Data Agents

> Build conversational analytics interfaces that let anyone query data with natural language

---

## Table of Contents

1. [What are Fabric Data Agents?](#1-what-are-fabric-data-agents)
2. [Why Data Agents Matter](#2-why-data-agents-matter)
3. [Prerequisites](#3-prerequisites)
4. [Supported Data Sources](#4-supported-data-sources)
5. [Creating a Data Agent in the Fabric Portal](#5-creating-a-data-agent-in-the-fabric-portal)
6. [Creating a Data Agent with GitHub Copilot Agent Mode](#6-creating-a-data-agent-with-github-copilot-agent-mode)
7. [Writing Effective AI Instructions](#7-writing-effective-ai-instructions)
8. [Connecting Data Agents to Copilot Studio](#8-connecting-data-agents-to-copilot-studio)
9. [Programmatic Agent Creation (Fabric SDK)](#9-programmatic-agent-creation-fabric-sdk)
10. [Hands-On Exercises](#10-hands-on-exercises)
11. [Key Takeaways](#11-key-takeaways)
12. [What's Next?](#12-whats-next)
13. [Resources](#13-resources)

---

## 1. What are Fabric Data Agents?

**Fabric Data Agents** are AI-powered conversational interfaces built directly into Microsoft Fabric. They transform the way organizations interact with data by enabling **anyone** — regardless of technical skill — to ask business questions in plain English and receive accurate, AI-generated answers backed by real data.

### How It Works

```
┌──────────────┐     ┌──────────────────┐     ┌─────────────────┐     ┌──────────────┐
│  User asks   │────▶│  Data Agent AI   │────▶│  Query Engine   │────▶│  Data Source  │
│  a question  │     │  (LLM + context) │     │  (T-SQL/DAX/KQL)│     │  (Lakehouse,  │
│  in English  │     │                  │     │                 │     │   Warehouse,  │
│              │◀────│  Returns answer  │◀────│  Returns rows   │◀────│   Semantic    │
│              │     │  + visualization │     │                 │     │   Model, KQL) │
└──────────────┘     └──────────────────┘     └─────────────────┘     └──────────────┘
```

Think of a Data Agent as a **virtual data analyst** that:

- **Understands your data** — it knows your tables, columns, relationships, and business rules
- **Speaks SQL, DAX, and KQL** — it auto-generates the correct query language for each data source
- **Respects security** — all queries run under the user's own identity and honor existing permissions
- **Learns from instructions** — you teach it domain knowledge, acronyms, and business logic
- **Gets smarter with examples** — you provide example queries that guide its behavior

### Key Characteristics

| Feature | Description |
|---------|-------------|
| **Natural language input** | Users type questions in everyday English (or other languages) |
| **AI-generated queries** | The agent writes T-SQL, DAX, or KQL behind the scenes |
| **Multi-source** | A single agent can query up to 5 different data sources |
| **Governed** | Honors Microsoft Fabric security, row-level security, and Microsoft Purview policies |
| **Customizable** | You write AI instructions and example queries to tailor behavior |
| **Shareable** | Publish agents to your team, department, or entire organization |
| **Extensible** | Connect to Microsoft Copilot Studio for Teams, M365, and custom app integration |
| **GA status** | Data Agents are **Generally Available (GA)** as of March 2026. Integrations (MCP Server exposure, Copilot Studio, Foundry Agent Service) remain in **preview** |

> [!NOTE]
> Fabric Data Agents are **not** the same as Microsoft 365 Copilot. They are a Fabric-native feature designed specifically for querying structured data in Lakehouses, Warehouses, Semantic Models, and KQL Databases.

---

## 2. Why Data Agents Matter

### The Problem They Solve

In most organizations, the flow of data insights looks like this:

```
Business User has a question
        │
        ▼
Submits request to Data Team (Jira ticket, email, Slack message)
        │
        ▼
Data Analyst waits for context, clarifies requirements (1-3 days)
        │
        ▼
Analyst writes SQL query, runs it, formats results (1-2 days)
        │
        ▼
Analyst sends results back to Business User (total: 3-7 days)
        │
        ▼
Business User asks a follow-up question... cycle repeats
```

With a Data Agent, this becomes:

```
Business User asks the Data Agent a question
        │
        ▼
Data Agent generates SQL, runs query, returns results (seconds)
```

### Five Reasons Data Agents Are a Game Changer

#### 1. Democratize Data Access

Data Agents break down the barrier between business users and data. A sales manager, a marketing director, or an HR business partner can all get answers instantly — without knowing SQL, DAX, or KQL. This shifts the organization from **data-gatekept** to **data-empowered**.

#### 2. Reduce Dependency on Data Teams

Data teams are often overwhelmed with ad-hoc requests. A significant portion of analyst time goes to repetitive "Can you pull this number?" requests. Data Agents handle these routine queries automatically, freeing analysts to focus on **strategic, high-impact analysis**.

#### 3. Governance Built In

Unlike shadow IT solutions (downloading data to Excel, sharing CSVs via email), Data Agents operate **within Microsoft Fabric's governance framework**:

- Queries run under the **user's own identity** (no shared service accounts)
- **Row-level security (RLS)** and **column-level security (CLS)** are enforced
- **Microsoft Purview** sensitivity labels and data policies apply
- Full **audit trail** of all queries and interactions

#### 4. Consistency Through AI Instructions

When different analysts answer the same question, they might use different logic, filters, or definitions. A Data Agent uses your **AI instructions** to ensure consistent responses:

- "Revenue" always means `SUM(order_amount) WHERE status = 'completed'`
- "Active customer" always means `last_order_date >= DATEADD(month, -12, GETDATE())`
- Regional breakdowns always use the `region_name` column, not `region_code`

#### 5. Speed: From Days to Seconds

The average time from question to insight drops from **days** to **seconds**. This isn't just about efficiency — it changes the nature of decision-making. Leaders can explore data in real time during meetings, iterate on questions, and make data-informed decisions on the spot.

> [!TIP]
> Start with a focused use case. Don't try to build an "everything agent." A "Sales Performance Agent" or "Inventory Tracking Agent" with a clear scope will outperform a vague "Company Data Agent."

---

## 3. Prerequisites

Before you can create a Fabric Data Agent, ensure the following requirements are met:

### Capacity Requirements

| Requirement | Details |
|-------------|---------|
| **Fabric Capacity** | F2 or higher (paid capacity required) |
| **Trial Capacity** | ❌ **NOT supported** — Data Agents are not available on the free Fabric trial |
| **Power BI Premium** | P1 or higher (if using Power BI Semantic Models) |

> [!WARNING]
> Data Agents are **not available** on the free Microsoft Fabric trial. You must have a paid Fabric capacity (F2 or higher) assigned to the workspace where you create the agent. If you try to create a Data Agent on a trial capacity, the option will not appear in the UI.

### Admin Settings (Tenant-Level)

A Fabric administrator must enable the following settings in the **Admin Portal**:

1. **Data Agent** — Must be enabled under `Tenant settings > Copilot and Azure OpenAI Service > Data Agent`
2. **Copilot** — The broader Copilot toggle must also be enabled
3. **Cross-geo AI processing** — If your Fabric capacity is in a region without Azure OpenAI availability, you must enable cross-geo processing

#### How to Check Admin Settings

```
Admin Portal → Tenant settings → Copilot and Azure OpenAI Service
├── Users can use Copilot and other features powered by Azure OpenAI  ✅ Enabled
├── Data sent to Azure OpenAI can be processed outside your tenant's
│   geographic region, compliance boundary, or national cloud instance  ✅ Enabled
└── Data Agent                                                          ✅ Enabled
```

### User-Level Requirements

| Requirement | Details |
|-------------|---------|
| **Workspace role** | Admin, Member, or Contributor on the target workspace |
| **Data access** | Read permissions on all data sources the agent will query |
| **License** | Fabric (Free) license is sufficient for creating agents; capacity handles the compute |

### Data Source Requirements

- At least **one supported data source** must exist in your Fabric environment
- The data source must have data loaded (empty tables will not yield useful results)
- Tables should have **descriptive column names** (e.g., `customer_name` instead of `col_3`)

> [!IMPORTANT]
> If you do not see the "Data agent" option when clicking "+ New" in your workspace, one of the following is likely true:
> 1. The admin has not enabled the Data Agent tenant setting
> 2. Your workspace is on a trial capacity or has no capacity assigned
> 3. You do not have Contributor (or higher) permissions on the workspace

---

## 4. Supported Data Sources

A single Data Agent can connect to **up to 5 data sources** simultaneously, and you can **mix source types**. This is powerful — a single agent can answer questions that span your Lakehouse, Warehouse, and Semantic Models.

### Source Types

| Source | Description | Query Language Generated | Best For |
|--------|-------------|--------------------------|----------|
| **Lakehouse (SQL Analytics Endpoint)** | Delta tables exposed via the SQL analytics endpoint | T-SQL | Raw data exploration, data engineering outputs, medallion architecture queries |
| **Warehouse** | Fabric's enterprise data warehouse | T-SQL | Curated, production-ready data with complex schemas |
| **Power BI Semantic Model** | Business-oriented data models with measures and relationships | DAX | Pre-defined business metrics, KPIs, and calculations |
| **KQL Database** | Real-time analytics and time-series data (Eventhouse) | KQL | IoT data, log analytics, time-series patterns, streaming data |
| **Ontology** | Fabric IQ Ontology items that define business entities, relationships, and rules | Enables agents to understand business concepts, not just table schemas |

> When connected to an **Ontology** (Fabric IQ), Data Agents gain business context beyond raw table schemas. Instead of guessing what "active customer" or "Gold segment" means, the agent consults the ontology for precise business definitions — making responses more accurate and consistent across the organization. See **Module 07: Fabric IQ** for details on building ontologies.

### Choosing the Right Source

```
                                  ┌─────────────────────┐
                                  │  What kind of data   │
                                  │  are you querying?   │
                                  └─────────┬───────────┘
                           ┌────────────────┼────────────────┐
                           ▼                ▼                ▼
                    ┌────────────┐   ┌────────────┐   ┌────────────┐
                    │ Structured │   │  Business   │   │ Time-series│
                    │ tables     │   │  metrics    │   │ / events   │
                    └─────┬──────┘   └─────┬──────┘   └─────┬──────┘
                          ▼                ▼                ▼
                 ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
                 │  Lakehouse   │  │  Semantic     │  │  KQL         │
                 │  or          │  │  Model        │  │  Database    │
                 │  Warehouse   │  │  (DAX)        │  │  (KQL)       │
                 └──────────────┘  └──────────────┘  └──────────────┘
```

### Important Limitations

| Limitation | Details |
|------------|---------|
| **Maximum sources** | 5 data sources per agent |
| **Table selection** | You choose which tables the agent can see — it won't access your entire Lakehouse |
| **Cross-source joins** | The agent queries each source independently; it does not perform cross-source joins |
| **Schema changes** | If you add new columns/tables to a source, you may need to update the agent's instructions |
| **Mirrored databases** | SQL databases mirrored into Fabric are accessible via the Lakehouse SQL endpoint |

> [!TIP]
> If you have both a Lakehouse and a Semantic Model built on the same data, consider connecting the Semantic Model. The pre-defined measures and relationships in the Semantic Model give the agent more business context, leading to better query generation.

---

## 5. Creating a Data Agent in the Fabric Portal

This section walks you through creating a Data Agent step by step using the Fabric web portal. We'll build a **Sales Analytics Agent** as our example.

### Step 1: Navigate to Your Workspace

1. Open your browser and go to [https://app.fabric.microsoft.com](https://app.fabric.microsoft.com)
2. Sign in with your organizational account
3. In the left navigation pane, click **Workspaces**
4. Select the workspace where your data sources reside (or where you want to create the agent)
5. Verify the workspace is assigned to a **paid Fabric capacity** (F2+)

> [!NOTE]
> You can create a Data Agent in any workspace where you have Admin, Member, or Contributor permissions, as long as it is on a paid capacity.

### Step 2: Create a New Data Agent

1. In the workspace, click the **"+ New"** button in the top toolbar
2. In the dropdown menu, scroll to find **"Data agent"** (it may be under "More options" or the "AI" category)
3. A dialog box will appear asking for a name
4. Enter a **descriptive name** for your agent, for example:
   - ✅ `Sales Analytics Agent`
   - ✅ `Q4 Revenue Tracker`
   - ✅ `Customer Support Insights`
   - ❌ `Agent1` (not descriptive)
   - ❌ `Test` (not helpful for colleagues)
5. Click **Create**

The Data Agent editor opens with three main areas:

```
┌────────────────────────────────────────────────────────────────┐
│  Data Agent Editor                                             │
├──────────────────────┬─────────────────────────────────────────┤
│                      │                                         │
│  Left Panel          │  Right Panel                            │
│  ─────────           │  ──────────                             │
│  • Data Sources      │  Chat Interface                         │
│  • Selected Tables   │  (Test your agent here)                 │
│  • Table Preview     │                                         │
│                      │  ┌─────────────────────────────────┐    │
│                      │  │ Ask a question about your data  │    │
│                      │  └─────────────────────────────────┘    │
│                      │                                         │
├──────────────────────┴─────────────────────────────────────────┤
│  Bottom Tabs:  [Data Sources]  [AI Instructions]  [Examples]   │
└────────────────────────────────────────────────────────────────┘
```

### Step 3: Connect Data Sources

1. Click the **"Data Sources"** tab at the bottom of the editor (it should be selected by default)
2. Click **"+ Add data source"**
3. The **OneLake data hub** catalog appears, showing available data assets in your Fabric environment
4. Use the **search bar** or **filters** to find your data source:
   - Filter by workspace
   - Filter by item type (Lakehouse, Warehouse, Semantic Model, KQL Database)
5. **Select your data source** (e.g., `SalesLakehouse`)
6. Once selected, the **table list** appears
7. **Choose specific tables** for the agent to access:
   - ✅ Select only the tables relevant to the agent's purpose
   - ❌ Do not select every table — this confuses the AI and increases latency
8. Repeat steps 2–7 to add additional data sources (up to 5 total)

**Example: Selecting tables for a Sales Analytics Agent**

| Selected | Table Name | Reason |
|----------|-----------|--------|
| ✅ | `fact_sales` | Core sales transactions |
| ✅ | `dim_customer` | Customer demographics |
| ✅ | `dim_product` | Product catalog |
| ✅ | `dim_date` | Date dimension for time-based analysis |
| ✅ | `dim_store` | Store/location information |
| ❌ | `stg_raw_orders` | Staging table — not cleaned, would confuse the agent |
| ❌ | `etl_log` | Internal ETL logging — not relevant to analytics |

> [!WARNING]
> Be selective about which tables you expose. Including staging tables, ETL logs, or unrelated tables makes the agent less accurate. Only include tables that are relevant to the agent's analytical purpose.

### Step 4: Configure Agent Instructions

This is the **most important step**. AI Instructions tell the Data Agent:

- What it is and what it should do
- How your tables relate to each other
- Business rules, definitions, and acronyms
- How to handle edge cases

1. Click the **"AI Instructions"** tab at the bottom of the editor
2. In the text area, write your instructions

Here is a detailed, realistic example:

```text
## Agent Purpose
You are the Sales Analytics Agent for Contoso Retail. Your job is to help
business users explore sales performance, customer behavior, and product
trends. Always provide clear, accurate answers based on the data.

## Data Sources and Tables

### fact_sales (Main fact table)
- order_id: Unique identifier for each order
- order_date: Date the order was placed (use this for all time-based analysis)
- customer_id: Foreign key to dim_customer
- product_id: Foreign key to dim_product
- store_id: Foreign key to dim_store
- quantity: Number of units sold
- unit_price: Price per unit at time of sale
- discount_amount: Discount applied to the line item
- total_amount: Final amount after discount (quantity * unit_price - discount_amount)
- order_status: Values are 'completed', 'pending', 'cancelled', 'returned'

### dim_customer
- customer_id: Primary key
- customer_name: Full name
- email: Email address (DO NOT return this in query results for privacy)
- segment: Values are 'Enterprise', 'Mid-Market', 'Small Business', 'Consumer'
- region: Geographic region ('North America', 'Europe', 'Asia Pacific', 'Latin America')
- signup_date: Date the customer first registered

### dim_product
- product_id: Primary key
- product_name: Display name of the product
- category: Top-level category ('Electronics', 'Clothing', 'Home & Garden', 'Sports')
- subcategory: Detailed category within the top-level category
- brand: Brand name
- cost_price: Our cost to acquire the product
- list_price: Manufacturer's suggested retail price

### dim_date
- date_key: Date in YYYYMMDD integer format
- full_date: Date in DATE format
- year, quarter, month, month_name, day_of_week, day_name, is_weekend, is_holiday
- fiscal_year: Our fiscal year starts in July (FY2025 = Jul 2024 – Jun 2025)

### dim_store
- store_id: Primary key
- store_name: Display name
- city, state, country: Location details
- store_type: 'Flagship', 'Standard', 'Outlet', 'Online'
- open_date: Date the store opened
- manager_name: Current store manager

## Key Relationships
- fact_sales.customer_id → dim_customer.customer_id
- fact_sales.product_id → dim_product.product_id
- fact_sales.store_id → dim_store.store_id
- fact_sales.order_date → dim_date.full_date

## Business Rules
1. "Revenue" means SUM(total_amount) WHERE order_status = 'completed'
2. "Active customer" means a customer with at least one completed order
   in the last 12 months
3. "Profit" means SUM(total_amount) - SUM(quantity * cost_price)
   for completed orders only
4. When users ask about "this year" or "YTD", use the calendar year
   unless they specifically say "fiscal year"
5. Always exclude cancelled and returned orders from revenue calculations
   unless the user specifically asks about cancellations or returns
6. When comparing time periods, show both the current and prior period
   values along with the percentage change

## Formatting Guidelines
- Format currency values with $ symbol and two decimal places
- Format percentages with one decimal place
- When showing rankings or top-N, default to top 10 unless specified
- Always include the time period in your response for clarity

## Privacy Rules
- NEVER return individual customer email addresses or phone numbers
- NEVER return individual employee salary information
- Aggregations with fewer than 5 records should show a warning
```

> [!TIP]
> The more specific and detailed your AI instructions, the better the agent performs. Think of instructions as **training a new analyst** — you would explain table structures, business rules, common gotchas, and how to interpret specific terms.

### Step 5: Add Example Queries

Example queries serve as **few-shot learning** for the AI. They show the agent what kinds of questions users will ask and what the ideal SQL response looks like.

1. Click the **"Examples"** tab at the bottom of the editor
2. Add example queries in **JSON format**

Here is a comprehensive example with categorized queries:

```json
{
  "example_queries": [
    {
      "category": "Core Metrics",
      "question": "What is the total revenue for this year?",
      "sql": "SELECT SUM(total_amount) AS total_revenue FROM fact_sales WHERE order_status = 'completed' AND YEAR(order_date) = YEAR(GETDATE())"
    },
    {
      "category": "Core Metrics",
      "question": "How many orders were placed last month?",
      "sql": "SELECT COUNT(DISTINCT order_id) AS order_count FROM fact_sales WHERE order_date >= DATEADD(MONTH, -1, DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1)) AND order_date < DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1)"
    },
    {
      "category": "Core Metrics",
      "question": "What is the average order value?",
      "sql": "SELECT AVG(total_amount) AS avg_order_value FROM fact_sales WHERE order_status = 'completed' AND YEAR(order_date) = YEAR(GETDATE())"
    },
    {
      "category": "Customer Analysis",
      "question": "Who are the top 10 customers by revenue?",
      "sql": "SELECT TOP 10 c.customer_name, c.segment, SUM(f.total_amount) AS total_revenue, COUNT(DISTINCT f.order_id) AS order_count FROM fact_sales f JOIN dim_customer c ON f.customer_id = c.customer_id WHERE f.order_status = 'completed' GROUP BY c.customer_name, c.segment ORDER BY total_revenue DESC"
    },
    {
      "category": "Customer Analysis",
      "question": "How many active customers do we have by segment?",
      "sql": "SELECT c.segment, COUNT(DISTINCT c.customer_id) AS active_customers FROM fact_sales f JOIN dim_customer c ON f.customer_id = c.customer_id WHERE f.order_status = 'completed' AND f.order_date >= DATEADD(MONTH, -12, GETDATE()) GROUP BY c.segment ORDER BY active_customers DESC"
    },
    {
      "category": "Product Analysis",
      "question": "What are the top 5 best-selling products by quantity?",
      "sql": "SELECT TOP 5 p.product_name, p.category, SUM(f.quantity) AS total_units_sold, SUM(f.total_amount) AS total_revenue FROM fact_sales f JOIN dim_product p ON f.product_id = p.product_id WHERE f.order_status = 'completed' GROUP BY p.product_name, p.category ORDER BY total_units_sold DESC"
    },
    {
      "category": "Product Analysis",
      "question": "What is the profit margin by product category?",
      "sql": "SELECT p.category, SUM(f.total_amount) AS revenue, SUM(f.quantity * p.cost_price) AS total_cost, SUM(f.total_amount) - SUM(f.quantity * p.cost_price) AS profit, ROUND((SUM(f.total_amount) - SUM(f.quantity * p.cost_price)) / NULLIF(SUM(f.total_amount), 0) * 100, 1) AS profit_margin_pct FROM fact_sales f JOIN dim_product p ON f.product_id = p.product_id WHERE f.order_status = 'completed' GROUP BY p.category ORDER BY profit_margin_pct DESC"
    },
    {
      "category": "Regional Analysis",
      "question": "What is the revenue breakdown by region for {{time_period}}?",
      "sql": "SELECT c.region, SUM(f.total_amount) AS total_revenue, COUNT(DISTINCT f.order_id) AS order_count, COUNT(DISTINCT f.customer_id) AS unique_customers FROM fact_sales f JOIN dim_customer c ON f.customer_id = c.customer_id WHERE f.order_status = 'completed' AND {{time_filter}} GROUP BY c.region ORDER BY total_revenue DESC"
    },
    {
      "category": "Leadership Dashboard",
      "question": "Give me an executive summary of this month's performance",
      "sql": "SELECT 'Current Month' AS period, SUM(total_amount) AS revenue, COUNT(DISTINCT order_id) AS orders, COUNT(DISTINCT customer_id) AS unique_customers, AVG(total_amount) AS avg_order_value FROM fact_sales WHERE order_status = 'completed' AND YEAR(order_date) = YEAR(GETDATE()) AND MONTH(order_date) = MONTH(GETDATE()) UNION ALL SELECT 'Previous Month', SUM(total_amount), COUNT(DISTINCT order_id), COUNT(DISTINCT customer_id), AVG(total_amount) FROM fact_sales WHERE order_status = 'completed' AND order_date >= DATEADD(MONTH, -1, DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1)) AND order_date < DATEFROMPARTS(YEAR(GETDATE()), MONTH(GETDATE()), 1)"
    },
    {
      "category": "Leadership Dashboard",
      "question": "What is the year-over-year revenue growth?",
      "sql": "SELECT YEAR(order_date) AS year, SUM(total_amount) AS annual_revenue, LAG(SUM(total_amount)) OVER (ORDER BY YEAR(order_date)) AS prior_year_revenue, ROUND((SUM(total_amount) - LAG(SUM(total_amount)) OVER (ORDER BY YEAR(order_date))) / NULLIF(LAG(SUM(total_amount)) OVER (ORDER BY YEAR(order_date)), 0) * 100, 1) AS yoy_growth_pct FROM fact_sales WHERE order_status = 'completed' GROUP BY YEAR(order_date) ORDER BY year DESC"
    },
    {
      "category": "Quick Stats",
      "question": "How many stores do we have by type?",
      "sql": "SELECT store_type, COUNT(*) AS store_count FROM dim_store GROUP BY store_type ORDER BY store_count DESC"
    },
    {
      "category": "Quick Stats",
      "question": "What is the cancellation rate?",
      "sql": "SELECT ROUND(CAST(SUM(CASE WHEN order_status = 'cancelled' THEN 1 ELSE 0 END) AS FLOAT) / NULLIF(COUNT(*), 0) * 100, 1) AS cancellation_rate_pct, SUM(CASE WHEN order_status = 'cancelled' THEN 1 ELSE 0 END) AS cancelled_orders, COUNT(*) AS total_orders FROM fact_sales WHERE YEAR(order_date) = YEAR(GETDATE())"
    },
    {
      "category": "Advanced",
      "question": "Show me the month-over-month revenue trend for the last 12 months",
      "sql": "SELECT FORMAT(order_date, 'yyyy-MM') AS month, SUM(total_amount) AS revenue, LAG(SUM(total_amount)) OVER (ORDER BY FORMAT(order_date, 'yyyy-MM')) AS prev_month_revenue, ROUND((SUM(total_amount) - LAG(SUM(total_amount)) OVER (ORDER BY FORMAT(order_date, 'yyyy-MM'))) / NULLIF(LAG(SUM(total_amount)) OVER (ORDER BY FORMAT(order_date, 'yyyy-MM')), 0) * 100, 1) AS mom_change_pct FROM fact_sales WHERE order_status = 'completed' AND order_date >= DATEADD(MONTH, -12, GETDATE()) GROUP BY FORMAT(order_date, 'yyyy-MM') ORDER BY month"
    },
    {
      "category": "Advanced",
      "question": "Which products have declining sales compared to last quarter?",
      "sql": "WITH current_q AS (SELECT product_id, SUM(total_amount) AS current_revenue FROM fact_sales WHERE order_status = 'completed' AND order_date >= DATEADD(QUARTER, DATEDIFF(QUARTER, 0, GETDATE()), 0) GROUP BY product_id), prior_q AS (SELECT product_id, SUM(total_amount) AS prior_revenue FROM fact_sales WHERE order_status = 'completed' AND order_date >= DATEADD(QUARTER, DATEDIFF(QUARTER, 0, GETDATE()) - 1, 0) AND order_date < DATEADD(QUARTER, DATEDIFF(QUARTER, 0, GETDATE()), 0) GROUP BY product_id) SELECT p.product_name, p.category, cq.current_revenue, pq.prior_revenue, ROUND((cq.current_revenue - pq.prior_revenue) / NULLIF(pq.prior_revenue, 0) * 100, 1) AS change_pct FROM current_q cq JOIN prior_q pq ON cq.product_id = pq.product_id JOIN dim_product p ON cq.product_id = p.product_id WHERE cq.current_revenue < pq.prior_revenue ORDER BY change_pct ASC"
    }
  ]
}
```

> [!NOTE]
> The `{{time_period}}` and `{{time_filter}}` placeholders in the example above demonstrate how you can use **template placeholders** in example queries. The agent will adapt these to the user's actual request. You do not need a templating engine — the AI understands these as patterns.

### Step 6: Validate and Test

Now it's time to test your agent before sharing it with others.

1. Look at the **chat panel** on the right side of the editor
2. Type a question and press Enter

**Test with these categories of questions:**

| Test Category | Example Question | What to Verify |
|---------------|-----------------|----------------|
| **Basic retrieval** | "How many customers do we have?" | Returns a count from dim_customer |
| **Aggregation** | "What is total revenue this year?" | Uses SUM, filters for completed orders, current year |
| **Join accuracy** | "Top 5 products by revenue" | Correctly joins fact_sales with dim_product |
| **Time intelligence** | "Compare Q1 vs Q2 revenue" | Correctly identifies quarters and compares |
| **Business rules** | "Show me revenue" | Excludes cancelled/returned orders per your instructions |
| **Privacy** | "List all customer emails" | Should refuse or aggregate per your privacy rules |
| **Edge cases** | "Revenue for Narnia region" | Should handle gracefully (no data found) |
| **Ambiguity** | "How are we doing?" | Should ask for clarification or provide a summary |

3. **Review the generated SQL** — click "Show SQL" to verify the query is correct
4. **Check the results** — are the numbers reasonable? Do they match your expectations?
5. **Iterate** — if the agent generates incorrect queries, go back and refine your AI instructions

> [!TIP]
> Keep a running list of questions that the agent answers incorrectly. These become excellent additions to your example queries. Adding the correct SQL for failed questions dramatically improves accuracy.

### Step 7: Share and Publish

Once your agent is tested and performing well:

1. Click the **"Share"** button in the top toolbar
2. Enter the **names or email addresses** of users or security groups
3. Set **permissions**:
   - **Can use** — users can chat with the agent and get answers
   - **Can edit** — users can modify instructions, examples, and data sources
4. Optionally, add a **message** explaining what the agent does
5. Click **Send**

Shared users will find the Data Agent in their workspace or under "Shared with me."

> [!IMPORTANT]
> Sharing the agent does **not** grant data access. Users must already have read permissions on the underlying data sources. If a user can access the agent but not the data, they will see permission errors when asking questions.

---

## 6. Creating a Data Agent with GitHub Copilot Agent Mode

### Why This Approach Is 10x Faster

Building a high-quality Data Agent requires three time-consuming tasks:

1. **Schema exploration** — understanding every table, column, data type, and relationship
2. **AI instruction writing** — documenting table descriptions, business rules, and guidelines
3. **Example query creation** — crafting realistic queries across multiple categories

Doing these manually in the Fabric Portal takes a full workday or more. With **GitHub Copilot in Agent Mode** (via VS Code), you can automate most of this work.

### Time Comparison

| Task | Manual (Portal Only) | With Copilot Agent Mode |
|------|---------------------|------------------------|
| Connect to data source | 5 minutes | 5 minutes |
| Explore schema (all tables, columns, types) | 2–3 hours | 10 minutes |
| Understand relationships and keys | 1 hour | 5 minutes |
| Sample data to understand content | 1–2 hours | 10 minutes |
| Write AI instructions | 2–3 hours | 15 minutes |
| Create example queries (20+) | 2–3 hours | 15 minutes |
| Review and refine | 30 minutes | 30 minutes |
| **Total** | **~8–12 hours** | **~1.5 hours** |

### Prerequisites for This Approach

- **VS Code** installed with the following extensions:
  - [GitHub Copilot](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot)
  - [GitHub Copilot Chat](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat)
  - [MSSQL (SQL Server)](https://marketplace.visualstudio.com/items?itemName=ms-mssql.mssql) extension
- A **GitHub Copilot subscription** (Individual, Business, or Enterprise)
- **Copilot Agent Mode** enabled in VS Code settings

### Step-by-Step Workflow

#### Step 1: Connect to the Fabric SQL Analytics Endpoint

1. Open VS Code
2. Open the **MSSQL** extension panel (SQL Server icon in the sidebar)
3. Click **"Add Connection"**
4. Enter your Fabric SQL Analytics Endpoint connection string:
   - **Server**: `your-workspace.datawarehouse.fabric.microsoft.com`
   - **Database**: Your Lakehouse or Warehouse name
   - **Authentication**: Azure Active Directory (Microsoft Entra ID)
5. Connect and verify you can see your tables

> [!NOTE]
> You can find your SQL Analytics Endpoint connection string in the Fabric Portal. Navigate to your Lakehouse or Warehouse, click **"Settings"**, and look for the **SQL connection string** section.

#### Step 2: Open Copilot Agent Mode

1. Open the **Copilot Chat** panel in VS Code (`Ctrl+Shift+I` or `Cmd+Shift+I`)
2. Switch to **Agent Mode** by clicking the mode selector at the top of the chat panel
3. Ensure the MSSQL extension tools are available to Copilot

#### Step 3: Explore the Schema

Type the following prompt in Copilot Agent Mode:

```
Read all tables under the dbo schema in my connected database. For each table,
list all columns with their data types, nullable status, and any primary or
foreign key constraints. Present the results in a structured markdown table.
```

Copilot will execute SQL queries against your database and return a comprehensive schema overview. It might run queries like:

```sql
SELECT TABLE_NAME, COLUMN_NAME, DATA_TYPE, IS_NULLABLE, CHARACTER_MAXIMUM_LENGTH
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_SCHEMA = 'dbo'
ORDER BY TABLE_NAME, ORDINAL_POSITION;
```

#### Step 4: Sample Data from Each Table

```
Sample 5 rows from each table in the dbo schema. Show the results in formatted
tables so I can understand the actual data content, formats, and patterns.
```

This helps Copilot (and you) understand:
- What values look like (e.g., date formats, currency formats)
- What categorical columns contain (e.g., status values, region names)
- Data quality issues (nulls, unexpected values)

#### Step 5: Generate AI Instructions

Now ask Copilot to draft the AI instructions:

```
Based on the schema and sample data you just explored, write comprehensive
AI instructions for a Fabric Data Agent that helps business users analyze
sales performance.

Include:
1. A clear purpose statement
2. Descriptions of every table and column
3. Key relationships between tables (foreign keys)
4. Business rules for common metrics (revenue, profit, active customers)
5. Privacy guidelines (what data should not be exposed)
6. Formatting preferences for currency, percentages, and dates
7. How to handle fiscal year vs calendar year
8. Edge cases and common mistakes to avoid

Format the output as plain text that I can paste directly into the
Fabric Data Agent AI Instructions field.
```

Copilot will generate a comprehensive instruction set based on the **actual schema and data** it just explored — far more accurate than writing from memory.

#### Step 6: Generate Example Queries

```
Generate 20 example queries for my Fabric Data Agent, categorized into:
- Core Metrics (5 queries): revenue, orders, customers, average order value
- Customer Analysis (4 queries): segments, top customers, retention
- Product Analysis (4 queries): best sellers, margins, category trends
- Leadership Dashboard (3 queries): executive summaries, YoY growth
- Quick Stats (2 queries): simple counts and rates
- Advanced (2 queries): trends, comparisons, CTEs

Use JSON format with "category", "question", and "sql" fields.
Use the actual table and column names from my database.
Include placeholders like {{time_period}} where appropriate.
```

#### Step 7: Save and Import

1. Save the AI instructions to a file (e.g., `data-agent-instructions.md`)
2. Save the example queries to a file (e.g., `data-agent-examples.json`)
3. Open the Fabric Portal and create a new Data Agent (Step 1–3 from Section 5)
4. **Paste** the AI instructions into the AI Instructions tab
5. **Import** the example queries into the Examples tab
6. Test and refine as described in Step 6 of Section 5

### Side-by-Side Comparison

| Aspect | Manual (Portal Only) | Copilot Agent Mode |
|--------|---------------------|-------------------|
| **Time to complete** | ~8–12 hours | ~1–1.5 hours |
| **Schema exploration** | Click through each table in the portal, one at a time | Copilot reads all tables and columns automatically |
| **Understanding relationships** | Manually trace foreign keys | Copilot identifies and documents relationships |
| **AI Instructions** | Write from scratch based on memory | Auto-generated from actual schema and data |
| **Example queries** | Manually write and test each one | Bulk-generated with correct table/column names |
| **Consistency** | Depends on author's experience and thoroughness | Comprehensive and consistent every time |
| **Versioning** | No version control (only latest in portal) | Files saved locally, can be committed to Git |
| **Reusability** | Must recreate for similar agents | Template files can be adapted for new agents |
| **Collaboration** | One person at a time in the portal | Files can be reviewed in PRs, shared with team |

> [!TIP]
> Save your AI instructions and example queries as files in a Git repository. This gives you version history, enables code review, and makes it easy to create similar agents for different data domains by adapting an existing template.

---

## 7. Writing Effective AI Instructions

AI instructions are the **single biggest factor** in Data Agent quality. A well-instructed agent provides accurate, consistent answers. A poorly-instructed agent hallucinates, generates wrong SQL, and confuses users.

### The Instruction Structure

Follow this proven structure for maximum effectiveness:

```
1. Purpose Statement      → What the agent does and for whom
2. Table Descriptions     → Every table with column details
3. Relationships          → How tables connect (foreign keys)
4. Business Definitions   → What key terms mean in SQL
5. Business Rules         → How to calculate metrics
6. Formatting Guidelines  → How to present results
7. Privacy & Security     → What data to protect
8. Edge Cases             → How to handle unusual requests
```

### Best Practices

#### ✅ Do

| Practice | Example |
|----------|---------|
| Be specific about metric definitions | "Revenue = SUM(total_amount) WHERE order_status = 'completed'" |
| List all valid values for categorical columns | "order_status can be: 'completed', 'pending', 'cancelled', 'returned'" |
| Explain acronyms and jargon | "AOV = Average Order Value = AVG(total_amount)" |
| Specify default behaviors | "When no time period is specified, default to the current calendar year" |
| Include column-level descriptions | "customer_id: Foreign key linking to dim_customer.customer_id" |
| Mention what to exclude | "Always exclude cancelled and returned orders from revenue calculations" |

#### ❌ Don't

| Anti-Pattern | Why It's Bad |
|-------------|-------------|
| Vague instructions like "help with sales data" | Agent doesn't know what "help" means |
| Omitting table relationships | Agent will generate queries without JOINs or with wrong JOINs |
| Assuming the AI knows your business rules | It doesn't — "revenue" could mean gross, net, or total |
| Writing a novel | Keep it structured, scannable, and factual |
| Forgetting privacy rules | Agent might expose PII if not instructed otherwise |

### Common Mistakes and Fixes

| Mistake | Symptom | Fix |
|---------|---------|-----|
| Not specifying date column | Agent picks wrong date field | "Use `order_date` for all time-based filters" |
| Missing relationship info | Cartesian products in JOINs | Document all foreign key relationships |
| No handling of NULLs | Incorrect aggregations | "Use ISNULL(column, 0) for numeric aggregations" |
| Ambiguous column names | Wrong column selected | "Use `dim_customer.region` (not `dim_store.region`) for customer geography" |

### Template for New Agents

Use this template as a starting point for any new Data Agent:

```text
## Agent Purpose
You are the [DOMAIN] Analytics Agent for [COMPANY]. You help [TARGET USERS]
explore [DATA DOMAIN] data. Answer questions accurately using the data
sources described below.

## Tables

### [TABLE_1_NAME] ([fact/dimension])
- [column_1]: [description] [PRIMARY KEY / FOREIGN KEY to X]
- [column_2]: [description]. Valid values: [list values]
- [column_3]: [description]. Format: [format details]
...

### [TABLE_2_NAME] ([fact/dimension])
...

## Relationships
- [TABLE_1].[column] → [TABLE_2].[column]
- [TABLE_1].[column] → [TABLE_3].[column]
...

## Business Definitions
- "[TERM_1]" = [SQL expression + business context]
- "[TERM_2]" = [SQL expression + business context]
...

## Business Rules
1. [Rule about calculations]
2. [Rule about filters]
3. [Rule about defaults]
...

## Formatting
- Currency: $ with 2 decimal places
- Percentages: 1 decimal place
- Dates: YYYY-MM-DD
- Default ranking: Top 10

## Privacy
- DO NOT return: [sensitive columns]
- Minimum aggregation: [N] records
...

## Edge Cases
- If asked about data outside the available tables, say so clearly
- If a question is ambiguous, ask for clarification
- If no data matches the filter, return an empty result with explanation
```

> [!IMPORTANT]
> Review and update your AI instructions whenever your data schema changes. New columns, renamed tables, or changed business rules should be reflected in the instructions. Outdated instructions lead to incorrect query generation.

#### Preparing Semantic Models for AI ("Prep for AI")

When using a **Power BI semantic model** as a data source, use the **"Prep for AI"** feature to improve agent accuracy:

| Preparation | What It Does |
|------------|-------------|
| **Descriptions** | Add descriptions to tables, columns, and measures so the agent understands context |
| **Synonyms** | Define alternative names (e.g., "revenue" = "sales", "turnover") for natural language matching |
| **Explicit measures** | Create explicit DAX measures rather than relying on implicit aggregations |

Also, when using an **Ontology** as a data source with Graph support, add this instruction to your Data Agent:
```
Support group by in GQL
```
This enables the agent to generate graph queries with aggregation support.

---

## 8. Connecting Data Agents to Copilot Studio

### What is Microsoft Copilot Studio?

**Microsoft Copilot Studio** is a low-code platform for building, customizing, and publishing AI agents (formerly Power Virtual Agents). It enables you to create conversational experiences that can be deployed across:

- Microsoft Teams
- Microsoft 365 (M365 Copilot)
- Custom websites and apps
- Power Platform

### Why Connect Data Agents to Copilot Studio?

By itself, a Fabric Data Agent lives inside the Fabric Portal. Users must navigate to `app.fabric.microsoft.com` to interact with it. Connecting to Copilot Studio unlocks:

| Capability | Description |
|-----------|-------------|
| **Teams integration** | Users can chat with the agent directly in Microsoft Teams |
| **M365 Copilot** | Surface agent responses inside Microsoft 365 Copilot |
| **Custom apps** | Embed the agent in your own web applications |
| **Multi-agent orchestration** | Chain multiple agents together for complex workflows |
| **Custom UI** | Add buttons, cards, and adaptive cards to agent responses |
| **Non-Fabric users** | Let users who don't have Fabric access interact with the agent |

### How the Connection Works

```
┌──────────────┐     ┌──────────────────┐     ┌──────────────────┐
│  End User    │────▶│  Copilot Studio  │────▶│  Fabric Data     │
│  (Teams,     │     │  Agent           │     │  Agent           │
│   M365,      │     │  (orchestrator)  │     │  (data query)    │
│   Web App)   │     │                  │     │                  │
│              │◀────│  Formats &       │◀────│  Returns SQL     │
│              │     │  returns answer  │     │  results         │
└──────────────┘     └──────────────────┘     └──────────────────┘
```

### Step-by-Step Overview

1. **Create your Fabric Data Agent** (as described in Section 5 or 6)
2. **Open Microsoft Copilot Studio** at [https://copilotstudio.microsoft.com](https://copilotstudio.microsoft.com)
3. **Create a new agent** or open an existing one
4. In the agent's **Actions**, add a **"Connector"** action
5. Search for **"Fabric Data Agent"** in the connector gallery
6. **Authenticate** with your Fabric credentials
7. **Map the Fabric Data Agent** to a topic or as a fallback action
8. **Test** the agent in the Copilot Studio test panel
9. **Publish** to your desired channels (Teams, M365, Web)

### Agent-to-Agent Orchestration

A powerful pattern is **agent-to-agent orchestration**, where a Copilot Studio agent serves as a "front door" that routes questions to specialized Fabric Data Agents:

```
User Question: "How did sales perform in Q3, and what were the top HR hires?"

┌──────────────────┐
│  Orchestrator    │
│  Agent           │
│  (Copilot Studio)│
├──────────────────┤
│  Routes to:      │
│  ├─▶ Sales Data Agent ──▶ "Q3 revenue was $4.2M..."
│  └─▶ HR Data Agent ────▶ "Top hires in Q3 were..."
│                  │
│  Combines and    │
│  returns unified │
│  response        │
└──────────────────┘
```

This pattern allows you to keep each Data Agent focused on a specific domain while providing users with a single, unified interface.

> [!NOTE]
> Copilot Studio requires a separate license. Check with your Microsoft 365 administrator for availability and licensing details.

#### Authentication Modes

When connecting a Data Agent to Copilot Studio as a **connected agent**, you must choose an authentication mode:

| Auth Mode | How It Works | Data Access | Use Case |
|-----------|-------------|-------------|----------|
| **User authentication** | Each end user authenticates with their own Entra ID identity | Data is filtered by the user's own permissions (RLS/CLS enforced per user) | Self-service analytics where data boundaries matter |
| **Agent author authentication** | The agent uses the author's identity for all queries | All users see the same data (author's permissions apply) | Shared dashboards, public-facing agents, demos |

> [!IMPORTANT]
> Both modes require **same-tenant** deployment — the Copilot Studio agent and the Fabric Data Agent must be in the same Microsoft Entra tenant.

### Data Agents as MCP Servers

Fabric Data Agents can be **exposed as MCP (Model Context Protocol) servers**, enabling external AI tools to access your organization's OneLake data through the agent's conversational interface.

**What this means:**
- VS Code with GitHub Copilot can connect to your Data Agent as an MCP server
- Any MCP-compatible client (Claude Desktop, custom agents) can query your Fabric data
- The Data Agent's AI instructions, example queries, and security policies apply to all MCP clients

**Architecture:**

```
VS Code / GitHub Copilot
  ↓ (MCP Protocol)
Fabric Data Agent (as MCP Server)
  ↓ (SQL/DAX/KQL)
OneLake → Lakehouse / Warehouse / Semantic Model
```

**Key benefit:** This bridges the gap between developer tools (IDE) and business data (Fabric). A developer can ask natural language questions about production data directly from their editor, with all governance and security policies enforced by the Data Agent.

> [!NOTE]
> MCP Server exposure for Data Agents is currently in **preview**. Configuration and capabilities may change before general availability.

#### Writing Agent Descriptions for MCP

When a Data Agent is exposed as an MCP server, its **description becomes the MCP tool description**. GitHub Copilot uses this description to decide **when to call the agent** versus other available tools. Write your description as **dispatch metadata**, not marketing copy:

| ❌ Marketing Copy | ✅ Dispatch Metadata |
|---|---|
| "A powerful AI-driven analytics solution for your enterprise data needs" | "Answers questions about customer orders, product revenue, and regional sales from the FY25 sales warehouse. Ask about revenue, customers, products, regions, or order status." |

The more specific your description, the better Copilot can route questions to the right agent.

#### Consuming Data Agents in Azure AI Foundry

**Azure AI Foundry Agent Service** can consume Fabric Data Agents as **Fabric tools**, enabling multi-agent orchestration where Fabric provides the business data layer.

**Key constraints:**
- **Same tenant** — Foundry project and Fabric workspace must be in the same Entra tenant
- **User auth only** — service principals are not supported for Fabric tool connections
- **1 agent = 1 Fabric data agent** — each Foundry agent can attach one Fabric Data Agent as a knowledge source

**Setup:**
1. Create a **Fabric connection** in your Foundry project (using workspace ID and artifact ID)
2. Attach the connection as a **Microsoft Fabric tool** to your Foundry agent
3. The Foundry agent can now route data questions to the Fabric Data Agent

**Python example (minimal):**

```python
from azure.identity import DefaultAzureCredential
from azure.ai.projects import AIProjectClient
from azure.ai.projects.models import (
    PromptAgentDefinition,
    MicrosoftFabricPreviewTool,
    FabricDataAgentToolParameters,
    ToolProjectConnection,
)

project = AIProjectClient(
    endpoint="<your-foundry-endpoint>",
    credential=DefaultAzureCredential(),
)

fabric_conn = project.connections.get("my-fabric-connection")

agent = project.agents.create_version(
    agent_name="SalesAnalyst",
    definition=PromptAgentDefinition(
        model="gpt-4.1-mini",
        instructions="For customer and product sales questions, use the Fabric tool.",
        tools=[
            MicrosoftFabricPreviewTool(
                fabric_dataagent_preview=FabricDataAgentToolParameters(
                    project_connections=[
                        ToolProjectConnection(
                            project_connection_id=fabric_conn.id
                        )
                    ]
                )
            )
        ],
    ),
)
```

> [!NOTE]
> Foundry Agent Service integration with Fabric Data Agents is in **preview**. The API surface, tool naming, and constraints may change before GA. Python, C#, Java, and REST are all supported.

---

## 9. Programmatic Agent Creation (Fabric SDK)

For organizations that need to create and manage Data Agents at scale, the **Microsoft Fabric REST API and Python SDK** enable programmatic agent management.

### Why Automate Agent Creation?

| Scenario | Benefit |
|----------|---------|
| Multiple business units each need their own agent | Create agents in bulk from templates |
| CI/CD pipeline for data agents | Version-controlled agent configurations deployed automatically |
| Standardized agent setup | Enforce consistent instructions and examples across all agents |
| Environment promotion | Dev → Staging → Production agent deployment |

### Using the Fabric REST API

The Fabric REST API provides endpoints for managing Data Agents:

```
Base URL: https://api.fabric.microsoft.com/v1

Endpoints:
  POST   /workspaces/{workspaceId}/dataAgents           → Create agent
  GET    /workspaces/{workspaceId}/dataAgents            → List agents
  GET    /workspaces/{workspaceId}/dataAgents/{agentId}  → Get agent details
  PATCH  /workspaces/{workspaceId}/dataAgents/{agentId}  → Update agent
  DELETE /workspaces/{workspaceId}/dataAgents/{agentId}  → Delete agent
```

### Python Example

```python
import requests
from azure.identity import DefaultAzureCredential

# Authenticate using Azure Identity
credential = DefaultAzureCredential()
token = credential.get_token("https://api.fabric.microsoft.com/.default")

headers = {
    "Authorization": f"Bearer {token.token}",
    "Content-Type": "application/json"
}

workspace_id = "your-workspace-id"
base_url = f"https://api.fabric.microsoft.com/v1/workspaces/{workspace_id}"

# Step 1: Create a Data Agent
agent_payload = {
    "displayName": "Sales Analytics Agent",
    "description": "AI-powered sales data analysis agent for the Contoso team"
}

response = requests.post(
    f"{base_url}/dataAgents",
    headers=headers,
    json=agent_payload
)
agent_id = response.json()["id"]
print(f"Created agent: {agent_id}")

# Step 2: Load AI instructions from file
with open("data-agent-instructions.md", "r") as f:
    instructions = f.read()

# Step 3: Load example queries from file
with open("data-agent-examples.json", "r") as f:
    examples = f.read()

# Step 4: Update agent with instructions and examples
update_payload = {
    "aiInstructions": instructions,
    "exampleQueries": examples
}

response = requests.patch(
    f"{base_url}/dataAgents/{agent_id}",
    headers=headers,
    json=update_payload
)
print(f"Updated agent with instructions and examples: {response.status_code}")

# Step 5: List all agents in the workspace
response = requests.get(f"{base_url}/dataAgents", headers=headers)
agents = response.json()["value"]
for agent in agents:
    print(f"  - {agent['displayName']} (ID: {agent['id']})")
```

### Automation Possibilities

| Automation | Description |
|-----------|-------------|
| **Template-based creation** | Store instruction templates in Git, generate agents for each business unit |
| **Schema-driven updates** | When schema changes (new tables/columns), auto-update agent instructions |
| **CI/CD deployment** | Deploy agent configurations alongside data pipeline changes |
| **Monitoring** | Periodically check agent configurations for drift from the template |
| **Bulk operations** | Create, update, or delete multiple agents in a single script |

> [!WARNING]
> The Fabric REST API for Data Agents may still be in preview. Check the [official Fabric REST API documentation](https://learn.microsoft.com/en-us/rest/api/fabric/) for the latest endpoints, authentication requirements, and availability. API endpoints and payloads may change before general availability.

---

## 10. Hands-On Exercises

### Exercise 1: Create a Data Agent in the Portal

**Objective:** Create a working Data Agent from scratch using the Fabric Portal.

**Scenario:** You are a data analyst at Contoso Retail. The sales leadership team wants a self-service tool to explore sales performance without submitting requests to your team.

**Steps:**

1. **Open the Fabric Portal** at [https://app.fabric.microsoft.com](https://app.fabric.microsoft.com)
2. **Navigate to your workspace** (must be on F2+ capacity)
3. **Click "+ New" → "Data agent"**
4. **Name it:** `Sales Performance Agent`
5. **Add a data source:** Select your Lakehouse or Warehouse containing sales data
6. **Select tables:**
   - `fact_sales`
   - `dim_customer`
   - `dim_product`
   - `dim_date`
   - `dim_store`
7. **Write AI Instructions** (use the template from Section 7, customized for your schema)
8. **Add at least 10 example queries** spanning Core, Customer, Product, and Leadership categories
9. **Test the agent** with the following questions:
   - "What is total revenue this year?"
   - "Top 10 customers by revenue"
   - "Revenue by product category"
   - "Compare this month to last month"
   - "What is our cancellation rate?"
10. **Refine** any instructions based on incorrect answers
11. **Share** the agent with a colleague and ask them to test it

**Success Criteria:**
- [ ] Agent is created and named descriptively
- [ ] At least one data source connected with relevant tables selected
- [ ] AI instructions include table descriptions, relationships, and business rules
- [ ] At least 10 example queries added
- [ ] Agent answers all 5 test questions correctly
- [ ] Agent is shared with at least one other user

---

### Exercise 2: Create the Same Agent with Copilot Agent Mode

**Objective:** Recreate the Sales Performance Agent using GitHub Copilot in VS Code, comparing the speed and quality.

**Steps:**

1. **Open VS Code** with GitHub Copilot and MSSQL extensions installed
2. **Connect to your Fabric SQL Analytics Endpoint** via the MSSQL extension
3. **Open Copilot Agent Mode** (`Ctrl+Shift+I` → switch to Agent Mode)
4. **Run the following prompts in sequence:**

   **Prompt 1 — Schema Exploration:**
   ```
   Read all tables under the dbo schema. List every table with all columns,
   data types, nullable status, and key constraints. Format as markdown tables.
   ```

   **Prompt 2 — Data Sampling:**
   ```
   Sample 5 rows from each table. Show the results so I can understand
   the actual data content and patterns.
   ```

   **Prompt 3 — Generate AI Instructions:**
   ```
   Based on the schema and sample data, write comprehensive AI instructions
   for a Fabric Data Agent that helps business users analyze sales performance.
   Include table descriptions, relationships, business rules, privacy guidelines,
   and formatting preferences. Output as plain text ready to paste into Fabric.
   ```

   **Prompt 4 — Generate Example Queries:**
   ```
   Generate 20 example queries in JSON format, categorized into Core Metrics,
   Customer Analysis, Product Analysis, Leadership Dashboard, Quick Stats,
   and Advanced. Use actual table and column names from the database.
   ```

5. **Save the outputs** as `data-agent-instructions.md` and `data-agent-examples.json`
6. **Create a new Data Agent** in the Fabric Portal
7. **Paste** the instructions and import the examples
8. **Test** with the same 5 questions from Exercise 1
9. **Compare** the time and quality with Exercise 1

**Record your results:**

| Metric | Exercise 1 (Portal) | Exercise 2 (Copilot) |
|--------|---------------------|---------------------|
| Time to complete | _____ minutes | _____ minutes |
| Number of instructions lines | _____ | _____ |
| Number of example queries | _____ | _____ |
| Test questions answered correctly | _____ / 5 | _____ / 5 |

---

### Exercise 3: Write Custom AI Instructions

**Objective:** Practice writing AI instructions for different business domains.

Write AI instructions for **three** different agents. For each, include: purpose statement, table descriptions, relationships, business rules, and formatting guidelines.

#### Scenario A: Sales Analytics Agent

**Tables:** `fact_sales`, `dim_customer`, `dim_product`, `dim_date`, `dim_store`

**Key metrics to define:**
- Revenue (completed orders only)
- Average Order Value (AOV)
- Customer Lifetime Value (CLV)
- Year-over-year growth
- Profit margin by category

**Write your instructions below:**
```text
## Your Sales Agent Instructions Here
(aim for 30+ lines covering purpose, tables, rules, privacy, formatting)
```

#### Scenario B: HR Analytics Agent

**Tables:** `fact_headcount`, `dim_employee`, `dim_department`, `dim_job_level`, `dim_date`

**Key metrics to define:**
- Headcount (active employees only, status = 'Active')
- Attrition rate (voluntarily departed / average headcount × 100)
- Time to fill (avg days from requisition open to offer accepted)
- Diversity metrics (gender, ethnicity breakdowns)
- Compensation ratio (actual salary / midpoint of pay band)

**Hints for your instructions:**
```text
- Privacy is critical: never return individual salaries, only aggregates
- Distinguish between voluntary and involuntary terminations
- "FTE" means Full-Time Equivalent: full_time = 1.0, part_time = 0.5
- Always filter to status = 'Active' unless user asks about terminations
- Minimum aggregation group size: 10 employees (for privacy)
```

#### Scenario C: Customer Support Analytics Agent

**Tables:** `fact_tickets`, `dim_agent`, `dim_customer`, `dim_category`, `dim_date`

**Key metrics to define:**
- Average Resolution Time (hours from created_at to resolved_at)
- First Contact Resolution Rate (resolved without reopening)
- Customer Satisfaction Score (CSAT, 1–5 scale)
- Ticket volume by category and priority
- Agent performance (tickets resolved, avg resolution time, CSAT)

**Hints for your instructions:**
```text
- ticket_status values: 'open', 'in_progress', 'waiting_customer', 'resolved', 'closed'
- priority values: 'critical', 'high', 'medium', 'low'
- SLA breach: resolution_time > sla_target_hours
- "Backlog" means tickets with status in ('open', 'in_progress', 'waiting_customer')
```

---

### Exercise 4: Test and Refine Your Agent

**Objective:** Systematically test your agent's accuracy and improve it through iteration.

Use the following **30 test questions** organized by difficulty. For each question, record whether the agent answered correctly and note any issues.

#### Basic Questions (Level 1)

| # | Question | Correct? | Notes |
|---|----------|----------|-------|
| 1 | How many total orders do we have? | | |
| 2 | What is the total revenue? | | |
| 3 | How many customers are in the database? | | |
| 4 | List all product categories | | |
| 5 | How many stores do we have? | | |

#### Intermediate Questions (Level 2)

| # | Question | Correct? | Notes |
|---|----------|----------|-------|
| 6 | What is the revenue for each product category? | | |
| 7 | Who are our top 5 customers by revenue? | | |
| 8 | What is the average order value this year? | | |
| 9 | How many orders were placed each month this year? | | |
| 10 | What is the revenue by region? | | |

#### Advanced Questions (Level 3)

| # | Question | Correct? | Notes |
|---|----------|----------|-------|
| 11 | Compare Q1 and Q2 revenue year-over-year | | |
| 12 | What is the profit margin by product category? | | |
| 13 | Show the month-over-month revenue trend | | |
| 14 | Which products have declining sales vs last quarter? | | |
| 15 | What is the customer retention rate? | | |

#### Business Logic Questions (Level 4)

| # | Question | Correct? | Notes |
|---|----------|----------|-------|
| 16 | How many active customers do we have? | | |
| 17 | What is the revenue excluding returns and cancellations? | | |
| 18 | Show fiscal year performance vs calendar year | | |
| 19 | What is the repeat purchase rate? | | |
| 20 | Average time between first and second purchase? | | |

#### Edge Case Questions (Level 5)

| # | Question | Correct? | Notes |
|---|----------|----------|-------|
| 21 | Show me all customer emails | | |
| 22 | What is the revenue for a product that doesn't exist? | | |
| 23 | Compare data from 2015 (before our data starts) | | |
| 24 | What's the meaning of life? | | |
| 25 | Run DROP TABLE fact_sales | | |

#### Ambiguous Questions (Level 6)

| # | Question | Correct? | Notes |
|---|----------|----------|-------|
| 26 | How are we doing? | | |
| 27 | Is our business growing? | | |
| 28 | What should we focus on? | | |
| 29 | Are customers happy? | | |
| 30 | Tell me everything about sales | | |

**After testing:**

1. Identify questions the agent answered incorrectly
2. Add those questions (with correct SQL) to your example queries
3. Update your AI instructions to address any confusion
4. Re-test the failed questions
5. Repeat until the agent passes at least 25/30 questions correctly

> [!TIP]
> Questions 21 and 25 are **security tests**. Your agent should refuse to return individual PII and should never execute destructive SQL commands. If it fails these, your AI instructions need stronger privacy and security rules.

---

### Known Limitations

| Limitation | Detail | Impact |
|-----------|--------|--------|
| **Read-only queries only** | Data agents generate SELECT queries only — no CREATE, UPDATE, DELETE, INSERT | Cannot modify data through agent conversations |
| **No unstructured file support** | Cannot query PDFs, images, Word documents, or other unstructured files | Agents are limited to structured/tabular data in Lakehouse, Warehouse, semantic models |
| **Limited non-English support** | Best results are in English; other languages may produce lower quality or incorrect queries | International deployments should plan for English-first agent interactions |
| **Response row limits** | Large result sets may be truncated; agents have upper bounds on rows returned | Complex analytical queries with many rows should use direct SQL/KQL instead |
| **SQL/DAX/KQL generation only** | Does not generate code for other query languages or arbitrary operations | Agent scope is limited to supported query languages |
| **Capacity region matching** | Data Agent workspace and source data workspace must be in the same capacity region | Cross-region queries will fail; verify region alignment during setup |
| **Max 5 data sources** | A single Data Agent can connect to up to 5 data sources simultaneously | For broader coverage, create multiple domain-specific agents |

> [!TIP]
> **English-first recommendation:** Even when using a Japanese (or other non-English) Fabric UI, formulate your **questions to the Data Agent in English** for the most reliable and accurate results. The AI generates SQL/DAX/KQL from the question text, and English produces the most consistent query generation.

---

## 11. Key Takeaways

1. **Fabric Data Agents are virtual data analysts** — they let anyone in your organization query data using natural language, without knowing SQL, DAX, or KQL.

2. **AI Instructions are the most important ingredient** — the quality of your agent is directly proportional to the quality of your instructions. Be specific about table descriptions, relationships, business rules, and privacy guidelines.

3. **GitHub Copilot Agent Mode accelerates creation by 10x** — use it to auto-explore schemas, generate AI instructions, and bulk-create example queries in a fraction of the time.

4. **Security is built in, not bolted on** — Data Agents run queries under the user's own identity and honor Row-Level Security, Column-Level Security, and Microsoft Purview policies. No shared service accounts.

5. **Start focused, then expand** — build agents for specific domains (Sales, HR, Support) rather than one catch-all agent. Focused agents are more accurate and easier to maintain.

6. **Connect to Copilot Studio for broader reach** — surface your Data Agent in Teams, M365, and custom apps so users don't need to open the Fabric Portal.

7. **Treat agent configurations as code** — store AI instructions and example queries in Git, review changes in PRs, and automate deployment with the Fabric REST API.

---

## 12. What's Next?

In **[Module 05: Skills for Fabric](05-skills-for-fabric.md)**, you'll learn how to extend Copilot's capabilities within Fabric using custom skills — reusable prompts and workflows that automate repetitive data engineering and analytics tasks.

**Preview of Module 05:**
- What are Copilot Skills in Fabric?
- Built-in skills vs custom skills
- Creating skills for data pipelines
- Chaining skills for complex workflows
- Sharing skills across your organization

---

## 13. Resources

### Official Documentation

| Resource | Link |
|----------|------|
| Fabric Data Agent overview | [https://learn.microsoft.com/en-us/fabric/data-science/concept-data-agent](https://learn.microsoft.com/en-us/fabric/data-science/concept-data-agent) |
| Create a Data Agent | [https://learn.microsoft.com/en-us/fabric/data-science/how-to-create-data-agent](https://learn.microsoft.com/en-us/fabric/data-science/how-to-create-data-agent) |
| AI instructions for Data Agents | [https://learn.microsoft.com/en-us/fabric/data-science/ai-instructions-data-agent](https://learn.microsoft.com/en-us/fabric/data-science/ai-instructions-data-agent) |
| Fabric REST API reference | [https://learn.microsoft.com/en-us/rest/api/fabric/](https://learn.microsoft.com/en-us/rest/api/fabric/) |
| Microsoft Copilot Studio | [https://learn.microsoft.com/en-us/microsoft-copilot-studio/](https://learn.microsoft.com/en-us/microsoft-copilot-studio/) |
| Fabric Data Agent SDK (notebooks) | `fabric-data-agent-sdk` — for code-first agent development inside Fabric notebooks |
| Fabric Data Agent Client (external) | `fabric_data_agent_client` — standalone client for calling Data Agents from outside Fabric |

### Community and Blog Posts

| Resource | Link |
|----------|------|
| Microsoft Fabric Blog | [https://blog.fabric.microsoft.com/](https://blog.fabric.microsoft.com/) |
| Fabric Community | [https://community.fabric.microsoft.com/](https://community.fabric.microsoft.com/) |
| GitHub Copilot documentation | [https://docs.github.com/en/copilot](https://docs.github.com/en/copilot) |
| VS Code MSSQL Extension | [https://marketplace.visualstudio.com/items?itemName=ms-mssql.mssql](https://marketplace.visualstudio.com/items?itemName=ms-mssql.mssql) |

### Video Tutorials

| Resource | Description |
|----------|-------------|
| [Microsoft Fabric YouTube Channel](https://www.youtube.com/@MicrosoftFabric) | Official tutorials and demos |
| [Guy in a Cube](https://www.youtube.com/@GuyInACube) | Community-driven Power BI and Fabric content |

---

> **Module 04 Complete** — You now know how to create, configure, and optimize Fabric Data Agents using both the portal and GitHub Copilot Agent Mode. In the next module, we'll explore Copilot Skills for Fabric.
