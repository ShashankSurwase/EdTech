# SWOT-Based Personalized Question Paper Generator

> Automated topic-wise SWOT analytics and personalized practice-paper pipeline pulling from a **~3,000-question PostgreSQL question bank (State Board & NCERT)**, running **every EOD via Apache Airflow** when exam marks are submitted, and delivering **password-protected 10-question PDFs on Google Drive** linked directly inside the **Student Dashboard** for mentor-reviewed submission.

**Problem & Objective:** Across an active coaching cohort (part of a **3,000+ students/year** ecosystem), every learner previously practiced from the same generic worksheet—strong students wasted time on mastered chapters while struggling students lacked foundational reinforcement on their gaps. After every topic exam, students earn a percentage score for that chapter. The objective was to build an automated **EOD Airflow pipeline** that checks whether new exam marks were submitted, derives each student's **per-topic SWOT profile**, matches weak/strong topics against a **~3,000-question PostgreSQL question bank** (tagged with topic, subject, marks, weightage, and difficulty), generates **password-protected 10-question PDFs**, stores them on **Google Drive**, and surfaces direct links on the **Final Student Dashboard** so students authenticate, solve, and submit their copy to their **allocated Teacher / Mentor**.

---

## Impact Snapshot

| Metric | Outcome |
|---|---|
| **~3,000 Tagged Questions** | State Board & NCERT bank in PostgreSQL (`Topic, Subject, Marks, Weightage, EMD`) |
| **EOD Airflow Marks Gate** | Runs every EOD; generates papers only when new test marks are submitted |
| **4 SWOT Tiers (10 Qs/Topic)** | `Threats (≤50%: 5E/5M/0H)` · `ATI (50–70%: 3E/5M/2H)` · `Opportunities (70–90%: 2E/5M/3H)` · `Strengths (>90%: 1E/3M/6H)` |
| **0.7 Fuzzy Match Gate** | Fuzzy string similarity bridges exam chapter names to question-bank topics |
| **Password-Protected G-Drive PDF** | Dashboard link opens authenticated PDF on Google Drive for allocated mentor review |

**Keywords:** `Python 3` `PostgreSQL` `SWOT Analytics` `Fuzzy Matching` `PDF Engine` `Password-Protected PDF` `Google Drive` `Apache Airflow` `Student Dashboard`

---

## System Architecture Flow

![SWOT-Based Personalized Question Paper Generator Flow](architecture.gif)

### 4-Stage End-to-End Flow

1. **PostgreSQL Question Bank (~3,000 Questions) & EOD Exam Marks Gate:**
   * **Tagged PostgreSQL Question Bank:** Stores **~3,000 synced questions** across all subjects sourced from **State Board and NCERT textbooks**, with complete metadata tagging per question: `Subject`, `Topic / Chapter`, `Marks`, `Topic Weightage`, and `Difficulty Level (Easy / Medium / Hard — EMD)`.
   * **EOD Airflow DAG & Marks-Submitted Gate:** An **Apache Airflow DAG** runs **every EOD (End of Day)** after exams, checks the PostgreSQL test-performance snapshot (`today > yesterday`) to verify whether new exam marks were submitted, and short-circuits cleanly if no new results landed.
2. **Per-Topic SWOT Classification, Fuzzy Matching & 4-Band Selection:**
   * **SWOT Threshold Classification:** Evaluates each student's submitted topic exam percentage (`test_percentage`) into four SWOT categories with explicit 10-question **Easy / Medium / Hard (EMD)** distributions:
     * **Threats (`≤ 50%`):** `5 Easy · 5 Medium · 0 Hard` (builds fundamentals without demoralizing)
     * **Areas to Improve (`50% – 70%`):** `3 Easy · 5 Medium · 2 Hard` (bridges conceptual gaps with moderate stretch)
     * **Opportunities (`70% – 90%`):** `2 Easy · 5 Medium · 3 Hard` (pushes strong borderline learners higher)
     * **Strengths (`> 90%`):** `1 Easy · 3 Medium · 6 Hard` (delivers advanced stretch problems)
   * **Fuzzy Chapter Matching (`0.7` Threshold):** A fuzzy topic-matching module maps exam chapter names against the PostgreSQL **Question Bank Store** topics at `≥ 0.70` similarity (with normalized `&`/`and` partial-match fallback), preventing silent lookup drops.
   * **4-Band Academic Topic Papers:** Separately groups students per topic into four academic bands (**Foundation Builders `<50%`**, **Growth Seekers `50–70%`**, **Skill Refiners `70–85%`**, **Peak Performers `>85%`**) and supports **20-question topic papers** per band (`10/8/2`, `6/10/4`, `4/10/6`, `2/6/12` — **80 questions/topic**).
3. **Password-Protected PDF Rendering & Google Drive Storage:**
   * **Branded PDF Generation (PDF Layout Engine):** Renders A4 practice papers featuring student name, subject, chapter/topic, topic weightage, total marks, diagonal institute watermark, and Unicode/LaTeX math formatting.
   * **Password Protection & Google Drive Upload:** Secures each student's generated PDF with **username/password authentication**, uploads it into structured **Google Drive** student/subject/topic folders, and writes the direct Google Drive link back to PostgreSQL (**Student Paper Registry**) with existing-paper deduplication.
4. **Final Student Dashboard, Authenticated Solving & Allocated Mentor Review:**
   * **Final Dashboard Link:** Students open their **Final Student Dashboard**, inspect their topic-wise SWOT breakdown, and click the **Google Drive PDF link** for any topic.
   * **Authenticated Solve & Mentor Submission:** Students unlock the PDF using their **username & password**, solve the personalized 10-question practice paper, check their solutions, and **submit the solved copy to their allocated Teacher / Mentor**—whose review and feedback feed into ongoing academic progress and future SWOT runs.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Question Bank & Marks DB** | PostgreSQL (Question Bank Store ~3,000 State Board & NCERT tagged questions, Student Marks Mart) |
| **Orchestration & EOD Gate** | Apache Airflow (Airflow EOD Sync DAG + Row-Count Snapshot Gate) |
| **SWOT & Fuzzy Matching** | Python 3, SQL SWOT Views, Fuzzy Topic Matcher (`0.70` threshold) |
| **Question Selection & Math** | EMD Selection Module, LaTeX-to-Unicode Math Parser |
| **Protected PDF & Delivery** | PDF Layout Engine, Password-Protected PDF, Google Drive, Student Dashboard |

---

## Achievements & Business Impact

| Business Area | Key Achievement & Company Benefit |
|---|---|
| **Personalized Practice From ~3K Q-Bank** | Turned **~3,000 State Board & NCERT** tagged questions into **hundreds of unique, topic-calibrated PDFs** per test cycle with automated selection. |
| **EOD Automation Without Wasted Runs** | Daily EOD Airflow DAG automatically checks if exam marks are submitted—generating papers only when fresh test results exist. |
| **Level-Appropriate Progression** | Explicit 10-Q EMD calibration (`5/5/0` for Threats up to `1/3/6` for Strengths) ensures every student practices at the right difficulty regardless of batch tier. |
| **Authenticated Privacy on Google Drive** | Username/password-protected PDFs stored on Google Drive and linked inside the Student Dashboard prevent unauthorized peer access. |
| **Closed-Loop Mentor Accountability** | Students solve and submit completed papers directly to their **allocated Teacher / Mentor**, turning analytics into guided action. |

---
*Confidential client implementation anonymized for portfolio & GitHub showcase.*
