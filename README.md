# Awesome-LLM-Evaluation-Benchmarking

# Top LLM Evaluation & Benchmarking Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Automated Evals, LLM-as-a-Judge, RAG & Agent Benchmarking, Red-Teaming & Regression Testing*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **LLM Evaluation & Benchmarking**. These tools systematically measure, stress-test, and monitor large language models, RAG pipelines, and autonomous agents—evaluating accuracy, faithfulness, groundedness, instruction following, coding/reasoning benchmarks, hallucination rates, and prompt-injection resilience across CI/CD and production traces.

**Examples** include Palantir Large Language Model (LLM) Benchmarks, Braintrust, LangSmith, Weights & Biases Weave, Patronus AI, Confident AI, Galileo, Arize Phoenix, Scale AI SEAL, and Hugging Face (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for foundation model evaluation harnesses (`lm-evaluation-harness`, `evalplus`, `OpenCompass`, `HELM`), CI/CD unit-testing and RAG evaluation frameworks (`DeepEval`, `Ragas`, `Promptfoo`, `Inspect AI`, `Giskard`), and self-hosted LLM tracing/eval platforms (`Arize Phoenix`, `Langfuse`, `Opik`, `TruLens`) — ideal for AI engineers, ML researchers, and QA teams building reliable, hallucination-resistant AI systems.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir Large Language Model (LLM) Benchmarks (AIP Evals)](https://palantir.com)**  
  Enterprise LLM evaluation and benchmarking suite testing model accuracy, tool-calling reliability, and domain task performance directly against organizational ontologies.

- **[Braintrust](https://braintrust.dev)**  
  End-to-end AI evaluation, prompt playground, and observability platform enabling teams to score LLM outputs, run CI/CD regression suites, and curate production datasets.

- **[LangSmith (LangChain)](https://langchain.com)**  
  Unified LLM debugging, testing, and evaluation platform supporting offline dataset benchmarks, LLM-as-a-Judge evaluators, human annotation queues, and online tracing.

- **[Weights & Biases Weave](https://wandb.ai)**  
  LLMOps evaluation and tracing toolkit allowing AI teams to track model generations, run versioned evaluation scorers, and compare prompt/model iterations side by side.

- **[Patronus AI](https://patronus.ai)**  
  Automated AI evaluation and hallucination detection platform offering proprietary Lynx judge models, adversarial red-teaming, and enterprise compliance benchmarks.

- **[Confident AI](https://confident-ai.com)**  
  Cloud evaluation and LLM testing platform built around open-source DeepEval providing hosted benchmark dashboards, dataset management, and regression alerts.

- **[Galileo](https://rungalileo.io)**  
  GenAI evaluation and observability suite powered by Luna evaluation foundation models for real-time hallucination detection, RAG metrics, and prompt optimization.

- **[Arize Phoenix Cloud (Arize AX)](https://arize.com)**  
  Managed OpenTelemetry-native AI observability and evaluation platform offering LLM-as-a-Judge experiments, trace root-cause analysis, and dataset curation.

- **[Scale AI SEAL (Safety, Evaluations, and Alignment Lab)](https://scale.com)**  
  Private, contamination-free frontier LLM evaluation leaderboards and enterprise red-teaming benchmarks assessing reasoning, coding, and safety alignment.

- **[Hugging Face (Open LLM Leaderboard & Evaluation Suites)](https://huggingface.co)**  
  Collaborative AI hub hosting standardized foundation model leaderboards, benchmark datasets, and managed evaluation jobs across open-weight models.

## Open-Source GitHub Projects

- **[EleutherAI lm-evaluation-harness (`EleutherAI/lm-evaluation-harness`)](https://github.com)**  
  MIT-licensed industry-standard framework for few-shot evaluation of autoregressive language models across 60+ academic, reasoning, math, and multilingual benchmarks.

- **[Promptfoo (`promptfoo/promptfoo`)](https://github.com)**  
  MIT-licensed CLI and local web UI for testing prompts, models, and RAG pipelines with declarative YAML assertions, side-by-side matrix comparisons, and automated LLM red-teaming.

- **[DeepEval (`confident-ai/deepeval`)](https://github.com)**  
  Apache-2.0 Pytest-style LLM evaluation framework offering 14+ research-backed metrics (G-Eval, faithfulness, contextual relevancy, hallucination, toxicity) for CI/CD pipelines.

- **[Ragas (`explodinggradients/ragas`)](https://github.com)**  
  Apache-2.0 evaluation framework purpose-built for Retrieval-Augmented Generation (RAG) and agent workflows with synthetic test-set generation and reference-free metrics.

- **[Inspect AI (`UKGovernmentBEIS/inspect_ai`)](https://github.com)**  
  MIT-licensed open-source framework created by the UK AI Safety Institute for evaluating LLM capabilities, agentic tool use, coding sandboxes, and safety risks.

- **[Arize Phoenix (`Arize-ai/phoenix`)](https://github.com)**  
  Open-source AI observability and evaluation platform built on OpenTelemetry enabling local/self-hosted trace inspection, RAG relevance scoring, and LLM-as-a-Judge experiments.

- **[Langfuse (`langfuse/langfuse`)](https://github.com)**  
  MIT-licensed open-source LLM engineering platform uniting nested trace observability, prompt version management, dataset runs, human annotation, and automated eval scorers.

- **[Comet Opik (`comet-ml/opik`)](https://github.com)**  
  Apache-2.0 open-source LLM evaluation and observability platform supporting high-volume trace logging, PyTest integration, and hallucination/moderation judges.

- **[OpenCompass (`open-compass/opencompass`)](https://github.com)**  
  Apache-2.0 comprehensive LLM and multimodal evaluation platform supporting 100+ benchmarks, distributed GPU evaluation, and needle-in-a-haystack long-context tests.

- **[Stanford HELM (`stanford-crfm/helm`)](https://github.com)**  
  Apache-2.0 Holistic Evaluation of Language Models framework assessing foundation models across accuracy, calibration, robustness, fairness, bias, toxicity, and efficiency.

- **[Giskard (`Giskard-AI/giskard`)](https://github.com)**  
  Apache-2.0 automated testing and vulnerability scanning library for LLMs and RAG agents detecting hallucinations, prompt injections, PII leakage, and bias.

- **[TruLens (`truera/trulens`)](https://github.com)**  
  MIT-licensed evaluation and tracking toolkit measuring the RAG Triad (context relevance, groundedness, answer relevance) and agentic trajectories via programmable feedback functions.

- **[Lighteval (`huggingface/lighteval`)](https://github.com)**  
  Apache-2.0 lightweight all-in-one evaluation suite by Hugging Face powering the Open LLM Leaderboard with vLLM, TGI, Accelerate, and custom task support.

- **[EvalPlus (`evalplus/evalplus`)](https://github.com)**  
  Apache-2.0 rigorous code-generation benchmarking framework extending HumanEval and MBPP with 80x more edge-case test inputs to expose brittle LLM code synthesis.

- **[SWE-agent / SWE-bench (`princeton-nlp/SWE-bench`)](https://github.com)**  
  MIT-licensed software engineering benchmark evaluating autonomous coding agents on resolving real-world GitHub issues across popular Python repositories.

- **[NVIDIA Garak (`NVIDIA/garak`)](https://github.com)**  
  Apache-2.0 LLM vulnerability scanner probing foundation models and endpoints for jailbreaks, prompt injection, data leakage, and hallucination failure modes.

- **[UpTrain (`uptrain-ai/uptrain`)](https://github.com)**  
  Apache-2.0 open-source framework providing 20+ preconfigured checks for evaluating RAG accuracy, context utilization, tone, and code correctness.

### Additional Strong Open-Source Options

- **[OpenAI Evals (`openai/evals`)](https://github.com)** for an MIT-licensed registry and framework of YAML-defined model-graded and exact-match LLM benchmarks.
- **[Chatbot Arena / FastChat (`lm-sys/FastChat`)](https://github.com)** for crowdsourced pairwise blind human preference voting and Elo rating computation across LLMs.
- **[Autoevals (`braintrustdata/autoevals`)](https://github.com)** for standalone TypeScript and Python scoring functions (Factuality, ClosedQA, Levenshtein, Embedding similarity).
- **[Agenta (`Agenta-AI/agenta`)](https://github.com)** for an open-source LLMOps prompt playground, human annotation UI, and automated evaluation workflow platform.
- **[PyRIT (`Azure/PyRIT`)](https://github.com)** for Microsoft's open-source Python Risk Identification Tool automating multi-turn adversarial red-teaming of generative AI systems.

**Frameworks for building custom systems**: Combine **lm-evaluation-harness / Lighteval** (for base/fine-tuned model benchmarks) with **DeepEval / Ragas / Promptfoo** (for CI/CD RAG & agent regression tests), **NVIDIA Garak** (for red-team security scanning), and **Arize Phoenix / Langfuse** (for production trace evaluation) for a complete, reproducible LLM evaluation stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
