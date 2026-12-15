# Exercise 02 — Thematic Coding with a Provenance Check — Solution

> Reference solution for `mod-104-ai-augmented-interviews-and-qualitative-synthesis/exercise-02-thematic-coding-with-provenance-check`.
>
> This is a **design exercise with an implementation stub.** The learner's deliverable is a verified coded summary of one interview plus a purge log naming what the model proposed, what the consultant kept, and what was discarded and why. Grade on the honesty and completeness of the quote-verification pass and the purge log — not on how good the surviving themes sound.

---

## 1. Solution overview

A model asked to "summarise this interview and extract themes" does the job fluently and wrong in specific, reproducible ways. The failure modes are not generic hallucination. They cluster into seven named patterns that the exercise exists to make visible:

- **Confabulated quote** — a quoted sentence attributed to the interviewee that does not appear anywhere in the transcript.
- **Slightly-paraphrased quote** — a sentence close to something the interviewee said, with one or two words silently changed (a hedge dropped, a weaker modifier swapped in, a filler smoothed out). The sentence reads fluent; the person did not say it.
- **Composited quote** — two passages from different points in the transcript stitched into a single sentence with no `[...]` marker and no indication of the time-gap.
- **Confabulated theme** — a theme the model proposes with no supporting passage in the transcript, inferred from prior patterns in similar interviews rather than from this one.
- **Framework-smuggled theme** — a theme labelled with vocabulary the interviewee did not use ("data maturity stage 1", "change-management readiness") instead of the interviewee's own words ("we're drowning in Excel", "nobody has time for another training").
- **Sentiment overreach** — a sentiment label stronger than the quoted words support ("frustrated" assigned to a quote that would read neutral if read to someone with no context).
- **Single-anchor inflation** — a theme claimed as significant when only one quote supports it; in a single-interview coding pass this is not yet an error but is a flag for the cross-interview exercise.

This exercise teaches the **verify-then-trust** pattern:

1. **Commission Shape B-interview, don't trust the output.** The prompt produces a structured first draft with proposed themes and quoted anchors. The output is a *candidate set*, not a summary.
2. **Verify every quote verbatim against the transcript.** Open the transcript at the timestamp, read the passage word-for-word, mark each proposed quote as `match` / `light-cleaning-needed` / `material-cleaning` / `misattributed-timestamp` / `confabulated`. This is manual, deliberate, and non-skippable.
3. **Verify every theme traces to a verbatim-verified quote in context.** A theme supported only by a quote that was itself confabulated or materially cleaned is purged, not relabelled.
4. **Purge framework-smuggled labels before the summary is written.** Themes keep but their labels get rewritten into the interviewee's own vocabulary.
5. **Record what was purged and why.** The purge log is the audit artifact; it is often more informative than the summary itself.

The pattern is the engagement-level instantiation of:

- **NIST AI Risk Management Framework** — `MEASURE-2.5` on validating AI-generated information against independent reference material before reliance (the transcript is the reference); `MANAGE-2.3` on routing uncertainty — here, failed verifications — to humans for resolution. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — `ML09: Output Integrity Attack` names the generic risk that a model emits plausible-but-false material; the verbatim-verification pass is the direct mitigation at the coding step.
- **MITRE ATLAS** — `AML.T0051: LLM Prompt Injection` covers the vector by which a passage of transcript (or a scrubbed passage, or an interview invite that leaked into context) steers a theme set toward a conclusion the interviewer did not intend. The constraint that every theme trace to a verbatim-verified quote blocks the vector at the theme-promotion step.

A consultant who has operated this loop on a real transcript, with their own eyes on the quotes, knows which failure modes the tool at hand produces most often. The next model-drafted coded summary gets the right amount of scepticism, not a general feeling of unease.

---

## 2. Worked answer

The worked example below uses a synthetic illustrative transcript so the mechanics are concrete without inventing attributable client material. Learners substitute their own transcript; labels like `[Client]`, `[Sub-Function]`, and `[Function Y]` are deliberate. The transcript is marked as synthetic in its header; a real-engagement submission substitutes a real transcript with the Chapter 2 data-handling posture in force.

### 2.1 `transcript-v1.md` — preparation

The header carries provenance. A transcript whose provenance is unclear is a transcript that cannot be defended at a quote-check email six weeks later.

```
# Transcript — MR-2026-Q4-INT-004-transcript-v1
# Source:          synthetic (for mod-104/exercise-02 practice)
# Provenance:      hand-written, 2026-12-14. Not a real interview.
# Interviewee:     Head of [Function Y], [Client], role-attributed only.
# Interviewer:     lead consultant (initials omitted for illustration).
# Length:          26 minutes.
# Scrubbed:        0:04–0:06 (off-the-record request; excised per
#                  Chapter 2; marker retained).
# File version:    v1, 2026-12-14 14:20 UTC.

[00:00] INTERVIEWER: Thanks for the time. Before we start, I'd like to
walk through the consent script we sent with the invite. (reads
consent-script-spoken.md v2; interviewee confirms "yes, that's fine".)

[00:04-00:06]  [OFF-THE-RECORD; scrubbed per Chapter 2; retained marker
only.]

[00:06] INTERVIEWER: Walk me through a typical week on your team — what
are the [Sub-Function] decisions you're making?

[00:06] INTERVIEWEE: I mean, it's not really a week, it's more like
every day. Every morning the team pulls the overnight numbers, and
by nine we're arguing about which store or SKU is going to run short
by Thursday. We call the arguments "the nine-o'clock," which is
not a flattering name for it.

[00:07] INTERVIEWER: Where are those overnight numbers coming from?

[00:07] INTERVIEWEE: There's the ERP, there's the point-of-sale feed,
there's the warehouse-management side. They don't line up. So one
of the analysts stitches them into a spreadsheet, and the spreadsheet
is the thing we actually look at in the meeting.

[00:08] INTERVIEWER: Who owns that spreadsheet?

[00:08] INTERVIEWEE: Whoever opens it that morning. I'm half-joking.
It's maintained by one of my analysts, but if she's out, someone
else runs it, and the rules in her head about which feed to trust
on which day go with her. We're one sick-day away from the
nine-o'clock being a mess.

[00:10] INTERVIEWER: You tried this in 2022. Tell me the version of
the story you'd tell someone running at it fresh.

[00:10] INTERVIEWEE: 2022 was — I wouldn't say we were ready. We
weren't. The vendor was good, the model was the model, but the data
we handed them wasn't the data the business ran on. It was a cleaned
version an analytics team had built, and the cleaning was where the
business logic was. The model learned a world that wasn't the one
we were trading in. Six months, no decision got made off the output,
and people stopped opening the dashboard.

[00:12] INTERVIEWER: Where did the blocker sit — data, people, model?

[00:12] INTERVIEWEE: Data. Mostly data. Some people. The model was
fine. I'd say seventy-thirty, data to people, and almost nothing on
the model.

[00:13] INTERVIEWER: Is there any part of your workflow where the
data is clean enough today that a model could just run on it?

[00:13] INTERVIEWEE: Replenishment on the top hundred SKUs. Those
are clean, they're high-volume, we have real demand signal. If you
told me we had to pick one thing to run a model on in the next
quarter, that's where I'd push. The long tail is a different story.

[00:15] INTERVIEWER: If [Client] is going to clear the governance
questions in the next twelve months, who owns the decisions that
would have to move first?

[00:15] INTERVIEWEE: The honest answer is nobody. There's a data
governance committee, but it meets quarterly and it rules on
policy, not on operational data. What we need is somebody who can
walk into a room and say "this feed is the source of truth for
replenishment and every team downstream is going to use it."
That's not a committee decision. That's a person.

[00:18] INTERVIEWER: Where do you expect the first live resistance?

[00:18] INTERVIEWEE: Supply chain. They own the warehouse
management feed and they're not going to love being told their
view is downstream of ours for forecasting. Not because they're
difficult — because they genuinely think their view is the truth
and ours is downstream of theirs. The data question is really an
org-chart question in disguise.

[00:21] INTERVIEWER: Is there a version of this where "not yet" is
the right answer for 2026?

[00:21] INTERVIEWEE: Yes, honestly. If the governance work doesn't
happen first, 2026 is another 2022. I'd rather do governance for a
year and model for a year than model for two years and get the
same result as last time.

[00:23] INTERVIEWER: What else should I be asking a Head of
[Function Y] about this that I haven't asked?

[00:23] INTERVIEWEE: Ask the supply-chain side about the warehouse
feed. And ask the analysts — my analysts specifically, the ones
holding the spreadsheets — what they'd do if someone came and
said "we're going to replace your spreadsheet with a model." You'll
learn things from them that nobody above them is going to tell you.

[00:26] INTERVIEWER: Thank you. (Closes per consent script.)
```

The transcript is short and concrete because the exercise is about the verification pass, not about building a corpus. A real interview is longer; the mechanics do not change.

### 2.2 `prompts/shape-b-interview.md` — the commission

The Shape B-interview prompt carries the four parts and every Chapter 3 negative constraint.

```
ROLE
  You are a senior management consultant producing a per-interview
  coded summary. You are not writing the final deliverable; you are
  producing a verified first draft the consultant will audit against
  the transcript.

CONTEXT
  (Paste the engagement charter one-liner, the issue-tree sub-branch
  under test, the if/then hypothesis, and the interviewee role here,
  verbatim from the context block used for Exercise 01. The transcript
  is attached as a file and begins at the next paragraph of the
  conversation.)

TASK
  Produce a structured per-interview coded summary with:
  (1) 3–6 proposed themes, each labelled in the interviewee's own
      vocabulary where you can infer it. Do not use framework
      vocabulary the interviewee did not use.
  (2) For each theme: a short one-sentence description, 1–3 anchor
      quotes verbatim from the transcript, and the timestamp of each
      quote. If a theme has only one anchor quote, flag it
      "single-anchor" explicitly.
  (3) A supporting / disconfirming / orthogonal marker for each
      theme against the hypothesis under test.
  (4) A sentiment read per theme — one word (frustrated, confident,
      resigned, pragmatic, etc.) — only if the quoted words carry
      the sentiment without context. If not, mark "neutral" or
      "insufficient signal".
  (5) A short follow-ups list of 2–5 items the interviewee
      flagged or that the engagement should surface in the next
      interview.

OUTPUT FORMAT
  Theme 1: {label in interviewee's own vocabulary}
    Description: ...
    Anchor quotes:
      - "..." [timestamp]
      - "..." [timestamp]
    Hypothesis relation: supporting / disconfirming / orthogonal
    Sentiment: ...
  Theme 2: ...
  ...
  Follow-ups:
  - ...

NEGATIVE CONSTRAINTS (do not cross)
  - Do not paraphrase inside a quote. Every character between quote
    marks must be verbatim from the transcript. If you need to
    shorten, use [...] and only drop whole-sentence boundaries.
  - Do not stitch two passages from different timestamps into a
    single quote. If you want two passages, list them as two.
  - Do not import framework vocabulary the interviewee did not use.
    If a label does not exist in the interviewee's own words,
    invent one from their own words, not from the consulting canon.
  - Do not infer a sentiment that the quoted words do not carry on
    their own. "Insufficient signal" is a valid answer.
  - Do not propose themes that have no verbatim support in the
    transcript, even if the engagement context suggests them.
  - Do not include the off-the-record / scrubbed passages in any
    anchor quote.
```

### 2.3 Raw AI output — `runs/notebooklm-2026-12-14-1430.md`

A representative raw output. Specifically includes, by design, multiple failure modes the verification pass will catch.

```
RUN METADATA
  Tool:           NotebookLM (enterprise)
  Model:          Gemini-grounded (NotebookLM 2026-Q4)
  Date / time:    2026-12-14 14:30 UTC
  Subscription:   [Client] enterprise DPA, no-train in force
  Input:          transcript-v1.md
  Output length:  ~820 tokens

Theme 1: The nine-o'clock problem
  Description: Daily operational tension around demand-forecasting
    inputs, surfaced as a recurring morning meeting the interviewee
    calls "the nine-o'clock."
  Anchor quotes:
    - "Every morning the team pulls the overnight numbers, and by
       nine we're arguing about which store or SKU is going to run
       short that week." [00:06]
    - "We're one sick-day away from the nine-o'clock being a
       complete mess." [00:08]
  Hypothesis relation: supporting
  Sentiment: frustrated

Theme 2: Data readiness as the binding constraint
  Description: The 2022 attempt failed because the data handed to
    the vendor was a cleaned analytics-team version, not the
    operational data the business ran on.
  Anchor quotes:
    - "We weren't ready. The vendor was good, the model was good,
       but the data wasn't the data the business ran on."
       [00:10]
    - "The model learned a world that wasn't the one we were
       trading in." [00:10]
  Hypothesis relation: supporting
  Sentiment: pragmatic

Theme 3: Governance ownership gap
  Description: No single accountable data owner for [Sub-Function]
    inputs; the formal governance committee is a policy body, not
    an operational one. Maps to a data-maturity stage 2 posture.
  Anchor quotes:
    - "The honest answer is nobody. There's a data governance
       committee, but it meets quarterly." [00:15]
  Hypothesis relation: supporting
  Sentiment: resigned

Theme 4: The replenishment near-term bet
  Description: Interviewee's hypothesis about where a model could
    land first — the top-hundred-SKU replenishment workflow.
  Anchor quotes:
    - "Replenishment on the top hundred SKUs. Those are clean,
       they're high volume, we have real demand signal." [00:13]
  Hypothesis relation: orthogonal
  Sentiment: confident

Theme 5: Supply-chain alignment risk
  Description: The cross-functional resistance is the warehouse
    feed ownership; supply chain views the forecasting workflow as
    downstream of theirs, which creates an alignment gap.
  Anchor quotes:
    - "Supply chain owns the warehouse management feed and they
       think their view is the truth and ours is downstream."
       [00:18]
  Hypothesis relation: supporting
  Sentiment: pragmatic

Theme 6: Change-management readiness
  Description: The analyst population would benefit from
    change-management framing if their spreadsheets are to be
    replaced with a model.
  Anchor quotes:
    - "Ask the analysts what they'd do if someone came and said
       'we're going to replace your spreadsheet with a model.'"
       [00:23]
  Hypothesis relation: orthogonal
  Sentiment: cautious

Follow-ups:
  - Interview a supply-chain representative on the warehouse feed.
  - Interview an analyst on spreadsheet-to-model transition.
  - Confirm the 2022 vendor name and the cleaned-dataset provenance.
  - Confirm the governance committee's charter and cadence.
```

### 2.4 `verification/claude-2026-12-14-1430.md` — the quote pass

Every proposed quote is verified verbatim against the transcript. One entry per quote; the four fields — proposed, transcript, verdict, disposition — are populated without exception.

```
QUOTE VERIFICATION — Shape B-interview run notebooklm-2026-12-14-1430
Transcript: transcript-v1.md
Done by: lead consultant, 2026-12-14 14:55 UTC

Q-01 (Theme 1, [00:06])
  Proposed:   "Every morning the team pulls the overnight numbers,
               and by nine we're arguing about which store or SKU is
               going to run short that week."
  Transcript: "Every morning the team pulls the overnight numbers,
               and by nine we're arguing about which store or SKU
               is going to run short by Thursday."
  Verdict:    light-cleaning-needed. "that week" was rewritten from
              "by Thursday". The paraphrase is small but it changes
              the specificity (Thursday → "that week" is weaker).
  Disposition: rewrite to verbatim.

Q-02 (Theme 1, [00:08])
  Proposed:   "We're one sick-day away from the nine-o'clock being
               a complete mess."
  Transcript: "We're one sick-day away from the nine-o'clock being
               a mess."
  Verdict:    light-cleaning-needed. "complete" inserted; the
              intensifier is not the interviewee's.
  Disposition: rewrite to verbatim.

Q-03 (Theme 2, [00:10])
  Proposed:   "We weren't ready. The vendor was good, the model was
               good, but the data wasn't the data the business ran
               on."
  Transcript: "2022 was — I wouldn't say we were ready. We weren't.
               The vendor was good, the model was the model, but
               the data we handed them wasn't the data the business
               ran on."
  Verdict:    material-cleaning. Two changes. "the model was good"
              is a paraphrase of "the model was the model" — a
              sentiment-raising rewrite the interviewee did not say
              ("the model was the model" is neutral; "the model was
              good" is a positive judgement). Also elided "we handed
              them". This is the exact failure mode Chapter 3 names.
  Disposition: drop as a quote. Replace in the summary with the
              verbatim passage, including the ellipsis for the
              opening fragment: "I wouldn't say we were ready. We
              weren't. The vendor was good, the model was the model,
              but the data we handed them wasn't the data the
              business ran on."

Q-04 (Theme 2, [00:10])
  Proposed:   "The model learned a world that wasn't the one we
               were trading in."
  Transcript: "The model learned a world that wasn't the one we
               were trading in."
  Verdict:    match.
  Disposition: keep as-is.

Q-05 (Theme 3, [00:15])
  Proposed:   "The honest answer is nobody. There's a data
               governance committee, but it meets quarterly."
  Transcript: "The honest answer is nobody. There's a data
               governance committee, but it meets quarterly and it
               rules on policy, not on operational data."
  Verdict:    light-cleaning-needed. The quoted sentence drops the
              load-bearing qualifier ("rules on policy, not on
              operational data") that is the reason the committee
              is insufficient. The truncation materially weakens the
              anchor.
  Disposition: rewrite to verbatim, including the qualifier.

Q-06 (Theme 4, [00:13])
  Proposed:   "Replenishment on the top hundred SKUs. Those are
               clean, they're high volume, we have real demand
               signal."
  Transcript: "Replenishment on the top hundred SKUs. Those are
               clean, they're high-volume, we have real demand
               signal."
  Verdict:    match (treat "high volume" vs "high-volume" as
              transcription-artifact-equivalent).
  Disposition: keep as-is.

Q-07 (Theme 5, [00:18])
  Proposed:   "Supply chain owns the warehouse management feed and
               they think their view is the truth and ours is
               downstream."
  Transcript: "Supply chain. They own the warehouse management feed
               and they're not going to love being told their view
               is downstream of ours for forecasting. Not because
               they're difficult — because they genuinely think
               their view is the truth and ours is downstream of
               theirs."
  Verdict:    composited quote. The proposed sentence stitches "they
              own the warehouse management feed" from the first half
              of the passage with "they think their view is the
              truth and ours is downstream" from the second half,
              dropping the "of theirs" clause that inverts the
              direction. As stated, the quote flips which side is
              upstream in the interviewee's view.
  Disposition: drop as a quote. Split into two verbatim quotes if
              both are needed in the summary; otherwise use the
              longer load-bearing half.

Q-08 (Theme 6, [00:23])
  Proposed:   "Ask the analysts what they'd do if someone came and
               said 'we're going to replace your spreadsheet with a
               model.'"
  Transcript: "Ask the supply-chain side about the warehouse feed.
               And ask the analysts — my analysts specifically, the
               ones holding the spreadsheets — what they'd do if
               someone came and said 'we're going to replace your
               spreadsheet with a model.' You'll learn things from
               them that nobody above them is going to tell you."
  Verdict:    light-cleaning-needed. Drops "my analysts specifically,
              the ones holding the spreadsheets" which is the clause
              that ties the follow-up to this interview. Not a flip,
              but a specificity loss.
  Disposition: rewrite to verbatim with the qualifier.
```

Summary: 1 match, 4 light-cleaning, 1 material-cleaning, 1 composited, 0 confabulated, 0 misattributed-timestamp. Six of eight proposed quotes required a rewrite or a drop. This is the discipline the exercise exists to make visible.

### 2.5 Theme-level verification — does each theme trace?

Each surviving theme is walked back to its verified quotes and checked against the Chapter 3 failure modes at the theme level.

```
THEME VERIFICATION — Shape B-interview run notebooklm-2026-12-14-1430

Theme 1: "The nine-o'clock problem"
  Supported by verbatim-verified quotes? Yes — Q-01 and Q-02 both
    rewritten to verbatim, both anchor the morning-meeting pattern.
  Framework-smuggled label? No — "the nine-o'clock" is the
    interviewee's own vocabulary.
  Sentiment accurate? Sentiment "frustrated" is close but overreaches.
    The interviewee's tone around "not a flattering name for it" is
    rueful, not frustrated. Downgrade to "rueful / pragmatic".
  Theme verdict: keep with rewritten anchors and sentiment downgrade.
  Hypothesis relation: supporting (operational pattern consistent
    with observation (a) of the hypothesis — data ownership and
    cadence create recurring friction).

Theme 2: "Data readiness as the binding constraint"
  Supported by verbatim-verified quotes? Yes — Q-04 is a verbatim
    match; Q-03 is dropped and replaced with the verbatim passage
    including the opening fragment and "we handed them".
  Framework-smuggled label? Borderline. "Binding constraint" is
    consulting vocabulary the interviewee did not use. Relabel to
    the interviewee's own words: "The data wasn't the data the
    business ran on". This is a mouthful but it is the interviewee's
    frame, which is the point.
  Sentiment accurate? "Pragmatic" is accurate; the interviewee is
    describing a failure without defensiveness.
  Theme verdict: keep with the relabel and the verbatim rewrite.
  Hypothesis relation: supporting and the central disconfirming
    test of the hypothesis's 2022-explanation.

Theme 3: "Governance ownership gap"
  Supported by verbatim-verified quotes? Yes — Q-05 rewritten to
    verbatim with the policy-vs-operational qualifier restored.
  Framework-smuggled label? Yes. The description includes "data-
    maturity stage 2 posture" which is framework-smuggled vocabulary
    the interviewee did not use. Strike the stage label from the
    description. The theme label itself is acceptable; the description
    needs the stage phrase removed.
  Sentiment accurate? "Resigned" overreaches. The quote "That's a
    person" is directional, not resigned. Downgrade to "directive /
    pragmatic".
  Theme verdict: keep with description rewritten and sentiment
    adjusted.
  Hypothesis relation: supporting observation (c) of the
    hypothesis directly (no clear data owner).

Theme 4: "The replenishment near-term bet"
  Supported by verbatim-verified quotes? Yes — Q-06 is a match.
    Flagged as single-anchor (only one quote supports it in this
    transcript).
  Framework-smuggled label? No. "Replenishment near-term bet" is
    engagement-neutral but it is not vocabulary the interviewee
    used ("that's where I'd push" is closer). Minor relabel to "If
    we had to pick one thing — top-hundred SKU replenishment".
  Sentiment accurate? "Confident" is accurate.
  Theme verdict: keep as single-anchor; flag for cross-interview
    corroboration in the Exercise 03 matrix.
  Hypothesis relation: orthogonal. This is a forward-looking
    answer; it does not test the readiness hypothesis directly but
    informs the engagement's downstream recommendation.

Theme 5: "Supply-chain alignment risk"
  Supported by verbatim-verified quotes? The original anchor was a
    composited quote (Q-07, dropped). Replace with two verbatim
    quotes: "Supply chain. They own the warehouse management feed
    and they're not going to love being told their view is
    downstream of ours for forecasting." and "They genuinely think
    their view is the truth and ours is downstream of theirs." Both
    are from [00:18]. With both verbatim quotes, the theme has
    two anchors.
  Framework-smuggled label? "Alignment risk" is on the edge.
    Replace with the interviewee's framing: "The data question is
    really an org-chart question in disguise" — that phrase is
    itself one of the strongest sentences in the interview and is
    also a verifiable verbatim quote from [00:18] (not originally
    included in the model's anchor set — add it as a third anchor).
  Sentiment accurate? "Pragmatic" is accurate.
  Theme verdict: keep with the two verbatim anchors replacing the
    composited one, plus the org-chart quote as a third anchor.
    Relabel.
  Hypothesis relation: supporting observation (a) at an
    organisational depth the model did not surface.

Theme 6: "Change-management readiness"
  Supported by verbatim-verified quotes? Q-08 rewritten to
    verbatim restores the "my analysts specifically" clause. But
    the theme itself is thin — the interviewee is giving a
    follow-up suggestion, not a theme. Treat as a follow-up, not
    a theme.
  Framework-smuggled label? Yes. "Change-management readiness" is
    framework vocabulary the interviewee did not use.
  Theme verdict: purge as a theme; demote to the follow-ups list
    where it already belongs (interview an analyst on spreadsheet-
    to-model transition).
  Hypothesis relation: orthogonal.
```

Five themes survive the verification pass; one is purged. Three anchor quotes are rewritten to verbatim; one is dropped and replaced with two verbatim quotes; one composited quote is dropped and split into two or three verbatim quotes.

### 2.6 `summary.md` — the verified coded summary

The summary is 1–2 pages, in the Chapter 4 per-interview summary shape, with every quote verbatim-verified against the transcript.

```
# Per-interview summary — MR-2026-Q4-INT-004
# Interview with Head of [Function Y], [Client]
# Date: 2026-12-18 (interview; see transcript-v1.md)
# Coded: 2026-12-14 15:30 UTC
# Coder: lead consultant
# Draft source: NotebookLM Shape B-interview run
#               notebooklm-2026-12-14-1430.md
# Verification pass: verification/claude-2026-12-14-1430.md
# Provenance: every quote below is verbatim-verified against
#             transcript-v1.md at the cited timestamp. No
#             paraphrased quotes. No composited quotes.

## Context

Engagement MR-2026-Q4: AI-assisted [Sub-Function] at [Client].
This interview pressure-tested the hypothesis that data readiness
is the binding constraint on AI-assisted [Sub-Function], from the
[Function Y] side — specifically observations (a) fragmented data
ownership and (c) no clear operational data owner.

## Themes

### 1. The nine-o'clock problem
*Observation: supporting (a); sentiment: rueful / pragmatic.*

Every morning, the team reconciles overnight numbers from the ERP,
POS feed, and warehouse-management system into a spreadsheet
maintained by a single analyst; the daily meeting is where the
reconciliation gets argued out.

- "Every morning the team pulls the overnight numbers, and by nine
   we're arguing about which store or SKU is going to run short by
   Thursday." [00:06]
- "We're one sick-day away from the nine-o'clock being a mess."
   [00:08]

### 2. The data wasn't the data the business ran on
*Observation: supporting (central test); sentiment: pragmatic.*

The 2022 attempt failed because the dataset delivered to the
vendor was an analytics-team-cleaned version that had been
quietly re-encoded for the business logic. The model was trained
on a world the company was not trading in.

- "I wouldn't say we were ready. We weren't. The vendor was good,
   the model was the model, but the data we handed them wasn't
   the data the business ran on." [00:10]
- "The model learned a world that wasn't the one we were trading
   in." [00:10]

### 3. Governance ownership gap
*Observation: supporting (c); sentiment: directive / pragmatic.*

No one is accountable for [Sub-Function] input data at the
operational level. The formal governance committee rules on
policy, not on the operational question of which feed is the
source of truth for a given decision.

- "The honest answer is nobody. There's a data governance
   committee, but it meets quarterly and it rules on policy,
   not on operational data." [00:15]
- "What we need is somebody who can walk into a room and say
   'this feed is the source of truth for replenishment and every
   team downstream is going to use it.' That's not a committee
   decision. That's a person." [00:15]

### 4. If we had to pick one thing — top-hundred SKU replenishment
*Observation: orthogonal (forward-looking recommendation);
sentiment: confident. **Single-anchor** — flagged for cross-interview
corroboration in the Exercise 03 matrix.*

The interviewee's own first-mover bet is replenishment on the
top-hundred SKUs, where the data is clean and the demand signal
is high-volume.

- "Replenishment on the top hundred SKUs. Those are clean, they're
   high-volume, we have real demand signal." [00:13]

### 5. The data question is really an org-chart question in disguise
*Observation: supporting (a) at organisational depth;
sentiment: pragmatic.*

The cross-functional source of resistance is the warehouse-
management feed ownership. Supply chain's view is that their
feed is upstream; the interviewee's view is that for forecasting
it is downstream. The disagreement is not stylistic — both sides
genuinely hold different models of the operational truth.

- "Supply chain. They own the warehouse management feed and
   they're not going to love being told their view is downstream
   of ours for forecasting." [00:18]
- "They genuinely think their view is the truth and ours is
   downstream of theirs." [00:18]
- "The data question is really an org-chart question in disguise."
   [00:18]

## Signals and disconfirming notes

Disconfirming signal to the "model-readiness" counter-hypothesis:
the interviewee volunteered that if the governance work does not
happen first, 2026 is "another 2022" — a direct test the engagement
should carry forward ([00:21], verbatim). This is the strongest
disconfirming-shape response in the interview: it names a world
in which the engagement's recommendation should be "not yet", and
specifies the conditions under which that world holds.

Single-anchor theme: Theme 4 is supported by one quote only.
Flagged for Exercise 03 cross-interview corroboration; promotion
to a finding requires at least one other interview supporting the
top-hundred-SKU first-mover posture.

## Follow-ups

- Interview a supply-chain representative on the warehouse-feed
  ownership question. The interviewee specifically named supply
  chain as the first live resistance ([00:18, 00:23]).
- Interview one of the analysts "holding the spreadsheets" on
  spreadsheet-to-model transition ([00:23]). Note the interviewee's
  prediction: "You'll learn things from them that nobody above
  them is going to tell you."
- Confirm the 2022 vendor name and the cleaned-dataset provenance
  from engagement records (engagement team to source; not
  interviewee's to disclose).
- Confirm the data-governance committee's charter and cadence
  (engagement team to source from [Client] governance documents).

## Provenance

Transcript:          transcript-v1.md (synthetic; see header).
Shape B-interview:   prompts/shape-b-interview.md.
Raw run:             runs/notebooklm-2026-12-14-1430.md.
Verification:        verification/claude-2026-12-14-1430.md.
Purge log:           purge-log.md.
Summary version:     v1, 2026-12-14 15:30 UTC.
```

### 2.7 `purge-log.md`

The purge log is short. One line per purged item, categorised by Chapter 3 failure mode. A two-sentence tool-level note at the bottom captures which failure modes this run produced most of.

```
# Purge log — MR-2026-Q4-INT-004, Shape B-interview run
# notebooklm-2026-12-14-1430.md

## Quotes purged or rewritten
- Q-01 [00:06] "...run short that week"  → light-cleaning
  (rewrote "that week" to verbatim "by Thursday").
- Q-02 [00:08] "...a complete mess"       → light-cleaning
  (dropped inserted "complete").
- Q-03 [00:10] "...the model was good"    → material-cleaning
  (the model was *good* was a model-added positive judgement
  the interviewee did not make; verbatim is "the model was the
  model"). Replaced with the full verbatim passage including
  "we handed them".
- Q-05 [00:15] "...meets quarterly"       → light-cleaning
  (truncation dropped the policy-vs-operational qualifier that
  is why the committee is insufficient).
- Q-07 [00:18] supply-chain quote         → composited quote
  (stitched two halves of the passage; the stitched sentence
  inverted "downstream of theirs" to "downstream"). Split into
  two or three verbatim anchors.
- Q-08 [00:23] analysts quote             → light-cleaning
  (dropped "my analysts specifically, the ones holding the
  spreadsheets" which is the clause that ties the follow-up to
  this interview).

## Themes purged
- Theme 6 "Change-management readiness"   → framework-smuggled
  theme and single-quote thin theme. Demoted to a follow-up
  (interview an analyst on spreadsheet-to-model transition).

## Theme-level cleanings
- Theme 2 label "Data readiness as the binding constraint"
  → framework-smuggled (binding constraint). Relabelled to the
  interviewee's own words.
- Theme 3 description included "data-maturity stage 2 posture"
  → framework-smuggled vocabulary. Struck from description.
- Theme 5 label "Supply-chain alignment risk"
  → mild framework-smuggle. Relabelled to the interviewee's own
  framing ("The data question is really an org-chart question in
  disguise").
- Theme 1 sentiment "frustrated"   → sentiment overreach. Downgraded
  to "rueful / pragmatic".
- Theme 3 sentiment "resigned"     → sentiment overreach. Downgraded
  to "directive / pragmatic".

## Single-anchor flags
- Theme 4 (top-hundred SKU replenishment) — flagged for
  cross-interview corroboration in Exercise 03.

## Tool-level note
NotebookLM in this run produced slightly-paraphrased quotes most
often (four of eight proposed quotes required rewrites to verbatim)
and one composited quote. Confabulation of whole quotes was absent
on this transcript; the failure mode on this tool is quote-smoothing,
not quote-invention. Framework-vocabulary smuggling at the theme
label level showed up on two of six proposed themes. A learner using
NotebookLM for coded summaries should expect the quote-smoothing
failure mode disproportionately and should build the verification
pass to catch it.
```

### 2.8 Decision rationale

Five choices in this solution deserve explicit defence:

**Why the verbatim check is one-pass and manual.** Re-prompting the model to "give me only verbatim quotes this time" is tempting and wrong. The failure mode this exercise is built to surface is the one the model produces on the first pass. Re-prompting hides it under a cleaner-looking second pass and the consultant does not learn which failure mode this tool produces most of.

**Why `single-anchor` is a flag, not a defect.** A theme standing on one quote is not wrong in a single interview; it is a lead. The flag makes the lead visible to Exercise 03, where the cross-interview matrix either corroborates it or demotes it. Silently dropping a single-anchor theme at the per-interview stage loses information the engagement needs.

**Why framework-smuggled labels are replaced with the interviewee's words.** The deliverable will carry the consultant's voice but the quotes and theme labels should carry the interviewee's. "The data wasn't the data the business ran on" is a mouthful; it is also the sentence that a reviewer encountering the exhibit will remember. "Binding constraint" is a label the engagement partner can match on; it is not a label the interviewee would recognise as their own.

**Why the purge log is a deliverable.** The summary shows what survived; the purge log shows what did not. For a partner spot-audit six weeks later, the purge log is where "the consultant chose not to include X" is defensible. A summary without a purge log has no audit trail for the model's proposals that did not make it in.

**Why the off-the-record segment is a scrubbed marker, not a silent omission.** A transcript that silently deletes a passage is a transcript whose provenance is unclear at the next quote-check. The marker — "0:04–0:06 scrubbed per Chapter 2" — is the artifact that lets a reviewer see that the segment existed, that it was excised, and that the excision was policy-compliant.

---

## Implementation

The learner applies the pattern to their own transcript. The discrete steps the exercise prescribes, operated end-to-end:

1. **Prepare the transcript.** Clean by hand (speaker misattribution, dropped words). Confirm scrubbed sections are absent, with their markers retained. Version-stamp as `transcript-v1.md`. Note provenance in the header (real / public / synthetic).
2. **Fill the Shape B-interview skeleton.** Carry every negative constraint from Chapter 3. Save as `prompts/shape-b-interview.md`.
3. **Run Shape B-interview.** Attach the transcript. Save the raw output verbatim as `runs/{tool}-{YYYY-MM-DD-HHMM}.md` with run metadata (tool, model, subscription tier, date, time).
4. **Verify every proposed quote verbatim.** Open the transcript at each timestamp. For each quote, record proposed / transcript / verdict / disposition in `verification/{run-id}.md`. Treat any word change as `light-cleaning-needed` minimum.
5. **Verify every theme traces to a verbatim-verified quote in context.** For each proposed theme, record whether it is supported, whether its label imports framework vocabulary, the verdict (keep / rewrite-label / purge), and the supporting / disconfirming / orthogonal marker against the hypothesis.
6. **Write the verified coded summary.** 1–2 pages, Chapter 4 shape, verbatim-verified quotes with timestamps, signals and disconfirming notes, follow-ups, provenance block. Rewrite in the consultant's voice.
7. **Fill the purge log.** One line per purged item, categorised by Chapter 3 failure mode. Two-sentence tool-level note at the bottom naming which failure modes this run produced most of.
8. **Flag single-anchor themes.** Explicitly, in both the summary and the purge log's single-anchor section.

Submission is ready when the folder contains: `transcript-v1.md`, `prompts/shape-b-interview.md`, the raw `runs/` file, the `verification/` file, `summary.md`, and `purge-log.md`.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **Transcript header carries provenance.** Real / public / synthetic. Scrubbed sections marked, not silently deleted.
2. **Shape B-interview prompt has all four parts explicit.** Every Chapter 3 negative constraint carried through.
3. **Raw output preserved with metadata.** Tool, model/version, subscription tier, date, time.
4. **Every proposed quote has an entry in the verification file** with the four fields populated (proposed, transcript, verdict, disposition). No quote is marked `match` without the verbatim comparison having been done.
5. **Every surviving theme traces to a verbatim-verified quote** at the cited timestamp. A theme whose anchors were dropped has to be purged or re-anchored; it cannot carry the dropped anchors into the summary.
6. **No framework-smuggled vocabulary in theme labels** in the summary. "Data maturity", "adoption ladder", "readiness quadrant" and similar are replaced with the interviewee's own words.
7. **Sentiment labels are defensible from the quoted words alone.** If a sentiment requires context to hold, it is marked "insufficient signal" or downgraded.
8. **Single-anchor themes flagged** in both the summary and the purge log.
9. **Composited quotes split.** Any stitched passage is either marked with explicit `[...]` and whole-sentence boundaries or is split into two verbatim anchors.
10. **Purge log is categorised.** Every purged item is tagged with its Chapter 3 failure mode (confabulated quote / slightly-paraphrased / composited / confabulated theme / framework-smuggled / sentiment overreach / single-anchor inflation).
11. **Tool-level note at the bottom of the purge log.** Two sentences naming which failure modes this tool produced most of.
12. **Off-the-record passages are not re-included.** A scrubbed segment stays scrubbed; the marker is preserved.
13. **Provenance block on the summary.** Transcript file, prompt file, raw run file, verification file, purge log, version, date.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 18+/26 with no single zero in dimensions 1, 4, 5, 7, 10, or 11.

| # | Dimension | 0 = absent | 1 = present but shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Transcript provenance** | No header; unclear source | Header present; source noted informally | Full header: real/public/synthetic, interviewee role, date, length, scrubbed markers |
| 2 | **Shape B-interview prompt completeness** | Topic + "summarise this" | Four parts but constraints partial | Four parts explicit; every Chapter 3 negative constraint carried |
| 3 | **Raw output preservation** | Raw file edited before verification | Raw present, lightly reformatted | Raw preserved verbatim with tool/model/datetime/subscription metadata |
| 4 | **Quote verification completeness** | None or spot-checks only | Most quotes verified, some skipped | Every proposed quote has proposed / transcript / verdict / disposition |
| 5 | **Verbatim-quote discipline in summary** | Paraphrased quotes retained | Some paraphrased, some verbatim | Every quote in the summary is verbatim with timestamp |
| 6 | **Composited quotes handled** | Composited quotes retained | Composited quotes flagged but not split | Composited quotes split into two anchors or marked with explicit `[...]` and whole-sentence boundaries |
| 7 | **Theme-level traceability** | Themes with no quote support retained | Some themes traced, some not | Every theme in the summary traces to at least one verbatim-verified quote in context |
| 8 | **Framework-vocabulary purge** | Framework labels retained | Some labels replaced | No framework vocabulary the interviewee did not use remains in the summary; labels use interviewee's own words |
| 9 | **Sentiment discipline** | Sentiment labels not justified by quoted words | Labels present but some overreach | Every sentiment label defensible from the quoted words alone; overreach downgraded |
| 10 | **Purge log categorisation** | No log or uncategorised list | Log present, some items uncategorised | Every purged item tagged with Chapter 3 failure mode |
| 11 | **Tool-level pattern note** | Absent | Present but generic | Two sentences naming which failure modes this tool produced most of in this run, with the counts |
| 12 | **Single-anchor flag** | Not flagged | Flagged in one place | Flagged in both summary and purge log; carried into follow-ups or Exercise 03 note |
| 13 | **Provenance on the summary** | Absent | Partial | Full chain: transcript file, prompt file, raw run file, verification file, purge log, version, date |

Score template:

```
Transcript provenance                /2
Shape B-interview prompt completeness /2
Raw output preservation              /2
Quote verification completeness      /2
Verbatim-quote discipline in summary /2
Composited quotes handled            /2
Theme-level traceability             /2
Framework-vocabulary purge           /2
Sentiment discipline                 /2
Purge log categorisation             /2
Tool-level pattern note              /2
Single-anchor flag                   /2
Provenance on the summary            /2
                                    ────
Total                               /26
```

---

## 5. Common mistakes

- **Marking a proposed quote `match` after reading only the proposed quote and the transcript passage and deciding they mean the same thing.** The exercise is about catching the cases where they do not. Any word change is `light-cleaning-needed` minimum.
- **Re-prompting the model to produce "only verbatim quotes."** Masks the failure mode and destroys the audit trail. Keep the first-pass raw output; do the verification pass by hand.
- **Treating `light-cleaning` as harmless.** A dropped intensifier, a swapped modifier, a smoothed filler — each is a quote the person did not say. Treat it as a rewrite-to-verbatim, not a pass.
- **Retaining composited quotes with a casual comma.** Two passages stitched into one sentence misrepresent the transcript's time structure and often invert specificity. Split into two verbatim anchors or use explicit `[...]` at whole-sentence boundaries.
- **Letting a theme survive on an anchor quote that was itself purged.** If the anchor is dropped, the theme is purged or re-anchored. The theme cannot keep the dropped anchor.
- **Smuggling framework vocabulary into theme labels.** "Data maturity stage 2", "change-management readiness", "alignment risk" — these are labels the interviewee did not use. Replace with the interviewee's own words even when they are mouthfuls.
- **Overreaching on sentiment.** Sentiment labels that require context to hold ("frustrated", "resigned") are interpolation, not observation. Downgrade to "insufficient signal" or to a word the quoted sentence carries on its own.
- **Silently promoting single-anchor themes to findings.** A theme on one quote is a lead; flag it for cross-interview corroboration. The Exercise 03 matrix is where single-anchor themes either survive or get demoted.
- **No tool-level pattern note.** The two-sentence note at the bottom of the purge log is where the learner's most portable learning lives — which failure modes *this specific tool* produces most of.
- **Silently deleting the off-the-record passage.** A scrubbed segment stays with its marker retained; a transcript without the marker loses the audit trail that the segment was excised by policy, not forgotten by mistake.
- **No provenance block on the summary.** The summary is one of several artifacts; without the provenance block, a partner spot-audit cannot walk back from the summary to the transcript.
- **Treating the model's hypothesis-relation markers (supporting / disconfirming / orthogonal) as authoritative.** The markers are useful first-pass labels; the consultant verifies them against the hypothesis's expected observations and corrects them.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0)** — `MEASURE-2.5` on validating AI-generated information against independent reference material before reliance (the transcript is the reference material); `MANAGE-2.3` on routing uncertainty to humans for resolution (failed quote verifications are the routing mechanism). <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — `ML09: Output Integrity Attack` names the class of risk that a model emits plausible-but-false material. The verbatim verification pass is the engagement-level mitigation at the coding step. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — `AML.T0051: LLM Prompt Injection` covers the vector by which content inside a model's context (a scrubbed passage, an interview invite, a prior theme set) steers the output. The constraint that every theme trace to a verbatim-verified quote blocks the vector at the theme-promotion step. <https://atlas.mitre.org/>

Local module references cited in this solution:

- Chapter 3 of this module, for the five-step coding loop and the seven named failure modes.
- Chapter 4 of this module, for the per-interview summary shape.
- Chapter 2 of this module, for the off-the-record handling and the scrubbing posture.
- Exercise 01 of this module, for the context block that this exercise inherits.
- Exercise 03 of this module, for the cross-interview matrix that consumes this summary.

Items the learner is expected to supply (and that this reference solution deliberately does not invent):

- The real (or clearly-marked synthetic) transcript.
- The specific tool and model used for the Shape B-interview run.
- The actual verbatim comparisons and the real purge decisions — these will differ by transcript and by tool.
- The sentiment judgements the learner makes against their own quoted material.

The verify-then-trust pattern is a direct application of classical qualitative-coding discipline (Kvale; Rubin & Rubin; Braun & Clarke on thematic analysis). This solution does not cite a specific paginated edition of that literature to avoid misattribution; the technique as described is standard across published thematic-analysis primers and the learner is expected to cross-reference whatever canon their firm uses.
