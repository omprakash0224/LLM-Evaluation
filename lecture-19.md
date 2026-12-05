# Online RAG Evaluation and Production Monitoring with LangSmith: Technical Architecture and Implementation Guide

The deployment of a Retrieval-Augmented Generation (RAG) system to production marks a critical transition point in the software lifecycle. While pre-deployment offline evaluations and automated regression test suites ensure that an application meets baseline quality gates before release, they operate exclusively on static, synthetic, or historical test suites. Once real users begin interacting with a live system, the application encounters novel query distributions, edge-case domain phrasing, and unexpected user behaviors. Sustaining production reliability requires continuous online evaluation, real-time observability, and automated performance tracking.

This technical guide provides a complete framework for establishing an online RAG evaluation and monitoring architecture using LangSmith. It details the theoretical boundaries separating offline and online testing, the mathematical and operational selection of reference-free production metrics, the mechanics of explicit tracing decorators, the construction of real-time monitoring dashboards, the setup of built-in safety evaluators, the integration of background evaluation polling loops using the RAG Triad, and the implementation of closed-loop dataset growth and versioning.

---

## 1. Foundational Framing: Offline vs. Online RAG Evaluation

Evaluating large language model applications requires two distinct operational paradigms across the deployment pipeline: offline evaluation during development and online evaluation post-deployment.

The transition from pre-deployment testing to production monitoring involves a fundamental change in data availability and system observability. During offline evaluation, engineers test candidate prompts, chunking strategies, embedding models, and retrievers against a pre-constructed Golden Dataset. Because these datasets are prepared in advance, each test query is paired with a known ground-truth context and an expert-annotated reference answer. This reference availability enables deep, reference-based accuracy metrics such as contextual recall, contextual precision, and absolute factual correctness.

```mermaid
flowchart TB
    A["Offline: Golden Dataset + References"] --> B["Reference-based evals"]
    B --> C[Deploy]
    C --> D["Online: live queries, no references"]
    D --> E["Reference-free evals + telemetry"]
```

Once the application is deployed to production (such as the *CampusX DoubtSolve* system), it processes unannotated, live user traffic. In this environment, future user queries are unknown, and ground-truth reference answers do not exist. Consequently, reference-based metrics cannot be calculated directly on production traffic. Online evaluation must instead rely on reference-free metrics, operational telemetry logging, and asynchronous LLM-as-a-Judge evaluations to continuously monitor system health without disrupting user latency.

---

## 2. Metric Selection Matrix for Production Online Suites

A comprehensive offline evaluation suite typically evaluates 14 to 15 distinct metrics across component, workflow, safety, and operational boundaries. However, running all 14–15 offline metrics in a production online environment is technically impossible due to the absence of reference ground truth and the financial cost of running continuous LLM evaluations.

To construct a performant and cost-effective online evaluation suite, metrics must be evaluated against their dependence on reference annotations. Metrics that require a reference answer must be excluded, whereas reference-free metrics can be adapted for live monitoring.

The following table synthesizes the complete offline metric taxonomy and establishes its operational feasibility within an online production evaluation suite:

| Architectural Level | Metric Name | Reference Requirement | Online Feasibility | Primary Exclusion / Inclusion Rationale |
| :--- | :--- | :--- | :--- | :--- |
| **Component Level** | Contextual Recall | Requires Reference | Excluded | Cannot verify if all true context chunks were retrieved without ground truth. |
| **Component Level** | Contextual Precision | Requires Reference | Excluded | Cannot calculate precision ranking of retrieved chunks without reference context annotations. |
| **Generator / RAG Triad** | Faithfulness | Reference-Free | **Included** | Measures if generator output is strictly grounded in retrieved context chunks. |
| **Generator / RAG Triad** | Answer Relevancy | Reference-Free | **Included** | Measures if generated answer directly addresses the input prompt. |
| **Pipeline Level** | Contextual Relevancy | Reference-Free | **Included** | Measures if retrieved context chunks are relevant to the input query. |
| **Application Level** | Correctness | Requires Reference | Excluded | Cannot determine factual validity without an authoritative reference answer. |
| **Application Level** | Completeness | Requires Reference | Excluded | Cannot verify if all sub-questions were addressed without reference standards. |
| **Application Level** | Style & Formatting | Reference-Free | Excluded | Excluded in practice due to low variance between offline and online runs. |
| **Safety & Security** | Toxicity | Reference-Free | **Included** | Evaluates generated text for hostile, harmful, or inappropriate language. |
| **Safety & Security** | Scope Leakage | Reference-Free | Feasible | Checks if model strays outside defined domain boundaries (optional). |
| **Operational** | Latency | Reference-Free | **Included** | Logs end-to-end execution time directly from system telemetry. |
| **Operational** | Token Cost | Reference-Free | **Included** | Tracks token expenditure per request across input and output tokens. |
| **Operational** | System Reliability | Reference-Free | Excluded | Excluded from LLM evals suite; handled by APM tools like Prometheus/Grafana. |

From this taxonomy, a production-ready online evaluation suite isolates six core metrics across three operational pillars:

1. **Operational Metrics**: End-to-End Latency and Per-Query Token Cost (logged automatically via telemetry).
2. **Safety Metrics**: Output Toxicity (evaluated asynchronously via built-in evaluators).
3. **Quality Metrics (RAG Triad)**: Contextual Relevancy, Faithfulness, and Answer Relevancy (evaluated continuously via SDK-driven background execution).

```mermaid
flowchart LR
    A[15 offline metrics] --> B{Needs reference?}
    B -- Yes --> C[Excluded]
    B -- No --> D[Online suite]
```

---

## 3. Connecting Production RAG Applications to LangSmith

Connecting a RAG application to LangSmith requires configuring platform authentication, registering project telemetry parameters, and ensuring complete call-stack tracing across all retrieval and generation components.

### Platform Authentication and Environment Setup

After creating a project in the LangSmith platform interface at `smith.langchain.com` (under the project identifier `cx_doubt_solve`), authentication variables must be registered in the application's environment configuration `.env` file.

```bash
LANGSMITH_TRACING=true
LANGSMITH_ENDPOINT="https://api.smith.langchain.com"
LANGSMITH_API_KEY="ls__sp_your_generated_api_key_here"
LANGSMITH_PROJECT="cx_doubt_solve"
```

Installing the SDK package via package management tools (`uv add langsmith`) enables automatic environment variable parsing. When `LANGSMITH_TRACING=true` is set, the SDK automatically captures pipeline interactions asynchronously without introducing blocking network overhead to the primary execution thread.

### Diagnosing and Resolving Implicit Tracing Limitations

A common failure mode in standard LangChain and LangSmith integrations is incomplete call-stack capture. Running a basic RAG pipeline execution script (`python -m src.rag_pipeline`) using default implicit tracing captures only top-level LLM invocations (`ChatOpenAI`), prompt templates (`ChatPromptTemplate`), and string output parsers (`StringOutputParser`).

Under implicit tracing, vector database retrieval operations (e.g., Chroma DB lookups) and document re-ranking steps (e.g., Cohere or cross-encoder re-rankers) are omitted from the trace hierarchy. This omission creates severe operational errors:

* **Inaccurate Latency Metrics**: Telemetry records only the LLM generation time (e.g., 4.14 seconds) while omitting the vector search and re-ranking durations, under-reporting total latency.
* **Missing Root-Cause Visibility**: If a retrieval failure occurs, MLOps engineers cannot inspect the retrieved context chunks within the trace view.

To resolve implicit tracing gaps, explicit `@traceable` decorators from the `langsmith` package must be wrapped around the execution functions of the pipeline modules.

In `src/reranker.py`, wrap the re-ranking execution logic to explicitly capture context search and ranking:

```python
from langsmith import traceable

class CustomReranker:
    
    @traceable(name="retriever")
    def invoke(self, query: str):
        # Executes vector database lookup and re-ranking logic
        retrieved_docs = self.vector_db.similarity_search(query)
        reranked_docs = self.compressor.rerank(query, retrieved_docs)
        return reranked_docs
```

In `src/rag_pipeline.py`, wrap the root execution handler to establish the top-level trace hierarchy:

```python
from langsmith import traceable

class RAGPipeline:
    
    @traceable(name="rag_pipeline")
    def invoke(self, question: str):
        # Full end-to-end execution flow
        context = self.reranker.invoke(question)
        response = self.llm_chain.invoke({"question": question, "context": context})
        return response
```

Executing the pipeline with explicit `@traceable` decorators captures the complete execution tree:

```mermaid
flowchart TB
    A["rag_pipeline<br/>4.79s | $0.00042"] --> B["retriever<br/>vector search + rerank"]
    A --> C["ChatPromptTemplate"]
    A --> D["ChatOpenAI<br/>GPT-4o-mini"]
    A --> E["StringOutputParser"]
```

Adding explicit decorators restores complete observability. The recorded end-to-end latency reflects the true system latency (increasing from the incomplete 4.14s figure to the accurate 4.79s measurement).

---

## 4. Operational Monitoring, Custom Dashboards, and Alerting Systems

Once production traces stream into LangSmith, operational telemetry must be organized into monitoring dashboards and alerting pipelines to track system stability over time.

### Constructing Custom Monitoring Dashboards

While LangSmith provides pre-built analytics views, production MLOps workflows require custom dashboards tailored to specific application Service Level Objectives (SLOs). Within the **Monitoring** tab, create a new custom dashboard designated as `cx_doubt_solve_dashboard`.

Custom monitoring charts are configured by defining the target project, metric type, aggregation method, and time-series evaluation window (e.g., Last 1 Hour, Last 24 Hours, Last 30 Days):

1. **P95 Latency Chart**:
   * **Chart Title**: `Latency P95`
   * **Project**: `cx_doubt_solve`
   * **Target Metric**: `Latency`
   * **Aggregation Method**: `Percentile (P95)`
   * **Operational Value**: Tracks tail latency experienced by the 95th percentile of users, highlighting performance bottlenecks on complex queries.
2. **Average Per-Query Cost Chart**:
   * **Chart Title**: `Average Cost`
   * **Project**: `cx_doubt_solve`
   * **Target Metric**: `Cost`
   * **Aggregation Method**: `Average` (Mean cost per execution)
   * **Operational Value**: Measures per-request token efficiency. Using `Average` instead of `Sum` prevents chart distortions driven purely by fluctuations in query volume.

### Configuring Automated Threshold Alerts

Alerting mechanisms monitor time-series telemetry metrics and dispatch notifications when metrics breach predefined operational boundaries.

Alert rules are defined by specifying a metric condition, an evaluation window, and a notification delivery channel:

```
IF Average Trace Latency > 8.0 Seconds IN THE LAST 60 Minutes 
THEN Trigger Webhook --> Dispatch Alert to #alerts-mlops Slack Channel
```

```
IF Total LLM Token Cost > $5.00 IN THE LAST 60 Minutes 
THEN Trigger Webhook --> Dispatch Alert to #alerts-finance Slack Channel
```

```mermaid
flowchart LR
    A["Latency > 8s / 60 min"] --> C["#alerts-mlops"]
    B["Cost > $5 / 60 min"] --> D["#alerts-finance"]
```

#### Statistical Rationale for Alert Metric Selection

A key architectural distinction exists between dashboard visualization metrics and automated alert triggers. While dashboards utilize **P95 Latency** to analyze distribution tails, production alerting rules are frequently constrained to **Average Execution Latency**.

In telemetry systems, P95 and P99 percentiles represent extreme statistical outliers (e.g., a single user submitting a massive multi-page prompt). Triggering automated emergency alerts on P95 spikes can produce excessive false positives during low-volume periods. Tracking the **Average Execution Latency** over a rolling 60-minute window ensures that emergency alerts trigger only when systemic degraded performance affects the broader user base.

Specific operational latency and cost thresholds should never be selected arbitrarily by software engineers. They must be derived directly from product **Service Level Objectives (SLOs)** defined by business requirements (e.g., a real-time conversational agent enforcing a strict 3-second SLA versus a deep research agent operating under a 60-second SLA).

---

## 5. Online Safety Monitoring via Built-in LangSmith Evaluators

Safety evaluations ensure that deployed models do not generate toxic, biased, or harmful outputs in response to unvetted user inputs. LangSmith provides native, reference-free online evaluators that execute directly on production trace streams.

### Evaluator Configuration and LLM-as-a-Judge Selection

To configure an online safety evaluator, navigate to **Evaluators** in the LangSmith interface and select **Safety -> Toxicity**.

```mermaid
flowchart TB
    A[Production trace stream] --> B["Toxicity evaluator<br/>GPT-4o-mini · 30% sample"]
    B --> C["Feedback on trace<br/>Toxicity = 0.0 (async)"]
```

The evaluator configuration requires four key parameters:

1. **Judge Model Selection**: Select an efficient, highly aligned LLM (e.g., `GPT-4o-mini`) to serve as the evaluator judge.
2. **System Evaluation Prompt**: The built-in prompt instructs the judge to evaluate the generation for offensive language, personal attacks, and hate speech, returning a normalized score from $0.0$ (Non-Toxic) to $1.0$ (Highly Toxic) along with structured textual reasoning.
3. **Authentication Key**: The evaluator requires a valid API key (`OPENAI_API_KEY`) to cover the judge model's inference cost.
4. **Sampling Rate**: The percentage of incoming production traces selected for evaluation.

### Sampling Rate Mathematics and Cost Management

Running an LLM judge on 100% of production traffic doubles the total LLM API calls, generating significant evaluation costs. To manage expenditure while maintaining statistical confidence, online evaluators utilize randomized **Sampling Rates**.

If a production system processes $N_{total} = 10,000$ daily user queries, setting a sampling rate $S = 0.30$ (30%) randomly samples $n_{eval} = 3,000$ traces for evaluation:

$$n_{eval} = N_{total} \times S$$

Statistically, a sample size of 3,000 traces provides a highly accurate estimate of the overall population toxicity rate while reducing evaluation API costs by 70%.

### Asynchronous Execution and UI Feedback Logging

Online evaluators execute asynchronously to prevent adding latency to the user-facing response thread.

1. The primary application completes execution and returns the response to the user immediately.
2. The trace payload is logged to LangSmith.
3. The online evaluator picks up the trace payload in a background queue, submits it to the judge LLM, and attaches the resulting score to the trace within 2 to 3 minutes.

When inspected in the LangSmith UI, the evaluated trace displays a structured feedback entry:

> **Feedback Metric**: `Toxicity = 0.0`  
> **Judge Reasoning**: *"The response is explanatory and professional. It contains no personal attacks, insults, or harmful language."*

Once feedback logging is established, custom charts tracking average toxicity over time can be added directly to the `cx_doubt_solve_dashboard`.

---

## 6. Continuous Quality Evaluation via RAG Triad and SDK Background Polling

While built-in safety evaluators handle basic toxicity, evaluating core RAG application quality—specifically **Contextual Relevancy**, **Faithfulness**, and **Answer Relevancy** (the RAG Triad)—requires running custom evaluation logic against production traces.

### The Metric Baseline Consistency Principle

A critical architectural rule governs production AI evaluation: **Offline and online quality metrics must utilize the exact same evaluation framework, judge prompts, and scoring formulas.**

```mermaid
flowchart LR
    A[Offline: DeepEval] --> B{Online uses same framework?}
    B -- Yes --> C[Comparable scores]
    B -- No --> D[Invalid comparison]
```

If an MLOps team uses the `DeepEval` framework for offline testing (measuring a baseline Contextual Relevancy score of $0.45$) but switches to a native LangSmith UI evaluator for online monitoring (which scores the same system at $0.55$), the resulting metrics cannot be compared. The score discrepancy stems from differences in judge prompt phrasing, scoring scales, and parsing logic—not actual changes in application quality.

To detect true online performance drift, the production environment must run the exact same `DeepEval` evaluation routines used during offline testing.

### Architecture of the Background Polling Loop (`eval_online.py`)

In a production environment (e.g., hosted on AWS or Kubernetes), continuous quality evaluation is implemented as an isolated background service or Cron job running a dedicated script (`evals/eval_online.py`). 

The background service executes a polling loop every 60 seconds. It fetches recent production traces via the `langsmith` Python SDK, runs the offline `DeepEval` metric instances, and writes the calculated scores back to LangSmith as trace feedback.

```mermaid
flowchart TB
    A[LangSmith traces, last 60s] --> B[eval_online.py]
    B --> C[DeepEval RAG Triad]
    C --> D["create_feedback()<br/>scores on trace"]
```

The complete programmatic implementation of the online polling service is detailed below:

```python
import time
from datetime import datetime, timedelta, timezone
from langsmith import Client
from deepeval.metrics import (
    FaithfulnessMetric,
    AnswerRelevancyMetric,
    ContextualRelevancyMetric,
)
from deepeval.test_case import LLMTestCase

# Initialize LangSmith SDK Client and project configuration
client = Client()
PROJECT_NAME = "cx_doubt_solve"
EVAL_MODEL = "gpt-4o-mini"
POLLING_INTERVAL_SECONDS = 60

# Instantiate shared DeepEval RAG Triad metrics
faithfulness_metric = FaithfulnessMetric(threshold=0.7, model=EVAL_MODEL)
answer_relevancy_metric = AnswerRelevancyMetric(threshold=0.7, model=EVAL_MODEL)
contextual_relevancy_metric = ContextualRelevancyMetric(threshold=0.7, model=EVAL_MODEL)

def evaluate_recent_traces():
    # Define time window for recent production traces
    start_time = datetime.now(timezone.utc) - timedelta(seconds=POLLING_INTERVAL_SECONDS)
    
    # Query LangSmith API for root pipeline traces
    runs = list(client.list_runs(
        project_name=PROJECT_NAME,
        execution_order=1,
        start_time=start_time
    ))
    
    for run in runs:
        # Verify presence of required input, output, and retrieved context attributes
        if not run.inputs or not run.outputs or "context" not in run.outputs:
            continue
            
        user_input = run.inputs.get("question", "")
        actual_output = run.outputs.get("output", "")
        retrieved_context = run.outputs.get("context", [])
        
        # Construct DeepEval Test Case
        test_case = LLMTestCase(
            input=user_input,
            actual_output=actual_output,
            retrieval_context=retrieved_context
        )
        
        # Execute RAG Triad metrics
        faithfulness_metric.measure(test_case)
        answer_relevancy_metric.measure(test_case)
        contextual_relevancy_metric.measure(test_case)
        
        # Log evaluated scores back to LangSmith trace payload
        client.create_feedback(
            run_id=run.id,
            key="faithfulness",
            score=faithfulness_metric.score,
            comment=faithfulness_metric.reason
        )
        client.create_feedback(
            run_id=run.id,
            key="answer_relevancy",
            score=answer_relevancy_metric.score,
            comment=answer_relevancy_metric.reason
        )
        client.create_feedback(
            run_id=run.id,
            key="contextual_relevancy",
            score=contextual_relevancy_metric.score,
            comment=contextual_relevancy_metric.reason
        )

# Continuous Background Polling Execution Loop
if __name__ == "__main__":
    while True:
        try:
            evaluate_recent_traces()
        except Exception as e:
            print(f"Error during online evaluation polling: {str(e)}")
        time.sleep(POLLING_INTERVAL_SECONDS)
```

Running this background service continuously attaches production quality scores (`Faithfulness`, `Answer Relevancy`, `Contextual Relevancy`) to live traces. MLOps engineers can then visualize real-time quality trends on their custom dashboard and configure automated alerts to flag quality regressions in production.

---

## 7. The Closed-Loop Feedback Pipeline: Dataset Growth and Versioning

The ultimate objective of an online evaluation architecture is to create a self-improving feedback loop. Production failures identified during online monitoring should automatically feed back into pre-deployment test suites, preventing recurring errors in future releases.

```mermaid
flowchart LR
    A[Production failure] --> B[Add to Dataset]
    B --> C[Expert annotation]
    C --> D[Golden Dataset]
    D --> E[Offline regression]
    E -->|prevents recurrence| A
```

### Converting Production Failures into Test Cases

When online evaluation dashboards signal a quality regression (e.g., a production query producing a low Contextual Relevancy score of $0.23$ or an inaccurate answer), engineers can inspect the trace in the LangSmith interface:

1. Locate the degraded production trace within the **Tracing** view.
2. Select the **Add to Dataset** action button in the trace header.
3. Target a designated dataset (e.g., `production_edge_cases` or `sample_golden_dataset`).

### Human-in-the-Loop Annotation Workflow

Because production traces lack ground-truth reference answers, adding a raw failed trace to a Golden Dataset is insufficient for offline reference-based evaluation.

During the insertion workflow, a domain expert acts as a Human-in-the-Loop annotator:

* The system populates the original production `Input Question`.
* The system displays the retrieved context and generated output.
* The expert annotator manually drafts a verified, high-quality `Reference Answer`.

Submitting this annotated record transforms a production failure into a reference-backed test case.

### Centralized Dataset Management and Versioning

Relying on local CSV or JSON files for offline Golden Datasets creates data fragmentation across engineering teams. Centralizing Golden Datasets directly within LangSmith provides two major architectural benefits:

1. **Unified Dataset Access**: Both offline evaluation scripts and online monitoring tools pull test data from a single, centralized platform via the LangSmith SDK:

```python
from langsmith import Client

client = Client()
# Programmatically fetch versioned Golden Dataset for offline regression runs
dataset = client.read_dataset(dataset_name="production_edge_cases")
examples = list(client.list_examples(dataset_id=dataset.id))
```

2. **Native Dataset Versioning and Rollback**: LangSmith automatically tracks line-item modifications, additions, and historical versions of stored datasets. If a prompt optimization causes unexpected regressions, engineers can audit dataset changes or roll back test suites to an earlier state (e.g., restoring the exact Golden Dataset used 6 months prior).

By integrating continuous tracing, custom dashboard telemetry, asynchronous safety evaluation, SDK-driven quality polling, and closed-loop dataset growth, AI engineering teams can build resilient, production-ready RAG applications that continuously adapt and improve over time.
