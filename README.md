# ReviewReady：审稿预演 Skill

`ReviewReady` 是一个面向论文投稿前预审、审稿问题预测、审稿答复准备和低成本改稿规划的 Codex Skill。它的目标不是“说服审稿人”，而是提前找出最可能影响分数的技术风险，并把每个风险转化为最小、诚实、可执行的修复动作。

## 目录

- [适用场景](#适用场景)
- [核心能力](#核心能力)
- [工作模式](#工作模式)
- [快速使用](#快速使用)
- [完整报告结构](#完整报告结构)
- [工作原则](#工作原则)
- [项目结构](#项目结构)
- [英文附录](#appendix-english-version)

## 适用场景

适合使用 `ReviewReady` 的情况：

- 投稿前希望模拟审稿人会如何攻击论文。
- 需要读取一篇论文 PDF 并生成完整预审报告。
- 需要审计论文的创新性、增量性、逻辑完备性和证据边界。
- 需要在实验资源有限时制定“不加实验”或“少加材料”的改稿方案。
- 需要准备 rebuttal、作者回复、元审回复或审稿人追问答复。
- 需要在不空辩、不虚构证据的前提下，维护论文核心 claim。

不适合使用它来：

- 编造实验、数值、引用、代码实现或未完成的结果。
- 用话术规避合理审稿意见。
- 承诺接收，或暗示某种写法可以保证论文被接受。
- 把缺证据的问题包装成单纯的“澄清问题”。

## 核心能力

| 能力 | 说明 |
|---|---|
| 单 PDF 完整预审 | 读取一篇论文 PDF，生成投稿前完整风险报告。 |
| 审稿问题预测 | 从创新性、逻辑、方法、实验、复现、表述和伦理边界等角度预测尖锐问题。 |
| 证据边界审计 | 将论文主张标注为“直接支持”“部分支持”“推断但未证明”或“当前文本不支持”。 |
| 创新性与增量性审计 | 判断论文是否容易被认为是已有组件组合，并给出更稳的贡献定位。 |
| 逻辑完备性审计 | 检查隐藏假设、因果链断点、定义漂移、代理指标替代和范围膨胀。 |
| 尖锐问题台账 | 将真实或预测审稿意见拆成原子问题，并标注严重程度、决策影响和最小修复。 |
| 不加实验修改方案 | 在不新增实验的情况下，通过 claim 收窄、结构重写、限制同步和证据前置降低风险。 |
| 零新增材料话术 | 当作者不想增加实验、分析表、诊断图或附录证据时，给出默认文字修改路径，同时保留更强可选修复。 |
| 不退让强防守 | 对可防守的核心 claim 给出有证据、有边界的回复策略，避免空辩和过度让步。 |
| Rebuttal 草稿 | 按“回应关注点、给证据或收窄 claim、说明论文改动、保留边界”的结构起草答复。 |

## 工作模式

首次触发新任务时，除非用户明确要求“给一篇 PDF 直接生成完整报告”，否则先展示模式菜单，让用户选择要运行的功能。

| 编号 | 模式 | 用途 |
|---|---|---|
| 1 | 投稿前模拟审稿 | 预测论文可能遭遇的审稿问题。 |
| 2 | 尖锐问题台账 | 将真实或预测意见拆成可处理的原子问题。 |
| 3 | 逻辑完备性审计 | 找出隐藏假设、因果缺口、定义漂移和跳步论证。 |
| 4 | 创新性与增量性审计 | 判断是否容易被认为增量，并重写贡献定位。 |
| 5 | 不加实验修改方案 | 不新增实验，优先修正文主张、结构和限制。 |
| 6 | 零新增材料话术 | 不加实验、不加分析表、不加诊断图、不加附录证据时使用。 |
| 7 | 不退让强防守 | 维护核心 claim，但必须基于证据、设定边界或公平比较约束。 |
| 8 | Rebuttal 草稿 | 根据真实审稿意见起草简洁、证据优先的答复。 |
| 9 | 首投应急流程 | 在时间紧张时按风险优先级安排修改。 |
| 10 | 单 PDF 完整预审报告 | 读取一篇论文 PDF，直接生成完整预审报告。 |

如果用户只提供一篇论文 PDF，或明确说要直接生成完整报告，默认运行第 10 项，不再询问模式。

## 快速使用

生成完整预审报告：

```text
请使用 ReviewReady，读取 manuscript.pdf，生成一份完整预审报告。
```

只预测审稿人会问什么：

```text
请使用 ReviewReady，对这篇论文做投稿前模拟审稿。
```

只做创新性与增量性审计：

```text
请使用 ReviewReady，只审计这篇论文的创新性和增量性风险。
```

不想新增实验：

```text
请使用 ReviewReady，给出不加实验的改稿方案，优先通过 claim 收窄、结构调整和限制同步来降低风险。
```

连分析表和诊断图也不想加：

```text
请使用 ReviewReady，给我零新增材料话术：不加实验、不加分析表、不加诊断图、不加附录证据，同时保留更强可选修复供我选择。
```

准备 rebuttal：

```text
请使用 ReviewReady，根据这些审稿意见起草 rebuttal，并标注哪些问题必须用证据修、哪些可以通过收窄 claim 修。
```

希望强防守但不空辩：

```text
请使用 ReviewReady，给我一个不退让但有证据支撑的强防守方案，并同步给出论文正文中的预防性修改。
```

## 完整报告结构

单 PDF 完整预审报告默认包含：

1. 执行摘要
2. 论文主张与证据边界
3. 可能的审稿人画像
4. 预测审稿问题
5. 主张-证据矩阵
6. 创新性与增量性审计
7. 架构与逻辑审计
8. 独立细粒度逻辑漏洞审计
9. 不加实验修改方案
10. 强防守写作修改
11. 建议正文修改
12. 可能的 rebuttal 准备
13. 残余风险与无法仅靠文字解决的问题

其中，细粒度逻辑漏洞审计必须单独输出，不应混在泛泛的“弱点总结”里。

## 工作原则

`ReviewReady` 的默认修复顺序是：

1. 复用论文或附录中已有证据。
2. 使用已有日志、checkpoint、表格或预测结果做最小分析。
3. 增加一个代表性设置上的针对性实验。
4. 增加紧凑表格、诊断图或推导。
5. 在摘要、引言、结论和限制中同步收窄 claim。
6. 仅当某问题不支撑当前主 claim 时，才标为未来工作。

当用户要求“不加实验”时，主方案不推荐新增实验，而是优先：

- 收窄 claim。
- 重写贡献定位。
- 强化相关工作对比。
- 用已有组件解释机制。
- 给出精确替换句。
- 同步修改限制、结论和摘要。
- 移动已有证据到更靠近 claim 的位置。
- 修改图表标题、说明和段落衔接。

当用户要求“零新增材料”时，默认路径只做文字和结构修复；同时保留“更强可选修复”列，让作者知道哪些问题如果愿意增加材料会更稳。


## 项目结构

```text
.
├── README.md
├── review-ready-skill.zip
└── skill/
    ├── README.md
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    └── references/
        ├── concern_taxonomy.md
        ├── firm_response_strategy.md
        ├── pre_submission_review_simulation.md
        ├── response_templates.md
        └── local_reference_library/
            ├── README.md
            ├── experience_cards.md
            ├── first_submission_protocol.md
            ├── hard_fix_matrix.jsonl
            ├── reviewer_question_bank.md
            └── risk_patterns.md
```

---

# Appendix: English Version

## ReviewReady: Pre-Submission Review Simulation Skill

`ReviewReady` is a Codex Skill for pre-submission paper review simulation, reviewer-question prediction, rebuttal preparation, and low-cost manuscript revision planning. Its goal is not to "persuade reviewers" with rhetoric, but to identify the technical risks most likely to affect reviewer scores and convert each risk into the smallest honest, actionable fix.

## Table of Contents

- [Use Cases](#use-cases)
- [Core Capabilities](#core-capabilities)
- [Work Modes](#work-modes)
- [Quick Start](#quick-start)
- [Complete Report Structure](#complete-report-structure)
- [Working Principles](#working-principles)
- [Project Structure](#project-structure)

## Use Cases

Use `ReviewReady` when you need to:

- Simulate how reviewers may attack a paper before submission.
- Read one paper PDF and generate a complete pre-submission review report.
- Audit novelty, incrementality, logical completeness, and evidence boundaries.
- Plan a no-new-experiment or low-additional-material revision under limited resources.
- Prepare rebuttal responses, author responses, meta-review responses, or reviewer follow-up replies.
- Defend a paper's core claim without empty defensiveness or fabricated evidence.
- Prioritize the most important fixes under a tight first-submission timeline.

Do not use it to:

- Fabricate experiments, numbers, citations, implementation details, or unfinished results.
- Evade valid reviewer concerns with rhetoric.
- Promise acceptance or imply that any wording can guarantee acceptance.
- Repackage missing evidence as a mere clarification issue.

## Core Capabilities

| Capability | Description |
|---|---|
| One-PDF complete review | Read one manuscript PDF and generate a complete pre-submission risk report. |
| Reviewer-question prediction | Predict sharp reviewer questions from novelty, logic, method, experiment, reproducibility, clarity, and ethics/scope angles. |
| Evidence-boundary audit | Mark each major claim as directly supported, partially supported, inferred but not demonstrated, or unsupported in the current text. |
| Novelty and incrementality audit | Identify whether the paper may be seen as a recombination of known components, and suggest a stronger contribution framing. |
| Logic completeness audit | Check hidden assumptions, causal gaps, definition drift, proxy-metric substitution, and scope inflation. |
| Sharp concern ledger | Split real or predicted reviewer concerns into atomic issues with severity, decision impact, and minimum fixes. |
| No-new-experiment revision plan | Reduce risk through claim narrowing, structural edits, synchronized limitations, and evidence placement without adding new experiments. |
| Text-only minimal revision | When authors refuse experiments, analysis tables, diagnostic plots, or appendix evidence, provide a wording-only default path while preserving stronger optional fixes. |
| Firm defense strategy | Defend supportable core claims with evidence and boundaries, avoiding both empty defensiveness and over-concession. |
| Rebuttal drafting | Draft responses that address the concern, provide evidence or claim narrowing, name manuscript changes, and keep the boundary explicit. |

## Work Modes

On the first response for a new task, unless the user explicitly asks to provide one PDF and directly generate a complete report, the skill first shows a mode menu and asks the user to choose.

| No. | Mode | Purpose |
|---|---|---|
| 1 | Pre-submission review simulation | Predict likely reviewer concerns. |
| 2 | Sharp concern ledger | Split real or predicted concerns into actionable atomic issues. |
| 3 | Logic completeness audit | Find hidden assumptions, causal gaps, definition drift, and unsupported transitions. |
| 4 | Novelty and incrementality audit | Judge whether the paper may be seen as incremental and reframe the contribution. |
| 5 | No-new-experiment revision plan | Revise claims, structure, and limitations without adding experiments. |
| 6 | Text-only minimal revision | Use when no experiments, analysis tables, diagnostic plots, or appendix evidence should be added. |
| 7 | Firm defense strategy | Defend the core claim with evidence, setting boundaries, or fair-comparison constraints. |
| 8 | Rebuttal drafting | Draft concise, evidence-first responses to actual reviewer comments. |
| 9 | First-submission emergency protocol | Prioritize fixes under tight time constraints. |
| 10 | One-PDF complete report | Read one manuscript PDF and directly produce a complete pre-submission review report. |

If the user only provides one manuscript PDF, or explicitly asks for a complete report, the skill runs mode 10 by default without asking for mode selection.

## Quick Start

Generate a complete pre-submission report:

```text
Use ReviewReady to read manuscript.pdf and generate a complete pre-submission review report.
```

Predict reviewer questions only:

```text
Use ReviewReady to run a pre-submission review simulation for this paper.
```

Audit novelty and incrementality only:

```text
Use ReviewReady to audit only the novelty and incrementality risks of this paper.
```

Avoid new experiments:

```text
Use ReviewReady to produce a no-new-experiment revision plan, prioritizing claim narrowing, structural edits, and synchronized limitations.
```

Avoid analysis tables and diagnostic plots as well:

```text
Use ReviewReady for text-only minimal revision: no experiments, no analysis tables, no diagnostic plots, and no appendix evidence, while keeping stronger optional fixes for my choice.
```

Prepare a rebuttal:

```text
Use ReviewReady to draft rebuttal responses for these reviews, and mark which concerns require evidence versus which can be handled by narrowing the claim.
```

Defend firmly without empty defensiveness:

```text
Use ReviewReady to build a firm but evidence-backed defense strategy, and suggest preventive edits in the manuscript.
```

## Complete Report Structure

A one-PDF complete pre-submission report includes:

1. Executive Summary
2. Paper Claim And Evidence Boundary
3. Likely Reviewer Profiles
4. Predicted Reviewer Questions
5. Claim-Support Matrix
6. Novelty / Incrementality Audit
7. Architecture And Logic Audit
8. Standalone Subtle Logic Flaw Audit
9. No-New-Experiment Revision Plan
10. Firm Defense Writing Edits
11. Suggested Manuscript Edits
12. Likely Rebuttal Preparation
13. Residual Risk And What Cannot Be Fixed Without Evidence

The subtle logic flaw audit must be output as a standalone section rather than being hidden inside a generic weakness summary.

## Working Principles

`ReviewReady` chooses the cheapest honest fix in this order:

1. Reuse evidence already present in the paper or appendix.
2. Use existing logs, checkpoints, tables, or predictions for minimal analysis.
3. Add one targeted experiment on a representative setting.
4. Add a compact table, diagnostic plot, or derivation.
5. Narrow the claim consistently in the abstract, introduction, conclusion, and limitations.
6. Mark an issue as future work only when it does not support the current main claim.

When the user asks for no new experiments, the main plan does not recommend new experiments. It prioritizes:

- Claim narrowing.
- Contribution reframing.
- Stronger related-work contrast.
- Mechanism explanation from existing components.
- Exact replacement sentences.
- Synchronized limitation, conclusion, and abstract edits.
- Moving existing evidence closer to the claim it supports.
- Figure/table caption and paragraph-structure edits.

When the user asks for zero new material, the default path uses only wording and structural revision. It also preserves an optional stronger-fix column so the author can see which risks would be better handled by adding material.

## Project Structure

```text
.
├── README.md
├── review-ready-skill.zip
└── skill/
    ├── README.md
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    └── references/
        ├── concern_taxonomy.md
        ├── firm_response_strategy.md
        ├── pre_submission_review_simulation.md
        ├── response_templates.md
        └── local_reference_library/
            ├── README.md
            ├── experience_cards.md
            ├── first_submission_protocol.md
            ├── hard_fix_matrix.jsonl
            ├── reviewer_question_bank.md
            └── risk_patterns.md
```
