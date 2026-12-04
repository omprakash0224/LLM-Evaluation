# Comprehensive Technical Guide: Evaluating RAG Generators and Pipelines with the RAG Triad

## 1. Introduction & Evaluation Architecture Strategy

Evaluating Retrieval-Augmented Generation (RAG) applications requires a structured, multi-tiered testing strategy. Rather than assembling a complete RAG system and attempting to diagnose failures post-hoc, production-grade AI engineering follows a progressive building and testing methodology modeled on software unit and integration testing.

An AI application can break at different structural layers. Building and testing components in isolation before linking them into an integrated pipeline guarantees that failure origins are isolated quickly and systematically.

| Evaluation Tier | Scope & Target Component | Core Metrics & Objectives | Primary Goal |
| :--- | :--- | :--- | :--- |
| **Component-Level Evals** | • Retriever Component<br>• Generator Component | • Retriever: Contextual Recall, Contextual Precision<br>• Generator: Faithfulness, Answer Relevance | Isolate module-specific failures before system integration. |
| **Pipeline-Level Evals** | Integrated RAG Pipeline (Retriever + Generator) | • The RAG Triad: Faithfulness, Answer Relevance, Contextual Relevancy | Evaluate inter-component interaction and payload signal-to-noise ratio. |
| **Application-Level Evals** | End-to-End User Experience & Production Constraints | • Global Correctness, Completeness, Brand Voice<br>• Safety Guardrails, Toxicity, Data Leakage<br>• Latency, Token Cost, Error Rates | Validate production readiness against business and user requirements. |

By validating the Retriever and Generator independently before connecting them into a pipeline, developers can determine whether a bad answer stems from poor document retrieval or flawed language model generation.

```mermaid
flowchart LR
    C["Component evals<br/>retriever + generator"] --> P["Pipeline evals<br/>RAG Triad"]
    P --> A["Application evals<br/>quality, safety, cost"]
```

---

## 2. Generator Architecture & Primary Failure Modes

The Generator component in a RAG pipeline is a text generation function that accepts two distinct inputs—a user query $Q$ and a set of retrieved context documents $C$—and produces a generated answer $A$:

$$A = \text{Generator}(Q, C)$$

```mermaid
flowchart LR
    Q["Query Q"] --> G[Generator]
    C["Context C"] --> G
    G --> A["Answer A"]
```

### Technical Generator Implementation

In Python, the Generator is constructed using LangChain Expression Language (LCEL) calling an underlying Large Language Model. Setting the model temperature to zero is critical during evaluation runs to eliminate stochastic sampling variance across test executions.

```python
import os
from dotenv import load_dotenv
from langchain_community.chat_models import ChatOpenAI
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import PromptTemplate

load_dotenv()

# Instantiate deterministic generator model
llm = ChatOpenAI(model_name="gpt-4o-mini", temperature=0)

# Baseline System Prompt Template
system_prompt_template = """You are a helpful teaching assistant for a course on LLM evaluations. 
Answer the student's question only from the context provided below.

Rules:
1. Use only information present in the context.
2. Do not add outside knowledge.
3. If the context does not contain enough information to answer, say "I don't have enough information in the course material to answer that."
4. Keep the answer clear and concise.

Context:
{context}

Question:
{query}
"""

prompt = PromptTemplate.from_template(system_prompt_template)
chain = prompt | llm | StrOutputParser()


def generate(query: str, context: str) -> str:
    """Generates an answer using the provided query and context."""
    return chain.invoke({"query": query, "context": context})
```

### First-Principles Failure Mode Analysis

When analyzing generator performance through first-principles failure mode analysis, generators fail primarily in two distinct ways:

#### Failure Mode 1: Unfaithful Generation (Hallucination)
Unfaithfulness occurs when the generator receives a valid query and context, but introduces facts, assumptions, or statements not present within the provided context text.

> **Example Case Study**:
> * **User Query**: *"Does the CampusX AI Engineering program include live classes?"*
> * **Retrieved Context**: *"The AI Engineering program includes recorded lessons, coding assignments, projects, and weekly doubt-solving sessions."*
> * **Unfaithful Answer**: *"Yes, the program includes two live classes every week along with weekly doubt-solving sessions."*

In this scenario, the language model ignores context boundaries and draws from its pre-trained parametric memory. In commercial deployments, unfaithful generation represents a severe operational risk, such as a customer service chatbot inventing unauthorized policy terms or travel reimbursements.

> **Faithfulness vs. Factual Correctness**:
> Faithfulness measures strict adherence to the provided context, regardless of whether that context is factually true in the real world. If a retriever fetches inaccurate context and the generator outputs an answer strictly matching that inaccurate context without adding external facts, the generator is 100% **faithful**. Factual correctness is an application-level metric evaluated separately against ground-truth facts.

#### Failure Mode 2: Answer Irrelevance
Answer irrelevance occurs when the generator produces text that is grounded in the provided context, but fails to address the specific question asked by the user.

> **Example Case Study**:
> * **User Query**: *"Does the CampusX AI Engineering program include live classes?"*
> * **Retrieved Context**: *"The AI Engineering program includes recorded lessons, coding assignments, projects, and weekly doubt-solving sessions."*
> * **Irrelevant Answer**: *"The program includes coding assignments, projects, recorded lessons, and weekly doubt-solving sessions."*

While the answer is 100% faithful to the context (containing zero hallucinations), it fails to address the user's explicit question regarding live classes. An **ideal relevant answer** would state: *"The provided context does not confirm that the program includes live classes; it only mentions recorded lessons, coding assignments, projects, and weekly doubt-solving sessions."*

```mermaid
flowchart TD
    A[Generated answer] --> F{Grounded in context?}
    F -->|No| H[Unfaithful answer]
    F -->|Yes| R{Addresses the query?}
    R -->|No| I[Irrelevant answer]
    R -->|Yes| P[Good answer]
```

---

## 3. Mathematical Mechanics of Generator Evaluation Metrics

Evaluating the Generator in isolation relies on two core metrics: **Faithfulness** and **Answer Relevance**.

```mermaid
flowchart TD
    A[Generated answer] --> S[Split into atomic claims]
    S --> F[Check support in golden context]
    F --> FM[Counts toward faithfulness]
    S --> R[Check relevance to query]
    R --> RM[Counts toward answer relevance]
```

### A. Faithfulness Calculation Mechanics

Faithfulness evaluation requires a **Golden Dataset** containing queries and verified Golden Contexts. During isolated component testing, the generator receives the Golden Context directly from the dataset, bypassing the Retriever.

#### Step-by-Step Faithfulness Pipeline
1. Pass the user query $Q$ and Golden Context $C_{\text{gold}}$ to the Generator to produce generated answer $A$.
2. Pass answer $A$ to an LLM-as-a-Judge.
3. The LLM Judge decomposes answer $A$ into $N$ distinct atomic claims: $S(A) = \{s_1, s_2, \dots, s_N\}$.
4. The LLM Judge evaluates each atomic claim $s_i$ independently against the Golden Context $C_{\text{gold}}$ to determine if $s_i$ is directly supported by $C_{\text{gold}}$.
5. Calculate the Faithfulness score ratio:

$$\text{Faithfulness Score} = \frac{\sum_{i=1}^{N} \mathbb{I}(s_i \in C_{\text{gold}})}{N}$$

Where $\mathbb{I}(\cdot)$ is an indicator function returning $1$ if the claim is supported by the context, and $0$ otherwise.

#### Worked Mathematical Example: Faithfulness
* **User Query**: *"What does it mean for a benchmark to get saturated?"*
* **Golden Context**: *"A benchmark gets saturated when model scores cluster high and close together, making it impossible to differentiate top models. Benchmark contamination occurs when test data leaks into training data."*
* **Generated Answer**: *"A benchmark gets saturated when model scores cluster high and close together, so it can no longer tell models apart. Benchmark contamination happens when test data leaks into training data."*
* **Decomposed Atomic Claims**:
  1. Claim 1: *"Benchmark saturation occurs when model scores cluster high and close together."* (Supported $\rightarrow 1$)
  2. Claim 2: *"Saturation prevents telling top models apart."* (Supported $\rightarrow 1$)
  3. Claim 3: *"Benchmark contamination happens when test data leaks into training data."* (Supported $\rightarrow 1$)
* **Score**: $\frac{1 + 1 + 1}{3} = \frac{3}{3} = 1.00$ ($100\%$)

If Claim 3 stated *"Contamination causes models to hallucinate live class schedules"*, Claim 3 would fail (Supported $\rightarrow 0$), yielding a score of $\frac{2}{3} = 0.67$ ($67\%$).

### B. Answer Relevance Calculation Mechanics

Answer Relevance is a **reference-free metric** because it does not require comparing the output against a ground-truth reference answer or golden context. It evaluates whether the generated output directly answers the user query.

#### Step-by-Step Answer Relevance Pipeline
1. Take the user query $Q$ and the generated answer $A$.
2. Decompose answer $A$ into $N$ distinct atomic claims: $S(A) = \{s_1, s_2, \dots, s_N\}$.
3. The LLM-as-a-Judge evaluates each claim $s_i$ against query $Q$ to determine if $s_i$ directly contributes to answering $Q$.
4. Calculate the Answer Relevance score ratio:

$$\text{Answer Relevance Score} = \frac{\sum_{i=1}^{N} \mathbb{I}(s_i \text{ answers } Q)}{N}$$

#### Worked Mathematical Example: Answer Relevance
* **User Query**: *"What does it mean for a benchmark to get saturated?"*
* **Generated Answer**: *"A benchmark gets saturated when model scores cluster high and close together, so it can no longer tell models apart. Benchmark contamination happens when test data leaks into training data."*
* **Decomposed Atomic Claims**:
  1. Claim 1: *"Saturation means scores cluster high and close together."* (Relevant to Query $\rightarrow 1$)
  2. Claim 2: *"Saturation makes it impossible to differentiate models."* (Relevant to Query $\rightarrow 1$)
  3. Claim 3: *"Contamination happens when test data leaks into training data."* (Relevant to Query $\rightarrow 0$ / Off-Topic)
* **Score**: $\frac{1 + 1 + 0}{3} = \frac{2}{3} = 0.67$ ($67\%$)

---

## 4. Generator System Prompt Tuning & Optimization

Evaluating components in isolation allows AI engineers to systematically optimize system prompts against quantitative benchmarks.

### Baseline Evaluation Results

Running an initial evaluation on 15 dataset test cases using `gpt-4o-mini` with the baseline system prompt yielded the following metrics:

| Metric | Baseline Score | Target Threshold | Initial Status |
| :--- | :---: | :---: | :---: |
| **Faithfulness** | **91.9%** (0.919) | 70.0% | PASS |
| **Answer Relevance** | **73.3%** (0.733) | 70.0% | PASS (Low Margin) |

Faithfulness score was naturally high (91.9%) out of the box because modern LLMs possess strong instruction-following capabilities when provided explicit context. However, Answer Relevance was subpar (73.3%) because the LLM frequently included adjacent facts from the context that did not directly address the prompt query.

### Iterative Prompt Optimization Process

To improve Answer Relevance without diminishing Faithfulness, a 4-iteration prompt refinement cycle was performed:

1. **Failure Diagnosis**: Extracted failed test case logs, system inputs, LLM outputs, and evaluation reasons.
2. **Prompt Refinement**: Fed error logs to an orchestrating LLM (Claude) to identify structural rules needed to prevent irrelevant claim inclusion.
3. **Rule Specification**: Added constraints addressing transcript artifacts, claim overstatements, and strict topic focus.

```python
# Refined Production System Prompt Template
refined_system_prompt_template = """You are a helpful teaching assistant for a course on LLM evaluations.
Answer the student's question ONLY using the context provided below.

Strict Operational Rules:
1. Use only information present in the context. Do not add outside knowledge.
2. Do not strengthen, exaggerate, or overstate claims beyond what is explicitly stated in the context.
3. If the context states that two things are different, do not upgrade that distinction into separate formal methodologies unless stated.
4. The context is an informal lecture transcript. Synthesize and rephrase what is present concisely; do not require exact question wording matches.
5. Focus strictly on directly addressing the student's question. Do not include off-topic facts present in the context.
6. If the context does not contain enough information to answer the question, state: "I don't have enough information in the course material to answer that."

Context:
{context}

Question:
{query}
"""
```

### Post-Optimization Evaluation Results

Re-running the evaluation suite with the refined system prompt produced substantial performance gains across both metrics:

| Metric | Baseline Score | Post-Optimization Score | Performance Delta |
| :--- | :---: | :---: | :---: |
| **Faithfulness** | 91.9% | **96.0%** | **+4.1%** |
| **Answer Relevance** | 73.3% | **92.0%** | **+18.7%** |

```mermaid
flowchart LR
    A["Baseline<br/>Faithfulness 91.9, Relevance 73.3"] -->|"refine prompt"| B["Optimized<br/>Faithfulness 96.0, Relevance 92.0"]
```

> **Overfitting Warning**: When tuning system prompts against an evaluation test suite, avoid tailoring rules so narrowly to specific test cases that the prompt overfits to the evaluation dataset. System prompts must remain generalizable to handle unseen user traffic when connected to live retrievers.

---

## 5. Pipeline-Level Evaluation & The RAG Triad Framework

Once components are evaluated and tuned in isolation, they are assembled into an end-to-end `RAGPipeline`.

```python
# RAG Pipeline Assembly Code
from src.generator import generate
from src.retriever import get_re_ranking_retriever


class RAGPipeline:

    def __init__(self):
        self.retriever = get_re_ranking_retriever()

    def run(self, query: str) -> dict:
        # Step 1: Retrieve context chunks
        retrieved_docs = self.retriever.invoke(query)
        context_str = "\n\n".join([doc.page_content for doc in retrieved_docs])

        # Step 2: Generate response
        answer = generate(query=query, context=context_str)

        return {
            "query": query,
            "answer": answer,
            "retrieved_context": [doc.page_content for doc in retrieved_docs],
        }
```

```mermaid
flowchart LR
    Q[Query] --> R[Retriever]
    R -->|"retrieved context"| G[Generator]
    G --> A[Answer]
```

### Component-Level vs. Pipeline-Level Evaluation Differences

In component-level evaluation, the Generator receives **Golden Context** from the dataset. In pipeline-level evaluation, the Generator receives **Retrieved Context** dynamically fetched by the Retriever.

### The RAG Triad Framework

Pipeline-level evaluation measures the structural integrity of the RAG system by testing the pairwise relationships between the **Query**, **Retrieved Context**, and **Generated Answer**.

```mermaid
flowchart TD
    Q[User query] ---|"contextual relevancy"| C[Retrieved context]
    C ---|"faithfulness"| A[Generated answer]
    A ---|"answer relevance"| Q
```

The three vertices of the RAG Triad define three core metrics:

1. **Faithfulness (Answer vs. Retrieved Context)**: Evaluates whether the generated answer is strictly derived from the context fetched by the retriever.
2. **Answer Relevance (Answer vs. User Query)**: Evaluates whether the generated answer addresses the original query.
3. **Contextual Relevancy (Retrieved Context vs. User Query)**: Evaluates whether the chunks fetched by the retriever are relevant to the query, measuring the signal-to-noise ratio within the retrieved text.

---

## 6. Resolving Metric Discrepancies: The "Curious Case of the Retriever"

Running the full RAG Triad evaluation suite on the complete pipeline revealed a striking empirical paradox.

### Empirical Pipeline Results

| Evaluation Metric | Component-Level Score | Pipeline-Level Score | Evaluation Status |
| :--- | :---: | :---: | :---: |
| **Faithfulness** | 96.0% | **93.0%** | PASS |
| **Answer Relevance** | 92.0% | **86.0%** | PASS |
| **Contextual Relevancy** | N/A | **42.0%** | **CRITICAL FAIL** |

### The Paradox: Retriever Dual Identity

When the Retriever was evaluated independently in prior component tests, its retrieval performance appeared exceptional:
* **Contextual Recall**: **99.0%**
* **Contextual Precision**: **89.0%**

Yet, when placed inside the pipeline, its **Contextual Relevancy** plummeted to **42.0%**.

### Mathematical & Structural Explanation

The discrepancy stems from the fundamental mathematical difference between **Precision** and **Contextual Relevancy**:

1. **Contextual Precision (Chunk-Level Binary Evaluation)**:
   * Evaluates whether a retrieved chunk contains *any* information that helps answer the query.
   * If a retrieved chunk contains 1 relevant sentence and 10 irrelevant sentences, Precision marks the chunk as **Relevant** (Score = 1.0). With 4 out of 5 chunks containing at least one useful sentence, Precision evaluates to ~89%.

2. **Contextual Relevancy (Claim-Level Signal-to-Noise Ratio)**:
   * Decomposes the retrieved text chunks into individual atomic claims or lines and evaluates what fraction of the *entire retrieved payload* is relevant to the query.
   * If a chunk contains 2 relevant claims and 3 noisy claims (e.g., informal lecture greetings, side notes, administrative banter), the Contextual Relevancy for that chunk is $\frac{2}{5} = 40\%$.

```mermaid
flowchart TD
    C[Retrieved chunk] --> P["Chunk-level view<br/>any useful sentence makes it relevant<br/>Precision 89%"]
    C --> R["Claim-level view<br/>2 of 5 claims relevant<br/>Relevancy 40%"]
```

### Root Cause & Engineering Remediation

The root cause of low Contextual Relevancy is **high intra-chunk noise**. The document ingestion pipeline used overly large chunk sizes, capturing unnecessary surrounding narrative text alongside core concepts.

#### Remediation Strategies
* **Reduce Chunk Size**: Smaller, tighter chunks isolate core semantic facts and reduce sentence-level noise.
* **Tweak Overlap Settings**: Decrease chunk overlap percentage to prevent duplicating peripheral context.
* **Apply Contextual Compression / Summarization**: Use a pre-generator filter to strip non-relevant sentences from retrieved chunks before prompt construction.

> **Production Trade-Off Analysis**: If Faithfulness (93%) and Answer Relevance (86%) remain high, a lower Contextual Relevancy (42%) may be acceptable in production. However, eliminating chunk noise reduces token consumption costs, lowers latency, and minimizes the surface area for generator distractions.

---

## 7. Implementation Guide: DeepEval & Confident AI

DeepEval provides the execution harness for executing both isolated component evals and pipeline RAG Triad evals.

### A. Isolated Generator Evaluation (`eval_generator.py`)

```python
import json
from deepeval import evaluate
from deepeval.metrics import AnswerRelevancyMetric, FaithfulnessMetric
from deepeval.test_case import LLMTestCase
from src.generator import generate

# 1. Load Golden Dataset
with open("goldens/faithfulness_dataset.json", "r") as f:
    golden_data = json.load(f)

test_cases = []
JUDGE_MODEL = "gpt-4o-mini"
SCORE_THRESHOLD = 0.70

# 2. Build Test Cases (Isolated Generator receives Golden Context)
for item in golden_data:
    query = item["question"]
    golden_context = item["golden_context"]

    # Generate output using golden context
    actual_output = generate(query=query, context=golden_context)

    test_case = LLMTestCase(
        input=query,
        actual_output=actual_output,
        retrieval_context=[golden_context],
    )
    test_cases.append(test_case)

# 3. Instantiate Metrics
faithfulness_metric = FaithfulnessMetric(
    threshold=SCORE_THRESHOLD, model=JUDGE_MODEL, include_reason=True
)

answer_relevancy_metric = AnswerRelevancyMetric(
    threshold=SCORE_THRESHOLD, model=JUDGE_MODEL, include_reason=True
)

# 4. Execute Parallel Evaluation
evaluate(
    test_cases=test_cases,
    metrics=[faithfulness_metric, answer_relevancy_metric],
)
```

### B. Full Pipeline RAG Triad Evaluation (`eval_rag_pipeline.py`)

```python
import json
from deepeval import evaluate
from deepeval.metrics import (
    AnswerRelevancyMetric,
    ContextualRelevancyMetric,
    FaithfulnessMetric,
)
from deepeval.test_case import LLMTestCase
from src.rag_pipeline import RAGPipeline

# 1. Initialize Pipeline & Dataset
pipeline = RAGPipeline()
with open("goldens/faithfulness_dataset.json", "r") as f:
    golden_data = json.load(f)

test_cases = []
JUDGE_MODEL = "gpt-4o-mini"
SCORE_THRESHOLD = 0.70

# 2. Build Test Cases (Pipeline fetches context via Retriever)
for item in golden_data:
    query = item["question"]

    # Execute full pipeline
    pipeline_result = pipeline.run(query=query)

    test_case = LLMTestCase(
        input=query,
        actual_output=pipeline_result["answer"],
        retrieval_context=pipeline_result["retrieved_context"],
    )
    test_cases.append(test_case)

# 3. Instantiate RAG Triad Metrics
faithfulness_metric = FaithfulnessMetric(
    threshold=SCORE_THRESHOLD, model=JUDGE_MODEL, include_reason=True
)

answer_relevancy_metric = AnswerRelevancyMetric(
    threshold=SCORE_THRESHOLD, model=JUDGE_MODEL, include_reason=True
)

contextual_relevancy_metric = ContextualRelevancyMetric(
    threshold=SCORE_THRESHOLD, model=JUDGE_MODEL, include_reason=True
)

# 4. Execute Evaluation Run
evaluate(
    test_cases=test_cases,
    metrics=[
        faithfulness_metric,
        answer_relevancy_metric,
        contextual_relevancy_metric,
    ],
)
```

### C. Telemetry & Experiment Tracking via Confident AI

To log runs, track prompt iterations, and inspect claim-level failure reasons, evaluation results can be synced to Confident AI using the DeepEval CLI:

```bash
# Login and configure project API key
deepeval login --api-key <YOUR_CONFIDENT_AI_API_KEY>

# Run evaluations with dashboard logging enabled
deepeval test run evals/eval_rag_pipeline.py
```

Logged telemetry features:
* **Test Case Pass/Fail Breakdown**: View exact pass rates across test suites (e.g., 14/15 test cases passed).
* **Failure Reason Inspection**: View exact LLM Judge explanations for why a claim failed faithfulness or relevance.
* **Hyperparameter Tracking**: Log system prompts, model names, temperature, chunk sizes, and vector DB parameters alongside evaluation run scores for systematic experiment tracking.
