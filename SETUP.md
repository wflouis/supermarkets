# Set up data for analysis

Follow these steps from the project folder. You need Python and Docker Desktop.

## 1. Install Python packages

In PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt ipykernel
```

## 2. Start the database

```powershell
Copy-Item .env.example .env
```

Set `DB_USER=DA_team` and `DB_PASSWORD=DataAnalytics` in `.env`, then start PostgreSQL:

```powershell
docker compose up -d db
```

## 3. Load the data

Open [import_to_db.ipynb](../notebooks/import_to_db.ipynb) in VS Code, choose the `.venv` Python kernel, and run its cells in order. Set the notebook working directory to `notebooks`.

Then run [db_connection_check.ipynb](../notebooks/db_connection_check.ipynb) to confirm the connection and display a few product rows.

**Warning:** the notebook recreates its database tables, deleting any existing data. The import notebook has not been verified end-to-end, so check the cell outputs for errors.

## 4. Run SQL

Connect to the database in a SQL client, or open a terminal:

```powershell
docker compose exec db psql -U DA_team -d supermarkets
```

Example query—price by retailer and Nutri-Score, with grams and millilitres kept separate:

```sql
SELECT p.retailer_id, p.price_per_100_unit, n.nutriscore_grade,
       COUNT(*) AS products,
       ROUND(AVG(p.price_per_100_chf), 2) AS mean_price
FROM products p
JOIN nutrition n USING (product_id)
GROUP BY p.retailer_id, p.price_per_100_unit, n.nutriscore_grade
ORDER BY p.retailer_id, p.price_per_100_unit, n.nutriscore_grade;
```

Use `category_common` for comparisons between retailers. Stop PostgreSQL when finished with `docker compose stop db`. The prepared files are in `data/processed/`; see [README.md](../README.md) for field meanings and limitations.
