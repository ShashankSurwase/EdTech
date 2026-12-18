# Unified EdTech Analytics & Decision Dashboards Suite (Grafana)

> **6 role-aware Grafana decision dashboards** unifying assessment, EMD difficulty analytics, attendance & punctuality reconciliation, chapter priority, cohort segmentation & shuffling, 8-dimension faculty feedback & rating ratios, lecture workload, and catchment retention—consolidated from multi-client BI deployments into one anonymized Grafana showcase where every stakeholder team gets clear answers and immediate action guidelines.

**Problem & Objective:** Across K–12 and competitive entrance coaching institutes (**Grades 8–12**, ~3,000+ students/year), performance, attendance, homework, faculty schedules, and feedback lived across disconnected Excel sheets, OMR scans, online portals, and LMS logs. Stakeholders spent **30–40 hours/week** compiling manual reports at ~80–85% accuracy, while chapter gaps and at-risk learners surfaced weeks too late. The objective was to unify all sources into **analytical SQL views** and **6 purpose-built Grafana dashboards**—pairing live KPIs with **color thresholds, representativeness checks, and embedded decision playbooks** so every team can act on the same day.

---

## Impact Snapshot

| Metric | Outcome |
|---|---|
| **6 Role-Based Grafana Views** | Student/PTM, Faculty Test, Subject/Chapter, Cohort Segmentation, Faculty Feedback & Exec Geo |
| **95+ Unified KPIs** | Merges `C/I/M` counts, EMD accuracy, 7-tier cutoffs, 8-dim feedback, schedules & geo |
| **1 Month → Same-Week Action** | `(70 - Median%) × Students` priority queue & 4-way remedial lists trigger rapid intervention |
| **30–40 Hrs/Wk Saved (Automated)** | Automated `Gain/Loss` deltas, rankings, shuffling flows & cohort rosters replace manual Excel |
| **~99%+ Accuracy & Role Isolation** | Absent exclusion before ranking, student-level row isolation & subject-scoped RBAC |

**Keywords:** `Grafana` `PostgreSQL SQL` `Window Functions` `Behavioral Personas` `EMD Difficulty` `7-Tier Cutoffs` `Chapter Priority Scoring` `Faculty Feedback Ratio Matrix` `Batch Shuffling` `Geomap` `PTM Analytics`

---

## System Architecture Flow

![Unified EdTech Analytics & Decision Dashboards Flow](architecture.gif)

### 4-Stage End-to-End Flow

1. **Multi-Source Warehouse (`OMR + Online + LMS + Attendance + Schedule + Feedback`):**
   * Unifies paper OMR bubble scores, online test portal dumps, LMS assignments/quizzes (`Hare vs. Tortoise` deadlines), multi-source attendance (`Biometric/RFID + Class + Test + Punctuality`), **Faculty Schedule Mart**, Google Forms 8-question feedback, and geocoded student/school coordinates.
2. **Unified PostgreSQL Scoring, Persona & Banding Engine:**
   * Computes `dense_rank()` across Test, Batch, School & Institute (excluding `Absent` rows), **Top-25% Capable Rank**, `LAG()` deltas, **6-persona SQL `CASE` classification**, **7-tier exam difficulty cutoffs (`ECO/CCO/WCO/ZCO`)**, **`(70 - Median%) × Students` chapter priority**, **4-band student segmentation**, **batch shuffling flows**, and **representativeness-weighted feedback (`score + n + response % + 1★–5★ ratios`)**.
3. **6 Role-Aware Grafana Decision Dashboards:**
   * Serves one dedicated Grafana view per stakeholder team—embedding hard thresholds (`<4.0`, `<50%`, `>85%`) and plain-English **Decision Playbooks** right next to the data.
4. **Same-Week Academic Action, Objective PTMs & Strategic Retention:**
   * Empowers faculty to re-teach high-weightage weak chapters the same week, counselors to lock high-potential cohorts early, and leadership to manage teaching quality, timetable pacing, and branch catchment growth.

---

## Dashboard Showcase — Purpose, KPIs & Business Value

| # | Dashboard | Target Audience | Core Purpose | Key KPIs & Signals | Business Value |
|---|---|---|---|---|---|
| **1** | **Student & Parent PTM 360°** | Students, Parents, Mentors | Explain *why* a student scored as they did for daily study & PTMs | 6 Behavioral Personas, Top-25% Capable Rank, EMD Accuracy, Quiz Pace, 13 PTM KPIs, Subject SWOT | Turns PTMs into evidence-based reviews and flags disengagement weeks early |
| **2** | **Faculty Test Performance** | Faculty & Batch Mentors | Diagnose paper difficulty & batch gaps minutes after marks land | Filter-ignoring Benchmarks, 7-Tier Difficulty Cutoffs, Batch vs Topper, EMD Pass %, Top/Bottom-10 & Remedial Triage | Eliminates post-test Excel collation and standardizes same-week interventions |
| **3** | **Subject & Chapter Priority** | Subject Heads (HODs) | Decide *which chapters* to re-teach first based on impact | `(70 - Median%) × Students < 70%`, Board Weightage, Batch-Wise 4-Band Split & Rosters | Cuts chapter remediation lag from ~1 month to the same week |
| **4** | **Student Segmentation & Cohorts** | Counselors & Academic Leads | Spot hidden talent, track shuffling & protect retention | Multi-Signal Cohort Bands (*Superstar → Below Avg*), Batch Shuffling Flow, Fair YoY Uplift | Improves retention and targets mid-tier learners before they plateau |
| **5** | **Faculty Feedback & Workload** | Leadership & HODs | Measure teaching quality & schedule adherence objectively | 8-Question Survey Matrix (`<4.0` flags + `n` & `Response %`), `1★–5★` Ratios, Delivered vs Scheduled Hours | Replaces subjective polls with fair, multi-signal faculty coaching |
| **6** | **Executive Catchment Overview** | Founders & Branch Heads | Macro command center across schools, attendance & geo reach | Feeder-School ROI, Grade `8→9→10` Retention, Multi-Source Attendance Pulse, Catchment Geomap & Course Mix | Aligns branch expansion, school outreach & attendance actions with data |

---

### 1. Student & Parent PTM 360° Report Card
> **Objective:** Give students and parents a private, mobile- and desktop-ready live report card explaining *not just what they scored*, but **why** (attendance, homework, quiz pacing, Easy/Med/Hard accuracy, peak capability, and chapter SWOT priorities) for self-study and Parent-Teacher Meetings (PTMs).

![01 Student & Parent PTM 360 Report Card](dashboard_01_student_parent_ptm.png)

* **What the Team / Family Gets:**
  * **6-Persona Behavioral Remarks + 4 Dynamic `🔑` Action Prompts:** Combines Test %, Class Attendance %, and Homework Completion % via `FULL OUTER JOIN` + SQL `CASE` into 6 personas (*High Performer* down to *Critical At-Risk*) paired with 4 tailored `🔑` study actions.
  * **Capable Rank (Top-25% Tests) + EMD Accuracy & Quiz Pace:** Averages rank across the student's **top 25% of tests**, tracks **Easy (96%) / Medium (84%) / Hard (69%) accuracy**, and surfaces `Hare vs. Tortoise` on-time quiz pacing (`92% On-Time`) alongside Batch/School/Institute ranks, `Test 🏆 - Buddies` tie counts, and latest `LAG()` delta (`+7.4%`).
  * **Attendance, Weightage-Sorted Pending HW & Subject SWOT:** Displays monthly attendance bars, `Correct / Incorrect / Missing` counts, color-coded Recent Tests & Test Series gauges, pending homework sorted by board-exam weightage, and collapsible **Maths / Physics / Chemistry / Biology SWOT** tables.
* **Institute Benefit & Decision Impact:**
  * Turns PTM reviews from subjective opinions into clear evidence across **13 parent KPIs**, flags silent disengagement weeks before finals, and protects peer privacy via role-scoped student isolation.

---

### 2. Faculty & Mentor Test Performance Tracker
> **Objective:** Eliminate post-test Excel collation so faculty and batch mentors can diagnose exam difficulty, question-level EMD drop-offs, batch gaps, top/bottom performers, and absentees within minutes of marks landing.

![02 Faculty & Mentor Test Performance Tracker](dashboard_02_faculty_test_performance.png)

* **What the Team Gets:**
  * **Filter-Ignoring All-Batches Summary + 7-Tier Cutoffs:** Keeps institute-wide benchmarks (`Test Total Marks`, `Topic Weightage % of 80`, `Overall Test Avg % vs Prev Test`, `Subject Month Avg`) visible even when drilling into a single batch, paired with **7-tier cutoffs (`@! ECO` → `** CCO` → `! WCO` → `?? ZCO`)** that normalize for paper difficulty.
  * **Batch Avg vs. Topper, Attendance & EMD Pass %:** Compares every batch's mean against its topper, flags absentee counts (`25` routed to mentor calls/re-tests), and splits batch pass rates across **Easy (86%) / Medium (64%) / Hard (34%)** questions.
  * **Top-10 / Bottom-10 + 4-Way Remedial Triage:** Separates *"Good Students who tripped on 1 topic"* from *"Chronic `<50%` subject strugglers"* and *"Absent students"*, with **embedded Decision Guidelines** beside both tables.
* **Institute Benefit & Decision Impact:**
  * Replaces hours of manual rank/delta math with instant `Gain/Loss` tracking and standardized same-week mentor interventions.

---

### 3. Subject & Academic Chapter Priority Dashboard
> **Objective:** Help Subject Heads (HODs) and Academic Directors decide **which chapters to re-teach first**, inspect **batch-wise band splits**, and assign every learner to an ability-matched action plan.

![03 Subject & Academic Chapter Priority Dashboard](dashboard_03_academic_subject_chapter_bands.png)

* **What the Team Gets:**
  * **Impact-Weighted Chapter Priority Queue:** Ranks chapters using **`(70 - Median%) × Students < 70%`** alongside board-exam **Topic Weightage**—ensuring a 15%-weightage chapter affecting 118 students beats a minor topic affecting 5 students.
  * **Batch-Wise 4-Band Split & Student Action Rosters:** Displays stacked band ratios per batch (`10th B1 → B3`) and live student × topic rosters across **4 Named Academic Action Bands**:
    1. 🚨 **Foundation Builders (`< 50%`):** Reschedule weak-topic lectures by weightage + concept-clarity & basic revision tests.
    2. 📈 **Growth Seekers (`50–70%`):** Run targeted doubt-solving + collaborative topic re-tests.
    3. 🎯 **Skill Refiners (`70–85%`):** Target high-weightage topics, fix calculation/sign errors & drill step-writing.
    4. 🏆 **Peak Performers (`> 85%`):** Assign timed full-length test series and paper-presentation polish.
* **Institute Benefit & Decision Impact:**
  * Cuts chapter remediation lag from **~1 month to the same week** and aligns extra lecture hours directly with board-exam mark impact.

---

### 4. Institute Student Segmentation & Batch Cohort Analytics
> **Objective:** Discover high-potential "hidden talent", monitor batch shuffling and session-over-session progress, and give counselors ready-to-use student rosters for next-year retention and targeted mentoring.

![04 Institute Student Segmentation & Batch Cohort Analytics](dashboard_04_student_segmentation_cohorts.png)

* **What the Team Gets:**
  * **Multi-Signal Cohort Segmentation (`ROW_NUMBER()`):** Combines **Top-10 test appearances**, **test attendance**, and **overall avg %** into **4 Strategic Cohorts**—each rendered with a live **student roster table + playbook**:
    * **Superstar (Top 20):** Early next-grade admission lock, 1-on-1 career guidance, stretch test series & testimonials.
    * **Secret Superstar (Ranks 21–50):** High-attendance learners held back by 1–2 weak topics—targeted for conversion into Top-20 rankers.
    * **Competent (`60–75%`):** Personalized improvement plans + high-weightage topic retests.
    * **Below Average:** Regularity tracking, concept re-lectures & parent counseling.
  * **Same-Period YoY Batch Comparison & Batch Shuffling Flow:** Tracks promoted (`B2A → B1`), retained, and support-shifted students alongside a fair first-6-months YoY benchmark (`+5.4%` median uplift) and school-wise cohort health.
* **Institute Benefit & Decision Impact:**
  * Protects next-year student retention, prevents high-attendance mid-tier learners from plateauing, and removes manual Excel filtering for counselors.

---

### 5. Faculty Feedback Matrix & Lecture Schedule Workload
> **Objective:** Give institute leadership an objective, noise-free view of **teaching quality across all 8 classroom survey dimensions**—complete with sample representativeness, 1★–5★ polarity ratios, batch test outcomes, and **scheduled vs. delivered timetable workload**.

![05 Faculty Feedback Matrix & Lecture Schedule Workload](dashboard_05_faculty_feedback_workload.png)

* **What the Team Gets:**
  * **8-Question × Faculty Matrix (`<4.0` Red Alert + `n` & `Response %`):** Evaluates every faculty member on *Q1 Pace & Coverage, Q2 Concept Clarity, Q3 Engagement, Q4 Class Environment, Q5 Teaching Techniques, Q6 Doubt Solving, Q7 Overall Performance,* and *Q8 Peer Recommendation*. Every cell displays **`Score (n · Response %)`** so low-sample noise (`n=6 · 12%`) is separated from genuine cohort alerts (`n=118 · 84%`).
  * **All-Faculty Leaderboard, 1★–5★ Donut & Question × Rating Ratio Matrix:** Exposes rating polarity (`1★ Poor` to `5★ Excellent` counts & %) per question so management sees whether a `4.0` is uniformly good or polarized.
  * **Outcome Validation & Schedule Workload (Faculty Schedule Mart):** Links feedback trends against 5-test subject averages (`Maths +16%` vs `Chem +4%`) and audits scheduled vs. delivered hours, on-time class starts, and chapters completed.
* **Institute Benefit & Decision Impact:**
  * Replaces subjective faculty reviews with fair, multi-signal coaching—catching syllabus delays and pacing/doubt issues before final exams.

---

### 6. Executive Institute Overview, Catchment Geomap & Operations Pulse
> **Objective:** Provide Founders, Branch Heads, and Operations Leadership with a unified macro command center covering **feeder-school academic ROI, Grade `8→9→10` retention, multi-source attendance/punctuality, catchment geography, parent demographics, and unified OMR/Online/LMS assessment mix**.

![06 Executive Overview, Catchment Geomap & Operations Pulse](dashboard_06_executive_catchment_overview.png)

* **What the Team Gets:**
  * **Feeder School ROI & In-House Grade Continuation (`8→9→10`):** Ranks feeder schools by enrollment share, average score %, and `>85%` top-tier share, paired with Grade `9→10` (`76.1%`) and `8→9` (`68.9%`) in-house retention bars.
  * **Multi-Source Attendance & Pending Pulse (Attendance Reconciliation View):** Reconciles Daily Biometric/RFID (`91.4%`), Weekly Test Participation (`89.2%`), On-Time Punctuality (`85.6%`), and LMS HW On-Time (`81.0%`), flagging `>3` consecutive absences.
  * **Catchment Geomap, Parent Demographics & Course/Platform Mix:** Plots geocoded student homes, branches, feeder schools, and competitor hubs alongside parent occupation profiles, CBSE/State board split (`62% / 38%`), Class 9/10 `M/S` vs `M/S/E/SST` course mix, and unified test volume (`214` tests across OMR 61%, Online 27%, LMS 12%).
* **Institute Benefit & Decision Impact:**
  * Aligns branch expansion, school outreach, full-pack course upsells, and attendance interventions directly with verified spatial and academic signals.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Visualization & BI** | **Grafana** (Stat, Grouped & Stacked Bars, Time Series, Donut/Pie, Threshold Gauge Tables, Rating Matrices, Geomap, Collapsible Rows, Embedded Guideline Panels) |
| **SQL Analytics Layer** | **PostgreSQL SQL** (`CASE`, `dense_rank()`, `row_number()`, `LAG()`, `FULL OUTER JOIN`, Student Test Mart, Unified Performance Mart, Dynamic Cutoff Matrix, Faculty Schedule Mart, Batch Shuffling Flow View, Attendance Reconciliation View) |
| **Security & Governance** | Role-Scoped Student Isolation, Subject-Scoped RBAC, Automated User Provisioning & Login Audit Logs |
| **Upstream Pipelines** | Python 3, Apache Airflow (OMR, Online Tests, LMS, Biometric/RFID Attendance, Timetable & Google Forms XLSX ETL) |

---

## Achievements & Business Impact

| Stakeholder / Area | Key Achievement & Institute Benefit |
|---|---|
| **Students & Parents** | Private 360° report cards with 6-persona diagnosis, Top-25% Capable Rank, EMD accuracy, SWOT weightages & 13 PTM metrics. |
| **Faculty & Mentors** | Instant post-test `Gain/Loss`, 7-tier difficulty cutoffs, EMD pass %, Bottom-10 remedial lists & embedded action playbooks. |
| **Subject Heads (HODs)** | `(70 - Median%) × Students` priority queue + 4-band rosters cut curriculum response time from **1 month → same week**. |
| **Counselors & Retention** | Live 4-band cohort rosters (*Superstar* → *Below Average*), shuffling flow & Grade `8→9→10` retention tracking. |
| **Executive Leadership** | Noise-free 8-dim faculty matrix (with `n`, `%` & `1★–5★` ratios), timetable compliance, absentee pulse & catchment Geomap. |

---
*Confidential multi-client analytics suite unified and anonymized with synthetic institute, school, faculty, and student names for portfolio & GitHub showcase.*
