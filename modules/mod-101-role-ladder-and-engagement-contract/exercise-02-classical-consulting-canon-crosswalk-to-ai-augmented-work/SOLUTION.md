# Exercise 02 — Classical Consulting Canon Crosswalk to AI-Augmented Work — Solution

> Reference solution for `mod-101-role-ladder-and-engagement-contract/exercise-02-classical-consulting-canon-crosswalk-to-ai-augmented-work`.
>
> This is a **design exercise**. The learner's deliverable is a one-page crosswalk table plus short rationales; grade on the quality of the "where AI helps / where AI fails / human control point" triple, not on table length.

---

## 1. Solution overview

The exercise asks the learner to take the techniques that the modern consulting discipline runs on — issue trees, MECE, hypothesis-driven, SCQA, the pyramid principle, driver trees, interview craft, synthesis, exhibit craft, change management — and for each one, write down four things in one row:

1. **What the classical practice is for** — the problem it was invented to solve.
2. **Where an AI copilot genuinely helps** — the specific sub-step that compresses.
3. **Where AI fails at it** — the specific failure mode the practitioner has to catch.
4. **The human control point** — the one checkpoint in the workflow where a human has to be present with eyes on the artifact for the output to be safe to ship.

The goal is not to decide whether AI "replaces" each technique. The goal is to show that each technique has an *anatomy*, and that the AI-augmentation question has a different answer for each sub-step within the anatomy. A learner who returns "AI helps with issue trees" has not done the exercise. A learner who returns "AI helps draft candidate branches but misses the mutual-exclusivity check, which the human verifies by re-walking the tree" has.

The crosswalk is also a prerequisite for the deferral contract from `exercise-01`: Section A of that contract (what the AI is permitted to do unsupervised) is derived from the "where AI genuinely helps" column here; Section B (what needs human review) is derived from the "human control point" column; Section C (hard limits) is derived from the "where AI fails" column where the failure is unreviewable.

---

## 2. Worked answer

### 2.1 The crosswalk table

Each row names one classical technique, what it is for, the AI-helpful sub-step, the AI-failing sub-step, the human control point, and a provenance rule. The reference answer below has 12 rows; a learner submission with 8–12 rows is in range.

| # | Classical technique | What it is for | Where AI helps | Where AI fails | Human control point | Provenance rule |
|---|---|---|---|---|---|---|
| 1 | **Minto pyramid / SCQA storyline** | Making an answer land: situation → complication → question → answer, with supporting arguments beneath | Drafting a first-pass SCQA from a brief; rewriting prose to the storyline | Producing confident-sounding storylines whose supporting arguments don't actually support the answer, or that bury disconfirming evidence | Author re-reads the storyline alone, out loud, with the brief covered; if the answer is a surprise, the pyramid is wrong | AI draft of storyline is annotated with which inputs produced it |
| 2 | **MECE decomposition** | Making a problem space exhaustive and non-overlapping before analysing it | Generating candidate dimensions; proposing cuts the human would miss | Producing decompositions that read as MECE but overlap on edge cases, or miss a category because it is absent from the training data | Human walks each cut and asks "where would X go?" for three concrete edge cases | Each cut is annotated with the three edge-case probes used |
| 3 | **Issue tree** | Breaking a question into sub-questions that are individually answerable | Generating candidate branches fast, including branches the author didn't think of | Growing trees that are deep but not disjoint; hallucinating sub-issues that don't bind to the root question | Human prunes against the root question: "if this branch were answered, would it change the root answer?" If no, cut it | Pruned branches recorded with a one-line reason |
| 4 | **Hypothesis-driven consulting** | Starting from a candidate answer and designing work to falsify it | Drafting disconfirming-evidence prompts; listing what evidence would change the hypothesis | Confirmation bias at scale — generating evidence for whichever side the prompt leans toward | Human explicitly runs a "what would it take to disconfirm this?" pass before accepting any supporting evidence | The disconfirm-prompt and its result are logged, not just the confirming pass |
| 5 | **Driver tree / P&L decomposition** | Linking a top-line outcome to levers the client can actually pull | Generating candidate drivers and the arithmetic plumbing between levels | Inventing drivers or coefficients that don't exist in the client's accounting or ops reality | Human validates each leaf-node driver against at least one client-sourced number before the tree is shown externally | Each leaf has a cited source; AI-only estimates are flagged `AI-inferred` and excluded from exec summaries |
| 6 | **Market sizing (top-down / bottom-up)** | Bounding an opportunity with two independent constructions that should converge | Drafting both the top-down and bottom-up skeletons; suggesting proxies when data is missing | Confidently generating absolute numbers (TAM, growth rates) from parametric memory with no source | Human sources each anchor number; the "AI estimate" is never the anchor | Every number carries a source; "AI estimate" is a flag, not a source |
| 7 | **Interview craft** | Getting the stakeholder's real model of the problem, not their public line | Drafting a question ladder; generating probes for predicted stakeholder types | Running the interview itself; reading affect; knowing when to stop a question; keeping a confidence | Human runs the interview. AI is pre-interview and post-interview, never during | Interview notes name the human interviewer; AI contributions are to prep and synthesis, labelled as such |
| 8 | **Qualitative synthesis / thematic coding** | Turning many interview notes into a defensible story about what was heard | Proposing candidate themes across notes; surfacing outliers | Fabricating quotes; attributing statements to the wrong interviewee; smoothing out inconvenient outliers | Human traces every quoted statement back to the specific note and interviewee before it appears in an exhibit | Theme claim → note ID → line-level trace |
| 9 | **Deliverable craft / exhibit design** | Making one page tell one truth without decoration | Drafting exhibit variants; proposing titles and key messages | Writing "tufte-ier than thou" prose that over-compresses, drops caveats, or asserts findings the exhibit does not actually show | Human re-reads the exhibit title alone and asks "does the chart actually show this?" If not, the title is the lie | Each exhibit carries a one-line source note; the title is written last, after the chart is locked |
| 10 | **Workshop / facilitation design** | Getting a room from diverse priors to a shared next step in a fixed time | Drafting agendas, pre-reads, break-out prompts, synthesis templates | Generating facilitation moves that assume consensus that isn't there; soft-landing on a conclusion the room did not actually reach | Human facilitator runs the room; AI drafts the pre-read and the post-read, not the moments-of-truth | Agenda names which materials were AI-drafted; post-workshop synthesis cites which notes drove each takeaway |
| 11 | **Change management / adoption** | Moving an organisation from the current operating model to the target one | Drafting stakeholder maps, comms plans, training material skeletons | Hallucinating organisational dynamics, named stakeholders, or incident history that didn't happen | Human validates the stakeholder map with a client counterpart before the comms plan is drafted on top of it | Each stakeholder on the map has a named internal reviewer |
| 12 | **Honest uncertainty / risk framing** | Telling the client what the team does not know, in a way they can act on | Drafting risk registers; proposing unknowns the author didn't list | Producing risk registers whose categories feel comprehensive but are the model's default taxonomy, not the engagement's actual risk surface | Human cross-reads the register against the engagement's own incident and near-miss log; what isn't seen in the log that should be? | Each risk has a trigger, an owner, and an evidence pointer; AI-only risks are flagged |

### 2.2 Short rationales (one per row)

The crosswalk is only as good as its rationales. Below is one short, defensible rationale per row — the kind a learner should be able to write in two or three sentences for each of their own rows.

1. **Minto pyramid / SCQA.** The classical artifact is a tree of claims; AI is good at generating tree-shaped text. The failure mode is coherence-without-correctness: the pyramid reads well even when the arguments don't entail the claim. The control is the covered-brief read-aloud — if the answer surprises you, the pyramid is wrong.
2. **MECE.** AI gives you more candidate cuts than you would generate alone, which raises the MECE bar; but AI will produce cuts that look MECE and aren't. Three concrete edge-case probes per cut is the cheapest control that catches the common failure.
3. **Issue tree.** The value of an issue tree is pruning, not growth. AI is helpful for growth; pruning is where the consultant earns their keep, and must stay human.
4. **Hypothesis-driven.** The hypothesis-driven method is anti-confirmation-bias by construction. A copilot defaults to confirmation. The disconfirm pass has to be run deliberately or it does not happen.
5. **Driver tree.** The tree's plumbing is mechanical; the tree's leaves are empirical. AI is good at the plumbing and dangerous at the leaves. The rule: no leaf lands in the exec summary without a client-sourced number.
6. **Market sizing.** Two independent constructions is the discipline. AI can draft both skeletons, but the anchor numbers must be sourced, or the "two constructions converge" discipline is a show.
7. **Interview craft.** Nothing in the current copilot stack runs the live interview well. Keep the human in the room; keep the AI in prep and in post-synthesis.
8. **Qualitative synthesis.** The failure that embarrasses a firm is a fabricated quote. The control is quote-to-note-to-interviewee trace. If the trace cannot be reproduced by a teammate, the quote does not ship.
9. **Exhibit craft.** The title is where the lie lives. Writing the title last — after the chart, after the caveat — is the rule.
10. **Workshop design.** The room is where consensus is actually made or faked. A copilot cannot tell the difference between "the room agreed" and "the room went quiet"; the human facilitator has to.
11. **Change management.** The stakeholder map is the foundation of everything downstream in a change engagement. A hallucinated stakeholder cascades. Named internal reviewer per row is the cheapest defence.
12. **Honest uncertainty.** A copilot produces a plausible risk register, which is a dangerous object: it feels thorough and is category-default. The engagement's own incident log is the only surface that reveals the engagement's actual risks.

### 2.3 How the crosswalk feeds the deferral contract

The crosswalk is not an exam answer; it is the input to the governance artifact in `exercise-01`:

- Rows where "where AI helps" is *drafting* and "where AI fails" is *review-catchable* → go into Section A of the deferral contract (standing authorization, outputs stay internal).
- Rows where "where AI helps" is real but "where AI fails" is *client-visible* → go into Section B (AI drafts, human reviews before external use).
- Rows where "where AI fails" is *unreviewable at engagement speed* (live interview, workshop moments-of-truth, compliance-text paraphrase) → go into Section C (hard limits).

Learners should annotate each row of their own crosswalk with `A`, `B`, or `C` to make this wiring explicit.

---

## Implementation

The reference crosswalk in §2.1 is a worked example; the learner's implementation is their own one-page table on their own engagement's canon. Concretely:

1. **Start from the paired learning module, not from §2.1.** List the 8–12 classical techniques the learner's own module covers. Do not copy the 12 rows above verbatim; copying defeats the purpose of the exercise, which is to force contact with each technique's anatomy.
2. **Write "what it is for" first for every row.** Resist the urge to jump to "where AI helps." A row whose "what it is for" column is weak will produce a fake AI-fit analysis on top of it.
3. **Fill "where AI helps" at sub-step granularity.** The passing form is a sentence that could be a prompt or a prompt category: *"generates candidate branches the author didn't think of"*, not *"issue trees"*. If the cell reads as a feature name, rewrite it.
4. **Fill "where AI fails" against the same sub-step.** The failure mode must be specific to this technique. If every row's failure column says "hallucinates," the crosswalk has not done its work.
5. **Name the human control point as a verifiable action.** The control is a thing a human does with an artifact or a probe, not a role title. "A human reviews" fails the exercise; "author re-reads the storyline out loud with the brief covered" passes.
6. **Write the provenance rule as something runnable on every engagement.** "Keep records" is not a rule. "Quote → note ID → line-level trace" is.
7. **Annotate each row A, B, or C.** This is the forcing function that wires the crosswalk into the `exercise-01` deferral contract. Any row whose A/B/C annotation contradicts its "where AI fails" column (e.g., tagged A despite an unreviewable failure mode) is a correction that improves both artifacts at once.
8. **Hand the crosswalk to the engagement team.** The artifact is a team document, not a personal note. The team reads it in the Week 2 internal check-in (see `exercise-03`), and any disagreement becomes a row-level amendment.

A learner implementation is ready to use when steps 1–8 have been completed and the resulting one-page table is pinned in the engagement folder next to the signed deferral contract.

---

## 3. Validation steps

Check the learner's submission against these:

1. **Row count.** 8–12 rows. Fewer than 8 and the learner has not covered the canon; more than 12 and rows start repeating each other at the sub-step level.
2. **Four-column discipline.** Every row has all four columns filled (what it is for / where AI helps / where AI fails / human control point). An empty "where AI fails" column is the most common grading flag and almost always wrong.
3. **Specificity test for "where AI helps".** Column contents are sub-steps, not restatements. "Helps with issue trees" fails; "generates candidate branches the author didn't think of" passes.
4. **Specificity test for "where AI fails".** Column names a *failure mode*, not a hedge. "Can be wrong" fails; "grows deep trees that are not disjoint" passes.
5. **Specificity test for "human control point".** The control is a verifiable action with a named artifact or probe, not a role. "A human reviews" fails; "author re-reads the storyline out loud with the brief covered" passes.
6. **A/B/C annotation.** Each row is tagged A, B, or C as in §2.3. A row tagged A whose failure mode is unreviewable is a flag.
7. **Provenance column.** The provenance rule is specific and cheap enough to actually run on every engagement. "Keep records" fails; "quote → note ID → line-level trace" passes.
8. **Coverage.** The 12 reference-solution techniques span (a) problem structuring, (b) quantitative analysis, (c) qualitative work, (d) deliverables, (e) facilitation, (f) adoption, and (g) risk. A learner submission that is 80% problem structuring and 20% nothing else is lopsided.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 10+/16 with no zero in dimensions 2, 3, or 7.

| # | Dimension | 0 = absent | 1 = present but shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Coverage breadth** | Fewer than 6 rows, or all rows in one bucket | 6–7 rows across 2–3 buckets | 8–12 rows spanning problem structuring, analysis, qual, deliverables, facilitation, adoption, risk |
| 2 | **"Where AI helps" specificity** | Restates the technique name | Mentions a verb ("drafts", "summarises") | Names a sub-step at the granularity of a prompt |
| 3 | **"Where AI fails" specificity** | Empty or "sometimes wrong" | Names a generic risk ("hallucinates") | Names the failure mode specific to this technique |
| 4 | **Human control point** | Not identified | A role is named | A verifiable action is named, with the artifact or probe used |
| 5 | **Provenance rule** | None | Mentions a record | Cheap, specific, engagement-runnable rule |
| 6 | **A/B/C annotation** | Missing | Present but not derived from the row | Each annotation is defensible against the row's own "where AI fails" column |
| 7 | **Feeds the deferral contract** | No linkage to `exercise-01` | Mentions the linkage | Specific — can name at least two rows that go to Section A vs Section B vs Section C and why |
| 8 | **Honesty** | Overclaims AI capability on >2 rows | Overclaims on 1 row | No overclaims — every "where AI helps" cell is matched by a credible "where AI fails" cell |

Score template:

```
Coverage breadth                /2
"Where AI helps" specificity    /2
"Where AI fails" specificity    /2
Human control point             /2
Provenance rule                 /2
A/B/C annotation                /2
Feeds the deferral contract     /2
Honesty                         /2
                               ────
Total                           /16
```

---

## 5. Common mistakes

- **Treating the crosswalk as marketing.** Writing only "where AI helps" and skipping "where AI fails". This is the single most common failure mode. The exercise is a crosswalk, not a pitch deck.
- **Generic failure modes.** "AI can hallucinate" in every row of the failure column. The craft of the exercise is naming the failure mode *specific to the technique*. Hallucination in an issue tree looks different from hallucination in a driver tree.
- **Role-named controls.** "A senior consultant reviews" is not a control; it is a reporting line. The control is the thing the senior consultant does to review.
- **Over-specific firm jargon.** Writing the whole crosswalk in one firm's internal taxonomy makes it unusable as a crosswalk. Use the canonical names (SCQA, MECE, driver tree) so the artifact is portable.
- **Skipping facilitation / change / risk.** Submissions that cover only problem structuring are a partial crosswalk. The canon is wider than analytics.
- **No linkage to `exercise-01`.** Submitting the crosswalk as an orphan artifact. The A/B/C annotation is the forcing function that makes the crosswalk operational.
- **Treating the human control point as review of the AI output only.** For some techniques (interview craft, workshop moments-of-truth) the human control is that a human runs the step, not reviews it. The control-point column must be allowed to say "the human runs this step" where that is the honest answer.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0)** — provides the governance grammar for the A/B/C tagging. `MAP-3` (context), `MEASURE-2` (trustworthiness characteristics, including accuracy and reliability), and `MANAGE-1` (risk response) each map to one column of the crosswalk. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — where the engagement touches ML systems directly (not just AI copilots), the "where AI fails" column should reference the applicable OWASP ML risks. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — adversarial-ML tactics taxonomy relevant to rows 11 (change management involving ML systems) and 12 (honest uncertainty / risk framing). <https://atlas.mitre.org/>

Items the learner is expected to supply from their own study of the consulting canon (and which this reference solution deliberately does not cite to a specific out-of-copyright source, because the learner's module material is the authoritative local source):

- Canonical definitions of SCQA, Minto pyramid, MECE, issue tree, driver tree, hypothesis-driven consulting.
- Interview craft and qualitative synthesis technique as taught in the paired learning module.
- Exhibit-craft heuristics as taught in `mod-106`.

If the learner wants to cite specific primary sources for the classical canon (e.g., "The Pyramid Principle", "The McKinsey Way"), those citations should come from the paired learning module rather than from this reference solution, which deliberately does not name specific editions or page numbers.
