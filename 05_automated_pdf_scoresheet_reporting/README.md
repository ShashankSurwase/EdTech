# Automated PDF Scoresheet, TBR, TPR & MSR Suite

> Final PostgreSQL performance dataset + Google-Sheet-controlled printable PDF reporting pipeline delivering **TPR (up to 8 tests in a fixed format)**, **Scoresheet & TBR**, and **MSR** reports to Google Drive with automated DTP email alerts.

**Problem & Objective:** In coaching institutes, faculty conduct **weekly and 15-day (fortnightly) review sessions** where students and parents strongly rely on holding a **physical hardcopy result report** in hand—alongside digital dashboards. Compiling fixed-format **TPR (Test Performance Reports — up to 8 tests)**, **Scoresheet & TBR (To-Be-Reviewed)**, and **MSR (Mission Series)** reports manually took days of Excel work. The objective was to unify metrics in one PostgreSQL final performance dataset (shared by BI dashboards and PDFs) and automate print-ready PDFs for direct DTP printing, sorting, and session handout.

---

## Impact Snapshot

| Metric | Outcome |
|---|---|
| **2–3 Days (2 Staff) → 30 Min** | Automated test collation, validation & formatting right after metadata update |
| **90+ TBRs & 30+ TPRs** | 200+ per-test evaluation reports (~15 min/test) shipped |
| **Up to 8 Tests in Fixed TPR** | Printable student progress cards with ranks, percentiles & cutoffs |
| **Higher Accuracy & On-Time** | Eliminated manual copy-paste/validation mistakes with ready-to-print layouts |
| **Closed-Loop DTP Alert** | Saves PDFs to Drive, updates Sheet status & emails DTP to download/print |

**Keywords:** `Python` `PostgreSQL` `Materialized Views` `Apache Airflow` `Automated PDF Reports` `Google Sheets Control Plane` `Google Drive` `TPR / TBR / MSR`

---

## System Architecture Flow

![Executive Business Overview](portfolio_overview.gif)

<details>
<summary><b>Technical Architecture Flow (Engineering Deep-Dive)</b></summary>

![Technical Architecture Flow](architecture.gif)

</details>

1. **Final Performance Dataset & DTP Google Sheet Config:**
   * **PostgreSQL Final Dataset:** SQL ETL aggregates raw exam/metadata tables into a unified **Student ID × Test ID × Date** performance dataset (correct/incorrect/missing counts, marks, percentage bands, ranks, percentiles, 7-tier cutoffs & performance buckets) used for both **BI Dashboards and PDF Reporting**.
   * **DTP → Google Sheet Config:** The DTP/academic team updates the master Google Sheet selecting which tests to print (up to 8 tests for TPR, plus TBR/MSR configurations and readiness flags).
2. **15-Min Sync & Hourly PDF Generation:**
   * **15-Min Metadata Sync DAG:** Detects newly updated Google Sheet entries and Drive changes automatically.
   * **Hourly PDF Report Engine:** Pulls matching test metadata and final performance metrics from PostgreSQL and builds fixed-format printable **TPR**, **TBR / Scoresheet**, and **MSR** PDFs.
3. **Google Drive Storage & Completion Email:** Uploads generated PDFs into batch-year **Google Drive** folders, updates status back in the Google Sheet, and sends a **success email** to the **DTP Team**.
4. **Direct Print, Sorting & Weekly/15-Day Session Handout:** The **DTP & Printing team** downloads the PDFs from Drive, checks the format and necessary details, **prints directly, and sorts** copies batch-wise—so **Faculty** hand out tangible **hardcopy reports** to **Students & Parents** during their weekly and 15-day review sessions.

---

## Visual Showcase (Anonymized Printable Report Previews)

### 1. Test Performance Report — TPR (Up to 8 Tests · Student Progress Card)
> **What Teams & Families See:** Fixed-format printable student progress card tracking up to **8 consecutive tests** (`CPT`, `WPT`, `Main`, `MFT`) with marks vs. highest, percentage vs. expected %, 7-tier grade bands (`@!`, `**`, `*`, `!!`, `??`), percentile, `IHR - At par` tie rank, attendance %, and chapter legend for weekly/15-day parent reviews.

![Sample Anonymized TPR Report](sample_tpr.png)

### 2. Test To-Be-Reviewed — TBR (Batch-Level Diagnostic for Paper-Solving)
> **What Faculty See:** Automated batch-level diagnostic card pairing test metadata (`Present / Absent`, `Batch Avg %`) with **Student Grade Distribution (`@! → ??`)**, **Difficulty-Wise Accuracy (`Easy / Medium / Hard`)**, **Question-Level EMD Analysis**, and **Top 5 Incorrect / Unattempted / Correct** tables for post-exam paper-solving sessions.

![Sample Anonymized TBR Report](sample_tbr.png)

### 3. Batch Exam Scoresheet (With Top-5 & Bottom-5 Summary)
> **What Faculty & DTP See:** Clean, print-ready batch roster listing every student's `RNO`, `Name`, `Marks`, `%`, and `Exp %` alongside dedicated **Top Five** and **Bottom Five** highlight tables for quick batch-level triage and noticeboard/counseling review.

![Sample Anonymized Exam Scoresheet](sample_scoresheet.png)

### 4. Mission Series Performance Report — MSR (LMS Quiz Pacing & Accuracy)
> **What Mentors & Families See:** Multi-module quiz summary (`MSR-01`, `MSR-02`) tracking LMS submission timestamps, test duration vs. student solving time, unattempted/incorrect counts, score %, cutoffs, speed grade (`On-Time All Tests`), and student/parent honesty sign-off.

![Sample Anonymized MSR Report](sample_msr.png)

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Final Analytics Dataset** | PostgreSQL SQL ETL (Raw Exam Staging Table → Unified Test Performance Mart) |
| **Control Plane & Delivery** | Google Sheets (Test & Format Selector), Google Drive (Batch-Year Output Folders) |
| **Orchestration & Scheduling** | Apache Airflow (15-Min Sheet/Drive Sync + Hourly PDF Generation DAGs) |
| **PDF Engine & Notifications** | Python 3 (Fixed Printable HTML/PDF Rendering & Merging, DTP Completion Emails) |

---

## Achievements & Business Impact

| Business Area | Key Achievement & Company Benefit |
|---|---|
| **2–3 Days (2 People) → 30 Min** | Replaced 2–3 days of manual test-data collation, validation, and mistake fixing across 2 staff members—finishing within **~30 minutes** after test metadata updates. |
| **Improved Accuracy & On-Time Delivery** | Eliminated manual calculation/copy-paste mistakes; every report arrives on schedule in a **ready-to-use printable format**. |
| **Hardcopy Counseling Support** | Supports students and parents who prefer reviewing physical printed reports in hand during weekly & 15-day faculty review sessions. |
| **Self-Serve DTP & Standardized Formatting** | DTP simply updates Test IDs in Google Sheets (up to 8 tests for TPR), downloads from Drive, verifies format details, prints directly, and sorts. |
| **Consistent Truth Across BI & Print** | Because both BI dashboards and PDF reports read the exact same PostgreSQL final performance dataset, printed student marks and live dashboards stay consistent. |

---
*Confidential client implementation anonymized for portfolio & GitHub showcase.*
