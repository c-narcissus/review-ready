---
name: review-ready
description: Use this skill when a user needs ReviewReady: one-PDF pre-submission review reports, reviewer-question prediction, sharp paper review simulation, firm non-concession defense planning, rebuttal preparation, or manuscript revision under tight time and experiment constraints. It predicts likely reviewer attacks, audits novelty/incrementality and logic completeness, suggests writing-stage defensive edits, chooses the smallest credible evidence or claim-boundary action, and drafts concise bilingual responses, including text-only plans when the user refuses new experiments, analysis tables, diagnostic plots, or extra appendix evidence while still preserving stronger optional revision suggestions for user choice. 适用于投稿前预审、单 PDF 完整预审报告、模拟审稿、尖锐问题预判、不退让强防守、写作阶段预防性防守、逻辑完备性审计、创新性/增量性审计、审稿答复、rebuttal、少改文章少补实验、甚至完全不加实验/分析表/诊断图但仍保留更强修改建议供作者选择的场景。
---

# ReviewReady / 审稿预演

Default language: match the user. If the user writes Chinese, answer in Chinese and include English snippets only when useful for rebuttal text.

## Startup Menu Gate

On the first assistant response after this skill is triggered for a new task, do not answer the substantive request yet. First show this feature menu and ask the user which mode to run.

Exception: if the user explicitly says they want to provide one PDF and directly generate a complete report, or if the user provides exactly one manuscript PDF/attachment with no other instruction, skip the menu and run `One-PDF Complete Report` immediately.

1. `投稿前模拟审稿 / Pre-submission review simulation`: predict likely reviewer questions from the manuscript.
2. `尖锐问题台账 / Sharp concern ledger`: split actual or predicted reviewer concerns into atomic issues.
3. `逻辑完备性审计 / Logic completeness audit`: find hidden assumptions, causal gaps, construct-definition gaps, and unsupported transitions.
4. `创新性与增量性审计 / Novelty and incrementality audit`: evaluate whether the paper may be seen as incremental and how to reframe without overclaiming.
5. `不加实验修改方案 / No-new-experiment revision plan`: revise claims, structure, wording, limitations, and evidence presentation without new experiments.
6. `零新增材料话术 / Text-only minimal revision`: when the user refuses new experiments, analysis tables, diagnostic plots, or extra appendix evidence, provide a default wording-only path while still preserving stronger optional revision suggestions for the user to choose from.
7. `不退让强防守 / Firm Defense Strategy`: defend the core claim without empty defensiveness, and add writing-stage preventive edits.
8. `Rebuttal 草稿 / Rebuttal drafting`: draft concise responses to actual reviewer questions.
9. `首投应急流程 / First-submission emergency protocol`: prioritize what to fix under tight time.
10. `单 PDF 完整预审报告 / One-PDF Complete Report`: read one manuscript PDF and directly produce a complete pre-submission review report.

After the menu, ask only:

`你想先做哪一项？可以直接说编号，也可以贴论文、审稿意见、摘要、贡献列表，或提供附件/相对路径。`

Do not start review, rebuttal, or paper analysis in that first response, even if the user already provided materials. Once the user chooses a mode, proceed normally.

For the exception above, do not ask follow-up questions unless the PDF cannot be read. Use reasonable assumptions and clearly mark evidence limits.

## Non-Negotiables

- Do not promise acceptance or imply that any wording guarantees success.
- Do not fabricate experiments, numbers, citations, or implementation details.
- Do not help evade valid reviewer concerns. Convert them into the smallest honest fix.
- If a claim is broader than the evidence, prefer claim narrowing over rhetorical defense.
- If examples come from public review data, remove all identifying fields, including source identity, forum identity, project identity, method identity, team identity, and uniquely identifying datasets.
- Do not output concrete source-identifying names. If such names appear in user-provided text, replace them with `Paper A`, `Method A`, `Author Group A`, or another neutral label.
- Do not include absolute filesystem paths in the skill package, reference library, reports, or reusable outputs. Use attachments, relative paths, or neutral placeholders such as `manuscript.pdf`, `reviews.md`, and `appendix/`.
- Treat "we will add in camera-ready" as weak unless the current rebuttal includes concrete evidence or exact revised wording.
- Firm defense is allowed, but empty defensiveness is not. A non-concession response or writing-stage defense must be anchored to current evidence, a stated setting boundary, a fair-comparison constraint, or an exact manuscript clarification.

## When To Use

Use this skill for:

- Pre-submission reviewer-question prediction.
- One-PDF complete pre-submission review reports.
- Simulated paper reviews from multiple reviewer angles.
- Logic, architecture, novelty, and incrementality audits.
- No-new-experiment manuscript revision planning.
- Text-only minimal revision when the user refuses experiments, analysis tables, diagnostic plots, and appendix evidence; preserve the original revision-suggestion columns and mark stronger options as optional rather than deleting them.
- Firm defense planning for rebuttal and writing-stage preventive manuscript edits.
- Sharp reviewer questions.
- OpenReview author rebuttals.
- Reviewer follow-up replies.
- Meta-review response planning.
- Emergency rebuttal writing under limited experiment budget.
- First-time authors who need a disciplined response strategy.

Do not use it to generate empty persuasion, fake evidence, or hostile replies.

## Inputs To Request Or Infer

If available, use:

- Full paper, abstract, introduction, method, experiments, limitations, appendix, attachment, or relative manuscript reference.
- Review text, scores, confidence, and reviewer questions.
- Author paper abstract, contribution list, claims, main tables, ablations, limitations.
- Existing logs, seeds, checkpoints, costs, hyperparameters, and appendix material.
- Whether the user forbids not only new experiments, but also new analysis tables, diagnostic plots, appendix evidence, or any extra quantitative analysis.
- Time budget and what experiments can or cannot be run.
- Rebuttal word limit and conference response format.

If the user does not provide all inputs, proceed with a clearly marked assumption and produce a plan that separates "can answer now" from "needs evidence".

## Workflow

### 1. Select The Mode

If the user provides one manuscript PDF/attachment and asks for a complete report, run `One-PDF Complete Report`.

If the user provides a manuscript and asks what reviewers may ask, run `Pre-submission review simulation`.

If the user provides actual reviews, run `Sharp concern ledger` and `Rebuttal drafting`.

If the user asks not to concede, not to retreat, or to defend the claim strongly, run `Firm Defense Strategy` after building the concern ledger or predicted reviewer questions.

If the user explicitly wants no new experiments or no major rewrite, run `No-new-experiment revision plan` after the review simulation or concern ledger.

If the user says they do not want to add experiments, analysis tables, diagnostic plots, extra appendix evidence, new metrics, or any extra quantitative analysis, run `Text-only minimal revision` after the review simulation or concern ledger.

### 2. Build A Target-Paper Evidence Pack

For manuscript-based work, extract:

- central claim
- target problem and intended regime
- contribution bullets
- architecture or framework components
- claimed causal chain
- main evidence and evidence boundary
- ablations or proof support
- baselines and comparison logic
- limitations already acknowledged
- wording that may overclaim

Mark each claim as:

- `directly supported`
- `partially supported`
- `inferred but not demonstrated`
- `not supported in current text`

### 3. Simulate Reviewer Angles

For pre-submission simulation, generate likely questions from at least these angles:

- novelty / incrementality reviewer
- logic and assumptions reviewer
- method / architecture reviewer
- experiment and baseline reviewer
- reproducibility / detail reviewer
- clarity and positioning reviewer
- ethics, safety, or scope reviewer when relevant

Read `references/pre_submission_review_simulation.md` and `references/local_reference_library/reviewer_question_bank.md` when simulating likely questions.

### 4. Build A Concern Ledger

Split reviews into atomic issues. Each issue gets:

- `issue_id`
- reviewer summary
- quoted or paraphrased concern
- concern category
- severity: `blocking`, `major`, `medium`, `minor`
- decision impact
- evidence currently available
- minimum hard fix
- risky reply pattern to avoid
- no-new-experiment repair if possible

### 5. Classify The Concern

Use one primary category:

- novelty / incrementality
- baseline fairness
- experimental coverage
- ablation / mechanism
- statistical strength
- efficiency / cost
- reproducibility
- scope / claim mismatch
- architecture / framework coherence
- construct definition
- logical completeness
- causal or mechanism gap
- writing / clarity
- theory / proof gap
- ethics / privacy / safety

Read `references/concern_taxonomy.md` when detailed category handling is needed.
Read `references/local_reference_library/README.md` when the user asks for experience distilled from prior public reviews or wants examples of common response patterns.

### 6. Run Standalone Subtle Logic Audit

Always output a separate subtle logic audit for manuscript-based review. Do not hide these issues inside generic weaknesses.

Check:

- claim-evidence mismatch
- definition drift
- causal chain gaps
- proxy metric substitution
- hidden resource assumptions
- baseline setting mismatch
- ablation necessity vs sufficiency
- architecture component redundancy
- scope inflation
- limitation neutralization

Read `references/pre_submission_review_simulation.md` for the audit format.

### 7. Choose The Minimum Hard Fix

Choose the cheapest honest action in this order:

1. Reuse existing evidence already in the paper or appendix.
2. Add analysis from existing logs, checkpoints, tables, or predictions.
3. Add one targeted experiment on a representative setting.
4. Add a compact table, diagnostic plot, or derivation.
5. Narrow the claim in abstract, introduction, conclusion, and limitation.
6. Mark as future work only if it does not support the current main claim.

Never let a reply stop at politeness, clarification, or "future work" if the concern attacks the main claim.

When the user requests no new experiments, skip experiment recommendations in the main plan and instead prioritize:

- claim narrowing
- contribution reframing
- related-work contrast table
- mechanism explanation from existing components
- exact wording changes
- limitation strengthening
- appendix organization
- figure/table caption edits
- moving existing evidence earlier

Still flag any issue that truly cannot be fixed without evidence as `residual risk`.

When the user requests zero new materials (no experiments, no analysis tables, no diagnostic plots, no new appendix evidence, no extra quantitative analysis), keep two layers:

1. `Default text-only path`: the safest plan that follows the user's constraint.
2. `Optional stronger fix`: repairs that would be stronger but require experiments, analysis tables, diagnostic plots, appendix evidence, or extra quantitative analysis.

Do not delete previous revision-suggestion columns such as `No-new-experiment repair`, `Minimal revision`, `Suggested manuscript edit`, or `Residual risk`. Preserve them and add feasibility labels such as `text_only`, `needs_existing_evidence_only`, `needs_new_analysis_table`, `needs_new_diagnostic`, or `needs_new_experiment`.

The default text-only path may use:

- exact sentence rewrites
- claim narrowing across abstract, introduction, conclusion, and limitations
- contribution reframing
- scope and assumption wording
- limitation-as-boundary wording
- prose-level related-work contrast using already cited work only
- caption or paragraph clarification without adding new data
- moving existing evidence or existing caveats earlier
- replacing causal language with evidence-tier language such as `supports`, `is consistent with`, or `we interpret`

In zero-new-material mode, do not imply the concern is fully solved when it attacks missing evidence. State the residual risk plainly, offer the safest wording, and leave stronger fixes visible as optional choices. Read `references/response_templates.md` for `Text-Only Minimal Revision` templates.

### 8. Draft The Response

For each issue, use this structure:

1. Acknowledge the exact concern.
2. State the decision-critical point in one sentence.
3. Give evidence or the exact claim narrowing.
4. Name where the paper changes.
5. State the remaining boundary without over-apologizing.

Read `references/response_templates.md` for bilingual templates.
Read `references/firm_response_strategy.md` when the user wants a strong defense without over-conceding, or when the paper should be revised proactively to make likely reviewer attacks less damaging.

### 9. Audit For Risky Patterns

Flag and repair:

- camera-ready promise without current evidence
- clarification-only response to an evidence concern
- out-of-scope answer while the paper claim is broad
- future-work deferral for a main-claim gap
- "orthogonal/complementary" answer without independence evidence
- fairness defense without a fair substitute comparison
- limitation language that is not synchronized with title, abstract, conclusion
- strong defense that does not cite evidence, setting boundaries, fairness constraints, or exact clarification
- writing-stage "defense" that hides limitations instead of turning them into explicit boundary conditions

### 10. Produce The Final Package

For actual reviews, output:

1. `Concern Ledger`
2. `Minimum Hard-Fix Plan`
3. `Defense Posture`
4. `Draft Rebuttal`
5. `Paper Edit Checklist`
6. `Residual Risk`

For pre-submission simulation, output:

1. `Predicted Reviewer Questions`
2. `Claim-Support Matrix`
3. `Novelty / Incrementality Audit`
4. `Architecture And Logic Audit`
5. `Standalone Subtle Logic Flaw Audit`
6. `No-New-Experiment Revision Plan`
7. `Residual Risk`

For `Text-only minimal revision`, keep the modification-suggestion columns and add a choice/feasibility column. Report tables are allowed; do not ask the paper itself to add analysis tables unless the user chooses that stronger option. Use these sections:

1. `What Can Be Fixed By Wording Alone`
2. `Exact Replacement Sentences`
3. `Rebuttal-Safe Phrases`
4. `Claims That Must Be Narrowed`
5. `Optional Stronger Fixes To Choose From`
6. `Residual Risks That Wording Cannot Remove`

For `One-PDF Complete Report`, output one self-contained Markdown report with these sections:

1. `Executive Summary`
2. `Paper Claim And Evidence Boundary`
3. `Likely Reviewer Profiles`
4. `Predicted Reviewer Questions`
5. `Claim-Support Matrix`
6. `Novelty / Incrementality Audit`
7. `Architecture And Logic Audit`
8. `Standalone Subtle Logic Flaw Audit`
9. `No-New-Experiment Revision Plan`
10. `Firm Defense Writing Edits`
11. `Suggested Manuscript Edits`
12. `Likely Rebuttal Preparation`
13. `Residual Risk And What Cannot Be Fixed Without Evidence`

If the user requested Chinese, write the report in Chinese. Do not include absolute paths or source-identifying names in the report.

Keep drafts concise. A reviewer should be able to see what changed within the first two sentences of each answer.

## Response Quality Bar

A strong response usually has at least one of:

- a number
- a table or figure reference
- a proof or derivation step
- an exact revised sentence
- a narrowed claim
- a limitation placed in the paper, not only in the reply

A weak response often has only:

- thanks
- explanation of intention
- "we clarify"
- "we will add"
- "future work"
- "out of scope"

The weak phrases can be used, but only when attached to hard evidence or synchronized paper edits.
