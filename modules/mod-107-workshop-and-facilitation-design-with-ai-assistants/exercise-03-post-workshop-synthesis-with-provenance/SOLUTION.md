# Exercise 03 — Post-Workshop Synthesis With Provenance — Solution

> Reference solution for `mod-107-workshop-and-facilitation-design-with-ai-assistants/exercise-03-post-workshop-synthesis-with-provenance`.
>
> This is a **design exercise with runnable artifacts**. The learner's deliverable is a full Chapter-4 synthesis loop end-to-end: hand-written synthesis brief; three raw AI drafts (themes, decisions, actions); a 3–8 page synthesis with four sections in participant voice; a provenance log with one row per verifiable unit; and a test log applying the five Chapter-4 synthesis tests to each item. Grade on participant-voice fidelity and transcript traceability, not on prose polish.

---

## 1. Solution overview

The post-workshop synthesis is the workshop's only durable artifact. Participants carry away memory; the synthesis is what the engagement, the sponsor, the participants who could not attend, and the implementation team twelve weeks later all reach for. The three AI-amplified failure modes the Chapter 4 discipline targets:

- **Consultant-imposed structure.** The AI, asked to "synthesise", produces a well-structured essay built around a thesis. Participants read it later and recognise the thesis but not themselves. Trust erodes.
- **Voice homogenisation.** Three participants with three distinct framings are flattened to one framing. The participant who got flattened knows they did. The AI amplifies this because clean, readable prose is its default and participant-voice preservation is not.
- **Decision drift.** The group reached decision X with specific caveats and one dissenting view noted. The synthesis records decision X without caveats and without the dissent. Six weeks later the dissent becomes relevant and the engagement cannot defend the record.

The fix for all three is one discipline: **participant-voiced themes with traceable provenance back to specific transcript exchanges; decisions logged with their rationale and their dissents, named by participant; action items with named owners, dates, and the decision they support.** The AI is a substantial labour-saver inside this discipline — it drafts theme candidates, surfaces evidence, assembles action lists — but the discipline is what makes the synthesis honest, not the AI.

Seven elements make a well-formed synthesis:

1. **A hand-written synthesis brief** — before the model sees the transcript — naming the workshop, the audience of the synthesis, the decisions the consultant believes the workshop reached, the distinctive vocabulary the room used, the dissenting voices worth preserving, and the format.
2. **A clean transcript** — the scribe's cleanup pass has corrected technical vocabulary, participant names, and obvious speaker-attribution errors before the model sees it.
3. **Three raw AI drafts** (candidate themes, decision log, action-item extraction), each pasted unedited to `raw-ai-outputs/` with tool/model/date metadata.
4. **The five synthesis tests applied per candidate item** — vocabulary, traceability, disagreement-preservation, quiet-voice, action-rationale — with pass/fail/partial and a one-line note per item.
5. **A rewritten synthesis in four sections** — Decisions, Themes, Action Items, Open Questions — with every theme carrying at least one verbatim timestamped quote, every decision carrying its dissent, every action item tied to a decision.
6. **A provenance log** — one row per verifiable unit, with `id`, `label`, `transcript_refs` (3–5 refs with timestamps + speakers), `drafted_by` (consultant + model + date), `voice_check`, `verified_by`, `verified_on`, `notes`.
7. **A pause-and-re-read self-verify pass** — 15 minutes away from the files, then a cold re-read against the transcript to catch drift the drafting pass missed.

The AI-specific failure modes the discipline targets:

- **The "the group converged on X" smoothing.** When the transcript shows four participants in favour and one against twice, the model writes "the group converged on X" and drops the dissent. The counter is the disagreement-preservation test: rewrite to "the group decided X on a 4–1 split, with [participant] maintaining the dissent that [verbatim quote]".
- **Vocabulary cleanup.** The model prefers its own register. The room said "the Hannah point"; the model writes "operational governance considerations around Services division oversight". The counter is the vocabulary test: substitute back to the room's phrasing even when it reads less polished on the page.
- **Quiet-voice replication.** The transcript carries speaking-volume bias (60-70% of airtime to 30-40% of participants). Synthesis drafted from the transcript alone will replicate it. The counter is the facilitator's running notes and the quiet-voice test: who spoke the least; what was their one most important comment; where in the transcript is it.
- **Action items without rationale.** The model will enumerate action items from the transcript; without the discipline of tying each to a decision, action items become a to-do list unmoored from the decisions that justified them.

This solution carries the technique on the same worked example from Exercises 01 and 02 — the DiversiCo one-day workshop — with a notional 8 000-word synthetic transcript. The transcript is labelled synthetic for the exercise; a learner would use their own real-or-public transcript. The discipline is a direct instantiation of **NIST AI RMF** `MEASURE-2.9` (surfacing inaccuracies), `GOVERN-1.5` (accountable records of AI-assisted content), and `MAP-3.5` (document outputs and dependencies). The transcript's consent and retention position implements the Chapter-5 disclosure boundary.

---

## 2. Worked answer

The worked example runs against the DiversiCo workshop. The transcript (not included in this document, for scale reasons) is a synthetic 8 000-word 09:00–17:00 record with seven participants (Chen, Abenhaim, Raman, O'Brien, Maren, Park, Patel, Novak — and Tom Reilly facilitating). The transcript carries two explicit decisions, one deferred decision, five candidate themes, nine action items, and three open questions. Dissents are preserved.

### 2.1 `synthesis-brief.md` — written before model exposure

```markdown
# Synthesis brief — DiversiCo AI operating-model workshop
Written: 2026-01-26, 19:00 (same evening as the workshop)
Workshop: 2026-01-26, 09:00–17:00, DiversiCo HQ, Boardroom 4.

## Audience

Primary: the eight participants (Chen, Abenhaim, Raman, O'Brien, Maren,
Park, Patel, Novak) + implementation team (Reilly + two engagement
analysts).
Secondary: the DiversiCo board (summary sent to board secretary per
Chen's close commitment).
Tertiary: any week-10+ reader who needs to trace back why the chosen
shape was chosen.

## Decisions the workshop reached (as I remember them, pre-model)

1. **Policy coherence defined as "cross-division answer consistency
   PLUS standing-policy fit"**, not the narrower "one-answer-per-
   vendor-question" that Raman initially floated. Decided at approx.
   10:50 after the Novak intervention via the [CHALLENGE] template.
   Dissent: Raman maintained the narrow definition would have been
   acceptable for year one; she accepted the broader definition on
   the record.

2. **Shape (C) — Hybrid — selected, with the standing-policy guardrail
   explicitly given teeth.** Decided at approx. 15:40 after the
   afternoon dot-vote and justification round. 4–1 among those
   voting; Maren dissented in favour of (B).

3. **Priya Raman named as eighteen-month sponsor of the chosen shape**,
   with Novak holding standing-policy-with-teeth authority as an
   explicit sub-mandate. Decided at approx. 16:15.

4. **Deferred: specific Q1 pilot portfolio.** Chen asked for it in two
   weeks; the engagement will return with the portfolio proposal on
   2026-02-09. Explicitly deferred; not dropped.

## Distinctive vocabulary the room used (preserve verbatim)

- "picking our shape" (not "selecting an operating model").
- "the Hannah point" (the engagement's internal shorthand for Novak's
  governance concerns; room adopted it mid-morning).
- "standing-policy fit" and "with teeth" — Novak's phrasing, picked
  up by O'Brien and Abenhaim.
- "model vs track-record" — the dispute shape Reilly named via the
  [PATTERN-NAME] template around 10:00; room referenced it later.
- "one-answer" (short for "one-answer-per-vendor-question") — Raman's
  original phrasing; retained in the Themes section as the shorthand
  for her earlier proposal.
- "sponsor-of-the-sponsor" — Chen's phrasing at the close.

## Dissenting voices worth preserving

- **Maren's dissent on the shape vote.** He voted for (B) Federated
  explicitly; argued that (C) would degrade to (B) with extra
  overhead. His argument is in the record and the synthesis carries
  it by name.
- **Raman's dissent on the policy-coherence definition.** She
  accepted the broader definition but maintained the narrower would
  have been acceptable for year one. On record.
- **Abenhaim's partial dissent on the capex implications.** He did
  not block the shape decision but flagged that the Q2 capex
  implications of (C) with teeth are higher than (B); he will take
  that view into the board summary.

## Format

- 3–8 pages (target 5–6).
- Four sections: Decisions, Themes, Action Items, Open Questions.
- Provenance appendix with one row per verifiable unit.
- AI-use footer in the Chapter-5 shape.
```

### 2.2 `raw-ai-outputs/` — the three raw AI drafts

Three raw files, each named with tool/model/date metadata:

- `raw-ai-outputs/d1-themes-claude-opus-4-7-2026-01-26-2010.md`
- `raw-ai-outputs/d2-decisions-claude-opus-4-7-2026-01-26-2025.md`
- `raw-ai-outputs/d3-actions-claude-opus-4-7-2026-01-26-2040.md`

Each file preserves the full raw model output, unedited, with the prompt at the top. The prompts used (abbreviated for this doc):

**D1 — candidate themes prompt:**
```
Given the attached transcript (DiversiCo AI operating-model workshop,
2026-01-26), propose 8–12 candidate themes grounded directly in the
transcript. For each theme: a one-line name using the vocabulary the
room used; 3–5 supporting transcript exchanges cited by timestamp and
speaker; a one-sentence summary of the theme as the room (not the
consultant) would state it. Do NOT collapse near-duplicate themes; I
will do that in the judge step. Mark any theme where you are
summarising rather than quoting participant positions.
```

**D2 — decision log prompt:**
```
Identify every point in the transcript where (a) a decision was
explicitly reached (watch for 'so we agree', 'let's lock this in',
'the decision is', or any participant naming the decision explicitly)
or (b) a decision was explicitly deferred to a later session. For
each: the decision as stated in the room; the one-sentence rationale
stated in the room; the dissent stated in the room (if any), named by
participant; the timestamp. Do not infer decisions that were implicit
— mark implicit decisions separately.
```

**D3 — action-item extraction prompt:**
```
Extract every action item spoken aloud in the transcript. For each:
the action in one sentence; the named owner as explicitly stated; the
deadline or timeline as explicitly stated; the decision or theme it
supports; the timestamp. List only actions explicitly spoken with a
named owner — do NOT propose actions the group implicitly should have
taken.
```

The raw D1 output produced 11 candidate themes; D2 produced 3 explicit decisions + 1 deferred + 2 marked-implicit; D3 produced 9 action items. Representative excerpts (the reference `test-log.md` runs the five tests against these):

**D1 raw excerpts (verbatim from the model):**

> **Theme 1 — Policy coherence: the operational definition debate**
> Supporting exchanges:
> - [09:34:12, Raman] "What if we defined it narrowly — one answer
>   per vendor question, not full standing-policy fit."
> - [10:02:45, Maren] "That seems workable for year one."
> - [10:38:08, Novak] "If one division can't operate against the
>   answer you gave the vendor, it's not coherence; it's a
>   memo."
> - [10:47:22, Reilly] "The room has heard both; are we settling
>   on the broader definition with Hannah's teeth, or on the
>   narrow one Priya proposed?"
> - [10:49:51, O'Brien] "Broader, with teeth. The narrower one
>   doesn't survive the escalations we already have on the
>   books."
> Summary as the room would state it: "We spent 90 minutes on what
> 'policy coherence' means. Priya's narrow definition was defensible
> but Hannah's governance concerns — which none of us wanted to
> re-open in year two — needed the broader definition with teeth."

> **Theme 7 — The capex envelope for shape (C) with teeth**
> *[AI note: this theme summarises rather than quotes; Abenhaim
> discussed capex in general terms without direct quotes I could
> isolate cleanly.]*
> Supporting exchanges:
> - [13:45:09, Abenhaim] "If we're giving the standing policy teeth,
>   the enforcement layer is non-trivial. That's a Q2 capex
>   conversation we haven't had yet."
> Summary: "The chosen shape's enforcement cost is a Q2 capex
> question that the workshop did not resolve."

**D2 raw excerpts:**

> **Decision 1 — Policy coherence definition.**
> Decided at [10:50:14], stated by Reilly: "So we're settling on
> cross-division answer consistency plus standing-policy fit, with
> teeth — not the narrower one-answer-per-vendor-question."
> Rationale stated in room: O'Brien at [10:49:51] — "the narrower
> one doesn't survive the escalations we already have on the
> books."
> Dissent: Raman at [10:49:40] — "I'd have been comfortable with
> the narrower definition for year one, but I can live with the
> broader one with the teeth caveat."

> **Decision 2 — Shape selection.**
> Decided at [15:40:03], stated by Chen (joining for close): "The
> room has chosen (C) with teeth, 4–1."
> Rationale stated in room: Park at [15:23:12] — "(C) is the only
> shape where both policy coherence and division ownership are
> live, provided the teeth are real." Abenhaim at [15:35:44] —
> "the capex implications are higher but the vendor-concentration
> exposure under (B) is worse, and (A) doesn't give the divisions
> what they need."
> Dissent: Maren at [15:30:22] — "(C) with teeth will degrade to
> (B) with extra overhead inside eighteen months. Just pick (B)
> openly."

**D3 raw excerpts:**

> **Action 1 — Draft the standing-policy "with teeth" specification.**
> Owner: Novak (named by Chen at [16:17:32]).
> Deadline: 2026-02-23 (four weeks).
> Supports: Decision 2 (shape selection).
> Timestamp: [16:17:32].

> **Action 9 — Schedule the vendor-lock-in rebalancing review
> O'Brien's open FY26 escalation implies.**
> Owner: O'Brien and Raman jointly (named by O'Brien at [16:28:08]).
> Deadline: "end of Q1" — approx. 2026-03-31.
> Supports: Theme 2 (vendor-lock-in exposure).
> Timestamp: [16:28:08].

### 2.3 `test-log.md` — the five synthesis tests per item

The test log runs the Chapter-4 tests on each candidate item. For brevity, the log below shows the process on representative items (the full log would carry all 11 themes, 3 decisions, 9 actions).

```markdown
# Test log — five synthesis tests per candidate item

For each item: vocabulary (V), traceability (T), disagreement-
preservation (D), quiet-voice (Q), action-rationale (A).
Marks: pass (P), fail (F), partial (p).

## Themes

| ID | Name | V | T | D | Q | Verdict |
|---|---|---|---|---|---|---|
| T1 | Policy coherence: the operational definition debate | P | P | P | P | Keep |
| T2 | Vendor-lock-in exposure and the "model vs track-record" dispute | P | P | P | p | Keep with Novak-voice addition |
| T3 | Sponsor-of-the-sponsor: who owns the shape for 18 months | p | P | P | p | Rewrite in Chen's phrasing |
| T4 | Division-specific governance concerns (the Hannah point) | P | P | P | P | Keep |
| T5 | Capex envelope for (C) with teeth | F | p | p | F | Rewrite OR convert to Open Question |
| T6 | Vendor-X concentration and the "approved list" construction | P | P | P | p | Keep with Patel-voice addition |
| T7 | Q1 pilot portfolio implications | p | p | n/a | F | Convert to Open Question |
| T8 | Operational teeth: enforcement, review, escalation | P | P | P | P | Keep |
| T9 | Services division data-retention under AI training | P | P | n/a | P | Keep |
| T10 | Pilot-A1 track record as signal (Raman's argument for B) | P | P | P | p | Keep |
| T11 | FY26 vendor-lock-in escalations | P | P | P | p | Keep; merge with T6 |

Notes on failures / partials:

- **T5 vocabulary fail.** The model's draft title "capex envelope for
  (C) with teeth" uses "capex envelope" which Abenhaim did not say;
  he said "Q2 capex conversation". Rewrote title to "The Q2 capex
  conversation on enforcement".
- **T5 traceability partial.** Only one supporting exchange in the
  transcript; the theme is thin. Decision: convert to an **Open
  Question** ("What is the Q2 capex implication of (C) with teeth?")
  rather than carry as a theme. Moved to §Open Questions.
- **T5 quiet-voice fail.** Abenhaim is not one of the quiet
  participants (he spoke substantially), so this is specifically a
  theme that under-represents his repeat-pattern of raising capex
  concerns across the day. Open-question treatment addresses it.
- **T7 vocabulary partial.** "Q1 pilot portfolio implications" is
  consultant phrasing; the room's phrasing from Chen was "the
  portfolio question we're not deciding today". Converted to open
  question with Chen's phrasing.
- **T3 vocabulary partial.** Chen said "sponsor-of-the-sponsor";
  model draft said "sponsor governance". Rewrote.
- **T2, T6, T10, T11 quiet-voice partials.** All four under-weight
  Patel (the new-to-post participant who spoke the least). Added his
  one substantive comment — [14:22:15, Patel] "If we're picking (C)
  with teeth, the 'teeth' word is doing a lot of work. What
  specifically enforces it?" — to T2 and T6; converted T8 to
  highlight his phrasing of the enforcement question.
- **T8 passed cleanly.** Novak's phrasing throughout; Patel's
  enforcement question; multiple timestamps.

## Decisions

| ID | Name | D (dissent-preservation) | Verdict |
|---|---|---|---|
| D1 | Policy coherence definition | P | Keep with Raman dissent named |
| D2 | Shape selection ((C) with teeth) | P | Keep with Maren dissent named; add Abenhaim partial-dissent on capex |
| D3 | Sponsor naming (Raman + Novak sub-mandate) | P | Keep |
| (deferred) Q1 pilot portfolio | n/a | Keep in Open Questions with deferral date |

Notes:

- **D2 dissent-preservation initially failed.** Model draft said
  "the group converged on (C) with teeth, 4–1". The "4–1" captures
  the vote count but flattens Maren's specific argument (that (C)
  will degrade to (B)). Rewrote to carry Maren's verbatim quote:
  "(C) with teeth will degrade to (B) with extra overhead inside
  eighteen months. Just pick (B) openly." On record.
- **D2 Abenhaim partial-dissent missed by model.** The model did
  not flag Abenhaim's capex caveat as a dissent because he did not
  block the decision. Correctly a partial dissent per the Chapter-4
  discipline. Added.

## Action items

| ID | Action | Owner named? | A (rationale) | Verdict |
|---|---|---|---|---|
| A1 | Draft standing-policy "with teeth" spec | Novak | P | Keep |
| A2 | Vendor-concentration rebalancing plan for pilots | Raman | P | Keep |
| A3 | Q2 capex estimate for enforcement layer | Abenhaim | P | Keep |
| A4 | Sub-mandate agreement document (Raman + Novak) | Reilly + legal | p | Clarify — is it drafted by engagement or by Legal? |
| A5 | Q1 pilot portfolio proposal | Reilly | P | Keep — supports deferred decision |
| A6 | Novak governance-concerns escalation-path document | Novak + O'Brien | P | Keep |
| A7 | Board summary draft for Chen | Reilly | P | Keep |
| A8 | Services data-retention policy under AI training | Novak + Legal | P | Keep |
| A9 | Vendor-lock-in rebalancing review (FY26 escalation) | O'Brien + Raman | P | Keep |

Notes:

- **A4 rationale partial.** Transcript shows Chen said "someone draft
  the sub-mandate document" without naming; Reilly committed to
  draft but noted Legal review. Flagged — in the synthesis table,
  A4 is listed with owner "Reilly (draft); O'Brien (Legal review)";
  a one-line note clarifies.
- **A9 is bolted to Theme 2 not to a decision.** The Chapter-4
  action-rationale test wants action → decision linkage. A9 ties to
  the vendor-concentration theme, which is upstream of the deferred
  portfolio decision. Flagged in notes column of the action table.

## Quiet-voice correction

- **Patel.** Spoke least (approx. 4% of transcript airtime) but
  raised the enforcement question at [14:22:15] that shaped the
  "with teeth" wording in Decision 2. Lifted to Theme 8 (operational
  teeth) and cited verbatim.
- **Park.** Spoke approx. 11% of airtime (quiet, but not the quietest).
  Her [15:23:12] quote on why (C) is the only shape where both
  policy coherence and division ownership are live is the key
  pre-vote reframing; lifted to Decision 2 rationale.

## Pause-and-re-read verify pass

Walked away from the files at 22:30. Returned at 22:50. Re-read the
synthesis cold, clicked back to each `transcript_refs` entry.

Issues caught on re-read:

- **T4 (the Hannah point) cited [10:38:08] as Novak's "memo"
  comment.** Re-check against transcript: timestamp is correct;
  phrasing is exactly "it's a memo, not coherence". Confirmed.
- **D2 Maren dissent citation.** The verbatim quote in the synthesis
  was "(C) with teeth will degrade to (B) with extra overhead
  inside eighteen months. Just pick (B) openly." Re-checked against
  transcript at [15:30:22]: the first sentence matches; the second
  sentence ("Just pick (B) openly.") is actually at [15:30:37] — 15
  seconds later, separate utterance. Added second timestamp to the
  provenance log so the dissent carries both exchanges.
- **T8 Patel citation.** [14:22:15] is correct; phrasing is "the
  'teeth' word is doing a lot of work" verbatim. Confirmed.

One drift caught, one timestamp adjusted. Log updated.
```

### 2.4 `synthesis.md` — the rewritten synthesis (5–6 pages)

The final synthesis in four sections, with every theme carrying at least one verbatim timestamped quote, decisions carrying dissents, action items tied to decisions.

```markdown
# DiversiCo AI operating-model workshop — synthesis
Workshop date: 2026-01-26. Synthesis date: 2026-01-27.
Audience: workshop participants + implementation team; board summary
to follow separately.

---

## Section 1 — Decisions reached

**Decision 1. Policy coherence defined as cross-division answer
consistency AND standing-policy fit, with teeth.**

The room settled this at [10:50:14] after approximately 90 minutes on
the operational definition. The decision rejects the narrower "one-
answer-per-vendor-question" that Priya Raman proposed at [09:34:12]
in favour of the broader definition that includes standing-policy
fit. O'Brien's rationale at [10:49:51] was that *"the narrower one
doesn't survive the escalations we already have on the books."*

**Dissent on the record.** Raman at [10:49:40]: *"I'd have been
comfortable with the narrower definition for year one, but I can
live with the broader one with the teeth caveat."* Raman accepted
the decision; her view that the narrower definition would have been
workable for year one is preserved for the week-10 review.

---

**Decision 2. Shape (C) — Hybrid — selected, with the standing-policy
guardrail given explicit teeth. 4–1.**

The room settled this at [15:40:03], stated by Sarah Chen on her
afternoon return: *"The room has chosen (C) with teeth, 4–1."*

The pre-vote reframing came from Ellen Park at [15:23:12]: *"(C) is
the only shape where both policy coherence and division ownership
are live, provided the teeth are real."* Abenhaim's position at
[15:35:44] accepted the trade: *"the capex implications are higher
but the vendor-concentration exposure under (B) is worse, and (A)
doesn't give the divisions what they need."*

**Dissent on the record.** Jon Maren at [15:30:22] and [15:30:37]:
*"(C) with teeth will degrade to (B) with extra overhead inside
eighteen months. Just pick (B) openly."* Maren voted against; the
dissent is on record and the week-26 review will revisit it.

**Partial dissent.** Marcus Abenhaim did not block the decision but
flagged at [15:35:44] and again at [16:08:03] that the Q2 capex
implications of (C) with teeth are higher than (B). The implication
is live for the board summary and for the Q2 capex conversation
scheduled in Action 3.

---

**Decision 3. Priya Raman named as eighteen-month sponsor of the
chosen shape, with Hannah Novak holding standing-policy-with-teeth
authority as an explicit sub-mandate.**

Decided at [16:15:48]. The engagement had framed it as "sponsor-of-
the-sponsor" after Chen's language from the pre-read discussion;
Chen accepted the framing. Raman explicitly accepted the mandate
including Novak's sub-mandate.

**No dissent** on the sponsor naming itself, but Patel asked at
[16:16:22] about his own continuity with the current Automation
pilots under Raman's new scope; Chen assigned Reilly (A4) to draft
the sub-mandate document to address overlap.

---

**Deferred. Q1 pilot portfolio.**

Chen explicitly deferred the specific pilot-portfolio question to a
follow-on memo on 2026-02-09. Not dropped; the engagement will
return with a proposal. Carried in Open Questions below.

---

## Section 2 — Themes from the discussion

**Theme 1 — The operational definition of policy coherence.**

The morning's first ninety minutes went to what "policy coherence"
means operationally. Raman proposed a narrow definition — the
ability to give one answer per vendor question across divisions —
at [09:34:12]: *"What if we defined it narrowly — one answer per
vendor question, not full standing-policy fit."* Maren endorsed
this at [10:02:45] as *"workable for year one."*

Novak's counter at [10:38:08] reframed the debate: *"If one division
can't operate against the answer you gave the vendor, it's not
coherence; it's a memo."* The room adopted the "memo vs coherence"
distinction and the broader definition carried. O'Brien's closing
argument at [10:49:51] — that the narrower definition "doesn't
survive the escalations we already have on the books" — settled
the room.

---

**Theme 2 — Vendor-lock-in exposure under the three shapes, and the
"model vs track-record" dispute.**

The 10:00 segment carried a disagreement between Raman and O'Brien
that stalled until Reilly's [PATTERN-NAME] intervention. Raman at
[10:08:15]: *"the vendor concentration under shape B is overstated
— the workpapers assume no mid-year rebalancing, which is
unrealistic."* O'Brien at [10:10:38]: *"the workpapers assume the
mid-year rebalancing you were supposed to do in FY26 and did not."*

Reilly named the pattern at [10:14:22] as "model vs track-record"
and offered the intervention of parking the track-record question
to settle the model's assumptions first. The room accepted. The
model-side settled at the broader definition; the track-record
side was addressed later via Action 9.

Patel at [14:22:15]: *"If we're picking (C) with teeth, the 'teeth'
word is doing a lot of work. What specifically enforces it?"* Patel's
enforcement question became the hinge for Decision 2's "teeth"
specification.

---

**Theme 3 — The sponsor question: who carries the shape for 18
months.**

Chen's phrasing at the open ([09:12:08]): *"I need sponsor-of-the-
sponsor by the close today. A shape without a named owner is a
document."* The sponsor question ran as a sub-thread through the
afternoon and was resolved in Decision 3.

The division presidents each argued their position: Maren at
[14:48:17] argued the sponsor should sit in Automation given current
pilot concentration; Park at [14:51:04] argued for Services on the
governance-depth argument; Patel abstained; Novak at [14:53:45]
explicitly rejected the sponsor role for herself ("I want the
standing-policy mandate, not the sponsor title") and endorsed
Raman.

Raman accepted at [16:11:05]: *"If the sub-mandate on standing
policy stays with Hannah and we're explicit about that, I'll take
the sponsor seat for the eighteen months."*

---

**Theme 4 — The Hannah point: division-specific governance concerns.**

Novak's three governance concerns from the week-3 interviews — the
escalation path, data retention, cross-division visibility —
appeared through the day and shaped both Decision 1 and Decision 2.
Novak at [11:08:22]: *"Services customers will be the first to
sue; we need to know who answers that call before we know which
shape we picked."*

The engagement's internal shorthand for these concerns — "the
Hannah point" — was adopted by the room mid-morning and used by
O'Brien, Abenhaim, and later by Chen in her close. The room owns
the phrase.

---

**Theme 5 — Operational teeth: what enforcement, review, and
escalation actually look like.**

Patel's [14:22:15] question — *"the 'teeth' word is doing a lot of
work"* — initiated the afternoon's substantive discussion of what
"with teeth" means. Novak at [14:35:12] offered the three-component
definition: *"enforcement authority, scheduled review, escalation
path that Group IT actually walks."* The room accepted this as the
specification baseline; Action 1 operationalises it.

The theme is load-bearing: the shape decision (Decision 2) is
contingent on "teeth" being specified concretely within four weeks.
Maren's dissent is predicated on the teeth remaining abstract; a
specific standing-policy spec that Maren can read and cannot easily
argue against is what moves the engagement off his dissent.

---

**Theme 6 — Pilot track record and the "signal" argument.**

Raman's argument for shape (B) throughout the morning was grounded
in the current pilots' track record. At [09:48:30]: *"The three
pilots we have running show the federated shape works when the
division owns it. (B) isn't an abstract preference; it's what's
actually working."*

The counter-argument from the diagnostic workpapers (vendor
concentration + policy coherence gaps) carried the room, but
Raman's point stands: the pilot track record is a signal and the
chosen shape (C) with teeth must preserve what the pilots have
demonstrated. Action 2's rebalancing plan is the operational carry-
through.

---

## Section 3 — Action items

| ID | Action | Owner | Deadline | Supports | Notes |
|---|---|---|---|---|---|
| A1 | Draft the standing-policy "with teeth" specification (enforcement, review, escalation) | Novak | 2026-02-23 | Decision 2 | Three-component spec per Novak's [14:35:12] definition |
| A2 | Vendor-concentration rebalancing plan for the three current pilots | Raman | 2026-03-02 | Theme 6; preserves pilot track record | |
| A3 | Q2 capex estimate for the enforcement layer under (C) with teeth | Abenhaim | 2026-02-16 | Decision 2 (Abenhaim partial dissent) | Returns to exec team before Q2 planning |
| A4 | Sub-mandate agreement document (Raman as sponsor; Novak on standing policy) | Reilly (draft); O'Brien (Legal review) | 2026-02-09 | Decision 3 | Addresses Patel's continuity question at [16:16:22] |
| A5 | Q1 pilot portfolio proposal | Reilly | 2026-02-09 | Deferred decision | The specific portfolio question Chen deferred |
| A6 | Novak governance-concerns escalation-path document | Novak + O'Brien | 2026-02-23 | Theme 4 (the Hannah point) | Addresses Novak's week-3 concern #1 |
| A7 | Board summary draft (for Chen) | Reilly | 2026-01-30 | Decision 2 (board communication) | 48-hour turnaround per Chen's close |
| A8 | Services data-retention policy under AI training | Novak + Legal | 2026-03-16 | Theme 4 (the Hannah point, concern #2) | |
| A9 | Vendor-lock-in rebalancing review (FY26 open escalation) | O'Brien + Raman | 2026-03-31 | Theme 2 (vendor-lock-in); addresses Vendor-Y open escalation | Not a workshop-decision action strictly; FY26 escalation needs closure |

---

## Section 4 — Open questions

**Open question 1 — What is the Q2 capex implication of (C) with
teeth?**

Flagged by Abenhaim at [13:45:09] and again at [15:35:44]. The
workshop did not resolve the specific capex delta vs (B). Action 3
produces the estimate by 2026-02-16.

**Open question 2 — Specific Q1 pilot portfolio under the new
shape.**

Chen deferred this explicitly at [16:35:22]. Action 5 produces the
proposal by 2026-02-09. The deferral was not a dodge; Chen's
framing: *"we picked the shape today; the portfolio decision is
a different conversation that should take its own hour, not fifteen
minutes at the end of this one."*

**Open question 3 — What happens to Maren's dissent in eighteen
months?**

Maren's dissent is on the record. If (C) with teeth degrades to
(B) with overhead as he predicted, the week-26 review will revisit
the shape choice. This is a flagged question, not an action item;
the engagement is not committing to a shape re-decision in advance.

---

**AI-use footer.**

> *Synthesis drafted by Tom Reilly with Claude Opus 4.7 against the
> transcript recorded by Otter.ai enterprise tier (workshop
> 2026-01-26). Themes and decisions verified against transcript rows
> by Priya Mehta (engagement partner) on 2026-01-28. Transcript
> retained under DiversiCo's standing DPA with our firm until
> 2026-04-28 (engagement close + 30 days), after which it will be
> deleted per vendor policy.*
```

### 2.5 `provenance-log.md` — one row per verifiable unit

The log has 23 rows (3 decisions + 1 deferred + 6 themes + 9 action items + 3 open questions + 1 synthesis footer). The structure (first 7 rows for brevity):

```markdown
# Provenance log — DiversiCo workshop synthesis

| id | label | transcript_refs | drafted_by | voice_check | verified_by | verified_on | notes |
|---|---|---|---|---|---|---|---|
| D01 | Decision 1 — policy coherence definition | [10:50:14, Reilly]; [10:49:51, O'Brien]; [10:49:40, Raman]; [10:38:08, Novak]; [09:34:12, Raman] | TR + claude-opus-4-7 (2026-01-26) | Raman dissent preserved verbatim; Novak voice (the "memo" quote) carried | Priya Mehta (engagement partner) | 2026-01-28 | Settlement chain — Novak's [10:38:08] reframing → O'Brien's [10:49:51] rationale → Raman's [10:49:40] acceptance → Reilly's [10:50:14] statement. Five refs, all timestamped. |
| D02 | Decision 2 — shape (C) with teeth selected, 4–1 | [15:40:03, Chen]; [15:23:12, Park]; [15:30:22, Maren]; [15:30:37, Maren]; [15:35:44, Abenhaim] | TR + claude-opus-4-7 (2026-01-26) | Maren dissent preserved across two timestamps (verbatim); Abenhaim partial-dissent flagged separately in synthesis | Priya Mehta | 2026-01-28 | Vote count 4–1; dissent carries two adjacent timestamps per transcript audio check; partial dissent (Abenhaim) is a Chapter-4 preservation beyond the vote |
| D03 | Decision 3 — sponsor naming (Raman + Novak sub-mandate) | [16:15:48, Chen]; [16:11:05, Raman]; [14:53:45, Novak]; [14:51:04, Park]; [14:48:17, Maren] | TR + claude-opus-4-7 (2026-01-26) | Novak voice (explicit rejection of sponsor role) preserved; the sponsor-of-the-sponsor phrasing from Chen preserved | Priya Mehta | 2026-01-28 | Patel's [16:16:22] continuity question addressed by A4 — noted but not a dissent |
| Q01 | Open — Q1 pilot portfolio deferred | [16:35:22, Chen]; [16:35:38, Chen]; [16:36:12, Raman]; [16:36:45, Reilly] | TR + claude-opus-4-7 (2026-01-26) | Chen's framing of deferral-as-choice preserved verbatim | Priya Mehta | 2026-01-28 | Deferred to 2026-02-09 memo per A5 |
| T01 | Theme — operational definition of policy coherence | [09:34:12, Raman]; [10:02:45, Maren]; [10:38:08, Novak]; [10:47:22, Reilly]; [10:49:51, O'Brien] | TR + claude-opus-4-7 (2026-01-26) | Novak's "memo" phrasing preserved verbatim as the theme's hinge | Priya Mehta | 2026-01-28 | Five exchanges spanning 75 minutes; one of the two most-cited themes in the synthesis |
| T04 | Theme — the Hannah point | [11:08:22, Novak]; [12:45:08, O'Brien]; [13:12:34, Abenhaim]; [14:28:11, Chen]; [16:01:55, Novak] | TR + claude-opus-4-7 (2026-01-26) | The phrase "the Hannah point" is the engagement's internal shorthand adopted by the room; the room's use at [12:45:08, O'Brien] confirms adoption | Priya Mehta | 2026-01-28 | Phrasing-adoption check: O'Brien, Abenhaim, Chen all use "the Hannah point" without translation after [12:45:08] |
| T05 | Theme — operational teeth | [14:22:15, Patel]; [14:35:12, Novak]; [14:48:40, O'Brien]; [15:08:22, Park]; [15:28:11, Maren] | TR + claude-opus-4-7 (2026-01-26) | Patel's "'teeth' word is doing a lot of work" quote preserved verbatim; quiet-voice correction live | Priya Mehta | 2026-01-28 | Patel spoke ~4% of transcript airtime; his [14:22:15] question is the theme's hinge. Deliberate quiet-voice lift per Chapter-4 discipline |

[... rows A01–A09 action items, T02, T03, T06 themes, Q02, Q03 open questions, FOOTER row ...]
```

The full log would carry all 23 rows. The excerpt shows the structure and the voice-check notes that are the chapter's distinguishing move.

---

## Implementation

The learner implements the synthesis loop end-to-end on their own real-or-realistic workshop. Concretely:

1. **Write the synthesis brief by hand before model exposure.** Save as `synthesis-brief.md` with timestamp preceding any run. Name the audience, the decisions (as remembered), the distinctive vocabulary, the dissenting voices worth preserving, the format.
2. **Clean the transcript.** Correct technical vocabulary, participant names, obvious speaker-attribution errors. Save as `transcript.md`. Keep the raw form for the cleanup-diff check.
3. **Run the three AI drafts.** D1 candidate themes (8–12, grounded, no collapsing); D2 decision log (explicit decisions + deferrals, dissents named); D3 action items (explicit owners, timelines, supporting decisions). Save each raw output under `raw-ai-outputs/d{1,2,3}-<label>-<tool>-<model>-<date>.md`, unedited.
4. **Apply the five synthesis tests per candidate item.** Vocabulary, traceability, disagreement-preservation, quiet-voice, action-rationale. Mark pass / fail / partial with a one-line note. Save as `test-log.md`. Expect at least three failures on first pass.
5. **Rewrite the synthesis into four sections.** Decisions, Themes, Action Items, Open Questions. Every theme carries at least one verbatim timestamped quote; every decision carries its dissent; every action item traces to a decision. Lift at least one quiet-voice participant. Save as `synthesis.md`.
6. **Build the provenance log.** One row per verifiable unit — themes + decisions + actions + open questions + footer. Every row has id, label, 3–5 transcript refs with timestamps + speakers, drafted-by, voice-check, verified-by (named human), verified-on, notes. Save as `provenance-log.md`.
7. **Pause-and-re-read verify pass.** Walk away for 15 minutes; return and re-read the synthesis cold against the transcript; click back to each `transcript_refs` entry. Log drift caught in `test-log.md`.
8. **Attach the AI-use footer.** Named model, transcription vendor, reviewer, retention policy. Chapter-5 shape.
9. **Submit the bundle.** `synthesis-brief.md`, `raw-ai-outputs/` (three files), `transcript.md`, `test-log.md`, `synthesis.md`, `provenance-log.md`.

A learner implementation is ready to use when the synthesis contains all four sections, every theme has a verbatim timestamped quote, every decision carries its dissent named by participant, the provenance log has one row per verifiable unit with transcript refs that spot-check as real pointers, and a named human has verified the synthesis.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **Brief is dated before the raw-AI-outputs are dated.** File timestamps on `synthesis-brief.md` precede the earliest `raw-ai-outputs/d*-*.md` timestamp. A brief written after the model is a brief influenced by the model; fail.
2. **Transcript cleanup pass visible.** The transcript's raw form (if available) shows uncorrected technical vocabulary and participant-name drift; the cleaned `transcript.md` has corrections. Spot-check: three technical terms corrected; participant names consistent after first mention.
3. **Three raw AI drafts present, unedited, metadata-labeled.** `raw-ai-outputs/d1-themes-*.md`, `-d2-decisions-*.md`, `-d3-actions-*.md`. Each file names the model and date in its filename and header. The file is longer than the synthesis would be — it is the unedited model output, not a summary.
4. **Synthesis has four sections: Decisions, Themes, Action Items, Open Questions.** Any section missing fails. Even if "Open Questions" has only one entry, the section stays.
5. **Every decision carries its dissent (where dissent exists).** Grep each decision for the participant name + "dissent" or equivalent. "The group converged on X" without a named dissenter fails the disagreement-preservation test.
6. **Every theme carries at least one verbatim timestamped participant quote.** Grep each theme for `[HH:MM:SS, participant]`. A theme with only paraphrases fails the traceability test.
7. **Every action item has an owner and a date.** No "TBD" owners; no "ongoing" deadlines. Owners are named people, not roles ("Novak", not "Services team").
8. **Every action item traces to a decision or theme.** The Supports column is populated; items that cannot be traced are either consultant additions (flagged as such) or signal missing decisions (to find).
9. **Vocabulary test per theme.** Each theme's name uses the room's phrasing, not the consultant's. Compare theme names against the brief's "distinctive vocabulary" list.
10. **Quiet-voice correction live.** At least one participant whose voice was quiet in the raw AI output appears in a theme or open question. Spot-check: identify the 1–2 least-talking participants and find where they appear in the synthesis.
11. **Provenance log has one row per verifiable unit.** Count: themes + decisions + action items + open questions + footer. Each row populates the Chapter-4 fields.
12. **Transcript refs are real pointers.** Spot-check 3 rows: click back to the transcript, find the timestamp and speaker, verify the exchange matches the claim.
13. **Verified-by is a named human.** No "TBD", no role title. Peer, scribe, EM, or partner — specific person named.
14. **Pause-and-re-read verify pass happened.** Evidence: a note in `test-log.md` describing what the re-read caught (even if the answer is "nothing drifted" — that still means the pass ran).
15. **Three failures on the five-tests on first pass.** At least three items marked F or p in the test log, with the rewrite recorded. If zero items failed first pass, the learner judged leniently; re-run.
16. **AI-use footer in the Chapter-5 shape.** Names the consultant, the model, the transcription tool, the reviewer, the retention policy. Generic "AI tools used" fails.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension. A pass is 22+/34 with no zero in dimensions 1, 5, 6, 10, 11, or 13.

| # | Dimension | 0 = absent | 1 = shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Brief hand-written before model exposure** | Written after model drafts | Written but after transcript cleanup | Timestamped before earliest run |
| 2 | **Transcript cleanup pass** | Not evident | Partial | Technical vocabulary and names corrected; cleanup diff visible |
| 3 | **Three raw AI drafts present and unedited** | Missing or merged | Present but partially edited | Three raw files, metadata-labeled, verbatim |
| 4 | **Synthesis has four sections** | Missing one or more | All four but shallow | All four, sized appropriately |
| 5 | **Decisions carry dissents** | Flattened | Vote count only | Named dissenters + verbatim dissent quotes |
| 6 | **Themes carry verbatim timestamped quotes** | Paraphrases only | 1-2 themes with quotes | Every theme with at least one verbatim timestamped quote |
| 7 | **Action items have owner + date + rationale** | Any missing | Most complete | All complete; owners are named people |
| 8 | **Vocabulary test per theme** | Consultant / model vocabulary | 1-2 themes in room's voice | Every theme in room's phrasing |
| 9 | **Quiet-voice correction live** | Not addressed | Mentioned in test log only | Specific quiet-voice participant lifted into theme or open question |
| 10 | **Provenance log complete** | Missing or placeholder | Partial fields | One row per verifiable unit; all Chapter-4 fields populated |
| 11 | **Transcript refs are real pointers** | Fabricated / generic | Partially verifiable | 100% verifiable on spot-check |
| 12 | **Verified-by is a named human** | Blank or "TBD" | Role title | Specific person named with date |
| 13 | **Five-tests applied per item** | Not applied | Applied loosely | Applied rigorously with ≥3 failures recorded and addressed |
| 14 | **Pause-and-re-read pass evident** | Not done | Done without findings logged | Done with specific drift caught and corrected |
| 15 | **AI-use footer in Chapter-5 shape** | Missing | Generic | Specific tools, retention, reviewer |
| 16 | **Open Questions section non-trivial** | Missing or empty | 1 question | 2+ real open questions with who flagged / why |
| 17 | **Synthesis length in 3–8 page target** | Under 3 or over 8 | Within band but padded | 5-6 pages, tight |

Score template:

```
Brief hand-written pre-model             /2
Transcript cleanup                        /2
Raw drafts present                        /2
Four-section structure                    /2
Decisions carry dissents                  /2
Themes carry verbatim quotes              /2
Action items complete                     /2
Vocabulary test per theme                 /2
Quiet-voice correction live               /2
Provenance log complete                   /2
Transcript refs are real                  /2
Verified-by is named human                /2
Five-tests applied rigorously             /2
Pause-and-re-read evident                 /2
AI-use footer specific                    /2
Open Questions non-trivial                /2
Length in band                            /2
                                         ────
Total                                    /34
```

---

## 5. Common mistakes

- **Writing the brief after the model drafts something.** Mirror failure to Exercise 01. The brief is the pre-registration; if the model writes it, every downstream choice bends to the model's framing. Timestamp before any run.
- **"The group converged on X" without the dissent.** The most common Chapter-4 failure. The model's prose default is smoothing; if the learner keeps the smoothing, the engagement cannot defend the synthesis when the dissent becomes relevant in week 6. Rewrite to "the group decided X on a 4–1 split, with [participant] maintaining [verbatim]".
- **Themes with paraphrased quotes only.** A theme that reads *"the room discussed policy coherence at length"* with no verbatim participant quote fails the traceability test. At least one verbatim timestamped quote per theme; the quote is the theme's anchor.
- **Cleaning up participant language because it reads less polished.** The room said "the Hannah point"; the model wants to write "operational governance considerations around the Services division". The honest synthesis keeps "the Hannah point". Participants recognise their phrasing; polish signals that the synthesis is the consultant's, not theirs.
- **Action items without supporting decisions.** The action-rationale test catches these. Every action item should trace to a decision; items that cannot trace are either (a) consultant additions (flag them as such) or (b) signals of missing decisions in the log (find them).
- **Quiet-voice replication.** Drafting from the transcript alone replicates the transcript's airtime bias. The facilitator's running notes are the signal: who looked uncomfortable, who raised a point once and did not press. Without running notes, write them from memory before the test step.
- **Pause-and-re-read skipped.** 15 minutes away from the file costs nothing; drift that ships because the pass was skipped costs the engagement. The step is non-optional; the exercise's acceptance criterion names it explicitly.
- **Provenance log as a half-dozen rows.** The log carries one row per verifiable unit — themes + decisions + actions + open questions. For a 5-page synthesis that is typically 15-25 rows. Six rows is the appearance of discipline, not the discipline itself.
- **Transcript refs that cite "the morning discussion" rather than "[10:38:08, Novak]".** Timestamp + speaker is the specificity the discipline requires. "The morning" is not a provenance anchor.
- **Themes that collapse near-duplicates before the judge step.** The D1 prompt explicitly says *"do NOT collapse near-duplicates; I will do that in the judge step"*. A learner who accepts the model's self-collapsed theme list has lost the ability to distinguish real theme-overlap from model-convenience smoothing.
- **Verified-by = "self" without the pause-and-re-read.** Self-verification is acceptable in the exercise context but requires the pause-and-re-read pass to be meaningful. "Verified-by: me, on the same day the drafting happened, without a pause" is not verification.
- **AI-use footer as a generic "AI was used in this synthesis".** Chapter 5's whole point is specificity. Named model, named transcription tool, named retention, named reviewer.
- **Letting the model's "draft a summary" instinct override the four-section structure.** The synthesis is not a summary; it is a Decisions / Themes / Actions / Open Questions document. A learner who lets the model write an essay will find they have a synthesis that reads clean and carries none of the Chapter-4 discipline.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0)** — `MEASURE-2.9` (surfacing inaccuracies in AI output); the five-tests judge step and the pause-and-re-read pass are the operational instantiations. `GOVERN-1.5` (accountable records of AI-assisted content); the provenance log is the record. `MAP-3.5` (document AI system outputs and dependencies); the provenance log's transcript_refs field is the output-to-source mapping. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — ML09 (Output Integrity); the "the group converged" smoothing is output-integrity failure applied to synthesis. The discipline's response — verbatim quotes with timestamps — is the integrity countermove. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — relevant when the workshop's decisions concern ML-stack security or threat posture. In those cases, decision dissents and action-rationale traceability carry higher stakes because the downstream decisions affect live ML systems that threat-actors interact with. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- A real-or-realistic workshop transcript with enough decision/dissent/action structure for the loop to run.
- The facilitator's running notes equivalent (even if written from memory after the workshop).
- A second-human reviewer (peer, scribe, EM, or partner) for the verified-by field.
- The engagement's specific DPA and retention window for the AI-use footer.

Chapter cross-references (from the learning repo):

- [`mod-107/04`](../../../../ai-augmented-consultant-learning/lessons/mod-107-workshop-and-facilitation-design-with-ai-assistants/04-post-workshop-synthesis-with-provenance.md) — the synthesis brief, three-prompt draft loop, five synthesis tests, provenance log shape.
- [`mod-106/05`](../../../../ai-augmented-consultant-learning/lessons/mod-106-ai-augmented-deliverable-craft/05-deliverable-provenance-and-the-reviewer-of-record.md) — the general provenance-log discipline the Chapter-4 log specialises.
- [`mod-104`](../../../../ai-augmented-consultant-learning/lessons/mod-104-ai-augmented-interviews-and-qualitative-synthesis/) — the raw-quote discipline the themes' verbatim-quote requirement is drawn from.

The participant-voice preservation discipline and the "theme carries its disagreement" rule are drawn from the facilitation and qualitative-synthesis canon (Saldaña's qualitative coding; the interview-synthesis discipline of mod-104). This solution deliberately does not cite specific paginated editions; the structural rules used are standard across published qualitative synthesis and workshop-synthesis primers.
