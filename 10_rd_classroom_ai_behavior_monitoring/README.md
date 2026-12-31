# R&D Case Study: Classroom AI Camera Behavior & Live Comprehension

> Privacy-first **Edge Vision-AI classroom monitoring R&D** analyzing student facial expressions, focus, and shy-hesitation signals during live lectures—delivering **wearable haptic cues + 15-minute comprehension alerts** to faculty mid-class and **post-lecture reports** to Mentors & Subject HODs.

**Problem & Objective:** Exam marks and attendance are lagging indicators—by the time a student's test scores drop, weeks of classroom confusion or quiet disengagement have already passed. Meanwhile, during a 40–60 student lecture, **shy students often hesitate to raise their hand** when they fail to grasp a concept, and teachers cannot easily tell in real time what percentage of the batch is confused. The objective of this R&D case study is to evaluate **Edge Vision-AI classroom cameras** that detect facial expression, gaze, and attention signals safely (with zero raw video stored), alert faculty via **wearable vibration + 15-minute comprehension summaries** during class, and route **post-class insights to Faculty, Mentors, and Subject HODs** so every struggling student receives timely help.

---

## Impact & Research Snapshot

| Metric / Capability | R&D Target & Governance |
|---|---|
| **Real-Time Faculty Cue** | Subtle **wearable vibration** + **every 15-min alert** showing `%` of batch not understanding |
| **Shy-Student Support** | Detects confused/hesitant expressions in quiet learners who avoid asking doubts aloud |
| **Closed-Loop Mentor & HOD** | Post-class report sent to **Faculty, Class Mentor & Subject HOD** for 1-on-1 doubt resolution |
| **Zero Video Stored (Edge)** | On-premise Edge GPU inference discards frames in RAM—emitting anonymized metrics only |
| **DPDP Minor-Consent Ready** | Strict parental consent, seat/session mapping & RBAC before any student-linked insights |

**Keywords:** `Edge Vision-AI` `Facial Expression & Pose` `OpenCV` `YOLO-Pose` `MediaPipe` `FastAPI` `PostgreSQL` `DPDP Privacy` `15-Min Alerts` `Classroom Analytics` `R&D`

---

## System Architecture Flow

![Executive Business Overview](portfolio_overview.gif)

<details>
<summary><b>Technical Architecture Flow (Engineering Deep-Dive)</b></summary>

![Technical Architecture Flow](architecture.gif)

</details>

### 4-Stage End-to-End R&D Flow

1. **Classroom AI Cameras & Edge Privacy Gate:**
   * **Lecture-Start Activation:** Classroom cameras activate automatically when a scheduled lecture begins, analyzing student faces, head-pose, and seat focus across the batch.
   * **Edge Privacy & DPDP Compliance:** Video streams never leave the classroom node—frames are processed in memory on local Edge hardware and discarded immediately, emitting only consent-verified, anonymized engagement telemetry.
2. **Live Expression, Focus & Shy-Student Engine:**
   * **Facial Expression & Attention Classification:** Distinguishes active focus from confusion, distraction, or drowsiness across 15-minute lecture blocks.
   * **15-Minute Batch Comprehension %:** Computes the live percentage of students struggling to follow the topic so faculty see class-wide comprehension in real time.
   * **Shy-Student Hesitation Capture:** Identifies quiet students exhibiting repeated puzzled/confused expressions without raising their hand—logging silent doubt signals that would otherwise go unnoticed.
3. **Mid-Lecture Faculty Alerts & Post-Class Reports:**
   * **Wearable Haptic Vibration:** Sends a gentle vibration alert to the faculty member's smartwatch/band mid-lecture when batch confusion crosses a threshold—signaling them to pause, slow down, or re-explain.
   * **Every 15-Minute Live Alert Summary:** Displays the real-time `%` of students not understanding or losing focus during the session.
   * **Post-Class Detailed Report:** Immediately after the lecture ends, generates a structured breakdown of which topics and segments saw high focus vs. confusion and which students need follow-up.
4. **Faculty, Mentor & Subject HOD Action Loop:**
   * **Private Mentor Follow-Up:** Class Mentors and Faculty receive the post-class report, privately check in with shy or confused students (*"what felt unclear?"*), and resolve conceptual doubts before the next class.
   * **Subject HOD Visibility:** The Subject Head of Department (HOD) reviews cross-batch focus and comprehension trends per topic—ensuring syllabus pacing matches real student understanding.

---

## Key R&D Challenges & Technical Blockers Under Evaluation

| # | R&D Challenge / Stuck Point | Why It Matters in Real Classrooms | Planned Mitigation / Vendor Requirement |
|---|---|---|---|
| **1** | **Resting-Face vs. Genuine Confusion** | A quiet student concentrating deeply can look similar to a confused student in naive emotion classifiers | Multi-frame temporal smoothing + head-pose/gaze + micro-expression baseline rather than single-frame snapshots |
| **2** | **Back-Row Occlusion & Lighting** | 40–60 students in wide rooms create low-pixel back-row faces and glare from projector screens | Dual wide-angle ceiling + front-corner camera placement tested under real lighting |
| **3** | **DPDP Act Minor Privacy & Parental Trust** | Parents reject cloud video recording of minors | Strictly on-premise edge RAM inference, zero saved footage, formal parental opt-in & RBAC |
| **4** | **Non-Disruptive Faculty UX** | Flashing popups or audible beeps distract the teacher mid-lecture | Subtle wearable vibration + clean 15-min glanceable summary only when threshold is crossed |
| **5** | **Per-Classroom Hardware ROI** | Edge GPUs + multi-angle IP cameras must stay affordable across 10+ classrooms | Benchmarking Jetson Orin/Edge stacks vs. commercial smart-camera vendors on CAPEX/room |

---

## Tech Stack (POC & Target Architecture)

| Layer | Technologies |
|---|---|
| **Edge Compute & Vision-AI** | NVIDIA Jetson / On-Prem GPU, OpenCV, YOLO-Pose, MediaPipe / Facial Expression Recognition (FER) |
| **Real-Time Alerting** | 15-Min Sliding Window Aggregator, MQTT / WebSocket Push → Faculty Smartwatch / Tablet |
| **Backend & Warehouse** | FastAPI Ingestion API, PostgreSQL (Joins with Faculty Schedule Mart & 5-Persona Engine) |
| **Governance & BI** | DPDP Minor-Consent Registry, RBAC (Faculty / Mentor / Subject HOD), Grafana |

---
*Confidential client R&D case study anonymized for portfolio & GitHub showcase.*
