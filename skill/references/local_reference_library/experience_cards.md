# Anonymous Experience Cards

These cards summarize reusable lessons from anonymized review and rebuttal threads. They are written for author-side rebuttal preparation under limited time.

## Card 1: Polite Agreement Is Not A Fix

Reviewer worry:

The paper may acknowledge the issue but not change the evidence.

What works:

- Start politely, then immediately add a number, table, derivation, exact wording change, or claim narrowing.
- If no new evidence exists, say exactly how the paper claim will be narrowed.

What fails:

- "We thank the reviewer and agree this is important" followed by only explanation.

Minimum hard fix:

- One concrete artifact: result, table, proof step, revised sentence, or limitation.

## Card 2: Camera-Ready Promises Are Weak

Reviewer worry:

The author may be delaying the real fix until after acceptance.

What works:

- Include the actual revised sentence or a small result in the rebuttal.
- If the full experiment cannot be finished, provide a bounded partial result and narrow the claim.

What fails:

- "We will add this in the camera-ready version" without current evidence.

Minimum hard fix:

- Current evidence in the response, or exact paper-level wording changes.

## Card 3: Clarification Only Works For True Misunderstanding

Reviewer worry:

The author is turning a technical gap into a wording issue.

What works:

- Identify the misunderstood sentence.
- Provide the exact revision.
- Explain why the concern disappears under the corrected definition.

What fails:

- "This is a misunderstanding" when the reviewer asked for missing experiments or proof.

Minimum hard fix:

- Revised definition plus evidence boundary.

## Card 4: Future Work Must Not Support The Main Claim

Reviewer worry:

The missing experiment may be necessary for the paper's central conclusion.

What works:

- Separate optional extension from necessary validation.
- If necessary validation is missing, either add a small test or narrow the main claim.

What fails:

- Calling a main-claim gap an "interesting future direction".

Minimum hard fix:

- Claim narrowing or one representative validation.

## Card 5: Scope Boundaries Must Be In The Paper

Reviewer worry:

The author narrows the claim only in the rebuttal while the paper remains broad.

What works:

- Update abstract, contribution bullets, experiment interpretation, conclusion, and limitation.
- State the supported regime explicitly.

What fails:

- "Our method is designed for X" when the title and abstract imply X, Y, and Z.

Minimum hard fix:

- Synchronized paper-level scope narrowing.

## Card 6: Baseline Fairness Needs Substitute Evidence

Reviewer worry:

The strongest comparison was avoided.

What works:

- Run the strongest comparable baseline on one representative setting.
- If not comparable, explain the mismatch and add a fair substitute comparison.
- Report same-budget or same-protocol results when possible.

What fails:

- Saying a baseline is unfair because it is expensive or strong.

Minimum hard fix:

- A fair comparison table or principled non-comparability plus substitute baseline.

## Card 7: Mechanism Requires Diagnostic Evidence

Reviewer worry:

The paper shows improvement but not why the proposed component matters.

What works:

- Add a module-level diagnostic metric.
- Show component interaction, not only leave-one-out ablation.
- Connect the diagnostic directly to the claimed mechanism.

What fails:

- Treating final accuracy improvement as full mechanism proof.

Minimum hard fix:

- One diagnostic analysis or targeted ablation tied to the mechanism.

## Card 8: Cost Must Be Counted

Reviewer worry:

The performance gain may be bought with extra compute, memory, communication, or tuning.

What works:

- Add cost table from logs.
- Report same-budget comparison if possible.
- Describe the result as a tradeoff when cost increases.

What fails:

- Discussing only accuracy while ignoring resource use.

Minimum hard fix:

- Wall-clock, memory, parameters, communication, sampling, or inference cost.

## Card 9: Soft Reviewer Language Often Hides Hard Gaps

Reviewer worry:

Phrases like "would strengthen" or "remains unclear" may signal a real decision-critical gap.

What works:

- Translate soft wording into a concrete missing evidence type.
- Answer the hidden hard issue directly.

What fails:

- Treating soft criticism as optional improvement.

Minimum hard fix:

- A concern ledger that maps soft wording to novelty, baseline, evidence, scope, or reproducibility risk.

## Card 10: Residual Limitations Should Help The Reviewer Accept

Reviewer worry:

The paper may still have limitations, but they can be acceptable if bounded honestly.

What works:

- Admit the remaining limitation.
- Explain why the narrower claim still holds.
- Place the limitation in the final paper.

What fails:

- Hiding the limitation in the rebuttal discussion only.

Minimum hard fix:

- Explicit limitation plus narrowed conclusion.

