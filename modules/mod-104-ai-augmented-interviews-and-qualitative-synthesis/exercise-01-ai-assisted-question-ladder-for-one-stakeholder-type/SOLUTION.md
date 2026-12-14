# Exercise 01 — AI-Assisted Question Ladder for One Stakeholder Type — Solution

> Reference solution for `mod-104-ai-augmented-interviews-and-qualitative-synthesis/exercise-01-ai-assisted-question-ladder-for-one-stakeholder-type`.
>
> This is a **design exercise with an implementation stub.** The learner's deliverable is a one-page discussion guide, plus the workpaper artifacts that let an engagement partner audit how the guide reached its final shape: a `context-block.md`, a Shape D prompt, the raw AI candidate set, and a pruning log. Grade on commission-and-prune discipline, not on the elegance of the final questions.

---

## 1. Solution overview

A question ladder is the prep artifact that controls an interview's attention budget. The interviewee gives the engagement a finite amount of time; the ladder decides what that time is spent on. The temptation under AI leverage is to ask the model for "good interview questions" and carry the output into the room. The failure mode is specific and recurrent: the model-generated ladder is longer than one page, framework-smuggled in subtle ways (consulting vocabulary the client is not using), confirmation-biased toward the engagement's working hypothesis, and phrased in the model's voice rather than the interviewer's. The interviewee notices. The engagement loses a round of trust it cannot refill.

This exercise teaches the **commission-and-prune** pattern:

1. **The brief disciplines the commission.** The `context-block.md` names the engagement charter one-liner, the issue-tree sub-branch under pressure-test, the if/then hypothesis, the specific stakeholder type, and the time budget inside the call. Without those, the model's candidate set is generic consulting prose.
2. **Shape D widens, the consultant prunes.** The AI pass produces 15–25 candidate questions grouped by sub-theme and including at least one disconfirming-shape question per group. The consultant then cuts to 8–15, orders them, and rewrites each in their own voice.
3. **The one-page guide is the artifact.** A guide longer than one page is a guide the interviewer cannot read in real time, which means it will be read instead of the interviewee. The one-page constraint is load-bearing.

The pattern maps directly to the risk-management posture the module operates against external guidance:

- **NIST AI Risk Management Framework** — the `GOVERN` function's call for bounded, documented use of AI in sensitive contexts; `MEASURE-2.5` on validating AI-generated artifacts against independent reference material before reliance (here, the charter one-liner and the issue tree are the reference material). <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — `ML09: Output Integrity Attack` names the generic risk that a model emits plausible-but-incorrect material; the pruning pass is the direct engagement-level mitigation.
- **MITRE ATLAS** — `AML.T0051: LLM Prompt Injection` covers the vector by which an upstream document in the prep context (an analyst report, a corporate press release, a social-media post surfaced as "background") steers the model's question set toward an agenda not the consultant's. The constraint that the context block is written by hand and that the candidate set is pruned against the charter blocks that vector at the engagement scale.

A single-shot "generate me interview questions for a CFO" prompt cannot produce an auditable ladder because it has no provenance trail. This exercise builds the trail — brief → prompt → raw output → pruning notes → final guide — so an engagement partner can walk any question on the guide back to its reason for being there.

---

## 2. Worked answer

The worked example below targets a representative engagement so the mechanics are concrete. Learners substitute their own context; everything that follows is an illustration of the shape, not a template to copy verbatim. Labels like `[Client]`, `[Sector]`, and `[Function Y]` are deliberate — the exercise is the mechanics, not the specifics.

### 2.1 `context-block.md` (half page, hand-written)

```
CONTEXT BLOCK — Interview MR-2026-Q4-INT-004
Engagement: MR-2026-Q4 ([Client], [Sector], mid-market)
Interview date (planned): 2026-12-18, 45 minutes
File version: context-block-v1.md, 2026-12-14 09:40 UTC

ENGAGEMENT CHARTER ONE-LINER
  Evaluate whether and where [Client] should invest in AI-assisted
  [Function Y], with a focus on the [Sub-Function] workflow as the
  first-mover hypothesis.

ISSUE-TREE SUB-BRANCH(ES) THIS INTERVIEW PRESSURE-TESTS
  Branch 2 — Data readiness and governance for [Sub-Function].
  Sub-branches in scope for this interview:
    2.1 — Do we have data of the right shape, cadence, and ownership
          to feed an AI model into [Sub-Function]?
    2.3 — What governance would need to change to put that data in
          the model's path?

HYPOTHESIS UNDER TEST (if/then, from mod-102/03)
  "If data readiness is the binding constraint on AI-assisted
   [Sub-Function], then we expect to hear this stakeholder describe:
     (a) fragmented data ownership across [Function Y] and adjacent
         teams,
     (b) limited analytics-team access to [Function Y] data at the
         required cadence,
     (c) no clear data owner responsible for [Sub-Function] inputs,
         and
     (d) at least one concrete recent episode where a decision in
         [Sub-Function] was blocked or degraded because the data
         was not where it needed to be."

INTERVIEWEE
  Role: Head of [Function Y].
  Seniority: Senior director; 9 years at [Client], last 3 in this
             role. Reports to the [Function Y] EVP.
  Known disposition toward the engagement thesis: supportive in
  principle; publicly sceptical of the business case ("we tried this
  in 2022 and the data wasn't ready"). Disposition note sourced
  from the 2026-12-04 kickoff deck, slide 12, verbatim.

TIME BUDGET INSIDE THE 45 MINUTES
  0:00–0:04  Rapport + consent script (Exercise 04 artifact).
  0:04–0:36  Substantive ladder (~32 minutes).
  0:36–0:42  Wrap: "what else should I be asking?" + follow-ups.
  0:42–0:45  Thank, next steps, consent recap.

THREE THINGS I MOST WANT TO LEARN FROM THIS INTERVIEWEE
  1. Where do [Sub-Function] input data live today, and who owns
     them operationally (not nominally)?
  2. What did the 2022 attempt actually run into — data, people,
     or model?
  3. What would have to change about governance (not technology)
     for a 2026 attempt to clear the data-readiness bar?

PRIOR INTERVIEWS ON THIS BRANCH
  MR-2026-Q4-INT-002 — Head of Analytics, 2026-12-11, verified
  summary filed at summaries/int-002-summary.md.
  MR-2026-Q4-INT-003 — CDO, 2026-12-13, verified summary filed at
  summaries/int-003-summary.md. The CDO flagged ownership
  fragmentation as the binding constraint; this interview is the
  pressure-test of that claim from the [Function Y] side.
```

Six features are load-bearing:

- **The charter one-liner is literal.** Any question on the final guide must plausibly serve this sentence. The one-liner is the pruning control in Step 8 of the lesson.
- **Issue-tree sub-branches are named at the sub-branch level,** not the branch level. "Data readiness" is too broad; "data ownership and cadence for [Sub-Function]" is the question the ladder actually asks.
- **The hypothesis is phrased as if/then,** with (a)–(d) expected observations. The disconfirming-shape questions that Shape D generates in §2.3 are the specific tests of (a)–(d).
- **Disposition is sourced.** "Publicly sceptical" is cited to a dated slide; the model-visible context should carry that source so a follow-up question does not assume private information the engagement does not have.
- **The time budget is explicit, in minutes.** The target ladder length (8–15 questions) is a function of the 32 substantive minutes; a ladder of 20 questions is not operable in that budget and the pruning step below cuts to the time.
- **Prior interviews are listed.** The ladder for this fourth interview is deliberately not the ladder for the first — the two prior summaries sharpen what this interview needs to pressure-test and what it can take as given.

The context block is written by hand, before any model is invoked. It is version-stamped and not edited after the Shape D run.

### 2.2 `prompts/shape-d.md` (verbatim to the model)

The Shape D skeleton from Chapter 1 is filled with the context block. Every one of the four parts (role / context / task / constraints) stays explicit, and every negative constraint from the chapter is preserved.

```
ROLE
  You are a senior management consultant preparing a client-interview
  discussion guide for a mid-market engagement. You are not conducting
  the interview; you are widening a candidate question set the lead
  consultant will prune.

CONTEXT
  (Paste the full context block above between <CONTEXT> and </CONTEXT>
  tags, verbatim and unedited, including the hypothesis if/then, the
  stakeholder role and disposition, the time budget, and the prior
  interviews on this branch. Do not paraphrase. Do not infer.)

TASK
  Generate a flat candidate list of 18 interview questions, grouped
  by sub-theme, that:
  (1) Move from broad / safe to narrow / probing within each
      sub-theme (funnel shape).
  (2) Are phrased as the interviewee would hear them, in a plain
      interviewer's voice — short sentences, one idea per question.
  (3) Include at least one disconfirming-shape question per sub-theme
      that could, if answered honestly, contradict the hypothesis
      under test.
  (4) Include an explicit wrap question: "what else should I be
      asking a Head of [Function Y] about this that I have not
      asked?"
  (5) Include at least two questions that pressure-test the
      interviewee's public sceptical position (the 2022 attempt),
      framed as curiosity about what the engagement can learn
      from that attempt — not as challenge.

OUTPUT FORMAT
  Group 1: {sub-theme in the interviewee's own vocabulary where
            you can infer it; otherwise plain English}
    Q1 (broad):         ...
    Q2 (follow-up):     ...
    Q3 (probing):       ...
    Q4 (disconfirming): ...
  Group 2: ...
  Group 3: ...
  ...
  Wrap: ...

NEGATIVE CONSTRAINTS (do not cross)
  - Do not pre-score the questions or recommend an order across
    groups. Ordering is the consultant's call.
  - Do not invent facts about the interviewee, [Client], or the
    2022 attempt that are not in the context block.
  - Do not generate questions that assume a quantitative figure not
    stated in the context. Quant discovery is asked, not asserted.
  - Do not produce leading questions (phrasings that carry an
    answer inside them).
  - Do not produce double-barrelled questions (two questions
    pressed into one sentence).
  - Do not import framework vocabulary the engagement is not using
    ("data maturity stage X", "ladder of adoption", "AI readiness
    quadrant") unless the context block uses it first. If you
    reach for a framework label, use the interviewee's own vocabulary
    instead.
  - Do not include real-time AI-assistant questions ("how will AI
    change your day-to-day"); scope is specifically
    AI-assisted [Sub-Function], data readiness and governance.

OUT-OF-SCOPE HANDLING
  If a sub-theme you would otherwise include falls outside the
  issue-tree sub-branches named in the context, list it under a
  separate "Out of scope — flagged for consultant" section with one
  line of reasoning. Do not drop silently.
```

Five features of this prompt deserve defence:

- **The context goes in verbatim inside tags,** not reworded into the prompt. If the context block is the control, the prompt must not alter it.
- **The number is 18, not "15–25" open-ended.** Asking for 18 keeps the model from oscillating between terse and verbose outputs across runs, which helps the raw file in `runs/` stay comparable across re-prompts.
- **The disconfirming-shape requirement is positional**, not aspirational. "At least one per sub-theme" is testable; "include some disconfirming questions" is not.
- **The "out-of-scope — flagged" section is the escape valve.** Without it, the model will either smuggle the out-of-scope idea into an in-scope group or silently drop a useful sub-theme the consultant would have liked to see. The flag preserves the information.
- **The 2022-attempt clause is specific to this interviewee.** A learner's prompt should carry the equivalent specificity for their own stakeholder — the one sentence in the disposition note that the ladder must honour.

### 2.3 Raw AI output — `runs/claude-2026-12-14-1012.md`

A representative slice of the raw output, abbreviated to the first three groups and the wrap so the pruning step in §2.4 is legible. The actual raw file in a learner submission is saved verbatim with no edits.

```
RUN METADATA
  Tool:           Claude.ai (enterprise, no-train tier)
  Model:          claude-opus-4-7
  Date / time:    2026-12-14 10:12 UTC
  Subscription:   [Client] enterprise DPA in force, no-train confirmed
  Context length: ~6,100 tokens input, 1,400 tokens output

Group 1: Where the data lives today
  Q1 (broad):         Can you walk me through what a typical week of
                      [Sub-Function] decision-making looks like on
                      your team right now?
  Q2 (follow-up):     When your team pulls the inputs for those
                      decisions, where are they pulling them from —
                      is there a primary system, or is it a few
                      stitched together?
  Q3 (probing):       Who on your team actually touches the raw
                      [Sub-Function] inputs, versus who touches the
                      aggregated view?
  Q4 (disconfirming): Is there a part of [Sub-Function] where the
                      data is already in good enough shape that a
                      model could be fed from it tomorrow?

Group 2: Ownership and operational responsibility
  Q5 (broad):         If one of your [Sub-Function] inputs looked
                      wrong on a Monday morning, who would you call?
  Q6 (follow-up):     Is that the same person who would be called
                      about the same input from the [adjacent
                      function] side?
  Q7 (probing):       When ownership is contested, how does it get
                      resolved today — a meeting, an escalation, a
                      standing rule?
  Q8 (disconfirming): Are there inputs where the ownership feels
                      settled and uncontested?

Group 3: What 2022 actually hit
  Q9 (broad):         I know you ran at this in 2022. What was the
                      shape of that attempt, as you remember it?
  Q10 (follow-up):    What were the two or three things that, in
                      retrospect, you wish you had known going in?
  Q11 (probing):      Was the blocker in 2022 the data, the people,
                      or the model — or some combination?
  Q12 (disconfirming): If you ran at the same problem today with the
                       same data, would you expect a different result?
                       If so, what has changed?

Group 4: What governance would need to change
  Q13 (broad):         If we imagined [Client] clearing the governance
                       bar for AI-assisted [Sub-Function] within 12
                       months, what would have to change first?
  Q14 (follow-up):     Who owns the decision to change it?
  Q15 (probing):       Where would you expect the first live resistance
                       to come from?
  Q16 (disconfirming): Is there a version of the governance landscape
                       where the right answer is "don't do this yet"?

Wrap
  Q17: What else should I be asking a Head of [Function Y] about this
       that I have not asked?
  Q18: Who else on your team, or next door to your team, should we
       hear from on [Sub-Function] specifically?

Out of scope — flagged for consultant
  - "How are you thinking about the broader AI adoption curve at
    [Client]?" — flagged. Interesting but outside the data-readiness
    sub-branch; belongs with the [Function Y] EVP or the CDO
    (already interviewed).
  - "Would you support an organisational redesign to centralise data
    ownership?" — flagged. Change-management question; belongs in
    mod-111 scope, not data-readiness pressure-test.
```

The raw output is saved exactly as produced, timestamped, and never overwritten.

### 2.4 `pruning-notes.md` — audit against the four categories in Step 4

The consultant audits the raw output *before* pruning for length. The audit categories are from the exercise brief and are the specific AI-failure modes Shape D produces.

```
AUDIT — Shape D run claude-2026-12-14-1012

(a) Questions that assume a quantitative figure not in the context
    - None of Q1–Q18 assume a figure. (Clean on this axis.)

(b) Questions that import framework vocabulary the engagement is
    not using
    - Q13 uses "governance bar". The engagement has not used that
      phrase. Rewrite to the interviewee's vocabulary:
      "...cleared the governance questions we talked about..."
      instead.
    - Q7 uses "standing rule", which is close to acceptable but is
      vocabulary from the CDO's prior interview, not this
      interviewee's. Replace with "standing agreement" or ask
      open-endedly: "how does it get resolved today?".
    - No stage-model or quadrant vocabulary smuggled. Clean overall
      on framework-smuggling.

(c) Leading or double-barrelled questions
    - Q11 is double-barrelled ("data, the people, or the model — or
      some combination"). Split: ask "where did the blocker sit —
      data, people, model?" then pause; follow up with "or was it
      more than one of those?" as a probe. Record as a split, not a
      cut.
    - Q12 is leading in the "if so, what has changed?" tail. Drop
      the tail; keep the first sentence; let the interviewee
      volunteer the "what has changed" or not.
    - No other leading phrasings. Clean otherwise.

(d) Disconfirming-shape coverage — at least one per sub-theme
    - Group 1: Q4 is disconfirming. Present.
    - Group 2: Q8 is disconfirming. Present but weak (the
      interviewee is unlikely to volunteer uncontested ownership as
      meaningful). Rewrite as: "is there a corner of [Sub-Function]
      where ownership is so settled that the model question is just
      an engineering question, not a governance one?"
    - Group 3: Q12 is disconfirming. Present.
    - Group 4: Q16 is disconfirming. Present and strong.
    - Overall: four sub-themes, four disconfirming questions. The
      constraint held.

OBSERVATION — The model did not import a framework the engagement
is not using, and it hit the disconfirming constraint in every
group. This is a usable raw set.
```

### 2.5 Pruning and ordering — the cut rules

The audit above surfaces no fatal issues, but the ladder is still too long. The 32-minute substantive budget supports 8–12 questions (≈2.5–4 minutes each including the interviewee's answer and any probes), not 18. The pruning note carries the rule used per dropped question.

```
PRUNING NOTES (cut log)

  Q5  — kept (broad opener for Group 2).
  Q6  — kept (the cross-function ownership question is load-bearing
         for hypothesis (a)).
  Q7  — cut. Rule: redundant with Q6 — Q6's follow-up probe already
         opens the resolution-mechanism ground. Freed ~2 minutes.
  Q8  — rewritten and kept (see audit above).
  Q13 — cut as a standalone; folded into the opener of Group 4
         through a reworded Q14.
  Q14 — rewritten: "If [Client] is going to clear the governance
         questions we talked about in the next 12 months, who owns
         the decisions that would have to move first?" — kept.
  Q15 — kept. Testing hypothesis (c) — live resistance is the
         operational version of "no clear owner".
  Q16 — kept. Disconfirming anchor for Group 4; essential.
  Q17 — kept. The wrap "what else?" question is not optional.
  Q18 — cut. Rule: Q17 captures it; adding Q18 doubles the wrap.
         Substituted into the thank-you block: "and before I let
         you go, is there anyone else we should hear from?"
  Out-of-scope set — logged under "flagged for consultant", not
         carried into the guide.

Final ladder count: 10 questions in the substantive block (Q1, Q2,
Q3, Q4, Q5, Q6, Q8-rewritten, Q9, Q10, Q11-split, Q12-trimmed) plus
Q14-rewritten, Q15, Q16, and the wrap Q17. 13 operative questions.
Fits the 32-minute budget with ~2.5 minutes per question.

JUSTIFICATION FOR ANY QUESTION KEPT DESPITE WEAK CHARTER LINK
  None. Every kept question maps to one of the four expected
  observations (a)–(d) in the hypothesis or to the wrap.
```

### 2.6 Voice rewrite — the per-question pass

The pruned set still carries the consulting-voice rhythm. The voice rewrite is the consultant walking each question and asking: *is this how I would say it out loud?* The pass is short and specific; the goal is not better questions but questions the interviewer can ask naturally.

```
VOICE REWRITES (model voice → interviewer voice)

  Q1 (broad) was:
    "Can you walk me through what a typical week of [Sub-Function]
     decision-making looks like on your team right now?"
  Rewritten:
    "Walk me through a typical week on your team — what are the
     [Sub-Function] decisions you're making?"

  Q4 (disconfirming) was:
    "Is there a part of [Sub-Function] where the data is already
     in good enough shape that a model could be fed from it
     tomorrow?"
  Rewritten:
    "Is there any part of your workflow where the data is clean
     enough today that a model could just run on it?"

  Q9 (broad) was:
    "I know you ran at this in 2022. What was the shape of that
     attempt, as you remember it?"
  Rewritten:
    "You tried this in 2022. Tell me the version of the story you'd
     tell someone running at it fresh."

  Q11 (split) was:
    "Was the blocker in 2022 the data, the people, or the model —
     or some combination?"
  Rewritten (two separate asks):
    (first) "In 2022 — where did the blocker sit? Data, people,
     model?"
    (probe) "Or was it more than one of them pulling on each
     other?"

  Q16 (disconfirming) was:
    "Is there a version of the governance landscape where the
     right answer is 'don't do this yet'?"
  Rewritten:
    "Is there a version of this where 'not yet' is the right
     answer for 2026?"
```

The other questions were short and plain enough that no rewrite was needed. A learner should expect to rewrite between a quarter and half the kept questions.

### 2.7 `discussion-guide.md` — the one-page artifact

The guide is one page. The top block re-reads the context in 4 lines, the ladder is in the order the interviewer will ask it, and the closing block holds the "what else?" question and a consent-script reminder. Probes are sub-bullets under the questions that deserve a two-step follow-up.

```
DISCUSSION GUIDE — Interview MR-2026-Q4-INT-004
Head of [Function Y], [Client], 2026-12-18, 45 minutes.
Provenance: derived from Shape D run claude-2026-12-14-1012.md;
finalised 2026-12-14 11:08 UTC.

TOP BLOCK (read before the call starts — 15 seconds)
  Charter: AI-assisted [Sub-Function] at [Client], first-mover pass.
  Branch 2: data readiness and governance; today is the [Function Y]
            side of the CDO's ownership-fragmentation claim.
  Hypothesis: data readiness is the binding constraint.
  Interviewee: 9 years at [Client], 3 in role. Supportive in principle;
              publicly sceptical ("we tried this in 2022"). Three things
              to learn: where the data lives, what 2022 actually hit,
              what governance has to move.

CONSENT (read Exercise 04 spoken script; confirm yes before continuing)

SUBSTANTIVE LADDER (32 minutes)

  Where the data lives today
    1. Walk me through a typical week on your team — what are the
       [Sub-Function] decisions you're making?
    2. When your team pulls inputs for those decisions, is it from
       one primary system or a few stitched together?
       - probe: which of those is the "real" source if the numbers
         disagree?
    3. Who on your team actually touches the raw [Sub-Function]
       inputs, versus the aggregated view?
    4. Is there any part of your workflow where the data is clean
       enough today that a model could just run on it? (disconfirming)

  Ownership and operational responsibility
    5. If one of your [Sub-Function] inputs looked wrong on a
       Monday morning, who would you call?
    6. Is that the same person who'd be called about the same
       input from the [adjacent function] side?
       - probe: when the two sides disagree, who wins?
    7. Is there a corner of [Sub-Function] where ownership is so
       settled that the model question is just an engineering
       question, not a governance one? (disconfirming)

  What 2022 actually hit
    8. You tried this in 2022. Tell me the version of the story
       you'd tell someone running at it fresh.
    9. In 2022 — where did the blocker sit? Data, people, model?
       - probe: or was it more than one of them pulling on each
         other?
   10. Looking at 2022 from today — would you expect a different
       result on the same data? (disconfirming)

  What governance would need to change
   11. If [Client] is going to clear the governance questions we
       talked about in the next 12 months, who owns the decisions
       that would have to move first?
   12. Where do you expect the first live resistance?
   13. Is there a version of this where "not yet" is the right
       answer for 2026? (disconfirming)

WRAP (6 minutes)
   14. What else should I be asking a Head of [Function Y] about
       this that I have not asked?
       (then: "and before I let you go, is there anyone else we
        should hear from?")

CLOSE (3 minutes)
  Thank; confirm follow-ups ([specific item the interviewee
  flagged]); re-state retention and revocation terms per the
  Exercise 04 consent script; end recording.

PROVENANCE FOOTER
  Derived from Shape D run claude-2026-12-14-1012.md. Pruning
  notes: pruning-notes.md v1. Voice-rewrite pass: 2026-12-14.
  Consent script in force: consent-script-spoken.md v2.
```

### 2.8 Charter cross-check

Walked the final guide against the charter one-liner. Every question maps to a hypothesis observation (a)–(d) or to the wrap. Q7 (the disconfirming question about settled ownership) is the weakest charter link — it tests the *null* for hypothesis (a). It stays because without it, the ladder is confirmation-biased: the interviewee can only disconfirm the hypothesis on cadence/access axes, not on the ownership axis the CDO flagged. Logged in `pruning-notes.md`.

### 2.9 Decision rationale

Four choices in this solution deserve explicit defence:

**Why Shape D is a widening pass, not a "write me the guide" pass.** The widening is where AI leverage is highest; the ordering, pruning, and voice are where human judgement is highest. Collapsing the two (asking the model for a finished guide) is the single most common failure mode and produces the generic consulting-voice ladders this module is built to prevent.

**Why the context block is written by hand.** A context block generated by the model is drawn from the model's priors and will confabulate — a plausible 2022 attempt that did not happen, a plausible disposition the stakeholder does not hold. The context is the control variable; the consultant owns it.

**Why the raw output is preserved.** A partner spot-audit of the finished guide must be able to walk back to the model's raw proposal and the pruning note that cut or kept each question. "The consultant decided" is a defensible answer; "the model suggested" is also a defensible answer; "the model decided" is not.

**Why the voice rewrite is non-optional.** The AI-widened ladder reads fluently on a page and awkwardly in the room. Rewriting each kept question in the interviewer's voice is the cheap fix that prevents the "you sounded like you were reading from a script" post-interview complaint.

---

## Implementation

The learner applies the pattern to their own engagement context. The discrete steps the exercise prescribes, operated end-to-end:

1. **Write the context block by hand.** No AI assist. Charter one-liner, issue-tree sub-branch(es), if/then hypothesis, interviewee role + seniority + disposition, time budget, three things to learn, prior interviews on this branch. Save as `context-block.md`, version-stamped.
2. **Fill the Shape D skeleton.** Paste the context block verbatim inside tags. Preserve the four parts and every negative constraint. Add the engagement-specific clauses (e.g. the equivalent of the 2022-attempt clause). Save as `prompts/shape-d.md`.
3. **Run Shape D through one enterprise or no-train-tier assistant.** Save the raw output as `runs/{tool}-{YYYY-MM-DD-HHMM}.md` with run metadata (tool, model/version, subscription tier, date, time). Do not edit the raw output.
4. **Audit the raw output against the four categories** in `pruning-notes.md`: (a) quant-figure assumptions, (b) framework-vocabulary smuggling, (c) leading / double-barrelled phrasings, (d) disconfirming-shape coverage per sub-theme. Record each finding with the exact question.
5. **Prune to 8–15 operative questions.** Record a cut rule per dropped question. Keep at least one disconfirming-shape question. Fit the time budget.
6. **Order broad-to-narrow within sub-themes; safe-to-probing overall.** Close with the "what else?" question.
7. **Voice-rewrite each kept question.** Short sentences, one idea per question, the way you would say it. Attach probes as sub-bullets for the 2–4 questions that deserve a two-step follow-up.
8. **Assemble the one-page guide** with top block, ladder, closing block, and a provenance footer naming the Shape D run file and the finalisation date.
9. **Cross-check against the charter.** Strike or justify any question that does not serve the charter one-liner.

The submission is ready when the workpaper folder contains: `context-block.md`, `prompts/shape-d.md`, the raw `runs/` file, `pruning-notes.md`, and `discussion-guide.md`.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **One-page constraint.** `discussion-guide.md` prints to one page (standard typography, 10–11 pt, 1-inch margins). A guide that overflows is a guide the interviewer cannot read in the room.
2. **Four Shape D parts are explicit.** `prompts/shape-d.md` carries role / context / task / constraints as labelled sections. A prompt that merges them is not Shape D.
3. **Disconfirming-shape question present.** At least one per sub-theme in the finished guide, not only in the raw candidate set. A disconfirming question that was cut during pruning has to be replaced by another disconfirming question in the same sub-theme.
4. **No framework-vocabulary smuggling in the finished guide.** The guide does not import "data maturity stage X", "adoption ladder", "AI readiness quadrant", or similar unless the engagement is already using that vocabulary. The context block is the arbiter of what vocabulary the engagement is using.
5. **No leading or double-barrelled questions in the finished guide.** Leading phrasings carry the answer inside them. Double-barrelled phrasings press two questions into one sentence; the correct resolution is to split them.
6. **Voice-rewrite happened.** At least a third of the kept questions carry a different phrasing from the raw AI output. A guide that reproduces the raw questions verbatim has not been rewritten in the interviewer's voice.
7. **Raw output preserved.** `runs/{tool}-{YYYY-MM-DD-HHMM}.md` is present with metadata and is not edited.
8. **Cut rules recorded.** `pruning-notes.md` names every dropped question and the rule used (redundant, out-of-scope, framework-smuggled, double-barrelled, leading, budget-cut).
9. **Charter cross-check logged.** Any question kept despite a weak charter link has a one-line justification.
10. **Wrap question is the "what else?" ask.** Not optional; not rewritten past the point of recognition.
11. **Provenance footer on the guide.** Names the Shape D run file and the finalisation date.
12. **Consent-script reference.** The guide names the Exercise 04 artifact by file reference; it does not reproduce the consent script in the guide itself.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 16+/24 with no single zero in dimensions 1, 2, 5, 6, or 7.

| # | Dimension | 0 = absent | 1 = present but shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Context-block discipline** | Freeform topic, no charter or hypothesis | Charter + topic, no if/then hypothesis | All six features: charter one-liner, issue-tree sub-branch(es), if/then hypothesis, role+seniority+disposition (sourced), time budget, three things to learn |
| 2 | **Shape D prompt completeness** | Topic + "write me interview questions" | Four parts present but constraints partial | Four parts explicit; every negative constraint preserved; engagement-specific clause present |
| 3 | **Raw-output preservation** | Raw output edited before pruning | Raw output present, lightly reformatted | Raw output preserved verbatim with tool/model/datetime/subscription metadata |
| 4 | **Audit against four categories** | None | Two or three categories addressed | All four (quant-figure assumption, framework-smuggling, leading/double-barrelled, disconfirming coverage) addressed with specific question numbers |
| 5 | **Pruning discipline** | Fewer than 8 or more than 15 questions kept without justification | Within range but no cut rules recorded | 8–15 questions, cut rule per dropped question, time-budget math carried |
| 6 | **Disconfirming-shape coverage** | None in the finished guide | One in total | At least one per sub-theme in the finished guide, not just the raw set |
| 7 | **Voice rewrite** | Raw questions reproduced verbatim | Some rewriting, same rhythm | At least a third of kept questions rewritten; short sentences; probes as sub-bullets where warranted |
| 8 | **One-page constraint** | Overflows one page | Fits with crammed typography | Fits comfortably at standard typography; readable at a glance |
| 9 | **Charter cross-check** | Not performed | Mentioned, not applied | Every retained question maps to a hypothesis observation or the wrap; weak-link justifications logged |
| 10 | **Provenance footer** | Absent | Named run file only | Named run file, pruning-notes version, consent-script reference, finalisation date |
| 11 | **File-set completeness** | Fewer than three of the five required files | Four files, one missing or mislabelled | All five: context-block, Shape D prompt, raw run, pruning notes, discussion guide |
| 12 | **Reviewer round-trip** | Reviewer cannot trace a question on the guide back to its reason for being there | Traceable with effort | Any question on the guide walks back to the raw candidate set and the pruning note in under a minute |

Score template:

```
Context-block discipline          /2
Shape D prompt completeness       /2
Raw-output preservation           /2
Audit against four categories     /2
Pruning discipline                /2
Disconfirming-shape coverage      /2
Voice rewrite                     /2
One-page constraint               /2
Charter cross-check               /2
Provenance footer                 /2
File-set completeness             /2
Reviewer round-trip               /2
                                 ────
Total                            /24
```

---

## 5. Common mistakes

- **Asking the model to write the finished guide.** Collapses the widen-and-prune move into a single pass and loses the pruning discipline. The model should produce a candidate set; the consultant produces the guide.
- **Letting the model write the context block.** The context is the control variable. A model-drafted context carries confabulated specifics (a 2022 attempt that did not happen, a disposition the stakeholder does not hold) and contaminates everything downstream.
- **Editing the raw output file.** Once the raw run is edited, there is no audit trail. Save the raw file verbatim; do the pruning in `pruning-notes.md` and the final guide.
- **Cutting the disconfirming-shape questions.** Novice consultants cut them because they feel adversarial. They are the questions that keep the engagement from confirmation-biased findings. Keep at least one per sub-theme.
- **Writing a 20-question ladder for a 30-minute substantive budget.** Over-stuffing the guide means rushing the interviewee; the interviewee notices. Eight honest questions beat 15 crammed ones.
- **Smuggling framework vocabulary.** "Data maturity stage 1" is a label the interviewee does not use. The ladder's vocabulary is the interviewee's vocabulary. If the AI reaches for a framework label, replace it.
- **Leading and double-barrelled questions.** Leading phrasings ("how is AI helping your team?") presuppose the answer. Double-barrelled phrasings press two questions into one and produce ambiguous answers. Split or rewrite.
- **Skipping the voice rewrite.** The AI-widened ladder reads fluent and asks awkward. Rewrite each kept question in the way you would say it, out loud, to a person.
- **No provenance footer.** A guide without a provenance footer breaks the partner spot-audit. Name the Shape D run file and the finalisation date.
- **No cut rules recorded.** A pruning note without a reason per cut is not an audit. Record the rule — redundant, out-of-scope, framework-smuggled, budget-cut, leading, double-barrelled.
- **Treating the guide as the only deliverable.** The guide is one of five artifacts. The context block, the prompt, the raw run, and the pruning notes are workpapers; they travel with the guide.
- **Reusing another stakeholder's guide.** The same sub-branch asked to a CFO is a different question than asked to a frontline manager. Re-run the exercise per stakeholder.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0)** — the `GOVERN` and `MEASURE-2.5` functions on documented, bounded AI use and on validating AI artifacts against independent reference material before reliance. The context-block-as-control and the pruning-against-charter pass are the engagement-scale operationalisation. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — `ML09: Output Integrity Attack` names the class of risk that model output is plausible but incorrect. The audit-and-prune pass is the engagement-level mitigation. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — `AML.T0051: LLM Prompt Injection` covers the vector by which upstream content in a model's prompt steers output toward an agenda the operator did not intend. The hand-written context block and the pruning-against-charter pass block that vector at the engagement scale. <https://atlas.mitre.org/>

Local module references cited in this solution:

- Chapter 1 of this module, for the Shape D skeleton and the interview lifecycle.
- `mod-102/03` (hypothesis pre-wiring), for the if/then hypothesis structure used in the context block.
- `mod-101/02` (operating contract), for the charter one-liner used as the pruning control.
- Exercise 04 of this module, named by reference in the discussion guide's consent block.

Items the learner is expected to supply (and that this reference solution deliberately does not invent):

- The engagement's actual charter, issue tree, hypothesis, and interviewee context.
- The specific tool used to run Shape D, its version, and the DPA / no-train posture in force.
- The real pruning notes and voice rewrites — these will differ by engagement and by interviewer.

The commission-and-prune pattern is a direct application of the classical responsive-interviewing canon (Kvale; Rubin & Rubin). This solution does not cite a specific paginated edition of that literature to avoid misattribution; the technique as described is standard across published qualitative-methods primers and the learner is expected to cross-reference whatever canon their firm uses.
