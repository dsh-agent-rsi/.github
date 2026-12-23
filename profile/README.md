<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dsh-agent-rsi/.github/main/assets/banner-dark.svg">
  <img alt="DSH Agent RSI — Replay, Eval, Reader, and Orchestrator for measurable Harness optimization" src="https://raw.githubusercontent.com/dsh-agent-rsi/.github/main/assets/banner-light.svg">
</picture>

<div align="center">
  <p>
    <a href="https://dsh-agent-rsi.github.io/"><strong>Website &amp; Docs (EN)</strong></a> ·
    <a href="https://dsh-agent-rsi.github.io/zh-CN/"><strong>中文官网与文档</strong></a> ·
    <a href="https://dsh-agent-rsi.github.io/getting-started/first-rsi-experiment.html">5-Min Offline Demo</a> ·
    <a href="https://dsh-agent-rsi.github.io/reference/releases.html">Releases</a> ·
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

A composable, JSON-v1 toolkit for **measurable Harness Recursive Self-Improvement (RSI)** on [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) — supporting both single-agent and multi-agent execution trees.

Changing prompts, skills, tool policies, or Cordis patches often feels like guesswork: one run improves, another regresses, and raw transcripts hide whether a win is real signal or model variance. **DSH Agent RSI** separates the experiment loop into four focused, independently usable tools — built for both humans and external AI coding agents (Codex, Claude Code, DeepSeek Harness, or custom loops).

## The Experiment Loop

```text
Discover ──► Record ──► Inspect ──► Propose Change ──► Replay & Compare (A/A or A/B)
    ▲                                                                │
    └─── Orchestrator (Archive / Pareto / Gates) ◄── Review ◄── Aggregate ◄── Eval
```

- **Replay** captures non-ignored Git worktree checkpoints, organizes batch recordings by `--project` / `--task` (`list` index), forks controlled branches from the exact same `step/start` or `step/end` boundary, accounts for full multi-agent trees (`--max-tree-steps`, `inspect --tree`, DAG `graph`), replays isolated subagent turn-starts (`subagentCheckpoints`), and computes fail-closed subagent workspace write attribution.
- **Eval** checks deterministic gates (`metric`, `diff`, `command`), optional `external` / blind `pairwise` judges, `project` label propagation (`allow_mixed_projects: false` default), multi-agent `resources.tree.*` / `resources.subagents.*` deltas, paired `regression` / `regression_gate` checks, integrity bounds (`min_strict_pass_rate`, `max_errors`, `max_inconclusive_rate`, unconditional `binary.error > 0` guard), and multi-repeat statistics (Wilson 95% CI, MAD/SD/SE noise gates, exact one-sided McNemar).
- **Reader** renders any replay or eval JSON v1 artifact — including multi-agent DAGs, full-tree metrics, `subagentCheckpoints`, `project` / mixed-project badges, aggregate `err:N` / `inc:N` integrity badges, and conditional `Regression` columns — into XSS-isolated, offline single-file HTML or Markdown reports with zero runtime dependencies.
- **Orchestrator** coordinates target discovery (`discover --strategy` and batch `--project`), immutable harness snapshots (with transitive Cordis patch/JS dependency copying and per-task SHA-256 verification), structural `mutation` trust regions, deep `freezeEvalSpecs` anti-tampering, tiered L0 `preflight` / L1 `canary` / L2 full search, sanitized L3 `validation`, post-search Fresh-Seed `holdout` (`verify` / `holdoutHash`), cross-split dataset identity isolation, and resumable filesystem archiving strictly over JSON v1.

## Repositories & Install Sources

| Repository | Role | Install / Entry | Protocol |
| --- | --- | --- | --- |
| [`replay`](https://github.com/dsh-agent-rsi/replay) | Project-scoped Git checkpoints, `list` index, multi-agent DAG & tree accounting, isolated forks (`dsh-replay`) | `npm install -g @dsh-agent-rsi/replay` | [v1](https://github.com/dsh-agent-rsi/replay/blob/main/PROTOCOL.md) |
| [`eval`](https://github.com/dsh-agent-rsi/eval) | Declarative YAML/JSON specs, `project` isolation, paired `regression_gate`, integrity guards & `aggregate` stats (`dsh-eval`) | `npm install -g @dsh-agent-rsi/eval` | [v1](https://github.com/dsh-agent-rsi/eval/blob/main/PROTOCOL.md) |
| [`reader`](https://github.com/dsh-agent-rsi/reader) | Read-only HTML/Markdown viewer, DAG/project/integrity/`Regression` views & DSH Web/Desktop plugin (`dsh-reader`) | `npm install -g @dsh-agent-rsi/reader` | [README](https://github.com/dsh-agent-rsi/reader/blob/main/README.md) |
| [`orchestrator`](https://github.com/dsh-agent-rsi/orchestrator) | Trust-region RSI loop, L0/L1/L2/L3/Holdout `verify`, immutable snapshots & Pareto archive (`dsh-orchestrator`) | `npm install -g @dsh-agent-rsi/orchestrator` | [v1](https://github.com/dsh-agent-rsi/orchestrator/blob/main/PROTOCOL.md) |
| [`dsh-agent-rsi.github.io`](https://github.com/dsh-agent-rsi/dsh-agent-rsi.github.io) | Official site, bilingual VitePress wiki, offline demo, auto-sync pipeline, `llms.txt` & `SKILL.md` | [dsh-agent-rsi.github.io](https://dsh-agent-rsi.github.io/) | [Releases](https://dsh-agent-rsi.github.io/reference/releases.html) |

> **Node.js >= 22** is required for all packages. See [Installation](https://dsh-agent-rsi.github.io/getting-started/installation.html) for the latest auto-synced versions.

## Quick Start (Offline, Zero Model Cost)

```bash
git clone https://github.com/dsh-agent-rsi/dsh-agent-rsi.github.io.git
cd dsh-agent-rsi.github.io/examples/offline-rsi-demo
npm install
npm run demo
```

Browse pre-generated interactive reports online:
- [Replay Compare Report](https://dsh-agent-rsi.github.io/demos/replay-compare.html)
- [Eval Compare Report](https://dsh-agent-rsi.github.io/demos/eval-compare.html)
- [Eval Aggregate Report](https://dsh-agent-rsi.github.io/demos/eval-aggregate.html)

## For AI Coding Agents

> Read `https://dsh-agent-rsi.github.io/llms.txt` and `https://dsh-agent-rsi.github.io/skills/harness-rsi/SKILL.md`. First verify the pipeline with the offline demo, then propose a hypothesis to reduce unnecessary tool calls on my task without regressing required gates, run repeated A/B comparisons, aggregate statistics, and produce a Reader report.

Machine-readable indexes:
- [`llms.txt`](https://dsh-agent-rsi.github.io/llms.txt) — compact site & contract map
- [`llms-full.txt`](https://dsh-agent-rsi.github.io/llms-full.txt) — concatenated English docs + skill
- [`skills/harness-rsi/SKILL.md`](https://dsh-agent-rsi.github.io/skills/harness-rsi/SKILL.md) — ready-to-use agent workflow instructions

---

## 中文简介

**DSH Agent RSI** 是一套面向 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 的可组合 Harness 优化工具链，通过统一的 JSON v1 协议连接四个独立组件（同时支持单代理与多代理执行树）：

- **[`replay`](https://github.com/dsh-agent-rsi/replay)**：记录 Git 工作区检查点，支持 `--project` / `--task` 分组与 `list` 索引，从同一 `step/start` 或 `step/end` 边界分叉执行受控 A/A 与 A/B 对照实验，提供多代理全树计账（`--max-tree-steps`、`inspect --tree`、DAG `graph`）、子代理隔离重放与 fail-closed 工作区写入归因。
- **[`eval`](https://github.com/dsh-agent-rsi/eval)**：通过声明式 YAML/JSON 规则执行硬门禁评测（`metric` / `diff` / `command`）、外部盲评、`project` 标签透传与跨项目隔离、配对退化率门禁（`regression_gate`）、评测完整性护栏（`min_strict_pass_rate` / `max_errors` / `max_inconclusive_rate` 及 `binary.error > 0` 无条件拦截），以及多重复统计聚合（Wilson 95% 置信区间、噪声门禁、精确单侧 McNemar）。
- **[`reader`](https://github.com/dsh-agent-rsi/reader)**：零运行时依赖的只读报告查看器，可将 Replay / Eval JSON（含多代理 DAG、全树指标、`subagentCheckpoints`、`project` 徽标、`err:N` / `inc:N` 完整性徽标与条件 `Regression` 列）渲染为离线单文件 HTML 或 Markdown。
- **[`orchestrator`](https://github.com/dsh-agent-rsi/orchestrator)**：基于 JSON v1 编排受控 RSI 实验，支持 `--strategy` 与批量 `--project` 切点发现、不可变 Harness 快照与逐任务 SHA-256 复验、结构 `mutation` 信赖域、`freezeEvalSpecs` 防篡改、L0 `preflight` / L1 `canary` / L2 全量 / 脱敏 L3 `validation` / Fresh-Seed `holdout`（`verify` / `holdoutHash`）分层流程、跨数据集身份隔离、严格 `null` 保护的 Pareto 前沿与可续跑文件系统 Archive。

快速入口：[中文官网首页](https://dsh-agent-rsi.github.io/zh-CN/) · [第一次完整实验教程](https://dsh-agent-rsi.github.io/zh-CN/getting-started/first-rsi-experiment.html) · [安装指南](https://dsh-agent-rsi.github.io/zh-CN/getting-started/installation.html) · [版本动态与自动同步](https://dsh-agent-rsi.github.io/zh-CN/reference/releases.html)
