# LLM Evaluation — Study Notes & Interview Cheatsheet

Comprehensive study notes and an interview-ready quick-reference cheatsheet on **Evaluating Large Language Models (LLMs) and RAG Applications**, based on the **CampusX** YouTube playlist:

> **Source Playlist:** [CampusX — LLM Evaluation YouTube Playlist](https://youtube.com/playlist?list=PLEneLIDJFpcA&si=ND7Iprf9UL11QXs7)

---

## Quick Start

* **Preparing for an Interview?** Start with **[CHEATSHEET.md](CHEATSHEET.md)** — a condensed pre-interview revision guide covering mental models, formulas, paradoxes, CI/CD gating, code snippets, and rapid-fire Q&A.
* **Learning Deeply?** Read the lecture notes in order below, progressing from evaluation foundations to model benchmarking, RAG component/pipeline testing, operational telemetry, regression gating, and production monitoring.

---

## Repository Contents

| File | Description |
| :--- | :--- |
| **[CHEATSHEET.md](CHEATSHEET.md)** | Consolidated pre-interview cheatsheet synthesized across all lecture notes |
| `lecture-2.md` – `lecture-14.md`, `lecture-17.md` – `lecture-19.md` | Detailed lecture-by-lecture study notes *(16 notes total; lectures 1, 15, and 16 are not included in this repository)* |

---

## Lecture Index

### Module 1: Evaluation Foundations & Workflows
| Lecture | File | Key Topics Covered |
| :---: | :--- | :--- |
| **2** | [lecture-2.md](lecture-2.md) | **Introduction to LLM Evaluations:** Systematic & repeatable setups vs. vibe testing; Model Evals vs. Application Evals; Component-level vs. System-level evals; 8 core model capabilities |
| **3** | [lecture-3.md](lecture-3.md) | **12-Step Application Eval Workflow:** Golden Datasets (50–500 rows), Automated/Human/LLM-as-a-Judge taxonomy, iterative error analysis, and multi-pipeline evaluation (Zomato email routing case study) |
| **4** | [lecture-4.md](lecture-4.md) | **Designing Multiple AI Evaluation Pipelines:** Component, Workflow, and Application failure points; the **RAG Interaction Paradox**; 3 AI risk pillars (Quality, Safety & Security, Operational Efficiency) |
| **5** | [lecture-5.md](lecture-5.md) | **Evaluation Methods & Paradigms:** Programmatic (`Recall@K`), 5 types of Human Eval & inter-grader diagnostics, LLM-as-a-Judge prompting & **MAE calibration** (UPSC essay grading), Reference-Based vs. Reference-Free |
| **6** | [lecture-6.md](lecture-6.md) | **Offline Evals vs. Online Evals:** Correctness vs. Normality; CI/CD gating; Production Gap; 6-stage enterprise online architecture (async logging, PII masking, captured vs. computed signals, stratified sampling, closed-loop flywheel) |

### Module 2: Model Evals, Benchmarks, Leaderboards & Model Selection
| Lecture | File | Key Topics Covered |
| :---: | :--- | :--- |
| **7** | [lecture-7.md](lecture-7.md) | **LLM Model Evals & Core Capabilities:** 4-step fixed-protocol eval workflow, public benchmarks vs. custom Golden Datasets (Zomato cost/latency case study), deep dive into all 8 core capabilities |
| **8** | [lecture-8.md](lecture-8.md) | **Benchmarking, Saturation & Contamination:** 4 benchmark components, `Pass@1` / `Pass@k` / `Majority@k`, eval harnesses (`lm-evaluation-harness`, `Inspect`, `HELM`), contamination, saturation lifecycle, configuration gaming, aggregation trickery |
| **9** | [lecture-9.md](lecture-9.md) | **Evolution of Knowledge Benchmarks (2020–2025+):** Parametric knowledge vs. emergent behaviors; MMLU (6.5% MMLU-Redux errors), TruthfulQA (Inverse Scaling Paradox), AGIEval, GPQA Diamond, MMLU-Pro, SimpleQA ($F_1$ calibration), Humanity's Last Exam (HLE) |
| **10** | [lecture-10.md](lecture-10.md) | **Using LLM Leaderboards:** 4 leaderboard archetypes (Benchmark-specific, Multi-benchmark, Human preference/Arena, Domain-specific), Goodhart's Law & 7 pitfalls, 5-step model selection protocol |
| **11** | [lecture-11.md](lecture-11.md) | **Custom Model Evals & Selection Architecture:** Ask Cricinfo Text-to-SQL case study; token & Prompt Caching (KV cache) economics, 4:1 Blended Price, Min-Max weighted filtering, Execution-Based DataFrame evaluation |

### Module 3: End-to-End RAG Evaluation, Ops, Regression & Online Monitoring
| Lecture | File | Key Topics Covered |
| :---: | :--- | :--- |
| **12** | [lecture-12.md](lecture-12.md) | **Answering "How Do You Evaluate Your RAG App?":** 9-step / 3-tier evaluation suite (Component, RAG Triad, Application), `DeepEval` + `pytest`, repository layout, MLflow/Confident AI CI/CD gating, online telemetry |
| **13** | [lecture-13.md](lecture-13.md) | **Building & Evaluating RAG Retrievers with DeepEval:** WebVTT ingestion, Recall vs. Precision trade-offs, why static Chunk IDs fail, rank-aware `Contextual Precision`, Golden Dataset strategies, Cross-Encoder re-ranking (`ms-marco-MiniLM-L-6-v2`) |
| **14** | [lecture-14.md](lecture-14.md) | **Evaluating RAG Generators & the RAG Triad:** `Faithfulness` vs. Factual Correctness, `Answer Relevance`, atomic-claim math, prompt optimization, **"Curious Case of the Retriever"** (89% Precision vs. 42% Contextual Relevancy), DeepEval & Confident AI code |
| **17** | [lecture-17.md](lecture-17.md) | **RAG Operational Evaluations:** Free telemetry-driven evals, Offline Ops Paradox (directional deltas), 10 latency considerations (P50/P95/P99, TTFT, ~80% generator share, SLOs), cost modeling (~74% input share), 7 failure categories, throughput (QPS) |
| **18** | [lecture-18.md](lecture-18.md) | **RAG Regression Testing & Release Gating:** Silent AI failures, 14-metric consolidated runner, $2\sigma$ judge-noise suppression, chunk-shrink backfire case study (PII leakage +20%), tiered release gating (`BLOCK` / `REVIEW` / `APPROVE`) |
| **19** | [lecture-19.md](lecture-19.md) | **Online RAG Evaluation & Monitoring with LangSmith:** Filtering 15 offline metrics to 6 core online metrics, `@traceable` implicit tracing fix, Dashboards (P95) vs. Alerting (rolling Avg), Metric Baseline Consistency (`eval_online.py` polling), versioned datasets & closed-loop growth |

---

## Tools, Frameworks & Concepts Highlighted

* **Evaluation & Benchmarking:** `DeepEval`, `lm-evaluation-harness` (`lm_eval`), UK AISI `Inspect`, Stanford `HELM`, `pytest`
* **Observability & Experiment Tracking:** `LangSmith` (`@traceable`, online evaluators, feedback API, versioned datasets), `Confident AI`, `MLflow`, `Weights & Biases`, `LangFuse`
* **RAG Stack:** `LangChain`, `Chroma`, `OpenAIEmbeddings`, `CrossEncoder` (`sentence-transformers`), `OpenRouter`

---

## Credits

All study notes in this repository are curated from the **[CampusX LLM Evaluation Playlist](https://youtube.com/playlist?list=PLEneLIDJFpcA&si=ND7Iprf9UL11QXs7)** on YouTube. Full credit goes to **CampusX** for the curriculum, frameworks, and case studies.
