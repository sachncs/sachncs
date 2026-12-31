# Sachin C S

**AI/ML Architect | LLM inference, agentic AI and evaluation**

I build reliable intelligence: systems where model behavior, latency, access boundaries and failure modes can be measured. My public work spans model training, distributed inference, retrieval, agent orchestration and security.

## Selected engineering and research

| Project | Engineering focus |
| --- | --- |
| [TinyLM](https://github.com/sachncs/tinylm) | Language models trained from scratch: data, architecture, training and evaluation. |
| [Membrane](https://github.com/sachncs/membrane) · [KVFold](https://github.com/sachncs/kvcompress) | Distributed prefill/decode, KV-cache reuse and compression; memory and reconstruction trade-offs. |
| [Promptsheon](https://github.com/sachncs/promptsheon) · [Methodos](https://github.com/sachncs/methodos) | Versioned agent execution, tool integration, procedural graphs and evaluation. |
| [Foveate](https://github.com/sachncs/foveate) · [Knowledge](https://github.com/sachncs/knowledge) · [Trivium](https://github.com/sachncs/trivium) | Grounded retrieval, provenance, hybrid search and retrieval benchmarking. |
| [AgentGuard](https://github.com/sachncs/agent-guard) · [Redax](https://github.com/sachncs/redax) | Policy-based agent authorization, scoped delegation, audit records and local PII redaction. |
| [Groundwork](https://github.com/sachncs/groundwork) · [SCMLE](https://github.com/sachncs/scmle) · [PJepa](https://github.com/sachncs/pjepa) | Permission-aware knowledge access, autonomous ML lifecycle and continual learning research. |

## Results, with their limits

Measurements below are from public, self-run experiments, not customer deployments or independently certified results.

- **Model training:** TinyLM's 3.7M- and 12.9M-parameter models recorded BLiMP scores of 67.4 and 74.8. One final run per size; the 90-point target was missed and released weights are research-only. [Experiment report](https://github.com/sachncs/tinylm/blob/main/docs/paper.md).
- **Inference research:** At approximately 4× KV-cache compression on a GPT-2 layer, KVFold's implementation of JoLT reduced relative value reconstruction error from 0.156 to 0.084; key error increased from 0.126 to 0.159. CPU-only benchmark; not a serving-throughput result. [Raw results](https://github.com/sachncs/kvcompress/blob/master/results/reconstruction.json).
- **Privacy engineering:** Redax's local regex API recorded 634 requests/s and p95 latency of 127.2 ms over 1,000 requests at concurrency 80; all returned HTTP 200. This measures that workload, not redaction recall or production SLA. [Raw benchmark](https://github.com/sachncs/redax/blob/master/docs/benchmarks/regex-api-ramp-80.json).
- **Retrieval:** Foveate recorded 67% vs. 50% answer correctness on 30 FinanceBench questions and 20/20 abstentions on constructed unanswerables; median latency increased from 4.7 to 7.0 s and consistency fell from 70% to 57%. Small self-run comparison. [Benchmark report](https://github.com/sachncs/foveate/blob/master/docs/benchmarks.md).
- **Agent evaluation:** Methodos's local HotpotQA comparison found that graph guidance reduced mean F1 from 0.2420 to 0.1609 across 100 tasks and three seeds. An unevolved graph and four-step solver budget are plausible contributors; no causal fix or paper-scale replication has been demonstrated. [Evaluation report](https://github.com/sachncs/methodos/blob/08e59f1d6981523564b40d1bc11c0ed11948d3b0/docs/evaluation.md).
- **Knowledge engineering:** Offline replay across 20 source versions matched all 102 expected concept changes, with equivalent incremental and fresh builds. A single source history, not a general accuracy guarantee. [Raw replay data](https://github.com/sachncs/knowledge/blob/master/eval/results/replay.json).

## Approach

Research is useful when it informs engineering decisions. I prefer clear interfaces, observable execution, reproducible evaluation and explicit trade-offs. Some repositories are reference implementations or experimental tools; read the linked evidence and limitations before treating them as production-ready.

**Languages:** Python, Rust, TypeScript/JavaScript and Go.

[Technical portfolio](https://sachncs.github.io/) · [LinkedIn](https://www.linkedin.com/in/sachncs/)
