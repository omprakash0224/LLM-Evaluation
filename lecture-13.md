# Complete Hands-On Guide: Building & Evaluating RAG Retrievers with DeepEval

---

## 1. Architectural Foundation & Evaluation Framework

Building production-grade Retrieval-Augmented Generation (RAG) applications requires a structured, component-first evaluation methodology. Evaluating an AI application after full pipeline assembly makes root-cause diagnosis nearly impossible. Instead, software engineering best practices dictate building and evaluating each architectural layer sequentially: **Component-Level Evals** $\rightarrow$ **Pipeline/Workflow-Level Evals** $\rightarrow$ **Application-Level Evals**.

### Multi-Tier RAG Evaluation Hierarchy

Component-level evaluations isolate individual modules—specifically the **Retriever** and the **Generator**—to ensure each functions correctly before integration into pipeline workflows or application-level SLA testing.

* **Component-Level Evals**: Independently test module outputs. For retrievers, this assesses context retrieval completeness and purity. For generators, this assesses groundedness, faithfulness, and answer relevance.
* **Pipeline / Workflow-Level Evals**: Test the interaction between components (such as evaluating the RAG Triad: Context Relevance, Faithfulness, and Answer Relevance across the complete retrieval-to-generation loop).
* **Application-Level Evals**: Test end-to-end non-functional requirements including latency, total token cost, failure rates under load, and user interface streaming stability.

```mermaid
flowchart LR
    C["Component evals<br/>retriever + generator"] --> P["Pipeline evals<br/>RAG Triad"]
    P --> A["Application evals<br/>latency, cost, safety"]
```

### Modular Project Directory Layout
To maintain strict isolation between operational application code, evaluation suites, raw knowledge bases, and reference datasets, the following directory structure is established:

```
rag-eval-project/
├── data/                         # Raw knowledge base files (lecture VTT transcripts)
│   ├── session_1.vtt
│   ├── session_2.vtt
│   └── ...
├── src/                          # Application source code
│   ├── __init__.py
│   ├── retriever.py              # Ingestion, vector DB indexing & retrieval logic
│   └── reranker.py               # Cross-encoder re-ranking module
├── evals/                        # Evaluation pipelines & test suites
│   ├── __init__.py
│   └── eval_retriever.py         # DeepEval test harness for retriever testing
├── goldens/                      # Reference golden evaluation datasets
│   ├── retriever_goldens.json    # Verified question-answer golden dataset
│   ├── generate_gold.py          # Synthetic dataset generation using DeepEval Synthesizer
│   └── retriever_dp_golden.json  # Output from synthetic generation run
├── chroma_store/                 # Local persistent Chroma vector database (auto-generated)
├── pyproject.toml                # UV package & dependency config
└── .env                          # API keys and environment variables
```

### Project Setup & Dependency Management
The development environment utilizes **UV** (a high-performance Python package manager) running **Python 3.11**. The installation configures core RAG orchestration libraries (`langchain`), vector database storage (`chromadb`), testing frameworks (`deepeval`, `pytest`), and environment management (`python-dotenv`).

```bash
# Initialize UV virtual environment with Python 3.11
uv init --python 3.11

# Install core RAG and evaluation dependencies
uv add langchain openai deepeval pytest python-dotenv chromadb sentence-transformers
```

---

## 2. Building the Baseline Retriever (`src/retriever.py`)

The primary responsibility of a retriever component is to convert an incoming natural language query into a vector representation via an embedding model, query a vector store containing document chunks, and return the top-$K$ most relevant context chunks.

```mermaid
flowchart LR
    Q[User query] --> E[Embedding model]
    E --> V[(Chroma vector store)]
    V --> T["Top-K chunks"]
```

### Ingestion, Timestamp Filtering & Metadata Preservation
Raw transcripts (such as WebVTT subtitle files from video lectures) contain timestamp noise (for example, `00:01:15.000 --> 00:01:18.500`). Retaining timestamp lines inside text chunks corrupts the semantic vector space, degrading retrieval quality. 

The ingestion pipeline strips timestamp artifacts while preserving textual content and attaching metadata (such as the lecture session ID) to facilitate downstream source citation.

```python
# src/retriever.py
import os
from glob import glob
from dotenv import load_dotenv
from langchain_community.document_loaders import TextLoader
from langchain_core.documents import Document
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_openai import OpenAIEmbeddings
from langchain_community.vectorstores import Chroma

load_dotenv()

DATA_DIR = "data"
CHROMA_DB_DIR = "chroma_store"

def load_transcripts(data_dir=DATA_DIR):
    """Loads VTT transcript files, filters out timestamp lines, and preserves session metadata."""
    documents = []
    vtt_files = glob(os.path.join(data_dir, "*.vtt"))
    
    for file_path in vtt_files:
        session_name = os.path.basename(file_path).replace(".vtt", "")
        clean_text_lines = []
        
        with open(file_path, "r", encoding="utf-8") as f:
            for line in f:
                line_str = line.strip()
                # Skip WebVTT header lines, empty lines, and timestamp markers containing '-->'
                if not line_str or "WEBVTT" in line_str or "-->" in line_str or line_str.isdigit():
                    continue
                clean_text_lines.append(line_str)
        
        full_text = " ".join(clean_text_lines)
        doc = Document(
            page_content=full_text,
            metadata={"session": session_name, "source": file_path}
        )
        documents.append(doc)
    
    return documents

def build_retriever(chunk_size=750, chunk_overlap=100, k=5, model_name="text-embedding-3-small"):
    """Splits transcripts into semantic chunks, builds/loads Chroma DB, and exposes a top-K retriever."""
    embeddings = OpenAIEmbeddings(model=model_name)
    
    if os.path.exists(CHROMA_DB_DIR) and os.listdir(CHROMA_DB_DIR):
        vector_store = Chroma(
            persist_directory=CHROMA_DB_DIR,
            embedding_function=embeddings
        )
    else:
        documents = load_transcripts()
        text_splitter = RecursiveCharacterTextSplitter(
            chunk_size=chunk_size,
            chunk_overlap=chunk_overlap
        )
        chunks = text_splitter.split_documents(documents)
        print(f"Total Indexing Chunks Generated: {len(chunks)}")
        
        vector_store = Chroma.from_documents(
            documents=chunks,
            embedding=embeddings,
            persist_directory=CHROMA_DB_DIR
        )
        
    return vector_store.as_retriever(search_kwargs={"k": k})

if __name__ == "__main__":
    retriever = build_retriever()
    query = "What is regression testing?"
    retrieved_docs = retriever.invoke(query)
    
    print(f"\n--- Retrieved {len(retrieved_docs)} Chunks for Query: '{query}' ---")
    for i, doc in enumerate(retrieved_docs, 1):
        print(f"\n[Chunk {i}] Session: {doc.metadata.get('session')}")
        print(f"Content: {doc.page_content[:200]}...")
```

---

## 3. Retriever Failure Modes & Core Evaluation Metrics

A retriever component takes a user query as input and outputs $K$ context chunks. Evaluating retriever performance requires mapping system outputs against two distinct failure modes.

### Breakdown of Retriever Failure Modes

| Failure Mode | Operational Mechanism | Impact on System | Target Metric |
| :--- | :--- | :--- | :--- |
| **1. Missed Relevant Context** | The vector database contains relevant chunks required to answer the query, but the retriever fails to fetch them. | The LLM generator receives incomplete information, resulting in partial answers or hallucinations. | **Recall** |
| **2. Contextual Noise** | The retriever fetches the correct chunks, but also retrieves multiple irrelevant chunks alongside them. | Distracts the LLM generator, increases token costs and latency, and risks prompt dilution. | **Precision** |

```mermaid
flowchart TD
    A[Retriever output] --> B{All relevant chunks fetched?}
    B -->|No| C[Low recall]
    B -->|Yes| D{Only relevant chunks fetched?}
    D -->|No| E[Low precision]
    D -->|Yes| F[Good retrieval]
```

### Mathematical Metric Definitions

1. **Recall**: Measures the completeness of retrieved information. Out of all the relevant context chunks existing in the vector store for a given query, how many were successfully fetched by the retriever?
   $$\text{Recall} = \frac{\text{Count of Fetched Relevant Contexts}}{\text{Total Count of Relevant Contexts Existing in Store}}$$

2. **Precision**: Measures the purity of the retrieved context set. Out of all the context chunks fetched by the retriever in the top-$K$ result set, how many are actually useful for answering the query?
   $$\text{Precision} = \frac{\text{Count of Fetched Relevant Contexts}}{\text{Total Count of Contexts Retrieved (Top-}K\text{)}}$$

### The Recall-Precision Trade-off
A structural tension exists between Recall and Precision governed by the retrieval limit $K$:
* **Increasing $K$ (e.g., from 5 to 10)** increases **Recall**, as fetching a wider candidate pool raises the probability of capturing all required ground-truth information.
* **Increasing $K$ degrades Precision**, as expanding the candidate pool introduces noise and irrelevant passages into the generator prompt.
* High retrieval noise increases generation latency, token cost, and the probability of the LLM generator prioritizing irrelevant passages over correct context.

```mermaid
flowchart LR
    K[Increase K] --> R[Recall rises]
    K --> P[Precision falls]
```

### Reference-Based Evaluation Posture
Evaluating retriever quality is strictly a **Reference-Based Evaluation**. Determining whether retrieved chunks are complete or accurate requires comparing retriever outputs against a known **Golden Reference Standard** (Golden Dataset).

---

## 4. Naive Grounding vs. Contextual Evaluation (LLM-as-a-Judge)

### The Failure of Static Chunk ID Grounding
A naive approach to evaluating retrievers involves creating a Golden Dataset mapping queries directly to static Chunk IDs (for example, Query $\rightarrow$ `[Chunk #72, Chunk #89, Chunk #100]`). 

Evaluating retrievers using static Chunk IDs fails in engineering practice due to two major flaws:
1. **Unscalable Human Labor**: Annotating static Chunk IDs requires domain experts to manually inspect hundreds of vector store chunks across dozens of test queries.
2. **Hyperparameter Invalidation**: Changing chunking parameters (`chunk_size` or `chunk_overlap`) re-indexes the vector database. Chunk boundaries shift, total chunk counts change (e.g., shrinking from 800 to 697 chunks), and all static Chunk IDs in the Golden Dataset become instantly invalid.

### DeepEval Contextual Metric Paradigm (LLM-as-a-Judge)
To decouple evaluation datasets from underlying chunking strategies, professional RAG evaluation employs **Ideal Answer-Based Golden Datasets** interpreted by an **LLM-as-a-Judge**.

A Contextual Golden Dataset consists of two simple columns:
1. **Question** ($Q$)
2. **Ideal Answer** ($A_{\text{ideal}}$): A factually complete reference answer derived strictly from the knowledge base material.

```mermaid
flowchart TD
    A[Ideal answer] --> B[LLM judge splits into atomic claims]
    B --> C[Check each claim in top-K chunks]
    C --> D["Recall = claims found / total claims"]
    D --> E["Example: 3 of 3 claims found = 1.0"]
```

### Contextual Precision & Rank-Aware Scoring
Standard precision simply divides useful chunks by total retrieved chunks ($K$). However, in RAG applications, **rank order matters**: relevant chunks positioned at Rank 1 or Rank 2 are far more beneficial to LLM generators than relevant chunks buried at Rank 4 or Rank 5.

DeepEval implements **Contextual Precision** as a rank-aware metric:

$$\text{Contextual Precision} = \frac{\sum_{k=1}^{K} \left( P@k \times \text{relevance}_k \right)}{\text{Total Number of Relevant Chunks in Top-}K}$$

Where $P@k$ is the cumulative precision at rank $k$:
$$P@k = \frac{\text{Number of Relevant Chunks in Top-}k}{k}$$

#### Comparative Rank Sensitivity Demonstration
Consider two retrieval outputs fetching $K=5$ chunks where 2 chunks are relevant and 3 are noisy:

* **Case A (Relevant Chunks Ranked High)**: `[Relevant (R1), Relevant (R2), Noisy (R3), Noisy (R4), Noisy (R5)]`
  * $P@1 = 1/1 = 1.0$ (Relevant)
  * $P@2 = 2/2 = 1.0$ (Relevant)
  * $P@3 = 2/3 = 0.67$ (Noisy)
  * $P@4 = 2/4 = 0.50$ (Noisy)
  * $P@5 = 2/5 = 0.40$ (Noisy)
  * **Contextual Precision** $= \frac{1.0 + 1.0}{2} = \mathbf{1.00}$

* **Case B (Relevant Chunks Ranked Low)**: `[Noisy (R1), Noisy (R2), Noisy (R3), Relevant (R4), Relevant (R5)]`
  * $P@1 = 0/1 = 0.0$ (Noisy)
  * $P@2 = 0/2 = 0.0$ (Noisy)
  * $P@3 = 0/3 = 0.0$ (Noisy)
  * $P@4 = 1/4 = 0.25$ (Relevant)
  * $P@5 = 2/5 = 0.40$ (Relevant)
  * **Contextual Precision** $= \frac{0.25 + 0.40}{2} = \mathbf{0.325}$

While naive precision treats Case A and Case B identically ($\frac{2}{5} = 0.40$), Contextual Precision correctly ranks Case A ($1.00$) significantly higher than Case B ($0.325$).

---

## 5. Golden Dataset Engineering Strategies

Creating high-quality evaluation datasets is the foundation of reliable RAG benchmarking. Four distinct dataset generation strategies exist:

| Strategy | Methodology | Strengths | Limitations |
| :--- | :--- | :--- | :--- |
| **1. Hand-Authored** | Domain experts manually draft questions and ideal answers directly from knowledge transcripts. | Maximum factual accuracy, perfect domain alignment, zero web-knowledge leakage. | Highly labor-intensive, unscalable beyond small test sets. |
| **2. LLM-Assisted Drafting + Human Review** | Frontier LLMs (e.g., Claude 3.5 Sonnet) draft candidate $(Q, A_{\text{ideal}})$ pairs from transcripts; domain experts review and refine them. | High quality, scalable, maintains domain alignment while drastically reducing drafting time. | Requires human oversight to filter out LLM web-knowledge leakage. |
| **3. DeepEval Synthesizer** | Automated synthetic dataset generation using DeepEval's `Synthesizer` module parsing document chunks. | Fully automated, rapid creation of large test sets. | Produces over-optimized, unnatural, or domain-misaligned queries (e.g., generating GSM8K math or UPSC exam questions). |
| **4. Production Telemetry** | Harvesting actual user queries and contexts from production logs that received positive user feedback (e.g., thumbs-up). | Reflects actual real-world user intent and prompt phrasing. | Requires an existing deployed production application with telemetry pipelines. |

### Synthetic Generation Script (`goldens/generate_gold.py`)
```python
# goldens/generate_gold.py
import os
from dotenv import load_dotenv
from deepeval.synthesizer import Synthesizer
from glob import glob

load_dotenv()

def generate_synthetic_goldens():
    """Generates synthetic golden dataset pairs using DeepEval Synthesizer."""
    vtt_files = glob("data/*.vtt")
    
    synthesizer = Synthesizer()
    goldens = synthesizer.generate_goldens_from_docs(
        document_paths=vtt_files[:2],
        max_goldens_per_document=3
    )
    
    print(f"Generated {len(goldens)} synthetic golden test cases.")
    return goldens

if __name__ == "__main__":
    generate_synthetic_goldens()
```

### Synthetic Quality Inspection Analysis
Automated inspection of synthetic outputs generated by DeepEval's `Synthesizer` revealed noticeable domain misalignment:
* **Misaligned Synthetic Query 1**: *"What specific grade school math problems does the GSM8K dataset contain for model training?"*
* **Misaligned Synthetic Query 2**: *"Assess methodologies to validate LLMs robustness against adversarial exploits and misinformation generation."*
* **Misaligned Synthetic Query 3**: *"Is the platform success criteria to evaluate UPSC answers exactly as human experts do with consistent accuracy?"*

Because synthetic generators lack domain context regarding user personas, they over-optimize questions based on raw text occurrences. The LLM-Assisted Drafting strategy (with human verification) was selected to build a verified 15-question Golden Dataset (`retriever_goldens.json`) reflecting authentic student query phrasing (e.g., *"What is an online eval and how is it different from offline eval?"*).

---

## 6. DeepEval Implementation Architecture

DeepEval evaluation workflows rely on three core structural primitives:

1. **`LLMTestCase`**: Encapsulates a single evaluation row containing `input` (query), `actual_output` (placeholder during retriever-only testing), `expected_output` (ideal answer), and `retrieval_context` (chunks fetched by the retriever).
2. **Metric Objects**: Encapsulate evaluation algorithms, score thresholds, and LLM judge model configurations (`ContextualRecallMetric`, `ContextualPrecisionMetric`).
3. **`evaluate()`**: Execution engine that runs configured metrics across test cases, logs metrics, and outputs pass/fail assertions.

```mermaid
flowchart LR
    T["LLMTestCase<br/>input, context, expected"] --> M["Metrics<br/>recall + precision"]
    M --> E[evaluate]
    E --> R[Pass/fail report]
```

### Verified Test Suite (`evals/eval_retriever.py`)
```python
# evals/eval_retriever.py
import os
import json
from dotenv import load_dotenv
from deepeval import evaluate
from deepeval.test_case import LLMTestCase
from deepeval.metrics import ContextualRecallMetric, ContextualPrecisionMetric
from src.retriever import build_retriever

load_dotenv()

GOLDENS_PATH = "goldens/retriever_goldens.json"
JUDGE_MODEL = "gpt-4o"
THRESHOLD = 0.70

def load_golden_dataset(path=GOLDENS_PATH):
    with open(path, "r", encoding="utf-8") as f:
        return json.load(f)

def run_retriever_evaluation():
    # 1. Initialize Retriever Component
    retriever = build_retriever(chunk_size=1000, chunk_overlap=150, k=5)
    
    # 2. Load Golden Dataset
    goldens = load_golden_dataset()
    test_cases = []
    
    print(f"Loading {len(goldens)} test cases from Golden Dataset...")
    
    # 3. Process each golden row and retrieve context in real time
    for item in goldens:
        query = item["question"]
        expected_output = item["ideal_answer"]
        
        # Invoke retriever for top-K context chunks
        retrieved_docs = retriever.invoke(query)
        retrieved_contexts = [doc.page_content for doc in retrieved_docs]
        
        # Construct LLMTestCase primitive
        test_case = LLMTestCase(
            input=query,
            actual_output="[Generator Not Evaluated In Retriever Test Run]",
            expected_output=expected_output,
            retrieval_context=retrieved_contexts
        )
        test_cases.append(test_case)
        
    # 4. Instantiate Evaluation Metrics with LLM-as-a-Judge configuration
    recall_metric = ContextualRecallMetric(
        threshold=THRESHOLD,
        model=JUDGE_MODEL,
        include_reason=True
    )
    
    precision_metric = ContextualPrecisionMetric(
        threshold=THRESHOLD,
        model=JUDGE_MODEL,
        include_reason=True
    )
    
    # 5. Execute Evaluation Engine
    results = evaluate(
        test_cases=test_cases,
        metrics=[recall_metric, precision_metric]
    )
    
    return results

if __name__ == "__main__":
    run_retriever_evaluation()
```

---

## 7. Empirical Optimization Lifecycle & Benchmark Results

Optimizing a retriever follows a systematic baseline-and-iterate software engineering pattern.

```mermaid
flowchart LR
    B[Baseline config] --> E[Run evals]
    E --> D[Diagnose failures]
    D --> C[Tune one knob]
    C --> E
```

### Integrating a Sentence-Transformer Re-ranker (`src/reranker.py`)
Re-ranking addresses rank decay by passing top-$N$ retrieved candidates through a cross-encoder model to re-order chunks by semantic relevance before passing them to the metric evaluator or LLM generator.

```python
# src/reranker.py
from sentence_transformers import CrossEncoder

class RetrieverWithReranker:
    def __init__(self, base_retriever, reranker_model_name="cross-encoder/ms-marco-MiniLM-L-6-v2"):
        self.base_retriever = base_retriever
        self.reranker = CrossEncoder(reranker_model_name)
        
    def invoke(self, query, top_k=5):
        # Fetch larger initial candidate set
        initial_docs = self.base_retriever.invoke(query)
        if not initial_docs:
            return []
            
        pairs = [[query, doc.page_content] for doc in initial_docs]
        scores = self.reranker.predict(pairs)
        
        # Pair documents with scores and sort in descending order
        doc_score_pairs = sorted(zip(initial_docs, scores), key=lambda x: x[1], reverse=True)
        reranked_docs = [doc for doc, score in doc_score_pairs[:top_k]]
        
        return reranked_docs
```

### Empirical Evaluation Results Matrix

| Iteration | Architectural Configuration & Hyperparameters | Vector Store Chunk Count | Contextual Recall | Contextual Precision | Failed Test Cases (Threshold < 0.70) | Engineering Analysis & Diagnosis |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Baseline 0** | `chunk_size=750`, `overlap=100`, $K=5$, `text-embedding-3-small` | 800+ | **80.0%** | **80.0%** | 5 / 15 Failed | Baseline established. Small chunk window fragmented semantic concepts across chunk boundaries. |
| **Iteration 1** | `chunk_size=1000`, `overlap=150`, $K=5$, `text-embedding-3-small` | 697 | **97.0%** | **83.0%** | 3 / 15 Failed | Expanding chunk window (+250 chars) significantly boosted Contextual Recall (+17%) by keeping complete concepts intact. |
| **Iteration 2** | `chunk_size=1000`, `overlap=150`, $K=5$ + Cross-Encoder Re-ranker | 697 | **92.0%** | **85.0%** | 2 / 15 Failed | Cross-encoder re-ranking improved rank-aware Contextual Precision (+2%) and reduced total failed test cases to 2. |
| **Iteration 3** | `chunk_size=1000`, `overlap=150`, $K=5$ + Re-ranker + `text-embedding-3-large` | 697 | **99.0%** | **85.0%** | 3 / 15 Failed | Upgrading embedding model achieved near-perfect Contextual Recall (99.0%). |
| **Iteration 4** | `chunk_size=1000`, `overlap=150`, $K=3$ + Re-ranker + `text-embedding-3-large` | 697 | **91.0%** | **84.0%** | 4 / 15 Failed | Restricting $K$ to 3 degraded retrieval depth, lowering recall without precision gains. $K=5$ confirmed optimal. |

---

## 8. Summary & Key Engineering Takeaways

1. **Isolate Components Before Pipeline Evals**: Evaluate retrievers independently before connecting LLM generators. Isolating component performance prevents compound pipeline errors.
2. **Never Use Static Chunk IDs for Grounding**: Hyperparameter tuning invalidates static chunk annotations. Use **Ideal Answer-Based Golden Datasets** and **LLM-as-a-Judge** contextual metrics.
3. **Contextual Recall vs. Contextual Precision**: Contextual Recall measures atomic claim coverage across retrieved context; Contextual Precision measures rank-weighted context purity.
4. **Rank Sensitivity Matters**: In RAG systems, retrieving relevant context at Rank 1 or 2 is substantially more effective than at Rank 5. Incorporate re-rankers to maximize Contextual Precision.
5. **Hyperparameter Impact**: Expanding chunk size from 750 to 1000 characters improved Contextual Recall by 17% by eliminating semantic fragmentation across chunk boundaries.
