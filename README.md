<div id="top" align="center">

<!-- Trending Google Fonts: Space Grotesk (Display), Plus Jakarta Sans (Body), JetBrains Mono (Code) -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700&family=JetBrains+Mono:wght@400;600&display=swap" rel="stylesheet">

<br>

<h1 style="font-family: 'Space Grotesk', 'Plus Jakarta Sans', 'Inter', -apple-system, BlinkMacSystemFont, sans-serif; font-size: 2.75rem; font-weight: 800; letter-spacing: -0.03em; color: #4F46E5; margin-bottom: 0.35rem;">
  🏪 SmartStock POS <span style="color: #0EA5E9;">&amp;</span> Billing Suite
</h1>

<p style="font-family: 'Plus Jakarta Sans', 'Inter', sans-serif; font-size: 1.1rem; font-weight: 500; color: #64748B; max-width: 740px; margin-top: 0; line-height: 1.6;">
  <strong>Smart Inventory &amp; Billing System</strong> — A full-stack Python &amp; PostgreSQL retail management suite featuring a modern Streamlit Point-of-Sale dashboard, interactive revenue analytics, automated stock tracking, and commercial-grade receipt generation.
</p>

<!-- Cohesive Tech Stack Badges (Indigo #4F46E5 · Sky #0EA5E9 · Emerald #10B981 · Slate #1E293B) -->
<p>
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.11%2B-4F46E5?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.11+"></a>
  <a href="https://www.postgresql.org/"><img src="https://img.shields.io/badge/PostgreSQL-14%2B-0EA5E9?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"></a>
  <a href="https://streamlit.io/"><img src="https://img.shields.io/badge/Streamlit-Web%20Suite-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit"></a>
  <a href="https://pandas.pydata.org/"><img src="https://img.shields.io/badge/Pandas-Data%20Engine-1E293B?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas"></a>
  <a href="https://altair-viz.github.io/"><img src="https://img.shields.io/badge/Altair-Analytics-6366F1?style=for-the-badge&logo=vega&logoColor=white" alt="Altair"></a>
  <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/License-MIT-10B981?style=for-the-badge&logo=opensourceinitiative&logoColor=white" alt="MIT License"></a>
</p>

<!-- Quick Navigation -->
<p style="font-family: 'Plus Jakarta Sans', 'Inter', sans-serif; font-size: 0.95rem;">
  <a href="#overview">Overview</a> •
  <a href="#features">Features</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#installation">Installation</a> •
  <a href="#usage">Usage</a> •
  <a href="#screenshots">Screenshots</a> •
  <a href="#contributing">Contributing</a> •
  <a href="#license">License</a> •
  <a href="#contact">Contact</a>
</p>

</div>

---

<a id="overview"></a>

## 🌟 Project Overview

**SmartStock POS & Billing Suite** (*Smart Inventory & Billing System*) is a relational database application built on **Python** and **PostgreSQL** (`Ecommerce` database) that streamlines everyday retail operations from a single unified workspace. Designed for clarity and speed, it pairs a sleek **Streamlit SaaS-style web interface** with a modular **terminal CLI hub** so teams can manage customers, track product stock levels, ring up multi-item sales, and monitor revenue trends effortlessly. Whether you are processing live point-of-sale checkouts with downloadable receipts or inspecting low-stock alerts and top-selling items, every transaction updates your database and inventory in real time.

---

<a id="features"></a>

## ✨ Key Features

- **📊 Executive Dashboard (`app.py`)**
  - Displays live KPI metric cards for **Total Customers**, **Total Products**, **Total Sales**, **Total Revenue**, and **Inventory Stock Value**.
  - Provides one-click Quick Actions (`Create New Sale`, `Add Customer`, `Add Product`, `Open Analytics`), an interactive **Altair** daily revenue area chart, recent transaction history, and an **Inventory Health Watchlist** with progress bars.
- **👥 Customer Relationship Management (`customers.py`)**
  - Full CRUD workflows (`View`, `Add`, `Update`, `Delete`) with automatic PostgreSQL ID sequence synchronization.
  - Instant live filtering by customer name, contact information, or numeric ID, plus dedicated customer purchase history reporting.
- **📦 Product Catalog & Stock Control (`products.py`)**
  - Complete catalog management with unit pricing, product descriptions, real-time total stock valuation, and segmented status filters (`All`, `In Stock`, `Low Stock`, `Out of Stock`).
  - Automated stock alerts flagging items below **10 units** (`Low`) and **3 units or fewer** (`Critical`), plus automatic stock deduction during checkout.
- **🧾 Point-of-Sale & Automated Billing (`sales.py`, `sales_items.py`)**
  - Two-step POS checkout workflow: start an active sale session, add line items with live stock checks and custom/default pricing, and finalize order totals automatically.
  - Renders crisp, commercial-grade **HTML Sales Receipts** (`INV-XXXX` with `PAID` / `OPEN ORDER` status badges) and supports one-click **`.txt` receipt downloads**.
- **📈 Business Intelligence & Analytics (`app.py`, `sales.py`)**
  - Five specialized reporting views: **Sales Summary**, **Sales by Date Range**, **Top Selling Products** (Top 10 leaderboard & bar chart), **Low Stock Alert**, and **Customer Purchase History**.
- **💻 Dual-Mode Experience (Web UI + CLI Hub)**
  - Run the polished dark/light-adaptive **Streamlit Web Suite** (`app.py`) or manage every table directly from the terminal using the interactive menu system (`main.py`).

---

<a id="architecture"></a>

## 🏗️ Architecture & Project Structure

The project separates PostgreSQL connection management, domain CRUD classes, and presentation layers into clean, reusable Python modules:

```mermaid
flowchart LR
    subgraph UI["Presentation Layer"]
        WEB["🌐 Streamlit Web Suite<br/>(app.py)"]
        CLI["💻 Terminal CLI Hub<br/>(main.py)"]
    end

    subgraph CORE["Domain Modules"]
        CUST["👥 Customer<br/>(customers.py)"]
        PROD["📦 Product<br/>(products.py)"]
        SALE["🧾 Sale<br/>(sales.py)"]
        ITEM["🛒 SaleItem<br/>(sales_items.py)"]
    end

    subgraph DB["Persistence Layer"]
        CONN["🔌 Connection Pool<br/>(Database.py)"]
        PG[("🐘 PostgreSQL<br/>Database: Ecommerce")]
    end

    WEB --> CUST & PROD & SALE & ITEM
    CLI --> CUST & PROD & SALE & ITEM
    WEB --> CONN
    CUST & PROD & SALE & ITEM --> CONN
    CONN --> PG
```

### Module Breakdown

| File | Role | Key Responsibilities |
| :--- | :--- | :--- |
| [`app.py`](app.py) | **Web Application** | Streamlit UI, custom CSS theming (`Inter` font & Indigo/Sky palette), POS checkout, Altair charts, HTML & `.txt` receipts |
| [`main.py`](main.py) | **CLI Entrypoint** | Interactive terminal menu routing to Customer, Product, and Sales workflows |
| [`Database.py`](Database.py) | **Database Config** | Configures and initializes the `psycopg2` connection (`conn`) to PostgreSQL |
| [`customers.py`](customers.py) | **Customer Model** | `Customer` class for table creation, CRUD operations, search (`ILIKE`), and customer sales lookup |
| [`products.py`](products.py) | **Product Model** | `Product` class for catalog table setup, inventory CRUD, and product lookups |
| [`sales.py`](sales.py) | **Sales Model** | `Sale` class for transaction headers, itemized bill generation, date-range totals, and top-selling queries |
| [`sales_items.py`](sales_items.py) | **Line-Item Model** | `SaleItem` class for managing individual product line items (`sale_items` table) and order subtotals |
| [`assests/`](assests) | **Visual Assets** | High-resolution screenshots showcasing every module of the web application |

---

<a id="installation"></a>

## ⚙️ Installation

### Prerequisites

Before getting started, ensure you have the following installed on your machine:

- **Python 3.11 or higher** *(verified on Python 3.13)* — [Download Python](https://www.python.org/downloads/)
- **PostgreSQL 14 or higher** running locally on port `5432` — [Download PostgreSQL](https://www.postgresql.org/download/)
- **pip** (Python package manager, included with Python)

### Step-by-Step Setup

1. **Navigate to the project directory** *(or clone your repository copy)*:

   ```bash
   cd "10 Project (SQL)"
   ```

2. **Create and activate a virtual environment** *(recommended)*:

   - **Windows (PowerShell):**
     ```powershell
     python -m venv .venv
     .\.venv\Scripts\Activate.ps1
     ```
   - **macOS / Linux:**
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```

3. **Install the required Python dependencies**:

   ```bash
   pip install streamlit psycopg2-binary pandas altair
   ```

   > [!TIP]
   > If you already have PostgreSQL C development headers installed and prefer building from source, you may substitute `psycopg2` for `psycopg2-binary`.

4. **Create the PostgreSQL database**:

   Open `psql` or pgAdmin and create the `Ecommerce` database expected by [`Database.py`](Database.py):

   ```sql
   CREATE DATABASE "Ecommerce";
   ```

5. **Configure your database credentials**:

   Open [`Database.py`](Database.py) and replace `"Enter Your database Password"` with your actual PostgreSQL password (and update `host`, `user`, or `port` if non-default):

   ```python
   import psycopg2

   def connection():
       con = psycopg2.connect(
           host="localhost",
           database="Ecommerce",
           user="postgres",
           password="your_postgres_password",
           port="5432",
       )
       return con
   ```

   > [!IMPORTANT]
   > Never commit real database passwords to public version control. Remember to restore placeholders or load credentials from environment variables before pushing changes.

6. **Launch the application**:

   Run the Streamlit web suite — all four PostgreSQL tables (`customers`, `products`, `sales`, `sale_items`) and ID sequences will be initialized automatically on startup:

   ```bash
   streamlit run app.py
   ```

<details>
<summary><strong>🗄️ View Auto-Generated PostgreSQL Table Schemas</strong></summary>

```sql
CREATE TABLE IF NOT EXISTS customers (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    contact VARCHAR(100) NOT NULL
);

CREATE TABLE IF NOT EXISTS products (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    price DECIMAL(10, 2) NOT NULL,
    quantity INTEGER NOT NULL
);

CREATE TABLE IF NOT EXISTS sales (
    id SERIAL PRIMARY KEY,
    customer_id INTEGER NOT NULL,
    date DATE NOT NULL,
    total_amount DECIMAL(10, 2) NOT NULL
);

CREATE TABLE IF NOT EXISTS sale_items (
    id SERIAL PRIMARY KEY,
    sale_id INTEGER NOT NULL,
    product_id INTEGER NOT NULL,
    quantity INTEGER NOT NULL,
    price DECIMAL(10, 2) NOT NULL
);
```

</details>

---

<a id="usage"></a>

## 🚀 Usage Examples

### 1. Launch the Streamlit Web Suite (Recommended)

Start the interactive Point-of-Sale & Analytics web dashboard:

```bash
streamlit run app.py
```

Once running, open your browser to `http://localhost:8501` to access:
- **Dashboard** for real-time metrics, quick actions, and inventory watchlists.
- **Customers** & **Products** tabs for searchable CRUD management.
- **Sales & Billing** to start a POS cart session, deduct stock automatically, and generate printable/downloadable receipts.
- **Analytics & Reports** for revenue trends, date-range queries, top sellers, and low-stock alerts.

---

### 2. Run the Terminal CLI Hub

If you prefer working directly in the command line, launch [`main.py`](main.py):

```bash
python main.py
```

Example interactive session:

```text
Connention successful
1. Customer Management
2. Product Management
3. Sales Management
4. Exit
Select an option: 2
1. Create Table
2. Insert Product
3. Update Product
4. Delete Product
5. View Products
6. View Product by ID
0. Exit
Enter choice: 5
```

---

### 3. Use Domain Modules Programmatically in Python

You can also import and invoke the `Customer`, `Product`, and `Sale` classes directly in custom scripts or notebooks:

```python
from customers import Customer
from products import Product
from sales import Sale
from sales_items import SaleItem

# 1. Ensure database tables exist
Customer.create_table()
Product.create_table()
Sale.create_table()
SaleItem.create_table()

# 2. Register a customer and add a product to inventory
Customer.insert_customer("Jane Doe", "jane.doe@example.com")
Product.insert_product(
    name="Wireless Mechanical Keyboard",
    description="Hot-swappable 75% tactile mechanical keyboard",
    price=129.99,
    quantity=25,
)

# 3. Inspect current catalog inventory
for product in Product.view_products():
    prod_id, name, desc, price, qty = product
    print(f"#{prod_id} | {name} — ${price:.2f} ({qty} in stock)")

# 4. Run built-in analytical queries
top_sellers = Sale.get_top_selling_products()
monthly_revenue = Sale.get_total_sales_by_date("2026-11-01", "2026-11-30")
print("Top Selling Products (ID, Units):", top_sellers)
print("Monthly Revenue:", monthly_revenue)
```

---

<a id="screenshots"></a>

## 📸 Screenshots

Explore the live **Smart Inventory & Billing System** interface across all five core workspaces:

<div align="center">

<h4>1. Executive Dashboard &amp; Revenue Overview</h4>
<img src="assests/1.png" alt="Smart Inventory &amp; Billing Dashboard" width="900">
<p><em><strong>Executive Dashboard:</strong> Live KPI cards (customers, products, sales, revenue &amp; stock value), one-click Quick Actions, an interactive Altair revenue trend chart, recent transactions, and the Inventory Health Watchlist.</em></p>

<br>

<h4>2. Customer Management Directory</h4>
<img src="assests/2.png" alt="Customer Management Workspace" width="900">
<p><em><strong>Customer Management:</strong> Segmented action tabs (View, Add, Update, Delete), instant multi-field search filtering, total account counters, and clean tabular customer records.</em></p>

<br>

<h4>3. Product Catalog &amp; Stock Status Filtering</h4>
<img src="assests/3.png" alt="Product Management Inventory Control" width="900">
<p><em><strong>Product Management:</strong> Real-time inventory valuation metrics, low-stock counters (&lt;10 units), segmented stock filters (<code>All</code>, <code>In Stock</code>, <code>Low Stock</code>, <code>Out of Stock</code>), and instant product search.</em></p>

<br>

<h4>4. Point-of-Sale Invoicing &amp; Receipt Export</h4>
<img src="assests/4.png" alt="Sales Management and POS Receipt Generation" width="900">
<p><em><strong>Sales Management &amp; Billing:</strong> Commercial-grade itemized POS receipt view (<code>INV-0002</code>, <code>PAID</code> status badge, line-item breakdown, and grand total) paired with a one-click <code>Download Receipt (.txt)</code> export.</em></p>

<br>

<h4>5. Analytics &amp; Intelligence Reports</h4>
<img src="assests/5.png" alt="Analytics and Reports Module" width="900">
<p><em><strong>Analytics &amp; Reports:</strong> Multi-tab business intelligence featuring Total Sales, Total Revenue, Average Order Value, an interactive Daily Sales Trend chart, and an expandable Daily Revenue Table.</em></p>

</div>

---

<a id="contributing"></a>

## 🤝 Contributing

Contributions make the open-source community thrive, and **every improvement is warmly welcome!** Whether you want to fix a bug, refine SQL queries, add unit tests, or expand the UI, we would love to collaborate with you.

### How to Contribute

1. **Fork the repository** to your personal GitHub account.
2. **Create a dedicated feature branch** from `main`:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Make your changes** cleanly:
   - Follow PEP 8 formatting and keep database queries parameterized (`%s` placeholders) to prevent SQL injection.
   - Verify both the Streamlit web app (`streamlit run app.py`) and the CLI hub (`python main.py`) run cleanly.
4. **Commit your work** with clear, descriptive messages:
   ```bash
   git commit -m "feat: add PDF invoice export option"
   ```
5. **Push your branch and open a Pull Request** explaining *what* changed and *why*.

> [!NOTE]
> **Looking for ideas to get started?** Great first contributions include adding a `requirements.txt` file, loading PostgreSQL credentials from `.env` via `python-dotenv`, adding foreign-key constraints between `sales`/`sale_items` and `customers`/`products`, or adding PDF invoice generation.

---

<a id="license"></a>

## 📄 License

This project is distributed under the **MIT License** — you are free to use, modify, and distribute this software for personal or commercial projects with proper attribution.

See the full license terms at: **[MIT License — Open Source Initiative](https://opensource.org/licenses/MIT)**

---

<a id="contact"></a>

## 📬 Contact Information

Have questions, feedback, or ideas for new retail & billing features? Feel free to reach out!

| Channel | Details |
| :--- | :--- |
| **👤 Maintainer** | Sujal Panchal|
| **📧 Email** | [sujalpanchal257@gmail.com]|
| **🐙 GitHub** | [https://github.com/sujalpanchal-25]|
| **💼 LinkedIn** | [https://www.linkedin.com/in/sujal-panchal-11686035a/]|
| **🌐 Project Website** | Run locally at `http://localhost:8501` via `streamlit run app.py` |

---

<p align="center">
  Built with ❤️ using <strong>Python</strong>, <strong>PostgreSQL</strong>, and <strong>Streamlit</strong>
  <br><br>
  <a href="#top">⬆️ Back to Top</a>
</p>
