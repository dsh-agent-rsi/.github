<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dsh-agent-rsi/.github/main/assets/banner-dark.svg">
  <img alt="DSH Agent RSI — Replay, Eval, and Reader for measurable Harness optimization" src="https://raw.githubusercontent.com/dsh-agent-rsi/.github/main/assets/banner-light.svg">
</picture>

<div align="center">
  <p>
    <a href="https://dsh-agent-rsi.github.io/docs/"><strong>Documentation (EN)</strong></a> ·
    <a href="https://dsh-agent-rsi.github.io/docs/zh-CN/"><strong>中文文档</strong></a> ·
    <a href="https://dsh-agent-rsi.github.io/docs/getting-started/first-rsi-experiment.html">5-Min Offline Demo</a> ·
    <a href="https://dsh-agent-rsi.github.io/docs/llms.txt"><code>llms.txt</code></a> ·
    <a href="https://dsh-agent-rsi.github.io/docs/skills/harness-rsi/SKILL.md"><code>SKILL.md</code></a>
  </p>
</div>

# DSH Agent RSI

A composable, JSON-v1 toolkit for **measurable Harness Recursive Self-Improvement (RSI)** on [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness).

Changing prompts, skills, tool policies, or Cordis patches often feels like guesswork: one run improves, another regresses, and raw transcripts hide whether a win is real signal or model variance. **DSH Agent RSI** separates the experiment loop into three focused, independently usable tools — built for both humans and external AI coding agents (Codex, Claude Code, DeepSeek Harness, or custom loops).

## The Experiment Loop

```text
Record ──► Inspect ──► Propose Change ──► Replay & Compare (A/A or A/B)
                                                     │
Iterate ◄── Review (Reader) ◄── Aggregate ◄── Evaluate (Eval)
```

- **Replay** captures non-ignored Git worktree checkpoints and forks controlled branches from the exact same `step/start` or `step/end` boundary.
- **Eval** checks deterministic gates (`metric`, `diff`, `command`), optional `external` / blind `pairwise` judges, and multi-repeat statistics (Wilson 95% CI, MAD/SD/SE noise gates, exact one-sided McNemar).
- **Reader** renders any replay or eval JSON v1 artifact into XSS-isolated, offline single-file HTML or Markdown reports — with zero runtime dependencies.

## Repositories & Install Sources

| Repository | Role | Install / Entry | Protocol |
| --- | --- | --- | --- |
| [`replay`](https://github.com/dsh-agent-rsi/replay) | Git checkpoints, history replay, isolated forks, controlled A/B & A/A runs (`dsh-replay`) | `npm install -g @dsh-agent-rsi/replay@0.1.5` | [v1](https://github.com/dsh-agent-rsi/replay/blob/main/PROTOCOL.md) |
| [`eval`](https://github.com/dsh-agent-rsi/eval) | Declarative YAML/JSON specs, hard gates, blind pairwise judging, `aggregate` stats (`dsh-eval`) | `npm install -g @dsh-agent-rsi/eval@0.1.0` | [v1](https://github.com/dsh-agent-rsi/eval/blob/main/PROTOCOL.md) |
| [`reader`](https://github.com/dsh-agent-rsi/reader) | Read-only HTML/Markdown viewer & DSH Web/Desktop plugin (`dsh-reader`) | `npm install -g git+https://github.com/dsh-agent-rsi/reader.git#18bce68bb5bb39a4cd02de5af4e09704ee02ac95` *(npm pending)* | [README](https://github.com/dsh-agent-rsi/reader/blob/main/README.md) |
| [`docs`](https://github.com/dsh-agent-rsi/docs) | Bilingual VitePress wiki, runnable offline demo, `llms.txt`, and `harness-rsi` skill | [dsh-agent-rsi.github.io/docs/](https://dsh-agent-rsi.github.io/docs/) | [Guide](https://dsh-agent-rsi.github.io/docs/agent-integration/overview.html) |

> **Node.js >= 22** is required for all packages. `replay` also requires Git and DeepSeek Harness (`dsh` 0.3.x) for live recording and branching. `@dsh-agent-rsi/reader` is not yet published to npm; use the pinned Git commit above (on npm 12+, pass `--allow-git=all`).

## Quick Start (Offline, Zero Model Cost)

Run a complete 2-task, 3-repeat `dsh-eval` + `dsh-reader` experiment locally with zero API keys:

```bash
git clone https://github.com/dsh-agent-rsi/docs.git
cd docs/examples/offline-rsi-demo
npm install
npm run demo
```

Browse pre-generated interactive reports online:
- [Replay Compare Report](https://dsh-agent-rsi.github.io/docs/demos/replay-compare.html)
- [Eval Compare Report](https://dsh-agent-rsi.github.io/docs/demos/eval-compare.html)
- [Eval Aggregate Report](https://dsh-agent-rsi.github.io/docs/demos/eval-aggregate.html)

## For AI Coding Agents

Give Codex, Claude Code, DeepSeek Harness, or any external agent a single starting prompt:

> Read `https://dsh-agent-rsi.github.io/docs/llms.txt` and `https://dsh-agent-rsi.github.io/docs/skills/harness-rsi/SKILL.md`. First verify the pipeline with the offline demo, then propose a hypothesis to reduce unnecessary tool calls on my task without regressing required gates, run repeated A/B comparisons, aggregate statistics, and produce a Reader report.

Machine-readable indexes:
- [`llms.txt`](https://dsh-agent-rsi.github.io/docs/llms.txt) — compact site & contract map
- [`llms-full.txt`](https://dsh-agent-rsi.github.io/docs/llms-full.txt) — concatenated English docs + skill
- [`skills/harness-rsi/SKILL.md`](https://dsh-agent-rsi.github.io/docs/skills/harness-rsi/SKILL.md) — ready-to-use agent workflow instructions

---

## 中文简介

**DSH Agent RSI** 是一套面向 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 的可组合 Harness 优化工具链，通过统一的 JSON v1 协议连接三个独立组件：

- **[`replay`](https://github.com/dsh-agent-rsi/replay)**（`@dsh-agent-rsi/replay@0.1.5`）：记录 Git 工作区检查点，从同一 `step/start` 或 `step/end` 边界分叉执行受控 A/A 与 A/B 对照实验。
- **[`eval`](https://github.com/dsh-agent-rsi/eval)**（`@dsh-agent-rsi/eval@0.1.0`）：通过声明式 YAML/JSON 规则执行硬门禁评测（`metric` / `diff` / `command`）、外部盲评，以及多重复统计聚合（Wilson 95% 置信区间、噪声门禁、精确单侧 McNemar）。
- **[`reader`](https://github.com/dsh-agent-rsi/reader)**（暂未发布 npm，请固定提交 `git+https://github.com/dsh-agent-rsi/reader.git#18bce68bb5bb39a4cd02de5af4e09704ee02ac95`，npm 12+ 需加 `--allow-git=all`）：零运行时依赖的只读报告查看器，可将 Replay / Eval JSON 渲染为离线单文件 HTML 或 Markdown。

快速入口：[中文文档首页](https://dsh-agent-rsi.github.io/docs/zh-CN/) · [第一次完整实验教程](https://dsh-agent-rsi.github.io/docs/zh-CN/getting-started/first-rsi-experiment.html) · [安装指南](https://dsh-agent-rsi.github.io/docs/zh-CN/getting-started/installation.html) · [已知限制与可信度说明](https://dsh-agent-rsi.github.io/docs/zh-CN/research/validity-and-limitations.html)
