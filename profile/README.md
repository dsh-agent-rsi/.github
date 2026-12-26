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

- **Replay** — Controlled experimentation & counterfactual branching for AI agents: project-scoped Git checkpoints (`--project` / `--task`), offline graded diagnostic inspection (`--detail summary|diagnostic|detailed` with redaction, blobs & slicing), exact `step/start` or `step/end` forks, multi-agent tree accounting (`--max-tree-steps`, DAG `graph`), isolated subagent replay, and fail-closed workspace attribution.
- **Eval** — Objective experimental feedback & independent verification: deterministic gates (`metric`, `diff`, `command` with `clean_env`/`bwrap` sandboxing), blind `pairwise` judges, `project` isolation, paired `regression_gate`, multi-batch coalescing (`merge_task_batches`), 4-bucket honest cost accounting (`cost.mjs` / `judgeResources`), unconditional `binary.error > 0` checks, single-arm vs. pairwise status separation, and multi-unit statistics (`run` / `task_rule` / `task_mean`, Wilson 95% CI, MAD/SD/SE noise gates, exact one-sided McNemar).
- **Reader** — Shared human and AI review layer: zero-runtime-dependency, XSS-isolated single-file HTML/Markdown reports, DAG graphs, integrity badges, and conditional `Regression` columns. (Machine-readable raw data comes directly from `replay`, `eval`, and `orchestrator`.)
- **Orchestrator** — Programmable orchestration, candidate management & evolutionary execution infrastructure: built-in strategies (`pareto`, `explore_ucb`, `best`, `latest_admitted`, L0/L1/L2/L3 screening) are **optional defaults and baselines**, alongside the dual-view append-only v2 ledger (`vault/` vs `public/`), atomic Mode B API (`init`, `register`, `eval-step`, `query`, `diff-candidates` with separated `contemporaneousPaired` vs `historicalPooled` scopes, `serve`, `agent-exec`, `export`), shared Mode A/B validation quota (`quotaScope`), explicit `evalVerdict` vs `admissionDecision` separation, persistent/inherit Git research workspaces, 4-role Linux `bwrap` sandboxing (`--require-isolation`), peak-aware budget caps, observed runtime model consistency checks, and host-only Fresh-Seed `holdout` (`verify --holdout` with append-only `attempts/`, `verificationBudget`, and `verificationEligibility`).
- **Demo** — Minimal runnable entry demo ([`dsh-agent-rsi/demo`](https://github.com/dsh-agent-rsi/demo)) supporting **MiniShop SQLite** (4 zero-cost offline gate scenarios: `improved` / `overfit` / `maintained` / `regression`, plus Checkpoint Replay `quick` / `minimal` / `autonomous`) and optional **Terminal-Bench `v4.1.0`** (`fresh_episode` via Harbor Docker: `tbench:smoke` 2/1/1, `tbench:quick` 6/3/3, `tbench:autonomous`, plus sanitized real-cloud `p0-smoke-30s` reference archive). Its presets (**Preset Selection** / **Dynamic Prompt Synthesis** operation surfaces), simulated model, and starter splits are for teaching and verification — not the framework's capability ceiling.

## Repositories & Install Sources

| Repository | Role | Install / Entry | Protocol |
| --- | --- | --- | --- |
| [`replay`](https://github.com/dsh-agent-rsi/replay) | Controlled experimentation, checkpoints, graded diagnostics, multi-agent DAG & tree accounting (`dsh-replay`) | `npm install -g @dsh-agent-rsi/replay` | [v1](https://github.com/dsh-agent-rsi/replay/blob/main/PROTOCOL.md) |
| [`eval`](https://github.com/dsh-agent-rsi/eval) | Independent verification, regression/integrity guards, multi-unit reliability (`run`/`task_rule`/`task_mean`), cost ledger, `bwrap` sandboxing & `aggregate` stats (`dsh-eval`) | `npm install -g @dsh-agent-rsi/eval` | [v1](https://github.com/dsh-agent-rsi/eval/blob/main/PROTOCOL.md) |
| [`reader`](https://github.com/dsh-agent-rsi/reader) | Shared read-only HTML/Markdown review layer & DSH Web/Desktop plugin (`dsh-reader`) | `npm install -g @dsh-agent-rsi/reader` | [README](https://github.com/dsh-agent-rsi/reader/blob/main/README.md) |
| [`orchestrator`](https://github.com/dsh-agent-rsi/orchestrator) | Programmable orchestration, dual-view v2 ledger, shared quota, `diff-candidates` scopes, `verificationEligibility`, atomic Mode B API, snapshots & 4-role sandbox (`dsh-orchestrator`) | `npm install -g @dsh-agent-rsi/orchestrator` | [v1](https://github.com/dsh-agent-rsi/orchestrator/blob/main/PROTOCOL.md) |
| [`demo`](https://github.com/dsh-agent-rsi/demo) | Dual-dataset entry demo: MiniShop SQLite (4 offline gate scenarios + Preset Selection / Dynamic Prompt Synthesis) & Terminal-Bench `v4.1.0` (`fresh_episode` Harbor Docker: `tbench:smoke`, `tbench:quick`, `tbench:autonomous`) | `git clone https://github.com/dsh-agent-rsi/demo.git` | [AGENTS.md](https://github.com/dsh-agent-rsi/demo/blob/main/AGENTS.md) |
| [`dsh-agent-rsi.github.io`](https://github.com/dsh-agent-rsi/dsh-agent-rsi.github.io) | Official site, bilingual VitePress wiki, static offline demo, hosted real-cloud `p0-smoke-30s` reports, auto-sync pipeline, `llms.txt` & `SKILL.md` | [dsh-agent-rsi.github.io](https://dsh-agent-rsi.github.io/) | [Releases](https://dsh-agent-rsi.github.io/reference/releases.html) |

> **Node.js >= 22** is required for all packages. See [Installation](https://dsh-agent-rsi.github.io/getting-started/installation.html) for the latest auto-synced versions.

## Quick Start (Offline, Zero Model Cost)

Run the minimal full-loop framework (`replay → eval → reader → orchestrator`) on local MiniShop SQLite (all 4 gate scenarios):

```bash
git clone https://github.com/dsh-agent-rsi/demo.git
cd demo
npm ci
npm run doctor
npm run offline                          # improved (or --scenario overfit|maintained|regression)
npm run report
```

*(Synthetic `eval` + `reader` reports: [Replay Compare](https://dsh-agent-rsi.github.io/demos/replay-compare.html) · [Eval Compare](https://dsh-agent-rsi.github.io/demos/eval-compare.html) · [Eval Aggregate](https://dsh-agent-rsi.github.io/demos/eval-aggregate.html). Real-cloud Terminal-Bench `v4.1.0` `p0-smoke-30s` reference (`fresh_episode`, `maintained`, \$0.2361 peak): [Summary HTML](https://dsh-agent-rsi.github.io/demos/tbench-smoke-p0-30s/reports/demo-summary.html) · [Aggregate HTML](https://dsh-agent-rsi.github.io/demos/tbench-smoke-p0-30s/archive/candidates/candidate-a-repro-first/reports/aggregate.html) · [Sanitized Archive](https://github.com/dsh-agent-rsi/demo/tree/main/examples/tbench-smoke-p0-30s).)*

## For Frontier AI Agents

> Read `https://dsh-agent-rsi.github.io/llms.txt`, `https://dsh-agent-rsi.github.io/introduction/design-philosophy.html`, and `https://dsh-agent-rsi.github.io/agent-integration/autonomous-researcher-guide.html`. Verify the toolchain offline with `dsh-agent-rsi/demo` first, then operate within trustworthy boundaries (frozen final eval specs & Holdout) in either Mode A (proposer for `dsh-orchestrator`) or Mode B (direct `replay`/`eval`/`reader`/`orchestrator` atomic lab control with your own search algorithm).

Machine-readable indexes:
- [`Design Philosophy`](https://dsh-agent-rsi.github.io/introduction/design-philosophy.html) — core positioning, evolvable vs. protected boundaries, L1–L3 capability status
- [`Autonomous Researcher Guide`](https://dsh-agent-rsi.github.io/agent-integration/autonomous-researcher-guide.html) — 12-topic capability & practice guide
- [`Orthogonal Research Directions`](https://dsh-agent-rsi.github.io/research/orthogonal-research-directions.html) — optional patterns intentionally kept outside core packages and `demo`
- [`llms.txt`](https://dsh-agent-rsi.github.io/llms.txt) · [`llms-full.txt`](https://dsh-agent-rsi.github.io/llms-full.txt) · [`skills/harness-rsi/SKILL.md`](https://dsh-agent-rsi.github.io/skills/harness-rsi/SKILL.md)

---

## 中文简介

> **构建可信的实验基础设施，让智能自主发现如何改进。**

**DSH Agent RSI** 是一个 **AI-first、Agent-native 的递归自我改进实验基础设施**。人类定义研究目标与实验边界，前沿 AI Agent 自主发现改进方法（既可作为 `dsh-orchestrator` 的 Proposer 以 **Mode A** 运行，也可直接操控原子实验账本并编写自有搜索算法以 **Mode B** 自主研究）：

- **[`replay`](https://github.com/dsh-agent-rsi/replay)**：受控实验与反事实分支工具，支持 `--project` / `--task` 分组、分级脱敏诊断投影（`--detail summary|diagnostic|detailed` 与 blob/切片）、均衡执行顺序（`--order-policy fixed|balanced_block`、`--order-seed`、`scheduling` 与 `baselineMissing`）、多代理全树计账（`--max-tree-steps`、`inspect --tree`、DAG `graph`）、子代理隔离重放与 fail-closed 工作区写入归因。
- **[`eval`](https://github.com/dsh-agent-rsi/eval)**：客观实验反馈与独立验证引擎，提供确定性硬门禁、`command` `clean_env`/`bwrap` 隔离、多批次归并（`merge_task_batches`）、四桶成本账本（`cost.mjs`）、配对退化率门禁（`regression_gate`）、任务级配对资源差分门控（`noise_gates` `mode: "paired_task_delta"`、`weighting`）、完整性护栏（`binary.error > 0` 无条件拦截）、单臂与配对状态分离及多单位统计（`run` / `task_rule` / `task_mean`、Wilson 95% CI、MAD / 精确单侧 McNemar）。
- **[`reader`](https://github.com/dsh-agent-rsi/reader)**：人类与 AI 共享的只读报告审查层，零运行时依赖渲染 XSS 隔离单文件 HTML/Markdown（含统计单位 `[unit: ...]` 与噪声门 `[mode: ..., weighting: ...]` 标签；机器可读数据由 `replay` / `eval` / `orchestrator` 直接提供）。
- **[`orchestrator`](https://github.com/dsh-agent-rsi/orchestrator)**：可编程实验编排与进化执行基础设施；除内置可选默认基线策略外，提供双视图追加式 v2 账本（`vault/` vs `public/`）、Mode B 原子接口（`init`/`register`/`eval-step`/`query`/`diff-candidates`（分离 `contemporaneousPaired` 与 `historicalPooled`）/`serve`/`agent-exec`/`export`）、崩溃恢复与宿主机专用 `reconcile`（`commitSeq`/`sourceCommitSeq`、`vault/receipts/`、幂等收据重放与投影重建）、四角色能力矩阵与 `evidenceBinding`（`sandbox.requiredCapabilities` 触发 `CAPABILITY_REQUIRED` 前置拒绝）、Mode A/B 共享验证配额（`quotaScope`）、`evalVerdict` 与 `admissionDecision` 显式分离、持久化 Git 工作区、四角色 `bwrap` 隔离（`--require-isolation`）、峰值预留预算、实际模型一致性守卫，以及宿主机 `holdout` 追加式 `attempts/`、`verificationBudget` 与 `verificationEligibility`。
- **[`demo`](https://github.com/dsh-agent-rsi/demo)**：双数据集入门示例——**MiniShop SQLite**（4 场景离线门禁校验 `improved`/`overfit`/`maintained`/`regression` + Checkpoint Replay 预设选择 / 动态 Prompt 合成）与可选 **Terminal-Bench `v4.1.0`**（Harbor Docker `fresh_episode`：`tbench:smoke` 2/1/1、`tbench:quick` 6/3/3、`tbench:autonomous`、`balanced_block` 调度及真实云端 `p0-smoke-30s` 脱敏参考归档；预置操作面与模拟模型仅用于教学与验证，不代表框架上限）。

快速入口：[中文官网首页](https://dsh-agent-rsi.github.io/zh-CN/) · [设计理念](https://dsh-agent-rsi.github.io/zh-CN/introduction/design-philosophy.html) · [自主研究智能体指南](https://dsh-agent-rsi.github.io/zh-CN/agent-integration/autonomous-researcher-guide.html) · [正交研究方向](https://dsh-agent-rsi.github.io/zh-CN/research/orthogonal-research-directions.html) · [第一次实验教程](https://dsh-agent-rsi.github.io/zh-CN/getting-started/first-rsi-experiment.html) · [版本动态](https://dsh-agent-rsi.github.io/zh-CN/reference/releases.html)
