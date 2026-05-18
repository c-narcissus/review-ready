# Response Templates

These templates are starting points. Replace bracketed text with concrete evidence.

If the user says they do not want any new experiments, analysis tables, diagnostic plots, appendix evidence, or extra quantitative analysis, use `Text-Only Minimal Revision` first. In that mode, do not promise a new table, new analysis, or new result as the default fix. Still preserve stronger optional suggestions and label them as user-choice items requiring extra material.

## General Evidence-First Template

English:

```text
Thank you for raising this concern. The key question is whether [concern].
We address it with [evidence/action]. Specifically, [result/table/figure/proof/revised sentence].
We will add this to [paper location]. This supports the claim under [scope], and we will revise the wording to avoid implying [overbroad claim].
```

中文：

```text
感谢审稿人指出这个问题。这里的核心问题是 [concern]。
我们用 [证据/动作] 来回应。具体来说，[结果/表格/图/证明/修订句子]。
我们会将其加入 [论文位置]。这支持本文在 [适用范围] 下的结论，同时我们会修改表述，避免暗示 [过宽 claim]。
```

## Firm Defense Without Over-Conceding

Use when the user wants to defend the core claim rather than retreat. Only use this if the current paper has evidence or a valid setting boundary.

```text
We thank the reviewer for raising this important point.
We agree that [broader issue] matters, but our claim is specifically about [target setting].
Under this setting, [constraint] means that [reviewer-requested broader test/comparison] is not necessary for the central claim.
The current evidence in [table/figure/section] supports [specific claim].
We will revise the wording to make this intended scope and evidence connection explicit.
```

中文：

```text
感谢审稿人指出这个重要问题。
我们同意 [更宽问题] 很重要，但本文的核心主张聚焦在 [目标设定]。
在该设定下，[约束] 使得 [审稿人要求的更宽实验/对比] 并不是当前主结论的必要条件。
目前 [表格/图/章节] 已经支持 [具体 claim]。
我们会修改文字，让目标设定和证据链更清楚。
```

## Writing-Stage Preventive Defense

Use before submission to reduce the chance that reviewers read the paper as overclaiming.

```text
Revise [paper location] from a broad claim about [broad scope] to a sharper claim about [target regime].
This does not concede the contribution; it prevents the reviewer from attacking a broader claim that the paper does not need.
```

## Text-Only Minimal Revision

Use when the user refuses new experiments, analysis tables, diagnostic plots, appendix evidence, or any extra quantitative analysis. The response must not promise new evidence as the default fix. It should narrow the claim, clarify the setting, move existing evidence, or mark residual risk, while preserving optional stronger fixes for the user to choose from.

English:

```text
We agree that [broader concern] is important. In the current manuscript, our supported claim is narrower: [narrow claim under target setting].
We have revised [paper location] to state this scope explicitly and removed wording that could imply [unsupported broader claim].
This wording change does not introduce new evidence; it aligns the claim with the evidence already reported in [section/table/figure if available].
The broader question of [missing evidence] remains a useful extension and is now stated as a limitation rather than part of the main claim.
```

中文：

```text
我们同意 [更宽问题] 很重要。基于当前稿件已有证据，本文能够支持的主张应更精确地表述为：[目标设定下的收窄 claim]。
我们已修改 [论文位置]，明确该适用范围，并删除可能暗示 [未被支持的更宽 claim] 的表述。
这不是新增证据，而是让论文主张与当前已有证据对齐。
对于 [缺失证据]，我们将其作为边界条件/局限性说明，而不是把它包装成本文已解决的问题。
```

Use these short wording moves:

- `We prove` -> `The results support`
- `generally improves` -> `improves in the evaluated settings`
- `first` -> `to our knowledge, an early attempt under [specific setting]`
- `robust to` -> `evaluated under [stress factors]`
- `practical` -> `does not require [specific unavailable resource], while its [cost/privacy/scaling] remains a boundary`
- `future work` -> `outside the current claim boundary`

Do not say as the default commitment:

- `We will add experiments in camera-ready`
- `We will add a table` when the user forbids tables
- `This fully addresses the concern` when only wording changed
- `Out of scope` if the original claim still implies the broader scope

Allowed optional-choice phrasing:

```text
If the authors are willing to add material, the stronger fix would be [analysis table / diagnostic / targeted experiment]. Under the current zero-new-material constraint, we instead revise the claim to [narrow claim] and keep [gap] as residual risk.
```

中文：

```text
如果作者愿意增加材料，更强的修法是 [分析表/诊断图/针对性实验]。在当前“零新增材料”约束下，我们采用 [收窄 claim/边界说明/精确改写]，并将 [证据缺口] 保留为 residual risk。
```

For evidence-attacking concerns, use:

```text
This revision reduces overclaiming risk but cannot by itself resolve the evidence gap. If the reviewer requires direct evidence for [gap], the issue remains a residual risk.
```

## Novelty / Incrementality

```text
We agree that the distinction from prior work should be made sharper.
The new contribution is not merely [common component], but [specific delta] under [setting].
To make this verifiable, we will add a comparison table contrasting assumptions, required inputs, and supported regimes against the closest prior methods.
We will also soften the wording from [old strong claim] to [new precise claim].
```

## Baseline Fairness

```text
The concern about baseline fairness is important.
We therefore add [same-protocol / same-budget / strongest comparable] comparison in [table].
Under the matched setting, [method] achieves [result]. When the baseline is not directly comparable because [reason], we report [substitute fair comparison] to avoid overstating the conclusion.
We will revise the experiment section to make the comparison protocol explicit.
```

## Experimental Coverage

```text
We agree that the original wording could suggest a broader regime than our experiments cover.
Our evidence currently supports [specific regime], not [broader regime].
We add [representative additional analysis] and revise the abstract and conclusion to state this scope explicitly.
```

## Ablation / Mechanism

```text
The reviewer is right that final performance alone does not fully explain the mechanism.
We add [diagnostic / component interaction / module-level metric], which directly measures [mechanism].
The result shows [concrete observation], supporting the claim that [mechanistic claim].
We will include this analysis in [paper location].
```

## Statistical Strength

```text
To address robustness, we report [number] runs with [seed setting].
The result is [mean +/- std / confidence interval / paired test].
This will be added to [table/appendix], and we will avoid describing the improvement as [strong word] where the interval overlaps.
```

## Efficiency / Cost

```text
We agree that the extra resource cost should be visible.
We add a cost table reporting [wall-clock / memory / parameters / communication / inference time].
The gain should therefore be interpreted as [accuracy-quality tradeoff] rather than a free improvement.
We will state this tradeoff in the experiment discussion and limitation section.
```

## Reproducibility

```text
We will add the missing implementation details: [hyperparameter ranges], [seed count], [preprocessing], and [selection protocol].
These details will be placed in [appendix/section].
This does not change the method, but it makes the reported results reproducible.
```

## Scope / Claim Mismatch

```text
We agree that the previous wording was broader than the evidence.
We will revise [abstract/introduction/conclusion] from "[old claim]" to "[new claim]".
This narrows the conclusion to [supported setting] and removes the implication that [unsupported setting].
```

## Writing / Clarity

```text
This confusion comes from our wording in [section].
We will revise it to: "[exact revised sentence]".
The intended meaning is [precise meaning], and no additional assumption beyond [assumption] is required.
```

## Theory / Proof Gap

```text
The proof requires the additional assumption that [assumption].
We will state this assumption before [theorem/proposition] and add the missing step: [one-sentence proof step].
If this assumption is not satisfied, the result should be interpreted as [weaker claim], and we will revise the text accordingly.
```

## Ethics / Privacy / Safety

```text
We agree that the original wording could be read as a stronger guarantee than we provide.
Our claim is limited to [exact guarantee / threat model].
We will remove or weaken [overbroad phrase] and add a limitation stating that [unsupported risk] is not addressed.
```

## Reviewer Follow-Up Reply

Use this when a reviewer remains unconvinced:

```text
Thank you for the follow-up. We understand the remaining concern as [precise concern].
The evidence we can provide within the rebuttal is [evidence].
We agree that [larger experiment / broader proof] would further strengthen the paper, but it is not necessary for the narrower claim that [narrow claim].
We will revise the paper to make this boundary explicit.
```

Do not use this if the larger experiment is actually necessary for the paper's main claim. In that case, mark the issue as residual risk.
