# Exercise 03 — Hypothesis Pre-Wiring with Expected-Signal List — Solution

> Reference solution for `mod-102-hypothesis-driven-consulting-with-ai-copilots/exercise-03-hypothesis-pre-wiring-with-expected-signal-list`.
>
> This is a **design exercise**. The learner's deliverable is a pre-wired hypothesis card plus an expected-signal list, submitted *before* any analysis runs. Grade on whether the card could be used to reject the hypothesis, not on whether the hypothesis is ultimately correct.

---

## 1. Solution overview

Hypothesis-driven consulting lives or dies on one habit: **writing the expected answer down before the data lands**. Barbara Minto's version of this is the top-down answer. The scientific version is pre-registration. The engagement version is the **hypothesis card** — a short structured document that commits, in advance, to:

- what the hypothesis is, stated so it can be falsified
- what evidence would confirm it (expected signals)
- what evidence would reject it (disconfirming signals) and at what magnitude
- what the decision rule is when the data lands
- what the learner will *not* claim even if the data supports a weaker version of the hypothesis

The cost of pre-wiring is thirty minutes. The benefit is that the engagement cannot slide into **outcome-reasoning**: looking at the data, deciding what it means, and then retroactively claiming that was the question all along. AI copilots make outcome-reasoning cheaper and smoother, which is why the pre-wiring step gets more important when a copilot is in the loop, not less.

The AI's role in this exercise is bounded. The copilot is useful for:

- **Expanding the expected-signal list.** For every expected confirming signal the human writes, the AI generates three to five plausible disconfirming signals. This fights the human tendency to pre-wire asymmetrically (many ways to confirm, few ways to reject).
- **Stress-testing the decision rule.** The AI is prompted to play reviewer and find the data pattern that would leave the decision rule ambiguous.

The AI is *not* used for:

- writing the hypothesis itself (the sponsor's and the consultant's judgement call)
- weighting the signals (engagement-specific prior)
- adjudicating the decision rule when the data lands (that is the consultant's job on the live engagement)

The pre-wired hypothesis card is filed in the engagement folder with a timestamp *before* the corresponding analysis runs. The timestamp is load-bearing: a card dated after the data pull is a post-hoc rationalisation, not pre-wiring. This discipline is the engagement-level version of **NIST AI Risk Management Framework** `MANAGE-2.2` (pre-identification of decision criteria rather than ad-hoc evaluation under pressure). See References.

---

## 2. Worked answer

### 2.1 The hypothesis card (worked template)

The template below is filled with a worked example drawn from the same engagement context as exercise-01 (margin decline in a product line). The learner's version uses their own engagement; the structure is what matters.

```
───────────────────────────────────────────────────────────────────────────
HYPOTHESIS CARD  —  Pre-Wiring with Expected-Signal List
───────────────────────────────────────────────────────────────────────────
Hypothesis ID:     H-2025-11-margin-pricing-leak-01
Filed:             [ISO-8601 timestamp]   (must precede the data pull)
Author:            [consultant name]
Reviewer:          [engagement manager name]
Engagement:        [engagement code]
Related issue-tree leaf: 1.1 (discount creep is widening the list-to-pocket gap)
───────────────────────────────────────────────────────────────────────────

1. HYPOTHESIS (one sentence, falsifiable)
   Of the [X] bps gross-margin decline in [product line] over the last
   [N] quarters, at least [target bps] is attributable to widening
   discount from list at the deal-authorisation stage, not to input-cost
   inflation or SKU mix shift.

   Why this hypothesis and not another: a parallel look at the SKU-margin
   file suggested mix has been stable, and input costs are partially
   recovered by surcharge; the residual is large enough that pricing
   leakage is the only remaining single-driver candidate consistent with
   issue-tree leaf 1.1.

2. HYPOTHESIS STATEMENT TESTS
   The hypothesis is falsifiable because it makes three concrete claims:
     a) list-to-pocket gap has widened materially over the period
     b) the widening is concentrated at the deal-authorisation stage,
        not in standard-list changes
     c) the widening accounts for at least [target bps] of the total
        margin decline

   All three must hold for the hypothesis to be supported. Any one
   failing rejects it.

3. EXPECTED CONFIRMING SIGNALS
   Each signal names (a) the data source, (b) the metric, (c) the
   threshold at which the signal counts as confirming.

   C1. Discount-to-list ratio (deal-authorisation stage) up by
       ≥[threshold] percentage points period over period, measured
       from the deal-authorisation system export.
   C2. Pocket price to list price ratio drops in a way that cannot
       be explained by advertised list changes; measured by
       comparing the pocket/list ratio to the advertised/list
       ratio for the same period.
   C3. Discount growth concentrated in the exception-approved tier
       (deals that touched the approval ladder at level 2 or above),
       not in the standard-discount tier.
   C4. When margin impact is modelled with mix held constant at prior
       period, ≥[target bps] of the decline is accounted for by
       discount-to-list widening.

4. EXPECTED DISCONFIRMING SIGNALS
   Each named with the magnitude at which the hypothesis is rejected.

   D1. Discount-to-list ratio at deal authorisation is flat or down
       over the period (opposite of C1) — hypothesis rejected outright.
   D2. Discount widening exists but is concentrated in the standard
       (non-exception) tier — hypothesis rejected in its deal-
       authorisation form; a reformulated "standard discount policy
       drift" hypothesis is the next test.
   D3. Mix-adjusted analysis in C4 attributes <[target bps / 2] to
       pricing — hypothesis rejected on magnitude grounds; even if
       directionally supported, the pricing lever is not the primary
       one and should not be the headline recommendation.
   D4. The margin decline substantially predates the discount widening
       (lead-lag reversal) — hypothesis rejected on causality grounds.
   D5. A third factor (a one-off rebate restatement, an FX
       re-translation, a classification change — see issue-tree branch
       10) explains ≥50% of the decline — hypothesis is at best
       secondary and is not the headline finding.

5. DECISION RULE (pre-written)
   When the week-three data pull completes:
     - Supported: C1 ∧ C2 ∧ C3 ∧ C4 all cleared at threshold.
       Action: advance H-2025-11-margin-pricing-leak-01 to the
       final-answer section of the storyline; begin lever design on
       deal-authorisation policy.
     - Partial support: 2 or 3 of {C1, C2, C3, C4} cleared.
       Action: reformulate hypothesis (narrower scope, lower bps
       target). File a new hypothesis card before any new analysis.
     - Rejected: any Dn triggered.
       Action: retire this hypothesis from the active set. Promote
       the next-most-plausible branch from the issue tree. Do not
       salvage this hypothesis by relabelling.

6. THINGS I WILL NOT CLAIM, EVEN IF THE DATA ALLOWS
   (The "even if" clauses are the anti-outcome-reasoning guardrail.)

   - Even if C1–C4 clear, I will not claim pricing leakage caused
     the decline; I will claim it accounts for ≥[target bps] of it.
   - Even if the data shows a correlation between a named sales
     region and the leakage, I will not attribute blame to the
     region in the readout until the deal-level variance is
     decomposed by both region and segment.
   - Even if the pattern is directionally identical to a pattern
     the client has already shown us in a prior engagement, I will
     not import that engagement's magnitude or vocabulary. The
     prior engagement's data is not this engagement's evidence.

7. AI-COPILOT USE DISCLOSURE
   - Hypothesis statement (§1): written by human, no AI assist.
   - Expected confirming signals (§3): drafted by human; AI used
     to pressure-test wording and specificity. Changes logged in
     the engagement folder.
   - Expected disconfirming signals (§4): initial pass by human
     (D1, D2); D3–D5 added after AI prompt (see §2.3 of the
     module solution for the prompt used). Human reviewed each
     before inclusion.
   - Decision rule (§5): written by human; AI prompted to find
     ambiguous data patterns; D3's "even if directionally
     supported" caveat is the result of that pressure test.
   - §6 "will not claim": written by human.

Signatures:
  Author:             [name]        Date: [YYYY-MM-DD]
  Reviewer (EM):      [name]        Date: [YYYY-MM-DD]
───────────────────────────────────────────────────────────────────────────
```

### 2.2 The AI-assisted disconfirming-signal expansion (prompt and output)

The hardest part of pre-wiring, repeatedly in practice, is section 4. Humans reliably pre-wire more ways to confirm than to reject. The AI's role is to force asymmetric expansion in the other direction.

```
SYSTEM
You are generating disconfirming-signal candidates for a pre-registered
hypothesis in a consulting engagement. Your job is to try to reject the
hypothesis, not to support it. You are the reviewer, not the author.

USER
Hypothesis (one sentence):
  [paste §1 of the hypothesis card]

Expected confirming signals already drafted:
  [paste §3 C1–C4]

Current disconfirming signals drafted:
  [paste §4 D1–D2]

Task:
Propose 3–5 additional disconfirming signals this hypothesis would
need to survive. For each one, state:
  - The data pattern that would observe (one sentence)
  - The magnitude threshold at which the hypothesis is rejected
  - Whether rejection is on causal grounds, magnitude grounds,
    or attribution grounds
  - Any confirming-signal pattern that would be *consistent with*
    rejection (i.e., cases where C1–C4 look supported but a Dn
    overrides)

Rules:
  - Do not propose disconfirmers that are just "C1 is false." Those
    are implied. Propose patterns where C1 is true but the
    hypothesis still fails.
  - Do not propose "we lack the data." Not having data to test is
    a defer, not a disconfirm.
  - At least one disconfirmer must attack causality (lead-lag,
    confounding variable). At least one must attack attribution
    (correct phenomenon, wrong cause).
```

Representative candidate disconfirming signals the model produces (which the human then prunes into §4 D3–D5 above):

- "Confirming signals C1–C3 hold but the discount widening is driven by a one-time policy rewrite whose effect is being correctly recognised in-period. The *trend* is an artefact of a step change. Rejection on causal grounds: the hypothesis attributes decline to drift, not to a step." (Promoted to §4 D4 in reformulated language.)
- "Confirming signals C1–C4 hold but ≥50% of the total margin decline is explained by an input-cost pass-through failure (surcharge policy lag). Pricing leakage exists but is not the lever. Rejection on magnitude grounds." (Merged into §4 D3.)
- "Confirming signals C1–C4 hold but a classification change moved a high-discount SKU set into the product line mid-period. The widening gap is a composition change, not a leakage. Rejection on attribution grounds." (Promoted to §4 D5, cross-referenced to issue-tree branch 10.)

The prompt is deliberately adversarial in tone. If the model produces disconfirmers that read like "we may not find support," the prompt was too soft; re-run with the "You are the reviewer, not the author" emphasised.

### 2.3 Decision rationale

Four design choices deserve explicit defence because learners tend to get them wrong:

**Why the card is timestamped and filed before the analysis.** A card written after the data lands is a story about what the engagement wanted to be looking for. The whole purpose of pre-wiring is to catch the gap between what you expected and what you found. Without the pre-date, there is no gap to catch. The reviewer countersignature with a date is the audit trail.

**Why the decision rule has a "partial support" branch, not a binary.** Real data rarely clears all four confirming thresholds exactly. A binary rule ("supported" or "rejected") invites mid-engagement renegotiation: "well, three of four is basically supported." The partial-support branch *names in advance* that this is a reformulation event, not a victory lap. The reformulation writes a new card. A re-used card with lowered thresholds is the specific failure mode the discipline is designed to prevent.

**Why section 6 ("will not claim, even if…") is required.** Pre-wiring is about more than the test; it is about the prose of the finding. A hypothesis that was pre-wired to attribute ≥[target bps] of decline to pricing can be legitimately supported and still be mis-used in prose if the readout says "pricing caused the decline." The §6 clauses keep the eventual prose aligned with the test. They are also the main place where sponsor politics intrude; naming the blame clauses in advance prevents the engagement from drifting into blame-attribution under final-readout pressure.

**Why AI contribution is disclosed per section.** Mixed-provenance drafting is more honest than binary "AI used / AI not used." A reviewer needs to know which sections carry a human prior and which were pressure-tested by the model. §7's per-section disclosure also protects the pre-wiring from drift: a learner who claims "no AI" in §1 and later admits the model wrote the hypothesis has broken the artifact's integrity. The disclosure is the integrity check.

---

## Implementation

The learner implements the technique on their own engagement. Concretely:

1. **Identify the issue-tree leaf to test.** The hypothesis card tests a specific leaf. If there are multiple hypotheses to pre-wire, each gets its own card. Do not combine.
2. **Write §1 (hypothesis) and §2 (sub-claims) by hand.** No AI assist. The hypothesis must be a single sentence and falsifiable. If it takes two sentences, it is not yet precise enough.
3. **Draft §3 (confirming signals) by hand.** Three to five signals, each with data source, metric, and threshold. "Looks bad" is not a signal. "Discount-to-list ratio at deal authorisation up ≥[threshold] pp over the period" is a signal.
4. **Draft §4 (disconfirming signals) by hand first, then AI-expand.** Draft two disconfirmers from your own view. Then run the prompt in §2.2. Prune the AI output into three to four more. The goal is asymmetric breadth in the disconfirming direction.
5. **Write §5 (decision rule) by hand.** The partial-support branch is required. "Rejected" cannot be a path that leads back to "re-use this hypothesis with new thresholds."
6. **Write §6 (will-not-claim) by hand.** At least three clauses. At least one addresses blame attribution to a named internal actor.
7. **Pressure-test with the AI as reviewer.** Give the AI the whole card and ask it to find a data pattern that makes the decision rule ambiguous. If it finds one, patch §5. Repeat until the AI cannot find ambiguity. Log the final pressure-test transcript in the engagement folder.
8. **Sign, countersign, timestamp, file.** Both signatures required, both dated. Card filed in the engagement folder with a predictable filename containing the hypothesis ID. The filename's date must be earlier than the corresponding data-pull filename.
9. **When the data lands, apply the decision rule as written.** No renegotiation. If the data does something the rule did not anticipate, write a new card.

A learner implementation is ready to use when the engagement folder contains `hypothesis-card-[id].md`, an AI pressure-test transcript, and when both signatures are dated before the corresponding data artefact.

---

## 3. Validation steps

These checks apply to the learner's submission (their hypothesis card + AI transcript), not to this reference solution.

1. **Timestamp precedence.** The card's filed date precedes the data-pull artefact's date. If the data arrived first, the card is not pre-wiring.
2. **Falsifiability of §1.** The hypothesis is a single sentence and names the magnitude claim. "Pricing is causing the decline" is not falsifiable; "≥[target bps] of the decline is attributable to discount-to-list widening at deal authorisation" is.
3. **Confirming-signal specificity.** Every confirming signal in §3 names a data source, a metric, and a threshold. Signals that name only direction ("up" / "down" without threshold) are soft.
4. **Disconfirmer asymmetry.** §4 has more disconfirming signals than §3 has confirming signals, or at least matches it. A card with four C-signals and one D-signal has not been pre-wired honestly.
5. **Disconfirmer coverage.** §4 contains at least one causality attack, at least one magnitude attack, and at least one attribution attack.
6. **Decision rule totality.** §5 names an action under support, under partial support, and under rejection. Missing paths are a fail.
7. **Partial-support honesty.** The partial-support branch leads to a new card, not to a lowered threshold on this card.
8. **Will-not-claim discipline.** §6 has at least three clauses; at least one guards against blame attribution to a named internal actor.
9. **AI disclosure completeness.** §7 names AI contribution per section of the card. Binary "AI was used" is a fail.
10. **Pressure-test evidence.** The AI pressure-test transcript exists and shows at least one revision to §5 or §4 as a result.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 14+/20 with no single zero in dimensions 1, 2, 4, 6, or 8.

| # | Dimension | 0 = absent | 1 = present but shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Timestamp precedence** | Data arrived first, or no timestamp | Dated but not clearly pre-data | Dated, countersigned, strictly before data artefact |
| 2 | **Hypothesis falsifiability** | Not falsifiable | Falsifiable but vague | Single sentence, names magnitude threshold |
| 3 | **Confirming-signal specificity** | Directional only | Data source named, threshold missing | Source + metric + threshold per signal |
| 4 | **Disconfirmer asymmetry** | Fewer D than C | D count equals C count | D count ≥ C count, with named failure modes |
| 5 | **Disconfirmer coverage** | Only direct-C-false disconfirmers | Covers two of three attack classes | Covers causality + magnitude + attribution |
| 6 | **Decision rule totality** | Missing paths | All three paths named | All three paths named + partial-support leads to new card, not threshold renegotiation |
| 7 | **Will-not-claim** | None | Generic clauses | ≥3 clauses incl. blame-attribution guard |
| 8 | **AI disclosure** | Binary or absent | Per-section but vague | Per-section, specifies what human vs model did |
| 9 | **Pressure-test evidence** | No transcript | Transcript but no revisions | Transcript with at least one revision to §4 or §5 |
| 10 | **Reviewer countersign** | Missing | Present but undated | Present, dated, before data artefact |

Score template:

```
Timestamp precedence         /2
Hypothesis falsifiability    /2
Confirming-signal specificity /2
Disconfirmer asymmetry       /2
Disconfirmer coverage        /2
Decision rule totality       /2
Will-not-claim               /2
AI disclosure                /2
Pressure-test evidence       /2
Reviewer countersign         /2
                            ────
Total                       /20
```

---

## 5. Common mistakes

- **Writing the card after the data arrives.** The entire discipline collapses. If the data arrived first, file what you have as a post-hoc analysis, not as a hypothesis card.
- **Directional signals without thresholds.** "Discount up" is not a signal. "Discount up ≥[threshold] pp" is. Without the threshold, any data clears or fails the test depending on how the consultant reads it.
- **Asymmetric pre-wiring.** More confirming signals than disconfirming signals. The AI pressure-test exists specifically to fight this.
- **Disconfirmers that are just "C-signals false."** The real disconfirmers are the cases where the C-signals look supported but the hypothesis still fails (confounder, step change, attribution error). "C1 is false" is implied.
- **Threshold renegotiation under partial support.** Lowering a threshold mid-engagement because "three of four is basically support." The decision rule anticipates this and forbids it. A reformulation files a new card.
- **Blame attribution clauses missing.** The "will not claim" section often omits the specific political trap it is there to defuse. If the engagement touches a named region, a named leader, or a named vendor, §6 names that attribution risk.
- **AI-written hypothesis.** The hypothesis statement must be human. An AI-written hypothesis is a confabulation; a pre-wired AI confabulation is worse, not better.
- **Unsigned or single-signed card.** A card with only the author's signature is self-pre-wiring. The reviewer countersign is the artefact's integrity.
- **Treating the pressure-test as paperwork.** The pressure-test is supposed to find ambiguity in the decision rule. A transcript that produced no revisions means the pressure-test was too soft or the model was agreeing; re-run.
- **Reusing hypothesis IDs.** A new card gets a new ID. Overwriting the old ID hides the reformulation history.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0)** — `MANAGE-2.2` guidance on pre-identification of decision criteria, and `MEASURE-2.9` on documenting AI contribution to artefacts; the hypothesis card and §7 per-section disclosure are the engagement-level instantiation. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — relevant when a hypothesis tests a claim about an ML-based client product (e.g., "performance regression is attributable to data drift"); in those cases the confirming and disconfirming signal lists should specifically include adversarial-input and drift signals. Not load-bearing for the general pre-wiring technique. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — threat framework to consult when a hypothesis attributes a client-side ML failure to an adversarial action; attribution disconfirmers should include ATLAS-mapped alternative explanations. Not load-bearing for the general exercise. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- The engagement's issue-tree leaf being tested, the hypothesis statement (human-written), and the per-engagement thresholds.
- The engagement's data room contents and the data-pull timestamp against which the card's timestamp is compared.
- The engagement's reviewer identity and signature.

The pre-wiring discipline draws on both the Minto / Pyramid-Principle "top-down answer" and on the social-science practice of pre-registration. This solution deliberately does not cite a specific paginated edition of Minto or a specific pre-registration standard, to avoid misattribution; the technique as described is standard across published management-consulting primers and empirical-research methods training, and the learner is expected to cross-reference whichever canon their firm uses.
