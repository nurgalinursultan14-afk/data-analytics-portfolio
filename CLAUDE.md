# CLAUDE.md: data-analytics-portfolio

## Hub
This is one of Nurs's projects. Before starting, read nurgalinursultan14-afk/desktop-tutorial: PROJECTS.md and ROLES.md. After each task, post your 5-line report as a comment on the issue 'Reports: Portfolio' in that repo. You build in this repo only; the coordinator chat assigns tasks.

## 1. Project Goal

A public portfolio of end-to-end data analytics projects on real open data, owned by Nursultan (Nurs) Nurgali, a sophomore B.S. Data Analytics student looking for Summer or Winter 2027 internships in data, BI, business or sports analytics. Each project answers one business question, regenerates every number and chart from scripts, and ends in a finding a recruiter can quote. The aim is evidence that gets applications past the automated screen to a human: real SQL, Tableau, dbt, statistics and, next, a sports project.

## 2. Tech Stack & Architecture

- **Language:** Python 3.12 (the version CI uses), with no package manager beyond pip. Dependencies are in `requirements.txt`: pandas, numpy, matplotlib, scipy, statsmodels, scikit-learn, geopandas, libpysal, esda, spreg, mapclassify, requests, beautifulsoup4, lxml, pytest and dbt-duckdb.
- **Databases:** SQLite, built locally by each project's `build_db.py`. DuckDB powers the dbt project (08), which can also run on BigQuery through a second profile target.
- **BI:** Tableau Public (project 07, built from a guide but not yet published). A static HTML/JS dashboard and portfolio site live in `docs/` and are served by GitHub Pages from `main` `/docs` (live since 2026-11-24).
- **Tests and CI:** pytest (project 04 only). `.github/workflows/ci.yml` runs on every push to `main` and every PR: the project 04 tests, `dbt build` with 46 data tests, and the project 09 backtest.
- **Layout:** one numbered folder per project, each self-contained:
  - `README.md` (question, findings, methods, "Run it", limitations)
  - `build_db.py` (downloads raw data and builds the DB), then `run_analysis.py` (runs `sql/NN_*.sql`) for the SQL projects, or `analysis.py` for the Python projects
  - `data/` (raw inputs) and `output/` (CSVs, PNG charts, `results.json`)

| # | Folder | Entry points | On `main`? |
|---|---|---|---|
| 01 | `01-internship-market-sql/` | `extract_history.py`, `build_db.py`, `run_analysis.py` | yes |
| 02 | `02-nyc-heat-vulnerability-gis/` | `analysis.py` | yes |
| 03 | `03-web-analytics-kpi/` | `analysis.py` (writes `output/dashboard.html`) | yes |
| 04 | `04-internship-scraper-ranker/` | `scraper.py`, `ranker.py`, `tests/` | yes |
| 05 | `05-citibike-sql/` | `build_db.py` (~1 GB download), `run_analysis.py` | yes |
| 06 | `06-olist-ecommerce-sql/` | `build_db.py` (~64 MB download), `run_analysis.py` | yes |
| 07 | `07-olist-tableau-dashboard/` | `export_extracts.py`, `prototype.py`, `build_web_dashboard.py` | yes |
| 08 | `08-olist-dbt/` | `dbt build --profiles-dir .` | yes |
| 09 | `09-olist-demand-forecast/` | `forecast.py` | yes |
| 10 | `10-football-scouting-sql/` | `build_db.py` (~1.1 GB StatsBomb JSON, cached in `data/`), `run_analysis.py`, `export_extracts.py`, `prototype.py`, `build_excel.py` | yes |
| — | `docs/` | `index.html`, `olist-dashboard.html`, `agent-city.html` + `agent-city.json` (3D project city, Three.js 0.160.0 from jsDelivr; falls back to a list without WebGL) (GitHub Pages) | yes |

Large generated files are git-ignored: `*.db`, `*.duckdb`, the downloaded Citi Bike zip, Olist CSVs and StatsBomb JSON (`10-football-scouting-sql/data/`), and dbt's `target/` and `logs/`.

## 3. Current Status

**Working (on `main`, PR #3 merged as 994f94d on 2026-11-21)**
- Projects 01–09 are on `main`, each with a README, reproducible scripts and committed outputs.
- Projects 05 (Citi Bike, 4.98M trips) and 06 (Olist, 99k orders) are the SQL showpieces cited on resume v14.
- Project 07 has Tableau-ready extracts, a Python prototype and a web dashboard (`docs/olist-dashboard.html`).
- Project 08 rebuilds project 06 in dbt with 46 data tests. Project 09 backtests 5 forecasting methods.
- CI passed on `main` after the merge (run #4): project 04 tests, `dbt build` and the project 09 backtest.
- The front-page `README.md` has the bio, headline results, CI badge and links to the site and live dashboard.
- The 3D project city page (`docs/agent-city.html` + `agent-city.json`) is on `main` (PR #8).
- GitHub Pages is on (Settings → Pages: `main` + `/docs`). The first deploy succeeded on 2026-11-24 at 23:12 UTC, so the site, `olist-dashboard.html` and `agent-city.html` are live at https://nurgalinursultan14-afk.github.io/data-analytics-portfolio/. Nurs checks them on a phone and a laptop; Claude's sessions can't open `github.io`.
- Contact links: LinkedIn and email are in `README.md` and on the `docs/index.html` buttons.
- Every relative link in `README.md` and `docs/` points to a file on `main`.

**Incomplete**
- Project 07: the Tableau Public version is not published. A TODO in its README asks for the link and a screenshot.
- Resume link (task 1): still missing. The Resume button in `docs/index.html` and the Resume link in `README.md` are commented out until Nurs supplies a public resume link (a current resume without the phone number).
- Project 10 (football scouting, StatsBomb Premier League 2015/16, 46 wide forwards ranked) is on `main` (PR #6). Its Tableau extracts (`tableau/players.csv`, `tableau/shots.csv`), a Python prototype and a build guide are ready; the Tableau Public version is not published (task 3). StatsBomb's terms ask published work to credit StatsBomb and use their logo; the README credits StatsBomb in text, and the logo is not added yet.
- Excel: `10-football-scouting-sql/excel/scouting_shortlist.xlsx` (Excel Table, a real PivotTable, XLOOKUP player card), built by `build_excel.py` (needs LibreOffice). XLOOKUP was not evaluated here (LibreOffice 24.2 lacks it); Nurs should open it once in Excel 365 and check the Payet card in `excel/README.md`.
- Resume v14 lists only 3 projects. Tableau, dbt and forecasting are now on `main` but not on the resume.

**Housekeeping**
- `sql-citibike-project` and `sql-olist-project` are leftover remote branches whose work is already on `main` (PRs #1 and #2). `claude/project-thread-93rkn8` is now merged too (PR #3).
- No `.env` or secrets exist. A future BigQuery target would need a service-account key, which must stay out of git.

## 4. Ordered Next Tasks

1. **Add the resume link.** Nurs supplies a public link to the current resume (or the PDF itself, with the phone number removed, to commit as `docs/resume.pdf`); never invent one. Then un-comment the Resume button in `docs/index.html` and add the Resume link on the Contact line of `README.md`.
2. **Publish project 07 to Tableau Public.** Nurs builds and publishes it by following `07-olist-tableau-dashboard/README.md`, steps 1–6. Then add the Tableau Public link and a screenshot to the project 07 README and the front page.
3. **Publish the project 10 dashboard.** The extracts and guide are ready (`10-football-scouting-sql/README.md`, "Build it in Tableau Public"). Nurs builds and publishes it, then the link and a screenshot go into the project 10 README and the front page.
4. **Check the Excel file in Excel 365.** Open `10-football-scouting-sql/excel/scouting_shortlist.xlsx`, confirm the Lookup card matches the values in `excel/README.md` and the PivotTable refreshes, then add Excel to the resume with this file as proof.
5. **Housekeeping.** With Nurs's approval, delete the merged remote branches `sql-citibike-project`, `sql-olist-project` and `claude/project-thread-93rkn8`, and extend CI to cover any new tests.

## 5. Operational Rules & Guardrails

- **One task at a time.** Execute only ONE numbered task from section 4, then stop, report what changed and how it was verified, and wait for Nurs's confirmation before starting the next.
- **Stay in this repo.** Never read or modify files outside this repository's root folder.
- **No secrets.** Never commit `.env` files, API keys, BigQuery service-account JSON, `profiles.yml` entries containing credentials, or personal contact details that Nurs hasn't approved for the public README.
- **Branches.** Never push directly to `main` or `master`. Work on a feature branch and open a PR only when Nurs asks. Nurs approves every merge and every branch deletion.
- **Keep data out of git.** Don't commit raw downloads or built databases (`*.db`, `*.duckdb`, zips, large CSVs). Update `.gitignore` when a new project adds any.
- **Reproducible numbers only.** Every figure in a README must come from a committed script's output. Don't hand-type or round numbers that the scripts don't produce.
- **Verify before claiming.** Before any commit, run `python -m py_compile` on the changed `.py` files, `python -m pytest -q 04-internship-scraper-ranker/tests` if project 04 changed, and `dbt build --profiles-dir .` in `08-olist-dbt/` if project 08 changed.
- **Things Claude can't do.** Claude never signs in to, publishes on or submits to external accounts (Tableau Public, LinkedIn, job portals). It prepares the work, and Nurs publishes it.
- **Keep this file current.** After finishing any task, update section 3 (Current Status) and section 4 (Ordered Next Tasks) in this file, in the same commit as the work.
