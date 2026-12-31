# Sai Kiran Akuthota

### Healthcare AI that proves its answers

AI/ML engineer in Atlanta. I build RAG and LLM systems, then measure whether they can be trusted: faithfulness, hallucination rate, answer relevance and drift.

## Selected results
- **35% lower inference latency, 45% lower serving cost** with quantized LLMs on vLLM and Triton on Kubernetes, compared with standard cloud API calls
- **20% better retrieval precision** with hybrid BM25 + dense retrieval and cross-encoder reranking
- **28% better task accuracy** over zero-shot with LoRA/QLoRA fine-tuning for clinical document understanding
- **18% better response rates** by replacing static A/B tests with Thompson Sampling and UCB bandits

## Toolbox
**GenAI:** RAG, LangChain, LangGraph, LlamaIndex, CrewAI, MCP, NeMo Guardrails  
**Evaluation:** RAGAS, LangSmith, automated benchmarks  
**Training and serving:** PyTorch (FSDP, DeepSpeed), PEFT/LoRA/QLoRA, vLLM, Triton, Kubernetes, Docker  
**Data and MLOps:** Python, SQL, Spark, Airflow, Kafka, MLflow, Terraform, GitHub Actions

## Featured projects
[**ragproof-health**](https://github.com/saikiranakuthota/ragproof-health): did the system retrieve the right evidence, and is every sentence of the answer backed by it? Benchmarked on public data:
- Hybrid retrieval: 0.729 nDCG@10 on SciFact, against 0.684 for BM25. Reranking made it worse there, and the repo says so.
- Sentence-level evidence check: F1 0.708, AUROC 0.840 on human-labelled SciFact claims
- Answer relevance: AUROC 0.952 on a PubMedQA sanity check

[**bandit-or-abtest**](https://github.com/saikiranakuthota/bandit-or-abtest): when does a multi-armed bandit beat an A/B test? A reproducible study on simulated data:
- Thompson Sampling lifted responses 30% over a split that never stops, but only about 4% over "test, then ship"
- When the winner changed halfway, Thompson Sampling with forgetting recovered and the plain version mostly did not

## Side projects
- [Data Engineer Stacker](https://saikiranakuthota.github.io/data-engineer-stacker/): a browser game for learning data engineering
- [Pipeline Pulse](https://saikiranakuthota.github.io/pipeline-pulse/): a simulated AWS pipeline monitoring dashboard

[LinkedIn](https://www.linkedin.com/in/sai-kiran-akuthota/)
