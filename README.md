# SQL Store Manager

A complete SQL learning project: **database design, CRUD, joins, subqueries and aggregates**,
with a **Python (sqlite3 + pandas) backend** and a **Streamlit frontend**.

## Run it
```bash
pip install -r requirements.txt
streamlit run app.py
```
The database (`store.db`) is created and filled with sample data on first launch.
Use the sidebar button to reset it any time.

## Project layout
| File | Purpose |
|---|---|
| `sql/schema.sql` | Tables, keys, constraints, indexes, view |
| `db.py` | Connection, seed data, CRUD functions, transactional `create_order` |
| `queries.py` | 17 showcase queries (joins / subqueries / aggregates) + read-only SQL runner |
| `app.py` | Streamlit UI (5 pages) |
| `test_backend.py` | Backend tests: `python test_backend.py` |

## What each topic maps to
- **Database design:** 5 tables in 3NF, junction table, view, indexes, CHECK/UNIQUE/FK constraints (see *Schema & Design* page).
- **CRUD:** *CRUD Manager* page (Create / Read / Update / Delete on 4 tables) and *Place Order*.
- **Joins:** INNER, LEFT, multi-table (5-way), SELF join.
- **Subqueries:** scalar, IN, NOT IN, EXISTS / NOT EXISTS, correlated, derived table, subquery in SELECT.
- **Extras:** GROUP BY / HAVING, window function (`RANK`), view, transaction with rollback.

## Ideas to extend
Add a `suppliers` table, a `reviews` table, order-cancel logic that restores stock, or CSV export buttons.
