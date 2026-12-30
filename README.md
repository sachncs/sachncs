# Sachin C S

**AI/ML Architect | LLM engineering, agentic systems and ML infrastructure**

I design and build AI systems across the model lifecycle, from training and inference to retrieval, agent execution, evaluation and deployment. My experience includes multi-tenant AI platforms, distributed data and inference services, and the infrastructure that keeps them running.

## Selected work

| Domain | Project | What it demonstrates |
| --- | --- | --- |
| Model engineering | [TinyLM](https://github.com/sachncs/tinylm) | Small language models trained from scratch; data preparation, tokenization, model architecture, checkpoints and reproducible evaluation. |
| Inference optimization | [KVFold](https://github.com/sachncs/kvcompress) | KV-cache compression, rate–distortion trade-offs and comparative benchmarks for decoder-only models. Independent implementation of the published JoLT method. |
| Retrieval and context | [Foveate](https://github.com/sachncs/foveate) · [Knowledge](https://github.com/sachncs/knowledge) · [Trivium](https://github.com/sachncs/trivium) | Grounded document intelligence, source provenance, hybrid search and retrieval benchmarking. |
| Agentic systems | [Promptsheon](https://github.com/sachncs/promptsheon) · [Alfred](https://github.com/sachncs/alfred) | Agent workflow execution, state, tool integration, evaluation, control and release engineering. |
| Security and governance | [AgentGuard](https://github.com/sachncs/agent-guard) · [Groundwork](https://github.com/sachncs/groundwork) | Policy-based authorization, scoped delegation, auditability and permission-aware knowledge access through MCP. |
| ML lifecycle and continual learning | [SCMLE](https://github.com/sachncs/scmle) · [PJepa](https://github.com/sachncs/pjepa) · [TSN-Affinity](https://github.com/sachncs/tsn-affinity) | Reproducible evaluation, model lifecycle controls and research into continual learning. |

## Measured results

These are independent research and engineering experiments, not production customer metrics.

- **Model training:** TinyLM's 3.7M- and 12.9M-parameter models scored 67.4 and 74.8 on the official BLiMP pipeline. Both were trained locally from scratch; each final size has one run, the original 90-point target was not reached, and released weights are research-only. [Experiment report](https://github.com/sachncs/tinylm/blob/main/docs/paper.md).
- **Inference research:** KVFold compares cache compression with integer quantisation at matched memory budgets. At approximately 4x compression on one GPT-2 layer, JoLT reduced value reconstruction error from 0.156 to 0.084, while key error increased from 0.126 to 0.159. No serving-throughput claim follows from that CPU experiment. [Raw reconstruction results](https://github.com/sachncs/kvcompress/blob/master/results/reconstruction.json).
- **Knowledge engineering:** An offline replay across 20 versions of a real source guide matched all 102 expected concept changes, with zero false positives or negatives; every incremental build matched a fresh build. [Raw replay data](https://github.com/sachncs/knowledge/blob/master/eval/results/replay.json).
- **Retrieval:** Foveate reported 67% correct answers versus 50% for plain RAG on 30 FinanceBench questions, and abstained on all 20 unanswerable questions. It was slower and less consistent than plain RAG. This is a small self-run study, not a production SLA. [Benchmark report](https://github.com/sachncs/foveate/blob/master/docs/benchmarks.md).

## How I work

I start with the constraints: data quality, model behavior, latency, compute, access boundaries and failure modes. I prefer architectures with explicit interfaces, tests that expose regressions, and measurements that make trade-offs visible.

The repositories above contain implementations, design decisions, experiments and their limitations. Some are research projects or early-stage tools; their documentation describes what has and has not been validated.

**Languages:** Python, Rust, TypeScript/JavaScript and Go.

[Technical portfolio](https://sachncs.github.io/) · [LinkedIn](https://www.linkedin.com/in/sachncs/)
