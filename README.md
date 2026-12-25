![Awesome LLM Evaluation & Benchmarking](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome-LLM-Evaluation-Benchmarking

## Top LLM Evaluation & Benchmarking Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Automated Evals, LLM-as-a-Judge, RAG & Agent Benchmarking, Red-Teaming & Regression Testing*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **LLM Evaluation & Benchmarking**. These tools systematically measure, stress-test, and monitor large language models, RAG pipelines, and autonomous agents—evaluating accuracy, faithfulness, groundedness, instruction following, coding/reasoning benchmarks, hallucination rates, and prompt-injection resilience across CI/CD and production traces.



**Examples** include Palantir Large Language Model (LLM) Benchmarks, Braintrust, LangSmith, Weights & Biases Weave, Patronus AI, Confident AI, Galileo, Arize Phoenix, Scale AI SEAL, and Hugging Face (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for foundation model evaluation harnesses (`lm-evaluation-harness`, `evalplus`, `OpenCompass`, `HELM`), CI/CD unit-testing and RAG evaluation frameworks (`DeepEval`, `Ragas`, `Promptfoo`, `Inspect AI`, `Giskard`), and self-hosted LLM tracing/eval platforms (`Arize Phoenix`, `Langfuse`, `Opik`, `TruLens`) — ideal for AI engineers, ML researchers, and QA teams building reliable, hallucination-resistant AI systems.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [🏢 SaaS/Hosted Platforms](#-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global LLM evaluation, observability, and AI testing market is estimated at **$1.5B–$3B+ in 2026** (and growing rapidly alongside enterprise agentic AI adoption). The sector is **moderately fragmented** with no single winner-take-all monopoly—spanning hyperscale data/AI platforms (Palantir, Scale AI), specialized LLMOps/eval startups (LangSmith, Braintrust, Patronus AI), and a thriving open-source ecosystem (`langfuse`, `promptfoo`, `deepeval`, `ragas`).

## 🏢 SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Palantir Large Language Model (LLM) Benchmarks (AIP Evals)](https://palantir.com)** | Enterprise LLM evaluation and benchmarking suite testing model accuracy, tool-calling reliability, and domain task performance directly against organizational ontologies. | Commercial contracts start at ~$250,000–$2M+/year (no public per-seat rate card) | Free Developer Tier (perpetual, no 30-day limit; built-in resource & capacity caps for prototyping) | ~$490B market cap (Dec 2026) |
| **[Scale AI SEAL (Safety, Evaluations, and Alignment Lab)](https://scale.com)** | Private, contamination-free frontier LLM evaluation leaderboards and enterprise red-teaming benchmarks assessing reasoning, coding, and safety alignment. | Enterprise custom contracts (negotiated via sales; AWS Marketplace list anchors start in platform/token unit tiers) | Public SEAL Leaderboards are free to view; no self-serve free tier for proprietary evals/red-teaming | $29B valuation (>$1B ARR) |
| **[Hugging Face (Open LLM Leaderboard & Evaluation Suites)](https://huggingface.co)** | Collaborative AI hub hosting standardized foundation model leaderboards, benchmark datasets, and managed evaluation jobs across open-weight models. | PRO: $9/month; Team: $20/user/month; Enterprise: $500/user/month | Free forever: 100 GB private storage, ~5 TB public storage, standard community ZeroGPU/Spaces rate limits | $4.5B valuation (Series D; ~$150M ARR mid-2026) |
| **[LangSmith (LangChain)](https://langchain.com)** | Unified LLM debugging, testing, and evaluation platform supporting offline dataset benchmarks, LLM-as-a-Judge evaluators, human annotation queues, and online tracing. | Plus: $39/seat/month (includes 10,000 base traces/month) | Free Developer Plan: 1 seat, 5,000 base traces/month, 14-day data retention | $3B valuation (Series C, Nov 2026) |
| **[Weights & Biases Weave](https://wandb.ai)** | LLMOps evaluation and tracing toolkit allowing AI teams to track model generations, run versioned evaluation scorers, and compare prompt/model iterations side by side. | Pro: $60/month (up to 10 seats, 100 GB storage, 1.5 GB/mo Weave ingestion; 30-day free trial) | Free forever: 1 model/experiment seat, 5 GB/month cloud storage, 1 GB/month Weave trace ingestion | $1.7B acquisition by CoreWeave (2025) |
| **[Arize Phoenix Cloud (Arize AX)](https://arize.com)** | Managed OpenTelemetry-native AI observability and evaluation platform offering LLM-as-a-Judge experiments, trace root-cause analysis, and dataset curation. | Arize AX Pro: $50/month (50,000 trace spans/mo, 10 GB ingestion, 30-day retention) | Arize AX Free: 25,000 trace spans/month, 1 GB/month ingestion, 15-day retention, 10 signal issues/month | $915M acquisition by Dynatrace (Oct 2026) |
| **[Braintrust](https://braintrust.dev)** | End-to-end AI evaluation, prompt playground, and observability platform enabling teams to score LLM outputs, run CI/CD regression suites, and curate production datasets. | Pro: $249/month (5 GB/mo processed data, 50,000 scores/mo, $100/mo model credits, 30-day retention) | Free Starter: 1 GB/month processed data (~1M spans), 10,000 scores/month, $10/mo model credits, 14-day retention | $800M valuation (Series B, Feb 2026) |
| **[Patronus AI](https://patronus.ai)** | Automated AI evaluation and hallucination detection platform offering proprietary Lynx judge models, adversarial red-teaming, and enterprise compliance benchmarks. | Base: ~$25/month; API usage: $10/1K small eval calls, $20/1K large eval calls | Free Developer Plan: 2 projects, 5 experiments/project, 2-week log retention, $10 initial API credits | ~$406M–$442M est. valuation ($70M total funding, Series B Jun 2026) |
| **[Galileo](https://rungalileo.io)** | GenAI evaluation and observability suite powered by Luna evaluation foundation models for real-time hallucination detection, RAG metrics, and prompt optimization. | Pro: $100/month billed annually ($150/mo monthly; 50,000 traces/month) | Free forever: 5,000 traces/month, unlimited users, unlimited custom evaluations | $68.1M total funding (Series B; valuation undisclosed) |
| **[Confident AI](https://confident-ai.com)** | Cloud evaluation and LLM testing platform built around open-source DeepEval providing hosted benchmark dashboards, dataset management, and regression alerts. | Starter: $200/month (5 projects, ~5–25 GB data); Team: $2,000/month | Free forever: 2 seats, 1 project, ~5 test runs/week, 1–5 GB trace storage/month | $2.7M total seed funding (YC W25; valuation undisclosed) |



## 🛠️ Open-Source GitHub Projects

- **[NeoMundi AI Behavior Cartography](https://github.com/neomundi-io/ai-behavior-cartography)** [![GitHub_Stars](https://img.shields.io/github/stars/neomundi-io/ai-behavior-cartography?style=social&color=white)](https://github.com/neomundi-io/ai-behavior-cartography/stargazers)  
  Apache-2.0 evaluation repository documenting a reproducible TruthfulQA protocol, double-judge checks, and public results for pseudonymous AI profiles.

- **[Chatbot Arena / FastChat (`lm-sys/FastChat`)](https://github.com/lm-sys/FastChat)** [![GitHub_Stars](https://img.shields.io/github/stars/lm-sys/FastChat?style=social&color=white)](https://github.com/lm-sys/FastChat/stargazers)  
  Open platform for training, serving, and evaluating large language models, powering crowdsourced pairwise blind human preference voting and Elo rating computation.

- **[Langfuse (`langfuse/langfuse`)](https://github.com/langfuse/langfuse)** [![GitHub_Stars](https://img.shields.io/github/stars/langfuse/langfuse?style=social&color=white)](https://github.com/langfuse/langfuse/stargazers)  
  MIT-licensed open-source LLM engineering platform uniting nested trace observability, prompt version management, dataset runs, human annotation, and automated eval scorers.

- **[Promptfoo (`promptfoo/promptfoo`)](https://github.com/promptfoo/promptfoo)** [![GitHub_Stars](https://img.shields.io/github/stars/promptfoo/promptfoo?style=social&color=white)](https://github.com/promptfoo/promptfoo/stargazers)  
  MIT-licensed CLI and local web UI for testing prompts, models, and RAG pipelines with declarative YAML assertions, side-by-side matrix comparisons, and automated LLM red-teaming.

- **[Comet Opik (`comet-ml/opik`)](https://github.com/comet-ml/opik)** [![GitHub_Stars](https://img.shields.io/github/stars/comet-ml/opik?style=social&color=white)](https://github.com/comet-ml/opik/stargazers)  
  Apache-2.0 open-source LLM evaluation and observability platform supporting high-volume trace logging, PyTest integration, and hallucination/moderation judges.

- **[DeepEval (`confident-ai/deepeval`)](https://github.com/confident-ai/deepeval)** [![GitHub_Stars](https://img.shields.io/github/stars/confident-ai/deepeval?style=social&color=white)](https://github.com/confident-ai/deepeval/stargazers)  
  Apache-2.0 Pytest-style LLM evaluation framework offering 14+ research-backed metrics (G-Eval, faithfulness, contextual relevancy, hallucination, toxicity) for CI/CD pipelines.

- **[OpenAI Evals (`openai/evals`)](https://github.com/openai/evals)** [![GitHub_Stars](https://img.shields.io/github/stars/openai/evals?style=social&color=white)](https://github.com/openai/evals/stargazers)  
  MIT-licensed registry and framework of YAML-defined model-graded and exact-match LLM benchmarks.

- **[Ragas (`explodinggradients/ragas`)](https://github.com/explodinggradients/ragas)** [![GitHub_Stars](https://img.shields.io/github/stars/explodinggradients/ragas?style=social&color=white)](https://github.com/explodinggradients/ragas/stargazers)  
  Apache-2.0 evaluation framework purpose-built for Retrieval-Augmented Generation (RAG) and agent workflows with synthetic test-set generation and reference-free metrics.

- **[EleutherAI lm-evaluation-harness (`EleutherAI/lm-evaluation-harness`)](https://github.com/EleutherAI/lm-evaluation-harness)** [![GitHub_Stars](https://img.shields.io/github/stars/EleutherAI/lm-evaluation-harness?style=social&color=white)](https://github.com/EleutherAI/lm-evaluation-harness/stargazers)  
  MIT-licensed industry-standard framework for few-shot evaluation of autoregressive language models across 60+ academic, reasoning, math, and multilingual benchmarks.

- **[Arize Phoenix (`Arize-ai/phoenix`)](https://github.com/Arize-ai/phoenix)** [![GitHub_Stars](https://img.shields.io/github/stars/Arize-ai/phoenix?style=social&color=white)](https://github.com/Arize-ai/phoenix/stargazers)  
  Open-source AI observability and evaluation platform built on OpenTelemetry enabling local/self-hosted trace inspection, RAG relevance scoring, and LLM-as-a-Judge experiments.

- **[NVIDIA Garak (`NVIDIA/garak`)](https://github.com/NVIDIA/garak)** [![GitHub_Stars](https://img.shields.io/github/stars/NVIDIA/garak?style=social&color=white)](https://github.com/NVIDIA/garak/stargazers)  
  Apache-2.0 LLM vulnerability scanner probing foundation models and endpoints for jailbreaks, prompt injection, data leakage, and hallucination failure modes.

- **[OpenCompass (`open-compass/opencompass`)](https://github.com/open-compass/opencompass)** [![GitHub_Stars](https://img.shields.io/github/stars/open-compass/opencompass?style=social&color=white)](https://github.com/open-compass/opencompass/stargazers)  
  Apache-2.0 comprehensive LLM and multimodal evaluation platform supporting 100+ benchmarks, distributed GPU evaluation, and needle-in-a-haystack long-context tests.

- **[Guardrails AI (`guardrails-ai/guardrails`)](https://github.com/guardrails-ai/guardrails)** [![GitHub_Stars](https://img.shields.io/github/stars/guardrails-ai/guardrails?style=social&color=white)](https://github.com/guardrails-ai/guardrails/stargazers)  
  Apache-2.0 Python framework for adding structural, type, and quality validation guardrails to LLM inputs and outputs.

- **[SWE-agent / SWE-bench (`princeton-nlp/SWE-bench`)](https://github.com/princeton-nlp/SWE-bench)** [![GitHub_Stars](https://img.shields.io/github/stars/princeton-nlp/SWE-bench?style=social&color=white)](https://github.com/princeton-nlp/SWE-bench/stargazers)  
  MIT-licensed software engineering benchmark evaluating autonomous coding agents on resolving real-world GitHub issues across popular Python repositories.

- **[Helicone (`Helicone/helicone`)](https://github.com/Helicone/helicone)** [![GitHub_Stars](https://img.shields.io/github/stars/Helicone/helicone?style=social&color=white)](https://github.com/Helicone/helicone/stargazers)  
  Apache-2.0 open-source LLM observability, caching, and evaluation proxy for monitoring latency, costs, and prompt performance.

- **[Giskard (`Giskard-AI/giskard`)](https://github.com/Giskard-AI/giskard)** [![GitHub_Stars](https://img.shields.io/github/stars/Giskard-AI/giskard?style=social&color=white)](https://github.com/Giskard-AI/giskard/stargazers)  
  Apache-2.0 automated testing and vulnerability scanning library for LLMs and RAG agents detecting hallucinations, prompt injections, PII leakage, and bias.

- **[Agenta (`Agenta-AI/agenta`)](https://github.com/Agenta-AI/agenta)** [![GitHub_Stars](https://img.shields.io/github/stars/Agenta-AI/agenta?style=social&color=white)](https://github.com/Agenta-AI/agenta/stargazers)  
  MIT-licensed open-source LLMOps prompt playground, human annotation UI, and automated evaluation workflow platform.

- **[TruLens (`truera/trulens`)](https://github.com/truera/trulens)** [![GitHub_Stars](https://img.shields.io/github/stars/truera/trulens?style=social&color=white)](https://github.com/truera/trulens/stargazers)  
  MIT-licensed evaluation and tracking toolkit measuring the RAG Triad (context relevance, groundedness, answer relevance) and agentic trajectories via programmable feedback functions.

- **[Inspect AI (`UKGovernmentBEIS/inspect_ai`)](https://github.com/UKGovernmentBEIS/inspect_ai)** [![GitHub_Stars](https://img.shields.io/github/stars/UKGovernmentBEIS/inspect_ai?style=social&color=white)](https://github.com/UKGovernmentBEIS/inspect_ai/stargazers)  
  MIT-licensed open-source framework created by the UK AI Safety Institute for evaluating LLM capabilities, agentic tool use, coding sandboxes, and safety risks.

- **[Stanford HELM (`stanford-crfm/helm`)](https://github.com/stanford-crfm/helm)** [![GitHub_Stars](https://img.shields.io/github/stars/stanford-crfm/helm?style=social&color=white)](https://github.com/stanford-crfm/helm/stargazers)  
  Apache-2.0 Holistic Evaluation of Language Models framework assessing foundation models across accuracy, calibration, robustness, fairness, bias, toxicity, and efficiency.

- **[Lighteval (`huggingface/lighteval`)](https://github.com/huggingface/lighteval)** [![GitHub_Stars](https://img.shields.io/github/stars/huggingface/lighteval?style=social&color=white)](https://github.com/huggingface/lighteval/stargazers)  
  Apache-2.0 lightweight all-in-one evaluation suite by Hugging Face powering the Open LLM Leaderboard with vLLM, TGI, Accelerate, and custom task support.

- **[UpTrain (`uptrain-ai/uptrain`)](https://github.com/uptrain-ai/uptrain)** [![GitHub_Stars](https://img.shields.io/github/stars/uptrain-ai/uptrain?style=social&color=white)](https://github.com/uptrain-ai/uptrain/stargazers)  
  Apache-2.0 open-source framework providing 20+ preconfigured checks for evaluating RAG accuracy, context utilization, tone, and code correctness.

- **[EvalPlus (`evalplus/evalplus`)](https://github.com/evalplus/evalplus)** [![GitHub_Stars](https://img.shields.io/github/stars/evalplus/evalplus?style=social&color=white)](https://github.com/evalplus/evalplus/stargazers)  
  Apache-2.0 rigorous code-generation benchmarking framework extending HumanEval and MBPP with 80x more edge-case test inputs to expose brittle LLM code synthesis.

- **[Weights & Biases Weave (`wandb/weave`)](https://github.com/wandb/weave)** [![GitHub_Stars](https://img.shields.io/github/stars/wandb/weave?style=social&color=white)](https://github.com/wandb/weave/stargazers)  
  Apache-2.0 lightweight toolkit for tracking, evaluating, and debugging LLM applications with versioned datasets and scorers.

- **[Autoevals (`braintrustdata/autoevals`)](https://github.com/braintrustdata/autoevals)** [![GitHub_Stars](https://img.shields.io/github/stars/braintrustdata/autoevals?style=social&color=white)](https://github.com/braintrustdata/autoevals/stargazers)  
  Apache-2.0 standalone TypeScript and Python scoring functions (Factuality, ClosedQA, Levenshtein, Embedding similarity).

- **[PyRIT (`Azure/PyRIT`)](https://github.com/Azure/PyRIT)** [![GitHub_Stars](https://img.shields.io/github/stars/Azure/PyRIT?style=social&color=white)](https://github.com/Azure/PyRIT/stargazers)  
  MIT-licensed Python Risk Identification Tool by Microsoft automating multi-turn adversarial red-teaming of generative AI systems.



**Frameworks for building custom systems**: Combine **lm-evaluation-harness / Lighteval** (for base/fine-tuned model benchmarks) with **DeepEval / Ragas / Promptfoo** (for CI/CD RAG & agent regression tests), **NVIDIA Garak** (for red-team security scanning), and **Arize Phoenix / Langfuse** (for production trace evaluation) for a complete, reproducible LLM evaluation stack.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).


## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-LLM-Evaluation-Benchmarking&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-LLM-Evaluation-Benchmarking&type=date&legend=top-left)

## 💖 Support

Thank you for checking out **Awesome-LLM-Evaluation-Benchmarking**! If you find this list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your team and the AI engineering community
- ☕ **Buying me a coffee** via the [GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007)
