# Djamshed Melikov

**Principal AI & Systems Architect — Numerical Optimization (LP / MILP / NLP), Real-Time Autonomous Systems, Physical AI & Quantitative Engineering** · Denver / Boulder, CO

I design verifiable, mathematically grounded engineering systems—uniting exact numerical optimization, deterministic low-latency control, and reproducible empirical benchmarks over black-box heuristics.

---

### Core Engineering Focus

- **Exact Numerical Optimization & AI Inference Systems:** Linear, Mixed-Integer, and Non-Linear Programming (`< 2 ms` deterministic solvers), reliability-constrained model routing, prompt-cache preservation, and real-time latency/concurrency engineering.
- **Physical AI, Robotics & Autonomous Control:** Deterministic real-time control architectures, multibody dynamics, physics-grounded simulation pipelines, and resource-constrained edge execution.
- **Quantitative & Stochastic Risk Engineering:** Non-ergodic risk analysis, heavy-tailed statistical modeling, out-of-sample validation, and high-throughput telemetry auditing.

---

### Flagship Open-Source Projects (2026)

| Repository | Domain | Verified Engineering Proof |
|---|---|---|
| **[claude-lp-router](https://github.com/mithridatemelik/claude-lp-router)** | Deterministic Optimization & LLM Systems | Preserves `98.7%` prompt prefix cache across `65,118` real turns (`-41.0%` historical, `-75.1%` live Claude Code `2.1.49` A/B); pluggable **LP = Direct NLP ≈ MILP** solver (`< 2 ms`) + cloned open-source router benchmark |
| **[smallest-model-first](https://github.com/mithridatemelik/smallest-model-first)** | Reliability-Constrained AI Architecture | Interactive concentric observatory proving why verified step decomposition beats one-shot frontier runs (`≥95%` certified SLA) — [Live App](https://mithridatemelik.github.io/books/smallest-model-first/) |
| **[genai-inference-advisor-real-demo](https://github.com/mithridatemelik/genai-inference-advisor-real-demo)** | Inference Latency & Concurrency Systems | Measures real wall-clock latency, provider token throughput, safety gates, and workload concurrency trade-offs ([synthetic baseline](https://github.com/mithridatemelik/genai-inference-advisor-demo)) |
| **[books](https://github.com/mithridatemelik/books)** | Quantitative Risk & Technical Monographs | Hosts live interactive observatories, redacted research abstracts, ergodicity excerpts, and out-of-sample verification artifacts |

---

### Reproduce the Optimizer & Router Benchmark Locally (100% Offline)

```bash
git clone https://github.com/mithridatemelik/claude-lp-router.git
cd claude-lp-router && pip install -e .
python3 -m claude_lp_router audit                       # offline telemetry audit (0 data leaves machine)
python3 benchmarks/compare_open_source_routers.py       # LP vs. MILP vs. direct NLP + open-source routers
```

- **Live Observatory:** [mithridatemelik.github.io/books/smallest-model-first/](https://mithridatemelik.github.io/books/smallest-model-first/)
- **Open Solver & Benchmark Discussion:** [claude-lp-router/issues/1](https://github.com/mithridatemelik/claude-lp-router/issues/1)
