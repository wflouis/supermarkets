# Analysis plan

## Purpose and research question

This plan turns the project question in the README into a reproducible analysis and
maps the work to the Data Analytics project requirements.

**Research question:** Among the packaged products in the integrated sample, how is
regular price per 100 g or 100 ml associated with Nutri-Score after accounting for common
category and observed retailer, and does the ordered association differ across observed
retailer/source groups? Origin is a secondary, exploratory question restricted to
comparable retailer-reported manufacture-origin data.

**Primary outcome:** price in CHF per 100 g or per 100 ml. These are different
measurement bases and will be analysed separately, never pooled as though they were
directly comparable.

**Hypotheses**

- **H1 — adjusted grade association:** after controlling for common category and retailer,
  price differs across Nutri-Score grades. The primary categorical test is non-directional;
  A is the better grade and E the worse grade. A price premium for healthier products would
  imply higher adjusted prices at A than E, not the reverse.
- **H2 — observed retailer heterogeneity:** the ordered A-to-E price trend differs among
  the sampled retailer/source groups. Interpret this as sample heterogeneity only because
  retailer and price source/date are partly confounded.
- **H3 — origin (exploratory):** within Volgshop products with known manufacture origin,
  imported and domestic products differ in adjusted price. Do not combine this with OFF
  ingredient-origin labels or generalise beyond the tested sample.

H1 and H2 are the primary analyses. H3 is explicitly exploratory because origin coverage
is limited and the origin fields do not have identical meanings.

## Analysis population and data rules

1. Begin with the integrated `products_matched` table and reproduce a row-count funnel:
   all retailer rows → valid price and size → nutrition available → Nutri-Score available
   → common category available → final model samples. Report exclusions and counts by
   retailer and source at every step; verify counts from the current files rather than
   copying README counts into notebook output.
2. Keep the product-retailer row as the observation and report counts as rows, not unique
  products. Where the same EAN is listed by more
   than one retailer, retain the rows for retailer comparisons but group by EAN for
   validation splits or uncertainty estimates to reduce leakage/dependence.
3. Keep grams and millilitres separate. Show sample sizes for each analysis and do not
   convert between mass and volume without product-specific density data.
4. Record the price source and date. Aldi and Volgshop are snapshots; Open Prices has
   multi-year dates. Include price date/year controls for Open Prices analyses and run a
   2025–2026 sensitivity check. Do not interpret snapshot differences as time trends.
5. Use computed Nutri-Scores in the main analysis only with a sensitivity analysis
   restricted to OFF-provided grades. Report `nutriscore_source` and category provenance.
   Preserve the existing matching, cleaning, category and Nutri-Score decision logs.
6. Exclude rows only for a stated analytical reason. Show missingness and exclusions by
   retailer; do not silently impute missing origin, nutrition or categories.

## Work plan

### 1. Data audit and reproducibility

- Verify source and processed-file names, schemas, row counts, data types, duplicates,
  missing values, impossible values and join keys. Resolve the README's Parquet reference
  against the currently checked-in processed CSV before finalising the import workflow.
- Re-run or record the existing provenance for the group's own data collection: Aldi and
  Volgshop public shop APIs/scraping, Open Prices API, and Open Food Facts enrichment.
  Keep request/rate-limit and licence notes. Open Food Facts is an enrichment source, not
  a substitute for the group's own collection.
- Audit integration: exact EAN joins for Open Prices; brand/name matching for Aldi and
  Volgshop; unmatched, duplicate, ambiguous and accepted records; and records gained/lost
  at each join. Include match quality evidence and manually review a sample of matches
  with the team (the existing AI-reviewed sample is not a substitute for team review).
- Make the analysis deterministic where possible: set and record random seeds, package
  versions, source snapshots and the date the notebooks were run.

### 2. Database and SQL-from-Python requirement

- Retain the relational design in `sql/schema.sql`: retailer/product facts, nutrition,
  retailers and OFF enrichment linked by documented keys. Check referential integrity,
  uniqueness and row counts after loading.
- **Database choice:** use the project's PostgreSQL database as the sole analysis database,
  with SQL joins, aggregations and filters executed from Python via SQLAlchemy. Do not use
  SQLite. PostgreSQL satisfies the additional PostgreSQL criterion and is the existing
  repository setup. The rubric's minimum-requirement text separately says SQLite; this
  conflicts with the user's explicit no-SQLite instruction and cannot be literally met at
  the same time. Confirm with the lecturer that PostgreSQL is accepted in place of SQLite;
  otherwise this remains a documented compliance risk.
- Execute SQL from Python using the existing database helpers: product counts by
  retailer/category, mean/median prices by retailer/grade, missing nutrition/origin counts,
  and row counts before/after joins. Use SQL as the source for analysis datasets and for
  database-side summaries; use Python only for visualisation and statistical/modeling
  methods not natively provided by PostgreSQL.

### 3. Exploratory data analysis — `notebooks/analysis/01_eda.ipynb`

1. **Dataset overview:** row-count funnel; retailer/source/date coverage; match, nutrition,
   Nutri-Score and category-source coverage; missingness matrix/table.
2. **Univariate distributions:** price per 100 g and per 100 ml (raw and, if strongly
   right-skewed, log scale); size; nutrient values; Nutri-Score grades/scores; retailer and
   common-category counts. Use robust summaries (median, IQR) alongside mean and standard
   deviation.
3. **Comparisons:** price by retailer, Nutri-Score and common category, stratified by
   measurement unit. Show sample size and uncertainty; avoid ranking under-sampled Lidl
   and Denner groups as if they were representative.
4. **Associations:** Spearman and Pearson correlations between price and nutrient
   measures, with p-values and effect sizes. Treat these as descriptive, not causal.
5. **Origin:** coverage and domestic/imported counts by source and retailer before testing
   H3. State which origin definition is used in each table.
6. **Figures:** legible units, sample sizes, confidence intervals where appropriate,
   informative titles/captions, accessible colours and source notes. Avoid 3-D charts and
   unexplained abbreviations.

**Secondary energy-normalised analysis:** `notebooks/analysis/03_price_per_100kcal.ipynb`
converts each product's observed price and energy density to CHF per 100 kcal, then
correlates that outcome with the numeric Nutri-Score and individual nutrient values.
Report pooled and separate g/ml results, sample sizes, Pearson and Spearman coefficients,
and p-values. Treat this as exploratory: the Nutri-Score includes energy, which is also the
denominator of the price-per-kcal outcome, so mathematical coupling is possible; the
ratios are skewed for very low-energy products; simple correlations do not control for
retailer or category.

### 4. Statistical tests and modelling — `notebooks/analysis/02_modeling.ipynb`

#### Primary regression for H1 and H2

- Fit separate models for price per 100 g and per 100 ml. Start with a baseline using
  common category and retailer; compare with a model adding Nutri-Score and relevant
  controls. Use log price if EDA supports it, and explain coefficients as percentage
  differences where applicable.
- Treat Nutri-Score grade as an ordered factor (A–E) in the main specification, with a
  prespecified trend/score specification as a robustness check. This avoids assuming that
  every grade step has the same price effect without checking it.
- Include retailer and common-category controls. Add `is_organic` and, for Open Prices,
  price year/date where coverage permits. Do not add a control with too little or
  incomparable coverage without explaining the reduced sample.
- Test H2 with a Nutri-Score-by-retailer interaction in the pooled model. Report estimated
  contrasts and confidence intervals. Restrict interpretable retailer/category
  comparisons to adequately sized groups (principally Aldi, Volgshop, Migros and Coop);
  show Lidl and Denner descriptively and flag low power.
- For H3, use a separate Volgshop-focused model on rows with known, consistently defined
  country of manufacture, controlling for nutrition and common category. Report the
  analytical sample and uncertainty; do not generalise it to all Swiss retail products.
- Use a reproducible grouped train/test split (group by EAN where available) and compare
  against a simple baseline. Report R², adjusted R², RMSE and MAE on held-out data, plus
  residual/fitted and residual-distribution diagnostics. Keep preprocessing and feature
  selection inside training folds if cross-validation is used.
- Inspect influential points, heteroscedasticity and model assumptions. Use robust
  standard errors or an appropriate alternative when diagnostics warrant it. Explain
  association, not causation.

#### Required/additional hypothesis tests

- **Chi-squared:** test whether Nutri-Score grade distribution is associated with retailer;
  report the p-value and Cramér's V. Check expected cell counts first; if sparse, use a
  justified category aggregation or a suitable exact/Monte Carlo alternative and state
  the limitation.
- **ANOVA:** compare price across common categories separately by unit. Check assumptions;
  use Welch ANOVA if variance assumptions are not reasonable. Report p-value, an effect
  size and suitable post-hoc comparisons, with multiplicity handling.
- **Correlation:** report Pearson and Spearman coefficients, p-values and sample sizes for
  prespecified nutrient/price pairs. Address multiple testing or label secondary tests
  exploratory.

#### K-means clustering

- Cluster product–retailer rows by standardised nutrient profile only (energy, fat, saturated fat,
  carbohydrates, sugars, fibre, protein and salt where complete). Do not use price,
  retailer or Nutri-Score as clustering inputs; compare these after clustering.
- State the complete-case sample and scaling method. Select candidate *k* using both an
  elbow/inertia plot and silhouette score; set a random seed and assess cluster sizes and
  stability. Describe clusters using nutrient profiles, then compare their price
  distributions separately by unit with an appropriate test and effect size.
- Treat clusters as exploratory structure, not as validated nutritional categories.

### 5. Robustness and limitations

At minimum, compare: OFF-only versus all available Nutri-Scores; raw versus log price if
the latter is used; full Open Prices period versus 2025–2026; and results with and without
rows whose category was inferred from shop/name rules. Report how conclusions and sample
sizes change. Discuss non-random Open Prices contributions, snapshot timing, promotions
excluded, sparse retailer samples, Aldi matching/coverage bias, computed-score uncertainty,
category inference, and the difference between country of manufacture and ingredient
origin. These limits prevent causal or market-wide claims.

### 6. Interpretation and communication

For every hypothesis, state the estimate, uncertainty, p-value (when a test is used),
sample size and practical meaning. Do not equate statistical significance with a large or
important premium. Distinguish a supported association, an inconclusive result and a result
that contradicts the expected direction. Link each conclusion back to H1, H2 or H3.

For the 10-minute concept presentation (PDF due 10 January 2027), prepare a concise slide
sequence: title/team; context and problem; research question/hypotheses; collected sources
and integration funnel; methods and validation; expected results; limitations; planned
deliverables. Give each student a speaking role, use readable scientific figures/tables,
and upload the PDF to Moodle. The concept presentation should clearly mark results as
expected/planned; do not present future analyses as completed findings.

## Deliverables and rubric cross-check

| Requirement | Planned evidence |
|---|---|
| Group-collected data | Collection scripts, source/API description, dated snapshots and provenance |
| At least two sources and documented integration | Integration diagram, join keys, match validation and row-count funnel |
| PostgreSQL and SQL from Python | Reproducible PostgreSQL load plus Python-executed SQL joins/aggregations; see the SQLite wording conflict above |
| Rich EDA | `notebooks/analysis/01_eda.ipynb`, SQL descriptive tables, missingness and labelled figures |
| Regression/classification beyond prediction | `notebooks/analysis/02_modeling.ipynb`, H1/H2/H3 comparisons and retailer/category interpretation |
| Model evaluation and interpretation | Held-out metrics, diagnostics, uncertainty and plain-language conclusions |
| Required statistical methods and extra credit | Chi-squared, ANOVA, correlation with p-values/effect sizes; k-means; PostgreSQL |
| AI-use documentation | Continue `docs/ai_usage.md`; record prompts/tasks, useful output, errors, corrections, advantages and disadvantages, including presentation/code assistance |
| Material available on Moodle | Source code, notebooks, processed data or documented access, database/schema instructions, dependencies and final PDF |
| Public GitHub extra credit | Provide and verify the repository URL in the presentation; ensure the submitted material is reproducible and contains no credentials |

## Immediate checkpoints
## Project status and immediate checkpoints

The three analysis notebooks and the PostgreSQL import/verification workflow are present,
but their presence is not proof of a successful current run. During the latest review,
PostgreSQL was not accepting connections on localhost:5432, so the EDA could not load its
source data. Existing notebook narrative/output is therefore provisional, not verified
against the current database contents. The EDA chart's missing `price_df`/`grade_order`
definitions have been repaired; modelling clusters now separate gram- and millilitre-based
profiles and include a seed-stability check. These changes still require a fresh top-to-bottom
run.

1. Confirm with the lecturer whether PostgreSQL is accepted in place of the literal SQLite
  minimum. The notebooks follow the PostgreSQL-only instruction; this criterion remains a
  compliance risk unless the lecturer confirms the substitution.
2. Confirm team names/roles and review the match-review sample and rule-based category
   decisions as a team.
3. Start PostgreSQL and verify the target database/volume before loading. Run the destructive
  import only when it is safe to recreate the tables; require every import verification check
  to pass.
4. Reconcile current database row counts with the processed files and refresh all three
  analysis notebooks from a clean kernel; save outputs and record the run date.
5. Review the refreshed results, including the raw-price sensitivity, unit-separated cluster
  stability, influence flags, rank-deficiency warnings, and source/date limitations. Freeze
  the analysis sample and model specification before writing final conclusions.