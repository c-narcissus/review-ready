# Concern Taxonomy

Use this table to map reviewer concerns to the smallest credible response.

| Category | Reviewer is really asking | Minimum hard fix | Low-effort route | Risky route |
|---|---|---|---|---|
| Novelty / incrementality | Is this more than a small combination of known ideas? | State the exact delta over prior work; add a comparison table or ablation that isolates the new part. | Tighten contribution wording and add a related-work contrast table. | Claiming novelty through a renamed setting only. |
| Baseline fairness | Did you avoid the strongest or fairest comparison? | Add strongest comparable baseline, same-budget comparison, or principled non-comparability with substitute baseline. | Run one representative strongest baseline or report a fair budget table. | Saying the baseline is unfair because it hurts the result. |
| Experimental coverage | Does the method work beyond a narrow setting? | Add representative stress test, subgroup result, or explicitly narrow the target regime. | Use existing logs to split by setting, data size, or difficulty. | Broad claim plus "more settings are future work". |
| Ablation / mechanism | Why does it work, not just whether it works? | Component, interaction, or diagnostic evidence tied to the claimed mechanism. | Reorganize existing ablations around the mechanism; add one diagnostic metric. | Leave-one-out ablation only when reviewer asked for causal mechanism. |
| Statistical strength | Are the gains reliable? | Seeds, mean/std, confidence interval, paired test, or variance analysis. | Add statistics from existing repeated runs or rerun one key setting. | "Stable across runs" without numbers. |
| Efficiency / cost | Is the improvement worth the extra resources? | Wall-clock, memory, parameter, communication, sampling, or inference-cost table. | Compute costs from logs and add same-budget comparison. | Accuracy-only answer. |
| Reproducibility | Can others reproduce the result? | Hyperparameter ranges, seeds, preprocessing, pseudo-code, implementation details, code-release plan. | Fill exact values in appendix and response. | Pointing to a checklist without values. |
| Scope / claim mismatch | Are claims broader than evidence? | Narrow title, abstract, introduction, conclusion, and limitation together. | Provide exact revised claim sentences. | Narrowing only inside rebuttal. |
| Architecture / framework coherence | Does the proposed structure follow from the problem decomposition? | Add a module-purpose table, assumptions, and information-flow explanation. | Rewrite the method overview and figure caption around problem-to-module mapping. | Presenting a collection of modules as a coherent framework without showing why. |
| Construct definition | Are the key concepts stable and operationalized? | Define each construct, its observable proxy, and its boundary. | Add a definition table and align terminology across sections. | Using broad conceptual terms that shift between motivation and evaluation. |
| Logical completeness | Do the assumptions and intermediate claims support the conclusion? | Add missing assumptions, bridge claims, and scoped conclusions. | Insert a short argument map before the method or discussion. | Jumping from plausible motivation to strong conclusion. |
| Causal or mechanism gap | Does the paper show why the method works? | Add diagnostic evidence if available, or rephrase causal claims as interpretations. | Use existing ablations or qualitative evidence as limited support. | Claiming mechanism from final performance alone. |
| Writing / clarity | Did the paper mislead or confuse? | Give exact revised wording and location. | Clarify definitions, notation, theorem assumptions, or experimental protocol. | "We will clarify" without revised text. |
| Theory / proof gap | Is the theoretical claim valid under stated assumptions? | Add missing assumption, proof step, proof sketch, or downgrade theorem-like language. | Move full proof to appendix and summarize the key step in rebuttal. | "The proof is straightforward" without showing the step. |
| Ethics / privacy / safety | Are safety or privacy claims overbroad? | State exact threat model, limitations, and supported guarantee. | Downgrade motivation language and add limitation. | Saying it is out of scope while using it as a selling point. |

## Severity Guide

`blocking`: The concern attacks the main claim, core result, or fairness of the paper. It needs evidence or claim narrowing.

`major`: The concern may change the score but can be addressed with a targeted result, table, or precise revision.

`medium`: The concern affects clarity, completeness, or confidence, but not the central validity.

`minor`: Typo, wording, missing citation, small clarification.

## Minimum-Fix Decision Tree

1. Does the concern attack the main claim?
   - Yes: provide evidence or narrow the claim.
   - No: clarification or future work may be acceptable.
2. Is the needed evidence already available?
   - Yes: surface it with a clear table, number, or sentence.
   - No: can one small targeted test address the concern?
3. If no experiment is feasible, can the claim be honestly narrowed?
   - Yes: revise claim across paper-level locations.
   - No: mark as residual risk.

## Claim-Narrowing Checklist

When narrowing a claim, update all relevant places:

- title if it encodes a broad setting
- abstract
- introduction contribution bullets
- method assumptions
- experiment interpretation
- conclusion
- limitation

Do not narrow only in the rebuttal. Reviewers often distrust reply-only narrowing.
