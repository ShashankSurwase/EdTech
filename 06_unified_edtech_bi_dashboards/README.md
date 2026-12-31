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

![Executive Business Overview](portfolio_overview.gif)

<details>
<summary><b>Technical Architecture Flow (Engineering Deep-Dive)</b></summary>

![Technical Architecture Flow](architecture.gif)

</details>

### 4-Stage End-to-End Flow

1. **Multi-Source Warehouse (`OMR + Online + LMS + Attendance + Schedule + Feedback + CRM`):**
   * Unifies paper OMR bubble scores, online test portal dumps, LMS assignments/quizzes (`Hare vs. Tortoise` deadlines), 4-source attendance (`Biometric/RFID + Class + Doubt Session + Test + Punctuality`), **Timetable & Schedule Mart**, Google Forms 8-question feedback, PTM meeting logs, CRM enquiry funnels, and geocoded student/school coordinates.
2. **Unified PostgreSQL Scoring, Prediction & Banding Engine:**
   * Computes `dense_rank()` across Test, Batch, School & Institute (excluding `Absent` rows), **Top-25% Capable Rank**, YoY trajectory, **6-persona classification**, **7-tier exam difficulty ruler (`Min → ZCO → WCO → Avg → CCO → ECO → Max`)**, **Q01–Q30 EMD error/skip diagnostics**, **`(70 - Median%) × Students` chapter priority**, **4-band topic shortlists**, **Board/IIT selection prediction & external Test-Series conversion**, **batch shuffling flows**, **Start-vs-Current faculty batch uplift**, and **representativeness-weighted feedback (`score + n + response % + MoM Δ + 1★–5★ ratios`)**.
3. **6 Role-Aware Grafana Decision Dashboards (with Embedded "How to Read & Decide" Guides):**
   * Serves one dedicated Grafana view per stakeholder team—embedding hard thresholds (`<4.0`, `<50%`, `>85%`) and plain-English **How to Read & Decide** guides directly inside every visual so teams act immediately without BI training.
4. **Same-Day Teaching, Objective PTMs, Fair Appraisals & Expansion Planning:**
   * Equips faculty for post-exam paper-solving classes, mentors for DESC-logged PTMs, HODs for targeted extra lectures, counselors for post-Diwali retention & external TS conversion, owners for evidence-backed faculty promotions, and founders/marketing/planning heads for school outreach and centre capacity balancing.

---

## Dashboard Showcase — Purpose, KPIs & Business Value

| # | Dashboard | Target Audience | Core Purpose | Key KPIs & Signals | Business Value |
|---|---|---|---|---|---|
| **1** | **Student & Parent PTM 360°** | Students, Parents, Mentors | Explain *why* a student scored as they did across full year & YoY for PTMs | YoY 8th→10th Trajectory, 4-Source Attendance (Test/Class/Session/On-Time), Top-25% Capable Rank, Submitted vs Pending HW, Topic SWOT & DESC PTM Meeting Log | Turns PTMs into evidence-based counseling with full meeting history |
| **2** | **Faculty Test Performance & Question Analytics** | Faculty & Batch Mentors | Diagnose paper difficulty, batch spread & question traps for paper-solving sessions | Filter-ignoring Benchmarks, Difficulty Index (`0–2`), 7-Tier Cutoff Ruler (`Min→ZCO→WCO→Avg→CCO→ECO→Max`), Batch Box Plots, Top/Bottom-10 & Q01–Q30 EMD Map + 7 Diagnostic Tables + Reading Guides | Eliminates post-test Excel collation and equips faculty with clear chart insights for paper-solving classes |
| **3** | **Subject & Chapter Priority** | Subject Heads (HODs) & Academics | Plan extra lectures, cross-batch faculty support & topic-shortlisted cohorts | `(70 - Median%) × Students < 70%`, Batch × Topic Heatmap, Tests Conducted, Extra-Lecture Plan, Topic Shortlists & 4-Band Student Rosters | Cuts chapter remediation lag from ~1 month to the same week |
| **4** | **Student Segmentation, Prediction & Retention** | Marketing, Stakeholders & Counselors | Lock top performers post-Diwali, forecast Board/IIT readiness & convert external Test Series leads | 4 Cohort Bands (*Superstar → Below Avg*), Selection Prediction Model, Post-Diwali Lock-In, External TS Conversion, YoY & Batch Shuffling | Protects next-year admissions, drives banner marketing & benchmarks external TS toppers |
| **5** | **Faculty Feedback, Batch Uplift & Appraisal** | Owners, HODs & Management | Evaluate faculty promotions, month-on-month feedback, batch score uplift & lecture discipline | 8-Dim Matrix (`<4.0` + `n` & `%`), MoM Feedback Δ & Trajectory, Start-vs-Current Batch Uplift, On-Time Starts & Extra Lectures | Replaces subjective polls with fair, multi-signal promotion & coaching decisions |
| **6** | **Executive Growth, Catchment & Planning** | Founder, Marketing Head & Planning Head | Decide school outreach targets, channel budget, centre seat capacity & expansion CAPEX | Result-Based School Goals, Funnel & Channel ROI (`44%` vs `14%`), Admission Pacing, 3-Centre Capacity Forecast, Catchment Map & Churn/Upsell Watchlist | Aligns +320 next-year admission goals, centre overflow balancing & low-CAPEX van expansion |

---

### 1. Student & Parent PTM 360° Report Card
> **Objective:** Give faculty, mentors, students, and parents a **1-page A4 printable live report card** filtered by **Roll No / Student / Year** explaining *not just what a student scored*, but **why**—combining **Year-on-Year (YoY) progression**, **4-source attendance**, **all-test results & standings**, **submitted vs. pending assignments**, **topic-level SWOT**, and a **DESC-ordered PTM meeting history** with inline **"How to Read & Counsel"** guides.

![01 Student & Parent PTM 360 Report Card](assets/dashboard_01_student_parent_ptm.png)

* **What the Team / Family Gets:**
  * **Roll-Number Filter & YoY Trajectory (`8th → 9th → 10th`) + Multi-Level Standings:** Tracks multi-year score & rank progression (`74% #18 → 81% #11 → 86% #8`) alongside **Capable Rank (Top-25% Tests)**, **Batch / School / Institute ranks**, **Subject Averages**, **EMD Accuracy (`Easy 96% / Med 84% / Hard 69%`)**, and **OMR vs. Online** platform comparison.
  * **6-Persona Behavioral Remarks + PTM Counseling Prompts:** Combines Test %, Class Attendance %, and Homework Completion % into 6 personas (*High Performer 🏆* down to *Critical At-Risk*) paired with targeted `🔑` PTM guidance cards.
  * **4-Source Attendance (`Test · Class · Session · On-Time`) & Submitted vs. Pending Assignments:** Tracks Test (`96%`), Class (`94%`), Doubt Session (`90%`), and Punctuality (`91%`) alongside `Oct–Mar` monthly bars, `Submitted (38/42 · 90%) vs. Pending (4)` homework sorted by board-exam weightage, and all conducted tests (`C/I/M` + `B/S/I` ranks).
  * **Topic-Level SWOT Analytics + DESC PTM Meeting Discussion History:** Plots full-year performance (`Oct–Mar`), classifies all 12 conducted topics into **Threats (`≤50%`)**, **Areas to Improve (`50–70%`)**, **Opportunities (`70–90%`)**, and **Strengths (`>90%`)** by board weightage, and surfaces **previous PTM discussion points in descending order (newest first)** with follow-up status (`Active Follow-Up`, `Completed ✓`, `Verified ✓`).
* **How This Guides PTM Decisions & Impact:**
  * Equips faculty to walk into every PTM knowing past commitments, attendance gaps across all 4 streams, pending high-weightage homework, and high-ROI SWOT topics—counseling parents objectively while protecting peer privacy via role-scoped isolation.

---

### 2. Faculty & Mentor Test Performance & Question Analytics Tracker
> **Objective:** Eliminate post-test Excel collation so faculty and batch mentors can diagnose exam difficulty, batch score spread, top/bottom performers, absentees, and **question-by-question EMD error/skip traps** within minutes—organized cleanly into **two actionable sections** with built-in **"How to Read & Decide"** notes for **post-exam paper-solving sessions**.

![02 Faculty Test Performance & Question Analytics](assets/dashboard_02_faculty_test_performance.png)

* **Section 1 — Post-Test Paper Health, Batch Spread & Student Triage:**
  * **Filter-Ignoring All-Batches Summary & Redesigned 7-Tier Cutoff Scale:** Keeps institute-wide benchmarks (`Total Marks: 80`, `Topic Weight: 15%`, `Test Avg: 68.4%`, `Month Avg: 71.1%`, `EMD Difficulty Index: 0.83`, `Test Att: 90.4%`) visible even when drilling into a single batch, paired with a visual **0–80 Cutoff Ruler (`Min 19 → ZCO 32 → WCO 44 → Avg 55 → CCO 61 → ECO 71 → Max 78`)**, `@!–??` grade zone headcounts (`n=235`), and an inline *How to Read & Decide* rule (`?? + !! > 30%` triggers revision).
  * **Batch Score Distribution Box Plot (`Min / Q1 / Median / Mean / Q3 / Max`) + Attendance & EMD Accuracy:** Replaces simple averages with full batch spread box plots across `10th B1 → 10th B3`, tracks `25` absentees for mentor calling, splits accuracy across **Easy (`76%`) / Medium (`62%`) / Difficult (`33%`)** questions, and includes plain-English insight notes on every chart.
  * **Top Performers (`Attempt % / Accuracy %`) & 4-Way Remedial Triage:** Checks whether toppers succeeded via accuracy or guessing, while separating *"Good Students who tripped on 1 topic"* from *"Chronic `<50%` subject strugglers"* and *"Absent students"* with **embedded Decision Guidelines**.
* **Section 2 — Question-Wise EMD Analytics & Pre-Paper-Solving Faculty Brief:**
  * **Uncluttered Q01–Q30 Glance Matrix (`3 × 10` Grid):** Shows every question (`Q01–Q30`) by **EMD (`E/M/D`)**, `Correct %`, `Err %`, and `Skp %` with clean red/green top accents for **7 Must-Discuss Traps** and **5 Mastered Questions**, paired with **Negative-Mark Bleed (`-4.6 Marks`)**, a **45-Min Solving Sequence**, and an inline *How to Read & Decide* guide.
  * **7 Superset-Style Question Diagnostic Tables:** Surfaces *Easy Qs but Unattempted*, *Easy Qs but Incorrect*, *Difficult Qs but Attempted* (exposing negative-mark guessing), *Difficult Qs but Correct*, *Top 5 Incorrect (Review First)*, *Top 5 Unattempted*, and *Top 5 Correct (Mastered — Skip Live Solving to save 15 min)*.
* **How This Guides Paper-Solving Decisions & Impact:**
  * Replaces hours of manual rank/delta and question-tally math with instant triage, giving faculty self-explanatory reading guides to skip mastered questions, fix high-ROI Easy traps first, and curb negative-mark guessing immediately after the exam.

---

### 3. Subject & Academic Chapter Priority Dashboard
> **Objective:** Help Subject Heads (HODs) and Academic Directors decide **which chapters to re-teach first**, inspect **batch-wise band splits**, and assign every learner to an ability-matched action plan.

![03 Subject & Academic Chapter Priority Dashboard](assets/dashboard_03_academic_subject_chapter_bands.png)

* **What the Team Gets:**
  * **Impact-Weighted Chapter Priority Queue:** Ranks chapters using **`(70 - Median%) × Students < 70%`** alongside board-exam **Topic Weightage**, tests conducted, weak batches, and an inline *How to Read & Plan* guide—ensuring a 15%-weightage chapter affecting 118 students beats a minor topic affecting 5 students.
  * **Batch × Topic Weakness Heatmap & HOD Extra-Lecture Plan:** Maps every batch (`10th B1 → B3`), assigned faculty, and tests conducted across all 7 chapters so HODs immediately see *which batch × which topic* needs remedial hours (`5.5 Extra Hrs Scheduled` with cross-batch senior faculty pairing).
  * **Topic Shortlists + Student Action Rosters (`Latest % vs. Subject Avg %`) across 4 Bands:** Displays batch-wise band splits plus **both** per-band **Topic Shortlist counts** (to group students for extra sessions) and **Shortlisted Student Rosters** across **4 Named Academic Action Bands**:
    1. 🚨 **Foundation Builders (`< 50%`):** Reschedule weak-topic lectures by weightage + concept-clarity & 7-day revision tests.
    2. 📈 **Growth Seekers (`50–70%`):** Run targeted doubt-solving + collaborative topic re-tests.
    3. 🎯 **Skill Refiners (`70–85%`):** Target high-weightage topics, fix calculation/sign errors & drill step-writing.
    4. 🏆 **Peak Performers (`> 85%`):** Assign timed full-length test series and paper-presentation polish.
* **How This Guides Extra-Lecture & Faculty Decisions:**
  * Cuts chapter remediation lag from **~1 month to the same week**, prevents whole-class repetition when only `B2B/B3` struggled, and lets HODs assign senior cross-batch faculty and fill targeted extra-lecture rosters directly from the dashboard.

---

### 4. Institute Student Segmentation, Selection Prediction & Retention BI
> **Objective:** Equip marketing teams, founders, and academic counselors after Diwali to **lock in top "Banner Students" for next year**, forecast **Board Topper (>90%) & IIT-JEE selection probability**, track **external Test-Series students** for full-batch conversion, and prioritize retention outreach across all cohorts.

![04 Student Segmentation, Selection Prediction & Retention BI](assets/dashboard_04_student_segmentation_cohorts.png)

* **What the Team Gets:**
  * **Multi-Signal Cohort Segmentation + Post-Diwali Lock-In (`ROW_NUMBER()`):** Combines **Top-10 test appearances**, **test attendance**, and **overall avg %** into **4 Strategic Cohorts** (*Superstar Top 20* → *Secret Superstar 21–50* → *Competent* → *Below Average*), tracking locked vs. priority-call status (`38/50` retained) so toppers do not migrate to competing institutes.
  * **Board & IIT-JEE Selection Prediction Model:** Scores students (`0–100`) using **Maths/STEM scores (`30%`)**, **Test Series & Extra HOTS tests (`25%`)**, **All-Test & Top-10 consistency (`20%`)**, **Attendance regularity (`15%`)**, and **Hard-question accuracy (`10%`)** to flag **24 projected >90% Board banner candidates** and **16 High-Prob + 18 Borderline IIT candidates**.
  * **External Test-Series Conversion Pipeline:** Benchmarks outside Test-Series students (`n=45`, avg `69.2%`) against internal batches (`74.8%`) and surfaces `>80%` external toppers for scholarship and next-year full-batch admission calls.
  * **Same-Period YoY Progress, Batch Shuffling & School ROI:** Tracks promoted (`18`), retained (`228`), and support-shifted (`14`) students alongside post-Diwali YoY uplift (`+5.4%`), feeder-school Top-2 share, and inline **"How to Read & Decide"** notes.
* **How This Guides Marketing & Retention Decisions:**
  * Protects next-year student retention post-Diwali, identifies banner marketing stars and borderline IIT/Board rankers early, and turns external Test-Series footfall into warm full-course admissions.

---

### 5. Faculty Feedback, Batch Uplift & Schedule Appraisal BI
> **Objective:** Give institute owners, HODs, and management an objective appraisal and promotion cockpit combining **8-dimension classroom ratings**, **month-over-month feedback improvement vs. degradation**, **Start-vs-Current batch score uplift**, **on-time lecture punctuality**, and **extra lectures conducted**.

![05 Faculty Feedback, Batch Uplift & Schedule Appraisal BI](assets/dashboard_05_faculty_feedback_workload.png)

* **What the Team Gets:**
  * **8-Question × Faculty Matrix (`<4.0` Red Alert + `n` & `Response %`):** Evaluates every faculty member on *Q1–Q8* with **`Score (n · Response %)`** so low-sample noise (`n=6 · 12%`) is separated from genuine cohort alerts (`n=118 · 84%`).
  * **Appraisal Leaderboard (`Prev Mo vs. Curr Mo` Δ) & `1★–5★` Polarity Breakdown:** Tracks month-over-month rating changes (`+0.26 ▲` vs `-0.24 ▼`), rating polarity (`5★` through `1–2★`), and promotion readiness (*Promote · Bonus* vs *Coach Q1/Q6*).
  * **Month-Wise Feedback Comparison (`Oct → Mar`) & Faculty × Batch × Subject Uplift:** Plots multi-month improvement vs. degradation alongside each faculty's **Start Baseline Avg % vs. Current Avg %** per batch—proving who genuinely lifted weaker batches (`10th B2B +12.8%`) vs. maintaining top batches.
  * **Schedule Adherence, Punctuality & Extra Lectures (`Timetable & Schedule Mart`):** Audits scheduled vs. delivered hours, on-time start % (`98%` vs `84%`), extra/doubt lectures conducted (`10` vs `3`), and syllabus completion, paired with inline **"How to Read & Decide"** guides.
* **How This Guides Appraisal & Promotion Decisions:**
  * Replaces subjective appraisals with transparent promotion evidence linking student ratings, month-wise trends, punctuality, extra-class effort, and verified Start-vs-Current batch score gains.

---

### 6. Executive Growth, Catchment & Admission Planning BI
> **Objective:** Give the **Founder / Owner, Marketing Head, and Planning Head** one clear, role-structured strategy dashboard answering: *Which schools/colleges and channels drive next-year admissions? Which centre will overflow vs. has open seats? And where should we expand next?*

![06 Executive Growth, Catchment & Admission Planning BI](assets/dashboard_06_executive_catchment_overview.png)

* **Marketing Head View — School Targeting, Channel ROI & Pacing:**
  * **School & College Result Targeting:** Flags high-performing, low-share targets (*North Valley 74.1% / 6% share → +55 goal*; *Silver Oak Jr. College 73.4% / 5% → +50 goal*) for principal/faculty outreach.
  * **Admission Funnel & Channel Conversion ROI:** Tracks `485` enquiries → `310` counseled → `138` admitted (`28.4%`) and compares channel conversion (**Referrals 44%**, **School Seminars 36%**, **External Test Series 29%**, **Digital Ads 14%**) so Q1 budget shifts to high-ROI school camps.
  * **Next-Yr Admission Pacing (Goal vs. YoY):** Plots cumulative locked admissions (`138` in Jan) against both target (`320` by May) and last year (`+20` ahead of prior-year pace).
* **Founder & Planning Head View — Catchment Map, Seat Capacity & Strategic Watchlist:**
  * **City Catchment Map + Centre & Batch Capacity Matrix:** Shows **Main Centre (`640/700` → `101%` overflow next yr)**, **East Wing (`390/460` → add 2 rooms)**, and **West Hub (`210/340` → `130` open seats)** alongside Grade 10 batch/faculty slots (`+2` Eng/SST slots).
  * **Founder Strategic Watchlist:** Surfacing `34` churn-risk absentees (`>3` absences), `262` Class 9 `M/S` full-pack upsells, parent board/occupation mix (`CBSE 62% / State 38%`), and a low-CAPEX North Valley van/seminar pilot before opening a 4th branch.
* **How This Guides Founder, Marketing & Planning Decisions:**
  * Separates day-to-day academic noise from executive growth decisions so the **Founder**, **Marketing Head**, and **Planning Head** align school outreach, channel spend, seat overflow routing, and low-CAPEX van pilots on one screen.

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

| Stakeholder / Area | Key Achievement & Decision Impact |
|---|---|
| **Students, Parents & PTM Mentors** | 1-page A4 360° report cards combining **YoY 8th→10th growth**, **4-source attendance**, **Top-25% Capable Rank**, **Submitted vs. Pending HW**, **Topic SWOT**, and **DESC PTM meeting history** for continuous counseling. |
| **Faculty & Paper-Solving Mentors** | 2-section triage combining **7-Tier Cutoff Ruler (`Min→Max`)**, **Batch Box Plots**, **Q01–Q30 EMD map**, **7 question diagnostic tables**, and a **45-min solving plan**. |
| **Subject Heads (HODs) & Academics** | `(70 - Median%) × Students` priority queue + **Batch × Topic heatmap** + **5.5-hr extra-lecture plan** + **per-band Topic Shortlists** cut curriculum lag from **1 month → same week**. |
| **Marketing & Retention Counselors** | Tracks **Post-Diwali Top-2 Band lock-in (`38/50`)**, **Board >90% & IIT-JEE prediction scores**, **batch shuffling**, and **`>80%` external Test-Series leads** for full-batch conversion. |
| **Owners, Founders & HR** | Objective promotion scorecard pairing **8-dim feedback (`n`, `%`, `1★–5★`)**, **MoM feedback Δ (`Oct→Mar`)**, **Start-vs-Current batch uplift**, **on-time starts**, and **extra lectures held**. |
| **Marketing Head & Planning Head** | Result-backed **school/college outreach targets**, **channel ROI (`44%` vs `14%`)**, **YoY admission pacing (`320` goal)**, **3-centre capacity forecast (`Main 101%` → `West 130 open`)**, and low-CAPEX van pilots. |

---
*Confidential multi-client analytics suite unified and anonymized with synthetic institute, school, faculty, and student names for portfolio & GitHub showcase.*
