# Module 01: Microsoft Fabric Overview

> Your complete guide to understanding the unified analytics platform

---

## 1. What is Microsoft Fabric?

**Microsoft Fabric** is a unified, end-to-end **Software-as-a-Service (SaaS)** analytics platform developed by Microsoft. It became **Generally Available (GA) in November 2023** during the Microsoft Ignite conference, marking a major shift in how organizations approach data analytics.

Before Fabric, organizations typically stitched together multiple disconnected tools — one for data ingestion, another for warehousing, yet another for data science, and so on. Each tool had its own security model, billing, governance, and storage. Microsoft Fabric eliminates this fragmentation by bringing everything under a single roof.

### Core Characteristics

| Characteristic | Description |
|---|---|
| **Platform Type** | Unified SaaS analytics platform |
| **GA Date** | November 2023 |
| **Built On** | Power BI, Azure Synapse Analytics, Azure Data Factory |
| **Billing** | Single, unified billing model (Capacity Units) |
| **Governance** | Centralized governance and compliance across all workloads |
| **Security** | Unified security model with role-based access control |
| **Storage** | OneLake — single logical data lake for the entire organization |

### What Problems Does Fabric Solve?

1. **Tool sprawl** — No more managing 5–10 separate analytics products
2. **Data silos** — All workloads share the same underlying data in OneLake
3. **Governance gaps** — One security and compliance model across everything
4. **Cost complexity** — Single billing model instead of per-service metering
5. **Integration friction** — Native integration between all workloads (no custom connectors needed)
6. **Skill barriers** — Personas from SQL developers to data scientists to business analysts all work in one platform

> [!NOTE]
> Microsoft Fabric is **not** a rebranding of Azure Synapse Analytics. While it incorporates Synapse technologies, Fabric is a fundamentally new SaaS-first platform with its own architecture, billing, and user experience. Azure Synapse Analytics continues to exist as a separate PaaS offering.

### The Five Pillars of Fabric

Fabric covers the entire analytics lifecycle through five key capabilities:

```
 ┌──────────────────────────────────────────────────────────────┐
 │                   Microsoft Fabric                           │
 │                                                              │
 │  ┌────────────┐  ┌────────────┐  ┌────────────────────────┐ │
 │  │   Data      │  │   Data     │  │   Data                 │ │
 │  │ Engineering │  │ Warehousing│  │   Science              │ │
 │  └────────────┘  └────────────┘  └────────────────────────┘ │
 │  ┌────────────┐  ┌──────────────────────────────────────┐   │
 │  │ Real-Time  │  │   Business Intelligence              │   │
 │  │ Analytics  │  │   (Power BI)                         │   │
 │  └────────────┘  └──────────────────────────────────────┘   │
 └──────────────────────────────────────────────────────────────┘
```

---

## 2. OneLake: The Foundation

OneLake is the **single, unified storage layer** that underpins the entire Microsoft Fabric platform. Think of it as **"OneDrive for data"** — just as OneDrive provides a single place for all your files, OneLake provides a single place for all your organization's analytics data.

### Why OneLake Matters

In traditional architectures, each analytics tool maintains its own storage. This leads to data duplication, inconsistent governance, and spiraling storage costs. OneLake solves this by providing:

| Feature | Description |
|---|---|
| **Single copy of data** | All Fabric workloads (Lakehouse, Warehouse, Eventhouse, Power BI) read from the same underlying data |
| **Open formats** | Data is stored in **Delta Lake** (default) and **Apache Parquet** format — no proprietary lock-in |
| **Automatic provisioning** | Every Fabric tenant gets exactly one OneLake — it is provisioned automatically |
| **Hierarchical namespace** | Organized as Tenant → Workspace → Item (Lakehouse/Warehouse) → Tables/Files |
| **Governance inheritance** | Security policies applied at the OneLake level flow down to all workloads automatically |

### OneLake Shortcuts

**Shortcuts** are one of the most powerful features of OneLake. A shortcut is a **virtual reference** (symbolic link) to data stored in an external location. Instead of copying data into OneLake, you create a shortcut that points to the external data — and all Fabric workloads can read it as if it were native OneLake data.

Supported shortcut targets include:

- **Azure Data Lake Storage Gen2 (ADLS Gen2)**
- **Amazon S3**
- **Google Cloud Storage (GCS)**
- **Dataverse**
- **Other OneLake locations** (cross-workspace shortcuts)

> [!TIP]
> Shortcuts are a game-changer for organizations that already have data in cloud storage. You do NOT need to migrate your data into OneLake to use Fabric — just create shortcuts and start analyzing immediately.

### OneLake Architecture Diagram

```
                     ┌─────────────────────────────────────────┐
                     │            Microsoft Fabric              │
                     │                                          │
  ┌──────────┐       │  ┌──────────┐  ┌──────────┐             │
  │ ADLS     │──────►│  │Lakehouse │  │Warehouse │             │
  │ Gen2     │shortcut│  │  (Spark) │  │ (T-SQL)  │             │
  └──────────┘       │  └─────┬────┘  └─────┬────┘             │
                     │        │              │                  │
  ┌──────────┐       │        ▼              ▼                  │
  │ Amazon   │──────►│  ┌─────────────────────────────────┐    │
  │ S3       │shortcut│  │           OneLake                │    │
  └──────────┘       │  │                                   │    │
                     │  │   ┌─────────────────────────┐    │    │
  ┌──────────┐       │  │   │  Delta Lake / Parquet    │    │    │
  │ Google   │──────►│  │   │  (Open Data Formats)     │    │    │
  │ Cloud    │shortcut│  │   └─────────────────────────┘    │    │
  └──────────┘       │  └─────────────────────────────────┘    │
                     │        │              │                  │
                     │        ▼              ▼                  │
                     │  ┌──────────┐  ┌──────────────┐         │
                     │  │Eventhouse│  │   Power BI   │         │
                     │  │  (KQL)   │  │(Direct Lake) │         │
                     │  └──────────┘  └──────────────┘         │
                     └─────────────────────────────────────────┘
```

### OneLake File Explorer

Microsoft provides a **OneLake file explorer** application that integrates with Windows File Explorer. Once installed, you can browse your OneLake data just like local files on your machine — drag and drop files, create folders, and manage data visually.

---

## 3. Core Workloads and Capabilities (Detailed)

Microsoft Fabric organizes its capabilities into core workloads and cross-cutting capabilities. Each workload is purpose-built for a specific analytics persona and use case, but they all share the same OneLake storage and governance model.

### 3.1 Lakehouse

The **Lakehouse** combines the best of **data lakes** (flexible, schema-on-read, low-cost storage for any data type) with the best of **data warehouses** (ACID transactions, schema enforcement, SQL query performance).

#### Key Characteristics

| Feature | Details |
|---|---|
| **Storage Format** | Delta Lake (Apache Parquet + transaction log) |
| **ACID Transactions** | Full support — concurrent reads/writes are safe |
| **Compute Engines** | Apache Spark (notebooks) AND SQL (T-SQL via SQL Analytics Endpoint) |
| **Languages** | PySpark, Scala, SparkR, SparkSQL, T-SQL |
| **Data Organization** | Tables (managed, Delta format) and Files (unmanaged, any format) |

#### Two Access Paths

The Lakehouse provides two distinct ways to access the same underlying data:

1. **Apache Spark** — Use interactive notebooks to write PySpark, Scala, or R code for complex data engineering and data science workloads. Ideal for:
   - Large-scale data transformations
   - Machine learning model training
   - Exploratory data analysis (EDA)

2. **SQL Analytics Endpoint** — A read-only T-SQL interface that is automatically generated for every Lakehouse. Ideal for:
   - Ad-hoc SQL queries by analysts
   - Connecting Power BI reports
   - Familiar SQL Server experience without managing infrastructure

#### Tables vs Files

```
 Lakehouse
 ├── Tables/                ← Managed (Delta format, auto-schema)
 │   ├── customers          ← Queryable via both Spark and SQL
 │   ├── orders             ← ACID transactions supported
 │   └── products           ← Schema enforced
 │
 └── Files/                 ← Unmanaged (any format)
     ├── raw/               ← Landing zone for raw data
     │   ├── sales.csv
     │   └── logs.json
     └── images/
         └── product_001.png
```

> [!NOTE]
> Data in the **Tables** folder is automatically registered in the metastore and can be queried via SQL. Data in the **Files** folder is unmanaged — you must explicitly load it into a table if you want SQL access.

#### Example: Reading Data in a Lakehouse Notebook

```python
# PySpark — read a Delta table
df = spark.read.format("delta").load("Tables/customers")
df.show(5)

# PySpark — read a CSV from the Files section
df_raw = spark.read.option("header", True).csv("Files/raw/sales.csv")
df_raw.printSchema()

# Write a transformed DataFrame as a managed Delta table
df_raw.write.format("delta").mode("overwrite").saveAsTable("sales_clean")
```

---

### 3.2 Warehouse

The **Warehouse** in Microsoft Fabric is an enterprise-grade, fully managed data warehouse designed for **structured data and BI workloads**. If you come from a SQL Server, Azure SQL, or Azure Synapse SQL Pools background, the Warehouse will feel immediately familiar.

#### Key Characteristics

| Feature | Details |
|---|---|
| **Query Language** | T-SQL (Transact-SQL) |
| **Workload Type** | OLAP (Online Analytical Processing) |
| **Storage** | OneLake (Delta Lake / Parquet format) |
| **DML Support** | Full — INSERT, UPDATE, DELETE, MERGE |
| **Cross-DB Queries** | Query across Lakehouse and Warehouse seamlessly |
| **Indexing** | Automatic — no manual index management needed |

#### When to Choose Warehouse vs Lakehouse

| Criteria | Lakehouse | Warehouse |
|---|---|---|
| **Primary language** | PySpark / Scala / R / SQL | T-SQL |
| **Data types** | Structured + semi-structured + unstructured | Structured (tabular) |
| **DML operations** | Via Spark (SQL endpoint is read-only) | Full T-SQL DML (INSERT/UPDATE/DELETE/MERGE) |
| **Best for** | Data engineering, ML, big data | BI, reporting, ad-hoc analytics |
| **Persona** | Data engineers, data scientists | Data analysts, BI developers |

#### Virtual Data Warehouse

One of the most powerful features is the ability to create **cross-database queries**. You can write a single T-SQL query that joins data from a Lakehouse and a Warehouse — Fabric handles the federation transparently.

```sql
-- Query that joins data across a Lakehouse and a Warehouse
SELECT
    w.customer_id,
    w.customer_name,
    l.total_orders,
    l.lifetime_value
FROM
    my_warehouse.dbo.customers AS w
INNER JOIN
    my_lakehouse.dbo.customer_metrics AS l
ON
    w.customer_id = l.customer_id
WHERE
    l.lifetime_value > 10000;
```

---

### 3.3 Eventhouse

The **Eventhouse** is purpose-built for ingesting, storing, and querying **high-volume, time-series, and event-driven data**. It is powered by the same technology behind Azure Data Explorer.

#### Key Characteristics

| Feature | Details |
|---|---|
| **Query Language** | KQL (Kusto Query Language) |
| **Optimized For** | Time-series data, logs, telemetry, events |
| **Ingestion** | Batch and real-time (streaming) |
| **Scale** | Handles billions of events per day |
| **Components** | KQL Database, KQL Queryset |

#### What is KQL?

**Kusto Query Language (KQL)** is a read-only query language optimized for exploring large volumes of semi-structured and time-series data. It uses a pipe-based syntax that is intuitive and powerful.

```kql
// Find the top 10 error events in the last 24 hours
AppEvents
| where Timestamp > ago(24h)
| where Level == "Error"
| summarize ErrorCount = count() by EventName
| top 10 by ErrorCount desc
| render barchart
```

#### Use Cases

- **IoT telemetry** — sensor readings, device heartbeats
- **Application logs** — structured logging, error tracking
- **Clickstream analytics** — user behavior on websites/apps
- **Security monitoring** — threat detection, anomaly analysis
- **Financial tick data** — high-frequency trading data

> [!TIP]
> If your data has a timestamp column and you need to analyze trends over time (last hour, last 7 days, etc.), Eventhouse is almost certainly the right choice. It is orders of magnitude faster than Lakehouse or Warehouse for temporal queries.

---

### 3.4 SQL Database in Fabric

The **SQL database in Fabric** is a distinct workload purpose-built for **transactional and operational workloads (OLTP)**. Unlike the Warehouse (which is OLAP-oriented for analytics), SQL database is designed for applications that need to insert, update, and delete data at scale — making it the right choice for operational data stores and application backends.

> [!IMPORTANT]
> SQL database in Fabric is **not the same as** the Warehouse. The Warehouse is optimized for analytical queries (OLAP), while SQL database is optimized for transactional workloads (OLTP) — high-concurrency inserts, updates, and deletes that power operational applications.

#### Key Characteristics

| Feature | Details |
|---|---|
| **Engine** | SQL Server engine (familiar T-SQL experience) |
| **Workload Type** | OLTP (Online Transaction Processing) |
| **DML Support** | Full INSERT, UPDATE, DELETE at scale with high concurrency |
| **Storage** | Automatically mirrors data to OneLake for cross-workload analytics |
| **Tooling** | SQL Server Management Studio (SSMS), MSSQL VS Code extension, Azure Data Studio |
| **Connectivity** | Standard SQL Server connection strings (TDS protocol) |

#### SQL Database vs Warehouse vs Lakehouse

| Criteria | SQL Database | Warehouse | Lakehouse |
|---|---|---|---|
| **Workload type** | OLTP (transactional) | OLAP (analytical) | Both (Spark + SQL endpoint) |
| **Primary use** | App backends, operational data | BI, reporting, ad-hoc analytics | Data engineering, ML, big data |
| **DML performance** | High-concurrency writes | Batch-oriented writes | Spark-based writes |
| **OneLake integration** | Auto-mirrors data to OneLake | Native OneLake storage | Native OneLake storage |
| **Query language** | T-SQL | T-SQL | PySpark / Scala / R / SQL |

#### OneLake Mirroring

A key differentiator of SQL database in Fabric is **automatic data mirroring to OneLake**. As data is written to the SQL database, it is continuously replicated to OneLake in Delta Lake format. This means:

- **Operational data** stays in SQL database for low-latency transactional access
- **Analytical workloads** (Lakehouse, Warehouse, Power BI) can read the same data from OneLake without impacting the operational database
- **No ETL pipelines needed** — the mirroring is automatic and near-real-time

#### Use Cases

- **Application backends** — Power web and mobile applications with a transactional database
- **Operational data stores** — Centralized operational data that also feeds analytics
- **Mixed OLTP + analytics** — Run transactional workloads while simultaneously enabling BI reporting via OneLake
- **Microservices data** — Dedicated databases for individual services with unified analytics

---

### 3.5 Data Factory

**Data Factory** in Fabric handles **data integration and orchestration**. It is the evolution of Azure Data Factory, rebuilt for the Fabric SaaS experience.

#### Key Components

| Component | Description |
|---|---|
| **Dataflows Gen2** | No-code/low-code data transformation using a Power Query visual interface |
| **Data Pipelines** | Orchestrate complex ETL/ELT workflows with activities, triggers, and monitoring |
| **Connectors** | 150+ out-of-the-box connectors to databases, SaaS apps, files, APIs |
| **Scheduling** | Time-based and event-based triggers |
| **Monitoring** | Built-in run history, error tracking, and alerts |

#### Dataflows Gen2 vs Data Pipelines

| Aspect | Dataflows Gen2 | Data Pipelines |
|---|---|---|
| **Interface** | Visual / Power Query (M language) | Visual designer + code activities |
| **Skill Level** | No-code / low-code | Low-code / pro-code |
| **Use Case** | Data transformation and cleansing | Workflow orchestration (run dataflows, notebooks, stored procedures in sequence) |
| **Execution** | Runs as a single unit | Orchestrates multiple activities |

#### Example: Data Pipeline Structure

```
Pipeline: daily_etl_pipeline
│
├── Activity 1: Copy Data (from Azure SQL → Lakehouse Files)
├── Activity 2: Run Notebook (data cleansing with PySpark)
├── Activity 3: Run Dataflow Gen2 (dimension table updates)
├── Activity 4: Refresh Semantic Model (Power BI)
└── Activity 5: Send Notification (Teams / Email)
```

---

### 3.6 Real-Time Intelligence

**Real-Time Intelligence** is Fabric's capability for working with **streaming and event-driven data** end-to-end — from ingestion to visualization.

#### Key Components

| Component | Description |
|---|---|
| **Eventstream** | Connect to event sources and route data to destinations. Supports Event Hubs, Kafka, custom apps |
| **Eventhouse** | Store and query real-time data (see section 3.3) |
| **Real-Time Dashboard** | Live, auto-refreshing dashboards with KQL-powered visuals |
| **Activator** | Event-driven actions — trigger alerts, Power Automate flows, or webhooks based on data conditions |

#### Eventstream Sources

Eventstream connects to the following sources for real-time data:

- Azure Event Hubs
- Azure IoT Hub
- Apache Kafka
- Custom applications (via SDKs)
- Amazon Kinesis
- Google Cloud Pub/Sub
- Change Data Capture (CDC) from databases

#### Use Cases

1. **Fraud detection** — Monitor transactions in real-time, flag anomalies instantly
2. **IoT monitoring** — Track device health, trigger alerts on threshold breaches
3. **Live dashboards** — Show real-time KPIs on office screens
4. **Operational intelligence** — Monitor application performance and infrastructure

---

### 3.7 Activator

**Activator** is Fabric's event-driven **monitoring and alerting engine**. It allows you to create rules that continuously monitor data conditions across Fabric workloads and automatically trigger actions when specific thresholds or patterns are detected.

#### Key Characteristics

| Feature | Details |
|---|---|
| **Purpose** | Automated monitoring, alerting, and action triggering |
| **Rule Engine** | Define conditions on data streams, Power BI measures, or Eventhouse queries |
| **Triggers** | Threshold violations, trend changes, anomaly detection |
| **Actions** | Send emails, post Teams notifications, trigger Power Automate flows |
| **Data Sources** | Eventhouse, Power BI semantic models, Eventstream, Real-Time Dashboard |

#### How Activator Works

```
  Data Source          Activator Rule            Action
  ┌──────────┐     ┌──────────────────┐     ┌──────────────┐
  │Eventhouse│────►│ IF temperature   │────►│ Send Teams   │
  │Power BI  │     │ > 100°F for 5min │     │ notification │
  │Eventstream│    └──────────────────┘     │ Trigger Flow │
  └──────────┘                              └──────────────┘
```

#### Use Cases

- **Business threshold alerts** — Notify when sales drop below targets or inventory runs low
- **Operational monitoring** — Alert when system metrics exceed safe operating ranges
- **IoT alerting** — Trigger maintenance workflows when sensor readings indicate equipment issues
- **Compliance monitoring** — Automated notifications when data conditions violate regulatory thresholds

---

### 3.8 Power BI (Integrated)

**Power BI** is Microsoft's business intelligence platform and is **deeply integrated** into Fabric. In fact, Power BI was the original foundation upon which Fabric was built — every Fabric workspace is also a Power BI workspace.

#### Key Concepts

| Concept | Description |
|---|---|
| **Semantic Model** | Formerly called "datasets" — a reusable data model with relationships, measures, and hierarchies |
| **DAX** | Data Analysis Expressions — the formula language for creating measures and calculated columns |
| **Reports** | Interactive visualizations built on semantic models |
| **Dashboards** | Pinned tiles from multiple reports on a single canvas |
| **Paginated Reports** | Pixel-perfect, print-ready reports (invoices, financial statements) |

#### Direct Lake Mode

**Direct Lake** is a groundbreaking connectivity mode unique to Fabric. It allows Power BI to query Delta Lake files in OneLake **directly** — without importing the data into memory and without the performance overhead of DirectQuery.

| Mode | How It Works | Pros | Cons |
|---|---|---|---|
| **Import** | Copies data into Power BI's in-memory engine | Fastest query performance | Data becomes stale; large memory usage |
| **DirectQuery** | Sends queries to the source in real-time | Always fresh data | Slower queries; source must be online |
| **Direct Lake** | Reads Delta/Parquet files directly from OneLake | Near-import speed + always fresh data | Only available in Fabric |

> [!NOTE]
> Direct Lake mode is one of the biggest advantages of using Power BI within Fabric vs standalone Power BI. It gives you the performance of Import mode with the freshness of DirectQuery — the best of both worlds.

#### Example DAX Measure

```dax
Total Revenue =
SUMX(
    Sales,
    Sales[Quantity] * Sales[UnitPrice]
)
```

---

### 3.9 API for GraphQL

Microsoft Fabric includes a built-in **GraphQL API layer** that exposes Fabric data sources through a unified, standards-based API. This enables application developers and AI agents to query Fabric data without writing direct SQL or KQL — using a single, discoverable GraphQL endpoint instead.

#### Key Characteristics

| Feature | Details |
|---|---|
| **Protocol** | GraphQL (standard query language for APIs) |
| **Supported Sources** | Lakehouse SQL endpoint, Warehouse, SQL database, mirrored databases |
| **Authentication** | Fabric permissions via SSO/UPN or service principal |
| **Schema** | Auto-generated from underlying data sources; supports customization |
| **Discovery** | GraphQL introspection enables auto-discovery of available data |

#### Why GraphQL in Fabric?

Traditional data access requires developers to know specific connection strings, SQL dialects, and database schemas. The GraphQL API abstracts this complexity:

| Traditional Approach | GraphQL API Approach |
|---|---|
| Connect directly to each data source | Single GraphQL endpoint for all sources |
| Write SQL/KQL specific to each engine | Write GraphQL queries (source-agnostic) |
| Manage separate credentials per source | Unified Fabric authentication |
| Manual schema discovery | GraphQL introspection for auto-discovery |

#### Use Cases

- **AI-accessible data layers** — AI agents and LLMs can discover and query Fabric data through GraphQL introspection, enabling natural language to data workflows
- **Custom application development** — Build web and mobile apps that query Fabric data without direct database connections
- **Agent data access** — Provide AI agents with a structured, permission-controlled API to access enterprise data
- **Unified data access** — Expose multiple Fabric workloads through a single API endpoint for simplified integration

#### Example GraphQL Query

```graphql
query {
  customers(filter: { region: { eq: "West" } }) {
    items {
      customerId
      customerName
      totalOrders
      lifetimeValue
    }
  }
}
```

---

## 4. Architecture Diagram

The following diagram shows how all Fabric components fit together, from external data sources through ingestion, storage, compute, and visualization:

```
  ┌─────────────────────────────────────────────────────────────┐
  │                   External Data Sources                      │
  │   ┌──────┐ ┌──────┐ ┌──────┐ ┌───────┐ ┌──────┐ ┌───────┐│
  │   │Azure │ │ AWS  │ │ GCP  │ │On-Prem│ │ SaaS │ │ IoT   ││
  │   │ SQL  │ │  S3  │ │ GCS  │ │  DBs  │ │ Apps │ │Devices││
  │   └──┬───┘ └──┬───┘ └──┬───┘ └───┬───┘ └──┬───┘ └───┬───┘│
  └──────┼────────┼────────┼─────────┼────────┼─────────┼─────┘
         │        │        │         │        │         │
         ▼        ▼        ▼         ▼        ▼         ▼
  ┌─────────────────────────────────────────────────────────────┐
  │              Ingestion & Orchestration Layer                 │
  │                                                              │
  │  ┌────────────────┐  ┌────────────────┐  ┌───────────────┐  │
  │  │  Data Factory   │  │  Eventstream   │  │   Shortcuts   │  │
  │  │  (Pipelines &   │  │  (Real-Time    │  │   (Virtual    │  │
  │  │   Dataflows)    │  │   Ingestion)   │  │  References)  │  │
  │  └───────┬────────┘  └───────┬────────┘  └───────┬───────┘  │
  └──────────┼───────────────────┼───────────────────┼──────────┘
             │                   │                   │
             ▼                   ▼                   ▼
  ┌─────────────────────────────────────────────────────────────┐
  │                        OneLake                               │
  │              (Unified Storage Layer)                          │
  │           Delta Lake  /  Apache Parquet                       │
  │                                                              │
  │  ┌─────────────────────────────────────────────────────────┐ │
  │  │                  Compute Engines                         │ │
  │  │                                                          │ │
  │  │  ┌───────────┐  ┌───────────┐  ┌────────────────────┐  │ │
  │  │  │ Lakehouse │  │ Warehouse │  │    Eventhouse      │  │ │
  │  │  │           │  │           │  │                    │  │ │
  │  │  │  Apache   │  │   T-SQL   │  │  Kusto Query      │  │ │
  │  │  │  Spark    │  │  Engine   │  │  Language (KQL)    │  │ │
  │  │  │  +        │  │           │  │                    │  │ │
  │  │  │  SQL      │  │  OLAP /   │  │  Time-Series /    │  │ │
  │  │  │  Endpoint │  │  BI       │  │  Event Analytics   │  │ │
  │  │  └───────────┘  └───────────┘  └────────────────────┘  │ │
  │  │                                                          │ │
  │  │  ┌───────────┐  ┌───────────────────────────────────┐   │ │
  │  │  │    SQL    │  │          Activator                │   │ │
  │  │  │ Database  │  │    (Event-Driven Monitoring       │   │ │
  │  │  │  (OLTP)   │  │     & Alerting Engine)            │   │ │
  │  │  └───────────┘  └───────────────────────────────────┘   │ │
  │  └─────────────────────────────────────────────────────────┘ │
  └──────────────────────────────┬──────────────────────────────┘
                                 │
                                 ▼
  ┌─────────────────────────────────────────────────────────────┐
  │              Serving & Visualization Layer                   │
  │                                                              │
  │  ┌─────────────┐  ┌──────────────┐  ┌────────────────────┐  │
  │  │  Reports &  │  │   Semantic   │  │  Real-Time         │  │
  │  │ Dashboards  │  │    Models    │  │  Dashboards        │  │
  │  │             │  │ (Direct Lake)│  │  (KQL-powered)     │  │
  │  └─────────────┘  └──────────────┘  └────────────────────┘  │
  │                                                              │
  │  ┌─────────────────────────────────────────────────────────┐ │
  │  │                   GraphQL API                            │ │
  │  │   (Unified API Layer for Apps, AI Agents, and Services) │ │
  │  └─────────────────────────────────────────────────────────┘ │
  └─────────────────────────────────────────────────────────────┘
```

### Item Definition APIs

Fabric items — including notebooks, data pipelines, semantic models, and more — can be **exported and imported as code** through JSON-based item definitions. This enables **Infrastructure as Code (IaC)** patterns for Fabric resources.

| Capability | Description |
|---|---|
| **Export** | Extract any Fabric item's definition as a JSON document |
| **Import** | Create or update Fabric items programmatically from JSON definitions |
| **CRUD Operations** | Full programmatic create, read, update, and delete of Fabric items via REST APIs |
| **Git Integration** | Foundation for storing Fabric item definitions in Git repositories |
| **CI/CD** | Enable automated deployment pipelines that promote items across dev → test → production |

> [!NOTE]
> Item Definition APIs are the foundation for Fabric's Git integration and deployment pipelines. By representing items as code, teams can apply the same version control, code review, and automated testing practices they use for application code to their analytics assets.

---

## 5. Workspaces and Capacities

Understanding **Workspaces** and **Capacities** is essential for working with Microsoft Fabric. They control how resources are organized and how compute power is allocated.

### Workspaces

A **Workspace** is a logical container for all your Fabric items. Think of it as a project folder that holds everything related to a specific project or team.

A workspace can contain:

- Lakehouses
- Warehouses
- Eventhouses
- Notebooks
- Data Pipelines
- Dataflows Gen2
- Semantic Models
- Reports and Dashboards
- KQL Querysets
- And more

#### Workspace Roles

| Role | Permissions |
|---|---|
| **Admin** | Full control — manage settings, permissions, and all items |
| **Member** | Create, edit, and delete all items; cannot manage workspace settings |
| **Contributor** | Create and edit items; cannot delete items created by others |
| **Viewer** | View items only; cannot edit or create |

#### Workspace Identity

**Workspace Identity** enables **secretless, credential-free connections** from Fabric workspaces to external data sources. Instead of storing connection strings, passwords, or service principal secrets, a workspace can use a managed identity that is automatically managed by Fabric.

| Feature | Details |
|---|---|
| **Identity Type** | Workspace-level managed identity (separate from user identity or service principal) |
| **Purpose** | Authenticate to Azure resources without managing credentials |
| **Supported Targets** | Azure Data Lake Storage, Azure SQL, Azure Key Vault, and other Azure resources |
| **Security Benefit** | No secrets to rotate, leak, or manage — identity is handled by the platform |

> [!TIP]
> Workspace Identity is the recommended approach for production workloads. It eliminates the risk of credential exposure and simplifies compliance by removing secrets from your Fabric configurations.

### Capacities

A **Capacity** is the pool of compute resources that powers your Fabric workloads. Every workspace must be assigned to a capacity to run Spark jobs, SQL queries, or Power BI operations.

Capacities are measured in **Capacity Units (CUs)**, which represent a bundle of CPU, memory, and I/O resources.

#### SKU Tiers

| SKU | Capacity Units | Spark VCores | Max Memory | Typical Use Case |
|---|---|---|---|---|
| **F2** | 2 CU | 4 | 16 GB | Individual learning / dev |
| **F4** | 4 CU | 8 | 32 GB | Small team / dev |
| **F8** | 8 CU | 16 | 64 GB | Small team / testing |
| **F16** | 16 CU | 32 | 128 GB | Medium team |
| **F32** | 32 CU | 64 | 256 GB | Production workloads |
| **F64** | 64 CU | 128 | 512 GB | Enterprise / large production |
| **F128** | 128 CU | 256 | 1024 GB | Large enterprise |
| **F256–F2048** | 256–2048 CU | 512–4096 | 2–16 TB | Enterprise-scale |

> [!NOTE]
> The **Fabric Free Trial** provides an **F64 capacity** — which is quite generous for learning and experimentation. This is the same capacity tier that many small production workloads use.

### Relationship Between Workspaces and Capacities

```
  ┌────────────────────────────────────────────┐
  │          Capacity (e.g., F64)              │
  │        64 Capacity Units (CUs)             │
  │                                            │
  │   ┌──────────────┐  ┌──────────────┐       │
  │   │ Workspace A  │  │ Workspace B  │       │
  │   │ (Sales Team) │  │ (Marketing)  │       │
  │   │              │  │              │       │
  │   │ - Lakehouse  │  │ - Warehouse  │       │
  │   │ - Pipeline   │  │ - Reports    │       │
  │   │ - Reports    │  │ - Dataflow   │       │
  │   └──────────────┘  └──────────────┘       │
  │                                            │
  │   ┌──────────────┐                         │
  │   │ Workspace C  │                         │
  │   │ (Dev/Test)   │                         │
  │   │              │                         │
  │   │ - Lakehouse  │                         │
  │   │ - Notebook   │                         │
  │   └──────────────┘                         │
  └────────────────────────────────────────────┘
```

Multiple workspaces can share the same capacity, and the CUs are distributed dynamically based on demand.

---

## 6. Licensing and Getting Started

### Free Trial

Microsoft offers a **generous free trial** to help you get started with Fabric:

| Trial Feature | Details |
|---|---|
| **Duration** | 60 days |
| **Capacity** | F64 (64 Capacity Units) |
| **OneLake Storage** | 1 TB |
| **Sign-Up Requirement** | Microsoft Entra ID account (work/school email) |

### Free Trial Limitations

> [!IMPORTANT]
> The free trial includes most Fabric features, but the following are **NOT available** during the trial:

| Feature NOT Available in Trial | Description |
|---|---|
| **Copilot in Fabric** | AI-powered assistance for writing code, DAX, KQL, etc. |
| **AI Functions** | Built-in AI functions in notebooks and dataflows |
| **Data Agent** | Conversational AI agent for querying data in natural language |
| **Private Link / VNet** | Network isolation and private connectivity |
| **Managed Private Endpoints** | Secure connections to data sources via private endpoints |
| **Trusted Workspace Access** | Advanced workspace-level security features |

### After the Trial

Once the 60-day trial expires, you have several options:

1. **Purchase F-series capacity** — Pay-as-you-go Azure subscription with an F-SKU (F2 and above)
2. **Power BI Premium per User (PPU)** — Per-user license that includes some Fabric capabilities
3. **Power BI Pro** — Needed for publishing and sharing Power BI content (free viewers available on F64+ capacity)
4. **Fabric capacity reservation** — Committed pricing with discounts for 1-year or 3-year reservations

### Sign-Up URL

**Start your free trial here:**

🔗 [https://www.microsoft.com/en-us/microsoft-fabric/getting-started](https://www.microsoft.com/en-us/microsoft-fabric/getting-started)

> [!TIP]
> If you are using a personal Microsoft account (e.g., @outlook.com or @hotmail.com), you will NOT be able to sign up for Fabric. You need a **work or school account** backed by Microsoft Entra ID. If you don't have one, consider creating a free Microsoft 365 developer tenant at [https://developer.microsoft.com/en-us/microsoft-365/dev-program](https://developer.microsoft.com/en-us/microsoft-365/dev-program).

---

## 7. Key Terminology Glossary

| Term | Definition |
|---|---|
| **OneLake** | The unified storage layer for all Fabric data. One logical data lake per tenant, built on ADLS Gen2. |
| **Lakehouse** | A Fabric workload that combines data lake flexibility with data warehouse reliability using Delta Lake format. |
| **Warehouse** | A fully managed, T-SQL-based data warehouse optimized for BI and OLAP workloads. |
| **Eventhouse** | A workload optimized for high-volume, time-series, and event-driven data using KQL. |
| **Shortcut** | A virtual reference to data stored in external locations (ADLS Gen2, S3, GCS) — no data copying required. |
| **Delta Lake** | An open-source storage layer that brings ACID transactions to Apache Spark. Default format in Fabric. |
| **Capacity Unit (CU)** | The unit of compute measurement in Fabric. Bundles CPU, memory, and I/O resources. |
| **Workspace** | A logical container for organizing Fabric items (Lakehouses, reports, pipelines, etc.). Like a project folder. |
| **Semantic Model** | A reusable data model in Power BI with relationships, measures, and hierarchies. Formerly called "dataset." |
| **Direct Lake** | A Power BI connectivity mode that reads Delta Lake files directly from OneLake — near-import speed with live data. |
| **KQL** | Kusto Query Language — a read-only query language optimized for exploring time-series and event data. |
| **Dataflow Gen2** | A no-code/low-code data transformation tool using Power Query visual interface. |
| **Pipeline** | A Data Factory pipeline that orchestrates multiple activities (copy, notebook, dataflow) in sequence or parallel. |
| **Eventstream** | A Real-Time Intelligence component for connecting to streaming data sources and routing events. |
| **Activator** | An event-driven monitoring and alerting engine that triggers actions (emails, Teams notifications, Power Automate flows) based on real-time data conditions. |
| **SQL Database** | A transactional (OLTP) SQL database workload in Fabric, powered by the SQL Server engine, for operational use cases with automatic mirroring to OneLake. |
| **GraphQL API** | A built-in API layer that exposes Fabric data sources (Lakehouse, Warehouse, SQL database) through a unified GraphQL endpoint for apps and AI agents. |
| **Workspace Identity** | A workspace-level managed identity that enables secretless, credential-free connections to Azure data sources. |
| **Item Definition** | A JSON-based code representation of a Fabric item (notebook, pipeline, semantic model) for programmatic management, Git integration, and CI/CD. |

---

## 8. Hands-On Exercises

### Exercise 1: Sign Up for Microsoft Fabric Free Trial

**Objective:** Create your Fabric account and activate the 60-day free trial.

**Prerequisites:**
- A Microsoft work or school account (Microsoft Entra ID)
- A modern web browser (Edge, Chrome, Firefox)

**Steps:**

1. Open your browser and navigate to [https://www.microsoft.com/en-us/microsoft-fabric/getting-started](https://www.microsoft.com/en-us/microsoft-fabric/getting-started)

2. Click **"Try for free"** or **"Start free"** button

3. Enter your **work or school email address** and click **"Next"**

4. Complete the sign-in process with your password (and MFA if configured)

5. Review the trial terms and click **"Start trial"**

6. Wait for the trial capacity to be provisioned (this may take a few minutes)

7. Once provisioned, you will be redirected to the **Fabric portal** at [https://app.fabric.microsoft.com](https://app.fabric.microsoft.com)

8. Verify your trial is active:
   - Click on your **profile icon** (top-right corner)
   - Select **"Account manager"** or **"License information"**
   - Confirm you see **"Fabric (Free) Trial"** status

> [!NOTE]
> If your organization's admin has disabled Fabric trials, you will see an error message. Contact your Microsoft 365 administrator to enable Fabric trials in the admin portal.

**Expected Result:** You should now have access to the Fabric portal with an active F64 trial capacity.

---

### Exercise 2: Create Your First Workspace

**Objective:** Create a dedicated workspace for your learning exercises.

**Prerequisites:**
- Completed Exercise 1 (active Fabric trial)

**Steps:**

1. Open the Fabric portal at [https://app.fabric.microsoft.com](https://app.fabric.microsoft.com)

2. In the left navigation pane, click **"Workspaces"**

3. Click **"+ New workspace"** at the top of the workspace list

4. Enter the following details:
   - **Name:** `Fabric-Learning-<your-name>` (e.g., `Fabric-Learning-JohnDoe`)
   - **Description:** `Learning workspace for Microsoft Fabric modules`

5. Expand the **"Advanced"** section

6. Under **"License mode"**, select **"Trial"** (this assigns the workspace to your trial F64 capacity)

7. Click **"Apply"** to create the workspace

8. Verify the workspace was created by confirming you see it in the workspace list

9. Click into the workspace — it should be empty and ready for new items

> [!TIP]
> Naming convention matters! Use a consistent naming pattern like `Fabric-Learning-<yourname>` so you can easily find your workspace later. Avoid generic names like "test" or "workspace1."

**Expected Result:** A new, empty workspace assigned to your trial capacity, ready for creating Fabric items.

---

### Exercise 3: Create a Lakehouse and Upload Sample Data

**Objective:** Create your first Lakehouse, upload a sample CSV file, and query it using SQL.

**Prerequisites:**
- Completed Exercise 2 (workspace created)

**Steps:**

1. Navigate to your **`Fabric-Learning-<your-name>`** workspace

2. Click **"+ New item"** (or **"+ New"** → **"More options"**)

3. Under the **"Store data"** section, select **"Lakehouse"**

4. Enter the name: `my_first_lakehouse`

5. Click **"Create"**

6. You should now see the Lakehouse explorer with two sections: **Tables** and **Files**

7. **Upload sample data:**
   - Click on **"Files"** in the left pane
   - Click **"Upload"** → **"Upload files"**
   - Create a simple CSV file on your computer named `sample_sales.csv` with this content:

   ```csv
   OrderID,CustomerName,Product,Quantity,UnitPrice,OrderDate
   1001,Alice Johnson,Widget A,5,12.99,2024-01-15
   1002,Bob Smith,Widget B,3,24.50,2024-01-16
   1003,Carol Davis,Widget A,10,12.99,2024-01-17
   1004,David Wilson,Widget C,2,49.99,2024-01-18
   1005,Eve Martinez,Widget B,7,24.50,2024-01-19
   ```

   - Upload the file to the **Files** section

8. **Load into a table:**
   - Right-click on the uploaded `sample_sales.csv` file
   - Select **"Load to Tables"** → **"New table"**
   - Enter table name: `sales`
   - Click **"Load"**
   - Wait for the loading to complete

9. **Query with SQL:**
   - Click on the **"SQL Analytics Endpoint"** button in the top-right corner (or select it from the item switcher)
   - In the SQL editor, enter the following query:

   ```sql
   SELECT
       Product,
       SUM(Quantity) AS TotalQuantity,
       SUM(Quantity * UnitPrice) AS TotalRevenue
   FROM
       sales
   GROUP BY
       Product
   ORDER BY
       TotalRevenue DESC;
   ```

   - Click **"Run"** (▶) to execute the query
   - Review the results — you should see aggregated sales by product

**Expected Result:** A Lakehouse with a `sales` table that you can query using SQL. Your query results should show revenue totals per product.

---

### Exercise 4: Explore OneLake File Explorer

**Objective:** Install the OneLake file explorer and browse your Fabric data from your desktop.

**Prerequisites:**
- Completed Exercise 3 (Lakehouse with data)
- Windows 10/11 operating system

**Steps:**

1. Download the OneLake file explorer from Microsoft:
   - Navigate to [https://www.microsoft.com/en-us/download/details.aspx?id=105222](https://www.microsoft.com/en-us/download/details.aspx?id=105222)
   - Click **"Download"** and install the application

2. After installation, open **File Explorer** on your Windows machine

3. In the left navigation, you should see a new entry: **"OneLake"** (similar to OneDrive)

4. Click on **"OneLake"** to expand it

5. Navigate through the hierarchy:
   ```
   OneLake
   └── <Your-Workspace-Name>
       └── my_first_lakehouse.Lakehouse
           ├── Tables
           │   └── sales
           │       └── (Delta Lake files — .parquet + _delta_log)
           └── Files
               └── sample_sales.csv
   ```

6. Observe the Delta Lake structure:
   - Inside the `sales` table folder, you will see `.parquet` files (the actual data) and a `_delta_log` folder (transaction log)
   - This is the open Delta Lake format — the same data that Spark and SQL endpoints query

7. Try dragging and dropping a new file into the `Files` folder — it will automatically sync to OneLake

> [!NOTE]
> OneLake file explorer is currently available for **Windows only**. Mac and Linux users can access OneLake data programmatically via the OneLake API or through the Fabric portal.

**Expected Result:** You can browse your Fabric data directly from Windows File Explorer, seeing the Delta Lake files that power your Lakehouse tables.

---

## 9. Key Takeaways

After completing this module, you should understand:

- ✅ **Microsoft Fabric is a unified SaaS analytics platform** that combines data engineering, warehousing, data science, real-time analytics, and business intelligence into a single product
- ✅ **OneLake is the foundation** — a single, logical data lake that all workloads share, using open formats (Delta Lake and Parquet)
- ✅ **Core workloads** serve different personas: Lakehouse (engineers/scientists), Warehouse (SQL analysts), Eventhouse (real-time/IoT), SQL Database (OLTP/operational), Data Factory (integration), Real-Time Intelligence (streaming), and Power BI (visualization)
- ✅ **SQL database in Fabric** provides OLTP capabilities distinct from the Warehouse, with automatic mirroring to OneLake for cross-workload analytics
- ✅ **Activator** enables event-driven monitoring and alerting across Fabric workloads
- ✅ **GraphQL API** provides a unified API layer for applications and AI agents to access Fabric data
- ✅ **Shortcuts eliminate data copying** by creating virtual references to data in external storage (ADLS Gen2, S3, GCS)
- ✅ **Direct Lake mode** in Power BI delivers near-import-speed queries on live OneLake data — a key differentiator
- ✅ **Workspaces organize items** and are assigned to **Capacities** that provide compute resources measured in Capacity Units (CUs)
- ✅ **The free trial** gives you 60 days with an F64 capacity and 1 TB storage — but does NOT include Copilot or AI features

---

## 10. What's Next?

In **Module 02: Copilot in Microsoft Fabric**, you will learn:

- What **Copilot in Fabric** is and how it accelerates your workflow
- How Copilot integrates with **notebooks** (PySpark code generation), **SQL queries**, **DAX measures**, **KQL queries**, and **Data Factory pipelines**
- The **requirements** for using Copilot (F64+ paid capacity, not available in trial)
- How **GitHub Copilot** complements Microsoft Fabric Copilot
- Hands-on exercises using Copilot to write Spark code and SQL queries

👉 [Continue to Module 02: Copilot in Microsoft Fabric →](./02-copilot-in-fabric.md)

---

## 11. Resources

| Resource | URL |
|---|---|
| **Microsoft Fabric Documentation** | [https://learn.microsoft.com/en-us/fabric/](https://learn.microsoft.com/en-us/fabric/) |
| **Microsoft Fabric Get Started** | [https://www.microsoft.com/en-us/microsoft-fabric/getting-started](https://www.microsoft.com/en-us/microsoft-fabric/getting-started) |
| **OneLake Documentation** | [https://learn.microsoft.com/en-us/fabric/onelake/](https://learn.microsoft.com/en-us/fabric/onelake/) |
| **Lakehouse Documentation** | [https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-overview](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-overview) |
| **Warehouse Documentation** | [https://learn.microsoft.com/en-us/fabric/data-warehouse/](https://learn.microsoft.com/en-us/fabric/data-warehouse/) |
| **Eventhouse Documentation** | [https://learn.microsoft.com/en-us/fabric/real-time-intelligence/eventhouse](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/eventhouse) |
| **Data Factory Documentation** | [https://learn.microsoft.com/en-us/fabric/data-factory/](https://learn.microsoft.com/en-us/fabric/data-factory/) |
| **Real-Time Intelligence** | [https://learn.microsoft.com/en-us/fabric/real-time-intelligence/](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/) |
| **Power BI in Fabric** | [https://learn.microsoft.com/en-us/fabric/fundamentals/fabric-get-started](https://learn.microsoft.com/en-us/fabric/fundamentals/fabric-get-started) |
| **OneLake File Explorer** | [https://www.microsoft.com/en-us/download/details.aspx?id=105222](https://www.microsoft.com/en-us/download/details.aspx?id=105222) |
| **Fabric Pricing** | [https://azure.microsoft.com/en-us/pricing/details/microsoft-fabric/](https://azure.microsoft.com/en-us/pricing/details/microsoft-fabric/) |
| **Fabric Community** | [https://community.fabric.microsoft.com/](https://community.fabric.microsoft.com/) |
| **Fabric Blog** | [https://blog.fabric.microsoft.com/](https://blog.fabric.microsoft.com/) |
| **Microsoft Learn Training** | [https://learn.microsoft.com/en-us/training/fabric/](https://learn.microsoft.com/en-us/training/fabric/) |

---

> **Module 01 Complete** — You now have a solid understanding of Microsoft Fabric as a platform. Proceed to Module 02 to learn how AI-powered Copilot features supercharge your Fabric workflow.
