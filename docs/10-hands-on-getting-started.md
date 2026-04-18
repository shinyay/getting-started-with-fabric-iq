# Module 10: Hands-On Getting Started — End-to-End Walkthrough

> From zero to a working analytics pipeline with AI agents

---

## 1. What You'll Build

This is the **capstone module** of the entire curriculum. Over the next 60 minutes, you will build a complete, end-to-end analytics system that combines everything you've learned in Modules 01–09. By the time you finish, you will have a **working conversational analytics pipeline** — one where you can ask natural-language questions about your data and get answers powered by Microsoft Fabric, Data Agents, and GitHub Copilot.

### The Complete Pipeline

```
Sample Data → Lakehouse → Warehouse → Data Agent → Copilot
     ↓              ↓            ↓          ↓          ↓
Upload CSV   Spark ETL   SQL Views   AI Instructions  Query
```

Here's what each stage does:

| Stage | What Happens | Fabric Item | Time |
|-------|-------------|-------------|:----:|
| **1. Sample Data** | You create three CSV files representing an e-commerce business | Local files | 5 min |
| **2. Lakehouse** | Upload CSVs to a Fabric Lakehouse (OneLake storage) | Lakehouse | 10 min |
| **3. Warehouse / SQL Endpoint** | Query the data via the SQL Analytics Endpoint | SQL Endpoint | 5 min |
| **4. Data Agent** | Build an AI agent with instructions and example queries | Data Agent | 15 min |
| **5. Copilot** | Ask natural-language questions through Copilot | VS Code + MCP | 15 min |

### Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Your Local Machine                           │
│                                                                     │
│  ┌─────────────┐     ┌─────────────────────────────────────────┐   │
│  │  CSV Files   │     │  VS Code                                │   │
│  │ (customers,  │     │  ┌───────────────┐  ┌───────────────┐  │   │
│  │  orders,     │     │  │ MSSQL Ext.    │  │ GitHub Copilot│  │   │
│  │  products)   │     │  │ (SQL queries) │  │ (Agent Mode)  │  │   │
│  └──────┬───────┘     │  └───────┬───────┘  └───────┬───────┘  │   │
│         │             │          │                   │          │   │
│         │             │          │            ┌──────┴───────┐  │   │
│         │             │          │            │ MCP Server   │  │   │
│         │             │          │            │ (Fabric MCP) │  │   │
│         │             │          │            └──────┬───────┘  │   │
│         │             └──────────┼──────────────────┼──────────┘   │
└─────────┼────────────────────────┼──────────────────┼──────────────┘
          │                        │                  │
          ▼                        ▼                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      Microsoft Fabric (Cloud)                       │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │  Workspace: "learning-analytics"                             │   │
│  │                                                              │   │
│  │  ┌──────────────┐   ┌──────────────┐   ┌────────────────┐   │   │
│  │  │  Lakehouse   │   │ SQL Endpoint │   │  Data Agent    │   │   │
│  │  │  (OneLake)   │──▶│  (read-only) │──▶│  (AI powered)  │   │   │
│  │  │              │   │              │   │                │   │   │
│  │  │ • customers  │   │ • SQL Views  │   │ • Instructions │   │   │
│  │  │ • orders     │   │ • Queries    │   │ • Examples     │   │   │
│  │  │ • products   │   │              │   │ • Guidelines   │   │   │
│  │  └──────────────┘   └──────────────┘   └────────────────┘   │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │  OneLake (Unified Storage)                                   │   │
│  │  Format: Delta Lake / Parquet                                │   │
│  └──────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

### By the End of This Module

You will have:

- A **Fabric workspace** with a Lakehouse containing structured data
- **VS Code** connected to your Fabric SQL endpoint
- A **Data Agent** built both via the portal and via Copilot Agent Mode
- **Skills for Fabric** installed and working
- An **MCP Server** registered so Copilot can query Fabric directly
- A working **IQ Series** deployment (optional)
- The ability to ask **natural-language questions** about your data

---

## 2. Complete Prerequisites Checklist

Before starting, verify that every item below is in place. This checklist consolidates requirements from **all ten modules**.

### Accounts & Services

- [ ] **Microsoft account** — personal (Outlook/Hotmail) or organizational (Microsoft Entra ID)
  - Create one at [account.microsoft.com](https://account.microsoft.com/) if needed
- [ ] **Microsoft Fabric trial or paid capacity** — active at [app.fabric.microsoft.com](https://app.fabric.microsoft.com)
  - Start a free trial at [learn.microsoft.com/fabric/get-started/fabric-trial](https://learn.microsoft.com/fabric/get-started/fabric-trial)
- [ ] **GitHub account** with Copilot access
  - Sign up at [github.com](https://github.com/)
  - Enable Copilot at [github.com/features/copilot](https://github.com/features/copilot)

### Software

- [ ] **VS Code** installed ([download](https://code.visualstudio.com/))
- [ ] **GitHub Copilot extension** for VS Code
  - Install from the VS Code Extensions marketplace (search "GitHub Copilot")
- [ ] **GitHub Copilot Chat extension** for VS Code
  - Install from the VS Code Extensions marketplace (search "GitHub Copilot Chat")
- [ ] **MSSQL extension** for VS Code
  - Install from the VS Code Extensions marketplace (search "SQL Server (mssql)")
- [ ] **Azure CLI** installed
  - Install: [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli)
  - Verify: `az --version`
- [ ] **Node.js 18+** installed
  - Install: [nodejs.org](https://nodejs.org/)
  - Verify: `node --version`
- [ ] **Git** installed
  - Install: [git-scm.com](https://git-scm.com/)
  - Verify: `git --version`
- [ ] **Fabric VS Code Extension** (`Microsoft Fabric` in VS Code marketplace)
  - Install from the VS Code Extensions marketplace (search "Microsoft Fabric")
  - Enables Git-based ALM workflows for Fabric items

### Verification Commands

Run these commands in your terminal to verify everything is installed:

```bash
# Check all prerequisites at once
echo "=== Prerequisite Check ==="
echo "Azure CLI: $(az --version 2>/dev/null | head -1 || echo 'NOT INSTALLED')"
echo "Node.js:   $(node --version 2>/dev/null || echo 'NOT INSTALLED')"
echo "Git:       $(git --version 2>/dev/null || echo 'NOT INSTALLED')"
echo "VS Code:   $(code --version 2>/dev/null | head -1 || echo 'NOT INSTALLED')"
echo "=========================="
```

Expected output (versions may differ):

```
=== Prerequisite Check ===
Azure CLI: azure-cli  2.72.0
Node.js:   v22.16.0
Git:       git version 2.47.2
VS Code:   1.100.3
==========================
```

> [!IMPORTANT]
> If any tool shows "NOT INSTALLED", stop and install it before continuing. Every tool in this list is required for at least one step in this walkthrough.

---

## 3. Step 1: Set Up Microsoft Fabric

### 3.1 Sign Up for a Fabric Trial

1. **Open your browser** and navigate to:
   ```
   https://www.microsoft.com/en-us/microsoft-fabric/getting-started
   ```

2. **Click "Try for free"** (or "Get started free").

3. **Sign in** with your Microsoft account:
   - If you're using a work/school account, you may need admin approval
   - If you're using a personal account, the trial is self-service

4. **Accept the terms** and wait for provisioning (usually 1–2 minutes).

5. **You'll be redirected** to the Fabric portal at `app.fabric.microsoft.com`.

> [!NOTE]
> The Fabric trial provides **64 CU (Capacity Units)** for **60 days**. This is more than enough for this walkthrough. After 60 days, you'll need a paid capacity (F2 or higher) or a new trial.

### 3.2 Create a Workspace

1. In the Fabric portal, click the **navigation menu** (☰) on the left.

2. Click **"Workspaces"** → **"+ New workspace"**.

3. Fill in the workspace details:
   | Field | Value |
   |-------|-------|
   | **Name** | `learning-analytics` |
   | **Description** | `Hands-on workspace for Module 10 walkthrough` |

4. Expand **"Advanced"** settings:
   - **License mode**: Select "Trial" (or "Fabric capacity" if you have paid capacity)
   - **Capacity**: Select your trial capacity (it should appear automatically)

5. Click **"Apply"**.

### 3.3 Verify Your Capacity Assignment

1. In your new workspace, click the **gear icon** (⚙️) → **"Workspace settings"**.

2. Navigate to the **"License"** tab.

3. Confirm you see:
   - **License mode**: Trial (or Fabric capacity)
   - **Capacity**: A capacity name (e.g., "Trial Capacity")
   - **Region**: Your assigned region (e.g., "West US 2")

4. If the capacity shows "None", go back and re-select it.

### 3.4 Important Notes About Free Trials

| Limitation | Details |
|-----------|---------|
| **Duration** | 60 days from activation |
| **Capacity** | 64 CU (Capacity Units) |
| **Copilot in Fabric** | **Requires paid F64+ capacity** — not available in trial |
| **Data Agents** | Available in trial with limited features |
| **OneLake storage** | Included, no separate storage cost |
| **Users** | Single user only (trial is per-user) |

> [!WARNING]
> **Copilot in Fabric** (the portal-native AI from Module 02) requires a **paid F64 or higher** capacity. The free trial does NOT include portal Copilot features. However, you can still use **GitHub Copilot** (Module 03) and **MCP** (Module 06) with a trial capacity — those run on your local machine and don't require Fabric Copilot.

---

## 4. Step 2: Set Up Your Development Environment

### 4.1 Install / Update VS Code

1. Download VS Code from [code.visualstudio.com](https://code.visualstudio.com/).

2. Install and launch it.

3. Verify you're on a recent version:
   ```bash
   code --version
   ```
   You need version **1.95+** for the latest Copilot features (Agent Mode, MCP support).

### 4.2 Install GitHub Copilot Extensions

1. Open VS Code.

2. Go to **Extensions** (Ctrl+Shift+X / Cmd+Shift+X).

3. Search for and install these extensions:

   | Extension | Publisher | Extension ID |
   |-----------|-----------|-------------|
   | **GitHub Copilot** | GitHub | `GitHub.copilot` |
   | **GitHub Copilot Chat** | GitHub | `GitHub.copilot-chat` |

4. After installation, you'll see the **Copilot icon** (✨) in the bottom-right status bar.

### 4.3 Install MSSQL Extension

1. In VS Code Extensions, search for **"SQL Server (mssql)"**.

2. Install the extension published by **Microsoft**.

   | Extension | Publisher | Extension ID |
   |-----------|-----------|-------------|
   | **SQL Server (mssql)** | Microsoft | `ms-mssql.mssql` |

3. After installation, you'll see a **database icon** in the Activity Bar (left sidebar).

### 4.4 Install the Fabric VS Code Extension

1. In VS Code, go to **Extensions** (Ctrl+Shift+X / Cmd+Shift+X).

2. Search for **"Microsoft Fabric"**.

3. Install the **Microsoft Fabric** extension published by **Microsoft**.

4. **Sign in** with your Microsoft account (the same account you used for Fabric).

5. **Verify**: you should see a **Fabric icon** in the VS Code Activity Bar (left sidebar).

6. This extension enables:
   - Cloning Git-enabled Fabric workspaces
   - Editing Fabric items (notebooks, pipelines) as code
   - Pushing changes back to Fabric
   - Full ALM workflow within VS Code

> [!TIP]
> The Fabric VS Code extension is separate from the MSSQL extension. MSSQL lets you query the SQL endpoint; the Fabric extension lets you manage Fabric items as code files via Git integration.

### 4.5 Sign In to GitHub

1. Click the **Accounts icon** (person silhouette) in the bottom-left of VS Code.

2. Click **"Sign in with GitHub to use GitHub Copilot"**.

3. A browser window opens — authorize VS Code.

4. Return to VS Code. You should see **"Copilot"** active in the status bar.

5. Verify by opening Copilot Chat:
   - Press **Ctrl+Shift+I** (or **Cmd+Shift+I** on macOS)
   - Type: `Hello, are you working?`
   - You should get a response from Copilot

### 4.6 Sign In to Azure

1. Open a terminal in VS Code (Ctrl+` or Terminal → New Terminal).

2. Sign in to Azure:
   ```bash
   az login
   ```

3. A browser window opens — sign in with the **same Microsoft account** you used for Fabric.

4. Verify the login:
   ```bash
   az account show --query "{name:name, id:id, tenantId:tenantId}" -o table
   ```

5. If you have multiple subscriptions, set the correct one:
   ```bash
   az account set --subscription "YOUR_SUBSCRIPTION_NAME_OR_ID"
   ```

### 4.7 Verify Everything Works

Run this comprehensive check:

```bash
# 1. Check VS Code extensions
code --list-extensions | grep -E "(copilot|mssql)"

# 2. Check Azure login
az account show --query "user.name" -o tsv

# 3. Check Node.js (needed for MCP)
node --version

# 4. Check Git
git --version
```

Expected output:

```
GitHub.copilot
GitHub.copilot-chat
ms-mssql.mssql
your-email@example.com
v22.16.0
git version 2.47.2
```

> [!TIP]
> If `code --list-extensions` doesn't work, make sure you've added VS Code to your PATH. On macOS, open VS Code → Command Palette (Cmd+Shift+P) → "Shell Command: Install 'code' command in PATH".

---

## 5. Step 3: Create Your First Lakehouse and Load Data

### 5.1 Create a Lakehouse

1. Go to the **Fabric portal** at [app.fabric.microsoft.com](https://app.fabric.microsoft.com).

2. Navigate to your **"learning-analytics"** workspace.

3. Click **"+ New item"** (or **"+ New"**).

4. In the item picker, select **"Lakehouse"**.

5. Name it: **`learning_lakehouse`**

6. Click **"Create"**.

7. You'll be taken to the Lakehouse Explorer — an empty lakehouse with two top-level folders:
   - **Tables** — managed Delta tables
   - **Files** — unstructured files

### 5.2 Prepare Sample Data

For this walkthrough, we'll use a simple e-commerce dataset with three tables. Create these CSV files on your local machine.

#### `customers.csv`

```csv
customer_id,name,email,segment,country,signup_date
C001,Alice Johnson,alice@example.com,Premium,United States,2023-01-15
C002,Bob Smith,bob@example.com,Standard,United Kingdom,2023-02-20
C003,Carlos Garcia,carlos@example.com,Premium,Spain,2023-03-10
C004,Diana Lee,diana@example.com,Enterprise,South Korea,2023-04-05
C005,Erik Müller,erik@example.com,Standard,Germany,2023-05-12
C006,Fatima Al-Hassan,fatima@example.com,Premium,United Arab Emirates,2023-06-18
C007,Grace Chen,grace@example.com,Enterprise,China,2023-07-22
C008,Hiroshi Tanaka,hiroshi@example.com,Standard,Japan,2023-08-30
C009,Isabella Rossi,isabella@example.com,Premium,Italy,2023-09-14
C010,James Wilson,james@example.com,Standard,Canada,2023-10-01
C011,Kavita Sharma,kavita@example.com,Enterprise,India,2023-10-15
C012,Lars Eriksson,lars@example.com,Standard,Sweden,2023-11-02
C013,Maria Santos,maria@example.com,Premium,Brazil,2023-11-20
C014,Nathan Brown,nathan@example.com,Standard,Australia,2024-01-08
C015,Olivia Martin,olivia@example.com,Enterprise,France,2024-01-25
```

#### `products.csv`

```csv
product_id,name,category,price,supplier
P001,Wireless Mouse,Electronics,29.99,TechCorp
P002,Mechanical Keyboard,Electronics,89.99,TechCorp
P003,USB-C Hub,Electronics,49.99,ConnectPro
P004,Standing Desk,Furniture,399.99,ErgoWorks
P005,Monitor Arm,Furniture,79.99,ErgoWorks
P006,Webcam HD,Electronics,59.99,TechCorp
P007,Desk Lamp,Furniture,34.99,HomeBright
P008,Noise-Cancelling Headphones,Electronics,199.99,AudioMax
P009,Ergonomic Chair,Furniture,549.99,ErgoWorks
P010,Portable SSD 1TB,Electronics,89.99,StoragePlus
P011,Wireless Charger,Electronics,24.99,TechCorp
P012,Laptop Stand,Furniture,44.99,ErgoWorks
P013,Blue Light Glasses,Accessories,19.99,HealthVision
P014,Cable Management Kit,Accessories,15.99,ConnectPro
P015,Desk Organizer,Accessories,22.99,HomeBright
```

#### `orders.csv`

```csv
order_id,customer_id,product_id,quantity,total_amount,order_date
O001,C001,P001,2,59.98,2024-01-10
O002,C001,P008,1,199.99,2024-01-10
O003,C002,P002,1,89.99,2024-01-15
O004,C003,P004,1,399.99,2024-01-20
O005,C004,P009,2,1099.98,2024-02-01
O006,C005,P003,1,49.99,2024-02-05
O007,C001,P006,1,59.99,2024-02-10
O008,C006,P008,1,199.99,2024-02-14
O009,C007,P004,1,399.99,2024-02-20
O010,C003,P002,2,179.98,2024-03-01
O011,C008,P001,3,89.97,2024-03-05
O012,C009,P005,1,79.99,2024-03-10
O013,C002,P010,1,89.99,2024-03-15
O014,C010,P007,2,69.98,2024-03-20
O015,C004,P011,4,99.96,2024-04-01
O016,C011,P009,1,549.99,2024-04-05
O017,C001,P012,1,44.99,2024-04-10
O018,C012,P013,2,39.98,2024-04-15
O019,C005,P014,3,47.97,2024-04-20
O020,C013,P002,1,89.99,2024-05-01
O021,C003,P008,1,199.99,2024-05-05
O022,C014,P003,2,99.98,2024-05-10
O023,C007,P006,1,59.99,2024-05-15
O024,C015,P004,1,399.99,2024-05-20
O025,C006,P015,2,45.98,2024-06-01
O026,C009,P001,1,29.99,2024-06-05
O027,C011,P010,2,179.98,2024-06-10
O028,C001,P002,1,89.99,2024-06-15
O029,C008,P005,1,79.99,2024-06-20
O030,C010,P011,2,49.98,2024-06-25
```

> [!TIP]
> You can also use Copilot to generate larger datasets. In VS Code Copilot Chat, try: _"Generate a CSV file with 100 customer records including customer_id, name, email, segment (Premium/Standard/Enterprise), country, and signup_date between 2023 and 2024."_

### 5.3 Upload CSV Files to the Lakehouse

1. In the **Lakehouse Explorer** in the Fabric portal, click **"Files"** in the left pane.

2. Click **"Upload"** → **"Upload files"**.

3. Select all three CSV files:
   - `customers.csv`
   - `orders.csv`
   - `products.csv`

4. Click **"Upload"**. Wait for the upload to complete.

5. You should see all three files listed under **Files**:
   ```
   Files/
   ├── customers.csv
   ├── orders.csv
   └── products.csv
   ```

### 5.4 Convert CSV Files to Delta Tables

Raw CSV files in the **Files** section are not queryable as tables. You need to convert them to **Delta tables**.

**Option A: Right-click to load (Quickest)**

1. Right-click on `customers.csv` in the Files explorer.
2. Select **"Load to Tables"** → **"New table"**.
3. Set the table name to `customers`.
4. Click **"Load"**.
5. Repeat for `orders.csv` → `orders` and `products.csv` → `products`.

**Option B: Use a Notebook (More control)**

1. In the Lakehouse Explorer, click **"Open notebook"** → **"New notebook"**.

2. Paste this PySpark code into the first cell:

   ```python
   # Load CSV files from the Files section and save as Delta tables
   import os

   files_path = "Files/"
   tables = {
       "customers": "customers.csv",
       "orders": "orders.csv",
       "products": "products.csv"
   }

   for table_name, file_name in tables.items():
       df = spark.read.option("header", True).option("inferSchema", True).csv(f"{files_path}{file_name}")
       df.write.mode("overwrite").format("delta").saveAsTable(table_name)
       print(f"✅ Created table '{table_name}' with {df.count()} rows")
   ```

3. Click **▶ Run all**.

4. Expected output:
   ```
   ✅ Created table 'customers' with 15 rows
   ✅ Created table 'orders' with 30 rows
   ✅ Created table 'products' with 15 rows
   ```

### 5.5 Verify Tables Were Created

1. Go back to the **Lakehouse Explorer** (click the lakehouse name in the breadcrumb).

2. Expand **"Tables"** in the left pane.

3. You should see:
   ```
   Tables/
   ├── customers  (15 rows)
   ├── orders     (30 rows)
   └── products   (15 rows)
   ```

4. Click on any table to preview its data.

### 5.6 Query the Data with SQL

1. In the Lakehouse Explorer, click **"SQL analytics endpoint"** in the top-right switcher (or from the workspace item list).

2. Click **"New SQL query"**.

3. Run these verification queries:

   ```sql
   -- Count rows in each table
   SELECT 'customers' AS table_name, COUNT(*) AS row_count FROM customers
   UNION ALL
   SELECT 'orders', COUNT(*) FROM orders
   UNION ALL
   SELECT 'products', COUNT(*) FROM products;
   ```

   Expected result:

   | table_name | row_count |
   |-----------|-----------|
   | customers | 15 |
   | orders | 30 |
   | products | 15 |

4. Run a join query to verify relationships:

   ```sql
   -- Top 5 customers by total spending
   SELECT
       c.name AS customer_name,
       c.segment,
       COUNT(o.order_id) AS total_orders,
       SUM(o.total_amount) AS total_spent
   FROM orders o
   JOIN customers c ON o.customer_id = c.customer_id
   GROUP BY c.name, c.segment
   ORDER BY total_spent DESC
   OFFSET 0 ROWS FETCH NEXT 5 ROWS ONLY;
   ```

> [!NOTE]
> If your tables don't appear in the SQL endpoint, click the **refresh button** (🔄) in the explorer. It can take 30–60 seconds for new tables to sync from the Lakehouse to the SQL endpoint.

---

## 6. Step 4: Connect VS Code to Your Lakehouse

### 6.1 Find Your SQL Analytics Endpoint

1. In the Fabric portal, go to your **"learning-analytics"** workspace.

2. Find the item labeled **"learning_lakehouse"** with type **"SQL analytics endpoint"** (it has a database icon).

3. Click on it to open the SQL endpoint view.

4. Click **"⚙️ Settings"** (gear icon) → **"Properties"**.

5. Copy the **SQL connection string**. It looks like:
   ```
   xxxxxxxxxx.datawarehouse.fabric.microsoft.com
   ```

6. Also note the **database name** — it's typically the same as your lakehouse name: `learning_lakehouse`.

### 6.2 Connect from VS Code

1. Open **VS Code**.

2. Click the **database icon** in the Activity Bar (left sidebar) to open the MSSQL extension.

3. Click **"Add Connection"** (or press **Ctrl+Shift+P** → "MS SQL: Add Connection").

4. Enter the connection details:

   | Prompt | Value |
   |--------|-------|
   | **Server name** | `xxxxxxxxxx.datawarehouse.fabric.microsoft.com` (paste your endpoint) |
   | **Database name** | `learning_lakehouse` |
   | **Authentication type** | `Microsoft Entra ID - Universal with MFA support` |
   | **Account** | Select your Azure account (the one you used with `az login`) |
   | **Connection name** | `Fabric Lakehouse` (optional, for display) |

5. Press **Enter** to connect.

6. If prompted for MFA, complete the authentication in your browser.

### 6.3 Verify the Connection

1. In the MSSQL connections panel, expand your new connection:
   ```
   Fabric Lakehouse
   └── learning_lakehouse
       └── Tables
           ├── dbo.customers
           ├── dbo.orders
           └── dbo.products
   ```

2. Right-click on `dbo.customers` → **"Select Top 1000"**.

3. You should see customer data in the results panel.

### 6.4 Run a Test Query from VS Code

1. Press **Ctrl+Shift+P** → **"MS SQL: New Query"**.

2. Select your Fabric connection.

3. Paste and run:

   ```sql
   SELECT
       p.category,
       COUNT(DISTINCT o.order_id) AS num_orders,
       SUM(o.total_amount) AS revenue
   FROM orders o
   JOIN products p ON o.product_id = p.product_id
   GROUP BY p.category
   ORDER BY revenue DESC;
   ```

4. Expected result:

   | category | num_orders | revenue |
   |----------|-----------|---------|
   | Electronics | 18 | ~1,963 |
   | Furniture | 9 | ~3,174 |
   | Accessories | 3 | ~104 |

> [!TIP]
> If the connection fails, check: (1) your endpoint URL is correct and has no trailing spaces, (2) you're using **Microsoft Entra ID** authentication (not SQL Login), and (3) your `az login` session is still valid (run `az login` again if needed).

---

## 7. Step 5: Build a Data Agent (Two Ways)

Data Agents (covered in Module 04) are AI assistants that understand your data and can answer natural-language questions. You can build them in the Fabric portal or generate their configuration with GitHub Copilot.

### 7.1 Method A: In the Fabric Portal

This is the quickest way to get started, but offers less customization.

1. Go to your **"learning-analytics"** workspace in the Fabric portal.

2. Click **"+ New item"** → search for **"Agent"** → select **"Agent"**.

3. Name it: **`ecommerce-analyst`**

4. Click **"Create"**.

5. In the Agent Builder:

   a. **Add a data source**:
   - Click **"+ Add data source"**
   - Select your **`learning_lakehouse`** SQL analytics endpoint
   - Select all three tables: `customers`, `orders`, `products`
   - Click **"Add"**

   b. **Add instructions** (paste into the Instructions field):
   ```
   You are an e-commerce data analyst. You help users understand
   customer behavior, order patterns, and product performance.

   Key facts:
   - customers table: 15 customers across 3 segments (Premium, Standard, Enterprise)
   - orders table: 30 orders from Jan–Jun 2024
   - products table: 15 products in 3 categories (Electronics, Furniture, Accessories)

   Always format currency as USD. Round to 2 decimal places.
   When asked about "top" or "best", default to top 5 unless specified.
   ```

   c. **Add example queries** — click **"+ Add example"** and add:
   - "Who are the top 5 customers by spending?"
   - "What is the revenue breakdown by product category?"
   - "Which month had the most orders?"
   - "Show me Premium customers who haven't ordered in the last 30 days"

6. Click **"Save"**.

7. **Test it**: In the chat pane on the right, type:
   ```
   What is the total revenue by product category?
   ```

8. The agent should generate a SQL query, execute it, and present the results.

### 7.2 Method B: With GitHub Copilot Agent Mode (Recommended)

This method gives you much more control and produces reusable configuration files.

#### Step 1: Open Copilot Chat in Agent Mode

1. In VS Code, press **Ctrl+Shift+I** (or Cmd+Shift+I) to open Copilot Chat.

2. At the top of the chat panel, switch to **"Agent"** mode (click the mode selector and choose "Agent").

3. Make sure your MSSQL connection to the Fabric lakehouse is active.

#### Step 2: Discover Your Schema

Type this prompt:

```
Read all tables in my connected database and describe the schema.
Include column names, data types, and a brief description of each table.
```

Copilot will use the MSSQL extension to read your tables and respond with something like:

```
### Database Schema

**customers** (15 rows)
| Column      | Type        | Description                |
|-------------|-------------|----------------------------|
| customer_id | varchar     | Unique customer identifier |
| name        | varchar     | Full name                  |
| email       | varchar     | Email address              |
| segment     | varchar     | Premium/Standard/Enterprise|
| country     | varchar     | Country of residence       |
| signup_date | date        | Account creation date      |

**orders** (30 rows)
| Column       | Type    | Description                |
|--------------|---------|----------------------------|
| order_id     | varchar | Unique order identifier    |
| customer_id  | varchar | FK to customers            |
| product_id   | varchar | FK to products             |
| quantity     | int     | Units purchased            |
| total_amount | decimal | Total order value (USD)    |
| order_date   | date    | Date of purchase           |

**products** (15 rows)
| Column     | Type    | Description                |
|------------|---------|----------------------------|
| product_id | varchar | Unique product identifier  |
| name       | varchar | Product name               |
| category   | varchar | Electronics/Furniture/Acc. |
| price      | decimal | Unit price (USD)           |
| supplier   | varchar | Supplier company name      |
```

#### Step 3: Sample Your Data

Type this prompt:

```
Sample 5 rows from each table and show them in a formatted table.
```

#### Step 4: Generate AI Instructions

Type this prompt:

```
Write AI instructions for a Data Agent that helps users analyze this
e-commerce data. Include:
1. A clear role description
2. Table descriptions with business context
3. Relationships between tables (foreign keys)
4. Query guidelines (formatting, defaults, currency)
5. Guardrails (what the agent should NOT do)

Format the output as a markdown document I can save.
```

Expected output (abbreviated):

```markdown
# E-Commerce Data Agent — AI Instructions

## Role
You are an e-commerce analytics assistant. You help business users
understand customer behavior, order patterns, and product performance
using natural language.

## Data Model

### Tables
- **customers**: Customer master data (15 records)
  - Segments: Premium, Standard, Enterprise
  - Coverage: 12 countries globally

- **orders**: Transaction records (30 records)
  - Period: January 2024 – June 2024
  - Links to customers via customer_id
  - Links to products via product_id

- **products**: Product catalog (15 records)
  - Categories: Electronics, Furniture, Accessories
  - 4 suppliers: TechCorp, ErgoWorks, ConnectPro, HomeBright, ...

### Relationships
- orders.customer_id → customers.customer_id (many-to-one)
- orders.product_id → products.product_id (many-to-one)

## Query Guidelines
- Format all currency values in USD with 2 decimal places
- When asked for "top" items, default to top 5
- Always include ORDER BY for ranking queries
- Use OFFSET/FETCH instead of TOP for pagination
- Round percentages to 1 decimal place

## Guardrails
- Do NOT modify, delete, or insert data
- Do NOT expose email addresses in query results
- Do NOT make assumptions about data outside the available date range
- If a question cannot be answered with the available data, say so clearly
```

#### Step 5: Generate Example Queries

Type this prompt:

```
Generate 20 example queries for this Data Agent, categorized into:
1. Core Queries (basic lookups and aggregations)
2. Leadership Queries (KPIs and executive summaries)
3. Advanced Queries (multi-table joins, window functions)
4. Quick Stats (one-line answers)

Output as JSON with this structure:
{ "category": "...", "question": "...", "sql": "..." }
```

Expected output (abbreviated):

```json
[
  {
    "category": "Core",
    "question": "How many customers are in each segment?",
    "sql": "SELECT segment, COUNT(*) AS customer_count FROM customers GROUP BY segment ORDER BY customer_count DESC"
  },
  {
    "category": "Core",
    "question": "What are the top 5 most ordered products?",
    "sql": "SELECT p.name, SUM(o.quantity) AS total_units FROM orders o JOIN products p ON o.product_id = p.product_id GROUP BY p.name ORDER BY total_units DESC OFFSET 0 ROWS FETCH NEXT 5 ROWS ONLY"
  },
  {
    "category": "Leadership",
    "question": "What is the monthly revenue trend?",
    "sql": "SELECT FORMAT(o.order_date, 'yyyy-MM') AS month, SUM(o.total_amount) AS revenue FROM orders o GROUP BY FORMAT(o.order_date, 'yyyy-MM') ORDER BY month"
  },
  {
    "category": "Leadership",
    "question": "Which customer segment generates the most revenue?",
    "sql": "SELECT c.segment, SUM(o.total_amount) AS total_revenue, COUNT(DISTINCT o.order_id) AS total_orders FROM orders o JOIN customers c ON o.customer_id = c.customer_id GROUP BY c.segment ORDER BY total_revenue DESC"
  },
  {
    "category": "Advanced",
    "question": "What is each customer's rank by total spending?",
    "sql": "SELECT c.name, SUM(o.total_amount) AS total_spent, RANK() OVER (ORDER BY SUM(o.total_amount) DESC) AS spending_rank FROM orders o JOIN customers c ON o.customer_id = c.customer_id GROUP BY c.name"
  },
  {
    "category": "Advanced",
    "question": "Which products are frequently bought together?",
    "sql": "SELECT o1.product_id AS product_a, o2.product_id AS product_b, COUNT(*) AS co_occurrences FROM orders o1 JOIN orders o2 ON o1.order_id = o2.order_id AND o1.product_id < o2.product_id GROUP BY o1.product_id, o2.product_id HAVING COUNT(*) > 1 ORDER BY co_occurrences DESC"
  },
  {
    "category": "Quick Stats",
    "question": "What is the average order value?",
    "sql": "SELECT ROUND(AVG(total_amount), 2) AS avg_order_value FROM orders"
  },
  {
    "category": "Quick Stats",
    "question": "How many orders were placed in 2024?",
    "sql": "SELECT COUNT(*) AS order_count FROM orders WHERE YEAR(order_date) = 2024"
  }
]
```

#### Step 6: Save and Import

1. **Save** the generated instructions as `agent-instructions.md` in your project directory.

2. **Save** the example queries as `agent-examples.json`.

3. In the **Fabric portal**, open your Data Agent (`ecommerce-analyst`).

4. **Copy-paste** the instructions into the Agent's **Instructions** field.

5. **Add** each example query from the JSON file into the Agent's **Examples** section.

6. Click **"Save"** and test the agent with a question like: _"What is the revenue by product category?"_

---

## 8. Step 6: Install Skills for Fabric

Skills for Fabric (covered in Module 05) are production-ready agent skills that extend GitHub Copilot's ability to interact with Fabric resources.

### 8.1 Clone the Repository

```bash
# Clone the skills-for-fabric repository
git clone https://github.com/microsoft/skills-for-fabric.git
cd skills-for-fabric
```

### 8.2 Review the Repository Structure

```bash
ls -la
```

You should see something like:

```
├── README.md
├── install.sh
├── mcp-setup/
│   ├── register-fabric-mcp.sh
│   └── ...
├── skills/
│   ├── consumption/    # Read-only skills (query, browse)
│   └── authoring/      # Write skills (create, modify)
└── ...
```

### 8.3 Run the Installer

```bash
# Make the installer executable and run it
chmod +x install.sh
./install.sh
```

Follow the prompts. The installer will:
- Check prerequisites (Node.js, Azure CLI)
- Install npm dependencies
- Configure skill endpoints

### 8.4 Authenticate with Fabric

```bash
# Sign in to Azure (if not already)
az login

# Get a Fabric access token (for verification)
az account get-access-token --resource https://api.fabric.microsoft.com
```

Expected output:

```json
{
  "accessToken": "eyJ0eXAiOiJKV1Q...",
  "expiresOn": "2025-01-15 14:30:00.000000",
  "tokenType": "Bearer"
}
```

> [!IMPORTANT]
> If the token request fails with _"AADSTS700016"_ or similar, it means the Fabric resource app isn't available in your tenant. Make sure your Fabric capacity is active and you're logged in with the correct account.

### 8.5 Try a Consumption Skill

Consumption skills are **read-only** — they query data without modifying anything.

```bash
# Example: List workspaces (exact command depends on the skills-for-fabric version)
node skills/consumption/list-workspaces.js
```

Or in VS Code Copilot Chat (if the skill is registered):

```
@fabric List all workspaces I have access to
```

### 8.6 Try an Authoring Skill

Authoring skills can **create or modify** Fabric items.

```bash
# Example: Create a new Lakehouse (exact command depends on version)
node skills/authoring/create-lakehouse.js --workspace "learning-analytics" --name "test_lakehouse"
```

> [!WARNING]
> Authoring skills modify your Fabric environment. Always test in a development workspace first. Never run authoring skills against production workspaces without review.

---

## 9. Step 7: Register and Use MCP Server

The MCP (Model Context Protocol) server (covered in Module 06) bridges GitHub Copilot and Microsoft Fabric, letting you query Fabric directly from Copilot Chat.

### 9.1 Register the MCP Server

```bash
# Navigate to the skills-for-fabric directory
cd skills-for-fabric

# Make the registration script executable
chmod +x mcp-setup/register-fabric-mcp.sh

# Run the registration
./mcp-setup/register-fabric-mcp.sh
```

The script will:
1. Check your Azure credentials
2. Register the MCP server configuration
3. Create or update `.vscode/mcp.json` in your project

### 9.2 Verify MCP Configuration

Check that the MCP configuration file was created:

```bash
cat .vscode/mcp.json
```

Expected structure (complete multi-server configuration):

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
    "my-data-agent": {
      "type": "http",
      "url": "<copy-from-data-agent-settings-mcp-tab>"
    }
  }
}
```

> [!NOTE]
> You don't need all servers at once. **Start with `fabric-core`** for workspace management, then add others as needed. The Data Agent MCP URL must be copied from the agent's settings page (MCP tab) in the Fabric Portal — it is unique per agent. See **Module 06** for the full auth/permissions matrix per MCP surface.

#### Lakeshore Retail Sample Data (Optional)

For Fabric IQ exploration, Microsoft provides the **Lakeshore Retail** sample dataset used in the official Ontology tutorial:

| File | Description |
|------|-------------|
| `DimStore.csv` | Store locations and attributes |
| `DimProducts.csv` | Product catalog |
| `FactSales.csv` | Sales transactions |
| `Freezer.csv` | Freezer equipment per store |
| `FreezerTelemetry.csv` | Real-time temperature readings |

This dataset enables cross-domain reasoning — correlating sales performance with freezer telemetry through an Ontology and Graph. See **Module 07** for the full Fabric IQ walkthrough.

### 9.3 Enable MCP Tools in VS Code

1. Open **VS Code**.

2. Open **Copilot Chat** (Ctrl+Shift+I).

3. Click the **🔧 Tools icon** at the bottom of the chat panel.

4. You should see **Fabric MCP** tools listed:
   - `fabric_query` — Execute SQL queries
   - `fabric_list_tables` — List available tables
   - `fabric_describe_table` — Get table schema
   - (other tools depending on the MCP server version)

5. **Enable** all the Fabric tools by checking their boxes.

### 9.4 Query Fabric Through Copilot

Now you can query your Fabric data directly from Copilot Chat:

**Example 1: Describe your data**
```
Using the Fabric MCP tools, list all tables in my database
and describe their schemas.
```

**Example 2: Run a query**
```
Query my Fabric database: What are the top 5 customers
by total spending? Include their segment and country.
```

**Example 3: Generate insights**
```
Analyze my e-commerce data and give me 3 key business
insights based on the orders, customers, and products tables.
```

Copilot will use the MCP tools to:
1. Connect to your Fabric SQL endpoint
2. Execute the appropriate SQL queries
3. Format and present the results
4. Provide analysis and recommendations

### 9.5 Verify MCP Is Working

If MCP tools are working correctly, you should see in the Copilot Chat:

```
🔧 Using tool: fabric_query
   Query: SELECT c.name, c.segment, SUM(o.total_amount) AS total_spent
          FROM orders o JOIN customers c ON o.customer_id = c.customer_id
          GROUP BY c.name, c.segment ORDER BY total_spent DESC
          OFFSET 0 ROWS FETCH NEXT 5 ROWS ONLY

   Results:
   | name           | segment    | total_spent |
   |---------------|------------|-------------|
   | Alice Johnson  | Premium    | 454.94      |
   | Diana Lee      | Enterprise | 1199.94     |
   | ...            | ...        | ...         |
```

---

## 10. Step 8: Explore Fabric IQ (Preview)

Fabric IQ (covered in Module 07) adds a **semantic intelligence layer** on top of your data — turning raw tables into business-meaningful entities with relationships, descriptions, and context.

> [!NOTE]
> Fabric IQ is a **preview feature** that may not be available in all regions or capacity types. If it's not available in your environment, read through this section to understand the concepts and check back later for availability.

### 10.1 Understand What Fabric IQ Adds

Without Fabric IQ, your Data Agent knows about **tables and columns**. With Fabric IQ, it understands **business entities and relationships**:

| Without IQ | With IQ |
|-----------|---------|
| `customers` table | **Customer** entity with business rules |
| `customer_id` column | **Customer ID** — unique business identifier |
| `segment` column | **Customer Segment** — categorization for pricing/service tiers |
| JOIN on `customer_id` | **Customer has many Orders** relationship |

### 10.2 Build an Ontology (If Available)

1. In the Fabric portal, navigate to your workspace.

2. Look for **"Fabric IQ"** or **"Ontology"** in the **"+ New item"** menu.

3. If available, create a new ontology from your semantic model:

   **Entity: Customer**
   ```
   Source: customers table
   Properties:
     - customer_id (identifier)
     - name (display name)
     - segment (classification)
     - country (geography)
     - signup_date (temporal)
   ```

   **Entity: Order**
   ```
   Source: orders table
   Properties:
     - order_id (identifier)
     - quantity (measure)
     - total_amount (measure, currency: USD)
     - order_date (temporal)
   ```

   **Entity: Product**
   ```
   Source: products table
   Properties:
     - product_id (identifier)
     - name (display name)
     - category (classification)
     - price (measure, currency: USD)
     - supplier (dimension)
   ```

4. **Define relationships**:
   - Customer **has many** Orders (via `customer_id`)
   - Product **has many** Orders (via `product_id`)
   - Order **belongs to** Customer (via `customer_id`)
   - Order **contains** Product (via `product_id`)

### 10.3 Test with a Data Agent

With the ontology in place, your Data Agent can answer more contextual questions:

- _"Which Premium customers haven't ordered this quarter?"_ (understands "Premium" as a segment value)
- _"What's our customer acquisition trend?"_ (understands `signup_date` as temporal + Customer as entity)
- _"Show me the Electronics category performance"_ (understands category hierarchy)

### 10.4 Bonus Step: Working with Item Definitions

Fabric items can be exported as JSON definitions, edited locally, and imported back. This is the foundation for **Infrastructure as Code**:

1. In your Fabric workspace, enable Git integration:
   - Go to **Settings** → **Git Integration** → **Connect to GitHub repo**

2. Clone the workspace using the **Fabric VS Code extension**:
   - Open VS Code → click the Fabric icon in the Activity Bar
   - Select your workspace and clone it locally

3. You'll see item definitions as JSON/code files in your local directory.

4. Edit with Copilot's help — Copilot understands JSON structure and can suggest changes to notebook code, pipeline definitions, and semantic model configurations.

5. **Commit and push** — changes sync back to Fabric automatically through the Git integration.

6. Use **PR reviews** for team collaboration on data engineering changes — just like regular software development.

> [!TIP]
> This workflow enables your team to apply software engineering best practices (version control, code review, CI/CD) to Fabric assets. See [Module 09](./09-architecture-and-patterns.md) for more on ALM patterns.

---

## 11. Step 9: Deploy the IQ Series

The IQ Series (covered in Module 08) is a collection of deep-dive episodes that demonstrate advanced Fabric IQ capabilities. The GitHub repository at [github.com/microsoft/iq-series](https://github.com/microsoft/iq-series) includes deployable notebooks and configurations.

### 11.1 Navigate to the Repository

1. Open your browser and go to:
   ```
   https://github.com/microsoft/iq-series
   ```

2. Read the **README.md** to understand the available episodes.

### 11.2 Deploy to Azure (If Supported)

Some IQ Series episodes include a **"Deploy to Azure"** button:

1. Click **"Deploy to Azure"**.

2. Fill in the deployment form:
   | Parameter | Value |
   |-----------|-------|
   | **Subscription** | Your Azure subscription |
   | **Resource Group** | Create new: `rg-iq-series` |
   | **Region** | Same as your Fabric capacity |

3. Click **"Review + Create"** → **"Create"**.

4. Wait for deployment to complete (5–10 minutes).

### 11.3 Launch a Codespace

1. Back on the GitHub repository page, click **"Code"** → **"Codespaces"** → **"Create codespace on main"**.

2. Wait for the Codespace to build (2–3 minutes).

3. Once loaded, you'll have a fully configured development environment.

### 11.4 Configure MCP in the Codespace

1. In the Codespace terminal, authenticate:
   ```bash
   az login --use-device-code
   ```

2. Configure the MCP server:
   ```bash
   # Follow the repository's setup instructions
   # Typically involves running a setup script
   ./setup.sh
   ```

3. Verify MCP tools are available in the Copilot Chat panel.

### 11.5 Run an Episode

1. Open the first episode notebook (typically `episode-01/` or similar).

2. Follow the instructions in the notebook to:
   - Connect to a sample dataset
   - Build semantic mappings
   - Query using natural language

3. Ask Copilot questions about the knowledge base:
   ```
   Using the IQ Series data, what entities are available
   and how are they related?
   ```

> [!TIP]
> If the IQ Series repository doesn't have a "Deploy to Azure" button, look for alternative setup instructions in the README. The repository is actively evolving and setup steps may change.

---

## 11.5. Optional Advanced: Explore the GraphQL API

Fabric includes a built-in **API for GraphQL** that exposes your data through a strongly-typed API layer — useful for building applications and AI integrations.

1. In your Fabric workspace, click **"+ New item"** → search for **"API for GraphQL"**.

2. Name it (e.g., **`my-data-api`**).

3. Connect it to your **`learning_lakehouse`** SQL analytics endpoint or Warehouse.

4. Select tables to expose via GraphQL (e.g., `customers`, `orders`, `products`).

5. **Test queries** in the GraphQL playground:

   ```graphql
   query {
     customers(first: 5) {
       items {
         customer_id
         name
         segment
       }
     }
   }
   ```

6. This API can be wrapped in an **MCP server** for AI assistant access — giving Copilot a structured, type-safe way to query your data.

7. **Use case**: build a secure "data analyst chatbot" that queries through GraphQL rather than direct SQL, providing an additional layer of abstraction and access control.

> [!NOTE]
> The API for GraphQL is a newer Fabric feature and may not be available in all regions or capacity types. Check the [Fabric documentation](https://learn.microsoft.com/fabric/) for current availability.

---

## 12. Common Pitfalls and Troubleshooting

### Authentication Issues

| Problem | Cause | Solution |
|---------|-------|----------|
| `az account get-access-token` fails | Azure AD token expired | Run `az login` again |
| Copilot Chat not responding | GitHub session expired | Click the Copilot status bar → "Sign in" |
| MSSQL "Login failed" | Wrong authentication method | Use **Microsoft Entra ID**, not SQL Login |
| MSSQL "Cannot connect" | Endpoint URL is wrong | Copy the endpoint URL again from Fabric portal |
| MFA prompt loop | Browser cache issue | Clear browser cookies, try incognito window |

**Quick fix for most authentication issues:**

```bash
# Re-authenticate everything
az login
az account get-access-token --resource https://api.fabric.microsoft.com
```

### Capacity Issues

| Problem | Cause | Solution |
|---------|-------|----------|
| "Capacity not available" | Free trial expired | Check trial status at app.fabric.microsoft.com → Settings |
| Operations are slow | CU (Capacity Unit) exhaustion | Pause/resume your capacity in Azure portal |
| "Copilot is not available" | Requires paid F64+ capacity | Upgrade to paid capacity or use GitHub Copilot instead |
| Workspace shows "None" for capacity | Capacity not assigned | Go to Workspace Settings → License → assign capacity |

**Check your trial status:**

1. Go to [app.fabric.microsoft.com](https://app.fabric.microsoft.com)
2. Click your **profile icon** (top-right) → **"Account settings"**
3. Look for **"Trial status"** or **"Fabric trial"**

### Data Issues

| Problem | Cause | Solution |
|---------|-------|----------|
| Tables not showing in SQL endpoint | Sync delay | Wait 60 seconds, then click 🔄 refresh |
| Upload failed | File too large or wrong format | Check file is valid CSV, under 1 GB |
| Schema mismatch | Data types inferred incorrectly | Use notebook with explicit schema definition |
| "Invalid column name" | Column name has spaces | Use `[column name]` bracket notation |
| Delta table not updating | Cached metadata | Run `DBCC FREEPROCCACHE` or refresh endpoint |

**Verify your data is accessible:**

```sql
-- Quick health check
SELECT
    t.name AS table_name,
    SUM(p.rows) AS row_count
FROM sys.tables t
JOIN sys.partitions p ON t.object_id = p.object_id
WHERE p.index_id IN (0, 1)
GROUP BY t.name
ORDER BY t.name;
```

### MCP Issues

| Problem | Cause | Solution |
|---------|-------|----------|
| MCP tools not appearing | `.vscode/mcp.json` missing or malformed | Check the file exists and is valid JSON |
| MCP server not starting | Node.js version too old | Upgrade to Node.js 18+ (`node --version`) |
| "Connection refused" | Azure credentials expired | Run `az login` and restart VS Code |
| "Workspace not found" | Wrong Workspace ID | Get correct ID from Fabric portal URL |
| Tools appear but queries fail | Wrong endpoint URL | Update the endpoint in `mcp.json` |

**Debug MCP step by step:**

```bash
# 1. Check Node.js version
node --version   # Must be 18+

# 2. Check Azure auth
az account show

# 3. Check mcp.json exists
cat .vscode/mcp.json

# 4. Validate JSON syntax
node -e "console.log(JSON.parse(require('fs').readFileSync('.vscode/mcp.json', 'utf8')))"

# 5. Test Fabric connectivity
az account get-access-token --resource https://api.fabric.microsoft.com --query "expiresOn" -o tsv
```

### GitHub Copilot Issues

| Problem | Cause | Solution |
|---------|-------|----------|
| Copilot not suggesting | Extension disabled | Check Extensions panel → enable Copilot |
| Agent Mode missing | VS Code too old | Update VS Code to 1.95+ |
| Copilot Chat is empty | Not authenticated | Sign out/in via the Accounts menu |
| Slow responses | Rate limiting | Wait 30 seconds, try again |

---

## 13. What You've Accomplished

Congratulations! By completing this walkthrough, you've built a **complete analytics pipeline** from scratch. Here's everything you've set up:

### Summary Checklist

- ✅ **Fabric workspace** — `learning-analytics` workspace with assigned capacity
- ✅ **Lakehouse with data** — `learning_lakehouse` with 3 tables (customers, orders, products)
- ✅ **SQL endpoint** — queryable via the Fabric portal and VS Code
- ✅ **VS Code connected to Fabric** — MSSQL extension with Microsoft Entra ID authentication
- ✅ **Data Agent (portal-built)** — `ecommerce-analyst` with instructions and examples
- ✅ **Data Agent (Copilot-built)** — AI-generated instructions and example queries
- ✅ **Skills for Fabric installed** — consumption and authoring skills ready
- ✅ **MCP Server registered** — Copilot can query Fabric directly via MCP tools
- ✅ **Copilot querying Fabric** — natural-language questions, AI-generated SQL, formatted results
- ✅ **Fabric IQ explored** — semantic entities and relationships (if available)
- ✅ **IQ Series deployed** — deep-dive episodes and advanced scenarios (optional)

### The Complete Data Flow

```
You type: "What are the top 3 product categories by revenue?"
                    │
                    ▼
          ┌─────────────────┐
          │ GitHub Copilot   │  ← Understands your question
          │ (Agent Mode)     │
          └────────┬─────────┘
                   │
                   ▼
          ┌─────────────────┐
          │ MCP Server       │  ← Routes to Fabric
          │ (Fabric MCP)     │
          └────────┬─────────┘
                   │
                   ▼
          ┌─────────────────┐
          │ Fabric SQL       │  ← Executes query
          │ Endpoint         │
          └────────┬─────────┘
                   │
                   ▼
          ┌─────────────────┐
          │ OneLake          │  ← Reads Delta tables
          │ (Delta/Parquet)  │
          └────────┬─────────┘
                   │
                   ▼
  Results: Electronics: $1,963 | Furniture: $3,174 | Accessories: $104
```

---

## 14. Next Steps and Advanced Topics

Now that you have the foundation, here are directions to deepen your expertise:

### 🏗️ Build a Medallion Architecture

Transform your single-layer Lakehouse into a **Bronze → Silver → Gold** architecture:

```
Bronze (Raw)          Silver (Cleaned)       Gold (Business-Ready)
├── raw_customers  →  ├── dim_customers   →  ├── customer_360
├── raw_orders     →  ├── fact_orders     →  ├── revenue_summary
└── raw_products   →  └── dim_products    →  └── product_performance
```

**Module reference**: Module 01 (Lakehouse architecture), Module 09 (design patterns)

### 🔄 Set Up CI/CD with GitHub Actions

Automate your Fabric deployments:

```yaml
# .github/workflows/fabric-deploy.yml
name: Deploy to Fabric
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Deploy notebooks
        run: |
          az login --service-principal ...
          az fabric workspace deploy ...
```

**Module reference**: Module 09 (CI/CD patterns)

### 🤖 Connect to Copilot Studio

Extend your Data Agent into a full-featured chatbot:

1. Export your Data Agent configuration
2. Import into Copilot Studio
3. Add channels (Teams, web, Slack)
4. Add authentication and role-based access

**Module reference**: Module 04 (Data Agents), Module 09 (integration patterns)

### 🔧 Build Operations Agents

Create agents for platform management:

- **Capacity Monitor Agent**: Track CU usage, alert on throttling
- **Data Quality Agent**: Validate data freshness, completeness, accuracy
- **Security Agent**: Monitor access patterns, detect anomalies

**Module reference**: Module 05 (Skills for Fabric), Module 09 (operations patterns)

### 🧠 Explore Advanced Fabric IQ

- Build complex ontologies with hierarchical entities
- Create computed properties and derived measures
- Implement row-level security through IQ policies
- Connect IQ to real-time streaming data

**Module reference**: Module 07 (Fabric IQ), Module 08 (IQ Series)

### 🤝 Contribute to Skills for Fabric

The [skills-for-fabric](https://github.com/microsoft/skills-for-fabric) repository is open source:

1. Fork the repository
2. Create a new skill in `skills/` directory
3. Follow the authoring guide in the README
4. Submit a pull request

**Module reference**: Module 05 (Skill authoring)

### 🏢 Enterprise Adoption Roadmap

If you're considering Fabric + Copilot for your organization, follow this phased approach:

1. **PoC** — Validate technical feasibility with VS Code + Copilot + OneLake MCP + SQL database (see Module 09 for details)
2. **Pilot** — Test with 1–2 real business domains, establish PR-based workflows
3. **Production** — Standardize with skills, custom agents, and governance policies

See [Module 09: Architecture and Integration Patterns](./09-architecture-and-patterns.md) for the full enterprise roadmap with completion criteria.

---

## 15. Complete Resource Index

All resources referenced across the entire 10-module curriculum, organized by category.

### Official Documentation

| Resource | URL | Modules |
|----------|-----|:-------:|
| Microsoft Fabric Documentation | [learn.microsoft.com/fabric](https://learn.microsoft.com/fabric/) | 01–10 |
| Copilot in Fabric | [learn.microsoft.com/fabric/get-started/copilot-fabric-overview](https://learn.microsoft.com/fabric/get-started/copilot-fabric-overview) | 02 |
| Fabric Data Agents | [learn.microsoft.com/fabric/data-science/agents-overview](https://learn.microsoft.com/fabric/data-science/agents-overview) | 04 |
| OneLake Documentation | [learn.microsoft.com/fabric/onelake/onelake-overview](https://learn.microsoft.com/fabric/onelake/onelake-overview) | 01 |
| Fabric Lakehouse | [learn.microsoft.com/fabric/data-engineering/lakehouse-overview](https://learn.microsoft.com/fabric/data-engineering/lakehouse-overview) | 01, 10 |
| Fabric Warehouse | [learn.microsoft.com/fabric/data-warehouse](https://learn.microsoft.com/fabric/data-warehouse/) | 01, 10 |
| GitHub Copilot Documentation | [docs.github.com/copilot](https://docs.github.com/copilot) | 03, 10 |
| Model Context Protocol (MCP) | [modelcontextprotocol.io](https://modelcontextprotocol.io/) | 06, 10 |
| Fabric REST API | [learn.microsoft.com/rest/api/fabric](https://learn.microsoft.com/rest/api/fabric/) | 03, 05 |
| Azure CLI | [learn.microsoft.com/cli/azure](https://learn.microsoft.com/cli/azure/) | 10 |

### GitHub Repositories

| Repository | URL | Modules |
|-----------|-----|:-------:|
| Skills for Fabric | [github.com/microsoft/skills-for-fabric](https://github.com/microsoft/skills-for-fabric) | 05, 06, 10 |
| IQ Series | [github.com/microsoft/iq-series](https://github.com/microsoft/iq-series) | 08, 10 |
| Fabric Samples | [github.com/microsoft/fabric-samples](https://github.com/microsoft/fabric-samples) | 01, 10 |
| This Curriculum | [github.com/shinyay/getting-started-with-fabric-iq](https://github.com/shinyay/getting-started-with-fabric-iq) | All |

### Blog Posts & Announcements

| Title | URL |
|-------|-----|
| Introducing Microsoft Fabric | [azure.microsoft.com/blog/introducing-microsoft-fabric](https://azure.microsoft.com/blog/introducing-microsoft-fabric-and-copilot-in-microsoft-power-bi/) |
| Fabric GA Announcement (Ignite 2023) | [microsoft.com/microsoft-fabric-generally-available](https://www.microsoft.com/en-us/microsoft-365/blog/2023/11/15/introducing-microsoft-365-copilot-generally-available/) |
| GitHub Copilot Agent Mode | [github.blog/changelog/copilot-agent-mode](https://github.blog/changelog/) |
| MCP Specification | [spec.modelcontextprotocol.io](https://spec.modelcontextprotocol.io/) |

### Community & Learning

| Resource | URL | Description |
|----------|-----|-------------|
| Fabric Community | [community.fabric.microsoft.com](https://community.fabric.microsoft.com/) | Official forums and discussion |
| Fabric Ideas | [ideas.fabric.microsoft.com](https://ideas.fabric.microsoft.com/) | Feature requests and voting |
| Microsoft Learn — Fabric Path | [learn.microsoft.com/training/fabric](https://learn.microsoft.com/training/paths/get-started-fabric/) | Free guided learning path |
| GitHub Community | [github.com/orgs/community](https://github.com/orgs/community/discussions) | GitHub Copilot discussions |

### YouTube Channels

| Channel | Focus |
|---------|-------|
| [Microsoft Fabric](https://www.youtube.com/@MicrosoftFabric) | Official Fabric updates, tutorials, demos |
| [Guy in a Cube](https://www.youtube.com/@GuyInACube) | Power BI and Fabric deep dives |
| [Mr. Excel / MrExcel.com](https://www.youtube.com/@MrExcel) | Data analytics and Fabric tutorials |
| [GitHub](https://www.youtube.com/@GitHub) | Copilot features, Agent Mode, MCP |

### Tools & Extensions

| Tool | Purpose | Install |
|------|---------|---------|
| VS Code | Development environment | [code.visualstudio.com](https://code.visualstudio.com/) |
| GitHub Copilot | AI pair programmer | VS Code Extensions marketplace |
| MSSQL Extension | SQL Server / Fabric connectivity | VS Code Extensions marketplace |
| Azure CLI | Azure resource management | [install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli) |
| Node.js | MCP server runtime | [nodejs.org](https://nodejs.org/) |

---

## 16. Key Takeaways

Here are the **essential lessons** from the entire 10-module curriculum:

1. **Microsoft Fabric is a unified platform** — not just a collection of tools. OneLake eliminates data silos, and all workloads (Lakehouse, Warehouse, Power BI, Data Science) share the same storage and governance model. _(Module 01)_

2. **There are two Copilots for Fabric** — and they serve different audiences. **Copilot in Fabric** is the portal-native AI for business users (DAX, SQL, reports). **GitHub Copilot** is the developer AI for VS Code (notebooks, APIs, agent building). Use both. _(Modules 02 & 03)_

3. **Data Agents transform queries into conversations** — instead of writing SQL, users ask questions in natural language. The quality of an agent depends on its **instructions**, **example queries**, and **data model understanding**. _(Module 04)_

4. **Skills extend what Copilot can do with Fabric** — the `skills-for-fabric` repository provides production-ready agent skills for both consuming (querying) and authoring (creating) Fabric resources. _(Module 05)_

5. **MCP is the universal protocol for AI-to-tool communication** — it lets any AI client (not just GitHub Copilot) interact with Fabric through a standardized interface. It's the **HTTP of AI integrations**. _(Module 06)_

6. **Fabric IQ adds business context to raw data** — ontologies, entity types, and relationships turn tables and columns into business-meaningful concepts that AI agents can reason about. _(Module 07)_

7. **The IQ Series provides deep-dive episodes** — for teams that want to go beyond the basics, the IQ Series offers structured learning paths, deployable samples, and advanced scenarios. _(Module 08)_

8. **Architecture matters** — security (row-level, column-level), governance (Purview integration), and design patterns (medallion, event-driven) are not afterthoughts. Build them into your pipeline from day one. _(Module 09)_

9. **Start simple, iterate fast** — you don't need a perfect architecture on day one. Start with a Lakehouse and a Data Agent, get feedback from users, then evolve into medallion architectures, IQ ontologies, and MCP integrations. _(Module 10)_

10. **The ecosystem is evolving rapidly** — Microsoft Fabric, GitHub Copilot, MCP, and Fabric IQ are all actively developed. Stay current by following the official documentation, community forums, and GitHub repositories listed in this curriculum. _(All modules)_

---

## 🎓 Congratulations!

You've completed the **Getting Started with Fabric IQ** curriculum. You now have:

- A solid understanding of the Microsoft Fabric platform
- Practical experience with both Copilot in Fabric and GitHub Copilot
- Working knowledge of Data Agents, Skills, MCP, and Fabric IQ
- A hands-on project you can extend and build upon
- A roadmap for advanced topics and continued learning

**The best next step?** Take what you've built in this walkthrough and connect it to **your own data**. Replace the sample CSVs with real business data, customize the Data Agent instructions for your domain, and start building the analytics pipeline your team needs.

Happy building! 🚀

---

<div align="center">

**[← Module 09: Architecture & Patterns](09-architecture-and-patterns.md)** · **[Back to README](../README.md)**

</div>
