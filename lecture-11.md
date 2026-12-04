# Selecting the Right LLM for Your AI App: Custom Model Evals & Selection Architecture

---

## 1. Foundations of LLM Model Selection

### The Strategic Shift from Benchmarks to Custom Evals
In the lifecycle of Large Language Model (LLM) engineering, evaluations are divided into two fundamental operational paradigms: **Model Evals** and **Application Evals**. Model Evals assess the foundational capabilities of base models, but they are further split into two distinct methodologies:

* **Generic Benchmarks**: Standardized public test suites (such as MMLU for general knowledge, GSM8K for mathematics, or HumanEval for coding) designed to evaluate base model capabilities across broad domains.
* **Custom Model Evals**: Application-specific evaluation pipelines where candidate LLMs are executed directly against a proprietary dataset and task scenario to determine which model serves as the optimal brain for a specific product.

While public benchmarks provide an initial coarse filter to identify top-performing model families, they cannot answer the ultimate engineering question: *Which specific model yields the highest accuracy, lowest latency, and best cost efficiency for a specific production workload?* To answer this, AI engineers must construct and execute Custom Model Evals.

```mermaid
flowchart TD
    E[LLM Evaluations] --> M[Model Evals]
    E --> A[Application Evals]
    M --> G[Generic Benchmarks<br/>MMLU, GSM8K, HumanEval]
    M --> C[Custom Model Evals<br/>your own data and task]
    C --> S[Pick the best model for the app]
```

### Case Study: ESPN Cricinfo "Ask Cricinfo" Text-to-SQL Application
To demonstrate the complete lifecycle of running Custom Model Evals, this document analyzes an end-to-end engineering case study based on building a live **Text-to-SQL analytics system** for ESPN Cricinfo. 

During live cricket matches (such as the Indian Premier League), millions of fans follow live ball-by-ball commentary feeds. Users frequently submit complex statistical queries—such as *"Which bowler has the best economy rate among bowlers who have bowled at least 500 legal balls?"* or *"How many runs has Virat Kohli scored against Jasprit Bumrah in IPL matches?"*

Historically, answering these queries required human data analysts sitting alongside live commentators to manually draft SQL queries against Cricinfo's proprietary database. This manual workflow created severe scalability bottlenecks during high-traffic matches. To remove this bottleneck, the engineering team designed **Ask Cricinfo**: an automated feature that receives natural language text from users, injects the relational database schema into an LLM prompt, generates a syntactically valid SQL query (specifically SQLite syntax), executes the query against the backend database, and returns the structured result table to the live commentary feed.

```mermaid
flowchart LR
    U[User question] --> P[Inject schema into prompt]
    P --> L[LLM generates SQL]
    L --> D[(cricinfo.db)]
    D --> R[Result table]
    R --> F[Live commentary feed]
```

Before deploying such a system to production, the engineering team must systematically evaluate available LLMs to select the single best model for the Text-to-SQL task.

---

## 2. Stage 1 — Requirement Gathering & Engineering Calculations

Every model selection workflow begins by formalizing explicit product and engineering requirements across five operational dimensions: Task Definition, Cost Ceiling, Latency Tolerances, Context Window Needs, Deployment/Privacy Constraints, and Correctness Criteria.

### Business Context & Cost Ceiling Math
The Ask Cricinfo feature operates primarily as a user retention driver. Higher user engagement during live matches increases time-on-site, leading to higher ad impressions and increased digital revenue. The engineering manager and product business lead establish a hard monthly cost ceiling of **₹3,000,000 (₹3 Lakhs/month)**.

To evaluate whether candidate models fit within this financial constraint, AI engineers must calculate expected token consumption per query and map it against forecasted traffic.

#### Token Breakdown & Financial Model
* **System Prompt & Schema Payload**: The prompt includes system instructions and the full database schema definitions (two primary tables: `matches` containing match metadata and `deliveries` containing ball-by-ball records). This static payload comprises **352 tokens** (rounded to **400 input tokens** to accommodate minor variations in user questions).
* **Generated Output Payload**: The expected output is strictly a clean SQL query, averaging **100 output tokens**.
* **Total Token Payload per Request**: 500 tokens (400 input tokens : 100 output tokens, establishing a **4:1 input-to-output token ratio**).
* **Traffic Forecast**: An estimated average of **50,000 queries per day** during peak match periods (~1,500,000 queries per month).
* **Foreign Exchange Rate**: Implemented at an operational conversion rate of **$1 USD = ₹95 INR**.

#### Cost Calculation for Frontier Models (e.g., Claude Fable 5)
When evaluating top-tier flagship models like Claude Fable 5, the provider API rates are $10.00 per million input tokens and $50.00 per million output tokens:

1. **Per-Query Cost Calculation**:
   $$\text{Cost}_{\text{input}} = \frac{400 \times \$10.00}{1,000,000} = \$0.0040 \text{ USD}$$
   $$\text{Cost}_{\text{output}} = \frac{100 \times \$50.00}{1,000,000} = \$0.0050 \text{ USD}$$
   $$\text{Cost}_{\text{query}} = \$0.0040 + \$0.0050 = \$0.0090 \text{ USD/query}$$

2. **Daily & Monthly Cost Projections**:
   $$\text{Cost}_{\text{daily}} = 50,000 \times \$0.0090 = \$450.00 \text{ USD/day}$$
   $$\text{Cost}_{\text{monthly}} = 30 \times \$450.00 = \$13,500.00 \text{ USD/month}$$

3. **Conversion to Local Currency (INR)**:
   $$\text{Cost}_{\text{monthly (INR)}} = \$13,500.00 \times 95 = \mathbf{\text{₹}1,282,500} \quad (\approx \text{₹}12.82 \text{ Lakhs/month})$$

**Conclusion**: Claude Fable 5 exceeds the ₹3 Lakhs monthly budget by over 4x ($\approx 427\%$). Consequently, flagship tier models in this pricing bracket are rejected during preliminary requirement screening.

```mermaid
flowchart TD
    A[Candidate model] --> B[Compute per-query token cost]
    B --> C[Project monthly spend in INR]
    C --> D{Within ₹3L budget?}
    D -->|Yes| E[Keep for shortlist]
    D -->|No| F[Reject or apply prompt caching]
```

### Financial Optimization via Prompt Caching
To mitigate high token costs, providers offer **Prompt Caching** (backed by Key-Value / KV caching mechanisms within the transformer attention layers). Because the database schema and system prompt remain identical across all 50,000 daily queries, the static 400-token prefix can be written once to server cache and read on subsequent requests.

* **Cache Refresh Cycles**: Providers typically offer 5-minute or 1-hour cache write windows. For high-volume live traffic (50,000 queries/day), a 5-minute refresh cycle ensures near-continuous cache hits.
* **Cache Economics**: Initial cache writes carry a higher processing fee (e.g., $12.50 / M tokens), but subsequent cache reads drop by up to 90% (e.g., $1.00 / M tokens).
* **Impact**: Prompt caching reduces monthly token spend on static schema payloads by 60%–70%, potentially bringing models originally costing ₹6–7 Lakhs down into the ₹2–3 Lakh budget window.

### Non-Cost Requirement Dimensions
* **Latency Limits**: System response time must remain strictly under **2 to 3 seconds**. During live sports commentary, user curiosity is fleeting; high latency or extended reasoning traces lead to immediate user dropoff. Heavy reasoning models with protracted internal chain-of-thought steps are unsuitable.
* **Context Window Needs**: Low priority. Each Text-to-SQL query is an independent, single-turn interaction without multi-turn conversational history or massive document retrieval. Models with modest context windows (e.g., 8k–32k tokens) are fully sufficient.
* **Deployment & Infrastructure Privacy**: Public API endpoints (e.g., OpenAI, Anthropic, Groq) are preferred over self-hosted open-source deployments. Public APIs provide superior infrastructure reliability, auto-scaling, and high availability without requiring a dedicated MLOps team.
* **Correctness & Accuracy Criteria**: Critical. Cricket fans are highly analytical and sensitive to statistical errors. Generating an invalid SQL query or hallucinating incorrect numbers (e.g., outputting Jasprit Bumrah as the top run-scorer) causes immediate public embarrassment on social media and damages brand equity. Zero-hallucination execution is mandatory.

---

## 3. Stage 2 — Leaderboard Filtration & Model Shortlisting

### Why Dedicated Text-to-SQL Leaderboards Fail
When attempting to shortlist candidate models, AI engineers first consult domain-specific benchmarks like BIRD SQL, Spider, or LiveSQL Bench. However, practical evaluation reveals critical limitations:
1. **Stale Model Registries**: Domain benchmarks are frequently outdated, lacking the newest frontier or open-weight releases.
2. **Custom Harness Artifacts**: Many entries reflect specialized fine-tuned models or complex compound agent harnesses rather than raw, directly accessible API models.
3. **Unverified Evaluation Data**: Benchmark scoring methodologies often lack transparency regarding test dataset freshness.

### Using Coding Leaderboards as a Proxy
To overcome stale domain leaderboards, engineers treat general **Coding Capability** as a direct proxy (alias) for Text-to-SQL proficiency. SQL generation is fundamentally a structured code synthesis task. Aggregated coding leaderboards (such as `LLMstats.com`) provide real-time ratings across hundreds of models, incorporating speed, context size, and pricing.

### The Blended Price Metric (4:1 Ratio)
Leaderboards synthesize input and output pricing into a single **Blended Price per Million Tokens** using fixed weighting ratios:

$$\text{Blended Price} = \frac{4 \times \text{Price}_{\text{input}} + 1 \times \text{Price}_{\text{output}}}{5}$$

Because the Ask Cricinfo prompt structure features exactly 400 input tokens to 100 output tokens (a 4:1 ratio), the leaderboard's 4:1 blended price metric provides a mathematically exact representation of real-world operational costs.

### Filtration & Normalization Algorithm
To shortlist 5 to 10 candidate models from an initial pool of 146 models, engineers execute a multi-step filtration and scoring script:

1. **Hard Cost Ceiling Filter**: Eliminate all models with projected monthly spend exceeding ₹500,000 (₹5 Lakhs).
2. **Feature Normalization**: Normalize Coding Rating ($S_{\text{coding}}$) and Throughput Speed ($S_{\text{latency}}$, characters/second) into a normalized $[0, 1]$ range using Min-Max scaling:
   $$S_{\text{norm}} = \frac{S - S_{\min}}{S_{\max} - S_{\min}}$$
3. **Weighted Score Assignment**:
   $$\text{Overall Score} = 0.9 \times S_{\text{coding\_norm}} + 0.1 \times S_{\text{latency\_norm}}$$
   *Rationale*: Coding correctness is weighted at 90%, while throughput speed is weighted at 10%. Because SQL query completion outputs are short (~100 tokens), model throughput speed has a minor impact on total latency compared to initial time-to-first-token.

```mermaid
flowchart LR
    A[146 models] --> B[Cost ceiling filter<br/>≤ ₹5L per month]
    B --> C[Min-Max normalize<br/>coding + speed]
    C --> D[Score = 0.9 coding + 0.1 speed]
    D --> E[Top 5–10 shortlist]
```

### Shortlisted Candidate Models Summary

| Candidate Model | Developer / Provider | Monthly Cost (Est.) | Key Trait / Selection Rationale |
| :--- | :--- | :--- | :--- |
| **GPT 5.6 Tera** | OpenAI | ~₹400,000 | Top-ranked benchmark baseline model; high capability baseline. |
| **Kimi K3** | Moonshot AI | ~₹300,000 | 2.7T parameter open-weights model; claims flagship performance at 1/3 cost. |
| **Groq 4.5** | Groq LPU API | ~₹250,000 | Ultra-fast LPU inference engine; highly cost-effective API. |
| **Claude Sonet 5** | Anthropic | ~₹284,000 | Balanced capability and speed; enterprise-grade API reliability. |
| **MiniMax M3** | MiniMax | ~₹100,000 | Low-cost open-weight alternative; evaluates budget efficiency limits. |

---

## 4. Stage 3 — End-to-End Custom Model Evaluation Pipeline

The core of custom model evaluation is executing candidate models against a curated, validated **Golden Dataset** and scoring their outputs using an automated execution engine.

### The 12-Step Pipeline Architecture

1. **Raw Data Ingestion**: Download historical IPL match records (2008–2024). Filter evaluation data to 2020–2024 to maintain crisp, manageable database tables.
2. **Database Ingestion (`db.py`)**: Parse raw CSVs (`deliveries.csv`, `matches.csv`) and build a local relational SQLite database (`cricinfo.db`).
3. **Schema Extraction (`schema_extractor.py`)**: Programmatically parse the SQLite database structure to export `schema.sql`. This file contains `CREATE TABLE` DDL statements and data types required for system prompt injection.
4. **Golden Dataset Curation (`golden_dataset_generator.py`)**: Curate 20 highly complex, representative natural language questions paired with hand-crafted SQL queries written and verified by senior data analysts. The dataset includes explicit difficulty metadata (hard/brutal), expected row counts, and order-sensitivity flags.
5. **Golden Query Validation**: Programmatically execute all 20 gold SQL queries against `cricinfo.db` to verify that zero syntax or semantic errors exist in the reference dataset (100% pass rate requirement).
6. **CSV Dataset Export (`make_golden_dataset.py`)**: Serialise the validated evaluation pairs into `golden_hard.csv`.
7. **Pipeline Dry Run (`first_test.py`)**: Execute a single end-to-end test query through a baseline LLM (e.g., GPT-4o) to verify prompt injection, API connectivity, and SQL extraction logic.
8. **Multi-Model API Gateway (`model_open_router_slug.py`)**: Configure unified API routing via OpenRouter to access diverse candidate models (OpenAI, Anthropic, Groq, Moonshot AI, MiniMax) through a standardized interface.
9. **Result Set Evaluation Engine (`evaluator.py`)**: Construct an automated execution-based evaluation engine to score generated SQL queries against gold reference queries.
10. **Main Orchestration Loop (`main.py`)**: Iterate through all 5 candidate models, passing the 20 golden questions sequentially, capturing generated SQL, running queries against SQLite, and sending dataframes to the evaluator.
11. **Metrics Logging & Summary**: Record pass/fail outcomes, syntax errors, data mismatches, and overall accuracy percentages per model.
12. **Final Model Selection**: Analyze trade-offs between accuracy, latency, and cost to make the final architectural decision.

```mermaid
flowchart TD
    A[1–2. Ingest IPL data<br/>build cricinfo.db] --> B[3. Extract schema.sql]
    B --> C[4–6. Curate, validate, export<br/>20-question golden set]
    C --> D[7. Dry run with baseline model]
    D --> E[8–10. Run 5 models via OpenRouter<br/>execute and score each SQL]
    E --> F[11. Log accuracy, errors, cost]
    F --> G[12. Select final model]
```

### Result Set Evaluator Engine Logic (`evaluator.py`)

#### Why String Matching Fails
Comparing an LLM's generated SQL query to a gold reference query using string comparison (or character-by-character matching) is fundamentally flawed. In SQL, multiple distinct syntactic expressions yield identical data results. For example:

```sql
-- Gold Query written by Analyst:
SELECT batter, SUM(batsman_runs) AS total_runs 
FROM deliveries 
GROUP BY batter 
HAVING total_runs > 1000 
ORDER BY total_runs DESC;

-- Valid LLM Generated Query:
SELECT d.batter, sum(d.batsman_runs) 
FROM deliveries d 
GROUP BY 1 
HAVING sum(d.batsman_runs) > 1000 
ORDER BY 2 DESC;
```

Though textually distinct, both queries produce the exact same answer table. Evaluating string equivalence would falsely mark the valid LLM query as a failure.

#### Execution-Based Dataframe Comparison Protocol
To evaluate correctness accurately, `evaluator.py` executes both queries against `cricinfo.db` and compares the resulting pandas DataFrames ($DF_{\text{generated}}$ vs $DF_{\text{gold}}$) using a strict multi-stage algorithm:

1. **Row Count Verification**:
   $$\text{If } \text{Rows}(DF_{\text{generated}}) \neq \text{Rows}(DF_{\text{gold}}) \implies \mathbf{MISMATCH}$$
   If row counts differ, the generated query failed to capture the dataset constraints.
2. **Type & Precision Normalization**: Convert numeric types to unified formats (e.g., aligning float `2.0` with integer `2`) and round floating-point calculations (e.g., aligning `2.999` with `2.99`) to prevent false mismatches caused by subtle engine rounding.
3. **Order Sensitivity Handling**:
   * If the gold query specifies `order_sensitive = False` (no explicit `ORDER BY` requirement), both dataframes are sorted deterministically across all columns before comparison.
   * If `order_sensitive = True` (explicit `ORDER BY` required, such as "Top 5 batters"), dataframes are evaluated in their exact returned row order.
4. **Value-Level Equivalence**: Compare normalized dataframe tuples row-by-row. If all cell values match perfectly, score the evaluation as a **MATCH (PASS)**; otherwise, score as a **MISMATCH (FAIL)**.
5. **Syntax Exception Catching**: If the LLM generates unparseable SQL that triggers a database driver exception, log the result as a **SQL SYNTAX ERROR**.

```mermaid
flowchart TD
    A[Execute generated SQL] --> B{Syntax valid?}
    B -->|No| C[SQL SYNTAX ERROR]
    B -->|Yes| D{Same row count as gold?}
    D -->|No| E[MISMATCH]
    D -->|Yes| F{Order sensitive?}
    F -->|Yes| G[Compare rows as returned]
    F -->|No| H[Sort all columns first]
    G --> I{All values equal?}
    H --> I
    I -->|Yes| J[PASS]
    I -->|No| E
```

---

## 5. Empirical Benchmark Results & Final Model Decision

The 5 shortlisted candidate models were evaluated across the 20 brutal questions in `golden_hard.csv`. The automated evaluation loop yielded the following performance metrics:

### Empirical Evaluation Results Table

| Candidate Model | Evaluation Pass Rate | Questions Passed | SQL Syntax Errors | Data Mismatches | Latency / Speed Profile | Monthly Cost (Est.) |
| :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| **Groq 4.5** | **90%** | **18 / 20** | **0** | **2** | Ultra-Fast | **~₹250,000** |
| **Claude Sonet 5** | **85%** | **17 / 20** | **0** | **3** | Extremely Fast | **~₹284,000** |
| **GPT 5.6 Tera** | 80% | 16 / 20 | 0 | 4 | Moderate | ~₹400,000 |
| **MiniMax M3** | 65% | 13 / 20 | 3 | 4 | Fast | ~₹100,000 |
| **Kimi K3** | 55% | 11 / 20 | 6 | 3 | Very Slow (Reasoning) | ~₹300,000 |

### Detailed Failure Mode Analysis

#### 1. Kimi K3 (Moonshot AI) — The Hype vs. Reality Disconnect
Despite significant public benchmark hype surrounding its 2.7 Trillion parameter architecture, Kimi K3 performed poorly on the custom Text-to-SQL task (55% accuracy). 
* **Failure Mode**: The model produced **6 severe SQL syntax errors**, generating invalid SQLite syntax that crashed database execution. Furthermore, its internal reasoning traces introduced significant latency, violating the 2–3 second operational requirement.
* **Key Insight**: Public benchmark scores do not guarantee application-specific performance.

#### 2. MiniMax M3 — The Limits of Budget Models
While MiniMax M3 offered an attractive price point (~₹100,000/month), its 65% pass rate and 3 syntax errors render it unsuitable for production, where statistical errors directly damage brand reputation.

#### 3. GPT 5.6 Tera — Overpriced Baseline
GPT 5.6 Tera achieved a respectable 80% pass rate with zero syntax errors. However, at ~₹400,000/month, it exceeds the target budget while underperforming cheaper competitors on accuracy.

#### 4. Groq 4.5 & Claude Sonet 5 — The Final Candidates
* **Groq 4.5** achieved the highest accuracy in the benchmark (**90%**, 18/20 passed) with zero syntax errors and exceptional inference speed, fitting comfortably within the ₹250,000/month cost profile.
* **Claude Sonet 5** delivered **85% accuracy** (17/20 passed) with zero syntax errors, offering the fastest real-world response throughput and Anthropic's enterprise-grade API reliability SLA.

### Final Architectural Verdict

* **Primary Model Selection**: **Groq 4.5** is selected as the primary inference engine for Ask Cricinfo due to its top-tier accuracy (90%), zero syntax errors, ultra-fast inference speed, and low operational cost (~₹250,000/month).
* **Fallback Model Selection**: **Claude Sonet 5** is designated as the secondary fallback model (85% accuracy, ~₹284,000/month), providing high reliability and automated failover in the event of primary endpoint downtime.

```mermaid
flowchart TD
    A["Custom eval results"] --> B["Groq 4.5<br/>90% accuracy<br/>INR 2.5L/mo"]
    A --> C["Claude Sonet 5<br/>85% accuracy<br/>INR 2.84L/mo"]
    B --> D["Primary engine"]
    C --> E["Fallback engine"]
    D -->|"normal traffic"| F["Ask Cricinfo in production"]
    E -.->|"primary down"| F
```

By running an end-to-end Custom Model Eval, the engineering team successfully replaced speculative claims with empirical data—ensuring that the deployed LLM application delivers high accuracy, low latency, and verified cost efficiency in production.
