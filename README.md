# EdTech Automation, Data Analytics & BI Platform

> **Unified End-to-End EdTech Data, Assessment, Reporting & BI Ecosystem** serving **3,000+ students/year**, faculty, academic/DTP teams, parents, and leadership across **2 coaching institutions (Grades 8–12)**—transforming 15 years of scattered Excel archives and reactive manual workflows into an automated, standardized platform powered by **Python, SQL, PostgreSQL, Apache Airflow, Grafana, and Apache Superset**.

> **Portfolio Disclaimer:** *This repository is an anonymized architectural and professional domain showcase authored using generalized workflows and synthetic/illustrative outputs. No proprietary employer source code, production SQL queries, client identities, or real student records are included.*

---

## 1. Who the Clients Are & Why Automation Was Needed

Both institutions were well-established, popular private coaching centers respected for their **teaching quality and exam handling**. However, across both organizations, skilled faculty and operational teams were spending **30–40 hours/week** on manual spreadsheet stitching, report formatting, and reactive coordination instead of focusing on students and teaching:

| Institution Profile | Academic Scope & Exam Style | Operational Starting Point (Before Automation) | Core Pain Solved |
|---|---|---|---|
| **Institute 1: Foundation Coaching Center**<br>*(Grades 8–10)* | **State Board, CBSE & NCERT** classes and test series.<br>Primarily **handwritten / subjective paper exams**. | **No backend data system.** Purely reactive operations—work started only when a requirement arrived. Handled manually by a printing section, **one DTP operator**, and the academic team. | Replaced ad-hoc scrambles with structured workflows, automated attendance & portal tracking, automated printable PDF packs, and personalized SWOT practice papers. |
| **Institute 2: Competitive Entrance Center**<br>*(Grades 11–12 · IIT-JEE & NEET)* | Primarily **MCQ / OMR-based objective exams** across all JEE/NEET subjects; shifts to **subjective board-prep exams ~3 months before boards**. | Had dedicated academic, planning, and DTP teams—plus **15 years of historical student data stored in local Excel files**. Leadership *knew analytics mattered*, **but did not know how to connect, automate, or visualize it**. | Migrated 15 years of archives + live OMR/LMS/attendance into one PostgreSQL warehouse, cut OMR scoring from days to **~30 min**, and launched role-based BI dashboards. |

> **The Underlying Integration Challenge:** Student performance, attendance, homework, and admissions lived across disconnected systems with no native integration—web-only institute portals without APIs, online LMS/testing tools, scanned OMR sheets, local Excel archives, and biometric/RFID hardware. Because Excel workflows silently introduced copy-paste and column errors (~80% accuracy), leadership lacked a reliable single view of any student across offline, online, and subjective exams.

---

## 2. What We Built (End-to-End Architecture Flow)

![End-to-End EdTech Automation, Analytics & BI Platform](./assets/architecture.gif)

1. **Institute Sources & 15-Year Archives:** Unifies Grades 8–10 portal marks and subjective test records, Grades 11–12 OMR bubble scans and 15-year historical Excel archives, online LMS quizzes/homework, biometric/RFID gate logs, admissions enquiries, and academic configuration sheets.
2. **Automation & Scheduling (`Apache Airflow` + `Python`):** Airflow schedules recurring syncs, incremental checks, and quality gates. Python pipelines collect, clean, standardize, score OMR sheets, reconcile 3-source attendance, and generate printable PDFs.
3. **Central Warehouse (`PostgreSQL` + `SQL`):** Stores unified historical and live student records in one central PostgreSQL database (`70+` tables, `15+` analytical views/MVs). Standardized SQL layers compute ranks, percentiles, difficulty-adjusted cutoffs, chapter priorities, cohort bands, and pre-report validation checks.
4. **Role-Based BI, PDF Reports & Alerts (`Grafana`, `Apache Superset`, Drive PDFs, `Slack` & `Email`):** Delivers role-scoped dashboards (`95+` KPIs across 6 Grafana views + Superset analytics), print-ready scorecards, personalized SWOT practice papers, 1-hour biometric safety alerts, and 9 AM / 2 PM daily leadership MIS.
5. **Institute Outcomes:** Students and parents gain clarity in minutes; faculty walk into classes with instant weak-topic insights; leadership tracks live and Year-over-Year (YoY) performance through **automated recurring workflows and standardized reporting**.

---

## 3. Overall Benefits to the Organizations

| Impact Pillar | Before Automation | After Unified Platform |
|---|---|---|
| **Scale & History** | 15 years of local Excel files + disconnected live tools | **3,000+ students/year** + **15-yr archive** unified in **PostgreSQL** |
| **Manual Effort Saved** | **30–40 hrs/week** spent manually stitching Excel & MIS | **~85% manual effort reduced** via **automated recurring workflows** |
| **Exam & Print Speed** | **1–2 days** (up to 10+ days full collation) for OMR & PDFs | **~30 minutes** post-scan / metadata update to Drive & faculty outputs |
| **Accuracy & Trust** | **~80% accuracy** from manual copy-paste & column mismatches | **99%+ consistency** enforced by automated pre-report quality gates |
| **Teaching & Academic Focus** | **~1 month lag** to spot weak chapters or struggling cohorts | **Same-week intervention** with chapter priorities, SWOT papers & PTM BI |
| **Staff & Parent Adoption** | Ad-hoc DTP scrambles & complex BI logins for families | Familiar Sheet/Drive controls for DTP; **5-min weekly portal** & **1-hr safety alerts** |

---

## 4. My Role, Technical Stack & Delivery Leadership

- **Data Engineering & Orchestration:** Built automated **Python + Apache Airflow** pipelines unifying 7 disconnected sources and 15 years of archives into **PostgreSQL** with incremental upserts, lag monitoring, and pre-report schema/data QA gates.
- **Assessment, Attendance & Reporting Automation:** Built same-day OMR scoring (`~30 min`), 3-source attendance reconciliation (`15-min` cadence + `1-hr` alerts), automated printable PDF scorecards, and SWOT personalized practice-paper generation.
- **Analytics Engineering & Role-Based BI:** Translated stakeholder discovery into **95+ standardized KPIs** across **6 role-aware Grafana dashboards**, **Apache Superset** views, a mobile-ready **Student & Parent Portal**, and **9 AM / 2 PM admissions MIS**.
- **Non-Tech Enablement & AI R&D:** Trained DTP operators and academic coordinators on simple Sheet/Drive triggers, and led pre-investment R&D evaluations for **Edge Vision-AI** and **AI-OCR** subjective grading.

| Layer | Standard Technologies Used | Role in Ecosystem |
|---|---|---|
| **Data Processing & Automation** | **Python**, **SQL** | Multi-source ingestion, cleaning, OMR scoring, attendance reconciliation, SWOT paper generation & PDF rendering |
| **Orchestration & Scheduling** | **Apache Airflow** | Scheduled DAG execution, incremental sync triggers, failure alerts & pre-report quality gating |
| **Central Data Warehouse** | **PostgreSQL** | Unified 15-year historical + live student warehouse, analytical SQL views & validation checkpoints |
| **BI & Visual Analytics** | **Grafana**, **Apache Superset** | Role-scoped live dashboards for Students/Parents, Faculty, HODs, Admissions & Executive Leadership |
| **Collaboration & Delivery** | **Google Drive & Sheets**, **Slack & Email** | Metadata/print control sheets, organized PDF delivery folders, daily MIS digests & internal QA alerts |
| **Active AI R&D Stack** | **Edge Vision-AI**, **AI-OCR / Vision-LLM** | Feasibility studies for anonymized classroom engagement signals and handwritten theory-paper grading |

---

## 5. Quick Navigation (Problems Solved → Modules in Flow Order)

### Delivered Production Systems (`01` – `09`)
| Flow | # | Module | Problem Solved | Key Outcome |
|---|---|---|---|---|
| **Ingestion** | **01** | [Multi-Source Student Data ETL](./01_multi_source_student_etl_platform/README.md) | 7 disconnected sources & 15-yr Excel silos (~80% accuracy) | Automated Python/Airflow sync; 70+ PostgreSQL tables; lag & Slack DQ |
| **Scoring** | **02** | [Automated OMR Evaluation Engine](./02_automated_omr_evaluation_engine/README.md) | Multi-day OMR checking & ranking delays | ~30-min Drive scoring; standardized BONUS/CANCELLED/BLANK |
| **Operations** | **03** | [3-Source Attendance Reconciliation](./03_iot_rfid_attendance_reconciliation/README.md) | Gate/class mismatches & proxy blind spots | 15-min sync; 1-hr safety alerts; verified absentee call lists |
| **Quality Gate** | **04** | [Pre-Report DQ Checkpoints & Gate](./04_automated_dq_checkpoints_and_alerts/README.md) | Silent schema/data drift before reports | 15-min PostgreSQL checks; Slack QA; Green Signal gate |
| **Print Output** | **05** | [Automated PDF Scoresheet Suite](./05_automated_pdf_scoresheet_reporting/README.md) | 2–3 days manual hardcopy report formatting | ~30-min Sheet-driven TPR/TBR/MSR PDFs to Drive for DTP |
| **Role BI** | **06** | [Unified EdTech Decision BI](./06_unified_edtech_bi_dashboards/README.md) | ~1-month lag on chapter, PTM, faculty & expansion insights | 6 role-aware Grafana suites + reading guides; same-week action & objective planning |
| **Families** | **07** | [Student & Parent Analytics Portal](./07_student_parent_analytics_portal/README.md) | BI login friction for parents & students | Mobile/web portal, 500-pt habit meter & 1-click PDFs |
| **Practice** | **08** | [Centralized Q-Bank & SWOT Paper Generator](./08_centralized_question_bank_and_swot_papers/README.md) | Generic worksheets & manual book hunting | 3,000+ DTP seed + ~50 Qs/subj/wk mid-week PK sync for exams, HW & SWOT PDFs |
| **Growth** | **09** | [Marketing & Admissions Funnel BI](./09_marketing_admissions_funnel_analytics/README.md) | Untracked walk-ins, calling & catchment ROI | Dual-approval CRM; 15-school geomap; 9 AM / 2 PM MIS |

### Active AI R&D Case Studies (`10` – `11`, Future Capabilities)
| Flow | # | Case Study | Problem Explored | Target Outcome |
|---|---|---|---|---|
| **R&D · Classroom** | **10** | [Classroom Vision-AI Engagement](./10_rd_classroom_ai_behavior_monitoring/README.md) | Shy students hide confusion mid-lecture | Edge-only 15-min attention cues; no raw video stored |
| **R&D · Grading** | **11** | [AI-OCR Subjective Paper Grading](./11_rd_ai_ocr_subjective_paper_grading/README.md) | Handwritten theory papers take 4+ days | POC + vendor scorecard targeting <12 hrs with `<0.85` teacher gate |

---

## 6. On-Page Project Highlights (Quick Visual & Impact Tour)

> **Busy reviewer?** Each section below summarizes **Problem → Solution → Outcome** right on this page, with expandable flow GIFs and anonymized previews—click any module title for its full technical README.

### 1. [Multi-Source Student Data ETL & Monitoring](./01_multi_source_student_etl_platform/README.md)
* **Problem:** 7 disconnected academic sources (ERP/CRM portal, Drive OMR dumps, Sheets configs, LMS API, RFID/IoT) required 30–40 hrs/week of manual Excel stitching at ~80% accuracy.
* **What I Built:** Modular Python connectors orchestrated by Apache Airflow into **70+ PostgreSQL tables** and **15+ Views/MVs**, guarded by Grafana lag monitoring and Slack/email DQ validation.
* **Outcome:** Reduced manual source dependency, raised data consistency to **99%+**, and unified 15-year historical + live records in PostgreSQL.
<details><summary>Preview Animated Flow (01)</summary>

![Executive Overview](./01_multi_source_student_etl_platform/portfolio_overview.gif)
![Multi-Source ETL Architecture](./01_multi_source_student_etl_platform/architecture.gif)
</details>

### 2. [Automated OMR Evaluation Engine](./02_automated_omr_evaluation_engine/README.md)
* **Problem:** Grades 11–12 OMR bubble-sheet scoring, negative marking, `BONUS`/`CANCELLED` adjustments, and ranking delayed result sharing by 1–2 days (and up to 10+ days for full ranked collation).
* **What I Built:** 15-minute Airflow Drive metadata sync + Python OMR scoring engine pushing evaluated rows to PostgreSQL while exporting formatted result sheets to Google Drive and alerting DTP.
* **Outcome:** Cut post-scan result delivery to **~30 minutes** so faculty walk into paper-solving classes with immediate weak-question metrics.
<details><summary>Preview Animated Flow (02)</summary>

![Executive Overview](./02_automated_omr_evaluation_engine/portfolio_overview.gif)
![Automated OMR Evaluation Architecture](./02_automated_omr_evaluation_engine/architecture.gif)
</details>

### 3. [3-Source Attendance Reconciliation & Alerting](./03_iot_rfid_attendance_reconciliation/README.md)
* **Problem:** Biometric/RFID gate swipes, faculty lecture sheets, and mentor leave registers lived separately—hiding bunking, proxy attendance, and uninformed absences.
* **What I Built:** 15-minute Python + PostgreSQL reconciliation engine cross-validating all 3 sources and driving automated 1-hour biometric alerts, 2× daily mentor validation, and EOD parent digests.
* **Outcome:** Automated parent safety notifications and gave the calling team a clean, verified absentee-only list.
<details><summary>Preview Animated Flow (03)</summary>

![Executive Overview](./03_iot_rfid_attendance_reconciliation/portfolio_overview.gif)
![Attendance Reconciliation Architecture](./03_iot_rfid_attendance_reconciliation/architecture.gif)
</details>

### 4. [Pre-Report PostgreSQL Checkpoints & Green Signal Gate](./04_automated_dq_checkpoints_and_alerts/README.md)
* **Problem:** Without automated pre-report checks, duplicate keys, sync lag, or mismatched view counts could silently propagate into executive MIS and parent scorecards.
* **What I Built:** 15-minute Python schema, freshness, and cross-layer reconciliation checkpoints posting Slack QA alerts (`#pipeline-qa-alerts`) on failure and emitting a DAG **GREEN Signal** on pass.
* **Outcome:** Prevented unvalidated numbers from reaching downstream reports and accelerated Data Team RCA.
<details><summary>Preview Animated Flow (04)</summary>

![Executive Overview](./04_automated_dq_checkpoints_and_alerts/portfolio_overview.gif)
![Data Quality Gate Architecture](./04_automated_dq_checkpoints_and_alerts/architecture.gif)
</details>

### 5. [Automated PDF Scoresheet, TBR, TPR & MSR Suite](./05_automated_pdf_scoresheet_reporting/README.md)
* **Problem:** Formatting physical hardcopy reports (TPR up to 8 tests, TBR, MSR) for weekly and 15-day parent/student review sessions took 2 staff members 2–3 days.
* **What I Built:** Google-Sheet-controlled Airflow + Python PDF pipeline reading directly from the unified PostgreSQL performance mart, saving print-ready PDFs to Drive and emailing DTP.
* **Outcome:** Cut turnaround from **2–3 days to ~30 minutes** while keeping printed handouts consistent with live BI dashboards.
<details><summary>Preview Animated Flow & Sample TBR Report (05)</summary>

![Executive Overview](./05_automated_pdf_scoresheet_reporting/portfolio_overview.gif)
![Automated PDF Suite Architecture](./05_automated_pdf_scoresheet_reporting/architecture.gif)
![Sample TBR Report](./05_automated_pdf_scoresheet_reporting/sample_tbr.png)
</details>

### 6. [Unified EdTech Analytics & Decision Dashboards (Grafana)](./06_unified_edtech_bi_dashboards/README.md)
* **Problem:** Stakeholders lacked role-specific insights—causing ~1-month lag to spot weak chapters, unstructured PTM meetings, manual post-exam question tallying, subjective faculty appraisals, and guesswork in school/centre expansion.
* **What I Built:** **6 role-aware Grafana decision dashboards** on PostgreSQL (**95+ KPIs** + embedded *"How to Read & Decide"* guides): (1) **Student & Parent PTM 360°** (YoY `8th→10th`, 4-source attendance, HW, SWOT & DESC PTM meeting history), (2) **Faculty Test & Question Analytics** (7-Tier Cutoff Ruler, Batch Box Plots, Q01–Q30 EMD map & 7 diagnostic tables), (3) **Subject & Chapter Priority** (Batch × Topic heatmap, extra-lecture plan & topic-shortlisted cohorts), (4) **Segmentation, Prediction & Retention** (post-Diwali lock-in, Board/IIT prediction & external Test-Series conversion), (5) **Faculty Appraisal & Schedule** (`MoM Δ`, Start-vs-Current batch uplift, punctuality & extra lectures), and (6) **Executive Growth & Planning** (school outreach goals, channel ROI, admission pacing & 3-centre capacity).
* **Outcome:** Cut chapter remediation lag from **~1 month to the same week**, standardized PTM & paper-solving reviews, and aligned appraisals, retention, and next-year seat planning with data.
<details><summary>Preview Animated Flow & All 6 Anonymized BI Dashboards (06)</summary>

![Executive Overview](./06_unified_edtech_bi_dashboards/portfolio_overview.gif)
![Unified BI Architecture](./06_unified_edtech_bi_dashboards/architecture.gif)
![01 Student & Parent PTM 360 Report Card](./06_unified_edtech_bi_dashboards/assets/dashboard_01_student_parent_ptm.png)
![02 Faculty Test Performance & Question Analytics](./06_unified_edtech_bi_dashboards/assets/dashboard_02_faculty_test_performance.png)
![03 Subject & Chapter Priority Dashboard](./06_unified_edtech_bi_dashboards/assets/dashboard_03_academic_subject_chapter_bands.png)
![04 Student Segmentation, Prediction & Retention](./06_unified_edtech_bi_dashboards/assets/dashboard_04_student_segmentation_cohorts.png)
![05 Faculty Feedback, Batch Uplift & Appraisal](./06_unified_edtech_bi_dashboards/assets/dashboard_05_faculty_feedback_workload.png)
![06 Executive Growth, Catchment & Planning](./06_unified_edtech_bi_dashboards/assets/dashboard_06_executive_catchment_overview.png)
</details>

### 7. [Student & Parent Analytics Portal + Diagnostic PDFs](./07_student_parent_analytics_portal/README.md)
* **Problem:** Raw BI logins and multi-filter charts overwhelmed students and parents, delaying weekly academic follow-up at home.
* **What I Built:** Branded Android/iOS web portal with per-student login, 500-point habit gamification, dual-ring attendance, homework deadline popups, subject SWOT, and 1-click downloadable 7-KPI & 9-chapter diagnostic PDFs.
* **Outcome:** Enabled **5-minute weekly parent check-ins** and clear subtopic study roadmaps.
<details><summary>Preview Animated Flow, Portal UI & Diagnostic PDF (07)</summary>

![Executive Overview](./07_student_parent_analytics_portal/portfolio_overview.gif)
![Student Portal Architecture](./07_student_parent_analytics_portal/architecture.gif)
![Student Portal Login and Dashboard](./07_student_parent_analytics_portal/portal_login_and_dashboard.png)
![7-KPI Diagnostic Assessment Report](./07_student_parent_analytics_portal/sample_assessment_report.png)
</details>

### 8. [Centralized Question Bank & SWOT-Based Question Paper Generator](./08_centralized_question_bank_and_swot_papers/README.md)
* **Problem:** Teachers manually searched board textbooks and reference books to build exams, test series, and homework, while students practiced from identical generic worksheets regardless of topic strength.
* **What I Built:** A **Centralized PostgreSQL Question Bank** seeded via a **1-time DTP + AI board-book scan Excel dump (`3,000+` base questions)** and expanded weekly by **allocated Subject Mentors** researching new patterns on ongoing chapters inside a **pre-validated, HOD-governed Google Sheet** synced **mid-week via Airflow PK upserts (~50 Qs/subject/week)**—powering **Exams, Test Series, Faculty Homework, and EOD SWOT Practice PDFs**.
* **Outcome:** Streamlined exam, test-series, and homework creation while automating personalized, difficulty-calibrated practice papers across every exam cycle.
<details><summary>Preview Animated Flow (08)</summary>

![Executive Overview](./08_centralized_question_bank_and_swot_papers/portfolio_overview.gif)
![Centralized Question Bank and SWOT Paper Generator Architecture](./08_centralized_question_bank_and_swot_papers/architecture.gif)
</details>

### 9. [Marketing & Admissions Funnel Analytics](./09_marketing_admissions_funnel_analytics/README.md)
* **Problem:** Walk-ins, school outcalling, and fee balances lived in spreadsheets/WhatsApp with no Year-over-Year pacing or feeder-school ROI visibility.
* **What I Built:** Dual-approval CRM funnel, GCP geocoding across ~15 feeder schools, a 2-page live Grafana suite (`Last 1 Hr`), and automated **9:00 AM / 2:00 PM daily executive MIS**.
* **Outcome:** Honest 1-count admission tracking, proactive seat/fee visibility, and geo-targeted outreach.
<details><summary>Preview Animated Flow, Funnel Dashboard & Daily MIS (09)</summary>

![Executive Overview](./09_marketing_admissions_funnel_analytics/portfolio_overview.gif)
![Admissions Funnel Architecture](./09_marketing_admissions_funnel_analytics/architecture.gif)
![Admissions Overview Dashboard](./09_marketing_admissions_funnel_analytics/dashboard_overview.png)
![Daily 1-Page Executive MIS](./09_marketing_admissions_funnel_analytics/mis_report_sample.png)
</details>

### 10. [R&D: Classroom AI Camera Behavior & Engagement](./10_rd_classroom_ai_behavior_monitoring/README.md)
* **Problem:** Exam scores lag behind classroom confusion, and shy students rarely raise their hands in 40–60 student batches.
* **R&D Scope:** Privacy-first Edge Vision-AI architecture computing 15-minute batch comprehension cues and wearable faculty haptic prompts with no raw video saved.
<details><summary>Preview R&D Animated Flow (10)</summary>

![Executive Overview](./10_rd_classroom_ai_behavior_monitoring/portfolio_overview.gif)
![Classroom AI R&D Architecture](./10_rd_classroom_ai_behavior_monitoring/architecture.gif)
</details>

### 11. [R&D: AI-OCR Subjective Paper Checking & Grading](./11_rd_ai_ocr_subjective_paper_grading/README.md)
* **Problem:** Grades 8–10 handwritten theory papers take 4+ days to evaluate and compile.
* **R&D Scope:** Working Mistral OCR + Pixtral POC, diagram extraction, point-wise rubric JSON schemas, 6 documented production blockers, and a `<0.85` confidence teacher review gate targeting `<12 hrs`.
<details><summary>Preview R&D Animated Flow (11)</summary>

![Executive Overview](./11_rd_ai_ocr_subjective_paper_grading/portfolio_overview.gif)
![AI-OCR Grading R&D Architecture](./11_rd_ai_ocr_subjective_paper_grading/architecture.gif)
</details>

---

## 7. Repository Schema

```text
EdTech/
├── README.md                          # Unified EdTech Ecosystem Home Page
├── assets/architecture.gif            # End-to-End Platform Architecture GIF
├── EDTECH_PROBLEM_STATEMENTS_AND_RD.md
├── 01_multi_source_student_etl_platform/       # README.md + portfolio_overview.gif + architecture.gif
├── 02_automated_omr_evaluation_engine/         # README.md + portfolio_overview.gif + architecture.gif
├── 03_iot_rfid_attendance_reconciliation/      # README.md + portfolio_overview.gif + architecture.gif
├── 04_automated_dq_checkpoints_and_alerts/     # README.md + portfolio_overview.gif + architecture.gif
├── 05_automated_pdf_scoresheet_reporting/      # README.md + portfolio_overview.gif + architecture.gif + sample_*.png
├── 06_unified_edtech_bi_dashboards/            # README.md + portfolio_overview.gif + architecture.gif + assets/dashboard_01..06.png
├── 07_student_parent_analytics_portal/         # README.md + portfolio_overview.gif + architecture.gif + portal/report PNGs
├── 08_centralized_question_bank_and_swot_papers/   # README.md + portfolio_overview.gif + architecture.gif
├── 09_marketing_admissions_funnel_analytics/   # README.md + portfolio_overview.gif + architecture.gif + dashboard/MIS PNGs
├── 10_rd_classroom_ai_behavior_monitoring/     # README.md + portfolio_overview.gif + architecture.gif  [R&D]
└── 11_rd_ai_ocr_subjective_paper_grading/      # README.md + portfolio_overview.gif + architecture.gif  [R&D]
```

---
*Documentation & Architecture Diagrams © 2026 Shashank Surwase. Shared for portfolio review only.*
