# Pre-Submission Review Simulation

Use this reference when the user asks to predict what reviewers may ask before submission, simulate a sharp review, or revise a paper without adding experiments.

## Goal

Produce a realistic reviewer attack surface and a minimal revision plan. The output should help the user improve the manuscript before review, not merely prepare defensive replies.

## One-PDF Complete Report

When the user gives one manuscript PDF and asks for a complete report, do not ask for mode selection. Read the manuscript and produce a single self-contained Markdown report.

Default report sections:

1. `Executive Summary`: acceptance risk, strongest contribution, most dangerous reviewer concerns, and fastest repair route.
2. `Paper Claim And Evidence Boundary`: main claims, actual evidence, unsupported or overstated areas.
3. `Likely Reviewer Profiles`: likely reviewer personas and what each will attack.
4. `Predicted Reviewer Questions`: detailed question table.
5. `Claim-Support Matrix`: claim-by-claim evidence support.
6. `Novelty / Incrementality Audit`: whether the paper may be seen as incremental and how to reframe.
7. `Architecture And Logic Audit`: architecture coherence, missing assumptions, problem-to-module mapping.
8. `Standalone Subtle Logic Flaw Audit`: hidden logic flaws, not mixed into generic weaknesses.
9. `No-New-Experiment Revision Plan`: edits that do not require new experiments or major rewriting.
10. `Suggested Manuscript Edits`: concrete wording, section, figure, table, limitation, and contribution edits.
11. `Likely Rebuttal Preparation`: likely objections and safe response shapes.
12. `Residual Risk And What Cannot Be Fixed Without Evidence`: issues that remain risky without experiments, proofs, or new analysis.

Do not include absolute filesystem paths. Refer to the manuscript as `the manuscript`, `Paper A`, or `manuscript.pdf`.

If the PDF has extraction problems, report what could and could not be read, then produce a partial report from readable sections.

## Evidence Separation

Every observation must be marked as one of:

- `target-paper evidence`: directly stated in the manuscript.
- `reasonable reviewer inference`: likely inference from the manuscript.
- `missing evidence`: needed but not present.
- `external-context needed`: requires literature or baseline checking before a strong judgment.

Do not state strong novelty or missing-baseline conclusions from metadata only. If the relevant prior work is not read, mark the conclusion as provisional.

## Reviewer Personas

Simulate at least five reviewer angles:

1. `Novelty reviewer`: asks whether the contribution is incremental, a recombination, or a renamed known idea.
2. `Logic reviewer`: checks definitions, assumptions, causal links, and whether conclusions follow.
3. `Architecture reviewer`: checks whether each module is necessary, non-redundant, and coherently connected.
4. `Experiment reviewer`: checks baseline fairness, ablation sufficiency, statistical strength, and evaluation scope.
5. `Clarity reviewer`: checks positioning, claims, writing, missing details, and reproducibility.

Add `ethics/safety/societal reviewer` when the paper motivates itself through safety, privacy, fairness, governance, medical, legal, or societal impact.

## Predicted Reviewer Question Format

Use this table:

| ID | Reviewer angle | Likely question | Why they will ask | Severity | Current paper evidence | No-new-experiment repair | Residual risk |
|---|---|---|---|---|---|---|---|

Severity:

- `blocking`: may drive rejection or low score.
- `major`: likely affects score.
- `medium`: affects confidence.
- `minor`: clarity or presentation.

## Claim-Support Matrix

Extract the paper's major claims and map support:

| Claim | Where it appears | Evidence used | Support status | Risk | Minimal revision |
|---|---|---|---|---|---|

Support status:

- `supported`
- `partially supported`
- `overstated`
- `unsupported`
- `unclear`

## Novelty / Incrementality Audit

Ask:

- Is the contribution a new problem definition, new mechanism, new architecture, new evaluation setting, new theory, or new synthesis?
- Does the paper distinguish itself from the closest prior work with explicit assumptions and capabilities?
- Are components individually known, and if so what is the non-obvious combination logic?
- Would a reviewer describe the paper as "A + B in setting C"?
- Is the paper claiming novelty at the right level?

No-new-experiment repairs:

- Replace broad novelty claims with precise contribution claims.
- Add a related-work contrast table.
- State what is new in problem framing, mechanism, or integration.
- Explain why the combination is necessary under the target setting.
- Remove "first", "novel", "general", or "framework" where evidence does not justify them.

## Architecture And Framework Audit

Ask:

- What problem does each module solve?
- Does the paper show why each module is needed?
- Are there overlapping modules that solve the same subproblem?
- Is the data/control flow clear enough to reproduce?
- Does the architecture follow from the problem decomposition?
- Are there hidden assumptions about access, compute, data, labels, tools, memory, or user behavior?

No-new-experiment repairs:

- Add a module-purpose table.
- Add a failure-mode-to-module mapping.
- Rewrite the method overview around the problem decomposition.
- Add pseudo-code or algorithm boxes if missing.
- Move assumptions before the method, not after results.
- Make figure captions explain information flow and decision points.

## Standalone Subtle Logic Flaw Audit

Always output this as a separate section. Use:

| Flaw type | Where it appears | Why it matters | Likely reviewer question | No-new-experiment repair | Residual risk |
|---|---|---|---|---|---|

Checklist:

- `claim-evidence mismatch`
- `definition drift`
- `causal chain gap`
- `necessary vs sufficient evidence gap`
- `proxy metric substitution`
- `hidden resource assumption`
- `baseline setting mismatch`
- `scope inflation`
- `limitation neutralization`
- `mechanism asserted but not demonstrated`
- `architecture redundancy`
- `theory-implementation gap`

If a checklist item is not applicable, say `not applicable` with a short reason.

## No-New-Experiment Revision Plan

When the user explicitly wants no new experiments and no major rewrite, output:

| Priority | Revision | Paper location | Why it helps | Cost | Remaining risk |
|---|---|---|---|---|---|

Recommended low-cost revisions:

- narrow the abstract claim
- sharpen contribution bullets
- add a problem-to-module table
- add a related-work contrast table
- add an assumption paragraph
- strengthen limitations
- move existing evidence earlier
- make figure captions more explanatory
- add exact implementation details from existing notes
- rephrase unsupported causal claims as hypotheses or interpretations

Do not pretend these fix missing evidence. Mark evidence gaps as residual risks.

## Text-Only Minimal Revision

Use this stricter mode when the user explicitly refuses not only new experiments, but also analysis tables, diagnostic plots, new appendix evidence, extra metrics, or any new quantitative analysis. The goal is to make the paper less attackable through wording and structure only, while still showing stronger optional fixes for the user to choose from.

Do not present these as the default path:

- new experiments
- new ablations
- new diagnostic plots
- new analysis tables or related-work tables
- new appendix evidence
- new quantitative metrics
- new claims about unreported results

Still keep them visible as `optional stronger fixes` when they would materially reduce review risk. Mark them clearly as requiring extra material, so the user can decide whether to accept them.

Default text-only repairs:

- exact sentence replacement
- narrower title/abstract/contribution/conclusion wording
- prose-level related-work contrast using already cited papers
- scope and assumption sentences
- limitation sentences framed as boundary conditions
- moving existing evidence earlier
- caption/paragraph clarification without adding data
- replacing causal language with evidence-tier language
- removing overbroad terms such as `first`, `general`, `universal`, `robust`, `practical`, or `guarantee` when unsupported

Output this mode with the modification-suggestion columns preserved. Report-side decision tables are allowed; the restriction is about not instructing the manuscript to add analysis tables as the default fix. Use:

1. `可仅靠文字修的部分`: list concerns that can be reduced by wording alone.
2. `直接替换句`: give exact old-risk -> new-sentence rewrites.
3. `审稿答复安全话术`: provide concise Chinese and English phrases.
4. `必须收窄的 claim`: state where to narrow the paper.
5. `可选增强修法`: keep stronger options such as analysis tables, diagnostics, or experiments, tagged as optional.
6. `文字无法消除的残余风险`: name concerns that still require evidence if reviewers insist.

Recommended table columns:

| Concern | Default text-only fix | Optional stronger fix | Requires new material? | User choice note | Residual risk |
|---|---|---|---|---|---|

Use `Requires new material?` values such as:

- `no_text_only`
- `existing_evidence_only`
- `new_analysis_table`
- `new_diagnostic_plot`
- `new_experiment`
- `new_appendix_evidence`

Safe wording patterns:

- Replace `we demonstrate that X causes Y` with `our results support that X is associated with improved Y under [setting]`.
- Replace `general/practical framework` with `a framework evaluated under [specific benchmark/regime]`.
- Replace `the first method` with `to our knowledge, an early attempt under [specific assumptions]`.
- Replace `this proves the mechanism` with `this provides indirect evidence consistent with the mechanism`.
- Replace `we will add more experiments` with `we have revised the claim to match the current evidence`.

If the concern attacks the central claim and the current manuscript has no evidence, do not invent a rhetorical defense. Say: `文字修改只能降低过度主张风险，不能补足证据缺口；该点应保留为 residual risk。`
