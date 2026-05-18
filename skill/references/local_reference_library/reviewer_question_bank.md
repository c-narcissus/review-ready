# Anonymous Reviewer Question Bank

Use these question patterns for pre-submission simulation. They are abstracted from common review behavior and contain no source-identifying examples.

## Novelty / Incrementality

- What is the exact novelty beyond combining known components?
- Is the contribution a new method, a new setting, a new benchmark, a new theory, or a clearer formulation of an existing idea?
- Could the paper be summarized as "existing technique A plus existing technique B under setting C"?
- Which prior work is the closest, and what capability does it lack that this paper provides?
- Are the claimed contributions overstated relative to the actual technical delta?

## Logic Completeness

- Does the conclusion follow from the stated assumptions?
- Are all key concepts defined before they are used?
- Does any definition shift between motivation, method, and evaluation?
- Is the causal chain asserted or demonstrated?
- Which step in the argument would fail if one assumption were relaxed?

## Architecture / Framework

- Why is each module necessary?
- Are any modules redundant or only loosely connected?
- Is the architecture derived from the problem decomposition, or assembled after the fact?
- Can the information flow be reproduced from the text and figure?
- Does the framework solve one coherent problem or collect several loosely related ideas?

## Experiments / Evidence

- Are the baselines the strongest fair comparisons?
- Are ablations sufficient to prove the mechanism, not just usefulness?
- Are results stable across seeds, splits, or settings?
- Are evaluation metrics aligned with the paper's main claim?
- Does the evaluation cover the scenario promised by the title and abstract?

## Reproducibility / Detail

- Are hyperparameters, model selection rules, and compute budgets specified?
- Are data processing and evaluation protocols precise enough?
- Can another researcher reproduce the main result from the manuscript?
- Are implementation choices mixed with conceptual claims?

## Scope / Claims

- Are claims in the title, abstract, and conclusion broader than the evidence?
- Is a limitation acknowledged only at the end but not reflected in the main claim?
- Does the paper use practical or real-world language without evaluating practical constraints?
- Does the paper imply safety, privacy, fairness, or robustness guarantees that are not tested?

## No-New-Experiment Repair Prompts

For each predicted question, ask:

- Can the claim be narrowed to match existing evidence?
- Can the closest-prior distinction be made clearer in text?
- Can an existing table, appendix result, or log be surfaced earlier?
- Can a module-purpose or assumption table reduce reviewer uncertainty?
- Can the limitation be made explicit enough that the narrower claim remains acceptable?

