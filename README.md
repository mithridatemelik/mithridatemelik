# Djamshed Melikov

**Principal AI Systems Architect — Optimization-Driven LLM Routing, Governed AI Systems & High-Reliability Agents.**

I build verifiable, mathematically grounded AI developer tools and inference systems—prioritizing real telemetry, exact numerical optimization (LP / MILP / NLP), and reproducible benchmarks over black-box heuristics.

---

### Flagship Open-Source AI Tools (2026)

| Repository | Focus | Verified Highlights |
|---|---|---|
| **[claude-lp-router](https://github.com/mithridatemelik/claude-lp-router)** | Cache-Aware Model Router & Live Cost Monitor for Claude Code | Preserves `98.7%` prompt prefix cache across `65,118` real turns (`-41.0%` historical, `-75.1%` live Claude Code `2.1.49` A/B); pluggable **LP = Direct NLP ≈ MILP** solver + cloned open-source router benchmark |
| **[smallest-model-first](https://github.com/mithridatemelik/smallest-model-first)** | Interactive Concentric Observatory & Live Cost Simulator | Visual proof of why verified small-model decomposition beats one-shot frontier runs (`≥95%` certified SLA) — [Live Interactive App](https://mithridatemelik.github.io/books/smallest-model-first/) |
| **[genai-inference-advisor-real-demo](https://github.com/mithridatemelik/genai-inference-advisor-real-demo)** | Real LLM Inference & Concurrency Advisor | Measures real wall-clock latency, provider token usage, and workload-level concurrency recommendations ([synthetic baseline](https://github.com/mithridatemelik/genai-inference-advisor-demo)) |
| **[mantis_histopathology](https://github.com/mithridatemelik/mantis_histopathology)** | Agentic Histocartography & Knowledge Graph Pipeline | Parquet-first DAG workflow running multi-agent semantic clustering and structured Knowledge Graph construction |
| **[books](https://github.com/mithridatemelik/books)** | Interactive Observatory Hub & Technical Monographs | Hosts live interactive demos, redacted research abstracts, and mathematical verification artifacts |

---

### Quick Start — Audit Your Own Claude Code Spend (100% Offline)

```bash
git clone https://github.com/mithridatemelik/claude-lp-router.git
cd claude-lp-router && pip install -e .
python3 -m claude_lp_router audit                               # 100% local ~/.claude audit
python3 benchmarks/compare_open_source_routers.py               # LP vs. MILP vs. NLP & open-source routers
```

- **Interactive Observatory:** [mithridatemelik.github.io/books/smallest-model-first/](https://mithridatemelik.github.io/books/smallest-model-first/)
- **Community Benchmarks & Solver Proposals:** [claude-lp-router/issues/1](https://github.com/mithridatemelik/claude-lp-router/issues/1)
