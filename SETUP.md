# Set up data for analysis

Follow these steps from the project folder. You need Python and Docker Desktop. Choose the commands for your terminal.

## 1. Install Python packages

Create a virtual environment (same command in either terminal):

```sh
python -m venv .venv
```

Activate it, then install the packages.

**PowerShell:**

```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt ipykernel
```

**Git Bash:**

```bash
source .venv/Scripts/activate
python -m pip install -r requirements.txt ipykernel
```

## 2. Start the database

Copy the example environment file.

**PowerShell:**

```powershell
Copy-Item .env.example .env
```

**Git Bash:**

```bash
cp .env.example .env
```

In `.env`, set `DB_USER=DA_team` and `DB_PASSWORD=DataAnalytics`. Then start PostgreSQL (same command in either terminal):

```sh
docker compose up -d db
```

## 3. Load the data

Open [notebooks/db/import_to_db.ipynb](notebooks/db/import_to_db.ipynb) in VS Code, choose the `.venv` Python kernel, and run its cells in order. The notebook finds the project and data folders automatically.

Then run [notebooks/db/db_connection_check.ipynb](notebooks/db/db_connection_check.ipynb) to confirm the connection and display a few product rows.

**Warning:** the import notebook drops and recreates its tables, deleting any existing data in those tables. Verify that the configured database/volume is the intended target before running it. The notebook includes row-count checks, but this workspace's current PostgreSQL server was unreachable, so a fresh end-to-end import has not been verified here.

## 4. Run SQL

Connect to the database in a SQL client, or run this in either terminal:

```sh
docker compose exec db psql -U DA_team -d supermarkets
```

Example query—price by retailer and Nutri-Score, keeping grams and millilitres separate:

```sql
SELECT p.retailer_id, p.price_per_100_unit, n.nutriscore_grade,
       COUNT(*) AS products,
       ROUND(AVG(p.price_per_100_chf), 2) AS mean_price
FROM products p
JOIN nutrition n USING (product_id)
GROUP BY p.retailer_id, p.price_per_100_unit, n.nutriscore_grade
ORDER BY p.retailer_id, p.price_per_100_unit, n.nutriscore_grade;
```

Use `category_common` to compare products across retailers. Stop PostgreSQL when finished with `docker compose stop db`. See [README.md](README.md) for field meanings and limitations.
