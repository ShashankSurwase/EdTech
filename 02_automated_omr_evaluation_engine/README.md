# Automated OMR Exam Evaluation & Result Delivery Engine

> Automated Google-Drive-triggered OMR evaluation pipeline scoring **multi-batch OMR exams** (part of a **3,000+ students/year** ecosystem) and delivering ranked results to the DTP/Printing team and Faculty **within ~30 minutes of scan upload**.

**Problem & Objective:** Grades 11–12 cohorts take OMR bubble-sheet exams regularly. After the scanning team scanned sheets (~2 hrs) and uploaded raw Excels, manual checking, negative-marking calculations, bonus/cancelled adjustments, ranking, and Excel formatting previously took **1–2 days** (and up to **10+ days** for full ranked collation). The objective was to automate end-to-end data wrangling, edge-case scoring, PostgreSQL storage, and Drive result delivery so faculty display accurate results the same day.

---

## Impact Snapshot

| Metric | Outcome |
|---|---|
| **Multi-Batch OMR Exams** | 11–12th OMR tests scored automatically across cohorts |
| **Every 15-Min Sync** | Incremental Drive metadata scan detects only newly updated files |
| **~30 Min Result Delivery** | Ready in Drive for DTP/Printing & Faculty right after scan upload |
| **1–2 Days → Same Day** | Eliminated multi-day manual evaluation & collation bottleneck |
| **Standardized Edge Scoring** | Consistent handling of Correct, Incorrect, Blank, Bonus & Cancelled |

**Keywords:** `Python` `Apache Airflow` `PostgreSQL` `Google Drive Automation` `Automated Scoring` `Ranking & Percentiles` `Assessment Analytics`

---

## System Architecture Flow

![Executive Business Overview](portfolio_overview.gif)

<details>
<summary><b>Technical Architecture Flow (Engineering Deep-Dive)</b></summary>

![Technical Architecture Flow](architecture.gif)

</details>

1. **Exam Scan & Test Metadata Inputs:**
   * **Scanning Team → Google Drive:** Scans batch OMR sheets (~2 hrs) and uploads the Excel into structured batch-year Drive folders.
   * **Academic/Ops Team → Google Sheet:** Updates **Test ID, Cutoffs, schedule, and test metadata** in the master metadata sheet—read alongside the scanned OMR file.
2. **Airflow Metadata Sync (Every 15 Min):** Checks the shared Drive folder metadata for the active batch year and **syncs only newly uploaded or modified files**, triggering the Python OMR engine.
3. **Python Data Wrangling, Scoring & 2-Dataset Outputs:**
   * Python reads the Drive Excel + G-Sheet metadata, performs **data wrangling**, and evaluates **Correct, Incorrect, Missing, `BONUS` marks, and `CANCELLED` exclusions**, plus **percentages, percentiles, and test/batch rankings**.
   * From that wrangling & calculation step, Python **creates two datasets in the same run**: (1) **Raw Answer & Test-Performance tables** pushed into **PostgreSQL**, and (2) the **calculated Result Excel sheet** uploaded directly to **Google Drive** (**Test → Batch → Student ID-wise** with test marks, %, percentile, batch rank, test rank, plus **overall faculty metrics**: Correct %, Incorrect %, Test Avg, and Top/Bottom Performer Averages).
4. **Automated DTP Notification, Paper-Solving Class Support & BI (~30 Min):**
   * Once the DAG succeeds, an **automated completion alert** notifies the **DTP & Printing team** with the exact Drive download path (and query contact), who share verified results with **Faculty & Students within ~30 minutes**.
   * **Faculty** walk into post-exam **paper-solving classes** armed with student scores and overall batch analytics (Correct/Incorrect %, Test Avg, Top & Bottom Performer Averages) to target weak concepts immediately, while PostgreSQL feeds **BI Dashboards & Analytics**.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Orchestration** | Apache Airflow (15-Min Metadata Sync & Evaluation DAGs) |
| **Data Processing & Export** | Python 3 (Automated Cleaning, Wrangling & Excel Formatting) |
| **Scoring & Ranking Engine** | PostgreSQL (Raw Tables, Window-Function Scoring, Ranks & Final Dataset) |
| **File Intake & Metadata** | Google Drive (Batch-Year Folders) & Google Sheets (Test ID, Cutoffs & Details) |
| **Notifications** | Automated DAG-Success Alert (Drive Path & Query Contact to DTP Team) |

---

## Achievements & Business Impact

| Business Area | Key Achievement & Company Benefit |
|---|---|
| **Same-Day Result Turnaround** | Cut result publishing from **1–2 days** (and multi-day full collation) down to **~30 minutes** after scanned files hit Drive. |
| **Consistent Edge-Case Accuracy** | Eliminated manual grading errors on `BONUS`, `CANCELLED`, unattempted (`BLANK`), and negative-marking rules. |
| **Automated File Intake** | Scanning team simply drops files into batch-year Drive folders; DTP/Printing & Faculty pull ready results without manual chasing. |
| **Faculty-Ready & Structured Output** | Organized **Test → Batch → Student ID-wise** with Correct/Incorrect %, Test Avg, and Top/Bottom Performer Averages to guide post-exam paper-solving classes. |

---
*Confidential client implementation anonymized for portfolio & GitHub showcase.*
