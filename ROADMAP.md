# Project roadmap

Finish and validate each phase, then stop for review. Reopen earlier decisions if later evidence invalidates them. Current gate: **Phase 1 approval**.

## 1. Define the problem — `01_problem_definition/`

- [x] Inspect the starting directory and initialize the phase structure.
- [x] Define the business context, stakeholders, decisions, and measurable objectives.
- [x] Refine BQ01–BQ09 and document the inputs, methods, intended outputs, and limits for each.
- [x] Define provisional KPI grains, formulas, eligibility rules, and denominators.
- [x] Document assumptions, exclusions, and fallback rules.
- [x] Check document links, question/KPI IDs, phase folders, and Git ignore rules.
- [ ] Review and approve the [Phase 1 scope and measurement choices](01_problem_definition/project_scope.md#phase-1-review-gate).

## 2. Data collection — `02_data_collection/`

- [ ] Receive the user-supplied release in `raw/`; document provenance and permitted use.
- [ ] Inventory and profile files, keys, grains, relationships, and coverage. Produce the dataset description, data dictionary, validation report, and ERD where supported.
- [ ] Document secondary research in `market_research/`; prepare a local-market questionnaire or interview guide if useful.
- [ ] Review the evidence, supported questions, and revised KPI definitions before cleaning.

## 3. Data cleaning — `03_data_cleaning/`

- [ ] Assess and quantify quality issues; document treatments and exclusions in `reports/`.
- [ ] Build reproducible preparation in `notebooks/` and `scripts/`; keep validated datasets in `processed/` locally.
- [ ] Define the PostgreSQL schema and load scripts; reconcile rows, sales, keys, and join grain.
- [ ] Review the validation report and approve the analytical input.

## 4. Analyze the data — `04_data_analysis/`

- [ ] Build exploratory, retention, RFM, promotion, and justified statistical notebooks in `notebooks/`.
- [ ] Organize SQL by business question in `sql/` and reconcile key outputs independently against Python.
- [ ] Build the workbook in `excel/` or provide prepared tables and exact manual instructions for unsupported native features.
- [ ] Review analytical findings in `results/`, including uncertainty, coverage, and unanswered questions.

## 5. Visualize the data — `05_data_visualization/`

- [ ] Produce validated charts in `charts/` and prepare dashboard-ready tables in `dashboard/`.
- [ ] Deliver the Looker Studio dashboard or setup guide, documentation, and screenshots once rendered.
- [ ] Review readability, filters, denominators, and consistency with analytical outputs.

## 6. Interpret and make decisions — `06_business_recommendations/`

- [ ] Write the final report, English and Bahasa Indonesia executive summaries, prioritized recommendations, and experiment proposal in `reports/`.
- [ ] Prepare an 8–10 slide stakeholder presentation in `presentation/`.
- [ ] Verify that recommendations trace to validated findings, market research is clearly distinguished, and the experiment is labeled as proposed.
