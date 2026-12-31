# Marketing & Admissions Funnel Analytics

> End-to-end **Admissions CRM workflow** (Walk-In QR + Batch Outcalling → Named Counsellor Ownership → Dual-Control Admission & Write-Off Approvals) unified with **GCP Pincode Geocoding across ~15 Target Schools**, a **2-Page Grafana Analytics Suite** (Executive Overview + Operational Drill-Down, always live **`Today · Till Last 1 Hour`**), and a **1-Page Daily Executive MIS Email & Slack Report** (**9:00 AM** `Yesterday` & **2:00 PM** `Today · Till Last 1 Hour`).

**Problem & Objective:** Managing admissions for **Grades 6–10** across an annual session (**October–September**, with **February–April+** early summer-batch peaks) previously relied on disconnected spreadsheets and WhatsApp threads—making it impossible to answer **"where does every family stand right now, and whose job is it next?"** Meanwhile, department heads (Head of Admissions, Marketing Head, Academic Head, Centre Heads, and Senior Management) needed reliable **Year-over-Year (YoY)** pacing, **seat utilization %**, **counsellor SLAs**, **fee balance visibility**, and **school/pincode reach** to plan extra classrooms, new faculty hiring, telecalling batches, Google Ads, and outdoor flex campaigns. The objective was to unify the entire intake lifecycle into a **2-page Grafana suite** and a **decision-oriented 1-page Daily MIS**.

---

## Impact Snapshot

| Metric | Outcome |
|---|---|
| **Two Entry Doors Unified** | Reception QR/Tablet walk-ins + batch-allocated school calling flow into one CRM |
| **Dual-Control Approval Gates** | Locked Admission Form + Admin approval; Write-offs require reason + Admin sign-off |
| **1-Count Mutually Exclusive Funnel** | Every family counted once (`Follow-Up`, `On Form`, `Admitted`, `Lost`) + Loss Reasons |
| **2-Page Grafana Suite + Geo** | **Page 1:** Executive Overview & Live MIS · **Page 2:** Counsellors, Fees, 15 Schools & Geomap |
| **9 AM & 2 PM 1-Page MIS + Slack** | **9 AM** (`Yesterday`) & **2 PM** (`Today Last 1 Hr`) with Seat %, Fee Balance & Exceptions |

**Keywords:** `Admissions CRM` `Executive MIS` `Funnel Analytics` `Python 3` `Apache Airflow` `Grafana Geomap` `GCP Geocoding API` `Slack Reporting` `Same-Session-Day YoY`

---

## System Architecture Flow

![Executive Business Overview](portfolio_overview.gif)

<details>
<summary><b>Technical Architecture Flow (Engineering Deep-Dive)</b></summary>

![Technical Architecture Flow](architecture.gif)

</details>

### 4-Stage End-to-End Flow

1. **Two Entry Doors, ~15 Target Schools & GCP Geocoding:**
   * **Walk-Ins (QR Poster / Tablet):** Parents scan a printed poster at reception on their phone (no account or password needed) or use a reception tablet to submit child/school/contact details; Reception confirms genuine walk-ins from the waiting list to meet a counsellor.
   * **Batch-Allocated Outcalling:** Prospective family lists (~15 target city schools) are assigned to callers in fixed batches—every call attempt (`connected`, `callback`, `no answer`, `switched off`, `wrong number`) is logged, and interested families enter the exact same enquiry pipeline.
   * **GCP Address & Pincode Geocoding:** Resolves student catchment addresses and pincodes via the **Google Cloud Geocoding API** alongside institute branches, feeder schools, and competitor locations.
2. **Counselling Ownership, Dual-Approval CRM & Hourly Sync:**
   * **Named Ownership & Append-Only Audit:** Each family has one named counsellor; handoffs to seniors (e.g., fee discussions) append history rather than overwriting past owners, outcomes require a logged conversation first, and event-time is tracked separately from log-time.
   * **Two-Person Dual-Control Gates:** (a) **Taking an Admission** locks the signed form before Administrator review/approval—mid-form families (`On Admission Form`) are never counted as confirmed admissions; (b) **Writing a Family Off** never happens automatically—counsellors submit a reason and an Administrator approves. Repeat enquiries are flagged for human review, never auto-merged.
   * **Hourly & Daily Warehouse Syncs:** Apache Airflow syncs CRM records, daily Marketing Google Sheets, fee collections/balances, and geocodes into the SQL warehouse for **1-count live state** (`Today · Till Last 1 Hour`) and **same-session-day YoY** comparisons.
3. **2-Page Grafana Suite & 1-Page Daily Executive MIS:**
   * **Grafana Page 1 — Executive Overview (`dashboard_overview.png`):** Sparkline KPIs, embedded **Live MIS (`Today Last 1 Hr` + `Yesterday`)**, 1-count lifecycle funnel + loss reasons, Digital vs. Offline source conversion %, 3-session YoY pace vs. target, Class-wise **Seat Utilization %**, and **Management Exception & Action Tracker**.
   * **Grafana Page 2 — Operational Drill-Down (`dashboard_details.png`):** **Counsellor-wise conversion & follow-up SLAs**, **Outcalling batch attempt breakdown**, **New vs. Repeat + CBSE/State Board + Course mix**, **Branch-wise Fee Collection & Pending Balances**, **Parent Occupation profile**, **City Catchment Geomap**, and **15 Feeder Schools contact/conversion table**.
   * **1-Page Daily MIS Email + Slack (`mis_report_sample.png`):** **9:00 AM** delivers finalized **Yesterday** metrics + `Last Month`, `YTD`, `Last YTD`, `Seat Utilization %`, `Fee Balance`, `1-Count Funnel`, `Jun–May Matrix`, and **Management Exceptions**; **2:00 PM** delivers live intraday **Today (Till Last 1 Hr)** updates. *(Detailed student-level PII stays in secured Grafana—never exposed in emails.)*
4. **Targeted Marketing Outreach & Next-Year Academic Planning:**
   * **Marketing & Calling Teams:** Route underserved pincodes and low-conversion feeder schools into telecalling batches, **Google Ads**, social campaigns, and **outdoor flex/banner printing**.
   * **Admin, Accounts & Leadership:** Use verified YoY pacing, Class Seat Utilization %, overdue follow-ups, and pending fee balances to plan **extra classrooms, new faculty hiring, and daily interventions**.

---

## Visual Showcase (Anonymized Portfolio Previews)

### 1. Grafana Page 1 — Executive Overview & Live MIS
> **How to Read:** Start at the top KPIs for instant session pulse, check **Live MIS (`Today 1 Hr` + `Yesterday`)** for intraday/prior-day pace, inspect the **1-count funnel + loss reasons** to spot drop-offs, and act directly on the **Seat Utilization %** & **Management Exceptions** table.

![Grafana Page 1 Executive Overview Dashboard](dashboard_overview.png)

### 2. Grafana Page 2 — Counsellors, Fees, Geo-Catchment & 15 Schools
> **How to Read:** Drill into **Counsellor conversion & overdue follow-ups**, monitor **4,850 school-dump outcalling attempts**, track **branch fee collection & installment balances**, and combine the **City Geomap + Pincode Gap chart** to direct **Google Ads, Flex Banners & Calling batches**.

![Grafana Page 2 Operational Drill-Down Dashboard](dashboard_details.png)

### 3. Automated 1-Page Daily Executive MIS Email + Slack Digest
> **How to Read:** Delivered at **9:00 AM (`Yesterday`)** and **2:00 PM (`Today · Last 1 Hr`)**. Pairs **Source Conversion %** (quality over raw volume) with **Class Seat Utilization %**, **Fee Balances**, the **1-Count Funnel**, **Jun–May Monthly Pace**, and **Today's Top Management Exceptions**.

![Automated 1-Page Daily Executive MIS Sample](mis_report_sample.png)

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **CRM Workflow & Governance** | Role-Based Access (`Reception`, `Caller`, `Counsellor`, `Senior`, `Academic`, `Admin`), Form Lock + Dual Approvals, QR Self-Intake |
| **Orchestration & Sync** | Apache Airflow (Hourly G-Sheet/Live Syncs, Daily CRM Syncs, 9 AM & 2 PM MIS/Slack DAGs) |
| **Ingestion & Geocoding** | Python 3, Automated Portal & CRM Connectors, Google Sheets Sync, **GCP Maps Geocoding API** |
| **Analytics Warehouse & BI** | SQL Warehouse (9 Integrated Tables, 2-Page Grafana Suite, 1-Count Snapshot & YoY CTEs), Grafana (`geomap`, Time Series, Tables) |
| **MIS & Alerting** | Python 1-Page HTML Email MIS Generator + Slack Digests (9:00 AM & 2:00 PM Stakeholder Dispatch) |

---

## Achievements & Business Impact

| Business Area | Key Achievement & Company Benefit |
|---|---|
| **Accountable Lead & Follow-Up Tracking** | Replaced scattered spreadsheets and WhatsApp chats with single shared family histories, named ownership, and mandatory conversation-before-outcome logs. |
| **Honest, Non-Inflated Reporting** | Two-person admission/write-off gates and a 1-count live state funnel guarantee Admin never overcounts mid-form families or silent leads. |
| **Clear 9 AM / 2 PM / Live Cadence** | **9 AM** delivers finalized **Yesterday** MIS, **2 PM** delivers live **Today (Last 1 Hr)** MIS, and Grafana stays live hourly—with student PII kept inside secured dashboards. |
| **Proactive Classroom, Fee & SLA Control** | Tracks **Class Seat Utilization %**, **₹ Pending Installment Balances**, **Counsellor Overdue Follow-Ups**, and **Exception Alerts** daily. |
| **Geo-Targeted Ads & Calling ROI** | Geocoded **~15 feeder schools** and pincode heatmaps focus **Google Ads, flex/banner printing, and calling teams** on high-potential catchments. |

---
*Confidential client implementation anonymized for portfolio & GitHub showcase.*
