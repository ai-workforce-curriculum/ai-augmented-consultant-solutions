# Exercise 02 — SCQA Storyline Draft and Honest Rewrite — Solution

> Reference solution for `mod-102-hypothesis-driven-consulting-with-ai-copilots/exercise-02-scqa-storyline-draft-and-honest-rewrite`.
>
> This is a **design exercise**. The learner's deliverable is an AI-drafted SCQA, a human honest-rewrite of the same SCQA, and a short annotated diff that names what moved and why. Grade on the rewrite's honesty, not on prose polish.

---

## 1. Solution overview

SCQA — **S**ituation, **C**omplication, **Q**uestion, **A**nswer — is Barbara Minto's four-move opener for a consulting storyline: establish the shared starting context, name the complication that broke it, surface the question the complication forces, and state the answer the engagement is going to defend. SCQA done well lets a readout open in thirty seconds with full sponsor buy-in on *what we are actually talking about*.

AI copilots are very good at writing SCQA drafts. They have read enough McKinsey / Bain / BCG prose to produce a four-paragraph opener that sounds correct. That facility is exactly the problem. The model will reliably over-claim in four specific ways, and the honest rewrite is about catching each one:

1. **Situation inflation.** The model restates the client's situation using confident, round-numbered framings it has no evidence for.
2. **Complication dramatisation.** The model picks the most striking phrasing of the complication available, not the phrasing that is actually supported by the engagement's data room.
3. **Question narrowing.** The model prematurely narrows the sponsor's question to the one the engagement is about to answer, hiding the questions the sponsor actually asked and the engagement is not going to answer.
4. **Answer over-confidence.** The model states the answer in a tone the evidence does not support — hedged claims get flattened into assertions, and uncertainty disappears.

The honest-rewrite is the human control that catches all four. The deliverable artefact is a **three-column diff**: AI draft on the left, honest rewrite on the right, one-line reason for each change in the middle. A reviewer who reads only the diff should be able to defend every move.

This pattern of drafting with a model then correcting against evidence is the engagement-level instantiation of **NIST AI Risk Management Framework** `MEASURE-2.9` (handling of AI output accuracy and the surfacing of inaccuracies). See References.

---

## 2. Worked answer

### 2.1 Engagement context (local, labeled)

The worked example uses the following synthetic engagement context. The learner substitutes their own. All numbers are placeholders deliberately — a SOLUTION should never invent client metrics, and the honest rewrite in §2.3 depends on knowing that the draft's numbers have no source.

> Engagement: Operations review for a mid-size industrial equipment manufacturer with ~[N] product lines. Sponsor is the COO. Two things are known from kickoff:
>
> - The company's **on-time delivery rate** has fallen below its own stated service target over the last [period], based on the client's internal operations dashboards. The dashboards exist and are shared with the team.
> - Customer complaints about delivery are up, but **the complaint data is not systematised** — the figure comes from the sales team's summary of what the top ten accounts have been saying at QBRs, not from a ticketed system.
>
> Everything else about the situation (root cause, cost impact, customer churn linkage, competitor behaviour) is **not yet known**. The engagement is in week two.

That context is deliberately parsimonious because the whole point of the exercise is to see what the AI will try to fill in.

### 2.2 AI-drafted SCQA (as the model would produce it)

The prompt used to generate the draft:

```
SYSTEM
You are drafting a four-paragraph SCQA opener for a consulting readout.
Follow Barbara Minto's SCQA structure: Situation, Complication, Question,
Answer. Produce a polished first draft.

USER
Engagement context:
  [paste the context block in §2.1]

Output exactly four paragraphs, labelled S, C, Q, A. Target length ≈120
words per paragraph.
```

The draft the model produces (lightly edited for formatting):

> **S — Situation.** The client is a leading mid-size industrial equipment manufacturer with a strong reputation for service quality, built over decades of customer-first operations. Their on-time delivery performance has historically been one of their flagship differentiators, with a service target consistently in the high nineties and a customer base that trusts the brand precisely because of this operational discipline. Across their product lines, the delivery function is the thread that holds together the broader customer relationship, and the company's go-to-market has been built around the implicit promise that commitments made at contract signing will be honoured on the dock.
>
> **C — Complication.** Over the last several quarters, that delivery promise has been slipping. The client's on-time delivery rate has fallen meaningfully below target, and the slip is already visible to customers — complaint volume is up sharply and the top ten accounts have begun to raise concerns in their quarterly business reviews. Internal operations dashboards confirm the deterioration, and the trend has not reversed. The erosion of the delivery metric puts the brand's operational-excellence positioning at risk, threatens near-term revenue through at-risk accounts, and risks a longer-tail reputational effect that will be more costly to reverse the longer the gap persists.
>
> **Q — Question.** The sponsor needs to understand what is driving the on-time delivery decline, how quickly it can be restored to above-target performance, and what the restoration requires in terms of operational investment, process redesign, and organisational change. In short: where is the system broken, and how fast can it be fixed?
>
> **A — Answer.** The decline is driven by a combination of upstream supply-chain volatility, aging scheduling systems, and a customer-mix shift toward more customised orders that the current operation is not configured to handle. A sequenced recovery plan — supplier-side stabilisation, scheduling-system investment, and a mix-management discipline — will restore on-time delivery to above-target within [N] quarters while preserving margin.

The draft is competently written. It would read well aloud. It is also wrong in several load-bearing ways. The honest-rewrite names each one.

### 2.3 Honest rewrite (human)

The honest rewrite uses only what the engagement actually knows in week two. Everything else is either dropped, hedged, or marked as a question the engagement is going to answer, not pre-answered in the opener.

> **S — Situation.** [Client] is a mid-size industrial equipment manufacturer across [N] product lines. On-time delivery is a stated service commitment to their top customers; the service target is [X]%, as documented in their internal operations dashboards. The current engagement is an operations review commissioned by the COO; we are in week two of a [N]-week scope.
>
> **C — Complication.** The on-time delivery rate reported in the client's own operations dashboards has fallen below the stated service target over the last [period]. The top ten accounts have raised delivery concerns in their most recent QBRs, as summarised by the client's sales team. We do not yet have systematic complaint data beyond those QBR summaries, and we have not yet assessed revenue-at-risk from the current slip.
>
> **Q — Question.** The sponsor's question, as scoped at kickoff, has three parts:
>
> - What is driving the slip in on-time delivery, to the level of specificity the operations team can act on?
> - Which of the drivers are addressable before [decision date] and which are structural?
> - What is the revenue-at-risk if the slip is not addressed before [decision date]?
>
> We are not, in this engagement, answering (a) whether the service target itself is the right target, or (b) whether the broader operations function should be restructured. Those are adjacent questions we will flag but not attempt to resolve.
>
> **A — Answer.** The engagement is in week two and does not yet have a defended answer. The working hypothesis, to be tested in weeks three through [N], is that the slip is driven by a combination of [factor set to be tested], of which [subset] are addressable before [decision date] without structural change. The confidence on any part of this working hypothesis is low until the operations data pull in week three confirms or disconfirms the component drivers. The final opener will be rewritten when the data pull completes.

### 2.4 Three-column diff — what moved and why

The diff is the deliverable. The learner's version carries one row per changed sentence; the reference below shows the load-bearing rows.

| AI draft (left) | Reason for change | Honest rewrite (right) |
|---|---|---|
| "a leading mid-size industrial equipment manufacturer with a strong reputation for service quality" | Unsourced reputational claim; "leading" has no evidence in the engagement context. | "a mid-size industrial equipment manufacturer across [N] product lines" |
| "service target consistently in the high nineties" | Invented specificity. The context says the target exists, not what value it takes. | "the service target is [X]%, as documented in their internal operations dashboards" |
| "complaint volume is up sharply" | The context explicitly says complaint data is not systematised; "sharply" implies measurement that does not exist. | "The top ten accounts have raised delivery concerns in their most recent QBRs, as summarised by the client's sales team. We do not yet have systematic complaint data beyond those QBR summaries." |
| "threatens near-term revenue through at-risk accounts, and risks a longer-tail reputational effect" | Both revenue-at-risk and reputational-tail claims are inferences the engagement has not done the work to support yet. | Removed. The engagement will produce the revenue-at-risk figure in the Q section as something to compute, not in the C section as something to assume. |
| "The sponsor needs to understand what is driving the on-time delivery decline, how quickly it can be restored to above-target performance, and what the restoration requires…" | The model smoothed three sponsor questions into one rhetorical sentence, and added "restored to above-target" as if that framing were given. The actual framing is "how fast, and what's addressable before [decision date]." | Three enumerated questions, in the sponsor's own framing, plus an out-of-scope paragraph for the two adjacent questions we will flag but not answer. |
| "The decline is driven by a combination of upstream supply-chain volatility, aging scheduling systems, and a customer-mix shift…" | A fully specified three-driver answer in week two, with no supporting evidence in the engagement's data room. This is the most dangerous move the model makes — it reads as confident because of the three-element rhythm. | "The working hypothesis, to be tested in weeks three through [N], is that the slip is driven by a combination of [factor set to be tested]…" with explicit low-confidence tag. |
| "A sequenced recovery plan … will restore on-time delivery to above-target within [N] quarters while preserving margin." | Prescriptive claim with timeline and margin preservation, in week two, with no modelled plan. | Removed. The answer section becomes a status statement: engagement in week two, working hypothesis, data pull pending. |

Diff summary metrics (the learner's own diff should report the same four):

```
Unsourced reputational claims removed:          1
Invented client-specific numbers removed:        1
Qualitative claims implying measurement:         1  (complaint "sharply")
Inferences presented as findings:                2  (revenue-at-risk, reputational tail)
Prescriptive claims with no evidence:            2  (three-driver answer, recovery plan)
Sponsor questions restored to original framing:  3  (Q section re-enumerated)
Out-of-scope questions flagged explicitly:       2  (adjacent-question paragraph)
```

### 2.5 Decision rationale

Four design choices deserve explicit defence because learners tend to get them wrong:

**Why the honest rewrite is a *rewrite*, not an edit.** The AI draft's prose is smooth, which creates editing pressure: every edit "sounds wrong" against a well-made sentence. The rewrite starts from the engagement context, not from the draft's prose. The draft is read, set aside, and the rewrite is written against the known facts; then the diff is produced to show what changed. Editing in place rewards the smooth prose; rewriting rewards the facts.

**Why the Q section carries an out-of-scope paragraph.** The sponsor asked at least two questions the engagement is not going to answer (whether the target itself is right; whether the operations function should be restructured). A Q section that silently drops those questions sets up the readout for "but what about…" at the end. Naming them in-scope-for-flagging, out-of-scope-for-answering, closes that door. The AI draft reliably drops them.

**Why the A section is allowed to be "we do not have an answer yet."** The AI draft treats SCQA as "state a confident answer." In week two of an engagement, that is a lie. The honest SCQA says what hypothesis is being tested and when the answer will exist. A reader who sees "answer: engagement is in week two" is correctly oriented; a reader who sees a three-driver answer with no evidence is misled. The engagement's credibility at the final readout is bought with honesty at this one.

**Why the diff is a separate deliverable.** The rewrite alone, without the diff, loses the pedagogy. The exercise is about *noticing the model's four failure modes*. A learner who just submits a cleaner SCQA has not demonstrated the noticing. The diff is where the learning is visible, and where a reviewer can tell if the learner saw the pattern.

---

## Implementation

The learner implements the technique on their own engagement. Concretely:

1. **Write the engagement context block.** Three to six sentences, no more. Only what is actually known: what dashboards or data rooms exist, what the sponsor said at kickoff, what has *not* been assessed yet. Save as `engagement-context.md`.
2. **Run the prompt in §2.2.** Paste the context verbatim. Do not add instructions that soften the AI (e.g., "be cautious"). The exercise is to let the model produce its default draft so the failure modes are visible.
3. **Save the raw AI draft** as `scqa-ai-draft.md` and do not edit it.
4. **Set the draft aside.** Open a new file `scqa-honest-rewrite.md`. Write the rewrite against the context block, not against the draft. Your working question per paragraph is "what does the engagement actually know?"
5. **Produce the three-column diff** as `scqa-diff.md`. One row per changed sentence. Each row: AI text, reason, honest text. The reason column is the pedagogy; do not skip it.
6. **Produce the diff summary metrics** at the bottom of the diff file. Count unsourced reputational claims removed, invented numbers removed, inferences presented as findings, prescriptive claims with no evidence, sponsor questions restored, out-of-scope questions flagged.
7. **Submit four files together.** Context + AI draft + honest rewrite + diff. Submitting only the rewrite hides the pedagogy.

A learner implementation is ready to use when the engagement folder contains `engagement-context.md`, `scqa-ai-draft.md`, `scqa-honest-rewrite.md`, and `scqa-diff.md`, and when the diff summary metrics are non-zero on at least three of the six rows.

---

## 3. Validation steps

These checks apply to the learner's submission (their AI draft + honest rewrite + diff), not to this reference solution.

1. **Context-only test.** The honest rewrite can be read without reference to the AI draft, and every factual claim in the rewrite traces to a sentence in the engagement context block.
2. **No invented numbers.** Every number in the rewrite is either sourced to the context block, is a placeholder in brackets, or is flagged `[needs-data]`. The AI draft is allowed to carry invented numbers; the rewrite is not.
3. **Three sponsor questions.** The Q section enumerates the actual sponsor questions. Smoothing them into a single rhetorical sentence is a fail.
4. **Out-of-scope paragraph present.** The Q section names the adjacent sponsor questions the engagement will not answer.
5. **Answer is honest about engagement stage.** If the engagement does not yet have a defended answer, the A section says so, and names when the answer will exist. If the engagement does have a defended answer, every component of it is sourced in the diff rationale.
6. **Diff completeness.** Every sentence that moved from draft to rewrite appears in the diff. No silent edits.
7. **Diff rationale quality.** Every row in the diff has a named reason from the four classes (situation inflation / complication dramatisation / question narrowing / answer over-confidence), or a specific named reason ("inferred claim, no evidence in data room").
8. **No softening-back.** The rewrite does not re-introduce the AI's unsourced claims under different phrasing. A reviewer can read the diff and the rewrite side-by-side and find no cases where a dropped claim is re-asserted in a hedged tone.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 12+/18 with no single zero in dimensions 2, 5, 6, or 7.

| # | Dimension | 0 = absent | 1 = present but shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Context block discipline** | Context block includes things not known at engagement stage | Context block is close but has unsourced items | Context block includes only what is actually known, including explicit "not yet assessed" items |
| 2 | **Rewrite traceability** | Rewrite contains claims not in context | Rewrite mostly traces but has 1–2 drifts | Every claim in rewrite traces to the context block or is marked `[needs-data]` |
| 3 | **Situation rewrite** | Reputational claims survive | Softened but not removed | Reputational claims removed; situation is factual |
| 4 | **Complication rewrite** | Dramatic phrasing survives | Softened | Complication phrased at the specificity the data actually supports (QBR summary, not "complaints up sharply") |
| 5 | **Question re-enumeration** | Q collapsed into one sentence | Multiple questions but not sponsor's framing | Three sponsor questions in sponsor's framing + out-of-scope paragraph |
| 6 | **Answer honesty** | Confident three-driver answer with no evidence | Hedged but still over-claims | Answer reflects engagement stage: either defended with cited evidence, or marked working-hypothesis with named test and timeline |
| 7 | **Diff completeness** | Diff absent or partial | Diff covers most changes | Diff covers every change with reason; summary metrics present |
| 8 | **Diff rationale quality** | Reasons generic ("rewritten for clarity") | Reasons specific but not categorised | Each reason tied to one of four failure classes or a specific named issue |
| 9 | **No softening-back** | Dropped claims reappear elsewhere | One reappearance | No dropped claim reappears under hedged phrasing |

Score template:

```
Context block discipline     /2
Rewrite traceability         /2
Situation rewrite            /2
Complication rewrite         /2
Question re-enumeration      /2
Answer honesty               /2
Diff completeness            /2
Diff rationale quality       /2
No softening-back            /2
                            ────
Total                       /18
```

---

## 5. Common mistakes

- **Editing the AI draft in place.** The draft's smooth prose creates editing pressure. Rewrite from the context block, don't edit the draft.
- **Keeping the model's "leading" / "flagship" / "trusted" adjectives.** These are reputational claims disguised as context. If the context block does not establish them, they do not belong in the rewrite.
- **Keeping invented numbers from the draft.** If the context block does not say "97.3%," neither can the rewrite. Placeholders in brackets are correct; invented specificity is not.
- **Smoothing sponsor questions into one rhetorical sentence.** The Q section is where the engagement commits to what it is answering. Smoothing the questions destroys that commitment.
- **Dropping out-of-scope questions.** If the sponsor asked five questions and the engagement is answering three, the other two get named. Silence on them is misleading.
- **Over-confident A section in early-stage engagements.** The honest answer in week two is "working hypothesis, not yet tested, confidence low." Shipping a three-driver answer because it sounds decisive is the single most common failure mode.
- **Submitting rewrite without diff.** The pedagogy is the diff. A clean rewrite with no diff hides whether the learner noticed the pattern.
- **Diff rationale as "rewritten for clarity."** Clarity is not a reason. The reason names the failure class the AI draft committed.
- **Softening-back.** Dropping "sharply" in the complication and re-introducing "significantly" or "considerably" three sentences later. The diff should be absolute on the dropped claim, not negotiated.
- **Treating the exercise as prose craft.** The goal is not a better opener. The goal is a defensible opener and a visible audit of what the model got wrong.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0)** — `MEASURE-2.9` guidance on surfacing AI output inaccuracies; the three-column diff is the engagement-level instantiation. The broader `MEASURE` and `MANAGE` functions anchor the "use AI output as working material, verify before external use" posture. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — relevant when the SCQA opener describes an ML-based product or service and the complication involves model drift, adversarial input, or data poisoning; in those cases the complication section's specificity constraints are stricter. Not load-bearing for the general SCQA exercise. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — threat framework to consult when an engagement's complication involves an ML-stack attack; the honest-rewrite's "what do we actually know" discipline applies especially tightly to attribution claims. Not load-bearing for the general exercise. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- The engagement's context block (what is actually known at the current engagement stage).
- The actual sponsor questions from kickoff, in the sponsor's framing.
- The engagement's working hypothesis at the time of writing, with its confidence level and the named test that will raise or lower confidence.

The SCQA framework originates with Barbara Minto's Pyramid Principle. This solution deliberately does not cite a specific paginated edition, to avoid misattribution; the SCQA structure as described is standard across published management-consulting primers and the learner is expected to cross-reference whichever edition their firm's training uses.
