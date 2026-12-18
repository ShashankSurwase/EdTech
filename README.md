# EdTech Data Engineering, BI & Automation Portfolio

> **End-to-End EdTech Data, Assessment, Reporting & BI Ecosystem** built for K–12 & competitive entrance coaching institutions (**3,000+ students/year**, faculty, academic/DTP teams, parents, and leadership across 2 coaching institutes)—unifying **15 years of historical archives and live operations** into **PostgreSQL**, **Python**, **Apache Airflow**, **Grafana**, and **Apache Superset**.

> **Portfolio Disclaimer:** *This repository is an anonymized architectural and professional domain showcase authored using generalized workflows and synthetic/illustrative outputs. No proprietary employer source code, production SQL queries, client identities, or real student records are included.*

---

## Executive Summary & Institutional Background

Both coaching institutions were respected for strong teaching quality and exam execution—yet educators and operations teams spent **30–40 hours/week** manually stitching Excel spreadsheets and coordinating reports instead of focusing on students:

- **Grades 8–10 Foundation Center (State Board, CBSE & NCERT):** Focused on handwritten subjective papers with no backend data system—operating reactively through one DTP operator, a printing section, and an academic team.
- **Grades 11–12 Competitive Entrance Center (IIT-JEE & NEET):** Focused on OMR/MCQ exams (shifting to subjective prep ~3 months before boards) with academic, planning, and DTP teams plus **15 years of historical student data stored in local Excel files**, without automated analytics or dashboards.

| Impact Pillar | Before Automation | After Unified Platform |
|---|---|---|
| **Scale & History** | 15 years of local Excel files + disconnected live tools | **3,000+ students/year** + **15-yr archive** unified in **PostgreSQL** |
| **Operations Effort** | **30–40 hrs/week** of manual Excel & MIS compilation | **~85% manual effort reduced** via **automated recurring workflows** |
| **Result Speed** | **1–2 days** (up to 10+ days full collation) for OMR & print packs | **~30 minutes** post-scan / metadata update to Drive & faculty outputs |
| **Data Consistency** | **~80% accuracy** from manual copy-paste & column mismatches | **99%+ consistency** enforced by automated pre-report quality gates |
| **Academic Action** | **~1 month lag** to spot weak chapters or struggling cohorts | **Same-week action** with chapter priorities, SWOT papers & PTM BI |

---

## End-to-End Architecture Flow

![End-to-End EdTech Automation, Analytics & BI Platform](./00_edtech_analytics_platform_overview/architecture.gif)

- **Full Ecosystem Deep-Dive:** [00 · EdTech Platform Overview (Background, Problem Matrix & Unified Benefits)](./00_edtech_analytics_platform_overview/README.md)

---

## My Role & Individual Technical Contributions

Owned the end-to-end data engineering, analytics modeling, automation, and BI rollout across both coaching institutions:

- **Data Engineering & Orchestration:** Designed automated **Python + Apache Airflow** ingestion across disconnected web portals, REST APIs, Google Drive/Sheets, and biometric/RFID logs into a unified **PostgreSQL** warehouse (`70+` tables, `15+` analytical views/MVs).
- **Assessment, Attendance & Reporting Automation:** Built same-day OMR evaluation pipelines (`~30 min`), 3-source attendance reconciliation (`15-min` cadence + `1-hr` alerts), pre-report **PostgreSQL data-quality gates**, and automated printable PDF & SWOT practice-paper generation.
- **Analytics Engineering & Role-Based BI:** Translated stakeholder discovery into **95+ standardized KPIs** across **6 role-aware Grafana dashboards**, **Apache Superset** analytics, a mobile-ready **Student & Parent Portal**, and **9 AM / 2 PM admissions MIS**.
- **Process Enablement & AI R&D:** Trained non-technical DTP and academic teams on simple Sheet/Drive controls, and led pre-investment feasibility studies for **Edge Vision-AI** and **AI-OCR** subjective grading.

---

## Quick Navigation (Problems Solved → Modules in Flow Order)

### Delivered Production Systems (`01` – `09`)
| Flow | # | Module | Problem Solved | Key Outcome |
|---|---|---|---|---|
| **Overview** | **00** | [Platform Overview](./00_edtech_analytics_platform_overview/README.md) | 15-yr Excel silos & reactive manual ops | 3,000+ students/yr unified in PostgreSQL; 30–40 hrs/wk saved |
| **Ingestion** | **01** | [Multi-Source Student Data ETL](./01_multi_source_student_etl_platform/README.md) | 7 disconnected sources at ~80% accuracy | Automated Python/Airflow sync; 70+ tables; lag & Slack DQ |
| **Scoring** | **02** | [Automated OMR Evaluation Engine](./02_automated_omr_evaluation_engine/README.md) | Multi-day OMR checking & ranking delays | ~30-min Drive scoring; standardized BONUS/CANCELLED/BLANK |
| **Operations** | **03** | [3-Source Attendance Reconciliation](./03_iot_rfid_attendance_reconciliation/README.md) | Gate/class mismatches & proxy blind spots | 15-min sync; 1-hr safety alerts; verified absentee call lists |
| **Quality Gate** | **04** | [Pre-Report DQ Checkpoints & Gate](./04_automated_dq_checkpoints_and_alerts/README.md) | Silent schema/data drift before reports | 15-min PostgreSQL checks; Slack QA; Green Signal gate |
| **Print Output** | **05** | [Automated PDF Scoresheet Suite](./05_automated_pdf_scoresheet_reporting/README.md) | 2–3 days manual hardcopy report formatting | ~30-min Sheet-driven TPR/TBR/MSR PDFs to Drive for DTP |
| **Role BI** | **06** | [Unified EdTech Decision BI](./06_unified_edtech_bi_dashboards/README.md) | ~1-month lag on chapter & faculty insights | 6 role-aware Grafana suites; 95+ KPIs; same-week action |
| **Families** | **07** | [Student & Parent Analytics Portal](./07_student_parent_analytics_portal/README.md) | BI login friction for parents & students | Mobile/web portal, 500-pt habit meter & 1-click PDFs |
| **Practice** | **08** | [SWOT Question Paper Generator](./08_swot_personalized_question_papers/README.md) | Generic one-size-fits-all worksheets | ~3K Q-Bank; EOD Airflow gate; protected Drive practice PDFs |
| **Growth** | **09** | [Marketing & Admissions Funnel BI](./09_marketing_admissions_funnel_analytics/README.md) | Untracked walk-ins, calling & catchment ROI | Dual-approval CRM; 15-school geomap; 9 AM / 2 PM MIS |

### Active AI R&D Case Studies (`10` – `11`, Future Capabilities)
| Flow | # | Case Study | Problem Explored | Target Outcome |
|---|---|---|---|---|
| **R&D · Classroom** | **10** | [Classroom Vision-AI Engagement](./10_rd_classroom_ai_behavior_monitoring/README.md) | Shy students hide confusion mid-lecture | Edge-only 15-min attention cues; no raw video stored |
| **R&D · Grading** | **11** | [AI-OCR Subjective Paper Grading](./11_rd_ai_ocr_subjective_paper_grading/README.md) | Handwritten theory papers take 4+ days | POC + vendor scorecard targeting <12 hrs with `<0.85` teacher gate |

---

## On-Page Project Highlights (Quick Visual & Impact Tour)

> **Busy reviewer?** Every project below summarizes **Problem → Solution → Outcome** right on this page, with expandable architecture diagrams and anonymized UI/report previews—click any module title for its full technical README.

### 1. [Multi-Source Student Data ETL & Monitoring](./01_multi_source_student_etl_platform/README.md)
* **Problem:** 7 disconnected academic sources (ERP/CRM portal, Drive OMR dumps, Sheets configs, LMS API, RFID/IoT) required 30–40 hrs/week of manual Excel stitching at ~80% accuracy.
* **What I Built:** Modular Python connectors orchestrated by Apache Airflow into **70+ PostgreSQL tables** and **15+ Views/MVs**, guarded by Grafana lag monitoring and Slack/email DQ validation.
* **Outcome:** Reduced manual source dependency, raised data consistency to **99%+**, and created one historical + live PostgreSQL source of truth.
<details><summary>Preview Architecture Diagram (01)</summary>

![Multi-Source ETL Architecture](./01_multi_source_student_etl_platform/architecture.png)
</details>

### 2. [Automated OMR Evaluation Engine](./02_automated_omr_evaluation_engine/README.md)
* **Problem:** Grades 11–12 OMR bubble-sheet scoring, negative marking, `BONUS`/`CANCELLED` adjustments, and ranking delayed result sharing by 1–2 days (and up to 10+ days for full ranked collation).
* **What I Built:** 15-minute Airflow Drive metadata sync + Python OMR scoring engine pushing evaluated rows to PostgreSQL while exporting formatted result sheets to Google Drive and alerting DTP.
* **Outcome:** Cut post-scan result delivery to **~30 minutes** so faculty walk into paper-solving classes with immediate weak-question metrics.
<details><summary>Preview Architecture Diagram (02)</summary>

![Automated OMR Evaluation Architecture](./02_automated_omr_evaluation_engine/architecture.png)
</details>

### 3. [3-Source Attendance Reconciliation & Alerting](./03_iot_rfid_attendance_reconciliation/README.md)
* **Problem:** Biometric/RFID gate swipes, faculty lecture sheets, and mentor leave registers lived separately—hiding bunking, proxy attendance, and uninformed absences.
* **What I Built:** 15-minute Python + PostgreSQL reconciliation engine cross-validating all 3 sources and driving automated 1-hour biometric alerts, 2× daily mentor validation, and EOD parent digests.
* **Outcome:** Automated parent safety notifications and gave the calling team a clean, verified absentee-only list.
<details><summary>Preview Architecture Diagram (03)</summary>

![Attendance Reconciliation Architecture](./03_iot_rfid_attendance_reconciliation/architecture.png)
</details>

### 4. [Pre-Report PostgreSQL Checkpoints & Green Signal Gate](./04_automated_dq_checkpoints_and_alerts/README.md)
* **Problem:** Without automated pre-report checks, duplicate keys, sync lag, or mismatched view counts could silently propagate into executive MIS and parent scorecards.
* **What I Built:** 15-minute Python schema, freshness, and cross-layer reconciliation checkpoints posting Slack QA alerts (`#pipeline-qa-alerts`) on failure and emitting a DAG **GREEN Signal** on pass.
* **Outcome:** Prevented unvalidated numbers from reaching downstream reports and accelerated Data Team RCA.
<details><summary>Preview Architecture Diagram (04)</summary>

![Data Quality Gate Architecture](./04_automated_dq_checkpoints_and_alerts/architecture.png)
</details>

### 5. [Automated PDF Scoresheet, TBR, TPR & MSR Suite](./05_automated_pdf_scoresheet_reporting/README.md)
* **Problem:** Formatting physical hardcopy reports (TPR up to 8 tests, TBR, MSR) for weekly and 15-day parent/student review sessions took 2 staff members 2–3 days.
* **What I Built:** Google-Sheet-controlled Airflow + Python PDF pipeline reading directly from the unified PostgreSQL performance mart, saving print-ready PDFs to Drive and emailing DTP.
* **Outcome:** Cut turnaround from **2–3 days to ~30 minutes** while keeping printed handouts consistent with live BI dashboards.
<details><summary>Preview Architecture & Sample TBR Report (05)</summary>

![Automated PDF Suite Architecture](./05_automated_pdf_scoresheet_reporting/architecture.png)
![Sample TBR Report](./05_automated_pdf_scoresheet_reporting/sample_tbr.png)
</details>

### 6. [Unified EdTech Analytics & Decision Dashboards (Grafana)](./06_unified_edtech_bi_dashboards/README.md)
* **Problem:** Stakeholders lacked role-specific insights—causing ~1-month lag to spot weak chapters, unstructured PTM meetings, and subjective faculty evaluations.
* **What I Built:** **6 role-aware Grafana dashboards** on PostgreSQL (**95+ KPIs**): Student/PTM 360°, Faculty Test Tracker, Subject/Chapter Priority, Student Segmentation & Cohorts, 8-Dim Faculty Feedback & Workload, and Executive Catchment Geo-BI.
* **Outcome:** Cut chapter remediation lag from **~1 month to the same week** with embedded action playbooks and role-scoped privacy.
<details><summary>Preview Architecture & Anonymized BI Dashboards (06)</summary>

![Unified BI Architecture](./06_unified_edtech_bi_dashboards/architecture.png)
![Faculty Test Performance Dashboard](./06_unified_edtech_bi_dashboards/dashboard_02_faculty_test_performance.png)
![Subject & Chapter Priority Dashboard](./06_unified_edtech_bi_dashboards/dashboard_03_academic_subject_chapter_bands.png)
</details>

### 7. [Student & Parent Analytics Portal + Diagnostic PDFs](./07_student_parent_analytics_portal/README.md)
* **Problem:** Raw BI logins and multi-filter charts overwhelmed students and parents, delaying weekly academic follow-up at home.
* **What I Built:** Branded Android/iOS web portal with per-student login, 500-point habit gamification, dual-ring attendance, homework deadline popups, subject SWOT, and 1-click downloadable 7-KPI & 9-chapter diagnostic PDFs.
* **Outcome:** Enabled **5-minute weekly parent check-ins** and clear subtopic study roadmaps.
<details><summary>Preview Architecture, Portal UI & Diagnostic PDF (07)</summary>

![Student Portal Architecture](./07_student_parent_analytics_portal/architecture.png)
![Student Portal Login and Dashboard](./07_student_parent_analytics_portal/portal_login_and_dashboard.png)
![7-KPI Diagnostic Assessment Report](./07_student_parent_analytics_portal/sample_assessment_report.png)
</details>

### 8. [SWOT-Based Personalized Question Paper Generator](./08_swot_personalized_question_papers/README.md)
* **Problem:** All students practiced from identical worksheets regardless of whether a chapter was a Strength or Threat.
* **What I Built:** EOD Airflow DAG checking fresh test marks, running per-topic SWOT classification + fuzzy chapter matching against a **~3,000 State/NCERT PostgreSQL question bank**, and generating password-protected Drive PDFs for mentor review.
* **Outcome:** Automated personalized difficulty-calibrated practice papers across every test cycle.
<details><summary>Preview Architecture Diagram (08)</summary>

![SWOT Question Paper Generator Architecture](./08_swot_personalized_question_papers/architecture.png)
</details>

### 9. [Marketing & Admissions Funnel Analytics](./09_marketing_admissions_funnel_analytics/README.md)
* **Problem:** Walk-ins, school outcalling, and fee balances lived in spreadsheets/WhatsApp with no Year-over-Year pacing or feeder-school ROI visibility.
* **What I Built:** Dual-approval CRM funnel, GCP geocoding across ~15 feeder schools, a 2-page live Grafana suite (`Last 1 Hr`), and automated **9:00 AM / 2:00 PM daily executive MIS**.
* **Outcome:** Honest 1-count admission tracking, proactive seat/fee visibility, and geo-targeted outreach.
<details><summary>Preview Architecture, Funnel Dashboard & Daily MIS (09)</summary>

![Admissions Funnel Architecture](./09_marketing_admissions_funnel_analytics/architecture.png)
![Admissions Overview Dashboard](./09_marketing_admissions_funnel_analytics/dashboard_overview.png)
![Daily 1-Page Executive MIS](./09_marketing_admissions_funnel_analytics/mis_report_sample.png)
</details>

### 10. [R&D: Classroom AI Camera Behavior & Engagement](./10_rd_classroom_ai_behavior_monitoring/README.md)
* **Problem:** Exam scores lag behind classroom confusion, and shy students rarely raise their hands in 40–60 student batches.
* **R&D Scope:** Privacy-first Edge Vision-AI architecture computing 15-minute batch comprehension cues and wearable faculty haptic prompts with no raw video saved.
<details><summary>Preview R&D Architecture Diagram (10)</summary>

![Classroom AI R&D Architecture](./10_rd_classroom_ai_behavior_monitoring/architecture.png)
</details>

### 11. [R&D: AI-OCR Subjective Paper Checking & Grading](./11_rd_ai_ocr_subjective_paper_grading/README.md)
* **Problem:** Grades 8–10 handwritten theory papers take 4+ days to evaluate and compile.
* **R&D Scope:** Working Mistral OCR + Pixtral POC, diagram extraction, point-wise rubric JSON schemas, 6 documented production blockers, and a `<0.85` confidence teacher review gate targeting `<12 hrs`.
<details><summary>Preview R&D Architecture Diagram (11)</summary>

![AI-OCR Grading R&D Architecture](./11_rd_ai_ocr_subjective_paper_grading/architecture.png)
</details>

---

## Repository Schema (`00` – `11` Standard)

Each numbered folder follows one repeatable structure so future modules stay consistent:

```text
├── README.md            # Technical & business overview (anonymized)
├── architecture.png     # High-resolution static architecture diagram
├── architecture.gif     # Animated end-to-end flow diagram
└── [sample_*.png]       # Anonymized dashboard / report mockups (synthetic data)
```

*(See [EDTECH_PROBLEM_STATEMENTS_AND_RD.md](./EDTECH_PROBLEM_STATEMENTS_AND_RD.md) for the consolidated 9-problem & R&D mapping.)*

---
*Documentation & Architecture Diagrams © 2026 Shashank Surwase. Shared for portfolio review only.*
