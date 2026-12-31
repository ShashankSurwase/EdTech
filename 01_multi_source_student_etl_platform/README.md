# Multi-Source Student Data ETL & Monitoring Platform

> Pure Data Engineering automation unifying 7 disconnected academic sources via Python & Apache Airflow into **70+ PostgreSQL tables**, **15+ Views/MVs**, **Grafana table-lag monitoring**, and **2-layer Airflow Slack & Email DQ alerting**.

**Problem & Objective:** Across two coaching institutes (**3,000+ students/year**), Grades 8–10 written-exam marks and metadata lived inside a CRM portal while Grades 11–12 OMR scans, configs, coursework, and hardware logs were scattered across Google Drive, Google Sheets, Canvas LMS, and RFID/IoT—requiring 30–40 hrs/week of manual work at ~80% accuracy. The objective was to automate end-to-end ingestion into **PostgreSQL** and enforce **Grafana lag monitoring** plus **Airflow DAG failure emails & scheduled Slack/Email DQ validation reports** for fast Data Team RCA.

---

## Impact Snapshot

| Metric | Outcome |
|---|---|
| **7 Sources Automated** | Institute ERP/CRM Portal, Drive, G-Sheets, LMS API, RFID/IoT |
| **70+ PostgreSQL Tables** | Core & incremental indexed tables across 2 institutes |
| **15+ Views & MVs** | Same-DB SQL ETL layers ready for downstream analytics |
| **Grafana Lag Monitoring** | Tracks table lag, latest timestamps & rule health on final tables |
| **2-Layer Airflow Alerts** | DAG-failure team emails + scheduled Slack/Email DQ reports for RCA |

**Keywords:** `Python` `Apache Airflow` `PostgreSQL` `Data Engineering` `Grafana Monitoring` `Slack Alerting` `Email Alerts` `Data Quality` `RCA`

---

## System Architecture Flow

![Executive Business Overview](portfolio_overview.gif)

<details>
<summary><b>Technical Architecture Flow (Engineering Deep-Dive)</b></summary>

![Technical Architecture Flow](architecture.gif)

</details>

1. **Manual & System Sources:**
   * *Grades 8–10 (Institute Portal):* Faculty evaluate handwritten papers and update marks in the institute portal; automated connectors extract **test results, test metadata, attendance, assignments, admissions, enquiries, batches, and student details**.
   * *Grades 11–12 (Drive & Digital):* Staff upload scanned **OMR sheets & dumps to Google Drive**; ops maintain **metadata in Google Sheets**, alongside **Online LMS REST API** and **RFID/IoT sensors**.
2. **Airflow Orchestration & Python ETL Scripts:** All source-to-PostgreSQL connectors, data cleaning, wrangling, and incremental indexed updates are written in **Python**, **orchestrated and scheduled by Apache Airflow DAGs** in a **scheduled cloud environment**. If any DAG fails, Airflow sends an immediate **email alert** to the respective team for quick action.
3. **PostgreSQL Central Warehouse:** Loads **70+ Core & Incremental Tables** using idempotent indexed upserts and runs same-DB SQL ETL to build **15+ Views & Materialized Views** for analytics.
4. **2-Layer Observability, Validation & Alerting:**
   * **Grafana Lag Monitoring:** Monitors **table lag, latest timestamps, and per-table validation rules** across the final analytics datasets and ETL tables.
   * **Scheduled Airflow Validation DAG (Slack + Email Reports):** Runs on schedule against final ETL tables to check **duplicity, data lag, and data discrepancies**—sending **Slack & Email reports** with validation **success & failure metrics** and flagging discrepancies directly to the **Data Team for RCA and correction**.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Orchestration & Failure Alerts** | Apache Airflow DAGs (Scheduled Cloud Execution, Direct DAG-Failure Email Alerts) |
| **Ingestion & ETL Code** | Python 3 (Automated Web, Drive, Google Sheets & Parallel REST API Connectors) |
| **Database & SQL ETL** | PostgreSQL (**70+ Core/Incremental Tables**, **15+ Views & Materialized Views**) |
| **Lag & Health Monitoring** | Grafana Dashboards (Final Dataset Lag, Timestamp Freshness & Validation Rules) |
| **Scheduled DQ & RCA Alerts** | Airflow Validation DAG → Slack Bot API & Email Reports (Success/Failure Metrics) |

---

## Key Engineering Capabilities

- **Python Source-to-Destination Pipelines:** Clean separation where Python owns extraction, wrangling, and indexed incremental loads while Airflow owns DAG scheduling, retries, and direct failure email alerts.
- **Grafana Final-Table Lag Visibility:** Tracks lag and validation rule health across final ETL tables used for downstream analytics.
- **Scheduled Airflow Slack & Email DQ Reports:** Evaluates duplicity, lag, and discrepancy rules on schedule and routes failure metrics straight to the Data Team for Root Cause Analysis (RCA).
- **Crash-Safe Resumption:** Checkpoint progress tracking resumes long portal/API extractions from the exact failure point.

---

## Achievements & Business Impact

| Business Area | Key Achievement & Company Benefit |
|---|---|
| **Reduced Manual Dependency** | Significantly reduced manual follow-ups with portal operators, OMR staff, and sheet owners—recurring workflows sync automatically on schedule. |
| **Standardized Validation (80% → 99%+)** | Replaced manual Excel copy-paste workflows with automated cleaning & validation, delivering fresh, reliable academic data. |
| **Centralized Historical + Live DB** | Unified multi-year historical archives and live records for **3,000+ students/year** in one PostgreSQL warehouse for instant year-over-year lookup. |
| **30–40 Hrs/Week Staff Effort Saved** | Removed ~85% of manual spreadsheet compilation so faculty and operations teams focus on students rather than data entry. |

---
*Confidential client implementation anonymized for portfolio & GitHub showcase.*
