# Centralized Question Bank & SWOT-Based Question Paper Generator

> **Centralized, Weekly-Growing Question Bank** (one-time DTP + AI board-book scan & Excel seed of **3,000+ base questions**, expanded every week by **allocated Subject Mentors** researching new patterns on ongoing chapters inside a **pre-validated, HOD-governed Google Sheet** synced **mid-week by Apache Airflow via Primary-Key upserts**, adding **~50 new questions/subject/week**) powering **Faculty Exam Papers, Test Series, Daily Homework, and automated EOD SWOT Practice PDFs**.

**Problem & Objective:** Across an active coaching cohort (part of a **3,000+ students/year** ecosystem), teachers previously searched through board textbooks and reference books manually whenever setting exams, test series, or homework, while students practiced from identical generic worksheets regardless of strong or weak chapters. The objective was two-fold: (1) build a **Centralized PostgreSQL Question Bank** seeded via a **one-time DTP + AI book scan Excel dump (3,000+ questions)** and continuously enriched every week by **allocated Subject Mentors** (~50 new pattern questions/subject/week) through a **cell-validated, HOD-controlled Google Sheet synced mid-week via Airflow PK upserts**—supporting **Exams, Test Series, and Faculty/Academic Homework**; and (2) automate an **EOD Airflow SWOT pipeline** that checks for newly submitted test marks, generates **password-protected, difficulty-calibrated 10-question PDFs** on **Google Drive**, and links them on the **Student Dashboard** for mentor-reviewed submission.

---

## Impact Snapshot

| Metric | Outcome |
|---|---|
| **3,000+ Initial Seed** | One-time DTP + AI scan of board questions dumped via Excel into PostgreSQL |
| **~50 New Qs / Subj / Wk** | Allocated Subject Mentors add fresh pattern questions on ongoing chapters weekly |
| **HOD-Governed Validated Sheet** | Pre-validated cell format; edit access restricted to Subject HOD for clean QA |
| **Mid-Week Airflow PK Sync** | Incremental Primary-Key upsert updates PostgreSQL cleanly with zero duplicates |
| **4-Way Bank Utility** | Powers **Exam Papers, Test Series, Faculty Homework & EOD SWOT Practice PDFs** |

**Keywords:** `Centralized Question Bank` `AI Book Scanning` `Mid-Week Incremental PK Sync` `Subject HOD Governance` `Python 3` `PostgreSQL` `Apache Airflow` `SWOT Analytics` `Google Sheets` `Password-Protected PDF` `Google Drive`

---

## System Architecture Flow

![Executive Business Overview](portfolio_overview.gif)

<details>
<summary><b>Technical Architecture Flow (Engineering Deep-Dive)</b></summary>

![Technical Architecture Flow](architecture.gif)

</details>

### 5-Stage End-to-End Flow

1. **Question Intake (1-Time DTP Seed + Weekly Subject Mentor Patterns + Exam Marks):**
   * **One-Time DTP Book Scan & Excel Seed (3,000+ Questions):** All foundational **State Board, CBSE, NCERT, and past board exam questions** were scanned by the **DTP team** using AI-assisted extraction and bulk-dumped via Excel into the initial question bank.
   * **Weekly Subject Mentor Research (~50 Qs/Subject/Week):** Every week, **allocated Subject Mentors** search for **new question patterns** aligned with the **ongoing classroom chapters/topics** and submit them with full tagging (`Primary Key`, `Subject`, `Topic / Chapter`, `Marks`, `Topic Weightage`, `Difficulty E/M/H`, `Board/Book Source`).
   * **Pre-Validated, HOD-Governed Google Sheet:** Mentors enter questions into a **pre-validated Google Sheet** enforcing strict cell formats and dropdown rules (catching typos immediately), while **Subject HODs hold edit access** to review and approve schema/question entries.
   * **Post-Exam Topic Marks:** Submitted student topic scores trigger the daily EOD SWOT practice check.
2. **Airflow Orchestration & Python SWOT Engine:**
   * **Mid-Week Airflow Incremental PK Sync:** Every mid-week, an **Apache Airflow DAG** pulls newly approved questions from the validated Google Sheet and runs an **incremental Primary-Key upsert** into PostgreSQL—adding **~50 new verified questions per subject each week** without duplicating existing rows.
   * **EOD Airflow Marks Gate & SWOT Calibration:** Every EOD, Airflow checks the test-performance snapshot (`today > yesterday`). When new marks arrive, Python classifies each student's topic score into **Threats (`≤50%`: `5E/5M/0H`)**, **Areas to Improve (`50–70%`: `3E/5M/2H`)**, **Opportunities (`70–90%`: `2E/5M/3H`)**, and **Strengths (`>90%`: `1E/3M/6H`)**, maps exam chapters via **`0.7` fuzzy matching**, and also builds 20-question 4-band topic papers (**Foundation Builders**, **Growth Seekers**, **Skill Refiners**, **Peak Performers**).
3. **Centralized PostgreSQL Question Bank & SWOT Registry:**
   * Stores the **3,000+ seed + weekly PK-updated questions** with standardized metadata (`Subject`, `Chapter`, `Marks`, `Weightage`, `EMD`, `Source`), plus per-student SWOT profiles and Google Drive paper links (with deduplication).
4. **Academic Pool & Protected SWOT PDF Delivery:**
   * **Verified Academic Pool:** Exposes filterable board + fresh-pattern questions for **regular exams, test series, and homework**.
   * **Branded, Password-Protected Drive PDFs:** Renders A4 practice PDFs with Unicode/LaTeX math and institute watermarks, protects each PDF with **username/password authentication**, and uploads it to structured Google Drive folders linked on the student portal.
5. **Faculty, Academic Teams, Students & Mentors:**
   * **Faculty & Academic Teams:** Rapidly assemble **regular exam papers, test series, and daily homework / DPP sets** from verified board and fresh weekly-pattern questions.
   * **Students & Allocated Mentors:** Students unlock their personalized SWOT PDF on the **Student Dashboard**, solve it, and **submit their copy to their allocated Teacher / Mentor** for review.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Initial Seed & Weekly Intake** | DTP + AI Book Scanning (Excel Dump), Weekly Subject Mentor Pattern Research |
| **Governance & Control Plane** | Pre-Validated Google Sheet (Cell Validation + Subject HOD Edit Access) |
| **Orchestration & Sync** | Apache Airflow (Mid-Week Incremental PK Sync DAG + EOD Marks Snapshot Gate) |
| **Database, SWOT & Math** | PostgreSQL (PK-Indexed Centralized Question Bank, Student Marks Mart), Python 3, Fuzzy Matcher (`0.70`), LaTeX-to-Unicode Parser |
| **PDF & Stakeholder Delivery** | PDF Layout Engine, Password-Protected PDF, Google Drive, Student Dashboard & Faculty Paper/HW Pool |

---

## Achievements & Business Impact

| Business Area | Key Achievement & Institute Benefit |
|---|---|
| **1-Time Seed + Weekly Pattern Growth** | Combined a **3,000+ DTP AI-scanned Excel seed** with **~50 new pattern questions/subject/week** synced mid-week via Primary-Key upserts. |
| **HOD-Governed Data Quality Upstream** | Cell-level validation inside Google Sheets plus **Subject HOD edit control** stops malformed tags or duplicate questions before reaching PostgreSQL. |
| **4-Way Academic & Student Reuse** | One verified bank powers **regular exam papers, test series, faculty/academic homework**, and **EOD personalized SWOT practice PDFs**. |
| **EOD Automation Without Wasted Runs** | Daily EOD Airflow DAG verifies fresh exam marks before generating personalized SWOT papers and deduplicates existing student PDFs. |
| **Authenticated Privacy & Mentor Loop** | Password-protected PDFs on Google Drive keep peer links private and feed completed practice directly back to the student's **allocated Teacher / Mentor**. |

---
*Confidential client implementation anonymized for portfolio & GitHub showcase.*
