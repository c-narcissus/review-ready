# Firm Defense Strategy

Use this reference when the user wants to avoid excessive concession while still giving reviewers a credible, professional response.

## Principle

Do not concede the core claim unless the evidence truly fails. Instead:

1. acknowledge the concern as important;
2. identify whether the reviewer is attacking a broader claim than the paper actually makes;
3. restate the intended setting, assumption, or fairness boundary;
4. point to current evidence;
5. offer clarification or scope wording without weakening the central contribution.

This is not a license to evade valid concerns. A strong defense must be anchored in evidence, a precise setting boundary, or a manuscript clarification.

## Writing-Stage Preventive Defense

Firm defense can be built into the manuscript before submission. When reviewing a draft, suggest edits that make the core claim harder to attack:

- put the intended scope in the abstract and contribution bullets;
- state assumptions before the method, not only in limitations;
- map each problem pressure to a method component;
- explain why obvious alternative baselines or broader settings are outside the target regime;
- use "we study / we instantiate / we evaluate under" instead of overbroad universal claims;
- describe limitations as boundary conditions, not as apologies;
- place key evidence next to the claim it supports;
- make figure captions explain the decision logic, not just the visual elements.

The goal is not to retreat. The goal is to prevent reviewers from interpreting the paper as making a broader claim than it can defend.

## Four-Way Concern Routing

| Concern type | Defense posture | What to say | What not to say |
|---|---|---|---|
| Reviewer asks for broader generalization | Boundary defense | The paper targets a specific regime; the requested setting is an extension. | "We did not do this" with no explanation. |
| Reviewer says novelty is limited | Contribution-level defense | The novelty is in the constrained coupling, not each component alone. | "All parts are novel" if they are not. |
| Reviewer requests a baseline that violates assumptions | Fairness defense | The baseline assumes resources or coordination unavailable in the target setting. | "The baseline is unfair" without saying why. |
| Reviewer asks for mechanism proof | Evidence-tier defense | Current evidence supports the mechanism indirectly via controlled ablations; direct diagnostics are future strengthening. | "The mechanism is obvious." |
| Reviewer questions scope | Intended-claim defense | Clarify the claim the paper actually makes and where evidence supports it. | Quietly narrow only in the rebuttal. |
| Reviewer asks for large extra experiments | Necessity defense | Explain why existing stress factors already test the decision-critical claim. | Treat necessary validation as optional if it is not. |

## Defense Posture Labels

For each concern, assign one label:

- `hold_core_claim`: defend the main claim with current evidence.
- `clarify_scope_not_concede`: clarify that the reviewer is reading a broader claim.
- `convert_to_extension`: frame the requested addition as useful but beyond the current claim.
- `fairness_boundary`: explain why a requested comparison violates the target setting.
- `evidence_tier_defense`: distinguish direct evidence, indirect evidence, and remaining diagnostics.
- `manuscript_preemption`: revise the paper now so the likely attack is less damaging later.
- `must_concede_or_fix`: the concern attacks a real unsupported claim; do not use firm defense.

## Non-Concession Formula

English:

```text
We thank the reviewer for raising this important point.
We agree that [broader issue] is important, but our claim is specifically about [target setting].
Under this setting, [constraint] makes [reviewer-requested alternative] not directly comparable / not necessary for the central claim.
The current evidence in [table/figure/section] supports [specific claim].
We will revise the wording to make this intended scope and evidence connection explicit.
```

Chinese logic:

```text
感谢审稿人指出这个重要问题。
这个问题在更宽场景下确实重要，但本文的主张是 [目标设定]。
在该设定下，[约束] 使得审稿人要求的 [实验/对比/泛化] 并不是当前主结论的必要条件。
当前 [表格/图/章节] 已支持 [具体 claim]。
我们会修改文字，让设定边界和证据链更清楚。
```

## Strategy Patterns

### 1. Novelty Without Over-Conceding

Use when the reviewer says the paper is a combination of known ideas.

```text
We agree that the individual ingredients are connected to existing lines of work. The contribution is not any single ingredient in isolation, but their coupling under [constraint], where [standard assumption] is unavailable. We will make this contribution level explicit in the introduction.
```

Writing-stage edit:

```text
Instead of presenting the paper as "a new framework", present it as "a solution to [constraint] where [standard assumption] is unavailable"; then map each component to that constraint.
```

### 2. Missing Experiment As Extension

Use only when the requested experiment is not necessary for the current central claim.

```text
The suggested experiment would be valuable for broader deployment. However, our current claim focuses on [evaluated regime]. The existing experiments already stress the key factors tied to this claim: [factor A], [factor B], and [factor C]. We will clarify this scope in the paper.
```

Do not use this if the missing experiment is the only way to validate the main claim.

### 3. Baseline Fairness Boundary

```text
The suggested baseline is relevant, but it assumes [central coordination / shared validation data / extra labels / extra compute / oracle access], which is not available in our target setting. For a fair comparison, we compare methods under the same [constraint]. We will clarify the adaptation protocol and comparison boundary.
```

Writing-stage edit:

```text
Before presenting results, state the comparison contract: what information, resources, labels, coordination, and budget each method is allowed to use.
```

### 4. Mechanism Evidence Tier

```text
We agree that a direct diagnostic would further strengthen the mechanistic interpretation. Our current evidence supports the mechanism indirectly: when [component] is removed, [specific result] degrades under otherwise matched settings. We will revise the wording from a definitive causal claim to an evidence-supported interpretation.
```

This is a light wording adjustment, not a concession on the method's value.

### 5. Scope Clarification Without Weakening

```text
Our intention is not to claim universal performance across all possible settings. The paper addresses [specific regime], and the experiments are designed around the main stressors in that regime. We will make this intended scope explicit in the abstract and conclusion.
```

### 6. Cost Or Resource Defense

```text
The additional resource cost is an important practical consideration. The current contribution is an accuracy/robustness method under [setting], not a claim of zero-overhead improvement. We will state the resource tradeoff explicitly and avoid implying that the gain is free.
```

Use this to avoid over-conceding while still acknowledging cost.

## Manuscript Preemption Checklist

When producing paper-edit suggestions, add a `defense purpose` column:

| Paper location | Preventive edit | Defense purpose |
|---|---|---|
| Abstract | State the target regime and supported claim level. | Prevents overbroad-scope attacks. |
| Contributions | Say what is new at the integration/constraint level. | Reduces incremental novelty attacks. |
| Method overview | Add problem-to-module mapping. | Prevents "bag of modules" critique. |
| Experiments | State the comparison contract. | Preempts baseline unfairness attacks. |
| Discussion | Define what is extension vs current claim. | Prevents missing-experiment attacks. |
| Limitations | Write boundary conditions, not apologies. | Keeps the core claim intact. |

## Red Lines

Do not use firm defense when:

- the paper's abstract makes the broader claim the reviewer attacks;
- no existing evidence supports the defended claim;
- the requested baseline is fair and central;
- the alleged mechanism is the paper's main contribution but has no support;
- the response would rely on fabricated results or hidden experiments.

In those cases, use `must_concede_or_fix`.

