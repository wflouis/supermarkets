# Price and nutritional quality in sampled Swiss supermarket products

## Research question

> **Among the packaged products in our integrated sample, how is regular price per 100 g or 100 ml associated with nutritional quality, and does that association vary across the observed retailers?**

Nutritional quality is operationalised with Nutri-Score (A = better, E = worse). Price per 100 g and per 100 ml are separate outcomes. Origin is a secondary, exploratory question restricted to comparable retailer-reported manufacture-origin data. This wording avoids implying that the sample represents all Swiss groceries or that an association is causal.

The analysis addresses:

1. **Adjusted association (primary).** Pooled, unit-specific models compare Nutri-Score grades while adjusting for common category and retailer; the grade-by-retailer trend interaction assesses whether the ordered association differs in this sample.
2. **Origin (exploratory).** A Volgshop-only model compares known domestic and imported manufacture-origin groups. OFF ingredient origin is not treated as the same measure.
3. **Descriptive structure.** Nutrient-profile clusters are explored separately for gram- and millilitre-based products; price is compared only after clustering.

**Hypotheses**

| # | Hypothesis |
|---|---|
| H1 | Nutri-Score grade is associated with price per 100 g/ml after adjusting for common category and retailer; the grade effect is tested jointly, without assuming a linear A-to-E price step |
| H2 | The ordered A-to-E association between Nutri-Score and price differs across observed retailer/source groups |
| H3 (exploratory) | Within Volgshop and among products with known manufacture origin, imported products have a different adjusted price from domestic products |

---

## Data sources

| Source | What it gives | How | Snapshot |
|---|---|---|---|
| **Aldi Suisse** (aldi-suisse.ch) | price, package size, brand, category, ingredients | scraping of the shop's public JSON API | 2026-11-03 |
| **Volgshop** (volgshop.ch) | price, package size, nutrition table, production country, ingredients | scraping of the shop's public JSON API (WooCommerce) | 2026-11-03 |
| **Open Food Facts** (ODbL) | nutrients per 100 g, Nutri-Score, NOVA, categories, EAN | full CSV export (the API is capped at 100 results per page and rate-limited) | 2026-11-02/03 |
| **Open Prices** (ODbL) | crowdsourced shelf and receipt prices for Migros, Coop, Lidl, Denner, by EAN | public API | 2026-11-10 |

Scraping is rate-limited to one request per second, identifies itself with a descriptive
`User-Agent` and only uses paths that `robots.txt` allows. Migros, Coop and Lidl block
automated access, and that protection was not circumvented; their prices come from Open
Prices instead. Every raw snapshot is versioned in `data/raw/` with its SHA-256 in the
metadata files, so the analysis is reproducible without downloading again (OFF changes
daily).

---

## Data integration

```
Aldi, Volgshop (no EAN)          Open Prices (EAN)
        │                               │
        │ brand + fuzzy name            │ exact EAN
        │ (rapidfuzz, score ≥ 90,       │
        │  or ≥ 75 with same size)      │
        ▼                               ▼
              Open Food Facts (CH; DE/AT for Aldi brands)
                          │
                          ▼
   products_matched: price per 100 g/ml + nutrition + Nutri-Score + common category
```

| Step | Aldi | Volgshop | Migros | Coop | Lidl | Denner |
|---|---:|---:|---:|---:|---:|---:|
| Clean products with price per 100 g/ml | 1 577 | 445 | 242 | 131 | 33 | 15 |
| Matched to OFF | 273 | 122 | 242 | 131 | 33 | 15 |
| With nutrition (shop or OFF) | 273 | 395 | 242 | 131 | 33 | 15 |
| With Nutri-Score (OFF or computed) | 265 | 387 | 238 | 127 | 33 | 14 |
| **Analysable** (+ common category) | **257** | **386** | **233** | **123** | **33** | **13** |

In total, **1,045 product–retailer rows** have a price per 100 g/ml, a Nutri-Score and a common
category. Rows may represent the same EAN at more than one retailer and are not 1,045 unique products.

The main steps beyond the join:
- **Nutri-Score.** It is computed with the 2023 algorithm where OFF has none (358
  products, mostly Volgshop with its own nutrition table). Validated against OFF's grades:
  97.7 % agreement.
- **Common category.** Most graded products receive one of the 9 PNNS groups: OFF's group
  where it exists, otherwise a rule-based assignment from shop category and product name.
- **Matching validation.** Of 108 accepted Volgshop matches with complete retailer nutrition,
  97 (90 %) met the documented nutrient-agreement rule. An AI-assisted review judged 100
  sampled accepted matches correct; team review is still pending, so this is not independent
  human validation.

Known sources of loss:
- Aldi's Swiss-exclusive own brands (Saveurs Suisses, Panetteria) are absent from OFF.
- Fresh and loose goods have no package size or EAN.
- Open Prices is a volunteer sample, not a random one.

Every filter and its row count is documented in `docs/` (see below).

---

## Data pipeline

| Stage | Where | What happens | Status |
|---|---|---|---|
| Collection | `src/collection/` | Download OFF, scrape Aldi and Volgshop, download Open Prices | done |
| Data preparation | `src/processing/` and source-specific cleaning in `src/collection/` | Clean retailer catalogues, match products across sources, add derived fields, build `products_matched` | done |
| Database | `sql/`, `src/database/` | Load into PostgreSQL | configured; verify with `notebooks/db/import_to_db.ipynb` |
| Exploration | `notebooks/analysis/01_eda.ipynb` | Distributions, missingness, correlations, category breakdowns, origin | implemented; rerun after database import |
| Modelling | `notebooks/analysis/02_modeling.ipynb` | Regression, k-means, hypothesis tests, evaluation | implemented; rerun and review diagnostics before reporting results |
| Secondary analysis | `notebooks/analysis/03_price_per_100kcal.ipynb` | Price per 100 kcal and nutritional-quality correlations | implemented; exploratory and requires a fresh run |

Collection means obtaining records from each source. Processing covers the preparation after collection: it cleans the retailer catalogues, matches and joins the source tables, then adds derived fields. Some source-specific cleaning remains alongside its download code in `collection/`. The analysis notebooks query the PostgreSQL tables; rerun them after verifying that the current database import is complete.

For setup instructions and database import steps, see [SETUP.md](SETUP.md).
The planned analysis stages, model specifications, robustness checks and rubric mapping
are in [`docs/analysis_plan.md`](docs/analysis_plan.md).

### Methods

- **Regression**: separate pooled models for price per 100 g and per 100 ml, with
  Nutri-Score grade, retailer, common category and available controls. A separate
  linear-grade interaction tests observed retailer differences. These are associations;
  price source and retailer are partly confounded, so coefficients are not clean causal
  retailer effects. Held-out prediction metrics and residual diagnostics are secondary.
- **k-means clustering**: product–retailer rows grouped by standardised nutrient profile,
  with gram- and millilitre-basis profiles clustered separately; *k* is assessed using
  inertia, silhouette and cluster-size diagnostics.
- **Statistical tests**: chi-squared on the Nutri-Score distribution across
  retailers, ANOVA on price across categories, and Pearson/Spearman correlations
  between individual nutrients and price. All reported with p-values and effect
  sizes.

---

## Database

Data is stored in **PostgreSQL** and queried from Python via SQLAlchemy. Joins and
aggregations run in SQL rather than in pandas wherever the operation belongs in the
database.

```
products ──┬── nutrition      (1:1 on product_id)
           ├── retailers      (n:1 on retailer_id)
           └── off_products   (n:1 on off_code/EAN)

`category_common` is a checked text column on `products`; there is no separate categories table.
```

The load source is `data/processed/products_matched.parquet` (one row per product and
chain). Its columns, keys and a proposed schema are described in
[`docs/For_Vojta.md`](docs/For_Vojta.md) (in Czech). Connection settings live in `.env`
(not committed). See `.env.example` for the expected variables.

---

## Documentation of decisions

| Document | Covers |
|---|---|
| [`docs/off_cleaning_decisions.md`](docs/off_cleaning_decisions.md) | Open Food Facts extraction and cleaning (107 342 → 73 738 products) |
| [`docs/retail_cleaning_decisions.md`](docs/retail_cleaning_decisions.md) | Aldi and Volgshop cleaning |
| [`docs/openprices_decisions.md`](docs/openprices_decisions.md) | Open Prices cleaning (Migros, Coop, Lidl, Denner) |
| [`docs/matching_decisions.md`](docs/matching_decisions.md) | Matching to OFF and the combined table |
| [`docs/nutriscore_decisions.md`](docs/nutriscore_decisions.md) | Computed Nutri-Score and its validation |
| [`docs/category_decisions.md`](docs/category_decisions.md) | Common category across shops and its validation |
| [`docs/For_Vojta.md`](docs/For_Vojta.md) | Data guide for building the database (Czech) |
| [`docs/ai_usage.md`](docs/ai_usage.md) | Log of AI tool usage |

The rule identifiers in these documents (F1, C1, M1…) appear as comments in the code.

---

## Repository structure

```
.
├── notebooks/            # EDA and modelling, in execution order
├── src/
│   ├── collection/       # scraping.py, openfoodfacts.py, openprices.py
│   ├── processing/       # retail_cleaning.py, matching.py, nutriscore.py, categories.py
│   └── database/         # db.py, PostgreSQL connection helpers
├── data/
│   ├── raw/              # snapshots: versioned parquet extracts; large dumps and API logs gitignored
│   └── processed/        # cleaned tables, products_matched, cleaning logs, metadata
├── docs/                 # decision logs, data guide, AI usage log
├── sql/                  # schema and query definitions
├── requirements.txt
└── .env.example
```

## Getting started

```bash
git clone https://github.com/wflouis/supermarkets.git
cd supermarkets

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env             # then fill in your database credentials
```

The processed data files are in the repository, but the analysis notebooks query PostgreSQL.
Start the database and import/verify the processed Parquet tables by following [SETUP.md](SETUP.md)
before running the notebooks. To rebuild the processed data from scratch (the OFF download is ~1.5 GB):

```bash
python -m src.collection.openfoodfacts all             # OFF: download, Swiss extract, cleaning
python -m src.collection.scraping all                  # Aldi and Volgshop
python -m src.processing.retail_cleaning              # shop catalogue cleaning
python -m src.collection.openfoodfacts aldi-ext        # German/Austrian OFF entries for Aldi brands
python -m src.collection.scraping aldi-details         # Aldi ingredient lists
python -m src.collection.openprices all                # Migros/Coop/Lidl/Denner prices
python -m src.collection.openfoodfacts openprices-ext  # OFF entries for Open Prices EANs
python -m src.processing.matching                      # matching + products_matched
```

---

## Use of AI

AI assistance was used throughout and is documented in [`docs/ai_usage.md`](docs/ai_usage.md),
which records what each tool was asked for, whether the output was usable, and what
had to be corrected by hand. The log is written as we go rather than reconstructed
at the end, so that the failures are recorded as faithfully as the successes.

AI assistance supported data preparation, matching, decision-log drafting, and analysis
code. It also produced errors and overconfident match/validation claims that were corrected
through profiling, rule changes and documented checks. Matching and category decisions still
need team review; the AI usage log records both useful output and corrections.

---

## Team

| Name | Focus |
|---|---|
| Add confirmed team member | Data collection (scraping, API) |
| Add confirmed team member | Database and integration |
| Add confirmed team member | EDA, modelling, statistical testing |

Every member should be able to explain the full pipeline, not only their own part. Add names
and verified speaking/data responsibilities before submission; they are not supplied in this
repository.

---

## Limitations

- **Prices come from different dates.** Aldi and Volgshop are a single snapshot
  (2026-11-03). Open Prices prices are from 2024–2026 (`price_date` allows controlling for
  this). No seasonal variation is captured.
- **Regular shelf prices only.** Promotions and loyalty discounts are excluded.
- **The sample is not the full range.** Open Prices reflects what its 123 contributors buy,
  mostly in French-speaking Switzerland. Aldi's coverage is biased towards brands shared
  with Aldi Süd, because its Swiss-exclusive brands are not in OFF.
- **A third of the Nutri-Scores are computed by us** (358 of 1 064), with an estimated
  fruit/vegetable/legume share. `nutriscore_source` allows a sensitivity check with OFF
  grades only.
- **Origin is thin and means two things.** Volgshop gives the country of manufacture (426
  products); OFF gives the origin of the ingredients (179 products). H3 is mainly testable
  within Volgshop.
- **Small groups and source confounding.** Lidl (33) and Denner (15) are too small for
  stable retailer-specific trend comparisons. Web-catalogue prices are observed only for
  Aldi/Volgshop while Open Prices supplies the other chains, so retailer and price source
  cannot be cleanly separated in the pooled analysis.
- **Nutritional quality is a simplification.** It is operationalised through the
  Nutri-Score and raw nutrient values, which simplifies a contested concept.
