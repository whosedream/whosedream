### Zijun Hu (胡自骏)

M.S. Student in Software Engineering at **Beijing Institute of Technology** · Previously AI Applications Intern at **Huawei ICT BG** (Data Communication Product Line).

[Homepage](https://whosedream.github.io) · [Email](mailto:whosedream@foxmail.com)

---

I work on **Agent Infrastructure** and **AI Applications**—building reliable agent harnesses, prompt-cache-aware runtimes, extensible plugin systems, and neural-symbolic multimodal retrieval pipelines (**nsDS**, NSFC Key Project).

#### Selected Open-Source Contributions

- **[`stablyai/orca#61193`](https://github.com/stablyai/orca/pull/61193)** *(from [#54832](https://github.com/stablyai/orca/pull/54832))* — Added declarative `left`/`right` alignment for plugin `statusBarItems`, Manifest v2 schema & engine-floor gating, and display-only update approval handling.
- **[`NousResearch/hermes-agent#166303`](https://github.com/NousResearch/hermes-agent/pull/166303)** *(from [#166259](https://github.com/NousResearch/hermes-agent/pull/166259))* — Preserved static system-prompt cache prefixes on non-routed background review forks so forked agents reuse the parent's warm prompt cache.
- **[`QwenLM/qwen-code#19500`](https://github.com/QwenLM/qwen-code/pull/19500)** — Hardened the browser-use native-host test harness against uncaught stdin `EPIPE` and child-exit stream teardown races.
- **[`amosblomqvist/learnharness#1216`](https://github.com/amosblomqvist/learnharness/pull/1216)** — Fixed Claude Code CLI binary resolution across PATH, WinGet, and Scoop to select the first executable meeting the minimum version floor.

#### Focus

- **Agent Harness & Runtime Engineering** — Task-scoped orchestration, prompt-cache-aware agent forking, progressive skill loading, and regression-gated skill evolution.
- **Sandboxed Execution & Reliability** — Docker / gVisor isolation, lease-based scheduling, idempotent task recovery, and resilient IPC/tool harnesses.
- **AI Applications & Plugin Systems** — Declarative plugin schemas, desktop/remote multi-agent workflows, and cross-platform coding-agent tooling.
- **Neural-Symbolic Multimodal Retrieval** — Combining DuckDB / nsQL symbolic spatio-temporal constraints with VLM evidence verification.
