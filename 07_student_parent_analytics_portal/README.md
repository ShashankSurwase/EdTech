# Student & Parent Analytics Portal + Diagnostic PDF Reports

> **Branded, AI-built Web & Mobile Student/Parent Analytics Portal** (Android App & iOS Safari Web) with **per-student username/password authentication**, **Reward Points gamification & Leaderboard**, **Dual-Ring Attendance**, **Subject Spider Graph**, **Homework Deadline Audits**, **Batch Distribution Sliders & SWOT**, and **1-click downloadable Diagnostic & KPI Assessment PDFs**—empowering students and parents to track everything daily. *(Internal faculty, subject, and management BI dashboards live in [Project 06 — Unified EdTech Analytics Dashboards](../06_unified_edtech_bi_dashboards/README.md).)*

**Problem & Objective:** Giving students and parents raw BI tool access caused login friction, confusing multi-filter interfaces, and delayed engagement—families wanted a simple, branded **mobile-first portal** where they log in once with their own student credentials and immediately see *today's* marks, attendance, pending homework deadlines, missed tests, and downloadable diagnostic study plans. The objective was to build an intuitive **Student & Parent Analytics Portal** paired with **downloadable Diagnostic PDFs** so parents can review progress in **5 minutes a week** and intervene before exams arrive.

---

## Impact Snapshot

| Metric | Outcome |
|---|---|
| **Android App + iOS Web Portal** | Branded self-serve portal replacing raw BI access for students & families |
| **Per-Student Auth & Privacy** | Dedicated `username` + `password` isolates each student's profile & ranks |
| **Habit Gamification (500 Pts)** | Reward Points & Leaderboard reward attendance, HW & improvement—not marks alone |
| **Full Test, HW & Missed Audit** | Dual-ring Attendance, `View Details` deadline modal, Batch Slider & Missed Tests tracker |
| **1-Click Diagnostic PDFs** | Downloadable 7-KPI Assessment & 2-Page Chapter Mastery Action Plan reports |

**Keywords:** `AI-Built Web & Mobile Portal` `Student & Parent Analytics` `Per-Student Auth` `Gamification & Leaderboard` `Spider Radar` `Batch Distribution Slider` `Homework Deadline Tracking` `SWOT Analysis` `Diagnostic PDF Reports`

---

## System Architecture Flow

![Executive Business Overview](portfolio_overview.gif)

<details>
<summary><b>Technical Architecture Flow (Engineering Deep-Dive)</b></summary>

![Technical Architecture Flow](architecture.gif)

</details>

### 4-Stage End-to-End Flow

1. **Central Warehouse, Per-Student Credentials & Noticeboard Feed:**
   * **Synced Academic & Attendance Data:** Pulls daily updated test scores, Batch/School/Institute/Buddies ranks, daily class attendance, test attempts, homework submissions (`Assigned`, `Deadline`, `Submitted On`), and missed-test records.
   * **Personal Login & Faculty Notices:** Assigns every student a unique `username` (`firstnamelastname` / roll no) + `password`, paired with a color-coded faculty **Noticeboard** (blue general updates, orange urgent PTM & re-test alerts).
2. **Portal Scoring, Gamification & Diagnostic Engine:**
   * **Reward Points (Out of 500) & Leaderboard:** Tracks discipline and consistency across attendance, homework submission, and test score gains—powering a transparent **Top Students Leaderboard** with monthly trend arrows.
   * **Batch Distribution Slider & Subject Spider:** Positions each student along a red-to-green **Batch Distribution** bar per test and plots **Your Best % vs. Class Avg %** on a multi-subject spider radar.
   * **Topic SWOT & 7-KPI Diagnostics:** Classifies chapters into *Strength, Weakness, Opportunity, Threat* and generates **7-KPI Completion Rings**, **Speed vs. Accuracy quadrants**, and **Mistake Breakdowns** (*Formula, Calculation, Proof Discipline*).
3. **AI-Built Student & Parent Portal (Android APK & iOS Web):**
   * **Home Dashboard (`portal_login_and_dashboard.png`):** Shows Student Profile, Aggregate %, 3-tier Ranks, Reward Points, Dual-Ring Attendance (`Tests Attempted` outer ring + `Classes Attended` inner ring), Subject bars, Noticeboard, Leaderboard, and Spider Graph in one scroll.
   * **My Homework & Results Drill-Down (`portal_homework_results_swot.png`):** Surfaces overall HW ratio (`50/119`), subject-level counts, `'View Details'` deadline popups, Completed Test cards, red `Missed Tests` counters, Monthly Trend line charts, and 4-quadrant Subject SWOT.
4. **Downloadable Diagnostic PDFs & 5-Minute Parent Routine:**
   * **1-Click Diagnostic Reports:** Students tap the report icon right inside *Recent Test Performance* to download printable **7-KPI Assessment Reports** (`sample_assessment_report.png`) and **2-Page Chapter Action Plans** (`sample_diagnostic_report_p1.png`, `sample_diagnostic_report_p2.png`).
   * **Weekly & Monthly Parent Checklist:** Guides parents with clear escalation triggers (*Tests `<75%`, Classes `<80%`, `2+ Missed Tests`, HW `<50%`, 2-month score drop*).

---

## Visual Showcase (Anonymized Portfolio Previews)

### 1. Branded Student Portal — Login & Unified Home Dashboard
> **What Students & Parents See:** Personal login (`aaravsharma`), Profile + **Reward Points (171/500)**, **69% Aggregate + Batch/School/Institute Ranks**, **Dual-Ring Attendance (79% Tests · 85% Classes)**, **Subject Bars**, **Noticeboard**, **Points Leaderboard**, **Subject Spider Graph**, and the **Weekly/Monthly Parent Checklist**.

![Student & Parent Portal Login and Dashboard](portal_login_and_dashboard.png)

### 2. Homework Deadlines, Batch Slider, Missed Tests & Subject SWOT
> **What Students & Parents See:** Complete **My Homework** ratio (`50/119`) with the **`View Details` deadline popup**, **Completed Test Cards** with red-to-green **Batch Distribution sliders**, the red **Missed Tests** tracker (`4 Missed`), **Subject Monthly Trend**, and **4-Quadrant Topic SWOT**.

![Student Portal Homework, Results, Missed Tests and SWOT](portal_homework_results_swot.png)

### 3. Downloadable Report 1 — 7-KPI Student Assessment Report
> **How to Read:** Downloadable directly from the portal's *Recent Test Performance* table—breaks a test into **7 skill KPIs** (*Basics, Identities, Application, Formulae, Basic Calc, Complex Calc, Presentation*) via concentric completion rings, **Knowing vs. Solving**, a **Speed vs. Accuracy 2×2 quadrant**, and the **Easy → Medium → Hard Difficulty Journey**.

![7-KPI Student Assessment Diagnostic Report](sample_assessment_report.png)

### 4. Downloadable Report 2 — 2-Page Chapter Diagnostic & Study Action Plan
> **Page 1 — 9-Chapter Mastery Compass & Mistake Breakdown:** Plots chapter mastery vs. class average arcs, splits **Where Marks Were Won & Lost** (Scored vs. Attempted-not-scored vs. Left Blank), sets a **Mid-Term Score Goal**, and isolates **Proof & Step Discipline** vs. calculation errors.

![Chapter Diagnostic Report Page 1](sample_diagnostic_report_p1.png)

> **Page 2 — Study Priority Guide & Subtopic Checklist:** Turns gaps into a **4-Quadrant Study Priority Guide** (*Quick Wins, Mastered, Deep Practice, Formula Check*), granular **subtopic checklists**, and a **4-step exam execution plan**.

![Chapter Diagnostic Action Plan Page 2](sample_diagnostic_report_p2.png)

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Student & Parent App** | AI-Built Responsive Web & Mobile Portal (Android APK + iOS Safari Web, Per-Student Auth, Interactive Spider/Trend/Slider UI) |
| **Gamification & UX** | 500-Point Habit Meter, Monthly Points Leaderboard, Dual-Ring Attendance, Deadline Modal, Noticeboard, 4-Quadrant SWOT |
| **Data Backend** | Synced Academic, Attendance, Homework & Rank Warehouse (PostgreSQL + Automated Daily ETL) |
| **Diagnostic Reports** | Printable 7-KPI Assessment & 2-Page Chapter Mastery Action Plan PDFs (1-Click Portal Download) |

---

## Achievements & Business Impact

| Business Area | Key Achievement & Institute Benefit |
|---|---|
| **Daily Parent & Student Adoption** | Replaced complex BI logins with a simple branded web/mobile app—families check scores, attendance, and homework daily in **<5 minutes**. |
| **Habit-Driven Motivation** | **500-point Reward meter** & Leaderboard motivate students on attendance, homework discipline, and improvement—not just top marks. |
| **Transparent Homework & Test Audits** | `'View Details'` deadline popups (`Assigned` vs `Deadline` vs `Submitted On`) and red **Missed Tests** cards resolve disputes with clear evidence. |
| **Actionable Study Roadmaps** | Subject SWOT + downloadable **7-KPI & 9-Chapter Diagnostic PDFs** tell students *exactly which subtopics and mistake types to fix before exams*. |
| **Clean Separation of Audiences** | Students/parents get a focused, encouraging portal (Project 07), while faculty, HODs, and management use deep BI dashboards ([Project 06](../06_unified_edtech_bi_dashboards/README.md)). |

---
*Confidential client implementation anonymized with synthetic institute, school, and student data for portfolio & GitHub showcase.*
