# EdTech Domain — Consolidated Problem Statements, Merge Analysis & R&D Case Studies

> **Purpose:** Master reference mapping the business problems faced by K–12 & competitive entrance coaching institutes to delivered solutions (`01–09`), active R&D case studies (`10–11`), and future roadmap gaps.

---

## 1. Consolidation / Merge Summary

To keep the GitHub & Portfolio presentation crisp and business-focused (instead of mixing solutions with problem statements), overlapping operational items were consolidated into **9 Core Problem Statements** and **2 R&D Case Studies**:

1. **Slow Exam Checking + High Manual Paper Checking Effort** → Merged into **Problem 2 (Exam Evaluation & Result Turnaround)** + **R&D Case Study 2 (AI-OCR Subjective Checking)**.
2. **Longitudinal Progress + Individual Goal Targeting + SWOT Remedial Classes + SWOT Question Bank** → Merged into **Problem 4 (Student Progress, Goal-Gap Tracking & Personalized SWOT Intervention)**, where SWOT Question Bank and Band Remedial Classes act as the delivery solution.
3. **Attendance Tracking + Behavioral Visibility + Daily Homework/DPP Tracking** → Merged into **Problem 7 (Attendance, Punctuality, DPP/Homework & Behavioral Engagement)** + **R&D Case Study 1 (Classroom AI Camera Behavior Monitoring)**.

---

## 2. Core Problem Statements (Delivered & Partially Solved)

| ID | Core Problem Statement | Objective | Status | Linked Project Folder |
|---|---|---|---|---|
| **P1** | **Fragmented Academic Data Silos:** 7 disconnected systems causing 30–40 hrs/wk manual work at ~80% accuracy | Centralize all sources into one student-ID-keyed PostgreSQL warehouse | **Solved** | [01_multi_source_student_etl_platform](./01_multi_source_student_etl_platform/README.md) |
| **P2** | **Slow Exam Evaluation & Result Turnaround:** OMR took 1–2 days (up to 10+ days full collation); subjective papers take 4+ days | Automate bubble scoring, edge cases (`CANCELLED`/`BONUS`/`BLANK`), and same-day ranking | **Partially Solved** *(Subjective AI in R&D)* | [02_automated_omr_evaluation_engine](./02_automated_omr_evaluation_engine/README.md) |
| **P3** | **No Role-Based Reporting & Manual MIS Bottleneck:** No self-serve views for students, parents, faculty, or management | Deliver Superset/Grafana BI, 30-min PDF Scoresheets/TBR/TPR/MSR, and automated daily MIS emails | **Solved** | [04](./04_automated_dq_checkpoints_and_alerts/README.md), [05](./05_automated_pdf_scoresheet_reporting/README.md), [06](./06_unified_edtech_bi_dashboards/README.md) |
| **P4** | **No Centralized Q-Bank, Goal-Gap & Personalized SWOT Intervention:** Manual book-hunting for exams, generic worksheets & no target-gap tracking | Build weekly PK-synced Centralized Q-Bank (AI scan + mentor QA), run SWOT remedial batches & generate personalized PDFs | **Partially Solved** *(Student goal UI extension)* | [08_centralized_question_bank_and_swot_papers](./08_centralized_question_bank_and_swot_papers/README.md) |
| **P5** | **No Granular Test, Topic, Subject & Faculty Analytics:** No chapter prioritization or objective teaching feedback | Deploy `(70 - Median%) × Students` topic priority, 4 subject bands, and 8-dim faculty matrix | **Solved** | [06_unified_edtech_bi_dashboards](./06_unified_edtech_bi_dashboards/README.md) |
| **P6** | **Unstructured PTM Analysis & Previous Meeting Tracking:** No PTM-ready trend packets or past meeting action-item logs | Provide 13-metric Parent/PTM view + `LAG` deltas and add persistent PTM meeting follow-up logs | **Partially Solved** *(PTM history log extension)* | [07_student_parent_analytics_portal](./07_student_parent_analytics_portal/README.md) |
| **P7** | **Unreliable Attendance, DPP/Homework & Behavioral Signals:** Proxy/bunking blind spots and untracked offline HW | Reconcile RFID + Register + Schedule + IoT, fix LMS null timestamps, and build Behavioral Personas | **Partially Solved** *(AI Camera in R&D)* | [03_iot_rfid_attendance_reconciliation](./03_iot_rfid_attendance_reconciliation/README.md) |
| **P8** | **Annual Batch Marketing & Catchment Blind Spots:** No enquiry-to-enrollment ROI or feeder-school/pincode visibility | Automate CRM funnel ETL, Google Maps geocoding, and 57-query Grafana Geomap analytics | **Solved** | [09_marketing_admissions_funnel_analytics](./09_marketing_admissions_funnel_analytics/README.md) |
| **P9** | **Limited Management Visibility into Faculty Workload & Timetables:** No unified lecture load or schedule tracking | Ingest daily lecture schedules & Faculty Schedule Mart (14 schedule KPIs) into BI dashboards | **Solved** | [06_unified_edtech_bi_dashboards](./06_unified_edtech_bi_dashboards/README.md) |

---

## 3. Active R&D & Vendor Evaluation Case Studies

| ID | Case Study | Problem & Objective | Target Tech & Governance | Linked Folder |
|---|---|---|---|---|
| **RD-1** | **Classroom AI Camera Behavior & Engagement** | Capture anonymized in-class attention, posture, and seat engagement signals before exam marks drop | Edge Jetson/CV (YOLO-Pose, MediaPipe), FastAPI, zero raw video saved, DPDP minor consent | [10_rd_classroom_ai_behavior_monitoring](./10_rd_classroom_ai_behavior_monitoring/README.md) |
| **RD-2** | **AI-OCR Subjective Paper Checking & Grading** | Cut Grades 8–10 handwritten theory paper checking + display from 4+ days to <4–12 hours | AI-OCR + Vision-LLM POC, rubric step-scoring, `<0.85` teacher review gate | [11_rd_ai_ocr_subjective_paper_grading](./11_rd_ai_ocr_subjective_paper_grading/README.md) |

---

## 4. Remaining Future Roadmap Gaps

1. **Instant Parent Communication (WhatsApp / SMS / Push):** Real-time absence, test score, PTM reminder, and fee alerts.
2. **Fee Installment Tracking & Early Drop-Out Prediction:** Combining fee dues with attendance/score drops to flag churn risk.
3. **Syllabus Pacing vs. Test Alignment:** Verifying faculty completed chapters before scheduled assessments.
4. **DPDP Minor Privacy & Consent Governance:** Formal parental consent & PII masking framework ahead of classroom AI cameras.
5. **Exam Paper-Leak & Access Security Controls:** Audit logs and encrypted access controls for upcoming test papers.
