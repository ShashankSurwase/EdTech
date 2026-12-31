# 3-Source Attendance Reconciliation & Automated Absentee Alerting

> Multi-source attendance pipeline reconciling **Biometric/RFID gate dataloggers**, **Faculty lecture sheets (CRM & Google Drive)**, and **Class Teacher/Mentor advance-leave registers** every 15 minutes in PostgreSQL—driving **1-hour biometric alerts**, **end-of-day parent summaries**, and **absentee calling lists**.

**Problem & Objective:** Daily campus, lecture, test, and event attendance lived across three disconnected records: Biometric/RFID gate punches, subject faculty lecture sheets, and class teacher/mentor registers (logging advance leaves and mid-class exits). Disagreements hid bunking, proxy attendance, and uninformed absences until days later. The objective was to unify all 3 sources every 15 minutes in **PostgreSQL** and automate timely notifications for Parents, Mentors, Faculty, and the Calling Team.

---

## Impact Snapshot

| Metric | Outcome |
|---|---|
| **3 Sources Reconciled** | Biometric/RFID Dataloggers + Faculty Portal/Drive + Mentor Register |
| **Every 15-Min Sync** | Detects source updates, cleans data & updates raw PostgreSQL tables |
| **Within 1 Hr Alert** | Biometric & late-mark alerts sent for campus, tests, sessions & events |
| **2× Daily + EOD Reports** | Combined validation for Mentors/Faculty + EOD digest to Parents |
| **Proxy & Bunking Detection** | Absentee-only calling list isolates genuine uninformed absences |

**Keywords:** `Python` `Apache Airflow` `PostgreSQL` `Biometric & RFID` `Attendance Reconciliation` `Automated Alerting` `Late-Mark Tagging` `Parent Communication`

---

## System Architecture Flow

![Executive Business Overview](portfolio_overview.gif)

<details>
<summary><b>Technical Architecture Flow (Engineering Deep-Dive)</b></summary>

![Technical Architecture Flow](architecture.gif)

</details>

1. **Three Attendance Sources:**
   * **Biometric / RFID Dataloggers:** Records campus In/Out punches, late arrivals, and attendance for **tests, sessions, and events**.
   * **Faculty → Institute Portal & Google Drive:** Subject faculty record per-lecture class attendance in standardized sheets uploaded to the institute portal and Drive.
   * **Class Teacher & Mentor Register:** Daily register tracking **pre-approved advance leaves**, emergency leaves, and **mid-class exits**.
2. **15-Minute Airflow & Python Pipeline:** Checks source updates every 15 minutes, cleans and wrangles incoming files/exports, applies **late-mark tagging**, and upserts into **PostgreSQL raw attendance tables**.
3. **PostgreSQL Cross-Validation & Absentee Engine:** Reconciles RFID × Class Lecture × Mentor Register/Leave inside PostgreSQL analytical views (**Unified Attendance View** and **Absentee Reconciliation View**) to separate valid leaves from **uninformed absences**, **in-campus bunking**, and **proxy entries**.
4. **Targeted Alert & Report Cadence:**
   * **Within 1 Hr of Biometric Punching:** Automated punch & **late-mark alerts** for campus, tests, sessions, and events.
   * **Twice-Daily & Evening Combined Validation:** Missed-class reports go to **Class Mentors & Subject Faculty** for cross-validation, while an **absentee-only list** goes to the **Daily Parent Calling Team**.
   * **End-of-Day Summary:** Sends **Parents** a combined daily campus + class attendance update.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Sources & Hardware** | Biometric / RFID Dataloggers, Institute Portal, Google Drive & Registers |
| **Orchestration & ETL** | Apache Airflow (15-Min Sync + Daily Reconciliation), Python 3 |
| **Warehouse & Views** | PostgreSQL (Unified Attendance View, Absentee Reconciliation View, Punctuality Views) |
| **Notifications & Outputs** | Automated Parent Digests, Mentor/Faculty Validation & Absentee Calling Lists |

---

## Achievements & Business Impact

| Business Area | Key Achievement & Company Benefit |
|---|---|
| **Real-Time Student Safety** | Parents receive biometric & late-mark alerts within **1 hour** of punching (campus, tests, sessions, events) plus an **end-of-day** summary. |
| **Focused Calling Team Efficiency** | Eliminated wasted calls on students with advance leave—the Calling Team receives only **verified uninformed absentees**. |
| **Eliminated Bunking & Proxy Blind Spots** | Cross-validating gate RFID against lecture sheets and mentor registers flags students who swipe in at the gate but skip lectures. |
| **Automated Register Consolidation** | Replaced manual evening cross-checking by mentors and faculty with automated 15-minute PostgreSQL synchronization. |

---
*Confidential client implementation anonymized for portfolio & GitHub showcase.*
