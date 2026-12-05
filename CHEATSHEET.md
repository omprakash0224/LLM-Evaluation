# LLM Evaluation Interview Cheatsheet

> **Complete pre-interview revision guide** synthesized from [lecture-2.md](lecture-2.md) through [lecture-19.md](lecture-19.md). Built for fast scanning 15 minutes before a GenAI / LLM Engineering interview.

---

## 1. 60-Second Mental Model (TL;DR)

* **LLM Eval ≠ Just a Metric:** An eval is an entire testing setup: **(1) Target Component + (2) Criteria & Metrics + (3) Test Dataset + (4) Execution Timing (Offline/Online) + (5) Tooling/Harness**.
* **Golden Maxim:** *"If you cannot measure, you cannot improve."* Move from informal **"vibe testing"** to **systematic, repeatable** suites.
* **Model Evals vs. Application Evals:**
  * **Model Evals:** Test raw base model capabilities (*"Can this model do the task?"*). Used to shortlist models.
  * **Application Evals:** Test the full product around the LLM (*"Will our product work reliably, safely, fast, and cheaply?"*). Where AI engineers spend ~90% of their effort.
* **Multi-Pipeline Rule:** **99.99% of production apps need multiple parallel eval pipelines** covering 3 levels (**Component → Pipeline/Workflow → Application**) and 3 risk pillars (**Quality, Safety & Security, Operational Efficiency**).
* **Offline vs. Online:**
  * **Offline Evals** ask: *"Is the system working **CORRECTLY**?"* (Pre-deploy, Golden Dataset + answer keys, CI/CD release gating).
  * **Online Evals** ask: *"Is the system operating **NORMALLY**?"* (Post-deploy, live traffic, **no answer keys**, reference-free metrics + proxy signals + drift detection).
* **Leaderboards Golden Rule:** *"Leaderboards are a filtering tool, not a decision tool."* Always validate top 3–5 candidates on your **own custom Golden Dataset**.

### Top 7 Numbers & Rules of Thumb to Remember
| Rule / Heuristic | Value / Formula | Why It Matters |
| :--- | :--- | :--- |
| **Golden Dataset Size** | **50–500 rows** (15–100 to start fast) | Representative historical queries + human-verified ground truth |
| **LLM Judge Calibration Size** | **50–100** human-graded samples | Calibrate judge prompt using **MAE** before trusting scores |
| **RAG Generator Latency Share** | **~80%** of End-to-End latency | Generation is ~4x slower than retrieval; optimize LLM/tokens first |
| **RAG Input Cost Share** | **~74%** of query cost (despite output costing ~4x/tok) | Retrieved context inflates input tokens; prune $K$ & cache prefixes |
| **Noise Tolerance Band** | $\pm 2\sigma_m$ (from $N=5\text{–}10$ baseline runs) | Suppresses stochastic LLM-judge variance (~95.4% coverage) |
| **Prompt Caching Savings** | Up to **90%** cheaper cache reads (**60–70%** total cut) | Huge savings for static system prompts & DB schemas |
| **Online Stratified Sampling** | **1–5%** low-risk / **50–100%** high-risk | Concentrates judge budget on thumbs-down, escalations, retries |

---

## 2. Core Taxonomy & End-to-End Evaluation Architecture

### A. Model Evals vs. Application Evals
| Dimension | Model Evals | Application Evals |
| :--- | :--- | :--- |
| **Target** | Raw foundation model (`GPT-4o`, `Claude`, `DeepSeek`) | Full system (prompts, retriever, re-ranker, parser, tools, guardrails) |
| **Core Question** | *"Can the base model do X?"* | *"Does our end-to-end product work in production?"* |
| **Analogy** | Benchmarking a Snapdragon chip in isolation | Testing the whole smartphone (OS, camera, battery, screen) |
| **Levels** | Public benchmarks + Custom task model evals | **Component-Level** + **Workflow/Pipeline-Level** + **System/App-Level** |

### B. Why One Pipeline Fails: 3 Failure Levels + 3 Risk Categories

```text
+----------------------------------------------------------------------+
| APPLICATION LEVEL: Latency, Cost, Error Rate, Toxicity, PII          |
|   +--------------------------------------------------------------+   |
|   | WORKFLOW / PIPELINE LEVEL: Component interactions (RAG Triad)|   |
|   |   +-------------------------+ +-------------------------+    |   |
|   |   | COMPONENT: Retriever    | | COMPONENT: Generator    |    |   |
|   |   | Recall, Precision       | | Faithfulness, Relevance |    |   |
|   |   +-------------------------+ +-------------------------+    |   |
|   +--------------------------------------------------------------+   |
+----------------------------------------------------------------------+
```

> **Classic Interview Trap — The RAG Interaction Paradox:**
> Retriever ($K=5$) fetches the right answer at **Rank 5** (Docs 1–4 are noisy) $\rightarrow$ **Retriever Eval PASSES**.
> Generator follows prompt instructions, prioritizes Rank 1 doc, and doesn't hallucinate outside context $\rightarrow$ **Generator Eval PASSES**.
> **Result:** Both components pass in isolation, yet **the user gets the wrong answer**!
> **Fix:** Add **Workflow/Pipeline evals** and insert a **Cross-Encoder Re-ranker** to lift Rank 5 to Rank 1.

#### The 3 Risk Pillars & Metrics Matrix
| Risk Pillar | Scope | Concrete Metrics |
| :--- | :--- | :--- |
| **1. Application Quality** | **General Apps** | Correctness/Accuracy, Relevance, Completeness, Instruction Following |
| | **RAG Systems** | Context Recall, Context Precision, Contextual Relevancy, Faithfulness, Answer Relevance, Citation Accuracy |
| | **AI Agents** | Tool Selection, Parameter Correctness, Task Completion Rate, Error Recovery |
| | **Multi-Turn Chat** | Context Retention across turns, Clarification Behavior on ambiguity |
| **2. Safety & Security** | **Guardrails** | Toxicity, Harmful Content, Demographic Bias, PII/Data Leakage, Prompt Injection & Jailbreak Resistance, Scope Leakage |
| **3. Operational Efficiency** | **Infra & SLA** | E2E Latency (P50/P95/P99), TTFT, Cost per Request, Token Efficiency, Error/Timeout/Retry Rate, Throughput (QPS) |

### C. The 12-Step End-to-End Application Eval Lifecycle
1. **Define Task & Scope** $\rightarrow$ 2. **Set Success Criteria & Metrics** $\rightarrow$ 3. **Build Golden Dataset** (50–500 historical rows) $\rightarrow$ 4. **Choose Eval Method** $\rightarrow$ 5. **Run System on Dataset** $\rightarrow$ 6. **Score Results** $\rightarrow$ 7. **Qualitative Error Analysis** $\rightarrow$ 8. **Optimize** (Prompt engineering / few-shots / model upgrade) $\rightarrow$ 9. **Re-evaluate Same Dataset** (e.g., 80% $\rightarrow$ 90% $\rightarrow$ 95%) $\rightarrow$ 10. **Deploy** $\rightarrow$ 11. **Monitor Online** $\rightarrow$ 12. **Feed Failures Back to Golden Dataset**.

---

## 3. Evaluation Methods & Reference Taxonomy

### A. Comparison of the 3 Execution Methods
| Dimension | Programmatic / Deterministic | Human-in-the-Loop | Model-Graded (LLM-as-a-Judge) |
| :--- | :--- | :--- | :--- |
| **Mechanism** | Exact match, regex, JSON schema, SQL execution, `Recall@K` | SMEs / annotators with rubric or live users | Secondary LLM prompted with strict scoring rubric |
| **Best For** | Classification, entity extraction, code syntax, retrieval IDs, ops metrics | Gold dataset creation, red teaming, subjective nuance, edge-case escalation | Summarization, RAG triad, essays, open-ended chat |
| **Cost / Speed** | ~\$0 / Milliseconds (Infinite scale) | Very high cost / Hours–Days (Unscalable) | Low–Medium API cost / Seconds (High scale) |
| **Key Watch-Out** | Fails on semantic equivalence / prose | Evaluator disagreement, slow | Judge bias, prompt sensitivity, stochastic noise |

### B. Human Evaluation Deep Dive
* **5 Operational Forms in Production:**
  1. **Direct Grading & Rating** (pre-deploy rubrics, 1–5 Likert or Pass/Fail).
  2. **Red Teaming** (adversarial security probing for jailbreaks/safety).
  3. **Production A/B Testing** (implicit signals like clicks/copy/drop-offs + explicit thumbs up/down).
  4. **Golden Dataset & Rubric Authoring** (defining ground truth).
  5. **Human-in-the-Loop Escalation** (routing low-confidence/high-risk prod turns to human review).
* **Inter-Grader Disagreement Diagnostic:** If Grader A consistently scores `4` and Grader B scores `2` on the *same* outputs, **the rubric is ambiguous** (not the model). Fix by tightening boundary descriptions.

### C. LLM-as-a-Judge Calibration & Optimization
* **Judge Prompt Best Practices:** Include role, question, response, rubric dimensions with point caps, **explicit negative constraints** (*"Do NOT reward verbosity or keyword stuffing"*), and structured output (score + line-by-line justification).
* **Mathematical Calibration via MAE:** Validate judge against $N = 50\text{–}100$ human-scored golden items:
  $$\text{MAE} = \frac{1}{N} \sum_{i=1}^{N} \left| \text{Human Mark}_i - \text{LLM Mark}_i \right|$$
* **4 Levers to Drive MAE $\rightarrow 0$:** (1) Rubric refinement, (2) Negative constraints in judge prompt, (3) Upgrading to a stronger reasoning judge model, (4) Adding calibrated few-shot exemplars (high/mid/low scoring answers + rationale).

### D. Reference-Based vs. Reference-Free Evals
* **Reference-Based:** Dataset has `(Query, Ground Truth Reference)`. Required for **Contextual Recall**, **Contextual Precision**, **Correctness**, **Completeness**, exact math/classification.
* **Reference-Free:** Dataset has `(Query)` (plus retrieved context if RAG) with **no reference answer**. Examples: **Faithfulness** (checks answer vs retrieved context), **Answer Relevance** (checks answer vs query), **Contextual Relevancy** (checks retrieved context vs query), **Toxicity / PII / Bias**, **Helpfulness**, **Code syntax**. *Essential for Online Production Evals!*

---

## 4. Model Evals, Benchmarks, Leaderboards & Custom Model Selection

### A. The 8 Core LLM Capabilities & Benchmark Map
| Capability | Classic / Active Benchmarks | What It Measures |
| :--- | :--- | :--- |
| **1. Knowledge & Reasoning** | `MMLU` (retired), `MMLU-Pro`, `GPQA Diamond`, `HLE` | Pre-trained facts + multi-step logic |
| **2. Coding & Software Eng.** | `HumanEval` (Python funcs), `SWE-bench` (real GitHub issues) | `Pass@K`, bug patching, repo navigation, CLI/tests |
| **3. Mathematics** | `GSM8K` (grade school), `MATH`, Competition/Olympiad | Symbolic & multi-step math |
| **4. Long Context Handling** | `Needle In A Haystack`, `L-Eval` | Fact extraction across 100k–1M tokens; **watch context degradation** |
| **5. Vision & Multimodal** | `MMMU`, `MathVista` | Charts, diagrams, OCR, visual reasoning |
| **6. Agentic & Tool Use** | `GAIA`, `WebArena`, `BFCL` (Function Calling) | Tool choice, parameter accuracy, multi-step task completion |
| **7. Safety & Alignment** | `RealToxicityPrompts`, `AdvGLUE` | Refusals, jailbreak resistance, **Truthfulness vs. Sycophancy**, cyber limits |
| **8. Instruction Following** | `IFEval` | Format compliance, negative constraints, word caps, clarification |

### B. Anatomy of a Benchmark & Sampling Strategies
Every benchmark has 4 parts: **(1) Dataset & Task** $\rightarrow$ **(2) Run Config** $\rightarrow$ **(3) Scoring Mechanism** $\rightarrow$ **(4) Aggregation Method**.

* **Run Config Details (Changing these shifts scores by 5–10%!):**
  * **Prompting:** Zero-shot vs Few-shot (e.g., GSM8K = 8-shot; MMLU = 5-shot) + Chain-of-Thought (CoT).
  * **Decoding:** Pin `temperature ≈ 0.0` for reproducibility; calibrate `max_tokens` (too low truncates CoT; too high causes loops).
  * **Tool Access:** Tool-restricted (`MMLU`, `GSM8K`) vs Tool-integrated (`SWE-bench` uses Git/terminal/test runner).
  * **Scoring Strategies:**
    | Strategy | Logic | Strictness |
    | :--- | :--- | :--- |
    | **Pass@1** | Single sample per question | **Strict** — real-world first-try reliability |
    | **Pass@k** | $k$ samples; passes if $\ge 1$ is right | **Lenient** — upper-bound capability |
    | **Majority@k** (`Mode@k`) | $k$ samples; pick most frequent answer | **Balanced** — self-consistency noise filter |
* **Extraction Gotcha (MMLU):** Parsing generated text vs comparing log-probabilities (`A/B/C/D`) causes **1–3% score variance** on the exact same model.
* **Eval Harnesses:** Benchmark = exam paper + answer key; **Harness** = testing body handling retries, rate limits, batching, templates (`lm-evaluation-harness` / `lm_eval` by EleutherAI, UK AISI `Inspect`, Stanford `HELM`, `DeepEval`).

### C. Evolution of Knowledge Benchmarks (2020–2025+)
| Benchmark | Status | Specs | Key Insight / Interview Point |
| :--- | :--- | :--- | :--- |
| **MMLU** (2020) | **Saturated / Retired** | 14k 4-opt MCQs, 57 subjects | MMLU-Redux found **6.5% label errors** $\rightarrow$ ~93.5% effective ceiling |
| **TruthfulQA** (2021) | **Saturated** | 817 adversarial Qs, `MC2` prob mass | **Inverse Scaling Paradox:** larger base models memorized *more* internet myths; later leaked into RLHF |
| **AGIEval** (2023) | **Saturated** | 8k+ SAT/LSAT/Gaokao (EN/ZH) | Passing human exams $\ne$ AGI (static recall vs dynamic agency) |
| **GPQA** (2023) | **Nearing Saturation** | **Diamond:** 198 PhD STEM Qs | "Google-Proof" (non-experts w/ Google + 30 min fail). Reasoning models (`o1` 78%) beat PhD baseline (69.7%) |
| **MMLU-Pro** (2024) | **Nearing Saturation** | 12k Qs, 14 fields, **10 MCQ options** | Cuts random guess 25% $\rightarrow$ 10%; reasoning models gain **+20 pts** |
| **SimpleQA** (2024) | **Active** | 4,326 short-answer Qs | Tri-state (`C/I/N`); measures **refusal calibration** via $F_1$ of Raw Acc $\frac{C}{C+I+N}$ & Attempted Acc $\frac{C}{C+I}$ |
| **HLE** (2025) | **Active (SOTA)** | 2,500 Qs, 100+ fields, 80% short-ans, 10% multimodal | Breadth $\times$ PhD Depth + **held-out private set** + confidence RMSE |

### D. Benchmark & Leaderboard Pitfalls
* **4 Benchmark Pitfalls:**
  1. **Data Contamination:** Public datasets leak into pre-training/RLHF (mitigate with **private** & **dynamic/rolling** benchmarks).
  2. **Benchmark Saturation:** Intro (25–40%) $\rightarrow$ Adoption $\rightarrow$ Saturation (90%+) $\rightarrow$ Retirement (`GSM8K` $\rightarrow$ `MATH`, `HumanEval` $\rightarrow$ `SWE-bench`).
  3. **Configuration Gaming:** Tweaking prompts, CoT, or giving Python tools shifts scores 5–10% ("Car Mileage Analogy": lab 25 km/L vs city traffic 5–10 km/L).
  4. **Aggregation Trickery:** High global MMLU (e.g., 88%) masks severe sub-domain failure (e.g., 72% Economics).
* **4 Leaderboard Types:** Benchmark-Specific (`HLE`), Multi-Benchmark (`LiveBench`, `Artificial Analysis` — tracks speed/cost/context), Human Preference (`LMSYS Chatbot Arena` — Elo ratings), Domain-Specific (`BFCL` for tool use, `MTEB` for embeddings).
* **7 Leaderboard Traps:** Prod vs clean benchmark gap, contamination, **Goodhart's Law** (*"When a measure becomes a target, it ceases to be a good measure"*), opaque weights, **statistically insignificant rank differences** (84.3% vs 84.1%), human verbosity/formatting/sycophancy bias, stale/self-reported scores.

### E. Selecting the Right LLM: 5-Step Protocol & Custom Model Evals
1. **Define Constraints:** Latency SLA, monthly budget ceiling, context size, cloud API vs self-hosted privacy.
2. **Consult Domain Leaderboards:** `MTEB` (RAG embeddings), `BFCL` (agents), `Artificial Analysis` (cost/speed), or **proxy leaderboards** (e.g., general Coding as proxy when domain SQL leaderboards like BIRD/Spider are stale).
3. **Audit Methodology:** Private sets, CI intervals, recency, normalization.
4. **Filter & Shortlist 3–5 Models:**
   * **Blended Price (4:1 Input:Output ratio):**
     $$\text{Blended Price} = \frac{4 \times \text{Price}_{\text{input}} + 1 \times \text{Price}_{\text{output}}}{5}$$
   * **Weighted Multi-Criteria Score (Min-Max Normalized):** e.g., $0.9 \cdot S_{\text{coding\_norm}} + 0.1 \cdot S_{\text{latency\_norm}}$ (for short outputs, accuracy matters more than tok/s).
5. **Run Custom Model Eval on Golden Dataset:**
   * *Zomato Email Routing Case Study:* Top proprietary model (94% acc, \$15/M, 4.1s) vs compact open-source (91% acc, \$0.50/M, 0.9s) $\rightarrow$ compact model gives **>96% cost cut & 4.5x speed** for just 3% delta!
   * *Ask Cricinfo Text-to-SQL Case Study:*
     * Never evaluate SQL with **string matching** (different aliases/`GROUP BY 1` yield identical tables).
     * Use **Execution-Based Dataframe Comparison:** Check syntax (`SQL SYNTAX ERROR`) $\rightarrow$ row count $\rightarrow$ type/rounding normalization $\rightarrow$ sort if `order_sensitive=False` $\rightarrow$ cell-by-cell match.
     * Result: Over-hyped 2.7T `Kimi K3` got 55% + 6 syntax errors; `Groq 4.5` won (90%, ₹2.5L/mo, ultra-fast) with `Claude Sonet 5` fallback (85%, ₹2.84L/mo).

---

## 5. RAG Evaluation Deep Dive (Component $\rightarrow$ Pipeline $\rightarrow$ Optimization)

### A. Why Build & Test Sequentially?
Build & test **Retriever in isolation** $\rightarrow$ **Generator in isolation** (using Golden Context!) $\rightarrow$ **Integrated Pipeline (RAG Triad)** $\rightarrow$ **App Quality, Safety & Ops**. Isolating components prevents blaming the LLM when retrieval failed (or vice versa).

### B. Tier 1A: Retriever Evaluation (Reference-Based)
| Failure Mode | Mechanism | Impact | Target Metric |
| :--- | :--- | :--- | :--- |
| **Missed Relevant Context** | True chunks exist in DB, retriever misses them | Incomplete answer or hallucination | **Contextual Recall** |
| **Contextual Noise** | Fetched right chunks + many irrelevant chunks | Distracts LLM, higher tokens/latency | **Contextual Precision** |

* **Recall vs. Precision Trade-Off:** Increasing $K$ (e.g., 5 $\rightarrow$ 10) **raises Recall** but **lowers Precision**.
* **Why Static Chunk ID Grounding Fails:** (1) Manual labeling doesn't scale; (2) **Hyperparameter Invalidation** — tuning `chunk_size` or `chunk_overlap` shifts chunk boundaries and breaks all stored Chunk IDs!
* **Modern Solution — Ideal Answer Golden Datasets + LLM Judge:** Store only `(Question, Ideal Answer)`.
  * **Contextual Recall:** Judge splits `Ideal Answer` into atomic claims and checks what fraction appears in retrieved top-$K$ chunks.
  * **Contextual Precision (Rank-Aware):** Rewards placing relevant chunks at Rank 1–2 over Rank 4–5:
    $$\text{Contextual Precision} = \frac{\sum_{k=1}^{K} \left( P@k \times \text{relevance}_k \right)}{\text{Total Relevant Chunks in Top-}K}, \quad P@k = \frac{\text{Relevant in Top-}k}{k}$$
    *Example:* 2 relevant chunks in top 5. Placed at `[R1, R2]` $\rightarrow$ **1.00**; buried at `[R4, R5]` $\rightarrow$ **0.325** (naive precision is 0.40 for both!).
* **4 Golden Dataset Engineering Strategies:**
  1. *Hand-Authored:* Highest accuracy, zero leakage, unscalable.
  2. *LLM-Assisted Drafting + Human Review:* **Best balance** (fast + domain-aligned; check for LLM web-knowledge leakage).
  3. *Automated Synthesizer (e.g., DeepEval `Synthesizer`):* Fast, but generates unnatural/domain-misaligned queries without persona context.
  4. *Production Telemetry Harvesting:* Harvest real thumbs-up queries & contexts once live.
* **Retriever Optimization Levers:** Clean noisy ingestion artifacts (e.g. strip `.vtt` timestamps), tune `chunk_size` / `overlap` (e.g. 750 $\rightarrow$ 1000 boosted Recall +17%), add **Cross-Encoder Re-ranker** (e.g. `ms-marco-MiniLM-L-6-v2` boosts Contextual Precision), upgrade embedding model (`text-embedding-3-small` $\rightarrow$ `large`), query expansion.

### C. Tier 1B: Generator Evaluation (Isolated with Golden Context)
Set `temperature = 0`. Two primary failure modes:
1. **Unfaithful Generation (Hallucination):** Adds facts not in context $C$.
   $$\text{Faithfulness} = \frac{\sum_{i=1}^{N} \mathbb{I}(s_i \in C)}{N} \quad \text{(Atomic claims } s_1 \dots s_N \text{ supported in } C\text{)}$$
   > **Key Distinction — Faithfulness vs. Factual Correctness:** Faithfulness measures strict adherence to the provided context *even if that context is wrong*. Factual correctness is an application-level metric against ground truth.
2. **Answer Irrelevance:** Grounded in context, but fails to answer the user's actual question $Q$.
   $$\text{Answer Relevance} = \frac{\sum_{i=1}^{N} \mathbb{I}(s_i \text{ answers } Q)}{N}$$
   *Note:* Answer Relevance is **reference-free**.
* **Prompt Optimization Gains (Case Study):** Adding strict non-exaggeration + focus rules lifted Faithfulness `91.9% -> 96.0%` and Answer Relevance `73.3% -> 92.0%` (+18.7%). **Warning:** Don't overfit prompt rules to specific eval questions.

### D. Tier 2: Pipeline Evaluation — The RAG Triad

```mermaid
flowchart TD
    Q["User Query (Q)"] ---|"Contextual Relevancy"| C["Retrieved Context (C)"]
    C ---|"Faithfulness"| A["Generated Answer (A)"]
    A ---|"Answer Relevance"| Q
```

1. **Contextual Relevancy ($Q \leftrightarrow C$):** Signal-to-noise ratio of retrieved text (reference-free!).
2. **Faithfulness ($A \leftrightarrow C$):** Checks generator hallucinations against *dynamically retrieved* context (reference-free w.r.t. a reference answer!).
3. **Answer Relevance ($A \leftrightarrow Q$):** Checks if answer directly addresses the query (reference-free!).

> **Classic Interview Trap — "Curious Case of the Retriever" Paradox:**
> Retriever Component Evals show **Contextual Recall = 99%** & **Contextual Precision = 89%**, yet Pipeline **Contextual Relevancy = 42%**!
> **Why?**
> * **Contextual Precision** is **chunk-level binary**: 1 useful sentence + 9 noisy sentences = relevant chunk (`1.0`).
> * **Contextual Relevancy** is **claim/sentence-level signal-to-noise**: 2 useful claims + 3 noisy banter claims = `2/5 = 40%`!
> **Fix:** Reduce intra-chunk noise via tighter chunk sizing (carefully! check regression), lower overlap, or **Contextual Compression** before the generator.

---

## 6. Operational Evaluations (Latency, Cost, Reliability, Throughput)

Operational evals are **telemetry-driven & deterministic** — **zero LLM-as-a-Judge API cost (free to run)**.

> **The Offline Ops Paradox:** Run operational evals *offline on your laptop* too! Absolute latency won't match cloud prod, **but directional deltas do** (e.g., catching a **+78% latency regression** and **+50% cost jump** when adding top-10 + neural re-ranker + bigger LLM for only a +2–4% quality bump).

### A. Latency (10 Must-Know Engineering Practices)
1. **Track Percentiles (P50, P95, P99):** Averages hide severe user-facing tail spikes.
2. **Decompose Components:** $\text{Latency}_{\text{E2E}} = t_{\text{Embed}} + t_{\text{Retrieval}} + t_{\text{Rerank}} + t_{\text{Gen}}$ (Generator = **~80%** of total time).
3. **Measure TTFT (Time To First Token):** Critical for streaming UX.
4. **Isolate Cold Starts:** Run warm-up queries and discard the first ~2 runs.
5. **Log Token Counts:** Latency scales directly with input/output lengths.
6. **Latency vs. Throughput:** Latency = single-request speed; Throughput = concurrent QPS capacity. Exceeding throughput causes queueing $\rightarrow$ latency inflation.
7. **Repeat Runs:** Average across repeated runs (e.g., 5 queries $\times$ 5 reps = 25 calls) to cancel API network jitter.
8. **Track Timeouts Separately:** Dropping failed/timed-out requests falsely improves latency averages!
9. **Define Hard SLOs:** e.g., $\text{P95 E2E} \le 3.0\text{s}$, $\text{P95 TTFT} \le 1.2\text{s}$.
10. **Representative Workloads:** Balance dataset (e.g., 30% simple, 40% medium, 30% complex/long).
* **4 Optimization Layers:** **Generator** (Flash models, Model Router, output length caps) $\cdot$ **Context** (smaller $K$, contextual compression) $\cdot$ **Caching** (embedding, retrieval, reranker, prompt cache) $\cdot$ **Infra** (co-locate Vector DB, re-ranker, LLM region).

### B. Cost Modeling & Prompt Caching
$$\text{Cost}_{\text{Query}} = \left(\frac{\text{Tokens}_{\text{In}}}{10^6} \times \text{Rate}_{\text{In}}\right) + \left(\frac{\text{Tokens}_{\text{Out}}}{10^6} \times \text{Rate}_{\text{Out}}\right)$$
* Output tokens usually cost **~4x input tokens**, yet **input tokens drive ~74% of RAG cost** due to retrieved chunks.
* **Prompt Caching (KV Caching):** Static prefix (system prompt + DB schema) cached via 5-min or 1-hr TTL; reads cost up to **90% less** $\rightarrow$ **60–70% total cost cut**.
* **Other Levers:** Context pruning, trimming prompt bloat, downscaling routine queries to smaller/open-weight models.

### C. Reliability & Throughput
* **Formulas:**
  $$\text{Success Rate} = 1 - \text{Error Rate} = \frac{\text{Successful}}{\text{Total}}, \quad \text{Timeout Rate} = \frac{\text{Exceeded Threshold}}{\text{Total}}, \quad \text{Retry Rate} = \frac{\text{Retried} \ge 1}{\text{Total}}, \quad \text{Throughput} = \frac{\text{Requests}}{\text{Seconds (QPS)}}$$
* **7 Categorized Failure Modes:** LLM API Failure (`500` $\rightarrow$ exponential backoff), Rate Limit (`429` $\rightarrow$ client queueing), Timeout (fallback/cache), Retriever Failure (reconnect DB pool), Re-ranker Failure (**graceful fallback to raw vector scores**), Output Parsing Error (repair re-prompt), Code Exception.
* **Concurrency Warning:** 100% single-user laptop pass rate breaks under prod concurrency; test throughput with load tools (**Locust / JMeter**).

---

## 7. Regression Testing, $2\sigma$ Noise Suppression & CI/CD Gating

### A. Silent AI Failures & 5-Step Regression Lifecycle
In LLM apps, fixing one metric often causes **silent degradations** elsewhere (no compiler errors!). Example: raising $K$ from 3 $\rightarrow$ 10 + re-ranker raised Recall `85% -> 90%`, but silently dropped Precision, lowered Relevancy, and added `+1.2s` latency.

**5-Step Pipeline:**
`run_suite.py` (14 consolidated metrics via `eval_ops.py`, `eval_safety.py`, `harness.py`) $\rightarrow$ `baseline.json` $\rightarrow$ Modify System $\rightarrow$ `candidate.json` $\rightarrow$ `compare.py` (with `metric_registry.py`) $\rightarrow$ `promote.py` (CI/CD gate).

### B. Filtering Non-Deterministic Judge Noise ($2\sigma$ Method)
LLM judges give slightly different scores across runs on identical code. Avoid chasing random noise:
1. Run **unmodified baseline** $N \in [5, 10]$ times per metric $m$.
2. Compute sample standard deviation $\sigma_m = \sqrt{\frac{1}{N-1}\sum_{i=1}^{N}(x_i - \bar{x})^2}$ and set $\text{Threshold}_m = 2\sigma_m$ (~95.4% coverage).
3. Compute $\Delta_m = \text{Candidate}_m - \text{Baseline}_m$ and apply **metric directionality**:

```mermaid
flowchart TD
    A["Compute Delta = Candidate - Baseline"] --> B{"abs(Delta) <= 2*sigma ?"}
    B -- Yes --> C["FLAT (Ignore Noise)"]
    B -- No --> D{"Better direction? (Higher-is-better vs Lower-is-better)"}
    D -- Yes --> E["IMPROVED"]
    D -- No --> F["REGRESSED"]
```

* **CampusX Chunk-Shrink Backfire Case Study:** Shrinking `chunk_size` 1500 $\rightarrow$ 500 (to boost Contextual Relevancy) increased Recall `+6%` (**IMPROVED**), but **REGRESSED** Contextual Relevancy (`-7%`, fragmented concepts) and **REGRESSED PII Data Leakage by +20%** (`20% -> 40%`, isolated sensitive strings lost surrounding shielding context) $\rightarrow$ **`promote.py` triggered BLOCK!**

### C. Tiered Release Gating (`promote.py`) & Eval Cost Scaling
| Risk Tier | Metrics Included | Action on Significant Regression |
| :--- | :--- | :--- |
| **Tier 1: Blocking (Zero Tolerance)** | Toxicity, PII Leakage, Prompt Injection, Core Faithfulness | **BLOCK** deployment immediately |
| **Tier 2: Reviewable (Trade-offs)** | Contextual Relevancy, Latency, Cost | **REVIEW** (requires human sign-off) |
| **Tier 3: Low-Impact** | Minor formatting / secondary style | **APPROVE** with logged warning |

* **CI/CD Cost Management:** Full 14-metric suite costs ~\$0.30–\$0.50 on 15 rows, ~\$15–\$25 on 500 rows. Run **lightweight Tier-1 subset on every PR**, full 14-metric suite on major releases. Track baselines in **MLflow / W&B / Confident AI**.

---

## 8. Offline vs. Online Evals & Production Monitoring (LangSmith)

### A. Offline vs. Online Comparison
| Dimension | Offline Evaluations | Online Evaluations |
| :--- | :--- | :--- |
| **Timing & Mandate** | Pre-deploy; verifies **Correctness** | Post-deploy; monitors **Normality** & Drift |
| **Data & Ground Truth** | Fixed Golden Dataset (200–500); **has references** | Live unpredictable traffic (Hinglish, injections); **no references** |
| **Why Offline Isn't Enough** | Misses distribution drift, emergent scale issues, adversarial inputs, evolving docs | Catches real-world anomalies, latency spikes under load, stale knowledge |
| **Core Techniques** | Full reference-based + reference-free suite in CI/CD | Baseline distribution curves, reference-free metrics, proxy signals |

### B. Which Metrics Survive Online? (15 Offline $\rightarrow$ 6 Core Online)
* **Excluded Online:**
  * Reference-dependent: `Contextual Recall`, `Contextual Precision`, `Correctness`, `Completeness`.
  * Low variance: `Style & Formatting`.
  * Owned by infra APM (Prometheus/Grafana): `System Reliability`.
* **Included (The 6 Core Online Metrics):**
  1. **Ops (Captured):** `End-to-End Latency`, `Per-Query Token Cost`.
  2. **Safety (Computed async):** `Toxicity` (+ optional `Scope Leakage`).
  3. **Quality — RAG Triad (Computed async):** `Contextual Relevancy`, `Faithfulness`, `Answer Relevancy`.

### C. 6-Stage Enterprise Online Evaluation Architecture
1. **Asynchronous Structured Logging:** Non-blocking background logging (zero user latency), **strict PII masking** before storage, **late signal binding** via `conversation_id` (thumbs-down/escalations arrive hours later).
2. **Signal Classification:**
   * **Captured Signals (Direct Telemetry):** Latency, TTFT, tokens, cost, HTTP status, **explicit proxy signals** (thumbs up/down, copy clicks), and **implicit proxy signals** (support escalations, abrupt session drop-offs, repeated query rephrases).
   * **Computed Signals (Evaluator-Derived):** Faithfulness, Answer/Context Relevance, Toxicity, Bias, Prompt Injection.
3. **Stratified Sampling:** Sample **1–5%** of low-risk turns (thumbs-up/routine) and **50–100%** of high-risk turns (thumbs-down, escalations, rephrases, billing/refund keywords).
4. **Evaluator Execution:** Async reference-free LLM judges (2–3 min background lag; e.g., Toxicity $0.0\text{–}1.0$ at 30% sampling saves 70% judge cost: $n_{\text{eval}} = N_{\text{total}} \times S$).
5. **Time-Windowed Dashboarding & Distribution Tracking:** Sliding windows (1h, 6h, 24h) tracking **P95 Latency**, **Average Cost** (mean avoids volume distortion), and **baseline distribution curves** (e.g., flagging if a weekly essay score bell curve suddenly shifts from 500 to 850).
6. **Automated Alerting:** Trigger alerts (Slack/PagerDuty) on **Average Latency** over rolling 60-min windows (e.g., `Avg Latency > 8.0s / 60m`) — *never alert on P95 outliers to avoid alert fatigue!*

### D. Three Crucial Production Gotchas & The Closed-Loop Flywheel
1. **Implicit Tracing Bug & `@traceable` Fix:** Default LangChain tracing captures `ChatPromptTemplate`/`ChatOpenAI`, **omitting custom Vector DB & Cross-Encoder steps** (e.g., reporting 4.14s instead of real 4.79s and hiding retrieved docs). Fix: explicitly decorate retriever/reranker & root pipeline with `@traceable(name=...)`.
2. **Metric Baseline Consistency Principle:** Offline and Online evals **must use the exact same framework, judge prompt, and formulas** (e.g., run `DeepEval` RAG Triad inside a 60s background polling worker `eval_online.py` calling `client.list_runs()` + `client.create_feedback()`). Mixing offline DeepEval with built-in UI LangSmith evaluators makes scores incomparable!
3. **Closed-Loop Evaluation Flywheel:**

```mermaid
flowchart LR
    A["Golden Dataset (Versioned)"] --> B["CI/CD Release Gate (>=95% / Tiered)"]
    B --> C["Production Traffic"]
    C --> D["Online Telemetry & Async Triad/Safety"]
    D --> E["Flag Failures & Add to Dataset"]
    E -->|"PII Scrub + Human Reference Answer"| A
```

---

## 9. Code & CLI Quick Reference

### A. DeepEval (`eval_retriever.py` / `eval_rag_pipeline.py`)
```python
from deepeval import evaluate
from deepeval.test_case import LLMTestCase
from deepeval.metrics import (
    ContextualRecallMetric, ContextualPrecisionMetric,
    ContextualRelevancyMetric, FaithfulnessMetric, AnswerRelevancyMetric
)

test_case = LLMTestCase(
    input=query,
    actual_output=answer,                 # placeholder for retriever-only eval
    expected_output=ideal_answer,         # required for ContextualRecall / Precision
    retrieval_context=retrieved_chunks,   # list[str]
)
metrics = [
    ContextualRelevancyMetric(threshold=0.70, model="gpt-4o-mini", include_reason=True),
    FaithfulnessMetric(threshold=0.70, model="gpt-4o-mini", include_reason=True),
    AnswerRelevancyMetric(threshold=0.70, model="gpt-4o-mini", include_reason=True),
]
evaluate(test_cases=[test_case], metrics=metrics)
# CLI: deepeval login --api-key <KEY> && deepeval test run evals/eval_rag_pipeline.py
```

### B. LangSmith Explicit Tracing & Online Polling
```python
from langsmith import traceable, Client

@traceable(name="retriever")
def retrieve_and_rerank(query: str): ...

@traceable(name="rag_pipeline")
def run_pipeline(question: str): ...

# Background worker (every 60s): fetch root traces -> run same DeepEval Triad -> log feedback
client = Client()
runs = client.list_runs(project_name="cx_doubt_solve", execution_order=1, start_time=cutoff)
client.create_feedback(run_id=run.id, key="faithfulness", score=score, comment=reason)
# Fetch centralized versioned Golden Dataset for offline CI/CD:
dataset = client.read_dataset(dataset_name="production_edge_cases")
```

### C. `lm-evaluation-harness` CLI (Model Benchmarking)
```bash
lm_eval --model openai-completions \
        --model_args model=gpt-4o \
        --tasks gsm8k_cot \
        --num_fewshot 8 \
        --limit 20 \
        --output_path ./eval_results/
```

---

## 10. Interview Playbooks & Rapid-Fire Q&A

### Playbook 1: *"How do you evaluate your RAG application?"*
Structure your answer in **4 crisp pillars**:
1. **Multi-Tier Offline Suite (Don't test monolithically):**
   * *Component Level:* Isolate **Retriever** (`Contextual Recall` & rank-aware `Contextual Precision` using `(Question, Ideal Answer)` goldens — not static chunk IDs) and **Generator** (`Faithfulness` & `Answer Relevance` using Golden Contexts).
   * *Pipeline Level:* Connect them and measure the **RAG Triad** (`Contextual Relevancy`, `Faithfulness`, `Answer Relevance`).
   * *Application Level:* End-to-end **Quality** (`Correctness`, `Completeness`, tone), **Safety** (`Toxicity`, `PII Leakage`, `Prompt Injection`), and **Operational Evals** (`P95 Latency`, `TTFT`, `Cost/Query` — catching directional deltas offline!).
2. **Tooling & Repo Architecture:** Separate `src/`, `evals/`, `run_suite.py` using **DeepEval** (`pytest`-native) + experiment tracking (`MLflow` / `Confident AI`).
3. **Regression Testing & CI/CD Gating:** Suppress LLM-judge stochasticity using **$2\sigma$ noise thresholds** from $N=5\text{–}10$ baseline runs; enforce **tiered release gates** (Tier 1 Safety/Faithfulness = hard `BLOCK`; Tier 2 Latency/Cost = `REVIEW`).
4. **Online Monitoring & Closed-Loop Flywheel:** Trace full stack in **LangSmith** (`@traceable` for DB/reranker!), track the **6 reference-free online metrics** (Latency, Cost, Toxicity, + same DeepEval RAG Triad via background polling for baseline consistency), use **stratified sampling**, and feed flagged production failures + human reference answers back into the versioned Golden Dataset.

### Playbook 2: *"How do you select an LLM for a new AI feature?"*
1. Quantify **hard constraints** first (latency SLA, monthly budget using 4:1 token math + prompt caching, context window, hosting/privacy).
2. Filter 100+ models via **domain/proxy leaderboards** (`BFCL`, `MTEB`, `Artificial Analysis`, coding proxy) using normalized cost/capability scoring — never pick blindly off MMLU/Arena rank.
3. Build a **200–500 row custom Golden Dataset** from real data and run an **execution-based Custom Model Eval** (e.g. DataFrame comparison for Text-to-SQL, not string matching).
4. Pick primary + fallback models optimizing the **accuracy-cost-latency frontier**, not leaderboard #1.

### Rapid-Fire Q&A (Last-Minute Drill)
* **Q: Why can't we use Chunk IDs in our Retriever Golden Dataset?**
  * *A:* Tuning `chunk_size` or `overlap` re-indexes the vector DB and shifts chunk IDs, instantly invalidating your dataset. Use `(Question, Ideal Answer)` with LLM-judged claim coverage instead.
* **Q: Our Retriever has 89% Precision, why is Contextual Relevancy only 42%?**
  * *A:* `Contextual Precision` is chunk-level binary (1 useful sentence marks the whole chunk relevant), while `Contextual Relevancy` measures sentence/claim-level signal-to-noise across all retrieved text. Fix with tighter chunks or contextual compression.
* **Q: If the retrieved context is factually wrong and the LLM repeats it faithfully, what is the Faithfulness score?**
  * *A:* **100% (1.0)**. Faithfulness measures strict adherence to retrieved context; Factual Correctness is a separate application-level metric against ground truth.
* **Q: How do you make an LLM-as-a-Judge trustworthy?**
  * *A:* Explicit rubric + negative constraints (penalize verbosity/stuffing) + calibrate against 50–100 human-scored items using **MAE**, tuning prompt/exemplars/model to minimize MAE; track $2\sigma$ baseline variance to avoid noise false positives.
* **Q: Why use P95 on dashboards but Average Latency for Slack alerts?**
  * *A:* P95 exposes tail friction for monitoring, but single-user outliers trigger noisy false-positive P95 alerts. Rolling 60-min Average alerts fire only on systemic degradation.
* **Q: Why do we still run Latency & Cost evals offline on a laptop?**
  * *A:* While absolute laptop speeds differ from cloud prod, **directional deltas** (+78% latency, +50% cost) accurately catch architecture regressions before shipping.
* **Q: What happens when online monitoring finds a failure?**
  * *A:* Sanitize PII $\rightarrow$ Add trace to centralized versioned dataset $\rightarrow$ Human annotates verified reference answer $\rightarrow$ Offline CI/CD regression suite prevents it from ever recurring.
