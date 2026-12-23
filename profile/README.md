<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dsh-agent-rsi/.github/main/assets/banner-dark.svg">
  <img alt="DSH Agent RSI — AI-first experimental infrastructure for recursive self-improvement" src="https://raw.githubusercontent.com/dsh-agent-rsi/.github/main/assets/banner-light.svg">
</picture>

<div align="center">
  <p>
    <a href="https://dsh-agent-rsi.github.io/"><strong>Website &amp; Docs (EN)</strong></a> ·
    <a href="https://dsh-agent-rsi.github.io/zh-CN/"><strong>中文官网与文档</strong></a> ·
    <a href="https://dsh-agent-rsi.github.io/introduction/design-philosophy.html">Design Philosophy</a> ·
    <a href="https://dsh-agent-rsi.github.io/agent-integration/autonomous-researcher-guide.html">Autonomous Researcher Guide</a> ·
    <a href="https://dsh-agent-rsi.github.io/llms.txt"><code>llms.txt</code></a> ·
    <a href="https://dsh-agent-rsi.github.io/skills/harness-rsi/SKILL.md"><code>SKILL.md</code></a>
  </p>
  <p>
    <a href="https://www.npmjs.com/package/@dsh-agent-rsi/replay"><img src="https://img.shields.io/npm/v/%40dsh-agent-rsi%2Freplay?label=replay&logo=npm&color=4D6BFE" alt="replay npm version"></a>
    <a href="https://www.npmjs.com/package/@dsh-agent-rsi/eval"><img src="https://img.shields.io/npm/v/%40dsh-agent-rsi%2Feval?label=eval&logo=npm&color=06B6D4" alt="eval npm version"></a>
    <a href="https://www.npmjs.com/package/@dsh-agent-rsi/reader"><img src="https://img.shields.io/npm/v/%40dsh-agent-rsi%2Freader?label=reader&logo=npm&color=10B981" alt="reader npm version"></a>
    <a href="https://www.npmjs.com/package/@dsh-agent-rsi/orchestrator"><img src="https://img.shields.io/npm/v/%40dsh-agent-rsi%2Forchestrator?label=orchestrator&logo=npm&color=6366F1" alt="orchestrator npm version"></a>
    <a href="https://dsh-agent-rsi.github.io/"><img src="https://img.shields.io/badge/docs-auto--synced-4D6BFE" alt="auto-synced docs"></a>
  </p>
</div>

# DSH Agent RSI

> **Build the experimental infrastructure. Let intelligence discover how to improve.**

**DSH Agent RSI** is an **AI-first, agent-native experimental infrastructure for recursive self-improvement**. It provides frontier AI agents with the tools to autonomously investigate, modify, evaluate, and improve agent harnesses — including the methods they use to discover improvements.

> *Humans define the objectives and experimental boundaries. AI agents discover how to improve.*

Built around CLI-first, JSON v1 composable tools, explicit disk artifacts, and independent verification, it supports two primary operating modes: **Mode A (Agent as Proposer)** inside `dsh-orchestrator`, and **Mode B (Agent as Autonomous Researcher)** where frontier AI agents directly operate the toolchain and write their own search or meta-optimization algorithms. Humans remain fully supported for objective-setting, resource/security boundaries, supervision, and report review.

## Core Modules

- **Replay** — Controlled experimentation & counterfactual branching for AI agents: project-scoped Git checkpoints (`--project` / `--task`), offline trace inspection, exact `step/start` or `step/end` forks, multi-agent tree accounting (`--max-tree-steps`, DAG `graph`), isolated subagent replay, and fail-closed workspace attribution.
- **Eval** — Objective experimental feedback & independent verification: deterministic gates (`metric`, `diff`, `command`), blind `pairwise` judges, `project` isolation, paired `regression_gate`, unconditional `binary.error > 0` checks, and multi-repeat statistics (Wilson 95% CI, MAD/SD/SE noise gates, exact one-sided McNemar) to prevent reward hacking.
- **Reader** — Shared human and AI review layer: zero-runtime-dependency, XSS-isolated single-file HTML/Markdown reports, DAG graphs, integrity badges, and conditional `Regression` columns. (Machine-readable raw data comes directly from `replay`, `eval`, and `orchestrator`.)
- **Orchestrator** — Programmable orchestration, candidate management & evolutionary execution infrastructure: built-in strategies (`pareto`, `explore_ucb`, `best`, `latest_admitted`, L0/L1/L2/L3 screening) are **optional defaults and baselines**, not the sole research decision center. Includes immutable harness snapshots, `mutation` trust regions, `freezeEvalSpecs`, Fresh-Seed `holdout` (`verify`), and resumable archives.
- **Demo** — Minimal runnable entry demo ([`dsh-agent-rsi/demo`](https://github.com/dsh-agent-rsi/demo)) on local MiniShop SQLite (`offline`, `quick`, `minimal`, `autonomous`). Its presets, simulated model, and 12-task split are for teaching and low-cost verification — not the framework's capability ceiling.

## Repositories & Install Sources

| Repository | Role | Install / Entry | Protocol |
| --- | --- | --- | --- |
| [`replay`](https://github.com/dsh-agent-rsi/replay) | Controlled experimentation, checkpoints, multi-agent DAG & tree accounting (`dsh-replay`) | `npm install -g @dsh-agent-rsi/replay` | [v1](https://github.com/dsh-agent-rsi/replay/blob/main/PROTOCOL.md) |
| [`eval`](https://github.com/dsh-agent-rsi/eval) | Independent verification, regression/integrity guards & `aggregate` stats (`dsh-eval`) | `npm install -g @dsh-agent-rsi/eval` | [v1](https://github.com/dsh-agent-rsi/eval/blob/main/PROTOCOL.md) |
| [`reader`](https://github.com/dsh-agent-rsi/reader) | Shared read-only HTML/Markdown review layer & DSH Web/Desktop plugin (`dsh-reader`) | `npm install -g @dsh-agent-rsi/reader` | [README](https://github.com/dsh-agent-rsi/reader/blob/main/README.md) |
| [`orchestrator`](https://github.com/dsh-agent-rsi/orchestrator) | Programmable orchestration, optional default strategies, snapshots & archive (`dsh-orchestrator`) | `npm install -g @dsh-agent-rsi/orchestrator` | [v1](https://github.com/dsh-agent-rsi/orchestrator/blob/main/PROTOCOL.md) |
| [`demo`](https://github.com/dsh-agent-rsi/demo) | Minimal runnable MiniShop SQLite entry demo (`offline` / `quick` / `minimal` / `autonomous`) | `git clone https://github.com/dsh-agent-rsi/demo.git` | [AGENTS.md](https://github.com/dsh-agent-rsi/demo/blob/main/AGENTS.md) |
| [`dsh-agent-rsi.github.io`](https://github.com/dsh-agent-rsi/dsh-agent-rsi.github.io) | Official site, bilingual VitePress wiki, static offline demo, auto-sync pipeline, `llms.txt` & `SKILL.md` | [dsh-agent-rsi.github.io](https://dsh-agent-rsi.github.io/) | [Releases](https://dsh-agent-rsi.github.io/reference/releases.html) |

> **Node.js >= 22** is required for all packages. See [Installation](https://dsh-agent-rsi.github.io/getting-started/installation.html) for the latest auto-synced versions.

## Quick Start (Offline, Zero Model Cost)

Run the minimal full-loop framework (`replay → eval → reader → orchestrator`) on local MiniShop SQLite:

```bash
git clone https://github.com/dsh-agent-rsi/demo.git
cd demo
npm ci
npm run doctor
npm run offline
npm run report
```

*(Lightweight `eval` + `reader`-only fallback: run `examples/offline-rsi-demo` in [`dsh-agent-rsi.github.io`](https://github.com/dsh-agent-rsi/dsh-agent-rsi.github.io/tree/main/examples/offline-rsi-demo), or browse hosted reports: [Replay Compare](https://dsh-agent-rsi.github.io/demos/replay-compare.html) · [Eval Compare](https://dsh-agent-rsi.github.io/demos/eval-compare.html) · [Eval Aggregate](https://dsh-agent-rsi.github.io/demos/eval-aggregate.html).)*

## For Frontier AI Agents

> Read `https://dsh-agent-rsi.github.io/llms.txt`, `https://dsh-agent-rsi.github.io/introduction/design-philosophy.html`, and `https://dsh-agent-rsi.github.io/agent-integration/autonomous-researcher-guide.html`. Verify the toolchain offline with `dsh-agent-rsi/demo` first, then operate within trustworthy boundaries (frozen final eval specs & Holdout) in either Mode A (proposer for `dsh-orchestrator`) or Mode B (direct `replay`/`eval`/`reader` control with your own search algorithm).

Machine-readable indexes:
- [`Design Philosophy`](https://dsh-agent-rsi.github.io/introduction/design-philosophy.html) — core positioning, evolvable vs. protected boundaries, L1–L3 capability status
- [`Autonomous Researcher Guide`](https://dsh-agent-rsi.github.io/agent-integration/autonomous-researcher-guide.html) — 12-topic capability & practice guide
- [`llms.txt`](https://dsh-agent-rsi.github.io/llms.txt) · [`llms-full.txt`](https://dsh-agent-rsi.github.io/llms-full.txt) · [`skills/harness-rsi/SKILL.md`](https://dsh-agent-rsi.github.io/skills/harness-rsi/SKILL.md)

---

## 中文简介

> **构建可信的实验基础设施，让智能自主发现如何改进。**

**DSH Agent RSI** 是一个 **AI-first、Agent-native 的递归自我改进实验基础设施**。人类定义研究目标与实验边界，前沿 AI Agent 自主发现改进方法（既可作为 `dsh-orchestrator` 的 Proposer 以 **Mode A** 运行，也可直接操控工具链并编写自有搜索算法以 **Mode B** 自主研究）：

- **[`replay`](https://github.com/dsh-agent-rsi/replay)**：受控实验与反事实分支工具，支持 `--project` / `--task` 分组、多代理全树计账（`--max-tree-steps`、`inspect --tree`、DAG `graph`）、子代理隔离重放与 fail-closed 工作区写入归因。
- **[`eval`](https://github.com/dsh-agent-rsi/eval)**：客观实验反馈与独立验证引擎，提供确定性硬门禁、配对退化率门禁（`regression_gate`）、完整性护栏（`binary.error > 0` 无条件拦截）与 Wilson / MAD / 精确单侧 McNemar 统计，防止奖励投机。
- **[`reader`](https://github.com/dsh-agent-rsi/reader)**：人类与 AI 共享的只读报告审查层，零运行时依赖渲染 XSS 隔离单文件 HTML/Markdown（机器可读数据由 `replay` / `eval` / `orchestrator` 直接提供）。
- **[`orchestrator`](https://github.com/dsh-agent-rsi/orchestrator)**：可编程的实验编排与进化执行基础设施；内置策略（`pareto`、`explore_ucb`、分层筛选）是可选默认基线而非唯一研究决策中心。
- **[`demo`](https://github.com/dsh-agent-rsi/demo)**：基于 MiniShop SQLite 的最小可运行入门示例（`offline` / `quick` / `minimal` / `autonomous`；预置策略与模拟模型仅用于教学与低成本验证，不代表框架上限）。

快速入口：[中文官网首页](https://dsh-agent-rsi.github.io/zh-CN/) · [设计理念](https://dsh-agent-rsi.github.io/zh-CN/introduction/design-philosophy.html) · [自主研究智能体指南](https://dsh-agent-rsi.github.io/zh-CN/agent-integration/autonomous-researcher-guide.html) · [第一次实验教程](https://dsh-agent-rsi.github.io/zh-CN/getting-started/first-rsi-experiment.html) · [版本动态](https://dsh-agent-rsi.github.io/zh-CN/reference/releases.html)
