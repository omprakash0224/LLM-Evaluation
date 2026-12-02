# ***Comprehensive Study Notes: Introduction to LLM Evaluations (Model Evals vs Application Evals)***

---

## ***1\. What Are LLM Evaluations (Evals)?***

* ***Definition**: **LLM Evals** are **systematic** and **repeatable tests** used to evaluate a Large Language Model (LLM) or an LLM-powered application against **clear, predefined criteria**.*  
* ***Core Characteristics of LLM Evals**:*  
  * ***Systematic**: Evals avoid informal or unstructured "vibe testing" (e.g. randomly asking five questions). Instead, structured datasets are built—such as gathering 100 real user chat interactions—to test edge cases and capture real-world user behavior.*  
  * ***Repeatable**: Evals allow developers to run the exact same test dataset whenever software components change (e.g. altering system prompts, switching base models, changing retrievers, or adjusting chunking strategies). This enables fair version-to-version comparisons (e.g. Version 1 vs Version 2\) to verify system improvements.*  
  * ***Clear Criteria**: Evals judge outputs against specific criteria, such as answer correctness, simplicity of explanation, adherence to reference material, and tone/safety compliance.*  
* ***LLM Eval vs. Traditional Machine Learning Metrics**:*  
  * *In traditional Machine Learning and Deep Learning, evaluation referred strictly to individual metrics (e.g. accuracy, precision, recall).*  
  * *An **LLM Eval is NOT just a metric**; it represents the **entire testing setup**.*  
  * *The testing setup encompasses:*  
    1. ***Target Component**: The specific module being tested (e.g. a retriever).*  
    2. ***Criteria & Metrics**: The performance standards used (e.g. retrieval accuracy).*  
    3. ***Test Dataset**: The dataset prepared for evaluation.*  
    4. ***Execution Timing**: Whether testing occurs offline or in production.*  
    5. ***Evaluation Tools**: Tools and frameworks used to run tests (e.g. Ragas).*  
* ***Key Practical Questions Answered by Evals**:*  
  * *Can the model be used for a specific task or application?*  
  * *Is the system good enough to ship to production?*  
  * *Did prompt V2 improve over prompt V1?*  
  * *Is a RAG answer grounded in retrieved context?*  
  * *Is an AI Agent completing its task correctly?*  
  * *Is the chatbot safe for real users, and is response latency under control?*

---

## ***2\. Two Core Types of LLM Evals***

*LLM evaluations are broadly categorized into **Model Evals** and **Application Evals**.*

| *Category* | *Primary Target* | *Primary Stakeholder / Audience* | *Key Focus Question* |
| ----- | ----- | ----- | ----- |
| ***Model Evals*** | *The raw base LLM itself* | *Frontier AI Labs & AI Engineers (for model selection)* | *"Can the model do this task?"* |
| ***Application Evals*** | *The full LLM-powered application* | *AI Engineers (building & deploying apps)* | *"Will our product work properly?"* |

*(Note: "Model Eval" and "Application Eval" are helpful functional distinctions used to simplify evaluation workflows, though industry terminology often groups both under "LLM Evals").*

---

## ***3\. Model Evals: Assessing Base Model Capabilities***

* ***Purpose**: Model evals assess and document the foundational capabilities of a raw base model using standardized benchmarks.*  
* ***Role of AI Engineers**: Model evals are primarily created and run by frontier AI research labs when releasing new models. AI engineers rarely run model evals directly; however, understanding how to read benchmarks is essential for selecting the right model (e.g. OpenAI, Anthropic, or Open-Source LLMs) for a given project.*

### ***The 8 Core Model Capabilities Tested***

1. ***Reasoning**: Thinking step-by-step to solve complex problems.*  
2. ***Knowledge**: General world knowledge prior to the model's knowledge cutoff date.*  
3. ***Basic Maths**: Solving mathematical problems.*  
4. ***Coding**: Generating, understanding, and debugging code.*  
5. ***Instruction Following**: Accurately adhering to sequential instructions.*  
6. ***Long Context Handling**: Extracting accurate information from massive text contexts.*  
7. ***Multimodal Understanding**: Processing and understanding inputs across images, text, and audio.*  
8. ***Tool Use**: Properly utilizing external tools and APIs.*

### ***Popular Benchmark Examples***

* ***General Knowledge & Reasoning**: **MMLU***  
* ***Mathematics**: **GSM8K** (Grade School Math)*  
* ***Coding**: **SWE-bench**, **HumanEval***  
* ***Instruction Following**: **IFEval***  
* ***Long Context**: **Needle In A Haystack***  
* ***Multimodal**: **MMMU***

---

## ***4\. Application Evals: Assessing End-to-End AI Systems***

* ***Purpose**: Application evals assess the performance and behavior of a complete LLM-powered application, evaluating both the overall system and its individual components.*  
* ***Why Application Evals Are Essential**:*  
  * *An LLM is only **one component** within a larger application architecture.*  
  * *Complete AI applications rely on many surrounding modules, including user interfaces, system prompts, API/tool calls, orchestration logic (e.g. LangGraph branching or parallel execution), application guardrails, output parsers, memory/context systems, retrieval setups (embedding models and vector databases), monitoring setups, and feedback loops.*  
  * ***The Smartphone Analogy**: Having a fast processor (e.g. Snapdragon or MediaTek) does not automatically make a smartphone great. A quality smartphone requires testing all integrated components, such as the operating system, camera, graphics card, screen, audio, and battery. Similarly, a capable base LLM does not guarantee a successful application—AI engineers must evaluate the entire system built around it.*

### ***The Two Levels of Application Evals***

1. ***Component-Level Evals**: Assessing individual modules within the application pipeline (e.g. testing retriever accuracy, embedding model effectiveness, or re-ranker performance).*  
2. ***System-Level (End-to-End) Evals**: Assessing the overall end-to-end user experience and product requirements (e.g. factual accuracy, faithfulness, safety, cost per token, and response latency).*

---

## ***5\. Summary Overview***

* ***LLM Evals** represent a complete testing setup—combining datasets, criteria, timing, tools, and metrics—rather than a single score.*  
* ***Model Evals** measure raw base model capabilities across standard benchmarks to guide model selection.*  
* ***Application Evals** test both component-level modules and end-to-end system workflows to ensure production readiness.*

---

*🧪 We could convert these notes into a practice quiz or set of flashcards to help test your knowledge of LLM evaluation concepts.*

