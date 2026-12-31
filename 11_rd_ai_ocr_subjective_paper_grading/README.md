# R&D Case Study: AI-OCR Handwritten Subjective Paper Checking & Grading

> **4-Phase Feasibility Study, Mistral OCR + Pixtral POC, Diagram Fetching & Point-Wise Rubric Research** — evaluating AI-OCR and Vision-LLM capabilities (and real production blockers) to cut handwritten theory exam checking from **4+ days to <12 hours** and guide institute vendor selection.

**Problem & Business Context:** While OMR objective exams are evaluated automatically within ~30 minutes, **Grades 8–10 handwritten subjective papers** (containing mixed prose, multi-step math equations, and geometry/science diagrams) remain a major manual bottleneck—requiring **~2 days of teacher checking** plus **~2 days of result compilation**. Because automated handwritten grading is high-stakes and error-sensitive, the institute initiated a structured **vendor evaluation & internal R&D study**. Before committing budget to an external vendor or full-scale build, we developed a working **AI-OCR Proof-of-Concept (`Mistral OCR + Pixtral`)**, researched **diagram extraction** and **point-wise rubric marking**, and documented the exact **stuck points** any production solution must solve.

---

## Impact & Research Snapshot

| Metric / Milestone | R&D Outcome |
|---|---|
| **Working POC Built** | Streamlit app powered by **Mistral OCR (`mistral-ocr-latest`) + Pixtral-12B** |
| **Diagram Fetching Tested** | Extracts embedded geometry/science figures as base64 images inline with Markdown |
| **Point-Wise Rubric Study** | Evaluates step-level partial marks (`formula → substitution → diagram → unit`) |
| **6 Core Blockers Mapped** | Surfaces handwriting, diagram grading, page-stitching & cost risks before vendor sign-off |
| **Target Turnaround** | **4+ Days → <4–12 Hrs** via a **`<0.85` confidence human-in-the-loop teacher gate** |

**Keywords:** `AI R&D` `Mistral OCR` `Pixtral-12B` `Vision-LLM` `Diagram Extraction` `Point-Wise Rubric` `Human-in-the-Loop` `Vendor Evaluation` `Streamlit` `PostgreSQL`

---

## 4-Phase R&D Architecture Flow

![Executive Business Overview](portfolio_overview.gif)

<details>
<summary><b>Technical Architecture Flow (Engineering Deep-Dive)</b></summary>

![Technical Architecture Flow](architecture.gif)

</details>

### The 4 Research Phases

1. **Phase 1 — Sample Collection & Working AI-OCR POC (*Completed*):**
   * Collected representative Grades 8–10 handwritten answer sheets and question papers covering descriptive theory, math derivations, and labeled diagrams.
   * Built a working **Streamlit POC** integrating `mistral-ocr-latest` (PDF/Image ingestion) and `pixtral-12b-latest` (`json_object` output at `temperature=0`) to convert raw scanned papers into downloadable Markdown and structured JSON.
2. **Phase 2 — Optical Extraction & Diagram Fetching Research (*Active R&D*):**
   * **Text & Math Parsing:** Benchmarked how cleanly AI-OCR preserves subscripts, superscripts, fractions, and multi-line derivations vs. classical OCR.
   * **Diagram Fetching (`include_image_base64=True`):** Verified automatic detection and cropping of embedded diagrams/figures into inline base64 references (`![img_id](base64)`) alongside surrounding question text.
3. **Phase 3 — Point-Wise Marking Design & Stuck-Point Identification (*Core Findings*):**
   * **Point-Wise / Step-Wise Rubric Scoring:** Designed structured JSON schemas mapping each student answer against faculty model keys for **point-wise partial credit** (e.g., *0.5 mk given data + 1.0 mk diagram + 1.0 mk formula/steps + 0.5 mk final answer & unit*).
   * **Vendor Evaluation Benchmark:** Defined clear technical gates for evaluating external AI-checking vendors on STEM accuracy, diagram understanding, auditability, and per-booklet unit economics.
4. **Phase 4 — Confidence-Gated Teacher Review & Warehouse Publishing (*Target Architecture*):**
   * **`<0.85` Confidence Human-in-the-Loop Gate:** High-confidence steps (`≥0.85`) auto-stage; uncertain handwriting, crossed-out steps, or flagged diagrams route to faculty with side-by-side image crops for fast 1-click approval—cutting grading effort by **70%+** with human-verified final marks.
   * **PostgreSQL Scorecard & Theory SWOT:** Verified step-level marks sync into the analytics warehouse (**Subjective Assessment Mart**), extending chapter-wise **SWOT diagnostics** to written theory exams.

---

## Key Stuck Points & Engineering Blockers Discovered (Research Findings)

> Identifying *where AI breaks* on real student answer sheets is the most valuable output of this R&D phase—preventing costly mistakes during vendor selection.

| # | Stuck Point / Bottleneck | Why It Happens on Real Exam Scripts | Required Mitigation / Vendor Requirement |
|---|---|---|---|
| **1** | **Crossed-Out Work, Overwriting & Margin Notes** | Students strike through wrong steps, squeeze corrections into margins, or overwrite digits—causing VLMs to either grade deleted work or misread numbers | Strike-through region masking + `<0.85` confidence flagging for teacher crop review |
| **2** | **Diagram Fetching ≠ Diagram Grading** | OCR successfully crops/fetches embedded diagrams, but verifying *correct labels, ray directions, circuit polarity, or triangle congruence* in faint pencil sketches drops VLM accuracy sharply | Dedicated visual-rubric prompting on cropped diagram regions + mandatory human check on diagram-heavy questions |
| **3** | **Point-Wise Partial Marking Drift** | Coaching rubrics award fractional step marks (`0.5` / `1.0` per point). Even at `temperature=0`, end-to-end LLM grading can drift `±1–2` marks on noisy scans | Enforce deterministic step-checklist JSON schemas (*formula present? units right?*) rather than single holistic score generation |
| **4** | **Out-of-Sequence Multi-Page Answer Stitching** | Students answer Q5 before Q2 or split one answer across non-adjacent pages; naive page-by-page OCR loses question-to-student context | Cover-sheet QR/barcode student tagging + cross-page question-header segmentation before scoring |
| **5** | **API Latency & Per-Booklet Unit Economics** | Running multimodal Vision-LLMs across 1,000+ students × 8–12 pages per exam drives high token cost and rate-limit delays | Hybrid routing: lightweight OCR pass first, escalating only complex math/diagram or low-confidence crops to Vision-LLMs |
| **6** | **Zero-Tolerance Parent/Student Trust** | Parents contest even a `0.5`-mark discrepancy; fully autonomous AI grading cannot be deployed without proof | Immutable audit trail linking every awarded point back to the cropped image region + teacher sign-off |

---

## Vendor Evaluation Scorecard (R&D Decision Framework)

| Evaluation Dimension | Must-Have Benchmark for Vendor Selection |
|---|---|
| **Handwritten Math & Diagrams** | Reliable extraction of LaTeX equations, Indian handwriting styles, and embedded figure cropping |
| **Point-Wise Rubric Support** | Supports custom step-by-step faculty marking keys (not just binary right/wrong or essay prose) |
| **Confidence & Review UI** | Exposes per-question confidence scores and side-by-side crop verification for teachers |
| **Turnaround & Cost at Scale** | Processes 1,000+ multi-page scripts in **<4–12 hours** at sustainable per-student exam pricing |
| **Warehouse Integration** | Clean JSON/webhook export into PostgreSQL (Subjective Assessment Mart) for unified scorecards & SWOT |

---

## Tech Stack

| Layer | Technologies (POC & Target R&D Stack) |
|---|---|
| **Working POC App** | Python 3, **Streamlit**, **Mistral OCR (`mistral-ocr-latest`)**, **Pixtral (`pixtral-12b-latest`)** |
| **Diagram & Schema Output** | Inline Base64 Diagram Extraction (`include_image_base64=True`), Markdown & JSON Export |
| **Candidate Stack / Vendors** | Vision-LLMs (Pixtral / Gemini / GPT-4o-class), GCP Vision AI, Mathpix (STEM LaTeX), Specialized Grading Vendors |
| **Review UI & Warehouse** | FastAPI Human-in-the-Loop Verification Queue, PostgreSQL (Subjective Assessment Mart & Analytics Views) |

---
*Confidential client R&D case study anonymized for portfolio & GitHub showcase.*
