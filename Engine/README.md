# ECHO SQL

> **Your data is wrong. ECHO finds out why.**

**Silent Bug Detection & Fix Validation System: detecting, explaining, and proving fixes for silent SQL bugs.**

You write a JOIN. The query runs. No errors, all green. But total sales just jumped from 1 million to 3 million. Where did the extra 2 million come from?

ECHO is a debugging tool for **silent SQL bugs**: duplicated rows, lost rows and inflated totals that SQL never complains about. It splits a query into steps, counts the rows after every step, finds the first step where things go wrong, explains why in plain words, and **proves** that its proposed fix works.

| | |
|---|---|
| **Track** | SQL · Data Quality · Python Engineering |
| **Team Code** | `ALX5_AIS5_S1` |
| **GitHub Code** | `NHA-5-023` |
| **Program** | DEPI Graduation Project |

<p align="center">
  <img src="documents/infographics-echo.jepg" alt="ECHO SQL project infographic" width="100%">
</p>

---

## Table of Contents

- [The Story](#the-story)
- [What Makes ECHO Different](#what-makes-echo-different)
- [How It Works](#how-it-works)
- [Dashboard](#dashboard)
- [Supported Bug Types](#supported-bug-types)
- [Fix Validation](#fix-validation)
- [Security](#security)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Data Layers](#data-layers)
- [Benchmark and Quality Gate](#benchmark-and-quality-gate)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Offline Explanations with Ollama](#offline-explanations-with-ollama)
- [Team](#team)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

---

## The Story

Meet Sara, a data engineer. She joins the `customers` table with the `orders` table. The query finishes without a single error, but the numbers look strange. So she opens the query and checks it step by step, by hand, for hours.

This happens to every data engineer, all the time. SQL does exactly what you wrote, even when what you wrote is slightly wrong.

**Why the name ECHO?** A mistake is like a shout in a canyon. It starts in one place (a bad JOIN) and its echo travels into every table and report after it. ECHO follows the echo back to the original shout.

### The example we use everywhere

| Step | Operation | Rows | Status |
|------|-----------|------|--------|
| 1 | `orders` (SELECT) | 10,000 | OK |
| 2 | JOIN `customers` (many-to-one) | 10,000 | OK |
| 3 | JOIN `customer_addresses` (key repeats) | **30,000** | **First suspicious step** |
| 4 | GROUP BY month, `SUM(amount)` | total = **3.0M** | Repeats the damage |

Each customer has 3 address rows, so every order is copied 3 times at step 3. The fix is to keep one address per customer before the JOIN, which brings the result back to 10,000 rows and a total of 1,000,000.

> The numbers above come from our example scenario. Measured benchmark numbers are in [Benchmark and Quality Gate](#benchmark-and-quality-gate).

---

## What Makes ECHO Different

Other approaches tell you *that* something is wrong. ECHO shows **where it started**, **why it happened**, and **proves the fix**.

- **It debugs the thinking, not only the data.** Not "something is wrong", but "step 3 turned 10,000 rows into 30,000 because the key repeats in table B".
- **It proves its own fixes.** Before and after checks on a fresh sandbox. No blind trust.
- **It has a scoreboard.** We break data on purpose with known bugs and measure how many ECHO catches.
- **It protects itself.** If a code change makes ECHO worse at catching old bugs, the CI/CD blocks the change.
- **It remembers.** Every solved bug can be saved and becomes a test forever.

### How ECHO compares

| Approach | Finds the bad step | Explains with evidence | Tests the fix | Remembers cases | Scored benchmark |
|----------|--------------------|------------------------|---------------|-----------------|------------------|
| Debugging by hand | Slow, manual | By hand | By hand | No | No |
| Rule tests (dbt tests, Great Expectations) | No, says a rule failed | No | No | No | No |
| sql-autopsy (open source) | Yes, row counts per CTE | Partly | Not found | Not found | Not found |
| sqlsure (open source) | Before the query runs | Partly | Not found | Not found | Not found |
| **ECHO** | Yes | Yes | Yes | Yes | Yes |

> The other rows are based on a short look at each tool's public description. "Not found" means we did not see it in the description, not that it is impossible.

---

## How It Works

ECHO runs every query through an 8-step pipeline:

```
1 SQL Input -> 2 Parsing -> 3 Execution -> 4 Detection -> 5 Explanation -> 6 Fix Generation -> 7 Validation -> 8 Results
```

| # | Stage | Tool | What happens |
|---|-------|------|--------------|
| 1 | **SQL Input** | Query, data, user request | The user pastes a query and picks (or loads) a sample database |
| 2 | **Parsing** | SQLGlot | The query is split into steps |
| 3 | **Execution** | DuckDB | Every step runs on the sample and its rows are counted |
| 4 | **Detection** | Python rules | Row counts and rules find the bug and classify it |
| 5 | **Explanation** | LLM (evidence only) | The facts are put into plain words |
| 6 | **Fix Generation** | SQL rewrite + sample data | A safe rewrite of the query is proposed |
| 7 | **Validation** | DuckDB | Before vs. after comparison on a fresh sandbox |
| 8 | **Results** | Dashboard | PASS or FAIL, with the evidence |

**Design rule:** detection uses simple, deterministic rules so results can be measured. **The LLM only explains. It never decides.**

Kafka and Spark are left out on purpose, because ECHO works on small samples. Airflow can be added later to re-run old cases on a schedule.

---

## Dashboard

The Streamlit dashboard is the face of ECHO: **Trace the bug. Prove the fix.**

### SQL workspace

Paste a query and click **Investigate, fix and prove**. The sidebar shows the API connection, the in-process engine switch, the local Ollama explainer settings, the SQL checker settings and the system modules (AST parser and security guard, DuckDB step trace runner, fan-out and anomaly detectors, FixGenerator and `verify()`).

<p align="center">
  <img src="documents/workspace.jpeg" alt="ECHO SQL workspace" width="100%">
</p>
<p align="center">
  <img src="documents/workspace2.jpeg" alt="ECHO SQL workspace" width="100%">
</p>

### Pipeline overview, fix and proof

Every value on this screen is produced by the engine, never by the language model. The pipeline strip shows the six checkpoints (Check, Parse, Run, Detect, Fix, Verify), and the **Fix and proof** section shows the fixed SQL and an original-vs-fixed comparison.

<p align="center">
  <img src="documents/workspace2.jpeg" alt="ECHO pipeline overview and fix proof" width="100%">
</p>

### Benchmark scoreboard

How well ECHO finds the bugs we already know about, measured on the benchmark. These numbers are measured, not estimated. The scoreboard reads from the Gold layer in PostgreSQL.

<p align="center">
  <img src="documents/scoreboard.jpeg" alt="ECHO benchmark scoreboard" width="100%">
</p>

---

## Supported Bug Types

| Bug type | What happens |
|----------|--------------|
| **JOIN fan-out** | A key repeats in the joined table, so rows are copied |
| **Inflated aggregates** | Sums grow after a JOIN without a valid reason |
| **Lost rows** | A JOIN (for example a LEFT JOIN pattern) drops rows |
| **NULL join keys** | NULL keys fail to match and silently disappear |
| **Key type mismatch** | The two sides of the key have different types |

The full list with definitions lives in `benchmark/bug_taxonomy.py`.

---

## Fix Validation

Every proposed fix is checked on a fresh sandbox before ECHO calls it a PASS:

- **Row count validation:** the row count matches what it should be
- **Aggregate total validation:** the total matches the expected total
- **Duplicate ID detection:** no duplicate key such as `order_id`

If the fix cannot be proven, ECHO gives a structured fix suggestion with the telemetry instead of a rewrite.

---

## Security

ECHO runs user-written SQL, so the engine is read-only by design:

- Strict AST protection (queries are parsed, not pattern-matched)
- Blocks `DROP`, `DELETE` and `UPDATE`
- Isolated in-memory DuckDB
- A fresh sandbox for every request

---

## Tech Stack

| Layer | Tool | Purpose |
|-------|------|---------|
| Parsing | [SQLGlot](https://github.com/tobymao/sqlglot) | Split a query into steps, AST security guard |
| Execution | [DuckDB](https://duckdb.org) | Run every step, count rows, verify fixes |
| Detection | Python | Rule-based bug detectors and classifier |
| Explanation | LLM (local [Ollama](https://ollama.com)) | Plain-words explanation of the evidence |
| Storage | [PostgreSQL](https://www.postgresql.org) | Cases, steps and results |
| Modeling | [dbt](https://www.getdbt.com) | Bronze, Silver, Gold layers |
| API | [FastAPI](https://fastapi.tiangolo.com) | Serve investigations, cases and the scoreboard |
| Dashboard | [Streamlit](https://streamlit.io) | SQL workspace, fix proof, scoreboard |
| CI/CD | [GitHub Actions](https://github.com/features/actions) | Tests and the quality gate |
| Packaging | Docker, Docker Compose | Build and deploy |

---

## Project Structure

The project has five layers: **Input**, **Core Engine**, **Fix Generation and Validation**, **Data and Storage**, and **Application and Quality**. Data flows from top to bottom, and the last layer protects everything above it.

```
ECHO/
├── Engine/                  # the core engine
│   ├── analyzer/            # row count analysis
│   ├── parser/              # SQLGlot: split a query into steps
│   ├── runner/              # DuckDB: run each step, record rows and sums
│   ├── detectors/           # rule-based bug detectors and classifier
│   ├── explainer/           # LLM explainer with deterministic fallback
│   ├── fixer/               # fix generator and verify()
│   ├── utils/
│   └── syntax_check.py      # SQL checker
├── api/                     # FastAPI app
├── dashboard/               # Streamlit app
│   ├── app.py
│   └── pages/               # Scoreboard page
├── benchmark/               # known bugs, generators, scoring
│   ├── bug_taxonomy.py
│   ├── cases.py
│   ├── data_generator.py
│   ├── query_generator.py
│   ├── generated_cases.json
│   ├── saved_cases.py       # cases saved with "Save to benchmark"
│   ├── load_benchmark.py    # load results into the Bronze layer
│   ├── run_benchmark.py
│   ├── name_invariance_test.py
│   ├── baseline.json        # the quality gate baseline
│   └── benchmark_results.json
├── echo_dbt/                # dbt project (Silver and Gold models)
│   ├── models/              # sources, silver/, gold/
│   ├── macros/ seeds/ snapshots/ analyses/ tests/
│   ├── dbt_project.yml
│   ├── packages.yml
│   └── profiles.yml
├── db/                      # PostgreSQL schema and migrations
├── data/                    # sample data
├── tests/                   # unit and integration tests
├── logs/
├── .github/workflows/       # CI and quality gate
├── .streamlit/              # dashboard configuration
├── docs/images/             # README images
├── loader.py                # saves every run into the Bronze layer
├── run_and_load.py          # run the engine, then store the result in Bronze
├── run_all.py
├── check_scoreboard.py      # quick check of the Gold scoreboard
├── echo_benchmark.duckdb
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── .env.example
└── README.md
```

---

## Data Layers

Every run of ECHO is saved. dbt turns the raw logs into clean tables, and then into the scoreboard that shows how well ECHO works.

| Layer | Content |
|-------|---------|
| **Bronze** | Raw execution logs (`runs`, `cases`, `steps`, plus benchmark runs and results) |
| **Silver** | Cleaned cases and steps, with dbt tests (not null, unique, valid values) |
| **Gold** | Benchmark metrics: detection rate, false alarms, right step, fix pass rate |

### Bronze schema

<p align="center">
  <img src="db/bronze.schema.png" alt="Bronze schema" width="100%">
</p>

---

## Benchmark and Quality Gate

We break data on purpose with known bugs and measure how many ECHO catches. The benchmark also includes clean cases, so we can measure false alarms.

### Latest full run

Measured on the benchmark, run on 2026-12-05 (80 cases: 62 with a known bug, 18 clean):

| Metric | Meaning | Result |
|--------|---------|--------|
| **Detection rate** | How many known bugs ECHO catches | **100%** (62 of 62 broken cases) |
| **Right step** | How often ECHO points to the correct step | **100%** of detected bugs |
| **False alarms** | How often ECHO flags a query that is fine | **0** on 18 clean cases (0%) |
| **Fix pass rate** | How often the proposed fix passes all checks | **89.8%** (44 of 49 proposed fixes) |

The benchmark has two modes: **full** (all cases) and **quick** (a subset, used in CI).

### CI quality gate

Every pull request runs:

1. Unit tests
2. A subset of the benchmark
3. The quality gate, which **blocks the merge if detection drops below the baseline** (`benchmark/baseline.json`)

### Bug library

A solved case can be saved from the dashboard with **Save to benchmark**. Saved cases are stored in PostgreSQL and `load_cases()` reads them together with `generated_cases.json`, so every solved bug becomes a permanent test.

> The CI gate has no database access, so saved cases affect local and demo runs only, not CI.

---

## Getting Started

### Prerequisites

- Python 3.11 or newer
- Docker and Docker Compose
- Git
- (Optional) [Ollama](https://ollama.com) for offline explanations

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/<your-org>/echo.git
cd echo

# 2. Create a virtual environment
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Create your environment file
cp .env.example .env             # then edit the values

# 5. Start PostgreSQL (and the rest of the stack with Docker Compose)
docker compose up -d
```

### Configuration

Copy `.env.example` to `.env` and set the values for your machine (database connection, explainer settings). Never commit the `.env` file.

---

## Usage

### Run the API

```bash
uvicorn api.main:app --reload
```

Open the interactive docs at `http://localhost:8000/docs`.

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/investigate` | Send a query and a data sample, get an investigation back |
| `GET` | `/cases` | List saved cases |
| `GET` | `/scoreboard` | Read the Gold scoreboard |
| `POST` | `/save-benchmark` | Save a solved case to the benchmark |

### Run the dashboard

```bash
streamlit run dashboard/app.py
```

In the sidebar, set the **API URL endpoint**, or switch on **In-process engine (no HTTP)** to run without the API.

### Run an investigation and store it

```bash
python run_and_load.py
```

### Run the benchmark

```bash
python -m benchmark.run_benchmark              # score ECHO on the benchmark
python -m benchmark.run_benchmark --load-db    # also load the results into Bronze
python check_scoreboard.py                     # check the Gold scoreboard
```

### Build the dbt models

```bash
cd echo_dbt
dbt deps
dbt run
dbt test
```

### Run the tests

```bash
pytest
```

---

## Offline Explanations with Ollama

ECHO's code finds the bug, writes the fix and proves it. The LLM only puts those facts into plain words. Every answer is checked against the facts (numbers, names, severity, verdict, "fix applied") and replaced by the deterministic text if anything does not match, or if Ollama is missing, slow or down.

1. Install Ollama (https://ollama.com) and start it (`ollama serve`, or the desktop app).
2. Pull a model: `ollama pull llama3.2` (or `ollama pull qwen2.5-coder:7b`).
3. Configure ECHO: `cp .env.example .env` (the defaults already point to `http://localhost:11434/v1`).
4. Run: `uvicorn api.main:app --reload` and `streamlit run dashboard/app.py`.

In the dashboard sidebar, **Explainer (local Ollama)** lets you pick the mode (Auto / Ollama / Deterministic only), the base URL and the model, and **Check connection** calls `/api/tags` to show whether the server is up and the model is installed. The explanation card shows `LLM · <model>` or `Deterministic fallback` with the reason.

If the server is down, ECHO fails fast (connection refused is immediate; after one failure the LLM is skipped for 30 s) and shows the deterministic explanation. Tests: `pytest tests/test_explainer_ollama.py` (no server needed).

---

## Team

| Member | Focus area |
|--------|-----------|
| Abdelfattah Ahmed | |
| Jana Islam | |
| Shorouk Ahmed | Data, dbt and PostgreSQL |
| Rwan Harby | |
| Kenzy Ahmed | |

The five focus areas are: Parser and Step Runner · Detectors and Benchmark · Explainer and Fix Proof · Data, dbt and PostgreSQL · API, Dashboard and CI/CD.

---

## Roadmap

- **Week 1, Foundation:** repo setup, SQLGlot parser, bug taxonomy, sample data, PostgreSQL schema
- **Week 2, Engine:** step runner, fan-out and inflated-totals detectors, fix generator and proof, Bronze loader, API skeleton, CI
- **Week 3, Detectors, benchmark, storage:** remaining detectors, benchmark set, LLM explainer, dbt models, dashboard pages
- **Week 4, Guard and demo:** end-to-end test, baseline, bug library, quality gate, staging deploy, docs and demo

Project tasks are tracked in the Notion board **ECHO – 4-Week Task Plan**.

---

## Contributing

1. Create a branch from `main`: `git checkout -b feature/short-description`
2. Make your change and add tests.
3. Run `pytest` and the benchmark locally.
4. Open a pull request. The quality gate must pass before merging.

Direct pushes to `main` are not allowed.

---

## License

Add a license for the project here (for example MIT), or state that it is for educational use only.

---

<sub>ECHO SQL | DEPI Graduation Project | Team ALX5_AIS5_S1</sub>
