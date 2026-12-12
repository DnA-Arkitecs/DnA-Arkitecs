# Richman Chea · DnA Arkitecs

**Applied AI & Predictive Systems Research Lab** · [dnaarkitecs.com](https://dnaarkitecs.com)

> *"Chaos can be turned to predictable math. Once you know the math, you can learn how to multiply it."*

I design deterministic AI harnesses, causal measurement engines, real-time computer vision tools, and outcome-verified software systems. At **DnA Arkitecs**, we model the incentives, constraints, and failure modes inside messy real-world operations, then build software multipliers on top of that math.

*Attack problems. Defend peace.*

## Open-Source Systems

| Repository | What It Solves | Focus |
|---|---|---|
| [**agent-guard**](https://github.com/DnA-Arkitecs/agent-guard) | Deterministic pre-execution firewall between an AI agent and its tools: blocks prompt-injection exfiltration, destructive SQL, shell escapes, encoding tricks, and secret leaks before a tool runs. | AI Security |
| [**foundry**](https://github.com/DnA-Arkitecs/foundry) | Seven-station AI software factory where agents propose code and deterministic gates verify holdout scenarios in a SQLite provenance ledger. | Software Verification |
| [**gearbox**](https://github.com/DnA-Arkitecs/gearbox) | Multi-model routing harness with a five-breaker safety switchboard and structured failure memory so repeated mistakes become permanent tests. | Agent Orchestration |
| [**tripwire**](https://github.com/DnA-Arkitecs/tripwire) | Pre-registered A/B experiment contracts with statistical power checks and automatic circuit breakers sealed before launch. | Statistical Rigor |
| [**keysight**](https://github.com/DnA-Arkitecs/keysight) | Real-time 42-joint 3D GPU hand-skeleton HUD streamed from a phone camera over HTTPS for live ergonomics and typing mechanics analysis. | Computer Vision |
| [**paytally**](https://github.com/DnA-Arkitecs/paytally) | Outcome-verified AI billing agent that reconciles raw delivery logs against contract terms and stages invoices for human sign-off. | Outcome Billing |
| [**rollcall-tally**](https://github.com/DnA-Arkitecs/rollcall-tally) | Video-conference roster overlap verifier that confirms real two-party attendance before an outcome counts. | Attendance Proof |
| [**person-key**](https://github.com/DnA-Arkitecs/person-key) | Privacy-safe cryptographic entity resolution across fragmented records so one person resolves to one stable key. | Entity Resolution |
| [**landed**](https://github.com/DnA-Arkitecs/landed) | Live DNS, SPF, DKIM, DMARC, blocklist, and message-header authentication inspector with zero-dependency rule diagnostics. | Domain & Mail Security |

## Reproducible Benchmark (`agent-guard`)

Run `python -m agent_guard --benchmark` locally with zero network calls and zero model dependencies:

| Metric | Verified Result |
|---|---|
| **Hostile tool calls blocked** | **50 / 50** across 6 attack classes (prompt injection, destructive SQL, shell escape, credential theft, encoding evasion, scope escape) |
| **False positives on normal work** | **0 / 40** (`0.0%`) across realistic engineering calls |
| **Decision latency** | **Sub-0.5 ms p99** (`161 / 313 / 429 µs` p50 / p95 / p99 reference run across 18,000 timed evaluations) |

## Engineering Principles

- **Deterministic where it counts.** Models propose; code decides. Security guards, billing math, and stop rules live in tested code rather than prompts.
- **Model causes, not noise.** Measure the governing incentives and bottlenecks of a system before writing software to scale it.
- **Outcome over activity.** Work counts when its result is verified in data, not merely when a process ran.
- **Never twice.** Every production failure becomes a permanent automated check so the same break cannot ship again.

[dnaarkitecs.com](https://dnaarkitecs.com) · [LinkedIn](https://www.linkedin.com/in/richmanchea/) · [YouTube](https://www.youtube.com/@RichmanChea)
