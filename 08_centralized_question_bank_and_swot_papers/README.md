# Centralized Question Bank & SWOT-Based Question Paper Generator

> **Recurring Weekly Centralized Question Bank** (AI-assisted book scanning of State Board, CBSE, NCERT & famous reference books → weekly Subject Mentor verification & Google Sheet tagging → weekly Apache Airflow **incremental Primary-Key PostgreSQL sync**, starting at **3,000+ questions and growing weekly**) powering **both Teacher Exam/Test-Series Paper Creation and automated EOD SWOT-Based Personalized Practice PDFs**.

**Problem & Objective:** Across an active coaching cohort (part of a **3,000+ students/year** ecosystem), teachers spent hours manually hunting through board textbooks and famous reference books every time an exam or test series had to be set, while students practiced from identical generic worksheets regardless of strong or weak chapters. The objective was two-fold: (1) build a **Centralized, Weekly-Growing Question Bank** in **PostgreSQL** fed by AI-assisted book scanning, weekly **Subject Mentor** verification in **Google Sheets**, and **weekly Apache Airflow incremental Primary-Key syncs**—usable by faculty for regular exams and test series; and (2) automate an **EOD Airflow SWOT pipeline** that checks for newly submitted test marks, generates **password-protected, difficulty-calibrated 10-question PDFs** on **Google Drive**, and links them on the **Student Dashboard** for mentor-reviewed submission.

---

## Impact Snapshot

| Metric | Outcome |
|---|---|
| **3,000+ Growing Q-Bank** | State Board, CBSE, NCERT & famous writer/board books synced weekly via PK upsert |
| **AI Scan + Weekly Mentor QA** | Books scanned with AI extraction; Subject Mentors verify & tag weekly in G-Sheet |
| **Dual Bank Utility** | Powers **Teacher Exam/Test-Series Creation** AND **Automated SWOT Practice PDFs** |
| **EOD Airflow Marks Gate** | Runs every EOD; builds personalized papers only when new test marks are submitted |
| **4 SWOT Tiers + Protected PDF** | Calibrated EMD splits (`5/5/0` → `1/3/6`), `0.7` fuzzy match & Drive PDFs for mentor review |

**Keywords:** `Centralized Question Bank` `AI Book Scanning` `Weekly Incremental PK Sync` `Python 3` `PostgreSQL` `Apache Airflow` `SWOT Analytics` `Google Sheets` `Password-Protected PDF` `Google Drive`

---

## System Architecture Flow

![Centralized Question Bank & SWOT-Based Question Paper Generator Flow](architecture.gif)

### 4-Stage End-to-End Flow

1. **AI Book Scanning, Weekly Subject Mentor Verification & Incremental PostgreSQL Question Bank:**
   * **Board & Reference Book Intake:** Questions are sourced from **State Board, CBSE, and NCERT textbooks, past board exam books, and famous writer reference books**, using **AI-assisted scanning** to extract clean question text and math/diagram context from physical pages.
   * **Weekly Subject Mentor Task (Google Sheet):** Subject Mentors review and verify AI-scanned questions every week and upload approved items into a structured **Google Sheet** with mandatory tags: `Primary Key`, `Subject`, `Topic / Chapter`, `Marks`, `Topic Weightage`, `Difficulty (Easy / Medium / Hard — EMD)`, and `Book/Board Source`.
   * **Weekly Airflow Incremental Primary-Key Sync:** A **weekly Apache Airflow DAG** incrementally syncs the Google Sheet into the **PostgreSQL Centralized Question Bank** (starting at **3,000+ foundational questions** and growing continuously every week) using **Primary Key upserts** so updates never create duplicates.
   * **Teacher Utility (Exams & Test Series):** Teachers query and filter the verified centralized bank by board/book source, topic weightage, and difficulty to assemble **regular exam papers and test series** rapidly.
2. **EOD Exam Marks Gate & Per-Topic SWOT Calibration:**
   * **EOD Airflow Marks-Submitted Gate:** A daily **EOD Apache Airflow DAG** checks the PostgreSQL test-performance snapshot (`today > yesterday`) to verify whether new exam marks landed, skipping cleanly if no new results exist.
   * **SWOT Classification & 4-Band Selection:** Evaluates each student's submitted topic percentage into four SWOT categories with explicit 10-question **Easy / Medium / Hard (EMD)** distributions:
     * **Threats (`≤ 50%`):** `5 Easy · 5 Medium · 0 Hard` (builds fundamentals without demoralizing)
     * **Areas to Improve (`50% – 70%`):** `3 Easy · 5 Medium · 2 Hard` (bridges conceptual gaps with moderate stretch)
     * **Opportunities (`70% – 90%`):** `2 Easy · 5 Medium · 3 Hard` (pushes strong borderline learners higher)
     * **Strengths (`> 90%`):** `1 Easy · 3 Medium · 6 Hard` (delivers advanced stretch problems)
   * **Fuzzy Chapter Matching (`0.7` Threshold) & 4-Band Topic Papers:** Maps exam chapter names against the **Centralized Question Bank Store** at `≥ 0.70` similarity (with normalized `&`/`and` fallback) and supports 20-question 4-band topic papers (**Foundation Builders `<50%`**, **Growth Seekers `50–70%`**, **Skill Refiners `70–85%`**, **Peak Performers `>85%`**).
3. **Password-Protected PDF Rendering & Google Drive Storage:**
   * **Branded PDF Generation (PDF Layout Engine):** Renders A4 practice papers featuring student name, subject, chapter/topic, topic weightage, total marks, diagonal institute watermark, and Unicode/LaTeX math formatting.
   * **Password Protection & Google Drive Upload:** Secures each student's PDF with **username/password authentication**, uploads it into structured **Google Drive** student/subject/topic folders, and writes the Drive link back to PostgreSQL (**Student Paper Registry**) with deduplication.
4. **Student Dashboard, Authenticated Solving & Allocated Mentor Review:**
   * **Student Dashboard Link:** Students open their dashboard, review topic-wise SWOT ratings, and click the **Google Drive PDF link** for any topic.
   * **Authenticated Solve & Mentor Loop:** Students unlock the PDF using their **username & password**, solve the personalized 10-question paper, check solutions, and **submit the solved copy to their allocated Teacher / Mentor** for feedback and progress tracking.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Book Digitization & QA** | AI-Assisted Book Scanning (OCR/Extraction), Weekly Subject Mentor Verification |
| **Question Bank Control & Sync** | Google Sheets (Tagged Input Sheet), Apache Airflow (Weekly Incremental PK Sync DAG) |
| **Central Database & Marks** | PostgreSQL (PK-Indexed Centralized Question Bank `3,000+` Growing, Student Marks Mart) |
| **EOD Gate, SWOT & Math** | Apache Airflow (EOD Marks Snapshot Gate), Python 3, SQL SWOT Views, Fuzzy Topic Matcher (`0.70`), LaTeX-to-Unicode Parser |
| **Protected PDF & Delivery** | PDF Layout Engine, Password-Protected PDF, Google Drive, Student Dashboard & Teacher Paper Builder |

---

## Achievements & Business Impact

| Business Area | Key Achievement & Institute Benefit |
|---|---|
| **Living, Weekly-Growing Question Bank** | Evolved from a static 3,000-question seed into a **weekly-updated PostgreSQL repository** powered by AI book scanning, mentor verification, and PK-based incremental syncs. |
| **Faster Exam & Test-Series Creation** | Teachers pull pre-verified, tagged **State Board, CBSE, NCERT & famous-book questions** directly for regular exams and test series—eliminating manual book-hunting. |
| **EOD Automation Without Wasted Runs** | Daily EOD Airflow DAG verifies fresh exam marks before generating personalized SWOT papers, while deduplicating existing student papers. |
| **Level-Appropriate Progression** | Explicit 10-Q EMD calibration (`5/5/0` for Threats up to `1/3/6` for Strengths) ensures every student practices at the right difficulty regardless of batch tier. |
| **Authenticated Privacy & Mentor Loop** | Password-protected PDFs on Google Drive keep peer links private and feed completed practice directly back to the student's **allocated Teacher / Mentor**. |

---
*Confidential client implementation anonymized for portfolio & GitHub showcase.*
