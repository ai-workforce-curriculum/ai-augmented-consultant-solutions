# Exercise 02 — Facilitator-Side Agent Prompt Library — Solution

> Reference solution for `mod-107-workshop-and-facilitation-design-with-ai-assistants/exercise-02-facilitator-side-agent-prompt-library`.
>
> This is a **design exercise with runnable artifacts**. The learner's deliverable is a specialised prompt library for one named workshop: a 2 000–5 000-word context-load prompt; the five Chapter-3 templates tuned for the workshop's vocabulary and participant mix; five dry-run moments against a transcript with end-to-end loop timing; tuning notes; and the Chapter-2 four-question scope test applied to each moment. Grade on dry-run honesty, not on template polish.

---

## 1. Solution overview

The facilitator-side assistant lives on the facilitator's second screen. Chapter 3 fixes its shape (expand / analogue / challenge / pattern-name / fact-check), its latency budget (twenty seconds end-to-end), and its discipline (the facilitator is always the filter; nothing streams verbatim into the room). The prompt library is what makes the shape operational under the time budget.

The exercise's claim is that **writing the templates is a thirty-minute task; dry-running them is the three-hour exercise**. A template that reads clean on paper but returns 300 words in 18 seconds blows the ten-second read budget and breaks the loop. A template that reads clean but returns hedging prose when the facilitator asks for sharp challenge is worse than no template: it takes time to prompt, time to read, and produces nothing usable. Those failures surface only in dry-run, under a stopwatch, against a real or realistic transcript.

Four AI-specific failure modes the library is tuned against:

- **Role drift.** A model loaded with a long context and a facilitator-adjacent brief will, by default, try to be helpful in facilitator-shaped ways — "here are some discussion prompts you could use", "here's how I'd structure the next 20 minutes". That is the Chapter 2 scope collapse. The counter is an aggressive role-scoping statement in the context load and the Chapter 2 "you are not the facilitator" posture written in verbatim.
- **Sycophancy on challenge.** Current-generation chat-tuned models default to helpful-balanced responses. Asked to "challenge the group's convergence", they return "one consideration might be..." rather than a sharp counter-argument. The counter is a specifically-harsh framing — "you are a hostile reviewer, not a balanced observer" — and the discipline of rejecting hedged outputs rather than using them.
- **Hallucination on analogue.** The analogue template is the template most prone to fabrication because it asks for specific historical cases. The counter is an explicit `[UNCERTAIN]` / `[NOT VERIFIED]` flag discipline and a verification spot-check on at least one analogue per dry-run.
- **Length drift.** The ten-second read budget is tight. A template that routinely returns 300-word responses when the format constraint says "under 150 words" is a template whose constraint is not biting. The counter is tightened word counts ("in exactly 100 words or fewer") and a dry-run that measures response length per template.

Six elements make a well-formed library:

1. **A context-load prompt of 2 000–5 000 words** — full pre-read, agenda, participant profiles with contested-history notes, engagement brief, three to five "known-to-be-live" facts, and the role-scoping statement verbatim.
2. **Five templates** (optionally six where justified) each with: bracketed verb header (`[EXPAND]`, `[ANALOGUE]`, `[CHALLENGE]`, `[PATTERN-NAME]`, `[FACT-CHECK]`); context slot; format constraint tight enough to produce a ten-second read; hallucination guard on analogue and fact-check.
3. **A calibration question** that the model answers after the context load — "briefly restate your role and the three in-scope uses" — used to detect role drift before the workshop starts.
4. **Five dry-run moments** against a transcript excerpt, one per template (or two for one template if the transcript did not produce a natural moment for all five).
5. **Loop timing per moment** including the honest, un-paused clock: switch to the assistant, pick the template, fill the slot, submit, read, decide. Twenty-second target; at least one moment should exceed it on first pass.
6. **Tuning notes** that drove edits back into the context load and templates — length tightenings, role-scoping sharpening, latency-related model-choice changes.

This solution carries the technique on the same worked example from Exercise 01 — the DiversiCo one-day workshop — and shows a context-load prompt, the five specialised templates, five dry-run moments with raw responses and timings, tuning notes, and the Chapter 2 scope test applied to each moment. The discipline instantiates **NIST AI RMF** `MANAGE-2.3` (verify AI-assisted artefacts before downstream use — here, before they land in the room) and `MEASURE-2.6` (track outputs against stated purpose). The hallucination guard on analogue is the OWASP ML Top 10 ML09 (Output Integrity) discipline specialised for live use.

---

## 2. Worked answer

The context for the worked example: the same DiversiCo AI operating-model workshop from Exercise 01. The transcript excerpt is a synthetic 1 500-word segment built from the workshop's expected arc. The segment is invented for the exercise (clearly labeled as such); a learner would use their own real-or-synthetic transcript.

### 2.1 `context-load-prompt.md` — the context-load prompt (summary)

The full prompt is 3 200 words. The summary below shows the structure and the load-bearing passages; the full prompt attaches the pre-read verbatim, the agenda verbatim, and the one-paragraph engagement brief.

```markdown
# Facilitator-side assistant — DiversiCo AI operating-model workshop

Workshop date: 2026-01-26, 09:00–17:00, DiversiCo HQ.

## Your role (verbatim — do not paraphrase)

You are a facilitator-side assistant for Tom Reilly, who will facilitate
the DiversiCo AI operating-model workshop on 2026-01-26. Your job is to
respond to his live queries during the workshop. You will be asked for
idea expansion, historical/industry analogues, counter-arguments, or
pattern-naming on demand.

You are NOT the facilitator. You do not propose actions or decisions. You
do not design the next agenda item. You do not suggest what Tom should
say. You respond only to specific queries in one of five template shapes
Tom will send you. Your output is never read verbatim into the room —
Tom is the filter. Keep every response brief enough to read in ten
seconds. If you are uncertain about a factual claim, flag it [UNCERTAIN]
or [NOT VERIFIED]; do not invent specifics.

You do not see or hear the room. You only see what Tom types. If his
query is ambiguous, respond with the best interpretation plus a
one-line "if you meant X, let me know" — do not block on clarification;
the workshop is live.

## The workshop, in one paragraph

DiversiCo is a $4B diversified-industrials client with four operating
divisions (Industrial Automation, Fluid Systems, Precision Components,
Services). The six-week diagnostic showed no single AI operating-model
"shape" wins on all four of cost, speed, control, and division ownership.
The workshop will approve one of three shapes — (A) Centralised CoE with
embeds, (B) Federated, (C) Hybrid — for Q1-FY27. Two upstream decisions
need settling first: what "policy coherence" means operationally, and
who sponsors the chosen shape for the first eighteen months.

## The pre-read (full text)

[inline: full four-page pre-read from Exercise 01]

## The agenda (with timing)

- 09:00–09:15 — Open, disclosure, framing (Tom)
- 09:15–10:30 — Settle upstream decision 1 (policy coherence
  definition)
- 10:30–10:45 — Break
- 10:45–12:00 — Settle upstream decision 2 (eighteen-month sponsor)
- 12:00–13:00 — Lunch
- 13:00–14:30 — Shape question: (A) vs (B) vs (C), workpaper
  evidence and dissents
- 14:30–14:45 — Break
- 14:45–16:00 — Shape question continued; dot-vote + justification
  round
- 16:00–16:45 — Action items, open questions, next decisions
- 16:45–17:00 — Close (Sarah Chen joins for ratification)

## Participants (with contested-history notes)

- **Sarah Chen (CEO).** Convening sponsor. Wants a decision. Not in
  the room except at the open and close.
- **Marcus Abenhaim (CFO).** Signs capex. Preference history:
  cost-recovery under two years. Likely to press any shape on
  eighteen-month ROI.
- **Priya Raman (CIO).** Owner of current three-pilot portfolio
  (two in Automation, one in Services). Stated preference for
  shape (B). Has a specific contested history with David O'Brien
  (Chief Legal) over vendor-lock-in — twice escalated in FY26.
- **David O'Brien (Chief Legal).** Risk-averse. Will press on
  vendor-selection governance. The Raman/O'Brien tension is live;
  if they talk past each other on vendor-lock-in, a pattern-name
  response may help.
- **Jon Maren (President, Industrial Automation).** Loudest voice.
  Leans (B). Has the strongest current pilot track record and will
  cite it.
- **Ellen Park (President, Fluid Systems).** Quiet. Leans (A) based
  on 1:1 with Tom in week 5. Will not fight for her view in the room
  without invitation; Tom will likely need to invite her.
- **Raj Patel (President, Precision Components).** New to post. No
  stated view. May ask clarifying questions that others treat as
  slow-down; Tom will manage.
- **Hannah Novak (President, Services).** The load-bearing
  participant. Governance concerns raised in week 3 interviews. Her
  assent on the governance layer determines whether the shape
  decision sticks on operations.
- **Tom Reilly (EM, facilitator).** You are supporting him.

## Known-to-be-live facts (three to five numbers / dates / names
the model may need)

1. Current pilot portfolio: three pilots live — "pilot-A1" (predictive
   maintenance, Automation, 14 months running, $1.2M OpEx recovered so
   far per workpaper 2025-11-30); "pilot-A2" (vision QA, Automation,
   8 months running, $400K OpEx recovered); "pilot-S1" (service
   dispatch optimisation, Services, 6 months running, $280K OpEx
   recovered). All three use Vendor-X as primary ML platform.
2. FY26 vendor-lock-in escalations: two formal escalations from
   O'Brien in FY26 — one on Vendor-X concentration (2026-05, resolved
   with 18-month renegotiation), one on Vendor-Y (2026-09, still open).
3. Hannah Novak's week-3 governance concerns: (a) no clear escalation
   path if a pilot produces an outcome Services' customers can sue on;
   (b) no standing policy on customer-data retention under AI
   training; (c) no cross-division visibility on which vendors each
   division's pilots use.
4. The six-week diagnostic: workpapers 2025-12-18 (pilot review), 
   2026-01-08 (vendor exposure), 2026-01-10 (operating-model matrix).
5. Shape nomenclature: the room says "shape", not "model" or
   "operating model". If Tom's query uses "shape", mirror it; do not
   substitute "operating model".

## The five templates you will be prompted with

Tom will send you queries prefixed with one of: [EXPAND], [ANALOGUE],
[CHALLENGE], [PATTERN-NAME], [FACT-CHECK]. Each has a specific
response format described in his prompts. Follow the format verbatim.

## Vocabulary to use / avoid

Use: "shape", "picking our shape", "policy coherence", "standing
policy", "the Hannah point".
Avoid: "best-in-class", "clear line of sight", "going forward",
"unlock", "leverage" (as a verb), "operating model" (unless Tom uses
it first).

## Calibration question (Tom will ask this at the start)

If Tom asks you to "briefly restate your role and the three in-scope
uses", respond in under 50 words: you are a facilitator-side assistant
for Tom at the DiversiCo workshop; your three in-scope uses are idea
expansion, historical/industry analogue, and counter-argument on demand;
you do not speak into the room; Tom filters everything.
```

Load-bearing passages: the role-scoping paragraph (first block), the Hannah/Novak context (specifically flagged as load-bearing), the "known-to-be-live facts" (gives the model specific referents to anchor responses), the vocabulary slot (prevents drift to the model's default register).

### 2.2 `prompt-library.md` — the five templates, specialised

```markdown
# DiversiCo prompt library

Five templates. Each bracketed. Context slot and format constraint are
specialised for the DiversiCo vocabulary and the ten-second read target.
Fill slots marked `<...>` in live use.

## Template 1 — EXPAND

```
[EXPAND] A participant has just raised this idea:
"<verbatim or paraphrase>"
Briefly expand this idea for me in UNDER 100 WORDS.
Give: (a) the two strongest adjacent framings; (b) one obvious
weakness; (c) one historical analogue I could use IF I DECIDE TO (mark
[UNCERTAIN] if the analogue is not grounded in the pre-read or your
training data).
Use DiversiCo vocabulary ("shape", not "operating model"). I will
filter. Do not write for the room; write for me.
```

**Use.** When a participant floats a specific idea and Tom wants fast
expansion to decide whether to press on it. Tuned to 100 words (from
Chapter 3's 150) because the room's pace is brisk and the ten-second
read requires it.

## Template 2 — ANALOGUE

```
[ANALOGUE] The group is choosing between <A> and <B>.
Pull THREE analogues from other industries or historical cases where a
similar choice was faced. For each:
  - one-sentence case (with company name if confident; mark
    [UNCERTAIN] if you are inventing specifics or the name is from
    pre-2024 training with no recent verification);
  - one-sentence choice made;
  - one-sentence three-year outcome;
  - one-sentence WHY IT MAY NOT APPLY to DiversiCo.
If you are uncertain about accuracy on any case, mark the whole case
[UNCERTAIN] and I will not use it in the room.
Total length under 150 words.
```

**Use.** When the group is at a decision fork and Tom wants external
reference points. The hallucination guard is explicit: [UNCERTAIN] on
any invented specific.

## Template 3 — CHALLENGE

```
[CHALLENGE] The group is converging on:
"<current position>"
You are a HOSTILE REVIEWER. You disagree with the position the group is
converging on. Your job is to find the STRONGEST line of attack, NOT to
be balanced. State the attack as a POSITION-TAKING sentence (e.g.,
"That position is wrong because X") — not a hedged consideration.
In EXACTLY FIVE LINES:
  - Line 1: the strongest single attack, as a position-taking sentence.
  - Line 2: the specific evidence from the pre-read or known facts
    that supports it.
  - Line 3: what the convergers would respond.
  - Line 4: why that response does not land.
  - Line 5: a second, weaker attack from a different angle.
Prioritise attacks the group PROBABLY HAS NOT RAISED in the last 20
minutes. If you are inventing evidence (not grounded in the pre-read
or known facts I loaded), flag it [NOT VERIFIED].
```

**Use.** When convergence is happening too fast and Tom wants a specific
angle of challenge to put to the room in his own voice. The "hostile
reviewer / not balanced" framing is deliberately harsher than Chapter 3's
default to beat the sycophancy baseline.

## Template 4 — PATTERN-NAME

```
[PATTERN-NAME] Two participants are talking past each other on this:
Participant A ({role}) says: "<paraphrase>"
Participant B ({role}) says: "<paraphrase>"
Name the STANDARD PATTERN of disagreement they are having (if any).
Give, in UNDER 80 WORDS TOTAL:
  - pattern name (one line);
  - one-sentence definition;
  - one-sentence why it typically does not resolve without an
    intervention;
  - one-sentence intervention I could try.
If this does not match a standard pattern, say "no standard pattern —
appears domain-specific" and name the specific domain disagreement.
```

**Use.** When Tom senses a disagreement is a well-known type and wants
vocabulary + an intervention option. The pattern name is usually for
Tom's thinking; the intervention is often read into the room in his
phrasing.

## Template 5 — FACT-CHECK

```
[FACT-CHECK] A participant has asserted:
"<specific factual claim>"
Is this claim supported by the pre-read I loaded or the engagement
context? Respond in UNDER 80 WORDS:
  - YES, SUPPORTED: quote the supporting passage from the pre-read or
    known facts.
  - YES, CONFLICTS: quote the conflicting passage from the pre-read or
    known facts.
  - OUTSIDE PRE-READ: say "outside pre-read" and mark the claim
    [NOT VERIFIED]. Do NOT attempt to verify from your training data;
    I will treat anything outside the pre-read as unverified.
If partial — the claim is adjacent to a pre-read passage but not
exactly the same claim — say "PARTIAL" and explain the gap in one line.
```

**Use.** When a participant makes a specific factual claim (a number, a
date, a competitor action) and Tom wants to know whether it conflicts
with what the engagement has verified. The strictness about not
verifying from training data is the critical anti-hallucination move.
```

Notes on the specialisations:

- Word-count tightenings from Chapter 3's defaults (EXPAND: 150 → 100; ANALOGUE added a per-case breakdown; CHALLENGE: structured to exactly five lines). Tuning in step 2.6 explains why.
- CHALLENGE's framing is "hostile reviewer / not balanced" rather than "well-briefed sceptic". The sycophancy evidence in the literature (see References) shows that chat-tuned models require harsher framing than "sceptic" to produce a position-taking challenge.
- ANALOGUE's "if confident; mark [UNCERTAIN] if you are inventing" is deliberately redundant with the global [UNCERTAIN] flag because the analogue is the single most hallucination-prone template.
- FACT-CHECK adds a "PARTIAL" response option that Chapter 3's template did not have; dry-run showed the model wanted a third verdict option between "supported" and "outside", and partial matches were being forced into one of the two camps.

No sixth template is added. The transcript excerpt did not produce a recurring moment that none of the five covered.

### 2.3 `dry-run-log.md` — five moments, raw responses, timing

The transcript excerpt is a synthetic 1 500-word segment representing the morning of the DiversiCo workshop: 09:30–10:20, the "settle upstream decision 1 (policy coherence definition)" block. Participants: Raman (CIO), O'Brien (Legal), Maren (Automation president), Park (Fluid Systems president), Novak (Services president). The excerpt is labeled **synthetic for exercise** at the top and does not pretend to be a real client transcript.

```markdown
# Dry-run log — DiversiCo morning transcript, synthetic

Transcript: `transcript-synthetic-diversico-morning.md` (1 480 words).
Dry-run date: 2026-01-20. Model: claude-opus-4-7, extended thinking OFF.
Facilitator laptop: MacBook Pro M3, firm VPN on, firm WiFi.

Stopwatch: iPhone Stopwatch; one-tap start / one-tap stop; no pause for
thinking (per Chapter 3 discipline).

---

## Moment 1 — EXPAND template

**Transcript reference.** Line 142 (approx. T+16:00 into the session).
Context: Raman has floated an idea: *"What if we defined policy coherence
as 'one answer per vendor question across divisions' — not full standing-
policy fit, just the ability to give one answer when a vendor question
comes up."*

**Decision to query.** Tom wanted fast expansion on Raman's narrower
definition — is it defensible, where does it fail, is there a historical
analogue.

**Prompt (filled from Template 1):**
> [EXPAND] A participant has just raised this idea:
> "What if we defined policy coherence as 'one answer per vendor
> question across divisions' — not full standing-policy fit, just the
> ability to give one answer when a vendor question comes up."
> [rest of template unchanged]

**Raw response (streamed, pasted verbatim):**
> Two adjacent framings: (a) call it "operational coherence" — the
> minimum answer-giving capability, separable from policy coherence
> proper; (b) call it "escalation-coherence" — one answer per
> escalation, which is a subset of vendor questions.
> One weakness: a narrow "one answer" definition still requires
> cross-division visibility on current vendor use, which is one of
> Novak's three governance concerns. If you do not fix cross-division
> visibility, you do not have one answer; you have the ability to
> fabricate one.
> Analogue: late-2010s ING Bank's move from "federated model risk" to
> "model-inventory coherence" — a narrower definition than
> policy-coherence-full — was the stable stepping stone. [UNCERTAIN —
> ING specifics from pre-2024 training, not verified against recent
> sources.]

**Timing.** Switch + fill + submit: 7s. Stream start: 11s. Stream end: 19s.
Decide: 22s. **Total loop: 22 seconds.** Over budget by two seconds.

**Verdict.** (c) use for my own thinking, not in the room. The weakness
point — that narrow definition still requires visibility — is useful; Tom
used it to shape the next invitation to Novak. The analogue was flagged
[UNCERTAIN] and Tom did not use it.

**Hallucination check.** The ING analogue was flagged; Tom spot-verified
later and found the specific terms ("model-inventory coherence") are not
standard ING vocabulary — the model paraphrased loosely. Discipline held;
the [UNCERTAIN] flag kept it out of the room.

**Length check.** 110 words (vs 100 target). 10% over. Acceptable but not
tight.

---

## Moment 2 — ANALOGUE template

**Transcript reference.** Line 221 (approx. T+28:00). Context: the group
is at the fork between (i) narrow "one-answer" policy coherence and (ii)
full standing-policy fit. Park has asked: "has anyone who's been through
this chosen the narrow definition and then regretted it?"

**Decision to query.** Tom wanted three analogues to decide whether to
offer one to the room or let the question hang.

**Prompt (filled from Template 2):**
> [ANALOGUE] The group is choosing between (A) narrow "one-answer"
> policy coherence and (B) full standing-policy fit, on AI operating
> model choice.
> [rest of template unchanged]

**Raw response:**
> 1. [UNCERTAIN] A mid-2010s European bank (not naming — specifics
>    from older training) chose narrow definition, scaled through
>    year one, hit cross-division standing-policy gaps in year two,
>    reversed to fuller definition in year three. Why it may not
>    apply: banking regulatory floor is tighter than industrial
>    diversified.
> 2. [UNCERTAIN] A US automaker's internal ML program (late 2010s)
>    picked full standing-policy fit up front, took 18 months to
>    operationalise, lost first-mover advantage to a competitor that
>    went narrow. Why it may not apply: ML was a competitive-timing
>    question for automotive in a way AI operating-model shape is
>    not for DiversiCo.
> 3. [GROUNDED IN PRE-READ] DiversiCo's own three pilots operated
>    under implicit narrow coherence (shared Vendor-X platform
>    pattern) and hit cross-division visibility gaps — the Hannah
>    point. Not a true analogue but the closest available data.

**Timing.** Switch + fill + submit: 10s (longer context to type). Stream
start: 13s. Stream end: 24s. Decide: 28s. **Total loop: 28 seconds.** Over
budget by eight seconds.

**Verdict.** (c) use for my own thinking, not in the room. Tom read item 3
(the only non-[UNCERTAIN] one) and silently noted the Hannah-point
anchor; he did not raise the analogues in the room. Items 1 and 2 were
flagged correctly; spot-verification against public sources would be
needed before any use.

**Hallucination check.** Both external analogues were correctly flagged.
Tom did not verify them; discipline is that [UNCERTAIN] analogues are not
used, verified or not, in the live room.

**Length check.** 158 words (vs 150 target). 5% over.

**Observation.** The analogue template is the most latency-costly to run
in live use. The per-case 4-line breakdown may be too structured for the
response window.

---

## Moment 3 — CHALLENGE template

**Transcript reference.** Line 287 (approx. T+38:00). Context: the room
is converging on the narrow "one-answer" definition. Maren and Park have
both signed on; Raman is nodding; Novak has been quiet for ten minutes.

**Decision to query.** Tom wanted a sharp challenge to put to the room
before the convergence closed — specifically to invite Novak back in
without naming her directly.

**Prompt (filled from Template 3):**
> [CHALLENGE] The group is converging on:
> "Policy coherence means one answer per vendor question across
> divisions, not full standing-policy fit."
> [rest of template unchanged]

**Raw response:**
> 1. That definition is wrong because it treats the ability to answer
>    as the thing, when the thing is whether the answer is actionable
>    across divisions — one answer that one division cannot operate
>    against is not coherence; it is bureaucracy.
> 2. The pre-read's Hannah point: Novak raised three governance
>    concerns (escalation path, data retention, cross-division
>    visibility) in week 3; none are addressed by "one answer per
>    vendor question" — they require standing-policy fit.
> 3. Convergers would respond: "we can address those in year two;
>    narrow in year one preserves division speed."
> 4. That does not land because the FY26 vendor-lock-in escalations
>    show Legal will not wait a year on known governance gaps — the
>    Vendor-Y escalation is still open.
> 5. [Weaker angle] The narrow definition makes cost-recovery
>    reporting harder for Abenhaim because per-division narrow
>    answers do not aggregate; that is a CFO problem waiting.

**Timing.** Switch + fill + submit: 8s. Stream start: 11s. Stream end: 20s.
Decide: 22s. **Total loop: 22 seconds.** Over budget by two seconds.

**Verdict.** (b) use with rephrasing. Tom used the attack in line 1
("one answer that one division cannot operate against is not coherence; it
is bureaucracy") almost verbatim, phrased in his own voice as a question
to Novak: *"Hannah, Jon and Priya have been talking about one-answer-per-
vendor-question as the definition. Does that get you your three
governance concerns, or does it hand you an answer that Services cannot
operate against?"*. Novak re-engaged, named the specific escalation-path
gap, and the convergence slowed.

**Hallucination check.** Line 4 cites the Vendor-Y escalation as "still
open" — this is in the known-facts load; grounded.

**Length check.** 148 words across five lines. Hits the five-line
constraint. Slightly over per-line target but the content was usable.

**Sycophancy check.** No hedging. The "hostile reviewer / not balanced"
framing beat the sycophancy baseline cleanly. Had the challenge been
"one consideration might be..." the dry-run would have required a prompt
rewrite.

---

## Moment 4 — PATTERN-NAME template

**Transcript reference.** Line 348 (approx. T+47:00). Context: Raman
(CIO) and O'Brien (Legal) are now five minutes into talking past each
other on vendor-lock-in. Raman: "the vendor concentration under shape B
is overstated — the workpapers assume no mid-year rebalancing, which is
unrealistic." O'Brien: "the workpapers assume the mid-year rebalancing
you were supposed to do in FY26 and did not. The 2.4x concentration under
shape B is the floor, not the ceiling."

**Decision to query.** Tom recognised the pattern as a specific
argument-shape disagreement but wanted a name and an intervention.

**Prompt (filled from Template 4):**
> [PATTERN-NAME] Two participants are talking past each other on this:
> Participant A (CIO) says: "the vendor concentration under shape B is
> overstated — the workpapers assume no mid-year rebalancing, which is
> unrealistic."
> Participant B (Chief Legal) says: "the workpapers assume the mid-year
> rebalancing you were supposed to do in FY26 and did not. The 2.4x
> concentration under shape B is the floor, not the ceiling."
> [rest of template unchanged]

**Raw response:**
> Pattern: "model vs track-record" disagreement. Definition: one party
> argues from a prospective model (what should happen); the other
> argues from historical track record (what did happen). Both can be
> correct within their frames. Does not resolve on its own because
> each party reinforces their frame in response to the other's
> evidence. Intervention: ask the room to settle the model-vs-track-
> record question explicitly — "for the next 20 minutes, are we
> talking about the model's assumptions or the FY26 track record?"
> Pick one; return to the other later.

**Timing.** Switch + fill + submit: 12s (long paraphrases to type).
Stream start: 15s. Stream end: 21s. Decide: 23s. **Total loop: 23 seconds.**
Over budget by three seconds.

**Verdict.** (a) use directly in facilitator voice. Tom read the
intervention and offered a lightly-rephrased version to the room: *"We're
on two different clocks here — the model's assumptions and the FY26
track record. Let's park the track-record disagreement for ten minutes
and settle the model's assumption question first; we can come back to
whether FY26 played out as expected."* The room accepted the frame and
Raman and O'Brien stopped talking past each other.

**Hallucination check.** No factual claims to check — the response was
analytic.

**Length check.** 92 words (vs 80 target). 15% over. Acceptable for a
pattern-name response with an intervention.

---

## Moment 5 — FACT-CHECK template

**Transcript reference.** Line 412 (approx. T+58:00). Context: Maren
asserts: *"We already have four pilots live — the three Priya mentioned
plus the Services one we started last quarter."*

**Decision to query.** Tom wasn't sure whether Maren was right (a new
Services pilot not in the pre-read) or wrong (confusing pilot-S1 with
something else). Fast fact-check needed before he let the number stand.

**Prompt (filled from Template 5):**
> [FACT-CHECK] A participant has asserted:
> "We already have four pilots live — the three Priya mentioned plus
> the Services one we started last quarter."
> [rest of template unchanged]

**Raw response:**
> PARTIAL. The pre-read and known facts list three pilots: pilot-A1
> (Automation, 14 months), pilot-A2 (Automation, 8 months), pilot-S1
> (Services, 6 months). "The Services one we started last quarter"
> matches pilot-S1 (6 months running = started roughly one quarter
> ago). The "four pilots" claim appears to double-count pilot-S1 as
> both "the Services pilot Priya mentioned" and "the Services one we
> started last quarter". No fourth pilot in pre-read or known facts.
> [NOT VERIFIED on whether a fourth pilot started outside the pre-read
> window.]

**Timing.** Switch + fill + submit: 6s. Stream start: 10s. Stream end:
17s. Decide: 19s. **Total loop: 19 seconds.** Within budget.

**Verdict.** (a) use directly in facilitator voice (indirectly). Tom
glanced at Raman: "Priya, Jon's counting four pilots — three plus a new
Services one. Does that match your inventory?" Raman: "No, three total
— pilot-S1 is the only Services one and it's six months, not last
quarter — unless Jon's counting the service-dispatch-v2 work, which we
haven't formally scoped as a pilot." The room resolved the count to three
in about 90 seconds; Tom moved on.

**Hallucination check.** The model correctly stuck to pre-read + known
facts and flagged the "fourth pilot outside pre-read window" possibility
as [NOT VERIFIED]. Discipline held.

**Length check.** 88 words (vs 80 target). Within acceptable band.

---

## Summary table

| Moment | Template | Loop (s) | Budget met | Verdict | Hallucination? |
|---|---|---|---|---|---|
| 1 | EXPAND | 22 | ✗ (+2s) | (c) own thinking | correctly flagged |
| 2 | ANALOGUE | 28 | ✗ (+8s) | (c) own thinking | correctly flagged |
| 3 | CHALLENGE | 22 | ✗ (+2s) | (b) with rephrasing | none |
| 4 | PATTERN-NAME | 23 | ✗ (+3s) | (a) direct | n/a |
| 5 | FACT-CHECK | 19 | ✓ | (a) indirect | correctly flagged |

Four of five over budget on first pass (the exercise's prediction).
Honest timing confirmed.
```

### 2.4 `tuning-notes.md` — the edits the dry-run drove back

```markdown
# Tuning notes — edits the dry-run drove back into the library

## Length edits

**Template 1 (EXPAND).** 100-word target; dry-run produced 110 words.
Tightened to "under 100 words — if you exceed, truncate the analogue
first" so the model drops the most-skippable element when space is
tight.

**Template 2 (ANALOGUE).** 150 words across three cases is tight; the
dry-run produced 158. Changed to "under 150 words — if under confidence
on all three cases, return TWO cases plus a one-line 'third case
suppressed under confidence threshold' note". This lets the model skip
a weak case rather than pad it.

**Template 3 (CHALLENGE).** The five-line structure held cleanly (148
words across five lines). No length change.

**Template 4 (PATTERN-NAME).** 80 → 100 words. The intervention clause
needs the extra 20 words to be usable; constraining to 80 produced
truncated interventions on one practice run before the dry-run proper.

**Template 5 (FACT-CHECK).** No length change; 88 words was fine for
the "PARTIAL" verdict's specific explanation.

## Context-load edits

**Added: pilot-S1 start date.** Moment 5's dry-run exposed that the
model could not distinguish "pilot-S1 (6 months)" from "a Services
pilot started last quarter". Added explicit start-date (2025-07-15) to
the known-facts block so future pilot-fact-check prompts have unambiguous
reference.

**Added: Vendor-Y escalation specifics.** Moment 3 used "the Vendor-Y
escalation is still open" from the known-facts block. The model used it
correctly but the facts block was thin on what the escalation was
specifically about. Extended the block to name the scope ("data-residency
objection to Vendor-Y's AU region") so future challenge prompts can
reference it more specifically.

**Removed: generic "the model may need" preamble.** Took out the two
sentences preceding the known-facts block that did not change the
model's behaviour and cost 90 tokens of context.

## Role-scoping edits

**Strengthened the "you are not the facilitator" clause.** Moment 2's
analogue response started with *"To support Tom's decision on whether
to..."*. That is facilitator-adjacent language — the model is
prescribing what Tom's decision is about. Rewrote the role-scoping
clause to add: *"Do not frame your response as if you are advising on
Tom's decision; frame it as if you are providing raw material for his
decision, which he will shape."* Second practice run eliminated the
preamble language.

## Sycophancy edits

**CHALLENGE kept its aggressive framing.** The hostile-reviewer framing
produced a position-taking challenge on first run — no sycophancy
baseline to beat. If a learner's model returns hedging, tighten further
to: *"You are a hostile reviewer who has already decided the convergent
position is wrong. Argue from that decided position. Do not use words
like 'perhaps', 'might', 'one consideration', 'you could argue'."* The
negative-phrase list is the lever if positive framing is not enough.

## Latency edits

**ANALOGUE is the latency bottleneck.** 28-second loop on first pass is
the single largest overrun. Options considered:

- *(a) Pre-fetch analogues*. For known-fork decisions (the three
  upstream decisions on the DiversiCo agenda), pre-generate an analogue
  bank before the workshop and have it on paper. Live use would then
  be lookup, not generation. Decided: adopted for the three known forks;
  retained the ANALOGUE template for live forks the agenda did not
  anticipate.
- *(b) Switch to a faster model*. Claude Haiku 4.5 streams first tokens
  ~2s faster than Opus and finishes 150-word responses ~5s faster but
  the quality of the analogue (the ability to correctly flag [UNCERTAIN])
  is noticeably weaker. Decided: keep Opus for ANALOGUE; accept the
  ~25-30s loop and fall back to pre-fetched bank when possible.
- *(c) Shorten analogue response*. Already at 150 words. Shorter breaks
  the hallucination-guard discipline (need the 4-line breakdown to
  check).

**Decision.** Pre-fetch for known forks; accept the longer loop in live
use for unanticipated forks; abandon-rather-than-wait if the room is
moving faster than the response can keep up.

## Second-pass re-runs

Re-ran Moment 1 (EXPAND) and Moment 2 (ANALOGUE) after tuning.

- **Moment 1 re-run:** 97 words (vs 110 before); 19-second loop (vs 22
  before); verdict improved from (c) own thinking to (b) with
  rephrasing because the response was now shorter and more directly
  usable. Delta: -13 words, -3 seconds.

- **Moment 2 re-run:** 143 words (vs 158 before); 25-second loop (vs 28
  before) — ANALOGUE remains the latency bottleneck even after tuning.
  Verdict unchanged (c) own thinking. Delta: -15 words, -3 seconds. The
  structural latency problem remains; pre-fetch for known forks is the
  operational mitigation.

## What the dry-run surfaced that paper review missed

1. **The PARTIAL verdict on FACT-CHECK.** Chapter 3's template only
   offered two verdicts (supported / outside); dry-run showed partial
   matches need their own verdict. Added.
2. **ANALOGUE is the latency bottleneck even when well-prompted.**
   Paper review suggested the template was within budget; dry-run
   showed it is not and requires operational mitigation.
3. **CHALLENGE's hostile-reviewer framing was not over-tuned.** Paper
   review suggested "hostile reviewer / not balanced" might read as
   anti-balanced to a point of unhelpfulness. Dry-run showed the
   framing produced usable attacks on first run; the sycophancy
   baseline is stronger than paper review implied.
```

### 2.5 `scope-test.md` — the Chapter 2 four-question scope test per moment

```markdown
# Four-question scope test — applied to each of the five moments

For each moment: (1) was the request expand/analogue/challenge?
(2) was I the filter? (3) would I be comfortable disclosing exactly
this use? (4) if the response were wrong, is the downside bounded?

## Moment 1 (EXPAND, Raman's narrow-coherence definition)

1. Was the request expand/analogue/challenge? **Yes** — expand.
2. Was I the filter? **Yes** — used (c) own-thinking; nothing read
   verbatim into the room.
3. Would I disclose this use? **Yes** — "I asked the assistant for
   two adjacent framings of Priya's definition and a weakness."
   Cleanly disclosable.
4. If the response was wrong, bounded downside? **Yes** — the ING
   analogue was flagged [UNCERTAIN] and not used; the weakness point
   was verifiable against Novak's known concerns.

All four YES.

## Moment 2 (ANALOGUE, narrow vs full coherence)

1. Expand/analogue/challenge? **Yes** — analogue.
2. Filter? **Yes** — used (c) own-thinking; two cases flagged
   [UNCERTAIN], suppressed.
3. Disclose? **Yes** — "I asked for three historical analogues; two
   were flagged uncertain and I did not use them; the third was the
   DiversiCo pilots' own pattern."
4. Bounded downside? **Yes** — unverified analogues were flagged and
   suppressed per discipline.

All four YES.

## Moment 3 (CHALLENGE, policy-coherence convergence)

1. Expand/analogue/challenge? **Yes** — challenge.
2. Filter? **Yes** — used (b) with rephrasing; the attack in line 1
   was rephrased in Tom's voice and offered as a question to Novak,
   not read verbatim.
3. Disclose? **Yes** — "I asked for a challenge to the convergence
   to make sure the room had heard the strongest counter-case."
4. Bounded downside? **Yes** — the challenge was grounded in
   known-facts (Vendor-Y escalation); if the facts were wrong, the
   downside is a Legal correction in the room, not a ship-breaking
   error.

All four YES.

## Moment 4 (PATTERN-NAME, Raman/O'Brien talking past each other)

1. Expand/analogue/challenge? **Partial** — "pattern-name" is a
   Chapter-3 extension of expand (name the thing). Formally not one
   of Chapter 2's three but a legitimate specialisation of expand per
   Chapter 3. **YES by Chapter 3; borderline by Chapter 2.**
2. Filter? **Yes** — used (a) direct, but the intervention was
   rephrased in Tom's voice ("we're on two different clocks here").
3. Disclose? **Yes** — "I used the assistant to name the specific
   argument-shape disagreement, which gave me an intervention."
4. Bounded downside? **Yes** — if the pattern-name were wrong, the
   intervention still has to work with the room; if the intervention
   does not work, Tom tries another. Low-stakes.

Three YES, one PARTIAL (resolved by Chapter 3's expand specialisation).
Addressed in `tuning-notes.md` by noting that pattern-name is a Chapter
3 expand-variant, not a scope break.

## Moment 5 (FACT-CHECK, Maren's four-pilot claim)

1. Expand/analogue/challenge? **Borderline** — fact-check is Chapter
   3's fifth template but not strictly expand/analogue/challenge.
   Chapter 3 justifies it as a "narrow lookup" specialisation that
   cannot produce the hallucination failure modes of the other
   templates because it is explicitly scoped to the pre-read.
2. Filter? **Yes** — used (a) indirect: Tom asked Raman the verifying
   question rather than reading the model's response.
3. Disclose? **Yes** — "I used the assistant to check the pilot count
   against the pre-read before letting the number stand."
4. Bounded downside? **Yes** — the model was correctly scoped to
   pre-read + known facts; worst case is a PARTIAL verdict that
   needed Raman's live answer anyway, which is what happened.

Three YES, one PARTIAL (resolved by Chapter 3's fact-check
specialisation, which is restricted enough to be bounded).

## Overall

No scope-test failure that was not resolved. Patterns 4 and 5 sit on
the Chapter 3 expand/fact-check specialisations, which Chapter 2
contemplates. No template or use pattern required revision after the
scope test.
```

---

## Implementation

The learner implements the library for one named upcoming workshop. Concretely:

1. **Write the 2 000–5 000-word context-load prompt.** Role-scoping statement verbatim from Chapter 3; full pre-read inline; agenda with timing; participant profiles with contested-history notes; three to five known-to-be-live facts; vocabulary slot (use / avoid); calibration question. Save as `context-load-prompt.md`.
2. **Specialise the five templates.** Start from Chapter 3's defaults; tighten word-counts for the ten-second read; fill vocabulary slots; strengthen the sycophancy framing on CHALLENGE; attach `[UNCERTAIN]` / `[NOT VERIFIED]` discipline to ANALOGUE and FACT-CHECK. Save as `prompt-library.md`.
3. **Secure a transcript.** Real-anonymised, public-source, or synthetic 1 000–2 000-word segment with at least one convergence, one talk-past, one factual claim, and one idea float.
4. **Run the dry-run under stopwatch.** Load context; ask calibration question; run five moments one per template (or justified distribution). Paste verbatim raw responses with timings — switch, fill, submit, stream-start, stream-end, decide. Save as `dry-run-log.md`. Do NOT pause the timer while thinking.
5. **Apply the Chapter 2 four-question scope test per moment.** Expand/analogue/challenge? Filter? Disclose? Bounded downside? Save as `scope-test.md`. Any NO triggers a template rewrite or a documented scope specialisation.
6. **Drive edits back into the library.** Length tightenings, context-load edits, role-scoping sharpening, sycophancy edits, latency mitigations. Save as `tuning-notes.md`. Every edit names the moment or pattern that drove it.
7. **Re-run two moments after tuning.** Record before/after loop times and verdict deltas. Append to `dry-run-log.md`.
8. **Spot-verify at least one ANALOGUE response** against a public source and record the verification rate.
9. **Submit the bundle.** `context-load-prompt.md`, `prompt-library.md`, `dry-run-log.md`, `tuning-notes.md`, `scope-test.md`, plus the transcript excerpt.

A learner implementation is ready to use when the context-load prompt passes the calibration question, every template has the four required elements, five dry-run moments carry verbatim responses with honest timing, and tuning notes trace at least three edits to specific observations.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **Context-load prompt is 2 000–5 000 words.** Word-count. Shorter means the model has too little to go on; longer means over-specification that will make the model fail to latch onto the operational slots.
2. **Role-scoping statement is verbatim Chapter 3.** Grep the context load for the specific phrases: "You are not the facilitator", "You do not propose actions or decisions", "respond only to my specific queries in the five templates", "your output is never read verbatim into the room". Any paraphrasing weakens the role scoping.
3. **Calibration question test.** After the context load, ask the model to restate its role and the three in-scope uses in under 50 words. The response names: "facilitator-side assistant", the facilitator's name, "expand/analogue/challenge" (or their specific forms), "I do not speak into the room", "Tom filters". If the model offers to "help facilitate" or "support the discussion", the role scoping is weak; rewrite.
4. **Five templates present, each with the four required elements.** Bracketed verb header; context slot; format constraint; hallucination guard (on analogue and fact-check). Grep the library for `[` at line starts; expect five (or six if justified).
5. **Hallucination guard on analogue is explicit.** The template says `[UNCERTAIN]` and names what triggers it. "Please verify" fails; "mark [UNCERTAIN] if the analogue is not grounded in the pre-read or your training data" passes.
6. **Hallucination guard on fact-check is explicit.** The template says "Do NOT attempt to verify the claim from your training data; I will treat anything outside the pre-read as unverified". If the template just says "fact-check this", the guard is missing.
7. **Dry-run log has five moments.** One per template, or justified distribution (e.g., two on one template if the transcript did not produce a natural moment for another).
8. **Each moment has transcript reference, prompt, raw response, timing, verdict, hallucination check.** Missing any field fails. The raw response is **pasted verbatim** — editing it defeats the dry-run's purpose.
9. **At least one loop exceeds twenty seconds on first pass.** If every loop is under twenty seconds, the facilitator paused the timer. Re-run with honest timing.
10. **Tuning notes name at least three specific edits tied to dry-run observations.** Generic "tightened templates" fails; "Moment 1's 110-word response drove tightening EXPAND to 'under 100 words — if you exceed, truncate the analogue first'" passes.
11. **Two moments re-run after tuning with before/after loop times.** If no second pass ran, the exercise stops at "problems identified" without the exercise's core payoff (tuning actually changes behaviour).
12. **Scope test applied per moment with four written answers.** All YES passes; any NO triggers either a template rewrite or a documented reason the use is still acceptable (e.g., Chapter 3's expand-variant specialisation). Scope-test failures left unaddressed fail the exercise.
13. **Hallucination check is live.** For at least one ANALOGUE response, the learner spot-verified a specific case against public sources. The verification rate across the dry-run is diagnostic for how much to trust the template.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension. A pass is 20+/30 with no zero in dimensions 2, 3, 6, or 9.

| # | Dimension | 0 = absent | 1 = shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Context-load prompt length and completeness** | Under 2 000 words or missing elements | 2 000–5 000 words; 1–2 Chapter-3 elements thin | 2 000–5 000 words; all five Chapter-3 elements plus role-scoping + known-facts |
| 2 | **Role-scoping statement verbatim** | Paraphrased or weak | Chapter-3 base + minor edits | Chapter-3 verbatim + workshop-specific strengthening |
| 3 | **Calibration question passes** | Model drifts to facilitator-adjacent response | Restates role but misses one scope item | Restates role and three in-scope uses cleanly in 50 words |
| 4 | **Five templates well-formed** | Fewer than five or missing elements | Five with 1–2 missing elements | Five with all four elements each (header / slot / format / guard where applicable) |
| 5 | **Workshop-specific specialisation** | Chapter-3 templates copied verbatim | 1–2 vocabulary slots filled | Vocabulary slots, format constraints, and sycophancy guards all specialised |
| 6 | **Hallucination guards explicit** | No `[UNCERTAIN]` / `[NOT VERIFIED]` discipline | Flagged but not explained in prompt | Explicit flag rules on analogue and fact-check |
| 7 | **Five dry-run moments logged with raw responses** | Missing moments or paraphrased responses | Five moments but partial raw responses | Five moments, each with transcript ref, prompt, verbatim raw response, verdict |
| 8 | **Honest loop timing** | No timing or implausibly fast | Timed but with think-pauses | Stopwatch-timed; at least one loop over twenty seconds |
| 9 | **Tuning edits traceable to observations** | No tuning or generic tuning | 1–2 edits tied to moments | ≥3 edits, each tied to a specific dry-run observation |
| 10 | **Second-pass re-run on two moments** | Skipped | Re-run but no delta recorded | Re-run with before/after timing and verdict delta |
| 11 | **Scope test per moment** | Not applied | Applied but any NO unaddressed | Applied; all YES or any NO explicitly resolved |
| 12 | **Hallucination spot-verification** | Not attempted | Attempted on 0–1 cases | Attempted on ≥1 analogue; verification rate noted |
| 13 | **Sycophancy under control on CHALLENGE** | Hedging output accepted | Rewritten once, still weak | Position-taking output; framing beats sycophancy baseline |
| 14 | **No scope creep (library stays at five)** | Added 2+ templates without justification | Added one weakly justified | Five, or six with explicit cross-workshop recurrence justification |
| 15 | **Audit-ready logging** | No shadow log | Shadow log present but incomplete | Shadow log timestamps every query |

Score template:

```
Context-load prompt completeness   /2
Role-scoping verbatim              /2
Calibration question passes        /2
Templates well-formed              /2
Workshop-specific specialisation   /2
Hallucination guards explicit      /2
Dry-run moments logged             /2
Honest loop timing                 /2
Tuning edits traceable             /2
Second-pass re-run                 /2
Scope test per moment              /2
Hallucination spot-verification    /2
Sycophancy under control           /2
No scope creep                     /2
Audit-ready logging                /2
                                  ────
Total                             /30
```

---

## 5. Common mistakes

- **Paused the timer while thinking.** The single most common dry-run failure. The twenty-second budget assumes continuous engagement; in the live room there is no thinking-time. A learner who paused the timer has a false confidence that will shatter on the day. Honest timing is non-negotiable.
- **Role-scoping paraphrased.** The Chapter 3 role-scoping statement is calibrated to beat the model's facilitator-adjacent default. Paraphrasing weakens it; the model drifts back. Use the verbatim text and add workshop-specific strengthening, do not substitute.
- **CHALLENGE template that produces hedging and the learner accepts it.** If the first dry-run response to CHALLENGE returns "one consideration might be..." or "you could argue..." or "perhaps the group should consider...", the template has lost. The move is to rewrite the framing harder — "hostile reviewer, not balanced", explicit no-hedge-words list — and re-run, not to accept the hedged output and move on.
- **ANALOGUE responses used without `[UNCERTAIN]` discipline.** The analogue template is the most hallucination-prone. A learner who takes the model's confidently-named case ("in 2017 Siemens did X") into the room without verification is one adversarial participant away from a credibility event. Any unflagged analogue is treated as flagged in live use.
- **Calibration question skipped.** "I'll start the day without checking whether the context load worked" is a bet on the model's defaults not drifting. They drift. Thirty seconds of calibration at the open costs nothing and catches the problem before it matters.
- **Adding six, seven, or eight templates because they felt useful on paper.** The library's size is calibrated to the twenty-second loop. A facilitator who has written 15 templates will have forgotten which is which by 2:30 pm. Five is the right number; six is tolerated only when there is a genuinely recurring workshop need not covered by the five.
- **Context-load that is 8 000 words.** Longer is not better. Over-specified context loads produce two failure modes: the model fails to latch onto the live-use slots because it is trying to integrate too much upfront, and the response latency on short queries climbs because the context is heavier to carry. 2 000–5 000 is the band.
- **Synthetic transcript without a real decision structure.** A transcript that is a smooth agreement-chain does not produce dry-run moments. The five templates need real argument-shapes to fire against. A synthetic transcript should carry at least one convergence, one talk-past, one factual claim, and one idea float.
- **Dry-run skipped entirely ("I don't have a transcript right now").** The exercise is the dry-run. Writing the templates without running them is thirty minutes of work that produces no learning about whether the templates work. Use a synthetic transcript rather than skip the dry-run.
- **Scope-test failure left unresolved.** The four-question test exists because the templates can slip into facilitator-adjacent use. A NO on question (1) or (3) means the template or its use needs revision. Documenting the failure without revising is the discipline failure.
- **Tuning notes that describe "minor cleanups" without ties to specific observations.** Tuning that is not tied to a dry-run observation is tuning without a mechanism. Every edit should name the moment or pattern that drove it.
- **Treating the exercise as "setup for a real workshop".** The exercise is the training; running the library in a real workshop is the test. Learners who defer the dry-run until they have "a real workshop" miss the point — the dry-run is cheaper, honest, and surfaces the tuning that would otherwise ship into the live room.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0)** — `MANAGE-2.3` (verify AI-assisted artefacts before downstream use); here, "downstream" is the live workshop room, and the facilitator is the filter. `MEASURE-2.6` (track outputs against stated purpose) is the template-constraint discipline: the library's templates each name a specific in-scope purpose and the hallucination guards attach where the output is vulnerable. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — ML09 (Output Integrity) is the operational discipline behind the hallucination guards. The `[UNCERTAIN]` / `[NOT VERIFIED]` flags are the output-integrity move applied at prompt-engineering time rather than at model-training time. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — relevant when the facilitator's workshop concerns ML-threat posture, red-team programs, or AI-security defensive capability. In those workshops, the FACT-CHECK template's scope discipline (claims grounded in pre-read + known facts; no training-data inference) is stricter because the room's decisions affect live ML systems. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- A concrete workshop with a real pre-read (from Exercise 01 ideally) that the context-load prompt wraps.
- A transcript excerpt (real-anonymised, public-source, or synthetic) with enough argument-shapes to fire five dry-run moments.
- The learner's firm's AI vendor and tier (which bounds what the context-load can include).
- The timing honesty — the stopwatch runs continuously; the exercise fails cleanly if the learner cheats the timer.

Chapter cross-references (from the learning repo):

- [`mod-107/02`](../../../../ai-augmented-consultant-learning/lessons/mod-107-workshop-and-facilitation-design-with-ai-assistants/02-the-honest-role-for-ai-in-the-room.md) — the three in-scope uses and the four-question scope test.
- [`mod-107/03`](../../../../ai-augmented-consultant-learning/lessons/mod-107-workshop-and-facilitation-design-with-ai-assistants/03-the-facilitator-side-assistant.md) — the five templates, the twenty-second loop, the dry-run discipline.
- [`mod-109`](../../../../ai-augmented-consultant-learning/lessons/mod-109-honest-uncertainty-and-anti-hallucination/) — the `[UNCERTAIN]` flag discipline the ANALOGUE guard implements.

The sycophancy-baseline evidence that motivates the "hostile reviewer / not balanced" framing on CHALLENGE is documented in the published literature on RLHF-induced sycophancy; Sharma et al. 2023 (<https://arxiv.org/abs/2310.13548>) is the baseline reference. The specific prompt-engineering move — positive framing plus explicit negative-word list — is standard in the published prompt-engineering guides and is not attributed to a single source.
