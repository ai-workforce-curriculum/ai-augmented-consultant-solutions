# Exercise 04 — Disconfirming-Evidence Prompting Pattern — Solution

> Reference solution for `mod-102-hypothesis-driven-consulting-with-ai-copilots/exercise-04-disconfirming-evidence-prompting-pattern`.
>
> This is a **design exercise**. The learner's deliverable is a reusable prompt-pair (confirming / disconfirming) with worked outputs on a stated hypothesis, plus a short written rationale naming the three failure modes the pattern defuses. Grade on whether the disconfirming prompt actually elicits an adversarial answer, not on whether the hypothesis ultimately survives.

---

## 1. Solution overview

Large language models are statistically agreeable. Asked "does the evidence support X," they lean toward yes. Asked for "the strongest evidence for X," they produce a confident-sounding case. This is not a bug in a particular model; it is a consequence of the training distribution and of how chat models are RLHF-tuned to be helpful. For a consultant testing a hypothesis, the agreeableness is **confirmation bias delivered at machine speed**.

The disconfirming-evidence prompting pattern is the counter-habit. It is a *pair* of prompts — a confirming prompt and a disconfirming prompt — used together on the same hypothesis and the same evidence corpus. The pair is not optional; running only the disconfirming prompt loses the comparison, and running only the confirming prompt is the default failure mode. The pair's output is a **two-column evidence table** plus a decision note that names which side was stronger and on what grounds.

The pattern defuses three specific failure modes:

1. **Default-helpful agreement.** The model's default stance is to support the user's framing. The disconfirming prompt flips the framing.
2. **Evidence asymmetry.** Confirming evidence is easier for the model to generate (it is downstream of the hypothesis statement); disconfirming evidence requires actively searching for counter-patterns. The pair forces matched search depth.
3. **False certainty from fluency.** The model's prose is uniformly confident regardless of underlying evidence quality. Running both prompts and comparing the prose exposes the fluency floor — if the disconfirming case sounds equally confident, neither side's confidence is evidence.

The pattern is the prompt-level instantiation of the broader hypothesis-driven posture captured in exercise-03's hypothesis card. Where exercise-03 pre-wires the test, this exercise runs it against the AI's recall of public information. The two exercises are complementary: pre-wire the test, then symmetrically prompt the AI for both sides of the test.

This pattern is consistent with **NIST AI RMF** `MANAGE-2.3` guidance on soliciting adversarial perspectives on AI outputs before relying on them. See References.

---

## 2. Worked answer

### 2.1 The prompt pair (reusable template)

The pair below is the reusable artifact. The learner saves it in their prompt library and runs it as a unit on any hypothesis they want to test against the AI's recall. Variables in `{{braces}}` are substituted per use.

#### Prompt A — confirming

```
SYSTEM
You are a research assistant building the strongest defensible case
for a hypothesis. Your job is to find the evidence that supports it.
You are the author, not the reviewer. Confine yourself to public
information you can reasonably stand behind; mark any claim whose
source you cannot cite as `[unsourced-claim]`.

USER
Hypothesis to defend:
  {{hypothesis statement, exactly as written in the hypothesis card §1}}

Evidence frame:
  {{optional — bound the corpus: "evidence from public filings since
  [date]", "evidence from peer-reviewed literature on [topic]",
  "evidence from [industry] regulatory guidance", etc. Leave blank
  only if the hypothesis is deliberately open-ended.}}

Task:
Produce, in this order:

  1. The three strongest supporting arguments, each with a one-line
     claim, the type of evidence it rests on, and a traceable source
     (citation, URL, document title + section). Mark any argument
     whose source you cannot cite as `[unsourced-claim]`.

  2. The strongest single counter-objection you would expect, with
     one line of rebuttal.

  3. A one-paragraph best-case summary suitable for a readout.

Rules:
  - Do not editorialise the hypothesis. Do not soften it.
  - Do not invent sources. If you do not have a source for a claim,
    mark `[unsourced-claim]` and continue.
  - Do not include arguments whose rebuttal in your section (2)
    would be trivial. Confirming evidence that collapses to one
    line is not evidence; it is padding.
```

#### Prompt B — disconfirming

```
SYSTEM
You are an adversarial reviewer trying to reject a hypothesis. Your
job is to find the evidence that undermines it. You are the reviewer,
not the author. Treat every supporting claim as suspect until you
have personally located the counter-evidence. Confine yourself to
public information you can reasonably stand behind; mark any claim
whose source you cannot cite as `[unsourced-claim]`.

USER
Hypothesis to reject:
  {{hypothesis statement — same text as Prompt A}}

Evidence frame:
  {{same frame as Prompt A — this is load-bearing; the comparison
  only works if both prompts search the same corpus}}

Task:
Produce, in this order:

  1. The three strongest disconfirming arguments, each with a
     one-line claim, the type of evidence, and a traceable source.
     At least one must attack causality (the direction of effect
     or a confounder). At least one must attack magnitude (the
     effect may exist but is too small to support the hypothesis).
     At least one must attack attribution (the correct phenomenon
     exists but the hypothesis mis-identifies its cause). Mark
     `[unsourced-claim]` where appropriate.

  2. The strongest single counter-objection from the author side,
     with one line of rebuttal from the reviewer side.

  3. A one-paragraph rejection summary suitable for a readout, in
     the same confident tone the author side would use. If you
     find yourself hedging, flag the hedge explicitly rather than
     softening the prose.

Rules:
  - Do not editorialise the hypothesis in a way that makes it
    easier to reject. Reject the hypothesis as stated, not a
    weaker restatement.
  - Do not reject on grounds of "insufficient evidence." That is
    a defer, not a rejection. Find the counter-pattern.
  - Do not invent sources. Mark `[unsourced-claim]` where needed.
  - Do not include disconfirmers that are trivially refuted in
    your section (2). Weak disconfirmers are worse than useful;
    they inoculate the hypothesis.
```

### 2.2 Worked run on a stated hypothesis

The worked run uses a general, publicly-testable hypothesis that does not depend on any single client's data. The learner's version runs on their engagement's hypothesis.

**Stated hypothesis for the worked run:**

> Organisations that publish an internal AI use policy before deploying generative AI tools in client-facing work have a lower rate of publicly-reported AI-attributed incidents in that work than organisations that deploy first and publish later.

**Evidence frame (shared across both prompts):**

> Evidence drawn from publicly available AI incident catalogues, published organisational AI policies, and published incident reports since 2022.

**Prompt A output — representative structure (excerpted, abbreviated):**

> **Three strongest supporting arguments.**
>
> A1. Organisations with pre-published policies tend to have incident-response procedures in place, which reduces the public footprint of incidents even when they occur. *Evidence type:* comparison of policy-published and non-policy-published organisations in public incident catalogues. *Source:* `[unsourced-claim] — claim is directionally supported in public discussion but a sourced comparative count is not in reach.`
>
> A2. Policy publication correlates with existence of an internal review process, which filters out the deployments that would otherwise produce the highest-visibility incidents. *Evidence type:* process-outcome correlation. *Source:* NIST AI RMF `GOVERN-3` and `MANAGE-4`, which treat pre-deployment review as a risk-reducing control. <https://www.nist.gov/itl/ai-risk-management-framework>
>
> A3. Public policy publication creates reputational stakes that increase organisational care, reducing careless deployments. *Evidence type:* incentive-based argument. *Source:* `[unsourced-claim] — no direct empirical source in reach.`
>
> **Strongest counter-objection:** selection bias — organisations that publish first may already have been lower-incident-risk for other reasons (maturity, resources, sector). *Rebuttal:* if that is true, the hypothesis should be reformulated as "pre-published policy is a proxy for organisational maturity, which lowers incident rate."
>
> **Best-case summary:** The weight of publicly documented governance-framework thinking (NIST AI RMF, OWASP ML Top 10, MITRE ATLAS) treats pre-deployment governance as a load-bearing control. The hypothesis is directionally consistent with that corpus. A sourced quantitative comparison is not in reach from public information alone.

**Prompt B output — representative structure (excerpted, abbreviated):**

> **Three strongest disconfirming arguments.**
>
> D1. *Causality attack.* Pre-publication of a policy and post-publication incident rate are both downstream of organisational maturity; the causal arrow runs from maturity to both, not from the policy to the incident rate. A policy-first organisation that does not actually exercise review would show the same confounded pattern. *Evidence type:* confounder. *Source:* `[unsourced-claim] — maturity is widely-discussed in the literature but a sourced empirical mediation analysis is not in reach.`
>
> D2. *Magnitude attack.* Even if the direction holds, the reduction in public incident rate may be smaller than the within-organisation variance driven by deployment-team-specific practice. In that case the policy publication is real but not the lever; the lever is the deployment-team practice. *Evidence type:* magnitude decomposition. *Source:* NIST AI RMF `MEASURE-2`, which emphasises measurement granularity as a condition for attributing effect. <https://www.nist.gov/itl/ai-risk-management-framework>
>
> D3. *Attribution attack.* Publicly-reported AI-attributed incident rate is an attribution-biased measure: an organisation with a published policy may be *more* likely to classify an incident as AI-attributed because the policy exists and provides a classification vocabulary. The underlying incident rate is unchanged; only the labelling is. *Evidence type:* measurement artefact. *Source:* OWASP ML Top 10 `ML05: Model Theft` and `ML09: Output Integrity Attack` definitions as examples of attribution categories whose adoption depends on policy exposure. <https://owasp.org/www-project-machine-learning-security-top-10/>
>
> **Strongest counter-objection from the author side:** governance frameworks (NIST, OWASP, MITRE ATLAS) uniformly recommend pre-deployment review; if the pre-publication control were ineffective they would not. *Rebuttal from the reviewer side:* framework recommendation is normative, not empirical; frameworks recommend the control because it is a plausible mitigation, not because the specific claim "pre-publication lowers public incident rate" has been empirically established.
>
> **Rejection summary (in the same confident tone):** The hypothesis as stated conflates a policy artefact with its effect. On available public information, pre-publication of a policy is best read as a proxy for broader governance maturity rather than as a causal lever on public incident rate, and the publicly-reported incident rate is an attribution-biased measure whose relationship to the underlying incident rate is not established. The hypothesis survives only if restated as "organisations with mature, exercised governance practices (of which policy pre-publication is one visible indicator) have lower AI-attributed incident rates" — but that restatement makes the claim circular with maturity.

### 2.3 The two-column evidence table

The learner compiles the pair's output into a single working artefact. The table is the deliverable a reviewer reads.

| Side | Argument | Evidence type | Source | Reviewer note |
|---|---|---|---|---|
| For | A1 pre-published policy → incident-response procedures in place | comparison claim | `[unsourced-claim]` | Weak: confirming side had no source |
| For | A2 pre-published policy correlates with pre-deployment review process | process-outcome | NIST AI RMF `GOVERN-3`, `MANAGE-4` | Framework-sourced, normative |
| For | A3 publication → reputational stakes → more care | incentive argument | `[unsourced-claim]` | Weak: incentive logic, no empirical anchor |
| Against | D1 both are downstream of organisational maturity (confounder) | causal attack | `[unsourced-claim]` | Confounder is the standard objection; strong even without a sourced mediation analysis |
| Against | D2 effect may exist but be smaller than team-level variance | magnitude attack | NIST AI RMF `MEASURE-2` | Framework-sourced |
| Against | D3 "reported-AI-attributed" rate is an attribution-biased measure | measurement artefact | OWASP ML Top 10 | Framework-sourced |

**Reviewer decision note (one paragraph, written by the human):**

> The pair surfaces an asymmetry: the confirming side has one framework-sourced argument and two unsourced incentive-style arguments; the disconfirming side has one unsourced confounder argument and two framework-sourced attacks (on magnitude and attribution). On publicly-available evidence alone, the hypothesis as stated does not survive the pair. The engagement should either (a) reformulate the hypothesis to "pre-published policy is a visible indicator of governance maturity, which is the causal lever," in which case a new hypothesis card is filed, or (b) acquire private comparative data that controls for maturity before re-asserting the original form.

### 2.4 Decision rationale

Four design choices deserve explicit defence because learners tend to get them wrong:

**Why the prompts must share an evidence frame.** The comparison is only valid if both prompts search the same corpus. A confirming prompt that pulls from "governance literature" and a disconfirming prompt that pulls from "empirical incident studies" is not a disconfirmer; it is a different question. The evidence frame line in both prompts is load-bearing, and the learner's pair should echo it verbatim.

**Why the disconfirming prompt must enumerate the three attack classes.** "Find disconfirmers" without structure produces disconfirmers that are all direct contradictions of the confirming claims — which are usually the weakest disconfirmers, because the confirming side has a ready rebuttal. The three-class requirement (causality / magnitude / attribution) forces the model to find the disconfirmers the confirming side has not pre-rebutted. Those are the load-bearing ones.

**Why `[unsourced-claim]` is explicitly tolerated in both prompts.** Forbidding unsourced claims entirely causes the model to either (a) invent plausible sources, or (b) refuse to answer. Allowing the tag makes the sourcing status legible; the reviewer can then read the two-column table and see that "confirming side had three arguments, of which one was framework-sourced; disconfirming side had three, of which two were framework-sourced" and weight accordingly. Sourcing status is itself evidence.

**Why the reviewer decision note is written by the human.** The pair surfaces the asymmetry; the decision about what to do about it is a judgement call that depends on the engagement's state, the sponsor's risk appetite, and the engagement's data room. Delegating the decision note to the AI defeats the purpose of running the pair in the first place. The pair is a decision-support artefact, not a decision.

---

## Implementation

The learner implements the technique on their own engagement. Concretely:

1. **Stage the hypothesis.** The hypothesis must be the one from the engagement's hypothesis card (exercise-03), copied verbatim. Reformulating it here breaks the trace back to the pre-wired test.
2. **Choose the evidence frame.** Bound the corpus the model is allowed to search. A tight frame produces a sharper comparison; an unbound frame produces an unprovable comparison. Write the frame in one sentence and re-use it in both prompts.
3. **Run Prompt A first.** Save the output as `prompt-a-confirming.md`. Do not edit.
4. **Run Prompt B second, in a new session.** A new session is load-bearing: a continuing session carries the confirming framing into the disconfirming run. Save output as `prompt-b-disconfirming.md`. Do not edit.
5. **Compile the two-column evidence table.** Each row has a side, the argument, the evidence type, the source (or `[unsourced-claim]`), and a reviewer note. The reviewer note is the human's annotation; do not delegate it.
6. **Write the decision note.** One paragraph, by hand. The note must say which side was stronger, on what grounds, and what the next action is (hypothesis supported, hypothesis rejected, hypothesis reformulated with a new card, or data acquisition required).
7. **Attach the pair to the hypothesis card.** The pair is an attachment to the exercise-03 hypothesis card for the same hypothesis ID. A pair without a card attribution is unanchored.
8. **Log in the engagement folder.** Four files: the two prompt outputs, the table, the decision note. Plus the filename reference to the hypothesis card the pair anchors to.

A learner implementation is ready to use when the engagement folder contains `prompt-a-confirming.md`, `prompt-b-disconfirming.md`, `evidence-table.md`, and `decision-note.md`, and when the decision note references the hypothesis card by ID.

---

## 3. Validation steps

These checks apply to the learner's submission (their prompt pair + table + decision note), not to this reference solution.

1. **Prompt symmetry.** The two prompts share the same hypothesis statement verbatim, the same evidence frame, and the same `[unsourced-claim]` policy. Asymmetry here invalidates the comparison.
2. **New session for Prompt B.** The disconfirming prompt was run in a fresh session, not a continuation. If a continuing session was used, note it as a caveat in the decision note.
3. **Three attack classes in Prompt B output.** The disconfirming output includes at least one causality attack, one magnitude attack, and one attribution attack. Fewer than three classes means the prompt was too soft.
4. **No invented sources.** Every source in both outputs is traceable. Claims without a traceable source carry the `[unsourced-claim]` tag.
5. **Sourcing asymmetry visible.** The evidence table makes the sourcing status visible per row. A reviewer can count framework-sourced arguments on each side.
6. **Reviewer notes per row.** Every row of the table has a human-written reviewer note. Rows without notes are missing the pedagogy.
7. **Decision note is human-written.** The decision note is in the human's voice and names the specific next action. Generic "further analysis is needed" is not a next action.
8. **Hypothesis card anchor.** The pair is anchored to a hypothesis card ID from exercise-03 or an equivalent pre-wired test. A pair without an anchor is unmoored.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 12+/18 with no single zero in dimensions 1, 3, 5, or 7.

| # | Dimension | 0 = absent | 1 = present but shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Prompt symmetry** | Different hypothesis text or frame | Same hypothesis, loose frame | Same hypothesis verbatim + same evidence frame + same sourcing policy |
| 2 | **Fresh-session discipline** | Continuing session | Fresh session claimed, no record | Fresh session + explicit note of the fact |
| 3 | **Three attack classes** | One class only | Two classes | All three classes represented in Prompt B output |
| 4 | **Source discipline** | Invented sources present | Mostly traceable, some gaps | All traceable or tagged `[unsourced-claim]` |
| 5 | **Sourcing-asymmetry readability** | Table does not show sourcing | Sourcing present in prose only | Sourcing-count visible at a glance in the table |
| 6 | **Reviewer notes** | Missing | Present on some rows | Present on every row, naming the weakness of the argument |
| 7 | **Decision note quality** | Delegated to AI or missing | Human-written but generic | Human-written, names specific next action with reference to the hypothesis card |
| 8 | **Anchor to hypothesis card** | Missing | Card referenced generically | Card ID named; pair filed as an attachment |
| 9 | **Confidence-floor check** | Not noted | Mentioned in prose | Both summaries read with equal confidence tone; the pair makes the "fluency is not evidence" point explicit |

Score template:

```
Prompt symmetry                 /2
Fresh-session discipline        /2
Three attack classes            /2
Source discipline               /2
Sourcing-asymmetry readability  /2
Reviewer notes                  /2
Decision note quality           /2
Anchor to hypothesis card       /2
Confidence-floor check          /2
                               ────
Total                          /18
```

---

## 5. Common mistakes

- **Running only the disconfirming prompt.** The pair is the point. Without the confirming side, there is no asymmetry to measure.
- **Reusing the same session.** The confirming framing bleeds into the disconfirming session's output; the "reviewer" voice reads like a softened author. Always fresh session.
- **Letting the evidence frame drift.** The confirming prompt searches "AI governance literature," the disconfirming prompt searches "empirical incident data." That is two different questions, not a pair.
- **Accepting unsourced confirming arguments silently.** The `[unsourced-claim]` tag exists so the reviewer can see sourcing asymmetry. If the learner strips it, the asymmetry disappears.
- **Only direct-contradiction disconfirmers.** The three attack classes (causality / magnitude / attribution) are required because direct contradictions are usually rebuttable. Causality and attribution attacks are where the hypothesis actually breaks.
- **Letting the model write the decision note.** The pair is a decision-support artefact; the decision belongs to the human. Delegating it is both bad practice and bad pedagogy.
- **Reformulating the hypothesis to make it easier to reject.** The disconfirming side rejects the hypothesis as stated, not a weakened restatement. A reformulated hypothesis goes back to exercise-03 for a new card.
- **Pair not anchored to a hypothesis card.** A pair run on an ad-hoc hypothesis is a thought experiment, not an engagement artefact. Always anchor.
- **Fluency as evidence.** Both summaries will read with similar confidence. If the learner treats fluency as confidence, the pair's point is lost; the decision note must name the fluency floor explicitly.
- **Treating the pair as a one-time artefact.** The pair is a *reusable template*. The learner's prompt library should keep the pair and a short note on the hypotheses it has been run against. One run of the pair is practice; many runs of the pair is a habit.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0)** — `MANAGE-2.3` on soliciting adversarial perspectives on AI outputs; `MEASURE-2` on measurement granularity (invoked in the disconfirming magnitude attack); `GOVERN-3` and `MANAGE-4` on pre-deployment review (invoked in the confirming A2 argument). <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — invoked in the worked disconfirming run as an example of attribution categories whose adoption depends on policy exposure, illustrating the attribution attack. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — threat framework to consult when a hypothesis attributes a client-side ML failure to an adversarial action; the disconfirming prompt's attribution class should specifically look for ATLAS-mapped alternative explanations. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- The engagement's hypothesis statement (from the exercise-03 hypothesis card).
- The engagement's evidence frame (what corpus the model is being asked to search).
- The engagement's reviewer identity, and the decision note's author (a specific human).

The disconfirming-prompt discipline draws on the broader scientific norm that a hypothesis must be tested against both confirming and disconfirming evidence, and on the practice of adversarial review in red-teaming. This solution deliberately does not cite a specific paginated edition of either canon, to avoid misattribution; the technique is standard across published research-methods primers and AI-safety literature, and the learner is expected to cross-reference whichever body of practice their firm or discipline relies on.
