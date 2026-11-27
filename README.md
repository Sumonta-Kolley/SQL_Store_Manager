<div align="center">

# 🛒 SQL Store Manager

### Learn SQL by doing: database design, CRUD, joins, subqueries and aggregates, all in one interactive Streamlit app.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Frontend-FF4B4B?logo=streamlit&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data-150458?logo=pandas&logoColor=white)
![Tests](https://img.shields.io/badge/Backend%20tests-6%20passing-2E8B57)

</div>

---

## 📑 Table of Contents

- [✨ Features](#-features)
- [🖼️ The Five Pages](#️-the-five-pages)
- [🧰 Tech Stack](#-tech-stack)
- [📂 Project Structure](#-project-structure)
- [🧱 Database Design](#-database-design)
- [🚀 Getting Started (Step by Step)](#-getting-started-step-by-step)
- [🔎 Query Lab: The 16 Showcase Queries](#-query-lab-the-16-showcase-queries)
- [🔐 Safety and Integrity Features](#-safety-and-integrity-features)
- [🧪 Running the Tests](#-running-the-tests)
- [🧯 Troubleshooting](#-troubleshooting)
- [⚠️ Limitations](#️-limitations)
- [🗺️ Ideas for Improvement](#️-ideas-for-improvement)
- [📄 License](#-license)

---

## ✨ Features

| | Feature | Description |
|---|---|---|
| 🧱 | **Proper database design** | 5 tables in 3NF, a junction table, a view, indexes and constraints. |
| 🗂️ | **Full CRUD** | Create, read, update and delete rows on 4 tables, with search. |
| 🛍️ | **Transactional orders** | Place an order, save its items and reduce stock in one transaction. |
| 🔎 | **Query Lab** | 16 ready-made queries covering joins, subqueries and aggregates, each explained. |
| ✍️ | **Safe custom SQL** | Write your own `SELECT` on a read-only connection. |
| 📊 | **Dashboard** | KPIs plus charts for revenue by category, monthly revenue and order status. |
| ♻️ | **One-click reset** | Rebuild the database with sample data from the sidebar. |
| 🧪 | **Backend tests** | Tests for queries, CRUD, constraints, rollback and the read-only runner. |

---

## 🖼️ The Five Pages

| Page | What you can do |
|---|---|
| 📊 **Dashboard** | See customers, products, orders and revenue (excluding cancelled orders), plus charts and the top 5 customers. |
| 🗂️ **CRUD Manager** | Pick a table, then insert, search, edit or delete rows through forms. |
| 🛍️ **Place Order** | Choose a customer and products, set quantities and place an order. Stock updates automatically. |
| 🔎 **Query Lab** | Read the explanation, view the SQL, see the result, then tweak it in the Custom SQL tab. |
| 🧱 **Schema & Design** | View the ER diagram, design decisions, column details and the full `schema.sql`. |

---

## 🧰 Tech Stack

| Tool | Used for |
|---|---|
| **Python** | Application and database logic |
| **SQLite** (`sqlite3`) | Embedded relational database |
| **Pandas** | Reading query results into tables |
| **Streamlit** | Web interface |
| **Matplotlib + Seaborn** | Dashboard charts |
| **Graphviz** (via Streamlit) | ER diagram |

---

## 📂 Project Structure

```text
sql-store-manager/
├── app.py               # 🖥️ Streamlit frontend (5 pages)
├── db.py                # 🗄️ Connection, seed data, CRUD, transactional create_order
├── queries.py           # 🔎 16 showcase queries + read-only SQL runner
├── test_backend.py      # 🧪 Backend tests
├── sql/
│   └── schema.sql       # 🧱 Tables, keys, constraints, indexes, view
├── store.db             # 💾 SQLite database (auto-created on first launch)
├── requirements.txt     # 📋 Dependencies
└── README.md
```

> 💡 `app.py` must be named exactly that, because the app's docstring and the run command below use it. If your copy is named differently, rename it.

---

## 🧱 Database Design

### Entity-relationship diagram

```mermaid
erDiagram
    categories  ||--o{ products    : "has"
    customers   ||--o{ orders      : "places"
    orders      ||--o{ order_items : "contains"
    products    ||--o{ order_items : "appears in"

    categories {
        int category_id PK
        text name "unique"
    }
    products {
        int product_id PK
        int category_id FK
        text name
        real price
        int stock
    }
    customers {
        int customer_id PK
        text full_name
        text email "unique"
        text city
        text created_at
    }
    orders {
        int order_id PK
        int customer_id FK
        text order_date
        text status
    }
    order_items {
        int order_item_id PK
        int order_id FK
        int product_id FK
        int quantity
        real unit_price
    }
```

### Key design decisions

| Decision | Why |
|---|---|
| **Third normal form (3NF)** | Category names are stored once in `categories`, not repeated on every product. |
| **`order_items` junction table** | Resolves the many-to-many relationship between orders and products. |
| **`unit_price` copied into `order_items`** | Old orders keep their original price even if a product's price changes later. |
| **Order totals as a view** (`v_order_totals`) | Totals are calculated, never stored, so they can't go out of sync. |
| **Indexes** | On every foreign key and on `order_date` for faster joins and date filters. |

### Constraints

| Type | Where |
|---|---|
| `NOT NULL` | All key business columns |
| `UNIQUE` | `categories.name`, `customers.email`, and `(order_id, product_id)` in `order_items` |
| `CHECK` | `price >= 0`, `stock >= 0`, `quantity > 0`, `unit_price >= 0`, and status must be Pending, Shipped, Delivered or Cancelled |
| Foreign keys | `RESTRICT` on deleting a parent that is still referenced; `CASCADE` from orders to their items |

### Sample data (created automatically)

| Table | Rows |
|---|---|
| categories | 6 |
| customers | 12 (two of them never order, to demonstrate anti-joins) |
| products | 16 |
| orders | 40 |
| order_items | about 100 (varies by seed logic) |

The data uses a fixed random seed (`42`), so every reset gives the same result.

---

## 🚀 Getting Started (Step by Step)

### ✅ Prerequisites

- **Python 3.10 or newer** (the code uses modern type hints such as `str | None`)
- **pip**
- A terminal

---

### Step 1 · Get the project

```bash
git clone <your-repository-url>
cd sql-store-manager
```

Or download the ZIP and extract it. Make sure the folder contains `app.py`, `db.py`, `queries.py` and a `sql/` folder with `schema.sql` inside it.

---

### Step 2 · Create a virtual environment

**Windows (PowerShell)**

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

✅ You should see `(.venv)` at the start of your prompt.

---

### Step 3 · Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

---

### Step 4 · Launch the app 🚀

```bash
streamlit run app.py
```

Open the URL Streamlit prints (usually **http://localhost:8501**).

> The database `store.db` is created and filled with sample data **automatically on first launch**. You don't need a separate setup command.
>
> If `streamlit` isn't found, use `python -m streamlit run app.py`.

---

### Step 5 · Take a tour 🧭

1. Open **📊 Dashboard** to see the sample store at a glance.
2. Open **🗂️ CRUD Manager**, choose `categories`, and add, rename and delete a category.
3. Open **🛍️ Place Order**, pick a customer and products, and place an order. Check that the stock dropped.
4. Open **🔎 Query Lab** and run a few queries. Then try your own in **✍️ Custom SQL**.
5. Open **🧱 Schema & Design** to see how it all fits together.
6. Made a mess? Click **♻️ Reset database to sample data** in the sidebar.

---

## 🔎 Query Lab: The 16 Showcase Queries

Every query comes with a plain-English explanation in the app.

### 🔗 Joins (5)

| Query | Concept |
|---|---|
| Products with their category | `INNER JOIN` |
| Categories with product counts | `LEFT JOIN` keeps empty categories |
| Customer spend, including customers with no orders | Chained `LEFT JOIN`s and `COALESCE` |
| Full order details | 5-table join across the whole schema |
| Customer pairs from the same city | `SELF JOIN` |

### 🧩 Subqueries (7)

| Query | Concept |
|---|---|
| Products priced above average | Scalar subquery in `WHERE` |
| Customers who bought Electronics | `IN` subquery |
| Customers who never ordered | `NOT EXISTS` |
| Products never ordered | `NOT IN` |
| Priced above own category average | Correlated subquery |
| Top 5 customers | Derived table (subquery in `FROM`) |
| Revenue share by category | Scalar subquery in `SELECT` |

### 📈 Aggregates (4)

| Query | Concept |
|---|---|
| Cities with 2 or more customers | `GROUP BY` + `HAVING` |
| Monthly revenue | `strftime` date grouping |
| Best seller per category | Window function `RANK() OVER (PARTITION BY ...)` |
| Order totals | Querying a stored `VIEW` |

### ✍️ Write your own

The **Custom SQL** tab accepts a single `SELECT` (or `WITH`) statement. Try:

```sql
SELECT city, COUNT(*) AS customers
FROM customers
GROUP BY city
ORDER BY customers DESC;
```

---

## 🔐 Safety and Integrity Features

| Feature | How it works |
|---|---|
| 🧱 **Whitelisted tables and columns** | The UI can only touch tables and columns listed in `db.TABLES`, so names can never be injected. |
| 🧾 **Parameterised values** | All values are passed with `?` placeholders, never pasted into SQL. |
| 🔁 **Atomic orders** | `create_order` inserts the order, its items and the stock updates in one transaction. If anything fails (for example, not enough stock), everything is rolled back. |
| 🔒 **Read-only query runner** | Custom SQL runs on a connection opened with `mode=ro`, so it cannot change data. |
| 🚫 **Statement filtering** | Only `SELECT` and `WITH` are accepted, and only one statement at a time. |
| 🔗 **Foreign keys enabled** | `PRAGMA foreign_keys = ON` is set on every connection, since SQLite needs this each time. |
| 🛑 **Friendly errors** | Constraint violations and validation errors appear as messages instead of crashes. |

---

## 🧪 Running the Tests

```bash
python test_backend.py
```

Or with pytest:

```bash
pip install pytest
pytest test_backend.py
```

**Expected output:**

```text
PASS test_all_showcase_queries_run
PASS test_crud_roundtrip
PASS test_constraints
PASS test_order_transaction_rollback
PASS test_create_order_reduces_stock
PASS test_readonly_runner_blocks_writes
```

| Test | What it proves |
|---|---|
| `test_all_showcase_queries_run` | All 16 queries execute without errors. |
| `test_crud_roundtrip` | Insert, update and delete work. |
| `test_constraints` | `CHECK` and `RESTRICT` rules block bad data. |
| `test_order_transaction_rollback` | A failed order leaves no partial data. |
| `test_create_order_reduces_stock` | Placing an order lowers stock correctly. |
| `test_readonly_runner_blocks_writes` | Write and multi-statement SQL is rejected. |

> ⚠️ **The tests reset `store.db` to the sample data** before running. Any changes you made in the app will be lost, so don't run them if you want to keep your data.

---

## 🧯 Troubleshooting

| Problem | Fix |
|---|---|
| `FileNotFoundError` for `schema.sql` | Make sure `sql/schema.sql` exists next to `db.py`. |
| `ModuleNotFoundError` | Activate your virtual environment and run `pip install -r requirements.txt`. |
| Syntax error mentioning `str \| None` | You're on Python older than 3.10. Upgrade Python. |
| `streamlit` not recognised | Use `python -m streamlit run app.py`. |
| Warning about `use_container_width` | Newer Streamlit versions deprecate it. It's only a warning, but you can replace it with `width="stretch"`. |
| "Database constraint violated" when deleting | The row is still referenced by another table. Delete the child rows first. |
| "Not enough stock" when ordering | Choose a smaller quantity or edit the product's stock in the CRUD Manager. |
| App shows old or broken data | Click **Reset database to sample data** in the sidebar, or delete `store.db` and restart. |
| "Only SELECT / WITH queries are allowed" | The Custom SQL tab is read-only by design. Use the CRUD Manager to change data. |

---

## ⚠️ Limitations

- 🎓 This is a **learning project** using sample data, not a production system.
- 🗃️ SQLite suits one user at a time. It isn't designed for many simultaneous writers.
- 🔄 Changing an order's status to **Cancelled** does **not** restore product stock.
- 🔤 The query runner rejects any statement containing a semicolon, even inside a text value.
- 📅 Dates are stored as text in ISO format (`YYYY-MM-DD`), which is how SQLite handles them.
- 🖼️ Dashboard charts are created on every page refresh, which is fine at this size.
- 🔓 There is no login or user roles.

---

## 🗺️ Ideas for Improvement

- [ ] Restore stock automatically when an order is cancelled
- [ ] Add a `suppliers` table and a `reviews` table
- [ ] Add CSV export buttons for tables and query results
- [ ] Show the query execution plan (`EXPLAIN QUERY PLAN`) in the Query Lab
- [ ] Add more window functions (running totals, `LAG`/`LEAD`)
- [ ] Pin dependency versions in `requirements.txt`
- [ ] Add a Dockerfile for one-command setup
- [ ] Deploy on Streamlit Community Cloud

---

## 📄 License

No license is currently specified. Add a `LICENSE` file (for example MIT) before sharing or redistributing the project.

---

<div align="center">

**Built for learning 🎓 · SQLite + Streamlit 🗄️ · Query, break, reset, repeat 🔁**

⭐ If this project helped you, consider giving it a star!

</div>
