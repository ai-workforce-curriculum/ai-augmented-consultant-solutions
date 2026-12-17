# Exercise 01 — Workshop Pre-Read Drafted With AI — Solution

> Reference solution for `mod-107-workshop-and-facilitation-design-with-ai-assistants/exercise-01-workshop-pre-read-drafted-with-ai`.
>
> This is a **design exercise with runnable artifacts**. The learner's deliverable is a four-page workshop pre-read drafted against a concrete decision, with raw AI runs preserved, a chosen framing justified against two rejected alternatives, two provocations sharpened past the model's hedging default, a Chapter-5 AI-use disclosure paragraph, a named-reviewer sign-off row, and a half-page diff note. Grade on the room's readiness to argue, not on prose polish.

---

## 1. Solution overview

The workshop pre-read is the artifact that lets a room arrive ready to decide. A workshop whose participants read the pre-read is more productive by a factor the engagement feels in the first fifteen minutes; a workshop whose participants did not is either an elaborate warm-up or a silent re-run of the previous exec meeting.

The Chapter 1 discipline specifies the brief shape (decision, participants, starting claims, provocations, format) and the four-page target. This exercise specialises the mod-106 drafting loop (D1 candidate framings → D2 page bodies → judge → rewrite → review) for that shape. The AI's job is to produce drafts at speed; the consultant's job is to carry the governing decision, pick the framing, sharpen the provocations past the model's hedging default, and make the pre-read sound like the firm (not like the model).

Six elements make a well-formed four-page pre-read:

1. **A single governing decision** in the brief's first sentence. If the brief reads "align on AI strategy", the pre-read is for a seminar and this exercise does not apply.
2. **A named participant list** with role + the one line of context that shapes how each participant will read the document — contested history, a known hobby-horse, the specific commitment that will make assent load-bearing.
3. **Three to five starting claims** stated as sentences (not topics), each attached to a dated work product.
4. **One or two provocations** written as position-taking sentences that at least one participant will want to argue against.
5. **Four pages at ~400–500 words per page**: SCQA opener (p.1), starting claims (p.2), one or two exhibits that anchor the claims (p.3), provocation page (p.4). Plus a back-of-page-1 AI-use paragraph.
6. **A provenance footer row** (mod-106 Chapter 5 shape) naming drafted-by (consultant + model + date), source, verified-by (named human), verified-on.

The AI-specific failure modes the discipline targets:

- **Framing collapse.** The model's three candidate framings are often three re-writes of the same framing with different headings. The counter is the explicit prompt instruction *"the three framings must have **distinct top-level groupings** — by decision-point, by participant role, by horizon, by driver — not three variations on one grouping."*
- **Provocation hedging.** Model-drafted provocations trend to *"consider whether..."* or *"we should think about..."*. These produce nothing in the room. The counter is the prompt instruction *"write each provocation as a position-taking sentence that at least one participant will want to argue against"* and an explicit sharpening pass in rewrite.
- **Voice homogenisation.** The model writes in its register; the firm writes in theirs; the room uses a third vocabulary (the client's). The pre-read has to survive all three compressions. The rewrite step pins every noun phrase to the specific client, division, vendor, or function the engagement is actually working with.
- **False precision in headlines.** The model will produce confident-sounding page headlines with numbers that do not exist in the engagement's workpapers. The rewrite pins every number to a workpaper reference — notional for the exercise ("workpaper 2026-01-10 cell X.Y") is fine; invented is not.
- **Decision drift.** Pages 2–4 can quietly stop supporting the decision on page 1. The read-the-headlines-only test catches it: reading only the four page headlines should give the pre-read's argument.

This solution carries the technique on a worked example — a one-day exec workshop for "DiversiCo", a $4B diversified-industrials client, deciding between three Q1-pilot operating-model shapes — and shows the full deliverable set: brief, three candidate framings, chosen framing's four-page body, AI-use paragraph, provenance row, and diff note. The discipline is a direct instantiation of **NIST AI RMF** `MEASURE-2.9` (surfacing inaccuracies in AI output) and `GOVERN-1.5` (accountable records of AI-assisted content); the disclosure paragraph satisfies the pre-read half of the Chapter-5 disclosure discipline.

---

## 2. Worked answer

The worked example runs against the Chapter 1 scenario, filled out with a specific decision, participant list, and starting evidence.

### 2.1 `workshop-brief.md` — the hand-written brief (no AI)

```markdown
# Workshop brief — DiversiCo AI operating-model decision workshop
Written: 2026-01-12 (14 days before workshop)
Workshop date: 2026-01-26 (Monday), 09:00–17:00, DiversiCo HQ

## Decision the workshop must reach

Approve one of three Q1-FY27 AI operating-model shapes for DiversiCo's four
operating divisions (Industrial Automation, Fluid Systems, Precision
Components, Services):

  (A) Centralised AI CoE with per-division embeds. CoE owns platform, policy,
      vendor selection; embeds own division use cases.
  (B) Federated. Each division owns platform, policy, vendor selection within
      a shared standing policy guardrail set by Group IT.
  (C) Hybrid: CoE for platform + policy; divisions for use-case portfolio and
      vendor-within-approved-list.

Not deciding today: specific pilot portfolio, headcount commitments, Q2+
roadmap.

## Participants (named, with context)

- Sarah Chen — CEO. Convening sponsor. Has stated she wants a decision, not
  a workshop-about-a-decision. Will be in the room for Q&A, not full day.
- Marcus Abenhaim — CFO. Signs the capex. Preference history: cost-recovery
  horizons under two years.
- Priya Raman — CIO. Owner of current three-pilot portfolio (two in
  Automation, one in Services). Has stated preference for federated shape
  (B); specific contested history with Chief Legal over vendor-lock-in.
- David O'Brien — Chief Legal. Risk-averse by role; has escalated two
  vendor-lock-in issues in FY26. Will press hard on vendor-selection
  governance regardless of chosen shape.
- Four division presidents: Jon Maren (Industrial Automation, loudest in
  the room, leans (B)); Ellen Park (Fluid Systems, quiet, leans (A) based
  on 1:1 last week); Raj Patel (Precision Components, new to post, no
  stated view); Hannah Novak (Services, the quiet VP-equivalent whose
  assent on vendor-governance is load-bearing for OpEx).
- Tom Reilly — EM (engagement manager). Attends; not a decision-maker.

Load-bearing: Hannah Novak's assent on the governance layer. Workshop
succeeds if she leaves with her governance concerns named and addressed,
not swept aside by the louder voices.

## Starting claims (3–5, sentence-shaped)

1. DiversiCo's three current AI pilots show meaningful per-pilot value in
   Automation but are not operating under a shape that scales to the other
   three divisions. (Source: workpaper 2025-12-18 pilot review).
2. Of the three operating-model shapes being considered, no shape is best
   on all four of cost, speed, control, and division ownership — each
   trades one for another. (Source: workpaper 2026-01-10 operating-model
   matrix.)
3. The vendor-lock-in exposure under shape (B) is materially higher than
   under (A) or (C) because each division will pick vendors without a
   central guardrail. (Source: workpaper 2026-01-08 vendor-exposure
   analysis, cells vendor-concentration.{A,B,C}.)
4. Policy coherence under shape (A) is strongest; policy coherence under
   (B) is weakest; policy coherence under (C) sits in the middle but
   depends on the strength of the standing-policy guardrails Group IT
   maintains. (Source: workpaper 2026-01-10 cell policy-coherence.)
5. Hannah Novak's governance concerns (raised at the week-3 interviews)
   are addressable under all three shapes but are least costly to address
   under (C). (Source: interview notes, Novak 2025-12-15.)

## Provocations (1–2, with the disagreement they invite)

P1. "The hybrid answer (C) is the obvious one and probably wrong — it
    will give you policy coherence on paper and division independence in
    practice, and in year two you will discover that neither is real."
    Invites: Jon Maren (pro-federated) to argue the model will degrade to
    (B); Ellen Park (pro-centralised) to argue it will degrade to (A);
    Novak to argue the governance mechanism needs explicit teeth either
    way.

P2. "The sponsor choice (which person and function owns the chosen shape
    for the first eighteen months) matters more than the shape choice. The
    workshop should produce a sponsor as well as a shape; a shape without
    a sponsor is a document."
    Invites: Chen (as sponsor-of-the-sponsor) to accept or reject the
    framing; the division presidents to argue which of them can plausibly
    sponsor the other three; Legal to constrain the candidate list.

## Format constraint

- Four pages rendered (~400–500 words per page as a rough length check).
- Four-page sequence: SCQA opener (p.1), starting claims (p.2), one or
  two exhibits that anchor them (p.3), provocation page (p.4).
- Back-of-page-1 AI-use paragraph (separate deliverable).
- Three to five exhibits total across pp.1–4 (placeholder captions in the
  exercise; real exhibits attach for the live workshop).
- Provenance footer row at the bottom of p.4.

## What the pre-read is NOT

- Not a reading of the workpapers. The workpapers are the evidence pack
  attached separately; the pre-read is the governing argument.
- Not a recommendation. The engagement has views on (A)/(B)/(C) but the
  pre-read does not pre-announce them; the room decides.
- Not a seminar handout on operating models in general.
```

Notes on the brief itself:

- The decision is named first — three specific options for one decision; what-is-not-decided is also named.
- Participants carry a one-line context that shapes how each will read the pre-read, not a generic "CFO" tag.
- Claim 2 (no-shape-wins-on-all-four) is the one the rest of the pre-read is built against. If the room agreed with Claim 2 after the pre-read, Page 4's provocations do the rest of the work.
- The provocations are two in number, not a list. The exercise invited "one or two"; two is fine when the second genuinely invites a different axis of disagreement (shape vs sponsor).

### 2.2 `candidate-framings.md` — the three framings, chosen marked

Prompt used to commission the three framings (the D1 analogue from the mod-106 loop, specialised):

```
SYSTEM
You are drafting three distinct top-level framings for a four-page workshop
pre-read. The three framings must have DISTINCT top-level groupings — e.g.,
by decision-point, by participant role, by horizon, by driver — not three
variations on one grouping.

For each framing:
  - Name the four page headlines as claim-shaped sentences (subject + verb +
    specific claim), not as topics.
  - For each page, name the exhibit (one line, what the exhibit would show).
  - Name the top-level logic of the framing in one sentence.

Do NOT recommend one of the three. I will choose.

USER
Workshop brief:
  [paste workshop-brief.md]

Produce three distinct framings under the above constraints.
```

The raw D1 output is saved at `runs/d1-claude-opus-4-7-2026-01-14-1620.md`. The three framings it produced (lightly cleaned for formatting):

**Framing A — by shape (the model's default).** Top-level logic: each page compares the three operating-model shapes on a different dimension. Pages: *(1) "The three shapes trade cost, speed, control, and division-ownership differently"* (exhibit: 4-dim matrix); *(2) "Shape (B) carries the largest vendor-lock-in exposure, (A) the smallest"* (exhibit: vendor-concentration bar); *(3) "Policy coherence varies across shapes but depends more on guardrail strength than shape"* (exhibit: policy-coherence vs guardrail-strength plot); *(4) "The quiet-cost of (C) is operating-model ambiguity that lands in year two"* (provocation page).

**Framing B — by decision-point (what the workshop must choose first).** Top-level logic: each page is the next-upstream decision the workshop must make before the shape question is live. Pages: *(1) "The workshop must first decide what 'policy coherence' means operationally, before it can rank shapes on it"* (exhibit: operational-definition options); *(2) "The workshop must next decide what the eighteen-month sponsor function is"* (exhibit: sponsor-role matrix); *(3) "Only with those two decisions settled can the shape question be answered against workpaper evidence"* (exhibit: dependency diagram); *(4) "Two provocations — hybrid may not be stable; sponsor matters more than shape"* (provocation page).

**Framing C — by participant stake (what each participant is bringing).** Top-level logic: each page is the view of one participant cohort, so the room enters having heard the others' stakes. Pages: *(1) "The CFO's view: capex and recovery horizon by shape"* (exhibit: capex table); *(2) "The CIO's view: continuity with current pilots and vendor relationships"* (exhibit: pilot-to-shape mapping); *(3) "Chief Legal's view: vendor-lock-in exposure and governance mechanism"* (exhibit: vendor-concentration + governance-model matrix); *(4) "The division presidents' views: division ownership and sponsor candidates"* (provocation page).

**Chosen framing: B (by decision-point).** One-sentence justification: *"The brief's starting claim 2 — no shape wins on all four — is only load-bearing if the workshop has settled what 'wins' means; Framing B surfaces that upstream decision as the pre-read's spine and lets the shape question be a comparison rather than a popularity contest."*

**Why not A.** It is the model's natural default and reads cleanly, but it treats the shape question as the pre-read's primary decision. The brief's starting claims make clear that the pre-read's job is to surface the two upstream decisions (what policy coherence means; who sponsors the shape for 18 months) before the shape question is useful.

**Why not C.** It is honest about participant stakes but risks the workshop entering as four separate stakeholder negotiations rather than one shared decision. Pre-read readers would arrive looking for "my view" and defend it, rather than looking for the governing argument and arguing against it.

### 2.3 `pre-read.md` — the four-page final pre-read (chosen framing, rewritten in voice)

The D2 prompt (chosen framing to page bodies):

```
SYSTEM
You are drafting the body text of a four-page workshop pre-read for DiversiCo,
under the chosen framing: by decision-point. Each page has: one claim-shaped
headline; 2-4 supporting sentences (not bullets); one placeholder exhibit
caption. Page length ~400-500 words.

Vocabulary slots (use these phrases the room uses, not synonyms):
  - "shape" (not "model" or "operating model"), when referring to (A)/(B)/(C).
  - "picking our shape" (not "selecting an operating model").
  - "policy coherence" (not "governance alignment").
  - "standing policy" (not "AI policy framework").
  - "the Hannah point" (the engagement's shorthand for Novak's governance
    concerns; use once in p.3 if it lands).

Write for the four participants least likely to have read anything in the
engagement before the pre-read (the three division presidents and Legal).
Avoid the model's default register — no "best-in-class", no "clear line of
sight", no "going forward".

USER
Chosen framing:
  [paste Framing B's page headlines and exhibits]

Workshop brief:
  [paste workshop-brief.md]

Workpapers (notional references):
  [cite workpaper labels with cell references]

Produce the four-page body.
```

The raw D2 output is at `runs/d2-claude-opus-4-7-2026-01-14-1710.md`. The unedited draft is preserved at `drafts/page-bodies-raw.md`. The judged-and-rewritten final pre-read follows.

```markdown
# DiversiCo AI operating-model workshop — pre-read

Workshop: 2026-01-26, 09:00–17:00, DiversiCo HQ (Boardroom 4).
Decision: approve one of three Q1-FY27 operating-model shapes for AI across
the four divisions (Automation, Fluid Systems, Precision Components,
Services).

[AI-use paragraph on the back of this page — see separate note.]

---

## Page 1 — What this workshop is choosing

> **The shape question is live only once two upstream decisions are settled.**

The engagement team has spent six weeks inside the four divisions'
current-state AI use and has one week of workpaper output ahead of this
workshop. The team's finding — stated as the starting claim on page 2 — is
that none of the three shapes (A, B, C) is best on all four of cost, speed,
control, and division ownership. Each trades one for another. Choosing
between them is a judgement about which trades DiversiCo is willing to make.

But the shape question presupposes two upstream decisions the workshop has
not yet made, and the pre-read is explicit about them so the room can dispatch
them in the morning rather than collapse into them at 15:00:

- **What does "policy coherence" mean operationally?** The workpapers rank
  the three shapes on policy coherence (shape A strongest, B weakest, C
  mid). Those rankings are only comparable if the room agrees on what the
  thing is. Is "policy coherence" the ability to answer one vendor-use
  question with one answer across divisions? Is it standing-policy fit
  across divisions' different risk appetites? Something else? Pages 2 and 3
  carry workpaper evidence, but the room decides what the evidence is
  evidence of.

- **Who sponsors the chosen shape for the first eighteen months?** A shape
  without a named sponsor degrades. The pre-read's second provocation on
  page 4 argues that the sponsor choice is the more consequential of the
  two choices on the table. The room may disagree with that framing; that
  is what the provocation is for.

With those two settled, the shape question has a straight answer against
the workpaper evidence. Without them, it is a vote.

**Exhibit 1.** Dependency diagram — the two upstream decisions feed the
shape question; the shape question feeds the Q1 pilot-portfolio and capex
decisions scheduled for the week-10 steering committee.

---

## Page 2 — The starting claims the room enters with

> **No shape wins on all four dimensions; the choice is which trade the firm
> is willing to make.**

The six-week diagnostic produced five load-bearing claims. The pre-read
does not ask the room to accept them; it asks the room to arrive having
read them so the morning can be spent on the two upstream decisions rather
than on reconstructing the diagnostic.

- **Claim 1.** The three current pilots (Automation × 2, Services × 1) are
  producing per-pilot value but are not operating under a shape that scales
  to Fluid Systems or Precision Components. (Workpaper 2025-12-18 pilot
  review, pp. 4–11.)

- **Claim 2.** Of (A), (B), (C), no shape is best on all four of cost,
  speed, control, and division ownership. Each trades one for another.
  (Workpaper 2026-01-10 operating-model matrix, cells
  score.{A,B,C}.{cost,speed,control,ownership}.)

- **Claim 3.** Vendor-lock-in exposure is materially higher under shape (B)
  because each division will pick vendors without a central guardrail.
  (Workpaper 2026-01-08 vendor-exposure analysis, cells
  vendor-concentration.{A,B,C}.)

- **Claim 4.** Policy coherence under (A) is strongest; under (B) weakest;
  under (C) depends on whether Group IT maintains the standing policy
  with teeth or with wallpaper. (Workpaper 2026-01-10 cell
  policy-coherence.)

- **Claim 5.** The Hannah point — the governance concerns Hannah Novak
  raised in the week-3 interviews — is addressable under all three
  shapes, but is least costly to address under (C). (Interview notes,
  Novak 2025-12-15.)

**Exhibit 2.** 4-dimension matrix — the three shapes scored against cost,
speed, control, and division ownership, with the scoring notes referenced
to workpaper cells.

---

## Page 3 — The evidence that anchors the claims

> **The vendor-lock-in exposure is the single biggest axis the shape
> choice moves; policy coherence is the next.**

Two exhibits carry the load for the morning's discussion of claims 3 and 4.

**Vendor concentration.** Under shape (B), each division's independent
vendor selection produces a concentration that, under the workpapers'
pessimistic-case assumptions, lands five of six divisions on a single
primary vendor by month twelve — the vendor-lock-in exposure Legal has
twice flagged in FY26. Under (A), the CoE's vendor rationalisation keeps
primary vendors to three-of-six. Under (C), the result is sensitive to how
the "approved list" is constructed; the workpapers model two cases, one
closer to (A) and one closer to (B).

**Policy coherence.** The workpapers score policy coherence on three
dimensions: cross-division answer consistency, standing-policy fit, and
escalation-path clarity. Under (A), all three are strongest. Under (B), all
three are weakest. Under (C), the scoring depends entirely on whether the
Group IT standing policy has operational teeth (enforcement, review, and
escalation authority) or whether it is a document that divisions quote at
each other. The Hannah point — that governance without teeth is governance
in name — bears here.

**Exhibit 3.** Vendor-concentration bar chart — primary-vendor counts by
division under each shape, pessimistic and central cases.

**Exhibit 4.** Policy-coherence matrix — three dimensions × three shapes,
with the (C)-dependent cells highlighted.

---

## Page 4 — Come ready to argue

> **Two provocations. The workshop's work is harder if the room has read
> them and has a view.**

**Provocation 1.** *The hybrid (C) is the obvious answer and probably
wrong.* The engagement's view, after the six-week diagnostic, is that (C)
produces policy coherence on paper and division independence in practice,
and in year two the room will discover that neither is real — divisions
will have picked vendors inside their "approved list" that are near
one-of-two for the standing policy, the CoE's policy authority will have
been renegotiated twice, and the shape will have degraded to something
closer to (B) than anyone selected. The engagement does not ask the room
to accept this view; the engagement asks the room to argue against it.
Jon Maren has a reason (B) should be chosen openly rather than arrived at
sideways; Ellen Park has a reason (A)'s policy authority is stronger than
(C)'s even on paper; Hannah Novak has a reason the governance mechanism
needs explicit teeth regardless of shape. The room's response to this
provocation is the first ten minutes of the afternoon.

**Provocation 2.** *The sponsor choice matters more than the shape choice.*
The engagement's view is that whichever shape is picked, the first eighteen
months are owned by one named function and one named person. A shape with
a sponsor at a function with cross-division authority (CIO, COO) carries
further than a shape with a sponsor at a function with division-specific
authority (a division president, rotated or singular). The room will have
to decide this. Sarah Chen as sponsor-of-the-sponsor will accept or reject
the framing; the division presidents will argue which of them can
plausibly sponsor the other three; Legal will constrain the candidate list
to names where the governance authority already exists. If the pre-read
does its work, the afternoon's second question is answered in the room
rather than deferred to a follow-on memo.

**Exhibit 5.** Sponsor-candidate matrix — four candidate functions × four
load-bearing sponsor attributes (cross-division authority, standing
policy ownership, pilot-portfolio continuity, Legal-acceptable).

---

**Provenance footer.**
| drafted_by | source | verified_by | verified_on | notes |
|---|---|---|---|---|
| Tom Reilly + claude-opus-4-7 (2026-01-14) | workshop-brief.md (2026-01-12); workpapers 2025-12-18, 2026-01-08, 2026-01-10; interview notes 2025-12-15 (Novak) | Priya Mehta (senior partner review, 2026-01-15) | 2026-01-15 | Four-page pre-read; AI-use paragraph on back of p.1; raw AI runs under `runs/`; diff note under `diff-note.md`. Under firm's enterprise Anthropic agreement; transcript tools not in play for pre-read work. |
```

### 2.4 `ai-use-paragraph.md` — the Chapter-5 disclosure for the pre-read

Position in the pre-read: back of page 1 or inside-front-cover note.

```markdown
**AI use during this workshop.**

The pre-read you are reading was drafted by the engagement team with
Claude Opus 4.7, running on our firm's enterprise Anthropic agreement
(no training on our content, data retained under our firm's DPA with a
30-day post-engagement deletion policy). The engagement team wrote the
brief and provocations; the model produced candidate framings and page
bodies; the team chose, rewrote, and sourced every claim to the
workpapers or interview notes cited.

On the day, the facilitator (Tom Reilly) will have a facilitator-side
assistant open on his laptop only — Claude Opus 4.7, loaded with this
pre-read and the agenda — for fast analogue, counter-example, and
pattern-naming support. The assistant does not hear the room; it only
receives what the facilitator types to it. It is on his screen alone.
Anything that lands in the room will land in his voice.

Transcription will run on Otter.ai enterprise tier, stored on US-East
servers under DiversiCo's standing DPA with our firm; vendor does not
train on the content; transcript deleted 30 days after engagement close
(on or before 2026-04-28). If you prefer transcription paused for a
specific comment, say "off the record"; say "back on" when done. If you
prefer not to be quoted by name in the Monday synthesis, let Tom know
by end of day. If you prefer the facilitator to work without the
assistant, say so at the open and he will close it.

Specific opt-out routes: direct to Tom Reilly (tom.reilly@[firm].com,
+1 617 555 0143) by 2026-01-24 EOD. A one-page written-consent form
is attached for anyone who prefers to document opt-out choices in
advance. Any questions, please raise with Tom before the workshop.
```

Notes on the paragraph:

- Names specific tools (Claude Opus 4.7, Otter.ai enterprise tier), not generic "AI".
- Names what each tool sees and does not see, distinguishing the
  transcription-sees-everything case from the assistant-sees-facilitator-paraphrases case per Chapter 5.
- Specific opt-outs with a route (name, email, phone, deadline).
- The DPA reference carries the client name and the specific retention commitment, not a hand-wave at "our DPA".

### 2.5 `diff-note.md` — the half-page reflection

```markdown
# Diff note — what the model drafted well, what we rewrote

## Chosen framing

Chose Framing B (by decision-point). Reasoning: the brief's load-bearing
claim 2 (no shape wins on all four) is only useful if the workshop has
settled what "wins" means — Framing B makes that upstream decision the
pre-read's spine. Framing A was the model's default and clean but treated
shape as the primary question. Framing C was honest about stakes but
risked the workshop becoming four parallel negotiations.

## Two kill-or-rewrite calls from the judge step

**Page 3 kill: the vendor-concentration claim as the model drafted it.**
The D2 draft stated *"shape (B) produces five-of-six divisions on a
single primary vendor by month twelve, a 2.4x concentration multiple over
(A)"*. The 2.4x multiple is not in the workpapers; the model invented it.
Rewrote to carry only the specific primary-vendor-count claim with the
workpaper cell references. The 2.4x multiple as drafted would have been
challenged in the room on specificity and we would not have been able to
source it.

**Page 1 rewrite: the "policy coherence" definition question.** The D2
draft had *"the workshop will clarify policy coherence's operational
definition."* That is seminar language — policy-coherence-as-vocabulary
project. Rewrote to name three candidate definitions (cross-division
answer consistency; standing-policy fit; escalation-path clarity) and ask
the room to pick one. Converts the page from a framing move to a
decision the room can actually make in twenty minutes.

## One place the model draft was better than cold-drafting would have been

Page 4's second provocation ("sponsor choice matters more than shape
choice"). The engagement team had the view but had not phrased it as a
provocation; the model's first draft read *"consider whether the sponsor
choice carries more weight than the shape choice."* Weak. But the
*structure* — put the sponsor question on the same page as the shape
question, written as position-taking — was the move. Cold-drafting would
have put the sponsor question in a separate memo and the pre-read would
have been 25% less forceful. Credit to the model for the structural
move; we rewrote it to position-taking shape.

## One provocation-strengthening rewrite

Provocation 1 as drafted by the model:
> "Should we consider whether the hybrid model has some structural
>  weaknesses that only become apparent over time?"

That provocation produces nothing in the room. No participant has a
view on *"should we consider whether..."*. Rewrote to position-taking:
> "The hybrid (C) is the obvious answer and probably wrong."

The rewrite gives Jon Maren, Ellen Park, and Hannah Novak each a reason
to argue, each from a different direction. Position-taking.

## Unused provocations and why

The model offered five candidate provocations. We used two; three
unused:

- *"AI operating-model decisions are better made in year two with more
  evidence than in year one with less."* Rejected: produces defensible
  defer-now energy but the CEO explicitly said she wants a decision; a
  provocation that invites the room to argue for the deferral is a
  provocation that undercuts the convener.

- *"Cost is the primary dimension and the workshop should front-load
  it."* Rejected: the CFO already leans toward cost-primacy; a
  provocation that aligns with the CFO's prior produces a 45-minute
  cost monologue, not a workshop argument.

- *"Legal should pick the shape."* Rejected: funny on paper, fatal to
  the relationship with Chief Legal in the room; crosses a political
  line without producing room-usable substance.

The three unused provocations are saved for the retro — they are useful
data on where the model's provocation-generation is strongest (structural
position-taking) and where it is weakest (reading the convener's own
stance).
```

---

## Implementation

The learner implements the technique on their own live workshop. Concretely:

1. **Write the workshop brief by hand.** No model exposure. Save as `workshop-brief.md`. Timestamp precedes any run. Decision named in the first sentence; participant list with per-person context; three to five sentence-shaped starting claims sourced to dated workpapers; one or two provocations.
2. **Commission the three framings (D1).** Prompt in §2.2 specialised to the brief; save raw output verbatim under `runs/d1-<tool>-<model>-<date>.md`.
3. **Pick a framing and argue against the other two.** Save as `candidate-framings.md` with the chosen framing marked and a one-sentence justification that argues against the two rejected.
4. **Commission the page bodies (D2).** Vocabulary slots filled with the room's phrases. Save raw output under `runs/d2-<tool>-<model>-<date>.md` and preserve the untouched draft at `drafts/page-bodies-raw.md`.
5. **Run the judge step then rewrite.** Kill or rewrite the model's hedged provocations, invented numbers, and voice-homogenised headlines. Pin every number to a workpaper cell reference; rewrite every provocation as a position-taking sentence; replace model-register phrases with the room's vocabulary.
6. **Render to four pages.** Hard constraint. Confirm fit at ~400–500 words per page in the firm's template; run the read-the-headlines-only test (reading the four page headlines should give the argument).
7. **Draft the AI-use paragraph and provenance footer.** Named vendor, tier, DPA retention, opt-out routes; provenance row with drafted-by, source, verified-by (named human), verified-on.
8. **Write the half-page diff note.** Two kill-or-rewrite calls tied to specific AI failure modes; one place the model's draft was better than cold-drafting; one provocation strengthening; the unused provocations with rejection reasons.
9. **Submit the bundle.** `workshop-brief.md`, `candidate-framings.md`, `pre-read.md` (plus its four-page rendered PDF), `ai-use-paragraph.md`, `diff-note.md`, and the `runs/` folder.

A learner implementation is ready to use when the engagement folder contains all deliverables, every number in the pre-read sources to a workpaper cell, every provocation is position-taking, and the named reviewer has signed off on the provenance footer.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **Brief is hand-written before model exposure.** Timestamp on `workshop-brief.md` precedes the earliest timestamp in `runs/`. A brief that was drafted after the model is a brief that was influenced by the model; fail.
2. **Decision named in the first sentence of the brief.** If the brief opens with "align on X" rather than "approve one of..." / "pick between..." / "commit to...", the workshop is a seminar and the exercise does not apply.
3. **Three framings have distinct top-level groupings.** Not three rewrites of one framing with different headings. The groupings should be nameable at a sentence level — "by decision-point", "by participant stake", "by horizon" — and different enough that reading the three page-1 headlines gives three different pre-reads.
4. **Chosen framing has a one-sentence justification that argues against the two rejected framings.** "I liked B best" fails; "B surfaces the upstream decisions as the spine where A treats shape as primary and C fragments by stakeholder" passes.
5. **`runs/` has at least two raw files** (D1, D2) with tool name, model version, and ISO date in the filename. Raw files are unedited; the drafts folder holds the unedited D2 output as `page-bodies-raw.md` for diff reference.
6. **Pre-read fits four rendered pages.** Rough check at 400–500 words per page. A pre-read overflowing to five or six pages is a report; a two-page pre-read is a memo and does not meet the brief.
7. **Read-the-headlines-only test.** Reading just the four page headlines gives the pre-read's argument. If reading only "Page 1 — What this workshop is choosing" / "Page 2 — The starting claims the room enters with" / "Page 3 — The evidence that anchors the claims" / "Page 4 — Come ready to argue" does not convey the argument, the headlines are decorative and fail.
8. **Every number sourced to a workpaper reference.** Notional is fine ("workpaper 2026-01-10 cell X.Y"); invented is not. Grep the pre-read for digits and check each.
9. **Two provocations written as position-taking sentences.** "Consider whether..." fails; "X is the obvious answer and probably wrong" passes. At least one provocation names a specific trade-off the engagement has been circling.
10. **Vocabulary pass.** The pre-read uses the room's phrases (the brief's "vocabulary slots") rather than the model's defaults. Grep for "best-in-class", "clear line of sight", "going forward", "unlock", "leverage" — any occurrence is a voice failure.
11. **AI-use paragraph names specific tools, specific opt-outs, and a specific DPA note.** Generic "AI tools" fails; "Claude Opus 4.7 on our firm's enterprise Anthropic agreement" passes.
12. **Provenance footer row complete.** drafted-by (consultant + model + date), source (brief + workpaper refs), verified-by (named human), verified-on, notes. A row with any field blank fails.
13. **Diff note names a kill-or-rewrite call tied to a specific AI failure mode.** Generic "we rewrote in our voice" fails; "the 2.4x multiple was invented, we removed it" passes.
14. **At least one page failed at least one judge-step test on first pass.** If every model-drafted page passed every test, the learner judged leniently; re-run the judge step more sceptically.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 20+/30 with no zero in dimensions 1, 2, 7, or 9.

| # | Dimension | 0 = absent | 1 = shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Decision-shape of the brief** | "align on X" theme language | Decision stated but not disambiguated | Specific decision with option set named; not-deciding-today named |
| 2 | **Participant list specificity** | Roles only | Roles + context for most | Roles + one-line context for all; load-bearing participant flagged |
| 3 | **Starting-claim quality** | Topics, not sentences | Sentences but unsourced | Sentence-shaped, sourced to a dated work product |
| 4 | **Three distinct framings** | Three rewrites of one | Two distinct, one duplicate | Three distinctly grouped at the top level |
| 5 | **Chosen-framing justification** | "I liked this one" | Named a strength | Argued against the two rejected framings |
| 6 | **Four-page fit** | Over 6 or under 3 pages | 5 pages or compressed to 3 | 4 pages, ~400–500 words per |
| 7 | **Read-the-headlines-only test** | Headlines are topics | Some headlines carry the claim | Reading all four headlines gives the argument |
| 8 | **Evidence sourcing** | Any unsourced number | 1–2 unsourced | Every number sourced to workpaper cell or interview |
| 9 | **Provocation shape** | Hedged "consider whether" | Position-taking but mild | Position-taking, specific to the room, invites named disagreement |
| 10 | **Voice specificity** | Model register throughout | Mixed voice | Firm's / client's vocabulary; no "best-in-class" boilerplate |
| 11 | **AI-use paragraph specificity** | Generic "AI tools" | Named tool but no DPA detail | Named vendors, tiers, DPA, retention, opt-outs with route |
| 12 | **Provenance footer complete** | Missing or placeholder | Partial | All five fields filled, verified-by is a named human |
| 13 | **Diff note substance** | No kill-or-rewrite calls | One generic call | Two specific calls tied to AI failure modes; one model-win; one provocation strengthening |
| 14 | **Raw runs preserved** | Missing | Present but no metadata | Present, named with tool/model/date, unedited |
| 15 | **Unused provocations captured** | Not mentioned | Listed without reasoning | Listed with specific rejection reasons |

Score template:

```
Decision-shape of the brief           /2
Participant list specificity          /2
Starting-claim quality                /2
Three distinct framings               /2
Chosen-framing justification          /2
Four-page fit                         /2
Read-the-headlines-only test          /2
Evidence sourcing                     /2
Provocation shape                     /2
Voice specificity                     /2
AI-use paragraph specificity          /2
Provenance footer complete            /2
Diff note substance                   /2
Raw runs preserved                    /2
Unused provocations captured          /2
                                     ────
Total                                /30
```

---

## 5. Common mistakes

- **Writing the brief after the model drafts something.** This is the single most common failure. The brief is the learner's governing argument; if the model writes the brief, every downstream choice bends to the model's framing and the exercise produces a well-formatted AI pre-read rather than a human-carried one. Timestamp the brief before any run.
- **Three "candidate" framings that are three rewrites of one framing.** The model will produce three variations on its default framing unless the prompt is explicit: *"distinct top-level groupings — by decision-point, by participant role, by horizon, by driver — not three variations on one grouping."* If the three framings read similar, the prompt did not bite.
- **Letting the model pick the framing.** If the final prompt asks the model which of the three it would recommend, the choice is lost. The three framings are candidates; the consultant picks and argues against the two rejected.
- **Provocations drafted as "consider whether..." and kept.** No participant has a view on "should we consider whether..."; it is a provocation that cannot be argued against. The model will produce these by default. Explicit sharpening pass in rewrite.
- **False precision in headlines carried from the D2 draft.** The model will produce confident-sounding numbers that are not in the workpapers. "2.4x concentration multiple" where the workpapers show primary-vendor counts but not a multiple. Every number sourced or killed.
- **Voice homogenisation — accepting the model's register.** "Best-in-class", "clear line of sight", "going forward" and the rest of the model's default register will slip in. Grep the final pre-read for these phrases and rewrite them out; most of them signal a load-bearing claim that would survive a plainer sentence.
- **"The decision" turns out to be a theme.** Mid-exercise, the learner realises the workshop is actually a seminar with a vote appended. The right move is to stop and redefine the workshop's purpose, not to force the pre-read to carry a non-decision.
- **Five pages or three.** The four-page constraint is binding. Three pages under-briefs the room; five pages re-opens the report pathology. The rewrite step cuts to four.
- **AI-use paragraph as generic "we use AI tools responsibly".** Chapter 5's whole point is specificity. Named vendors, named tiers, named retention, named opt-outs. The generic shape fails every Chapter 5 test and is worse than no disclosure because it produces false confidence that disclosure was done.
- **Provenance footer with "verified-by: TBD" or "self".** The named-reviewer discipline requires a specific human. For the exercise, a peer or a documented self-verify with a 15-minute pause is acceptable; a blank or a function title (e.g., "the senior partner") is not.
- **Diff note without the model-win line.** The exercise asks for one place where the model draft was better than cold-drafting would have been. Learners who skip this are failing to credit the AI; the exercise is deliberately structured to make the credit explicit, both as a check against reflexive AI-hostility and to teach where the model's lift is real.
- **Unused provocations discarded rather than captured.** The three rejected provocations are data on where the model's provocation-generation is strong and weak. Captured in the retro they improve the next pre-read's library; discarded they are lost.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0)** — the pre-read's drafting-with-AI loop and the provenance-footer discipline instantiate `GOVERN-1.5` (accountable records of AI-assisted content) and `MEASURE-2.9` (surfacing inaccuracies in AI output). The raw-runs folder is the audit trail `MAP-3.5` (documenting AI system outputs and dependencies) requires for downstream reviewers. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — applies when the workshop's decision concerns ML-based product or risk-control choices; the evidence-sourcing and voice-specificity disciplines in the pre-read are stricter when the downstream decision affects a live ML system. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — relevant when a workshop concerns ML-stack incidents, red-team programs, or defensive capability investments. The provocation discipline benefits from the ATLAS vocabulary (tactic / technique / case study) when the room's disagreement is on ML-threat posture. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- A concrete workshop with a specific decision, specific named participants, and specific dated workpapers.
- The client's vocabulary — the three to seven phrases the room owns that the pre-read should use.
- The AI-use paragraph specialised for the client's actual DPA, vendor stack, and jurisdiction.
- The named-reviewer who will sign off on the pre-read (peer, EM, or partner).

Chapter cross-references (from the learning repo):

- [`mod-107/01`](../../../../ai-augmented-consultant-learning/lessons/mod-107-workshop-and-facilitation-design-with-ai-assistants/01-the-ai-augmented-workshop-lifecycle.md) — the four-phase lifecycle and the pre-read brief shape.
- [`mod-107/05`](../../../../ai-augmented-consultant-learning/lessons/mod-107-workshop-and-facilitation-design-with-ai-assistants/05-ai-disclosure-consent-and-the-data-boundary.md) — the AI-use paragraph shape for the back of page 1.
- [`mod-106/01`](../../../../ai-augmented-consultant-learning/lessons/mod-106-ai-augmented-deliverable-craft/01-the-minto-standard-ai-augmented-drafting-loop.md) and [`mod-106/03`](../../../../ai-augmented-consultant-learning/lessons/mod-106-ai-augmented-deliverable-craft/03-the-one-page-exec-memo-scqa-with-ai.md) — the drafting loop and SCQA opener this pre-read specialises.
- [`mod-106/05`](../../../../ai-augmented-consultant-learning/lessons/mod-106-ai-augmented-deliverable-craft/05-deliverable-provenance-and-the-reviewer-of-record.md) — the provenance-footer shape the pre-read's final row follows.

The four-phase workshop lifecycle, the provocation-page discipline, and the room-carries-the-decision invariant are developed in the facilitation canon (Doyle & Straus, Kaner, Brown & Macanufo) and the management-consulting workshop tradition. This solution deliberately does not cite specific paginated editions; the structural rules used are standard across the published facilitation primers and the learner is expected to cross-reference whichever edition their firm's training uses.
