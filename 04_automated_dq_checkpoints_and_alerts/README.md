# Pre-Report PostgreSQL Checkpoints, Slack QA Reporting & Green Signal Gate

> **Domain:** EdTech · Schema & Data Quality Gate, Internal Alerting & Reporting Orchestration  
> **Layer:** Unified PostgreSQL Source (`Tables, Views, MViews & Final ETL Datasets`) → Python Schema & Data Checkpoints → Slack Report / Green Signal

---

## Problem Statement & Objective

All ingested academic and operational data across the institute—attendance, test performance, assignments, admissions/enquiries, and Google Sheet test/batch metadata—lives inside a single **PostgreSQL Database** spanning **Raw Tables, SQL Views, Materialized Views (MViews), and Final ETL Datasets**. Without an automated validation layer directly on top of these database objects, silent schema or data issues (duplicate primary keys, delayed table refreshes, mismatched view/mview counts, or missing metadata) could propagate directly into downstream MIS emails, PDF scorecards, and BI dashboards.

**Objective:** Build an automated **Schema & Data Checkpoint Gate** in **Python** orchestrated by **Apache Airflow** reading directly from our single **PostgreSQL Database**:
1. Define automated **Schema Checkpoints** (schema structure, primary keys, indexes, zero duplicacy, null checks) and **Data Checkpoints** (new rows updated, last-updated sync lag, batch totals, and cross-layer count matching across **Raw Tables → Views → MViews → Final ETL Datasets**).
2. Post a structured **Slack QA Report** to the internal Data Team whenever any table, view, mview, or final dataset fails a checkpoint.
3. Emit a **GREEN Signal** via **DAG interdependency** only when all checkpoints pass—unlocking downstream reporting DAGs so unvalidated data is blocked before reaching end users.

---

## Impact Snapshot

| Metric | Production Outcome |
|---|---|
| **Single Database Source** | **PostgreSQL Database** (Raw Tables, Views, MViews, ETL Tables & Final Datasets) |
| **Checkpoint Coverage** | **Schema Checkpoints** (PKs, indexes, columns, nulls) + **Data Checkpoints** (duplicacy, sync lag, batch counts) |
| **Validation Cadence** | **Every 15 min** (plus hourly & daily table-health snapshots) before downstream reporting |
| **Alerting & Triage** | Custom **Slack validation reports** (`#pipeline-qa-alerts`) flagging exact failing DB objects |
| **Downstream Control** | **GREEN Signal Gate** via Airflow DAG interdependency unlocks MIS, PDFs & BI |

**Keywords:** `PostgreSQL Checkpoints` · `Schema & Data Validation` · `DAG Interdependency` · `Apache Airflow` · `Python` · `Slack Reporting` · `MViews & Final Datasets` · `Data Observability`

---

## System Architecture

![Executive Business Overview](portfolio_overview.gif)

<details>
<summary><b>Technical Architecture Flow (Engineering Deep-Dive)</b></summary>

![Technical Architecture Flow](architecture.gif)

</details>

### 4-Stage Architecture Flow
1. **Single Source — PostgreSQL Database:** Unified warehouse storing all ingested source data across four object layers:
   - **Raw & Master Tables:** Attendance, Test Performance, Assignments, Admissions/Enquiry & Student/Batch Metadata.
   - **SQL Views & Materialized Views (MViews):** Validation views and intermediate normalized/aggregated analytics layers.
   - **ETL Tables & Final Datasets:** Reporting-ready datasets consumed by PDF generators, MIS reports, and BI tools.
   - **Schema, PKs & Indexes:** Primary keys, composite keys, batch keys, and sync timestamps.
2. **Python + Airflow Checkpoints (`Every 15 Min Before Next DAGs`):**
   - **Schema & Key Checkpoints:** Verifies column contracts, primary keys, indexes, zero duplicate keys, and mandatory non-null rules.
   - **Data & Freshness Checkpoints:** Checks newly updated rows, last-updated sync timestamps, and table/mview lag.
   - **Cross-Layer Reconciliation:** Reconciles row and student counts across **Raw Tables → Views/MViews → Final ETL Datasets**.
3. **Alert Report vs. GREEN Signal (`DAG Interdependency`):**
   - **If Checkpoint Fails:** Immediately posts a custom **Slack QA Report** naming the failing table/view/mview and discrepancy, and **holds downstream reporting DAGs**.
   - **If All Checkpoints Pass (`GREEN Signal`):** Triggers the **GREEN Signal** via DAG interdependency to unlock downstream reporting workflows.
4. **Proactive Data Team RCA vs. Safe Downstream Reporting:**
   - **Internal Data Team:** Receives the Slack report immediately, checks the exact table/view/mview checkpoint failure, and resolves it before report delivery.
   - **Downstream Reporting DAGs:** Daily MIS emails, printable PDF Scorecards (`TPR`/`TBR`/`MSR`), and BI dashboards run only after receiving the **GREEN signal**—preventing unvalidated data from reaching end users.

---

## Tech Stack

| Layer | Technology | Role in System |
|---|---|---|
| **Single Database Source** | PostgreSQL | Stores all ingested Raw Tables, SQL Views, MViews, ETL Tables & Final Datasets |
| **Checkpoint Engine** | Python | Executes parameterized schema & data checkpoint SQL across all DB layers and formats reports |
| **Orchestration & Gating** | Apache Airflow | Runs 15-min/hourly/daily checkpoint DAGs and passes the GREEN signal to dependent reporting DAGs |
| **Internal QA Alerting** | Slack (`#pipeline-qa-alerts`) | Receives automated failure reports listing affected tables, views, mviews, or schema/data gaps |
| **Downstream Delivery** | MIS Emails, PDFs & BI | Executes strictly after GREEN signal to deliver validated academic & executive outputs |

---

## Achievements & Business Impact

- **Validated Downstream Reporting:** Placing automated schema and data checkpoints directly between PostgreSQL layers (Raw Tables, Views, MViews, Final Datasets) and reporting DAGs ensures management MIS, parent/student scorecards, and faculty dashboards avoid publishing stale or corrupted numbers.
- **Proactive Detection Before Reporting Deadlines:** Running checkpoints every 15 minutes alerts the internal Data Team on Slack immediately when a table lags, a view diverges, or duplicate keys appear—resolving issues well before scheduled reports ship.
- **High Leadership & Operational Trust:** End-to-end count reconciliation from raw tables through materialized views to final datasets builds organization-wide confidence in standardized reporting.
- **Automated Pre-Report SQL Checks:** Replaced manual pre-dispatch sanity queries across dozens of tables and views with continuous, automated Python checkpoint verification.

---

*Confidential client implementation anonymized for portfolio & GitHub showcase.*
