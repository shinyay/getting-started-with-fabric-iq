# Module 07: Fabric IQ — The Semantic Intelligence Layer

> Turning disconnected data into unified business meaning for AI agents

---

## 1. The Problem Fabric IQ Solves

Imagine you work at a large retail company with hundreds of employees, dozens of departments, and terabytes of data flowing through Microsoft Fabric every day. Thanks to OneLake, all of that data lives in one place — no more silos, no more data duplication. Problem solved, right?

**Not quite.**

While OneLake unifies *where* data lives, it does nothing to unify *what data means*. And meaning — the business context, the definitions, the rules — is where the real fragmentation hides.

### The Meaning Gap

Consider a deceptively simple question: **"How many active customers do we have?"**

| Department | Their Definition of "Active Customer" |
|---|---|
| **Sales** | A customer who has placed an order in the last 90 days |
| **Marketing** | A customer who has opened an email or visited the website in the last 30 days |
| **Finance** | A customer with a non-zero account balance |
| **Customer Success** | A customer who has logged into the product in the last 14 days |
| **Executive Team** | A customer with an active paid subscription |

Five departments. Five completely different definitions. Five different answers to the same question. And every one of them is "correct" within its own context.

Now imagine an AI agent trying to answer the CEO's question: *"How many active customers do we have?"* Which definition does it use? Without a shared business vocabulary, the agent is forced to guess — and guessing leads to **inconsistent answers, hallucinations, and unreliable automation**.

### Why This Matters for AI

Traditional BI tools could sometimes get away with this ambiguity because a human analyst would know which definition to use in which context. But AI agents don't have that institutional knowledge. They see:

```
Tables:
  - customers (id, name, email, created_at, last_order_date, subscription_status)
  - orders (id, customer_id, total, order_date)
  - web_sessions (id, customer_id, last_active)
  - email_events (id, customer_id, event_type, event_date)
```

An AI agent looking at these tables sees **columns and data types** — not business concepts. It doesn't know that:

- `last_order_date` within 90 days = "active" for Sales
- `subscription_status = 'paid'` = "active" for Executives
- `last_active` within 14 days = "active" for Customer Success

**The data is unified. The meaning is not.**

### The Cost of Fragmented Meaning

| Impact Area | Consequence |
|---|---|
| **Decision-making** | Leaders get different answers depending on who they ask |
| **AI reliability** | Agents produce inconsistent or wrong answers |
| **Automation trust** | Teams won't trust automated actions based on ambiguous definitions |
| **Compliance risk** | Regulatory reporting requires consistent definitions (revenue, churn, etc.) |
| **Onboarding friction** | New employees spend weeks learning tribal knowledge about "what we really mean" |
| **Cross-team collaboration** | Meetings derailed by definitional debates instead of strategic discussion |

### A Concrete Example

Let's walk through a real scenario to make this tangible:

**Scenario:** Your company runs a quarterly business review. The CFO asks for a report on customer churn.

1. **Data Engineering** pulls data from the `customers` and `orders` tables in OneLake
2. They define churn as "no order in the last 180 days" (their best guess)
3. The report shows **12% churn rate**
4. **Customer Success** objects — they define churn as "subscription cancelled" and their number is **8%**
5. **Marketing** says churn should include "no engagement in 90 days" and their number is **22%**
6. The meeting devolves into a 30-minute debate about definitions
7. No decisions are made. The same debate happens next quarter.

**This is the problem Fabric IQ was built to solve.**

---

## 2. What is Fabric IQ?

**Fabric IQ** is a **semantic intelligence layer** within Microsoft Fabric that provides a structured, machine-readable business vocabulary — an **ontology** — so that every person, tool, and AI agent in your organization shares the same understanding of business concepts.

| Attribute | Detail |
|---|---|
| **Announced** | Microsoft Ignite 2025 |
| **Status** | Public Preview |
| **Category** | Semantic Intelligence Layer |
| **Platform** | Microsoft Fabric |
| **Key Capability** | Business ontology modeling, agent grounding, semantic unification |
| **Target Users** | Business analysts, data engineers, domain experts, AI developers |
| **Documentation** | [Microsoft Learn — Fabric IQ](https://learn.microsoft.com/en-us/fabric/iq/) |

### The Essence of Fabric IQ

> **Fabric IQ = OneLake data + Power BI semantic models + Ontology + Graph + Agent + Plan + Rules, unified to let AI agents safely reason, decide, and act using enterprise business context.**

Fabric IQ transforms a **data foundation** into an **intelligence foundation**.

- **Before Fabric IQ:** Fabric collected, transformed, and analyzed data.
- **After Fabric IQ:** Fabric gives data **business meaning** so AI agents can understand, reason, and take action.

The six core components that make this possible:

| Component | Role | Importance |
|-----------|------|-----------|
| **Ontology** | Defines business concepts, attributes, relationships, constraints, rules | Foundation for agent understanding |
| **Graph** | Explores entity relationships as nodes/edges | Impact analysis, dependency chains, path finding |
| **Power BI semantic model** | Defines KPIs, measures, dimensions | Aligns BI and agent vocabulary |
| **Data agent** | Natural language conversational data agent | Self-service analytics, business Q&A |
| **Operations agent** | Monitors real-time data, recommends/takes actions | Extends from "observe" to "act" |
| **Plan** | Budgets, forecasts, scenarios as EPM/CPM in Fabric | Unifies actuals, forecasts, decisions on same platform |

### In Simple Terms

Think of Fabric IQ as creating a **company-wide dictionary** — but one that goes far beyond simple definitions:

- A **dictionary** tells you what words mean → Fabric IQ defines business **entities** (Customer, Order, Product)
- A **relationship map** shows how concepts connect → Fabric IQ models **relationships** (Customer *places* Order)
- A **rulebook** encodes business logic → Fabric IQ captures **rules** ("Active customer = ordered in last 90 days")
- A **trigger system** automates responses → Fabric IQ fires **triggers** when conditions are met

And critically, this dictionary is **machine-readable** — AI agents can consume it directly to understand your business.

### Before and After Fabric IQ

| Aspect | Before Fabric IQ | After Fabric IQ |
|---|---|---|
| **Business definitions** | Scattered across documents, spreadsheets, tribal knowledge | Centralized, versioned, machine-readable ontology |
| **AI agent grounding** | Agents guess at meaning from table schemas | Agents understand business context from ontology |
| **Cross-team consistency** | Each team has its own definitions | One shared vocabulary across the organization |
| **New employee onboarding** | Weeks of learning tribal knowledge | Browse the ontology to understand the business |
| **Automation confidence** | Low — unclear if agents use the right definitions | High — agents are grounded in validated business logic |
| **Governance** | Ad hoc, inconsistent | Centralized with lineage, permissions, and version control |

---

## 3. The IQ Trifecta

Fabric IQ is not an isolated feature — it is one of three **"IQ" intelligence layers** that Microsoft is building across its platform. Together, they form the **IQ Trifecta**, a comprehensive approach to making AI agents truly intelligent across the enterprise.

```
┌─────────────────────────────────────────────────────────────────┐
│                      The IQ Trifecta                            │
│                                                                 │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐ │
│  │   Foundry IQ    │  │    Work IQ      │  │   Fabric IQ     │ │
│  │                 │  │                 │  │                 │ │
│  │  "What data do  │  │  "Who needs     │  │  "What does it  │ │
│  │   we have?"     │  │   what?"        │  │   mean?"        │ │
│  │                 │  │                 │  │                 │ │
│  │  Knowledge      │  │ Personalization │  │  Semantics      │ │
│  │  & Retrieval    │  │ & Context       │  │  & Ontology     │ │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘ │
│                                                                 │
│  Together: AI agents with full enterprise intelligence          │
└─────────────────────────────────────────────────────────────────┘
```

### 3.1 Foundry IQ — The Knowledge Layer

**Foundry IQ** is the managed knowledge layer for enterprise data within **Azure AI Foundry**. It connects and indexes data from across your organization, making it available for AI agents and applications.

| Attribute | Detail |
|---|---|
| **Purpose** | Knowledge retrieval and grounding for AI agents |
| **Data Sources** | Azure, SharePoint, OneLake, web, structured and unstructured data |
| **Key Feature** | Permission-aware retrieval (respects existing access controls) |
| **Status** | Available now |

**What it does:** Foundry IQ answers the question **"What data do we have?"** It creates a searchable, permission-aware knowledge base from your organization's data — documents, databases, files, and more. When an AI agent needs to look something up, Foundry IQ knows where to find it and whether the user has permission to see it.

**Key capabilities:**

- Connects to data across Azure, Microsoft 365, and third-party sources
- Maintains permission boundaries (if you can't see the file, the agent can't either)
- Indexes structured and unstructured data for retrieval
- Provides grounding data for AI agents in Azure AI Foundry

#### Foundry IQ: Agentic Retrieval in Detail

What makes Foundry IQ different from building your own RAG pipeline is the **agentic retrieval engine**:

| Feature | Basic RAG Pipeline | Foundry IQ |
|---------|-------------------|------------|
| **Query planning** | Single query → single retrieval | Decomposes complex queries into sub-queries, searches iteratively |
| **Source routing** | Fixed data source | Intelligent routing across indexed (SharePoint, OneLake, Blob) and remote (Web, APIs, MCP) sources |
| **Search fusion** | Usually vector-only | Hybrid: semantic + keyword (BM25) + vector simultaneously |
| **Permission model** | Custom implementation needed | Document-level permissions synced with Entra ID and Purview — automatic |
| **Indexing** | Manual pipeline (chunking, embedding, uploading) | Automatic indexing, vectorization, and enrichment |
| **Maintenance** | You manage the pipeline | Managed service — Foundry handles updates and re-indexing |
| **Accuracy** | Baseline | 30–40% better knowledge discovery, 25–40% improved accuracy |

#### How Foundry IQ and Fabric IQ Complement Each Other

Understanding the division of labor between these two IQ layers is critical:

| Aspect | Foundry IQ | Fabric IQ |
|--------|-----------|-----------|
| **Data type** | Unstructured (documents, wikis, web pages, files) | Structured (tables, ontologies, graphs, semantic models) |
| **Knowledge format** | Document chunks, passages, citations | Entities, relationships, rules, KPIs |
| **Query mechanism** | Agentic retrieval (search, rank, synthesize) | Ontology + Graph + SQL/DAX/KQL |
| **Best for** | "What does our policy say about X?" | "How many active Gold customers are in Europe?" |
| **Primary consumer** | Foundry Agent Service agents, Copilot Studio agents | Fabric Data Agents, Operations Agents |
| **How they connect** | Foundry Agent uses Foundry IQ knowledge base as grounding | Data Agent uses Ontology as data source |

```
┌──────────────────────────────────────────────────────────┐
│  Enterprise Agent                                         │
│                                                           │
│  "What compliance risks do our top EU customers have?"    │
│                                                           │
│  ┌──────────────────┐    ┌──────────────────────────┐    │
│  │  Foundry IQ      │    │  Fabric IQ               │    │
│  │                  │    │                          │    │
│  │  Retrieves:      │    │  Queries:                │    │
│  │  - EU regulations│    │  - Customer entity       │    │
│  │  - Compliance    │    │  - "Gold segment" rule   │    │
│  │    policies      │    │  - "Europe" hierarchy    │    │
│  │  - Audit reports │    │  - Revenue measures      │    │
│  └──────────────────┘    └──────────────────────────┘    │
│                                                           │
│  Combined answer: Structured data + document context      │
└──────────────────────────────────────────────────────────┘
```

> [!TIP]
> Think of it this way: **Foundry IQ answers "What do our documents say?"** while **Fabric IQ answers "What does our data show?"** The most powerful enterprise agents combine both.

### 3.2 Work IQ — The Personalization Layer

**Work IQ** is the intelligence layer embedded in **Microsoft 365 Copilot**. It understands the context of your work — your emails, meetings, documents, and collaboration patterns — to personalize AI responses.

| Attribute | Detail |
|---|---|
| **Purpose** | Personalized AI assistance based on work context |
| **Platform** | Microsoft 365 Copilot |
| **Key Feature** | Understands work relationships, priorities, and patterns |
| **Status** | Coming soon |

**What it does:** Work IQ answers the question **"Who needs what?"** It understands that when *you* ask "What's the status of the Q3 project?", the answer should be different than when your manager or a colleague in another department asks the same question — because your context, responsibilities, and information needs are different.

**Key capabilities:**

- Understands organizational relationships and reporting structures
- Learns work patterns and priorities over time
- Personalizes Copilot responses based on individual context
- Respects privacy boundaries while providing relevant context

### 3.3 Fabric IQ — The Semantics Layer

**Fabric IQ** answers the question **"What does it mean?"** While Foundry IQ knows where data is and Work IQ knows who needs it, Fabric IQ provides the shared understanding of what the data actually *means* in business terms.

| Attribute | Detail |
|---|---|
| **Purpose** | Unified business semantics for data and AI |
| **Platform** | Microsoft Fabric |
| **Key Feature** | Machine-readable ontology with entities, relationships, and rules |
| **Status** | Preview |

**Key capabilities:**

- Defines business entities, relationships, and rules in a structured ontology
- Provides AI agents with business context (not just data schemas)
- Bootstraps from existing Power BI semantic models
- Powers Data Agents and Operations Agents
- No-code modeling interface for business experts

### 3.4 How the IQ Trifecta Works Together

The real power emerges when all three IQ layers work together. Consider this scenario:

**A VP of Sales asks their AI assistant:** *"Which of our enterprise customers are at risk of churning, and what can we do about it?"*

Here's how each IQ layer contributes:

| Layer | Contribution |
|---|---|
| **Foundry IQ** | Retrieves relevant data: CRM records, support tickets, usage logs, contract documents |
| **Work IQ** | Personalizes the response: shows only the VP's accounts, uses their preferred metrics, links to their recent meetings with at-risk customers |
| **Fabric IQ** | Provides semantics: defines "enterprise customer" (revenue > $100K/year), "at risk" (usage down 30%+ over 2 months), "churning" (contract not renewed within 60 days of expiration) |

**Without Fabric IQ**, the agent would have to guess what "enterprise", "at risk", and "churning" mean — and might give a completely wrong answer.

**Without Foundry IQ**, the agent wouldn't know where to find the data.

**Without Work IQ**, the agent wouldn't know which accounts the VP cares about or how to present the information.

Together, the three IQ layers give the AI agent the knowledge, personalization, and understanding it needs to provide a genuinely useful answer.

---

## 4. Core Concept: Ontology

The **ontology** is the heart of Fabric IQ. If you understand what an ontology is and why it matters, you understand Fabric IQ. This section goes deep.

### 4.1 What is an Ontology?

An **ontology** is a formal, structured representation of knowledge about a domain. In the context of Fabric IQ, the domain is **your business**.

Think of it this way:

| Analogy | What It Provides | Ontology Equivalent |
|---|---|---|
| **Dictionary** | Defines what words mean | Entity types and their properties |
| **Relationship map** | Shows how things connect | Relationships between entities |
| **Org chart** | Displays hierarchies | Hierarchical structures |
| **Rulebook** | Encodes business logic | Rules and triggers |
| **Glossary** | Ensures consistent terminology | Shared vocabulary across the org |

But an ontology is more than any of these individually — it is all of them combined into a single, interconnected, machine-readable structure.

#### Why Ontologies Beat Flat Schemas

A traditional database schema tells you the *structure* of data:

```sql
-- Flat schema: structure only
CREATE TABLE customers (
    id          INT PRIMARY KEY,
    name        VARCHAR(255),
    email       VARCHAR(255),
    segment     VARCHAR(50),
    last_order  DATE,
    ltv         DECIMAL(10,2)
);
```

This tells an AI agent that there's a table called `customers` with columns like `name` and `ltv`. But it **doesn't** tell the agent:

- What does `segment` mean? What are the valid values?
- What does `ltv` stand for? (Lifetime Value? Long-Term Value? Local Tax Value?)
- Is a customer with no orders in 90 days "inactive" or "churned"?
- How does a customer relate to orders, products, support tickets?
- What business rules apply? (e.g., "Gold segment = LTV > $50,000")

An **ontology** captures all of this:

```
Entity: Customer
  Description: "A person or organization that has purchased or may purchase products"
  Properties:
    - name (string): Full legal name
    - email (string): Primary contact email
    - segment (enum: Bronze, Silver, Gold, Platinum):
        Rule: Bronze = LTV < $10,000
              Silver = LTV $10,000–$49,999
              Gold = LTV $50,000–$199,999
              Platinum = LTV >= $200,000
    - last_order_date (date): Date of most recent order
    - lifetime_value (currency): Total revenue from this customer, all time
    - is_active (computed boolean):
        Rule: TRUE if last_order_date within 90 days
  Relationships:
    - places → Order (one-to-many)
    - belongs_to → Account (many-to-one)
    - assigned_to → SalesRep (many-to-one)
```

Now the AI agent **understands** the business. When someone asks "How many active Gold customers do we have?", the agent knows exactly what "active" and "Gold" mean — no guessing, no hallucinating.

### 4.2 Entities

**Entities** are the core business objects in your ontology. They represent the fundamental "things" your business cares about.

#### Common Entity Examples

| Entity | Description | Example Properties |
|---|---|---|
| **Customer** | A person or organization that purchases your products/services | name, email, segment, lifetime_value, region |
| **Product** | A good or service you sell | name, SKU, category, price, cost, margin |
| **Order** | A transaction where a customer purchases products | order_date, total, status, shipping_method |
| **Employee** | A person who works for your organization | name, department, role, hire_date, manager |
| **Supplier** | An external organization that provides goods or materials | name, lead_time, reliability_score, country |
| **Invoice** | A billing document for goods or services provided | invoice_number, amount, due_date, payment_status |
| **Campaign** | A marketing initiative to reach customers | name, channel, budget, start_date, end_date |
| **Support Ticket** | A customer service request or issue | ticket_id, priority, status, created_date, resolved_date |

#### Entity Types vs Entity Instances

It's important to distinguish between **entity types** (the template) and **entity instances** (the actual data):

| Concept | Definition | Example |
|---|---|---|
| **Entity Type** | The blueprint/definition of a business object | "Customer" (with properties: name, email, segment) |
| **Entity Instance** | A specific occurrence of that entity type | "Alice Johnson" (name: Alice Johnson, email: alice@example.com, segment: Gold) |

Fabric IQ models **entity types** in the ontology. The actual data (entity instances) lives in your OneLake tables. The ontology provides the *meaning* and *context*; OneLake provides the *data*.

#### Defining Properties

Each entity type has **properties** (also called attributes) that describe its characteristics:

| Property Aspect | Description | Example |
|---|---|---|
| **Name** | Identifier for the property | `lifetime_value` |
| **Data type** | The kind of data it holds | Currency, String, Date, Integer, Boolean |
| **Description** | Human-readable explanation | "Total revenue from this customer, all time" |
| **Constraints** | Validation rules | Must be >= 0, Max length 255, Required |
| **Computed** | Derived from other properties or rules | `is_active` = TRUE if last_order within 90 days |

### 4.3 Relationships

**Relationships** define how entities connect to each other. They are a critical part of the ontology because they encode how your business actually works — not just what things exist, but how they interact.

#### Relationship Types

| Type | Description | Example |
|---|---|---|
| **One-to-One** | Each instance of entity A maps to exactly one instance of entity B | Employee ↔ Badge (each employee has exactly one badge) |
| **One-to-Many** | Each instance of entity A can map to multiple instances of entity B | Customer → Orders (one customer, many orders) |
| **Many-to-Many** | Multiple instances of A can map to multiple instances of B | Products ↔ Categories (a product can be in multiple categories, a category has multiple products) |

#### Relationship Examples

```
Customer ──places──→ Order         (one-to-many)
Order ──contains──→ OrderItem      (one-to-many)
OrderItem ──refers_to──→ Product   (many-to-one)
Product ──supplied_by──→ Supplier  (many-to-many)
Employee ──manages──→ Employee     (one-to-many, self-referencing)
Customer ──assigned_to──→ SalesRep (many-to-one)
Order ──billed_via──→ Invoice      (one-to-one)
```

#### Why Relationships Matter for AI

When an AI agent understands relationships, it can answer complex questions that span multiple entities:

| Question | Required Relationships |
|---|---|
| *"Which supplier provides the products in our top 10 orders?"* | Order → OrderItem → Product → Supplier |
| *"Who is the sales rep for the customer with the most support tickets?"* | Customer → SupportTicket (count), Customer → SalesRep |
| *"What is the total revenue from customers managed by Sarah's team?"* | Employee → Employee (management chain), Employee → Customer (as SalesRep), Customer → Order (revenue) |

Without relationships defined in the ontology, the AI agent would have to figure out how tables join together — and might get it wrong.

### 4.4 Hierarchies

**Hierarchies** are specialized relationships that organize entities into levels or tiers. They are essential for drill-down analysis and aggregation.

#### Common Hierarchy Patterns

**Organizational Hierarchy:**

```
Company
  └── Division
       └── Department
            └── Team
                 └── Employee
```

**Product Hierarchy:**

```
Product Line
  └── Category
       └── Subcategory
            └── Product
                 └── SKU/Variant
```

**Geographic Hierarchy:**

```
Region
  └── Country
       └── State/Province
            └── City
                 └── Store/Location
```

**Time Hierarchy:**

```
Year
  └── Quarter
       └── Month
            └── Week
                 └── Day
```

#### Why Hierarchies Matter

Hierarchies enable AI agents to answer questions at different levels of granularity:

- **"What is revenue by region?"** → Aggregates at the Region level
- **"What is revenue by country in EMEA?"** → Drills down from Region to Country
- **"What is revenue for Store #42 in Paris?"** → Drills to the lowest level

Without hierarchies in the ontology, the agent wouldn't know that Paris is in France, France is in EMEA, and EMEA is a region. It would treat each level as disconnected data.

### 4.5 Rules and Triggers

**Rules** and **triggers** encode business logic directly into the ontology. This is where Fabric IQ goes beyond simple definitions and becomes a tool for automating business decisions.

#### Business Rules

A **business rule** is a logical statement that defines or constrains a business concept. Rules make implicit business knowledge explicit and machine-readable.

| Rule Name | Definition | Encoded Logic |
|---|---|---|
| **Active Customer** | A customer who placed an order in the last 90 days | `is_active = (DATEDIFF(day, last_order_date, TODAY()) <= 90)` |
| **High-Value Customer** | A customer with lifetime value exceeding $10,000 | `is_high_value = (lifetime_value > 10000)` |
| **At-Risk Customer** | Active customer whose order frequency dropped by 50%+ | `is_at_risk = (is_active AND order_freq_change <= -0.5)` |
| **Gold Segment** | Customers with LTV between $50,000 and $199,999 | `segment = 'Gold' WHERE ltv BETWEEN 50000 AND 199999` |
| **Overdue Invoice** | An invoice not paid within 30 days of due date | `is_overdue = (payment_status != 'paid' AND DATEDIFF(day, due_date, TODAY()) > 30)` |

By encoding these rules in the ontology, **every AI agent in the organization uses the same definitions**. There's no more ambiguity about what "active" or "high value" means.

#### Triggers

A **trigger** is a rule that automatically initiates an action when a condition is met. Triggers are what make **Operations Agents** possible (more on this in Section 8).

| Trigger | Condition | Action |
|---|---|---|
| **Churn Alert** | Customer inactive for 60+ days | Notify Customer Success team, create follow-up task |
| **Stock Reorder** | Inventory below reorder point | Generate purchase order to preferred supplier |
| **Price Adjustment** | Competitor price drops by 10%+ | Flag for pricing review, suggest adjusted price |
| **Fraud Flag** | Order value > 5× customer's average | Hold order, notify fraud review team |
| **SLA Breach** | Support ticket open > 24 hours without response | Escalate to team lead, send customer apology |

Triggers connect the ontology to **real-time data** — when live data meets a condition defined in the ontology, the trigger fires and an Operations Agent can take action.

#### Integration with Fabric Activator

Ontology Rules integrate with **Fabric Activator** to create event-driven automation. Activator monitors real-time data streams and fires triggers when conditions defined in the ontology are met. This bridges the gap from **observing data** to **acting on data**.

When an Activator trigger fires, it can initiate:

| Action Type | Description |
|-------------|-------------|
| **Teams notification** | Send alerts to relevant channels or individuals |
| **Email alert** | Notify stakeholders via email |
| **Power Automate flow** | Kick off complex multi-step workflows |
| **Fabric Pipeline execution** | Trigger data processing pipelines |
| **Notebook run** | Execute analytical or remediation notebooks |

**Real-world example — Cold Chain Monitoring:**

1. A temperature sensor on a refrigerated shipment exceeds its threshold (e.g., > 8°C for perishable goods)
2. Fabric Activator detects the condition matches an ontology rule
3. The trigger fires and engages the **Operations Agent**
4. The Operations Agent queries the ontology to identify affected customers, shipments, and SLAs
5. A **Teams notification** is sent to the logistics team with:
   - Which shipments are affected
   - Which customers are expecting those shipments
   - Which SLAs are at risk of breach
   - Recommended actions (reroute, expedite replacement, notify customer)

This pattern — **sense → reason → act → notify** — is what makes the combination of Ontology Rules and Fabric Activator so powerful. The ontology provides the business context (what matters and why), and Activator provides the real-time execution engine.

### 4.6 Data Binding

**Data binding** connects ontology entity types, relationships, and properties to actual data in **OneLake**, **Eventhouse**, or **Power BI semantic models**. It creates the **semantic backbone** for AI agents and automation.

Without data binding, the ontology is just documentation — a diagram of concepts. With data binding, the ontology becomes a **live, queryable layer** that grounds AI agents in real data.

#### Binding Targets

| Target | Use Case |
|--------|----------|
| **OneLake tables** | Bind entities to Lakehouse or Warehouse tables for batch and historical data |
| **Eventhouse tables** | Bind entities to real-time streaming data for operational monitoring |
| **Power BI semantic model tables** | Bind entities to curated BI models with pre-defined measures and hierarchies |

#### How Data Binding Works

```
Ontology Entity Type: "Customer"
  ↓ Data Binding
OneLake Table: lakehouse.dbo.customers
  - customer_id → Customer.id
  - full_name → Customer.name
  - email_address → Customer.email
  - customer_segment → Customer.segment
  - total_revenue → Customer.lifetime_value
```

The binding maps each ontology property to a specific column in the underlying data source. This means:

- **AI agents query through business vocabulary**, not table/column names
- **NL2Ontology** enables natural language querying that works through the ontology's business terms rather than raw schema
- A user asks *"Show me high-value customers in Europe"* and the agent translates through the ontology to the correct table, columns, and filters

#### The Key Insight

Data binding means the ontology isn't just documentation — it's a **live, queryable layer** that grounds AI agents in real data. Every entity type, relationship, and rule in the ontology is backed by actual data, making the entire business vocabulary actionable.

---

## 5. Semantic Model Reuse

One of the most powerful aspects of Fabric IQ is that **you don't have to build your ontology from scratch**.

### The Power BI Advantage

Microsoft estimates that there are **over 20 million Power BI semantic models** in production across organizations worldwide. These semantic models already contain a wealth of business definitions:

- Table and column names that reflect business terminology
- Relationships between tables (joins, hierarchies)
- Measures and calculated columns that encode business logic
- Formatting rules that imply data types and semantics

Fabric IQ can **bootstrap an ontology directly from existing Power BI semantic models**, leveraging years of business knowledge that analysts have already encoded.

### The Bootstrap Process

```
┌──────────────────────┐     ┌────────────────────────┐     ┌──────────────────────┐
│  Power BI Semantic   │     │   Fabric IQ Auto-      │     │   Refined Ontology   │
│  Model               │ ──→ │   Generation           │ ──→ │                      │
│                      │     │                        │     │                      │
│  - Tables            │     │  - Extract entities    │     │  - Validated entity  │
│  - Columns           │     │  - Infer relationships │     │    types             │
│  - Relationships     │     │  - Map properties      │     │  - Reviewed rules    │
│  - Measures          │     │  - Suggest rules       │     │  - Added triggers    │
│  - Hierarchies       │     │  - Create hierarchies  │     │  - Enriched metadata │
└──────────────────────┘     └────────────────────────┘     └──────────────────────┘
```

**Step-by-step:**

1. **Select** an existing Power BI semantic model in your Fabric workspace
2. **Auto-generate** entity types from the model's tables and columns
3. **Review** the auto-detected relationships and correct any misinterpretations
4. **Refine** property descriptions, add business context, and set constraints
5. **Add rules** that encode business logic (computed properties, segment definitions)
6. **Add triggers** for automation scenarios
7. **Publish** the ontology for use by AI agents and other consumers

### Why This Matters

| Without Semantic Model Reuse | With Semantic Model Reuse |
|---|---|
| Build ontology from scratch — weeks of effort | Bootstrap from existing models — hours of effort |
| Need to interview SMEs for every definition | SMEs have already encoded knowledge in Power BI |
| Risk of missing important business concepts | Semantic model already covers the business domain |
| Adoption resistance — "another thing to build" | Adoption enabler — "it already knows our business" |

> [!NOTE]
> Semantic model reuse is a **starting point**, not a finished product. The auto-generated ontology will need human review and refinement. But it dramatically reduces the effort required to get started, and it ensures that the ontology aligns with the business definitions your organization is already using.

---

## 6. Graph in Microsoft Fabric

**Graph in Microsoft Fabric** is a preview feature that creates **labeled property graphs** on top of OneLake data — without requiring a standalone graph database. It enables relationship-centric analysis that goes far beyond what traditional SQL JOINs can achieve.

### 6.1 What is Graph in Microsoft Fabric?

Graph allows you to model and query data as **nodes** (entities) and **edges** (relationships), enabling multi-hop traversal, impact analysis, and dependency discovery directly within the Fabric environment.

Key capabilities:

| Capability | Description |
|------------|-------------|
| **GQL (Graph Query Language)** | Standard graph query language for traversing and pattern-matching across nodes and edges |
| **NL2GQL** | Natural language to GQL translation — ask questions in plain English, get graph queries |
| **Visual Graph Query** | Interactive visual interface for exploring graph data without writing queries |
| **Path finding** | Discover shortest paths, all paths, or weighted paths between entities |
| **Centrality analysis** | Identify the most influential or connected nodes in your graph |
| **Community detection** | Find clusters of tightly connected entities |
| **Dependency graphs** | Map upstream and downstream dependencies across systems |

### 6.2 Architecture

Graph integrates directly with OneLake and the Fabric UI — **no data duplication needed**. It layers graph semantics on top of existing data sources:

```
Lakehouse / Eventhouse / Semantic Model
  → Ontology entity types
  → Data binding
  → Graph in Microsoft Fabric
  → GQL / NL2GQL / Visual Graph Query
  → Data Agent / App / Dashboard
```

Graph works with the ontology to map entity types to graph nodes and relationships to graph edges. This means you can build graph queries that use the same business vocabulary defined in your ontology.

### 6.3 Example Use Cases

Graph excels at questions that involve **multi-hop relationships** — following chains of connections across different entity types:

| Question | Graph Advantage |
|----------|----------------|
| *"Which supplier failure affects which products, shipments, and customers?"* | Follow edges: Supplier → Product → OrderItem → Order → Customer in a single traversal |
| *"Which equipment stoppage impacts which orders and SLAs?"* | Traverse: Equipment → ProductionLine → Product → Order → SLA |
| *"What is the blast radius if Warehouse X goes offline?"* | Explore all downstream paths from the warehouse node |
| *"Which customers are connected through shared suppliers?"* | Find common neighbors in the supplier subgraph |
| *"What is the shortest supply chain path from raw material to end customer?"* | Path-finding across the full supply chain graph |

### 6.4 Graph vs SQL Joins

| Aspect | SQL Joins | Graph Queries |
|--------|-----------|---------------|
| Multi-hop traversal | Complex nested JOINs | Simple path expressions |
| Relationship discovery | Must know schema | Exploratory traversal |
| Impact analysis | Difficult at scale | Native graph algorithms |
| Visual exploration | Limited | Interactive graph views |
| Cross-domain reasoning | Requires data modeling | Natural with nodes/edges |

For questions involving **one or two hops** (e.g., "Which customers placed orders?"), SQL JOINs work fine. But when you need to traverse **three or more hops** across different entity types, or perform exploratory analysis where you don't know the exact path in advance, Graph becomes significantly more powerful and readable.

### 6.5 Limitations

| Limitation | Detail |
|-----------|--------|
| **Status** | Public preview — no SLA, not recommended for production workloads |
| **Schema evolution** | No schema evolution support; structure changes require re-ingest into a new model |
| **Maturity** | Features and APIs may change before GA |
| **Scale** | Performance characteristics at large scale are still being validated |

> [!NOTE]
> Graph in Microsoft Fabric is in **public preview**. Evaluate it for exploratory analysis and pilot projects, but plan for potential changes before relying on it in production.

> [!NOTE]
> **NL2GQL is a sign-up preview feature** — it is not automatically available to all tenants. GA timeline, supported languages, and stable API surface have not been publicly confirmed. For workshop demos, it is safer to use **Data Agent with Ontology source** (which internally uses Graph) rather than relying on direct NL2GQL access.

---

## 7. Plan — Enterprise Planning in Fabric

**Plan** brings **EPM/CPM** (Enterprise Performance Management / Corporate Performance Management) capabilities directly into Microsoft Fabric. For the first time, budgets, forecasts, scenarios, and actuals live in the **same environment** — governed by the same ontology, accessible to the same AI agents.

### 7.1 What is Plan?

Previously, enterprise planning data lived in separate tools — Anaplan, Adaptive Insights, SAP BPC, or spreadsheets. This created a disconnect: actuals in one system, forecasts in another, and no unified semantic layer across both.

Plan changes this by embedding planning capabilities within Fabric, so planning data is part of the same governance, semantic, and AI framework as the rest of your data estate.

### 7.2 Key Sub-Features

| Feature | Description |
|---------|-------------|
| **Planning Sheets** | Spreadsheet-like planning interface for creating and editing budgets, forecasts, and targets |
| **PowerTable** | Structured data tables for planning — more rigid than sheets, better for governed planning workflows |
| **Intelligence Sheets** | AI-enhanced planning with predictions, anomaly detection, and scenario modeling |

### 7.3 Architecture

```
ERP / CRM / Operational Data
  → OneLake / Semantic Model
  → Fabric IQ Plan
  → Planning Sheets / PowerTable / Intelligence Sheets
  → Data Agent
  → Forecast / Variance / What-if Analysis
```

Plan integrates with the semantic model and ontology, so planning concepts (budget, forecast, scenario, variance) are part of the shared business vocabulary that AI agents understand.

### 7.4 What Plan Enables

Plan brings planning and analytics together, enabling questions that span both actuals and forecasts:

| Example Question | What It Requires |
|-----------------|------------------|
| *"What caused this month's budget variance?"* | Compare actuals vs budget, identify drivers |
| *"Compare profit margins under a headcount increase scenario"* | Scenario modeling with what-if analysis |
| *"Explain regions with the largest plan-vs-actual gaps"* | Variance analysis across geographic hierarchy |
| *"What is the forecasted revenue impact of losing our top 3 suppliers?"* | Combine supply chain graph with forecast data |
| *"How does Q3 forecast compare to Q3 last year actuals?"* | Cross-period comparison with consistent definitions |

Because Plan data lives in the same Fabric environment, **Data Agents** can query across actuals and forecasts seamlessly — no need to export data between systems.

### 7.5 Limitations

| Limitation | Detail |
|-----------|--------|
| **Status** | Preview |
| **Private Link** | Not supported |
| **Direct Lake semantic model** | Requires additional configuration |
| **My workspace** | Not supported |
| **Region availability** | Some regions unsupported (e.g., Japan West) |

> [!NOTE]
> Plan is in **preview**. Check [region availability](https://learn.microsoft.com/en-us/fabric/iq/) and feature support before deploying for your organization.

---

## 8. Data Agents and Operations Agents

Fabric IQ powers two types of AI agents that consume the ontology to understand and interact with your business.

### 8.1 Data Agents — Virtual Analysts

**Data Agents** are AI agents that can query the business state in natural language. They act as virtual analysts — you ask them a question, and they retrieve the answer by combining the ontology (for meaning) with the underlying data (for values).

#### How Data Agents Work

```
┌──────────────────────────────────────────────────────────┐
│  User Question: "How many active Gold customers         │
│                  are in Europe?"                         │
└───────────────────────────┬──────────────────────────────┘
                            │
                            ▼
┌──────────────────────────────────────────────────────────┐
│  Data Agent                                              │
│                                                          │
│  1. Parse question                                       │
│  2. Consult Ontology:                                    │
│     - "active" → last_order_date within 90 days          │
│     - "Gold" → lifetime_value $50,000–$199,999           │
│     - "customer" → Customer entity                       │
│     - "Europe" → Geographic hierarchy: Region = Europe   │
│  3. Generate query against OneLake data                  │
│  4. Execute and return results                           │
└───────────────────────────┬──────────────────────────────┘
                            │
                            ▼
┌──────────────────────────────────────────────────────────┐
│  Answer: "There are 1,247 active Gold customers          │
│           in Europe as of today."                        │
└──────────────────────────────────────────────────────────┘
```

#### Data Agent Example Queries

| Natural Language Question | Ontology Concepts Used |
|---|---|
| *"What is our revenue by product category this quarter?"* | Revenue (measure), Product → Category (hierarchy), Time → Quarter (hierarchy) |
| *"Which customers haven't ordered in 60 days?"* | Customer (entity), Order (entity), Customer → places → Order (relationship), 60-day inactivity (rule variant) |
| *"Show me the top 5 suppliers by on-time delivery rate"* | Supplier (entity), on_time_delivery_rate (property), ranking logic |
| *"How does churn compare between Gold and Platinum segments?"* | Churn (rule), Segment (property with rules: Gold, Platinum), comparison |
| *"What is the average order value for enterprise customers in APAC?"* | Order (entity), value (property), Enterprise (segment rule), APAC (geographic hierarchy) |

The key insight: **Data Agents don't just query data — they understand the business context of the question.** The ontology bridges the gap between natural language and data.

### 8.2 Operations Agents — Autonomous Actions

**Operations Agents** go beyond querying — they **monitor, reason, and act**. They are autonomous agents that watch live business conditions and take actions based on business logic defined in the ontology.

#### How Operations Agents Work

```
┌───────────────────────────────────────────────────────────────┐
│  Operations Agent                                             │
│                                                               │
│  1. MONITOR: Watch real-time data streams                     │
│     - Inventory levels, order patterns, sensor data           │
│                                                               │
│  2. REASON: Evaluate against ontology rules/triggers          │
│     - "Inventory for Product X below reorder point"           │
│     - "Customer Y inactive for 60+ days"                      │
│                                                               │
│  3. ACT: Execute predefined actions                           │
│     - Generate purchase order                                 │
│     - Notify customer success team                            │
│     - Adjust pricing in the catalog                           │
│     - Reroute shipment to alternate warehouse                 │
│                                                               │
│  4. AUDIT: Log every decision and action for review           │
│     - What triggered the action                               │
│     - What data was evaluated                                 │
│     - What action was taken                                   │
│     - What the outcome was                                    │
└───────────────────────────────────────────────────────────────┘
```

#### Operations Agent Scenarios

| Scenario | Trigger (from Ontology) | Autonomous Action |
|---|---|---|
| **Supply chain disruption** | Supplier lead time exceeds threshold by 50% | Identify alternate suppliers, generate emergency PO, notify procurement team |
| **Dynamic pricing** | Competitor price drops 15% on comparable product | Calculate margin-safe price, update catalog, notify sales team |
| **Customer retention** | High-value customer inactive for 45+ days | Create retention offer, assign to account manager, schedule outreach |
| **Inventory optimization** | Regional warehouse stock below safety threshold | Trigger transfer from nearest warehouse with surplus, update delivery estimates |
| **Fraud detection** | Order value exceeds 5× customer average + new shipping address | Hold order, flag for review, send verification email to customer |
| **SLA management** | Support ticket approaching SLA breach (< 2 hours remaining) | Escalate to senior agent, send proactive status update to customer |

#### Data Agents vs Operations Agents

| Aspect | Data Agents | Operations Agents |
|---|---|---|
| **Primary function** | Answer questions (query) | Monitor and act (automate) |
| **Interaction** | Reactive (responds to user questions) | Proactive (monitors conditions continuously) |
| **Output** | Insights, reports, answers | Actions, workflows, notifications |
| **Human involvement** | Human asks, agent answers | Agent acts autonomously (with governance) |
| **Complexity** | Moderate — query generation + ontology | High — real-time monitoring + reasoning + action |
| **Maturity** | More mature, available in preview | Emerging, more advanced capabilities coming |
| **Risk level** | Low — read-only operations | Higher — modifies business state |
| **Governance need** | Standard — audit queries | Critical — audit all actions, approval workflows |

> [!IMPORTANT]
> Operations Agents are powerful but must be governed carefully. Because they can take actions that affect business operations (changing prices, creating orders, rerouting shipments), they require:
> - Clear approval workflows for high-impact actions
> - Comprehensive audit trails
> - Escalation paths to human decision-makers
> - Guardrails on what actions they can take autonomously

---

## 9. Architecture Deep Dive

Fabric IQ fits into Microsoft Fabric's architecture as the **middle layer** — the bridge between raw data and intelligent applications.

### The Three-Layer Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  Layer 3: Intelligent Agents & Applications                  │
│                                                              │
│  ┌──────────────────┐  ┌──────────────────────────────────┐  │
│  │   Data Agents    │  │   Operations Agents              │  │
│  │   (Query &       │  │   (Monitor, Reason, & Act)       │  │
│  │    Analyze)      │  │                                  │  │
│  └────────┬─────────┘  └────────────────┬─────────────────┘  │
│           │                              │                    │
│           ▼                              ▼                    │
│  ┌──────────────────────────────────────────────────────────┐│
│  │  Copilot, Custom Apps, Power BI, Power Automate,        ││
│  │  External AI Systems                                     ││
│  └──────────────────────────────────────────────────────────┘│
│                                                              │
├══════════════════════════════════════════════════════════════╡
│                                                              │
│  Layer 2: Ontology / Semantic Layer (Fabric IQ)              │
│                                                              │
│  ┌────────────┐  ┌──────────────┐  ┌──────────────────────┐ │
│  │  Entities  │  │ Relationships│  │  Rules & Triggers    │ │
│  │            │  │              │  │                      │ │
│  │  Customer  │  │  places ──→  │  │  "Active = ordered   │ │
│  │  Product   │  │  contains →  │  │   in last 90 days"   │ │
│  │  Order     │  │  supplied →  │  │                      │ │
│  │  Supplier  │  │  manages →   │  │  "Gold = LTV > $50K" │ │
│  └────────────┘  └──────────────┘  └──────────────────────┘ │
│                                                              │
│  ┌──────────────────────┐  ┌───────────────────────────────┐│
│  │  Hierarchies         │  │  Semantic Model Bridge        ││
│  │  (Geo, Product, Time)│  │  (Power BI ↔ Ontology)        ││
│  └──────────────────────┘  └───────────────────────────────┘│
│                                                              │
├══════════════════════════════════════════════════════════════╡
│                                                              │
│  Layer 1: Unified Data Estate (OneLake)                      │
│                                                              │
│  ┌──────────────────────────────────────────────────────────┐│
│  │              OneLake (Delta Lake / Parquet)               ││
│  │                                                          ││
│  │  ┌──────────────┐ ┌──────────────┐ ┌──────────────────┐ ││
│  │  │  Lakehouse   │ │  Warehouse   │ │  Eventhouse      │ ││
│  │  │  (Raw +      │ │  (Structured │ │  (Real-time      │ ││
│  │  │   Refined)   │ │   SQL)       │ │   Streaming)     │ ││
│  │  └──────────────┘ └──────────────┘ └──────────────────┘ ││
│  │                                                          ││
│  │  ┌──────────────────────────────────────────────────┐    ││
│  │  │  Shortcuts (ADLS, S3, GCS, Dataverse, etc.)      │    ││
│  │  └──────────────────────────────────────────────────┘    ││
│  └──────────────────────────────────────────────────────────┘│
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### Layer-by-Layer Explanation

#### Layer 1: Unified Data Estate (OneLake)

This is the **foundation** — all your organization's data in one place. OneLake stores data in open formats (Delta Lake, Parquet) and supports multiple compute engines (Lakehouse for Spark, Warehouse for T-SQL, Eventhouse for KQL).

**Role in the architecture:** Provides the raw and structured data that the ontology maps to. Without OneLake, there's no data for the ontology to describe.

#### Layer 2: Ontology / Semantic Layer (Fabric IQ)

This is the **intelligence layer** — it adds meaning to the raw data. The ontology defines what entities exist, how they relate, what rules govern them, and what actions should be triggered by specific conditions.

**Role in the architecture:** Bridges the gap between "tables and columns" (Layer 1) and "business understanding" (Layer 3). It translates data into business concepts.

#### Layer 3: Intelligent Agents & Applications

This is the **action layer** — where value is delivered. Data Agents answer questions, Operations Agents take actions, and applications consume the ontology to provide intelligent features.

**Role in the architecture:** Consumes the ontology to understand business context, then uses that understanding to provide intelligent responses and automation.

### How a Question Flows Through the Architecture

Here's a complete trace of how a question flows through all three layers:

```
User: "Show me our at-risk enterprise customers in Europe this quarter"

Step 1 (Layer 3 - Agent):
  → Data Agent receives the natural language question

Step 2 (Layer 2 - Ontology):
  → Agent consults ontology for definitions:
     "at-risk" = active customer with 50%+ drop in order frequency
     "enterprise" = customer with annual revenue > $100K
     "Europe" = Geographic hierarchy: Region = Europe
     "this quarter" = Time hierarchy: current quarter

Step 3 (Layer 1 - Data):
  → Agent generates query against OneLake:
     SELECT c.name, c.email, c.region, c.annual_revenue,
            c.order_freq_change
     FROM customers c
     WHERE c.region_group = 'Europe'
       AND c.annual_revenue > 100000
       AND c.last_order_date >= DATEADD(day, -90, GETDATE())
       AND c.order_freq_change <= -0.50
       AND c.last_order_date >= '<quarter_start>'

Step 4 (Layer 3 - Response):
  → Agent returns formatted results with business context:
     "There are 23 at-risk enterprise customers in Europe this quarter.
      Top 3 by revenue: Acme Corp ($2.1M), GlobalTech ($1.8M), ..."
```

---

## 10. Building an Ontology — Step by Step

This section walks through the process of building an ontology in Fabric IQ, based on the [Microsoft Learn lab](https://microsoftlearning.github.io/mslearn-fabric/Instructions/Labs/24-build-ontology-semantic-model.html).

> [!NOTE]
> Fabric IQ is currently in **preview**. The interface and steps described here may change as the feature evolves toward general availability. Always refer to the [official documentation](https://learn.microsoft.com/en-us/fabric/iq/) for the most current guidance.

### Prerequisites

Before you begin, ensure you have:

| Requirement | Description |
|---|---|
| **Microsoft Fabric capacity** | A Fabric trial or paid capacity (F2 or higher) |
| **Fabric workspace** | A workspace with contributor or higher permissions |
| **Sample data** | Data loaded into a Lakehouse or Warehouse |
| **Power BI semantic model** | A semantic model built on your sample data |
| **Preview features enabled** | Fabric IQ preview must be enabled in your tenant |

### Step 1: Create a Workspace

1. Navigate to [Microsoft Fabric](https://app.fabric.microsoft.com)
2. Click **Workspaces** in the left navigation
3. Click **+ New workspace**
4. Name your workspace (e.g., `FabricIQ-Lab`)
5. Ensure it is assigned to a Fabric capacity (trial or paid)
6. Click **Apply**

### Step 2: Set Up Sample Data in a Lakehouse

1. In your workspace, click **+ New item** → **Lakehouse**
2. Name it (e.g., `SalesLakehouse`)
3. Upload or create sample data tables:

**Example: Customers Table**

| Column | Type | Description |
|---|---|---|
| `customer_id` | INT | Unique identifier |
| `name` | STRING | Customer name |
| `email` | STRING | Contact email |
| `segment` | STRING | Bronze, Silver, Gold, Platinum |
| `region` | STRING | Geographic region |
| `country` | STRING | Country |
| `lifetime_value` | DECIMAL | Total revenue from customer |
| `first_order_date` | DATE | Date of first purchase |
| `last_order_date` | DATE | Date of most recent purchase |

**Example: Orders Table**

| Column | Type | Description |
|---|---|---|
| `order_id` | INT | Unique identifier |
| `customer_id` | INT | Foreign key to Customers |
| `order_date` | DATE | Date order was placed |
| `total_amount` | DECIMAL | Order total |
| `status` | STRING | Pending, Shipped, Delivered, Cancelled |
| `product_category` | STRING | Category of products ordered |

**Example: Products Table**

| Column | Type | Description |
|---|---|---|
| `product_id` | INT | Unique identifier |
| `name` | STRING | Product name |
| `category` | STRING | Product category |
| `subcategory` | STRING | Product subcategory |
| `price` | DECIMAL | Unit price |
| `cost` | DECIMAL | Unit cost |
| `supplier_id` | INT | Foreign key to Suppliers |

### Step 3: Create a Semantic Model in Power BI

1. From the Lakehouse SQL analytics endpoint, click **New semantic model** (or navigate via Power BI)
2. Select the tables you want to include (Customers, Orders, Products)
3. Define relationships between tables:
   - `Customers.customer_id` → `Orders.customer_id` (one-to-many)
   - `Products.product_id` → `Orders.product_id` (one-to-many if applicable)
4. Add measures if needed (e.g., `Total Revenue = SUM(Orders[total_amount])`)
5. Save the semantic model

### Step 4: Open Fabric IQ

1. In your Fabric workspace, look for the **Fabric IQ** experience (preview)
2. Click **+ New item** → **Ontology** (or equivalent option depending on the current UI)
3. Select the workspace where your semantic model lives

### Step 5: Create Entity Types from the Semantic Model

1. Choose the option to **import from semantic model**
2. Select your Power BI semantic model
3. Fabric IQ auto-generates entity types based on the model's tables:
   - Each table becomes a candidate entity type
   - Columns become properties
   - Existing relationships are detected
4. Review the auto-generated entities:
   - Rename entities to match business terminology if needed
   - Add descriptions to each entity type
   - Remove any entities that aren't business-relevant (staging tables, etc.)

### Step 6: Define Relationships Between Entities

1. Review the auto-detected relationships from the semantic model
2. Add any missing relationships:
   - Customer → *places* → Order
   - Order → *contains* → Product
3. Set relationship cardinality (one-to-one, one-to-many, many-to-many)
4. Add descriptions to relationships ("A customer places zero or more orders")

### Step 7: Add Business Rules

1. Navigate to the Rules section for an entity type
2. Add computed properties:
   - `is_active`: TRUE if `last_order_date` is within 90 days
   - `customer_segment`: Based on `lifetime_value` ranges
3. Add validation rules:
   - `lifetime_value` must be >= 0
   - `email` must be a valid email format

### Step 8: Test with a Data Agent

1. Open a Data Agent connected to your ontology
2. Ask natural language questions:
   - *"How many active customers do we have?"*
   - *"What is the total revenue by product category?"*
   - *"Which Gold customers haven't ordered in the last 30 days?"*
3. Verify that the agent uses ontology definitions (not just raw column names)
4. Check that business rules are applied correctly

---

## 11. No-Code Ontology Modeling

One of Fabric IQ's key design principles is **accessibility**. Building and maintaining an ontology should not require a data engineer or developer — business experts who understand the domain should be able to model it directly.

### Visual Ontology Builder

Fabric IQ provides a **visual, drag-and-drop interface** for ontology modeling:

| Feature | Description |
|---|---|
| **Entity designer** | Create and configure entity types visually |
| **Relationship mapper** | Draw connections between entities with point-and-click |
| **Property editor** | Add, modify, and describe properties with forms |
| **Rule builder** | Define business rules using a guided, expression-based interface |
| **Hierarchy viewer** | Visualize and manage hierarchical structures |
| **Ontology graph** | See the entire ontology as an interactive graph |

### Who Should Model the Ontology?

| Role | Contribution |
|---|---|
| **Business Analyst** | Defines entities and properties based on domain knowledge |
| **Domain Expert (SME)** | Validates definitions, adds business rules, catches edge cases |
| **Data Engineer** | Maps entities to underlying data sources, optimizes queries |
| **Data Governance Lead** | Ensures consistency, manages permissions, tracks changes |
| **AI Developer** | Tests agent grounding, provides feedback on ontology quality |

The ideal approach is **collaborative**: business experts define what things mean, data engineers map those definitions to data, and governance leads ensure consistency.

### Governance Features for Ontology Modeling

| Feature | Purpose |
|---|---|
| **Version control** | Track changes to the ontology over time; roll back if needed |
| **Change history** | See who changed what and when |
| **Lineage tracking** | Understand how entities map to underlying data sources |
| **Permission management** | Control who can view, edit, or publish ontology changes |
| **Review workflows** | Require approval before ontology changes go live |

---

## 12. Governance and Compliance

As the **single source of truth** for business definitions, the ontology must be governed carefully. Incorrect or inconsistent definitions can propagate errors across every AI agent and application that consumes the ontology.

### Governance Capabilities

| Capability | Description |
|---|---|
| **Centralized definition management** | All business definitions live in one place, not scattered across documents and spreadsheets |
| **Role-based access control** | Different levels of access: Viewer (read-only), Contributor (edit), Owner (manage) |
| **Lineage tracking** | Track how ontology entities connect to underlying data sources, semantic models, and agents |
| **Version control** | Every change to the ontology is versioned; previous versions can be compared and restored |
| **Audit trails** | Complete log of who made what changes and when |
| **Change approval workflows** | Critical changes require review and approval before publication |
| **Impact analysis** | Before changing a definition, see which agents, reports, and applications would be affected |

### Governance Best Practices

1. **Assign an ontology owner** — Someone responsible for the overall quality and consistency of the ontology
2. **Establish naming conventions** — Consistent entity and property naming (e.g., PascalCase for entities, snake_case for properties)
3. **Require descriptions** — Every entity, property, and relationship should have a human-readable description
4. **Review before publish** — Changes should be reviewed by at least one domain expert before going live
5. **Monitor agent usage** — Track which ontology concepts are used most by agents to prioritize refinement
6. **Regular audits** — Quarterly review of the ontology to ensure definitions still match business reality
7. **Document exceptions** — When a definition doesn't cover an edge case, document it explicitly

### Compliance Considerations

| Area | How Fabric IQ Helps |
|---|---|
| **Regulatory reporting** | Consistent definitions for regulated metrics (revenue, churn, customer count) |
| **GDPR / Privacy** | Entities can be annotated with sensitivity labels; lineage shows where PII flows |
| **SOX compliance** | Audit trails demonstrate controls over financial definitions |
| **Industry standards** | Ontology can align entity definitions with industry-standard vocabularies |

---

## 13. Implementation Reality: Using Fabric IQ from GitHub Copilot

Understanding the **actual implementation paths** available today is critical for planning workshops, demos, and production deployments. This section provides an evidence-based assessment based on official Microsoft Learn documentation and public resources as of April 2026.

### The Key Insight

The most important finding is that **the closest path from GitHub Copilot to Fabric IQ is through the Data Agent MCP**, not through direct Ontology or Graph access:

```
GitHub Copilot Agent Mode
  → Data Agent MCP Server
    → Fabric Data Agent (GA since March 2026)
      → Ontology / Graph / Lakehouse / Warehouse / Semantic Model
```

This means GitHub Copilot doesn't directly "see" the Ontology or Graph — it talks to a Data Agent, and the Data Agent uses the Ontology and Graph internally to understand business context and generate queries.

### Evidence-Based Implementation Matrix

| Component | GitHub Copilot Access | Shortest Reproducible Path | Status |
|-----------|----------------------|---------------------------|--------|
| **Data Agent** | ✅ Confirmed | VS Code → Data Agent MCP → Data Agent | Official Learn guide with VS Code Agent Mode |
| **Ontology** | ⚠️ Partial | VS Code → Data Agent MCP → Ontology (as source) | Ontology is a Data Agent source; no direct Copilot-to-Ontology path |
| **Graph** | 🔬 Exploratory | Custom MCP → Graph GQL API | GQL/NL2GQL APIs exist but no official Copilot sample |
| **Plan** | ❌ Unconfirmed | No public API / MCP / sample found | Preview constraints and region info only |
| **Core MCP** | ✅ Confirmed | VS Code → Core MCP Server | Official quickstart |
| **Pro-Dev MCP** | ✅ Confirmed | VS Code → Pro-Dev MCP Server | Official quickstart |
| **Remote Power BI MCP** | ✅ Confirmed | VS Code → Remote Power BI MCP | Official Learn guide |
| **GraphQL Local MCP** | ✅ Confirmed | VS Code → Local GraphQL MCP → Fabric GraphQL API | Official tutorial |

### Recommended Implementation Order

Based on the evidence, the safest implementation order for workshops and production pilots is:

| Phase | What to Implement | Why |
|:-----:|-------------------|-----|
| **1** | Ontology + Data Agent + VS Code Agent Mode (via Data Agent MCP) | This is the most officially documented and reproducible path to Fabric IQ from GitHub Copilot |
| **2** | Core MCP + Pro-Dev MCP + Remote Power BI MCP + GraphQL Local MCP | These add workspace management, development workflows, semantic model access, and API-first queries |
| **3** | Copilot Studio connected agent + Foundry Agent Service | These add runtime deployment surfaces for end users (Teams, M365, custom apps) |

> [!WARNING]
> **Graph direct access** and **Plan** should be treated as **exploratory/experimental tracks**, not primary demo paths. Graph has GQL/NL2GQL APIs but no official GitHub Copilot integration sample. Plan has no public API or MCP surface yet.

### Tenant Governance Requirements

Fabric IQ features — especially Ontology, Data Agents, and Graph — require specific **tenant settings** to be enabled:

| Setting | Why It's Needed | What Happens Without It |
|---------|----------------|------------------------|
| **"Data sent to Azure OpenAI can be processed outside your capacity's geographic region"** | Ontology, Data Agent, and related AI features may send data to Azure OpenAI endpoints outside your region | `403 Forbidden - Disallowed` error when using Data Agents or Ontology features |
| **"Data sent to Azure OpenAI can be stored outside your capacity's geographic region"** | Some AI processing requires temporary data storage | Similar 403 errors on AI-powered features |
| **Data Agent tenant setting** | Enables the Data Agent feature for users | Data Agent option not visible in workspace |
| **Graph tenant setting** | Enables Graph preview features | Graph features not available |

> [!IMPORTANT]
> **Fabric IQ evaluation should always be planned alongside tenant governance review.** These settings affect data residency and compliance, so involve your tenant admin and data governance team before enabling them.

---

## 14. Current Status and Limitations

As of 2025, Fabric IQ is in **public preview**. Understanding what's available now versus what's coming is important for planning.

### What's Available Now (Preview)

| Feature | Status | Notes |
|---|---|---|
| **Ontology creation** | ✅ Preview | Create entity types, properties, relationships, rules |
| **Data binding** | ✅ Preview | Bind ontology to OneLake, Eventhouse, semantic models |
| **Semantic model import** | ✅ Preview | Bootstrap ontology from Power BI semantic models |
| **Visual ontology builder** | ✅ Preview | No-code, drag-and-drop interface |
| **Data Agent integration** | ✅ Preview | Query the ontology with natural language |
| **Basic rules** | ✅ Preview | Computed properties, business rules, Activator integration |
| **Ontology viewer** | ✅ Preview | Visualize the ontology as a graph |
| **Graph in Microsoft Fabric** | ✅ Preview | Labeled property graph, GQL, NL2GQL |
| **Plan (EPM/CPM)** | ✅ Preview | Planning Sheets, PowerTable, Intelligence Sheets |

### What's Coming (Planned / Emerging)

| Feature | Status | Notes |
|---|---|---|
| **Operations Agents** | 🔄 Emerging | Autonomous monitoring and action — more capabilities coming |
| **Advanced triggers** | 🔄 Planned | Real-time triggers connected to Eventhouse / streaming data |
| **Cross-workspace ontologies** | 🔄 Planned | Share ontologies across multiple workspaces |
| **Ontology marketplace** | 🔄 Planned | Pre-built ontology templates for common industries |
| **Advanced governance** | 🔄 Planned | Full change approval workflows, impact analysis |
| **General Availability (GA)** | 🔜 TBD | Date not yet announced |

### Known Limitations

| Component | Limitation | Impact |
|-----------|-----------|--------|
| **Ontology** | Manual refresh needed after upstream data updates | Entity data may be stale until refresh is triggered |
| **Graph** | No schema evolution support | Structure changes require re-ingest into a new model |
| **Graph** | Public preview — no SLA, not for production | Evaluate only; plan for changes before GA |
| **Data agent** | Read-only queries only (no CREATE/UPDATE/DELETE) | Cannot modify data through agents |
| **Data agent** | No unstructured file support | Cannot query PDFs, images, documents |
| **Data agent** | Limited non-English language support | Best results in English |
| **Data agent** | Response row count limits | Large result sets may be truncated |
| **Plan** | Private Link not supported | Cannot use Plan behind private endpoints |
| **Plan** | Direct Lake semantic model needs extra config | Additional setup steps required |
| **Plan** | Some regions unsupported (e.g., Japan West) | Check region availability before deployment |
| **MCP Servers** | Both Core and Pro-Dev are preview | Configuration and features may change before GA |

> [!WARNING]
> Because Fabric IQ is in preview, features may change, be added, or be removed before general availability. Do not depend on preview features for production workloads without a fallback plan. Always check the [official documentation](https://learn.microsoft.com/en-us/fabric/iq/) for the latest status.

---

## 15. Hands-On Exercises

### Exercise 1: Read the Fabric IQ Documentation

**Objective:** Familiarize yourself with the official Fabric IQ documentation.

**Steps:**

1. Open the Fabric IQ documentation: [https://learn.microsoft.com/en-us/fabric/iq/](https://learn.microsoft.com/en-us/fabric/iq/)
2. Read through the following sections:
   - **Overview** — What is Fabric IQ?
   - **Concepts** — Ontology, entities, relationships, rules
   - **Get started** — Prerequisites and setup
3. Take notes on:
   - What concepts are familiar from Module 01 (Microsoft Fabric Overview)?
   - What concepts are new?
   - What questions do you have?

**Key questions to answer:**

- [ ] What is the difference between a semantic model and an ontology?
- [ ] How does Fabric IQ relate to OneLake?
- [ ] What types of entities can you create?
- [ ] How do business rules work in the ontology?

---

### Exercise 2: Build an Ontology from a Semantic Model (Lab)

**Objective:** Follow the official Microsoft Learn lab to build an ontology from a Power BI semantic model.

**Lab Link:** [Build an Ontology from a Semantic Model](https://microsoftlearning.github.io/mslearn-fabric/Instructions/Labs/24-build-ontology-semantic-model.html)

**Steps:**

1. Navigate to the lab URL above
2. Follow the step-by-step instructions in the lab
3. Key milestones to reach:
   - [ ] Created a Fabric workspace with capacity
   - [ ] Set up a Lakehouse with sample data
   - [ ] Created a Power BI semantic model
   - [ ] Opened Fabric IQ and created an ontology
   - [ ] Imported entity types from the semantic model
   - [ ] Defined relationships between entities
   - [ ] Tested queries against the ontology

**Reflection questions after completing the lab:**

- How did the auto-generation from the semantic model save time?
- Were there any entities or relationships that the system missed?
- How would you modify the ontology for your own organization's data?

#### Official Sample Dataset: Lakeshore Retail

Microsoft provides the **Lakeshore Retail** sample dataset for Fabric IQ tutorials. This dataset includes:

| File | Description | Key Columns |
|------|-------------|-------------|
| `DimStore.csv` | Store locations and attributes | StoreId, StoreName, Region, City |
| `DimProducts.csv` | Product catalog | ProductId, ProductName, Category, Price |
| `FactSales.csv` | Sales transactions | SalesId, StoreId, ProductId, DateKey, Revenue, Units |
| `Freezer.csv` | Freezer equipment per store | FreezerId, StoreId, Model, InstallDate |
| `FreezerTelemetry.csv` | Real-time temperature readings | FreezerId, Timestamp, Temperature, Humidity |

This dataset is used in the official **Ontology tutorial** to demonstrate:
- Building an Ontology from sales and telemetry data
- Creating Graph relationships between stores, products, and freezers
- Building a Data Agent grounded in the Ontology
- Cross-domain reasoning (e.g., correlating freezer temperature with sales performance)

> [!TIP]
> Start with the Lakeshore Retail dataset for your first Fabric IQ exploration. It's small enough to set up quickly but rich enough to demonstrate Ontology, Graph, and Data Agent capabilities together.

---

### Exercise 3: Create Entity Types and Relationships

**Objective:** Practice creating custom entity types and relationships from scratch (not from a semantic model import).

**Scenario:** You are building an ontology for a fictional company called **NorthStar Electronics** that sells consumer electronics online.

**Tasks:**

1. **Create the following entity types:**

   | Entity Type | Key Properties | Description |
   |---|---|---|
   | `Customer` | name, email, segment, lifetime_value, signup_date | A person who has created an account |
   | `Product` | name, SKU, category, price, stock_level | An item available for purchase |
   | `Order` | order_date, total, status, shipping_method | A purchase transaction |
   | `Review` | rating (1-5), comment, review_date | A customer review of a product |
   | `Warehouse` | name, location, capacity, utilization | A storage facility for inventory |

2. **Define the following relationships:**

   | From Entity | Relationship | To Entity | Cardinality |
   |---|---|---|---|
   | Customer | places | Order | One-to-Many |
   | Order | contains | Product | Many-to-Many |
   | Customer | writes | Review | One-to-Many |
   | Review | about | Product | Many-to-One |
   | Warehouse | stores | Product | Many-to-Many |

3. **Add business rules:**

   | Rule Name | Entity | Definition |
   |---|---|---|
   | `is_active` | Customer | TRUE if last order within 90 days |
   | `is_vip` | Customer | TRUE if lifetime_value > $5,000 |
   | `is_low_stock` | Product | TRUE if stock_level < 10 |
   | `is_overdue` | Order | TRUE if status = 'Pending' and order_date > 7 days ago |

---

### Exercise 4: Explore the Ontology Viewer

**Objective:** Navigate and understand your ontology visually using the Fabric IQ ontology viewer.

**Steps:**

1. Open your ontology in Fabric IQ
2. Switch to the **Graph View** (if available) to see entities as nodes and relationships as edges
3. Explore the following:
   - [ ] Click on an entity node to see its properties
   - [ ] Follow relationship edges to understand how entities connect
   - [ ] Look for the hierarchy views (geographic, product, time)
   - [ ] Find the rules defined for each entity
4. Answer these questions:
   - How many entity types are in your ontology?
   - Which entity has the most relationships?
   - Can you trace the path from Customer → Order → Product → Warehouse?
   - What business rules are defined and which entities do they apply to?

---

## 16. Key Takeaways

After completing this module, you should understand:

| # | Takeaway |
|---|---|
| 1 | **Data unification ≠ meaning unification.** OneLake solves where data lives; Fabric IQ solves what data means. |
| 2 | **Ontologies are the foundation.** A structured, machine-readable business vocabulary is essential for reliable AI agents. |
| 3 | **The IQ Trifecta matters.** Foundry IQ (knowledge), Work IQ (personalization), and Fabric IQ (semantics) work together to create truly intelligent AI. |
| 4 | **Semantic model reuse is a superpower.** 20M+ Power BI semantic models can bootstrap ontologies, dramatically reducing time-to-value. |
| 5 | **Two types of agents.** Data Agents query; Operations Agents act. Both are grounded in the shared ontology. |
| 6 | **Business experts should model ontologies.** No-code tooling makes ontology creation accessible to domain experts, not just engineers. |
| 7 | **Governance is critical.** As the single source of truth, the ontology must be versioned, audited, and carefully managed. |
| 8 | **Fabric IQ is in preview.** Evaluate and pilot now, but plan for changes before GA. |
| 9 | **Graph enables cross-domain reasoning.** Multi-hop relationship queries that would require complex SQL JOINs become simple path expressions in Graph. |
| 10 | **Plan unifies planning and analytics.** Budgets, forecasts, and actuals live in the same Fabric environment, enabling AI-powered variance analysis. |

---

## 17. What's Next?

In **Module 08: IQ Series Learning Path**, we will explore:

- The complete Microsoft IQ Series video and learning content
- Deep dives into each IQ layer (Foundry IQ, Work IQ, Fabric IQ)
- Advanced ontology patterns and best practices
- Real-world case studies of ontology-driven AI agents
- Building end-to-end intelligent applications with the IQ Trifecta

---

## 18. Resources

### Official Documentation

| Resource | Link |
|---|---|
| **Fabric IQ Overview** | [https://learn.microsoft.com/en-us/fabric/iq/](https://learn.microsoft.com/en-us/fabric/iq/) |
| **Microsoft Fabric Documentation** | [https://learn.microsoft.com/en-us/fabric/](https://learn.microsoft.com/en-us/fabric/) |
| **Power BI Semantic Models** | [https://learn.microsoft.com/en-us/power-bi/connect-data/service-datasets-understand](https://learn.microsoft.com/en-us/power-bi/connect-data/service-datasets-understand) |
| **Azure AI Foundry** | [https://learn.microsoft.com/en-us/azure/ai-studio/](https://learn.microsoft.com/en-us/azure/ai-studio/) |

### Hands-On Labs

| Lab | Link |
|---|---|
| **Build an Ontology from a Semantic Model** | [https://microsoftlearning.github.io/mslearn-fabric/Instructions/Labs/24-build-ontology-semantic-model.html](https://microsoftlearning.github.io/mslearn-fabric/Instructions/Labs/24-build-ontology-semantic-model.html) |

### Videos and Announcements

| Resource | Description |
|---|---|
| **Microsoft Ignite 2025 Keynote** | Fabric IQ announcement and demo |
| **IQ Series** | Multi-part learning series covering all three IQ layers |

### Community and Learning

| Resource | Description |
|---|---|
| **Microsoft Fabric Community** | [https://community.fabric.microsoft.com/](https://community.fabric.microsoft.com/) |
| **Microsoft Learn — Fabric Learning Path** | [https://learn.microsoft.com/en-us/training/fabric/](https://learn.microsoft.com/en-us/training/fabric/) |
| **GitHub — Fabric Samples** | Sample notebooks, scripts, and templates for Fabric |

---

> **Module 07 Complete.** You now understand why unified data without unified meaning is incomplete, how Fabric IQ provides that meaning through ontologies, and how AI agents consume ontologies to deliver reliable, consistent intelligence. Next up: the IQ Series Learning Path.
