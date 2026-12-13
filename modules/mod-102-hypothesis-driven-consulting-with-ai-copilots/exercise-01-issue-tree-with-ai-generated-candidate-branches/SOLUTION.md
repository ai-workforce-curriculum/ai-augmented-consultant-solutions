# Exercise 01 — Issue Tree with AI-Generated Candidate Branches — Solution

> Reference solution for `mod-102-hypothesis-driven-consulting-with-ai-copilots/exercise-01-issue-tree-with-ai-generated-candidate-branches`.
>
> This is a **design exercise**. The learner's deliverable is an issue tree (diagram or indented outline) plus a short written rationale for what was kept, dropped, or merged from the AI's raw candidate list. Grade on the honesty of the MECE pruning and the quality of the root question, not on breadth.

---

## 1. Solution overview

The issue tree is the oldest unit of hypothesis-driven consulting work. It decomposes a top-level question into a mutually-exclusive-collectively-exhaustive (MECE) set of sub-questions, then recurses until the leaves are testable. The classical risk is **human tunnel vision at the top of the tree** — the first two or three branches a consultant reaches for anchor the whole engagement.

AI co-pilots change the economics of one step in that workflow, and only one: **enumerating candidate branches at each level**. A copilot can cheaply produce twenty candidate causes for a margin decline, or thirty candidate levers on customer churn, in the time a human writes one. The AI is good at *recall over the space*. The AI is bad at:

- **Framing the root question.** The root question is a judgement call grounded in the sponsor's actual decision; the model has no access to that context.
- **MECE pruning.** Overlap and gaps across candidate branches require a person who can see the engagement's data room.
- **Branch pruning by relevance.** "What matters to this client in this quarter" is a client-specific prior the model does not hold.

The worked example in §2 therefore has three moves, in order:

1. **Human writes the root question.** (The AI does not touch this step.)
2. **AI expands candidate branches.** Human runs a structured prompt and takes the raw list as unfiltered working material.
3. **Human prunes to MECE.** Human merges duplicates, resolves overlaps, closes gaps, drops branches that are off-strategy for this engagement, and promotes any branch that turns out to be more important than originally framed.

The output artifact is a **pruned issue tree with provenance annotations** — every branch is marked `[human]`, `[ai-raw]`, `[ai-merged]`, or `[ai-dropped]` so a reviewer can see what the model contributed and what the consultant did with it.

This provenance pattern is consistent with the **NIST AI Risk Management Framework**'s `MEASURE` function, which asks that AI contributions to a work product be traceable and auditable. See the References section.

---

## 2. Worked answer

### 2.1 Root question (human-written)

For the worked example, use the following root question. The learner will substitute their own engagement's root question; the point is the shape.

> **Why has [Client]'s gross margin in [product line] declined meaningfully over the last [N] quarters, and which levers, pulled before [decision date], can restore at least [target] of the lost margin without eroding [competitive position / regulatory posture / strategic account relationships]?**

Three deliberate design choices in the root question, each of which the learner's own version should preserve:

- **Causal and prescriptive in one sentence.** "Why has it declined" is diagnostic; "which levers can restore it" is prescriptive. A root question that is only diagnostic ends in a report the sponsor cannot act on; a root question that is only prescriptive ships recommendations with no causal foundation.
- **A time box.** "Before [decision date]" is what lets you drop branches later. Without a time box, nothing is ever out of scope.
- **A named constraint.** "Without eroding [competitive position / regulatory posture / strategic account relationships]" is the guardrail that makes some otherwise-attractive branches off-strategy. Without it, the tree sprawls.

The learner's root question is graded in §4 on whether all three of these features are present. "Why is margin down?" alone is a fail.

### 2.2 AI candidate-branch expansion (prompt and raw output)

The structured prompt below is written so the AI's output is *useful as working material*, not persuasive as an answer. The four prompt moves that matter:

- Ask for **more candidates than you will keep.** Breadth is cheap; filtering is the human's job.
- Ask for **candidates grouped by a named taxonomy** (price / volume / mix / cost-to-serve) rather than a free-form list. This makes MECE pruning faster.
- Ask the model to **mark each candidate with the evidence it would want to see** before the candidate is worth testing. This surfaces branches that are internally untestable with the engagement's data room, so the human can drop them early.
- Explicitly **ask for the awkward branches** the model would be inclined to soften (customer-side, sales-side, product-side), not only the ones where the data is cleanest.

```
SYSTEM
You are generating candidate branches for an issue tree for a consulting
engagement. Your output goes into a working file; it will be MECE-pruned
by a human. Do not try to pre-rank, pre-filter, or pre-conclude. Breadth
beats confidence here.

USER
Root question:
  [paste the root question from §2.1 verbatim]

Taxonomy to use for the first level of the tree:
  1. Price realisation
  2. Volume mix
  3. Product / service mix
  4. Cost-to-serve (unit variable)
  5. Cost-to-serve (period / allocation)
  6. Channel / go-to-market
  7. Customer segment behaviour
  8. Competitive or substitution pressure
  9. Macro / input-cost shocks
 10. Measurement / accounting artefacts
    (classification changes, period cutoffs, FX, reclassifications)

Task:
For each of the ten first-level branches, propose 3–6 second-level
candidate sub-branches. For each sub-branch produce one row:

  [branch id] | [one-line hypothesis, falsifiable] |
    [data or signal that would test it] |
    [confidence this applies to the described engagement: low / unknown]

Rules:
  - Never write "high" in the confidence column. You do not know enough
    to say "high." If you are tempted to, mark it "unknown" and explain
    what evidence would move it off "unknown."
  - Include at least two candidates per branch that are awkward for the
    client (sales incentives misaligned, pricing waterfall leaks,
    product mix eroding by design, a segment that is no longer a fit).
  - Mark any candidate you cannot test with publicly available
    information as `needs-internal-data`.
  - Do not invent client-specific numbers. Use `[needs-data]` placeholders
    wherever a specific figure would normally appear.
```

A representative slice of the raw AI output, abbreviated to the first three first-level branches so the pruning step in §2.3 stays legible. The full output is roughly 50 rows; the exercise does not require more than the first level expanded this way.

```
1. PRICE REALISATION
1.1 | List prices are up but pocket price is flat due to discount creep | discount-to-list distribution over [N] quarters | unknown
1.2 | Contractual rebates have grown faster than revenue              | rebate accrual / revenue ratio                 | unknown
1.3 | Price increases announced were partially rolled back on key accounts | strategic account file, exception log    | unknown — needs-internal-data
1.4 | Freight / surcharge recovery lags input cost increases          | surcharge policy vs. actual passthrough        | unknown
1.5 | Sales reps are approving pricing exceptions outside policy      | exception log vs. policy ladder                | unknown — needs-internal-data

2. VOLUME MIX
2.1 | Volume is flat in units but down in margin-weighted units       | mix-adjusted volume index                      | unknown
2.2 | Top-decile accounts shifted to lower-margin SKUs within the line| SKU-level volume per top account               | unknown — needs-internal-data
2.3 | A single large account's volume dropped and dragged the line    | account concentration analysis                 | unknown
2.4 | Promotional volume has crowded out full-price volume            | promo / full-price mix per period              | unknown

3. PRODUCT / SERVICE MIX
3.1 | Newer SKUs in the line carry structurally lower gross margin    | SKU margin table weighted by period volume     | unknown
3.2 | A high-margin SKU was discontinued or back-ordered              | SKU lifecycle events in the period             | unknown
3.3 | A bundle discount cannibalised a standalone high-margin SKU     | bundle attach and standalone volume comparison | unknown

… [branches 4–10 generated identically; abbreviated here]
```

Several patterns in the raw output deserve explicit naming, because the learner's AI output will show the same patterns and the exercise is about learning to spot them:

- **Branches 1.3, 1.5, 2.2 are marked `needs-internal-data`.** The model is correctly refusing to answer a question it cannot test from parametric memory. A learner whose AI output never emits `needs-internal-data` is prompting too softly.
- **Branches 2.1 and 3.1 overlap.** Both describe "lower-margin volume replaced higher-margin volume." At the pruning step, one of them has to move or the two have to merge. This is the model's fault, and it is fine. The breadth is what the model is for; the MECE discipline is what the human is for.
- **Branch 10 (measurement / accounting artefacts) is a standing branch.** It is included in the taxonomy because real margin declines are sometimes not margin declines at all — they are classification changes or period cut-off artefacts. A learner whose taxonomy does not include a "measurement artefact" branch is missing a load-bearing category.

### 2.3 Human-pruned MECE tree

The human now does three passes over the raw candidate list. The passes are separable; keep them separate so the reviewer can see each move.

**Pass 1 — Merge overlaps.** 2.1 and 3.1 both describe margin-weighted volume slipping. Merge them under 3 (product / service mix) and leave a cross-reference from branch 2. Result: 2.1 becomes "see 3.1."

**Pass 2 — Drop out-of-scope.** Branches whose evidence requires data not in the engagement's data room are not necessarily dropped; they are *deferred* with a named data request. Branches whose evidence requires data the client has refused to share are dropped outright and noted in an "excluded branches" log, because someone will ask later why they were not considered.

**Pass 3 — Promote and prune.** Branches that the engagement's recent conversations have already surfaced (e.g., pricing waterfall leaks discussed at kickoff) are promoted. Branches that duplicate material already covered in a prior work-stream are pruned with a cross-reference to that work-stream's leaf.

The resulting pruned tree, with provenance annotations in square brackets at the end of each line:

```
Root: Why has [Client]'s gross margin in [product line] declined meaningfully
      over [N] quarters, and which levers can restore ≥[target] before
      [decision date] without eroding [constraint]?
                                                                    [human]
├── 1. Price realisation                                            [ai-raw]
│   ├── 1.1 Discount creep is widening the list-to-pocket gap       [ai-raw]
│   ├── 1.2 Rebate accruals outpacing revenue growth                [ai-raw]
│   ├── 1.3 Pricing exceptions outside policy on strategic accounts [ai-raw; promoted — flagged in kickoff]
│   └── 1.4 Surcharge pass-through lags input costs                 [ai-raw]
│
├── 2. Volume & mix  (merged with original branch 3)                [ai-merged]
│   ├── 2.1 Mix shift toward structurally lower-margin SKUs         [ai-merged; absorbs raw 2.1 and 3.1]
│   ├── 2.2 Top-account SKU down-shift                              [ai-raw; deferred — needs internal data pull]
│   └── 2.3 Promotional volume crowding out full-price volume       [ai-raw]
│
├── 3. (merged into 2)                                              [ai-merged]
│
├── 4. Cost-to-serve — unit variable                                [ai-raw]
│   ├── 4.1 Input-cost increases beyond pass-through                [ai-raw]
│   ├── 4.2 Yield / scrap drift on named SKUs                       [ai-raw]
│   └── 4.3 Logistics / handling unit cost drift                    [ai-raw]
│
├── 5. Cost-to-serve — period / allocation                          [ai-raw]
│   ├── 5.1 Overhead allocation base change in-period               [ai-raw; retained because branch 10 depends on it]
│   └── 5.2 Capacity under-absorption on named lines                [ai-raw]
│
├── 6. Channel / go-to-market                                       [ai-raw]
│   ├── 6.1 Channel mix shift toward lower-margin channel           [ai-raw]
│   └── 6.2 Reseller / distributor margin ladder changes            [ai-raw]
│
├── 7. Customer segment behaviour                                   [ai-raw]
│   └── 7.1 Segment-level shift from premium to value SKUs          [ai-raw]
│
├── 8. Competitive or substitution pressure                         [ai-raw; deferred — covered in parallel market-sizing work-stream, cross-ref there]
│
├── 9. Macro / input-cost shocks                                    [ai-raw; narrowed to the two input materials in scope for this product line]
│
├── 10. Measurement / accounting artefacts                          [ai-raw; standing branch — never drop]
│   ├── 10.1 Classification change moved SKUs into or out of the line        [ai-raw]
│   ├── 10.2 Period cut-off / revenue-recognition timing             [ai-raw]
│   ├── 10.3 FX translation of a dollarised input cost               [ai-raw]
│   └── 10.4 Allocation base change inside the P&L                   [ai-raw; links to 5.1]
│
└── EXCLUDED BRANCHES — logged for the review deck
    ├── (dropped) 1.5 — pricing exceptions, sales-rep authority limit:
    │   duplicated 1.3; merged into 1.3 rather than tracked separately.
    ├── (dropped) 2.2 subtree expansions requiring per-account SKU data
    │   the client declined to share beyond top-5 accounts. Logged with
    │   data request tag [DR-14].
    └── (deferred) 8.x competitive branches, covered under work-stream M.
```

A Mermaid rendering of the first three levels, for learners who prefer a diagram file:

```mermaid
flowchart TB
    Root[Root question<br/>Margin decline — causes & levers]
    B1[1. Price realisation]
    B2[2. Volume & mix]
    B4[4. Cost-to-serve: variable]
    B5[5. Cost-to-serve: period]
    B6[6. Channel / GTM]
    B7[7. Customer behaviour]
    B8[8. Competitive pressure]
    B9[9. Macro shocks]
    B10[10. Measurement artefacts]

    Root --> B1 --> B1a[1.1 Discount creep]
    B1 --> B1b[1.2 Rebate accrual]
    B1 --> B1c[1.3 Policy exceptions]
    B1 --> B1d[1.4 Surcharge lag]

    Root --> B2 --> B2a[2.1 Mix toward low-margin SKUs]
    B2 --> B2b[2.2 Top-account SKU shift]
    B2 --> B2c[2.3 Promo cannibalisation]

    Root --> B4
    Root --> B5
    Root --> B6
    Root --> B7
    Root --> B8
    Root --> B9
    Root --> B10 --> B10a[10.1 Classification change]
    B10 --> B10b[10.2 Period cut-off]
    B10 --> B10c[10.3 FX translation]
    B10 --> B10d[10.4 Allocation base change]

    classDef promoted fill:#efe,stroke:#393,color:#000
    classDef deferred fill:#fee,stroke:#a33,color:#000
    classDef standing fill:#eef,stroke:#339,color:#000
    class B1c promoted
    class B8 deferred
    class B10 standing
    class B10a standing
    class B10b standing
    class B10c standing
    class B10d standing
```

### 2.4 Decision rationale

Four design choices deserve explicit defence because learners tend to get them wrong:

**Why the human writes the root question first, before any prompt.** The root question frames the entire tree. If the AI writes it, the model's default framing (often diagnostic-only, often without a time box, often without a constraint) propagates down through every branch. The human-first pattern enforces the sponsor-aware framing the model cannot provide.

**Why the first-level taxonomy is prescribed in the prompt, not discovered by the model.** A model asked to "generate branches" at the top level will produce an ad-hoc taxonomy that varies prompt to prompt and is hard to MECE-prune. A prescribed taxonomy (price / volume / mix / cost-to-serve / channel / customer / competitive / macro / measurement) is stable, defensible against a reviewer, and lets the model's output be compared across engagements. The specific ten-category taxonomy is a composite drawn from classical margin-bridge decomposition; the learner is expected to adapt it to their own practice (a SaaS engagement would substitute LTV / CAC / expansion / contraction / cost-to-serve, and so on).

**Why "measurement / accounting artefacts" is a standing branch.** It is the branch most often missing from learner outputs, and it is the branch whose absence embarrasses teams most often at readouts. An apparent margin decline that turns out to be a classification change is not a finding; it is a correction. A tree that cannot surface that correction is not fit for purpose. The branch is marked `[standing]` in the pruning rules — a learner who drops it loses points.

**Why provenance annotations are retained in the final tree, not just the drafts.** A reviewer who looks at the final tree needs to know, at a glance, which branches the human owned and which the AI contributed. A branch that collapses under cross-examination is less damaging if its provenance is visible than if the whole tree is signed off as "human work." The provenance pattern is consistent with the **NIST AI RMF** `MEASURE-2` guidance on traceability of AI-assisted outputs.

---

## Implementation

The learner implements the technique on their own engagement. Concretely:

1. **Write the root question by hand.** No AI assist. Include the three required features (causal + prescriptive, time box, named constraint). If any is missing, go back.
2. **Pick or adapt the first-level taxonomy.** Use §2.2's ten rows as a starting point if the engagement is a margin / P&L question. For a different question class (go-to-market, M&A thesis, operations throughput, policy rollout) write a parallel taxonomy from the practice canon; name the canonical source in a working note.
3. **Run the prompt in §2.2.** Paste the root question verbatim. Keep the rules section (no "high" confidence, awkward branches required, no invented numbers, `needs-internal-data` tag required).
4. **Save the raw output unedited** into the engagement folder as `issue-tree-raw-ai.md`. This is the provenance artifact; do not overwrite it during pruning.
5. **Prune in three passes: merge → drop/defer → promote.** Keep the passes separate; annotate what moved in which pass.
6. **Annotate every branch with provenance.** `[human]`, `[ai-raw]`, `[ai-merged]`, `[ai-dropped]`, `[promoted]`, `[deferred]`, or `[standing]`. A reviewer must be able to see the model's contribution without re-running the prompt.
7. **Log excluded branches.** The dropped / deferred branches go into an excluded-branches section at the bottom of the tree file, with the reason and the data request tag (if the drop was data-driven). Someone will ask why a branch was not considered; the excluded log is the answer.
8. **Submit root + pruned tree + raw AI output + excluded branches together.** Submitting only the pruned tree hides the provenance and defeats the exercise.

A learner implementation is ready to use when the engagement folder contains four files: `root-question.md`, `issue-tree-raw-ai.md`, `issue-tree-pruned.md` (with provenance annotations), and `excluded-branches.md`.

---

## 3. Validation steps

These checks apply to the learner's submission (their root question + their pruned tree + their raw AI output), not to this reference solution.

1. **Root question has three features.** Causal + prescriptive, time box, named constraint. A root question missing any of the three is a fail.
2. **Taxonomy is named and defensible.** The first-level branches follow a stated taxonomy (margin bridge, go-to-market, etc.), not an ad-hoc list. The taxonomy source is cited in a working note.
3. **Raw AI output is preserved.** The raw AI output is present in the submission unedited. Only the pruned tree should be re-ordered or re-worded.
4. **Provenance annotations are present on every branch.** Every branch carries a provenance tag. No unannotated branches.
5. **MECE check.** No two branches describe the same hypothesis. Every realistic cause of the root question's phenomenon is captured by at least one branch.
6. **Standing-branch check.** The measurement / accounting artefacts branch is present and expanded to at least two leaves. A tree that drops this branch is a fail even if the rest is strong.
7. **Deferred / excluded log is present.** Dropped branches are not silently removed; they appear in the excluded-branches log with a reason.
8. **Prompt-rule compliance.** The AI output contains no "high" confidence tags, no invented client-specific numbers, and at least two awkward branches. If it does not, the prompt was too soft and should be re-run.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 12+/18 with no single zero in dimensions 1, 4, 5, or 7.

| # | Dimension | 0 = absent | 1 = present but shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Root question quality** | Diagnostic only, no scope | Has 1–2 of {causal+prescriptive, time box, constraint} | Has all three features and ties to a named sponsor decision |
| 2 | **Prompt discipline** | Freeform "give me causes" prompt | Prompt names a taxonomy | Prompt names taxonomy + evidence column + forbids "high" confidence + requires awkward branches |
| 3 | **Taxonomy fit** | No taxonomy, ad-hoc branches | Reasonable but ad-hoc | Taxonomy named, source cited, adapted to engagement class |
| 4 | **MECE discipline** | Visible overlaps and gaps | Mostly MECE, one overlap | No unresolved overlaps, no visible gap, merge moves logged |
| 5 | **Provenance annotation** | None | Some branches annotated | Every branch annotated; raw AI output preserved separately |
| 6 | **Standing branches** | No measurement artefact branch | Present but shallow | Present and expanded, cross-references to allocation leaves |
| 7 | **Excluded-branches log** | None | Lists dropped branches without reason | Lists dropped + deferred, each with a reason and (if data-driven) a data request tag |
| 8 | **Awkward branches** | None included | One or two | At least two branches that challenge sponsor assumptions; marked as such |
| 9 | **Reviewer round-trip** | Reviewer cannot tell which branches came from AI | Reviewer can tell with effort | Reviewer can tell at a glance via provenance tags |

Score template:

```
Root question quality     /2
Prompt discipline         /2
Taxonomy fit              /2
MECE discipline           /2
Provenance annotation     /2
Standing branches         /2
Excluded-branches log     /2
Awkward branches          /2
Reviewer round-trip       /2
                         ────
Total                    /18
```

---

## 5. Common mistakes

- **AI writes the root question.** The root question is the sponsor-aware framing; delegating it to the model produces a diagnostic-only or scope-free tree. Always human-first on the root.
- **Taxonomy-free prompting.** Asking the model to "list causes" produces an ad-hoc taxonomy that varies run to run. Prescribe the taxonomy in the prompt.
- **Overwriting the raw AI output.** Learners edit the raw output in place during pruning, losing the provenance artifact. Save raw and pruned as separate files.
- **Dropping the measurement-artefact branch.** The "it's actually a classification change" branch is the one that most often catches an actual explanation at readout. Trees without it are brittle.
- **Pruning in one pass.** Merge, drop, and promote get collapsed into "edit the tree until it looks clean." The three passes stay separate so a reviewer can audit each.
- **Soft confidence labels.** Accepting the AI's "high confidence" tags on branches it cannot possibly have high confidence about. The prompt forbids "high"; the learner should enforce the rule.
- **Silently dropping branches.** Branches that are dropped need to appear in the excluded-branches log. Silent drops look like oversights at readout.
- **Deferred branches without a data request.** A branch deferred for lack of data needs a named data request. Otherwise "deferred" is indistinguishable from "forgotten."
- **Issue tree without leaves that are testable.** Every leaf should name the evidence that would test it. Leaves that are restatements of the branch above them do not advance the engagement.
- **Over-reliance on AI confidence inside the tree.** Branches where the AI expressed more certainty get more real estate; branches where it hedged get pruned. The model's confidence is not evidence; treat it as noise.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0)** — `MEASURE-2` guidance on traceability of AI-assisted outputs; provenance tagging in §2.3 and §2.4 is the engagement-level instantiation. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — relevant when a candidate branch touches an ML-based product line (e.g., a margin decline in an ML-powered SKU attributable to adversarial inputs or data drift). Not load-bearing for the general tree-building technique. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — threat framework to consult when branch 8 (competitive / substitution pressure) includes adversarial ML threats against the client's own ML stack. Not load-bearing for the general tree-building technique. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- The engagement's root question (sponsor-specific).
- The engagement's taxonomy of first-level branches, adapted from the generic ten-row margin-bridge taxonomy in §2.2 if the question class differs.
- The engagement's data room contents and the resulting defer / drop decisions in §2.3's excluded-branches log.

The classical issue-tree / MECE technique originates in the McKinsey canon and the Minto Pyramid Principle. This solution deliberately does not cite a specific paginated edition of either, to avoid misattribution; the technique as described is standard across published management-consulting primers and the learner is expected to cross-reference whatever canon their firm uses.
