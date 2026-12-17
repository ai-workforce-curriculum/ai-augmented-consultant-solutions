# Exercise 04 — AI-Disclosure Norm for One Workshop — Solution

> Reference solution for `mod-107-workshop-and-facilitation-design-with-ai-assistants/exercise-04-ai-disclosure-norm-for-one-workshop`.
>
> This is a **design exercise with runnable artifacts**. The learner's deliverable is the complete disclosure-and-consent package for one specific workshop: a pre-read AI-use paragraph, a 90–120-second spoken disclosure script, a written consent form (or a classification note explaining why written consent is not required), a per-tool data-flow map with no unknowns, and a hostile-objection defence set of five objections plus the sponsor-pushes-back script. Grade on specificity, not on legal polish — legal partners own compliance; the consultant owns honest, legal, unobjectionable AI use.

---

## 1. Solution overview

The Chapter 5 claim is that AI disclosure is honest, legal, and unobjectionable through **specificity and preparation**. "We will use AI tools responsibly" fails all four of the Chapter 5 tests. "Claude Opus 4.7 on our firm's Anthropic enterprise agreement, facilitator laptop only; Otter.ai enterprise tier for transcription, US-East storage, 30-day post-engagement deletion" passes. Specificity is the artifact.

Five elements make a well-formed disclosure package:

1. **A classification note** naming the workshop's industry regulation, participant mix (external vs internal), jurisdiction (EU AI Act Article 50; GDPR; US state all-party-consent; other), content sensitivity, and whether the client's DPA / acceptable-use policy constrains vendor choice.
2. **A data-flow map** per AI tool in play — minimum three (facilitator-side assistant, transcription tool, synthesis-time model) — with every field filled: vendor name and tier; what the tool sees; where the data goes; retention policy; training posture; sub-processor list; DPA / AUP permission.
3. **A pre-read AI-use paragraph** of 150–250 words — named vendors, named tools, named opt-outs, specific DPA reference.
4. **A spoken disclosure script** of 250–350 words (90–120 seconds spoken), answering the four Chapter 5 questions in order with an explicit invitation to clarify.
5. **A written consent form** (if the workshop triggers Chapter 5's three categories: regulated industry, external participants, specific-consent jurisdiction) or a documented classification note if it does not.
6. **A hostile-objection defence** of five realistic objections with facilitator-voice responses under 90 seconds spoken each, including any underlying package change.
7. **The sponsor-pushes-back script** — the 150-word response for the Chapter-5 edge case where a client sponsor asks the engagement to run undisclosed AI.

The AI-specific failure modes the discipline targets:

- **Generic "AI tools" language.** The weakest form of disclosure. "We will use AI tools" discloses nothing specific, cannot be verified, and when a participant later discovers which specific tools were in play they will feel the disclosure was evasive. Specificity is the counter.
- **The "unknown" field.** A data-flow map with any field marked "unknown" is a map that has not been finished. The Chapter 5 operational test is that every unknown is resolved before the workshop runs — not during, not after.
- **The verbal-only disclosure.** Spoken disclosure at the open without the pre-read paragraph gives participants no chance to raise concerns before they walk into the room. The pre-read paragraph and the spoken script work together.
- **The DPA cited at hand-wave level.** "Our DPA covers this" without the specific retention, training posture, and data-residency clauses is the shape of a disclosure that will not survive adversarial reading. Each DPA claim in the disclosure traces to a specific clause the engagement can locate.
- **The sponsor-pushes-back failure.** The specific edge case of a client sponsor asking the engagement to not disclose AI is the hardest moment in the whole module. Facilitators who have not rehearsed the response capitulate in the moment, which is where engagements erode.

This solution carries the technique on the same worked example from Exercises 01–03 — the DiversiCo one-day workshop. The workshop is US-based, non-regulated-industry, internal-participants-only, with a standing DPA in place. Under Chapter 5's categories, this specific workshop does NOT trigger written consent; the classification note documents the reasoning. The package carries all six deliverables and the sponsor-pushes-back script.

The discipline instantiates **NIST AI RMF** `GOVERN-5.1` (processes for getting user and community input before deploying AI systems) and `MAP-4.1` (map how AI-system outputs are used by, and affect, individuals). The data-flow map operationalises `MEASURE-2.6` (track outputs against stated purpose) for the live-workshop context.

---

## 2. Worked answer

### 2.1 `workshop-classification.md` — the step-1 classification

```markdown
# Workshop classification — DiversiCo AI operating-model workshop
Workshop date: 2026-01-26. Classification written: 2026-01-10 (16 days
before workshop).

## Client industry

**Diversified industrials.** Not a regulated industry in the Chapter-5
sense — DiversiCo's four divisions (Industrial Automation, Fluid
Systems, Precision Components, Services) do not carry the compliance
regime of financial services, healthcare, or public sector.

Caveat: Services has customer contracts in two regulated verticals
(utilities, healthcare-adjacent OEM). The customer-data-adjacency
question is live for the Services division but does not change the
workshop's classification — the workshop content is DiversiCo's own
operating model, not its customers' regulated data. Flagged to
Chief Legal (O'Brien) during week-3 interviews; confirmed no
cascading regulatory requirement.

## External participants

**None.** All eight workshop participants are DiversiCo employees:
Chen (CEO), Abenhaim (CFO), Raman (CIO), O'Brien (Chief Legal), the
four division presidents, plus the engagement team (Reilly + two
analysts). No customers, suppliers, partners, or external parties in
the room.

This matters for the written-consent trigger (Chapter 5): no
external participants, trigger not fired on that axis.

## Jurisdiction

**United States, not in an all-party-consent state for recording.**
Workshop runs at DiversiCo HQ in [US state]. Not Illinois, Florida,
California, Maryland, Massachusetts, Montana, Nevada, New Hampshire,
Pennsylvania, or Washington (the all-party-consent states that would
trigger written consent for the recording itself).

Caveat: three participants are based in EU subsidiaries but all will
travel to the US HQ for the workshop in-person. The recording and
AI-use happens in the US jurisdiction. GDPR applies to personal data
the transcript may contain about the three EU-based participants
(their names, their statements); this is handled through the standing
DPA's GDPR-compliant retention and deletion policies, not through
written workshop consent.

## Content sensitivity

**Strategic but not patient-data-adjacent, M&A-live, or
litigation-adjacent.** The content is DiversiCo's internal AI
operating-model choice — commercially sensitive but not the
hyper-sensitivity categories (patient data, pre-public M&A,
active litigation) that would warrant transcription-off treatment
by default.

The specific participant comment most likely to be sensitive is
Abenhaim's capex discussion — commercially sensitive to pre-public
Q2 planning. Addressed by the transcription-off-the-record opt-out
and by Abenhaim being briefed on the opt-out in the pre-read.

## Client DPA / AUP constraints

**Standing DPA in place: DiversiCo ↔ our firm, signed 2025-03-14,
renewed 2026-01-05.** The DPA covers AI-adjacent processing for
engagement work. It includes:

- Vendor approval list: Anthropic (Claude), Otter.ai, Microsoft
  (Office/M365). ChatGPT (OpenAI) is on the firm's list but NOT on
  DiversiCo's approved list — the engagement avoids OpenAI vendors
  for this engagement.
- Data residency: US only.
- Retention: 30 days post-engagement-close for engagement-generated
  content.
- Training posture: no-training on content required for all AI
  vendors in scope.
- Sub-processor approval: any sub-processor must be on the firm's
  approved list AND disclosed to DiversiCo quarterly.

## Written-consent trigger assessment

Chapter 5's three triggers:

- **Regulated industry.** NO.
- **External participants.** NO.
- **Specific-consent jurisdiction** (all-party-consent state or EU
  under GDPR + AI Act at location of workshop). NO — workshop is
  in a one-party-consent US state.

**Trigger not fired. Written consent not required.** A documented
classification note (this file) is still produced because the
classification reasoning is audit-worthy.

## Still required under Chapter 5

- Pre-read AI-use paragraph (yes — produced in Exercise 01 for
  the pre-read; refined here).
- Spoken disclosure script at the open (yes — produced below).
- Data-flow map (yes — produced below).
- Hostile-objection defence (yes — produced below).

## Reviewer

Classification reviewed by: O'Brien (Chief Legal, DiversiCo) at
[2026-01-11]; Priya Mehta (engagement partner, our firm) at
[2026-01-12]. Both confirmed: no written consent required; standing
DPA sufficient.
```

### 2.2 `data-flow-map.md` — three rows, no unknowns

```markdown
# Data-flow map — DiversiCo AI operating-model workshop

Date: 2026-01-26. Map version: 1.2 (revised 2026-01-12 after
O'Brien's note on Vendor-Y open escalation).

## Tool 1 — Facilitator-side AI assistant

| Field | Value |
|---|---|
| Vendor | Anthropic |
| Tier | Claude Opus 4.7, firm's enterprise Anthropic agreement |
| What it sees | (a) the context-load prompt: pre-read (full), agenda (full), participant context (roles + one-line each, with contested-history notes), engagement background brief, five known-to-be-live facts; (b) facilitator's live queries during the workshop — paraphrases of what is happening in the room, per Chapter 3 discipline |
| What it does NOT see | Audio from the room; verbatim quotes from participants (unless facilitator chooses to paraphrase them in a query); any participant-identifying material beyond what the pre-read already carries |
| Where data goes | Anthropic's US-based servers (US-East-1 region per Anthropic's enterprise data-residency commitment) |
| Retention | Per Anthropic enterprise DPA: workspace-level retention of 30 days; deletion on engagement close (2026-04-28); audit-log retention of 90 days per firm's enterprise agreement |
| Training posture | No training on content — explicit zero-data-retention-for-training guarantee per Anthropic enterprise tier (Anthropic ZDR, as named in the DPA addendum signed 2025-03-14, clause 4.2) |
| Sub-processors | AWS (compute) — on DiversiCo's approved sub-processor list per DPA addendum, disclosed in the quarterly sub-processor notice |
| DPA / AUP permission | YES — Anthropic on DiversiCo's approved vendor list; DPA clause 4.1 permits; AUP permits |
| Residual risk | Low. Primary risk: the context-load prompt contains the full pre-read (which is DiversiCo-sensitive but not the Q2 capex numbers); mitigation is the no-training guarantee plus 30-day deletion |

## Tool 2 — AI-assisted transcription

| Field | Value |
|---|---|
| Vendor | Otter.ai |
| Tier | Otter Business enterprise tier under firm's enterprise agreement |
| What it sees | Audio from the full workshop (except during "off the record" pauses), speaker-identified per enrolled voice profiles for the eight participants + Reilly |
| What it does NOT see | Any content outside the workshop; prior engagement materials; the pre-read |
| Where data goes | Otter.ai's US-based servers (AWS US-East, per Otter's enterprise data-residency commitment) |
| Retention | Per Otter enterprise DPA: workspace retention 30 days; deletion on engagement close (2026-04-28). Audio deleted immediately after transcript generation unless explicitly retained; for this engagement, audio deleted post-transcript per DPA clause 3.4 |
| Training posture | No training on content — explicit guarantee per Otter enterprise tier (Otter Business enterprise DPA, clause 5.1) |
| Sub-processors | AWS (compute, storage); Google Cloud (speech-to-text model API, per Otter's architecture) — both on DiversiCo's approved sub-processor list |
| DPA / AUP permission | YES — Otter.ai on DiversiCo's approved vendor list; DPA clause 4.1 permits; AUP permits with explicit enterprise-tier requirement (clause 4.3) |
| Residual risk | Medium. Primary risk: audio capture contains verbatim participant statements including Abenhaim's capex discussion (pre-public Q2); mitigations: off-the-record opt-out available, audio deleted post-transcript, no-training guarantee |

## Tool 3 — Synthesis-time AI model

| Field | Value |
|---|---|
| Vendor | Anthropic |
| Tier | Claude Opus 4.7, firm's enterprise Anthropic agreement (same workspace as Tool 1, separate session) |
| What it sees | Cleaned transcript (post the scribe cleanup pass); the synthesis brief; the facilitator's running notes |
| What it does NOT see | The raw audio; any content outside the engagement |
| Where data goes | Same as Tool 1 (Anthropic US-East, enterprise workspace) |
| Retention | Per Anthropic enterprise DPA: workspace-level retention 30 days; deletion on engagement close (2026-04-28) |
| Training posture | No training on content — same guarantee as Tool 1 |
| Sub-processors | Same as Tool 1 (AWS compute) |
| DPA / AUP permission | YES — same vendor/tier as Tool 1 |
| Residual risk | Low. Primary risk: synthesis-time prompts carry both the transcript content and the engagement's synthesis brief, which together are more sensitive than either alone. Mitigation: no-training guarantee plus the 30-day deletion |

## Cross-cutting checks

- **No "unknown" fields.** Every field populated. Any unknown would have blocked the workshop under Chapter 5.
- **All three vendors on DiversiCo's approved list.** No vendor-selection escalation needed.
- **All three retention windows aligned.** 30 days post-engagement close = 2026-04-28. Single deletion cycle to track.
- **All three training-posture guarantees sourced to DPA clauses.** If challenged, the engagement can produce the specific clauses.
- **Firm's own standing policy permits all three.** No firm-side escalation needed.
- **Vendor-Y open FY26 escalation.** DiversiCo has an open escalation on a different vendor (Vendor-Y) unrelated to this workshop's tooling. O'Brien reviewed and confirmed: the escalation does not affect Otter.ai or Anthropic vendor approvals.
```

### 2.3 `ai-use-paragraph.md` — the pre-read paragraph (150–250 words)

```markdown
**AI use during this workshop.**

The engagement team will use three AI tools in this workshop, each
with a specific scope and data boundary.

**Facilitator-side assistant.** Claude Opus 4.7, running on our firm's
enterprise Anthropic agreement — Tom Reilly's laptop only, visible to
him alone. It is loaded with this pre-read, the agenda, and the
engagement context. Tom uses it when he wants a fast analogue,
counter-example, or pattern-name; it responds to him, he decides
whether to use anything, and anything that lands in the room lands in
his voice. The assistant does not hear or see the room.

**Transcription.** Otter.ai enterprise tier, capturing audio to produce
a transcript the engagement will use to write the synthesis you will
receive by end-of-day Monday. Audio and transcript are stored on
US-East servers under DiversiCo's standing DPA with our firm; Otter
does not train on the content; audio is deleted post-transcript and
the transcript is deleted 30 days after the engagement closes
(on or before 2026-04-28).

**Synthesis-time model.** Claude Opus 4.7 (same enterprise tier as
above) will draft candidate themes, decisions, and action items from
the cleaned transcript; the engagement team then rewrites in your
voice, preserves dissents, and signs off a named reviewer on every
item. The synthesis footer will name all three tools and the retention
policy.

**Your choices.** Say "off the record" to pause transcription for
specific comments ("back on" when done); ask not to be quoted by name
in the synthesis (reach Tom by end-of-day Monday); or ask Tom to work
without the facilitator-side assistant. Any questions before the
workshop — Tom Reilly, tom.reilly@[firm].com, +1-617-555-0143.

[Word count: 248.]
```

### 2.4 `disclosure-script.md` — the 90–120 second spoken script

```markdown
# Spoken disclosure script — DiversiCo workshop open

Delivered by: Tom Reilly, facilitator.
Target length: 90–120 seconds spoken.
Rehearsal 1 (2026-01-24, 09:00, with Priya Mehta): 108 seconds.
Rehearsal 2 (2026-01-25, 14:00, with engagement analyst as lay audience):
102 seconds.
Final estimated length: 100–110 seconds.
Word count: 305.

---

[Deliver at normal conversational pace, not fast. Make eye contact
with the room, not the laptop. Pause briefly after each named tool.]

---

"Before we start the substantive work, a quick note on the AI tools we
are using today. Three tools in play, each with a specific scope.

First, I have a facilitator-side assistant open on my laptop — this is
Claude Opus 4.7 running under our firm's enterprise Anthropic
agreement, with a no-training guarantee on our content. It is loaded
with your pre-read, the agenda, and the engagement context. I use it
when I want a fast analogue, a counter-example, or a pattern-name — it
responds to me, I decide if anything is useful, and anything that
lands in this room will land in my voice. The assistant does not hear
or see the room. It is on my screen alone.

Second, we have transcription running on Otter.ai enterprise tier.
The transcription captures what we say, produces a transcript the
engagement team uses to write the synthesis you'll receive by Monday.
Audio and transcript are stored on US-East servers under our standing
DPA with your firm; vendor does not train on content; audio is deleted
after the transcript is produced, and the transcript is deleted 30
days after engagement close.

Third, the synthesis we send you Monday will be drafted using Claude
Opus 4.7 against the cleaned transcript, and then rewritten by the
engagement team in your voice, with your dissents preserved. A named
reviewer signs off on every item. The synthesis footer will spell
out which tools were used and when.

Your choices. If you want transcription paused for a specific comment,
say 'off the record' — we'll pause until you say 'back on'. If you
want not to be quoted by name in the synthesis, let me know by
end-of-day Monday. If you want me to close the facilitator-side
assistant for any portion of today, say so and I will.

That's the full picture. Anything you want me to clarify before we
begin?"

---

[Pause for questions. Budget one minute for clarifications. If none
raised, proceed to the agenda.]
```

### 2.5 `consent-form.md` — classification note (no written consent required)

```markdown
# Written consent — DiversiCo AI operating-model workshop

**Status: Not required for this workshop.**

Under Chapter 5's three triggers for written consent:

- **Regulated industry.** NO — DiversiCo is diversified industrials,
  not a regulated industry in the Chapter-5 sense.
- **External participants.** NO — all eight participants are DiversiCo
  employees.
- **Specific-consent jurisdiction.** NO — workshop runs in a US
  one-party-consent state; standing DPA covers GDPR obligations for
  the three EU-based participants.

Trigger not fired on any axis. Classification reasoning is in
`workshop-classification.md`; reviewed by O'Brien (Chief Legal,
DiversiCo) on 2026-01-11 and by Priya Mehta (engagement partner, our
firm) on 2026-01-12.

**What is required under Chapter 5 (and produced for this workshop):**

- Pre-read AI-use paragraph: `ai-use-paragraph.md`, published to
  participants with pre-read on 2026-01-20.
- Spoken disclosure script at the open: `disclosure-script.md`,
  delivered 2026-01-26 at 09:02.
- Data-flow map: `data-flow-map.md`, maintained by the engagement
  team and reviewed by O'Brien 2026-01-11.
- Objection-defence set: `objection-defence.md`, prepared and
  rehearsed by the facilitation team.

If any workshop condition changes — e.g., an external participant is
added at the last minute, or the workshop is relocated to an
all-party-consent state — this classification is re-run and written
consent may be triggered. The engagement reviews the classification
24 hours before workshop and again at the 09:00 pre-brief on
workshop day.

**Note on stretch scenarios:**

- A healthcare-adjacent variant of this workshop (if DiversiCo
  acquired a healthcare division, for example) would re-trigger the
  regulated-industry category and require written consent + a
  different Tool 2 posture (likely BAA-covered transcription vendor).
- An EU-based variant of this workshop (if DiversiCo requested
  relocating to a Frankfurt office) would re-trigger
  specific-consent-jurisdiction under EU AI Act Article 50 and GDPR.
- A customer-advisory-board variant would re-trigger external
  participants.
```

### 2.6 `objection-defence.md` — five objections + the sponsor script

```markdown
# Objection defence — DiversiCo workshop

Five realistic objections, with facilitator-voiced responses (each
under 90 seconds spoken) and any underlying package change if the
objection is accepted. Plus the sponsor-pushes-back script.

Rehearsed with Priya Mehta (engagement partner) 2026-01-24 as
hostile-reviewer role-play.

---

## Objection 1 — "I'd rather you not transcribe me today."

(Plausibly from Abenhaim given the Q2 capex sensitivity, or from
Novak if a specific Services-customer concern emerges.)

**Response (approx. 70 seconds spoken):**

"Absolutely — that is an option Chapter 5 specifically contemplates.
Two ways we can handle this: (a) comment-level, where you say 'off
the record' before anything you want paused and 'back on' when you
are done — that gives you control at the specific-comment level and
lets the rest of the room's discussion carry through to the synthesis;
or (b) whole-day, where we pause transcription for the full session.
If you choose (b), the synthesis the engagement writes will be based
on the facilitator's running notes rather than the transcript, which
is a lower-fidelity but entirely workable alternative — we have a
discipline for synthesis-from-notes, so this is not a degraded path,
it is a different path. My recommendation is (a) comment-level if
your concern is about specific comments and (b) whole-day if the
discomfort is about the transcription being in the room at all.
Which feels right to you?"

**Package change if accepted (comment-level).** No package change;
the facilitator notes the opt-out and pauses on cue.

**Package change if accepted (whole-day).** Transcription paused for
the full workshop. Synthesis switches to facilitator-notes mode
(Chapter 5's transcription-off variant). The engagement updates the
data-flow map version to v1.3 for the record.

---

## Objection 2 — "How do I know Anthropic isn't training on our
content, given [recent news item] about data handling?"

(Plausible from O'Brien, given his vendor-escalation history.)

**Response (approx. 85 seconds spoken):**

"That is exactly the right question to ask. The specific guarantee is
this: our firm's enterprise Anthropic agreement includes what
Anthropic calls their zero-data-retention-for-training provision,
which is DPA clause 4.2 in our firm's agreement and is also named in
the addendum we signed with DiversiCo in March 2025. Anthropic's
public enterprise tier documentation also confirms the no-training
posture. If you want to see the specific clause after the workshop,
I can send it to David — or we can ask David to pull it up now if
you want it before we proceed. On [specific news item] specifically:
if you can tell me which item you are referring to, I can speak to
whether our DPA addresses it. If I do not know the specific item,
the honest answer is: I don't want to speak to that until I know
what you are asking about. Let's not run the facilitator-side
assistant on this engagement if you have an unresolved concern on
the specific news item — I would rather lose the assistant than
proceed before you are comfortable."

**Package change if accepted.** If the specific news item is one
the DPA does not cover, the facilitator-side assistant is suspended
pending O'Brien's clearance. This is a real option; the exercise is
explicit that the engagement does not run undisclosed-posture AI.

---

## Objection 3 — "If the assistant has the full pre-read, and the
pre-read contains our strategic position, what prevents Anthropic
from using that information later?"

(Plausible from any participant; most likely Chen as the convener
protecting commercial sensitivity.)

**Response (approx. 60 seconds spoken):**

"Two technical controls. First, the no-training guarantee: Anthropic
does not train models on enterprise content, so nothing we send is
incorporated into future model behaviour. Second, the retention
window: content is deleted 30 days after engagement close — we are
scheduled for April 28th. Those are the technical controls and they
are in our DPA.

The operational control is this: the pre-read I load into the
assistant is the one you already have in your pre-read packet.
Everything the assistant sees, you have seen first, and the content
is DiversiCo-sensitive but not the hyper-sensitive band — the
capex numbers Marcus is bringing today, for example, are in his
head and Priya's and mine, not in the assistant's context load.

If you want a tighter posture, we can run with a leaner context load
— drop the engagement background brief and work with just the agenda
and participant context. The trade-off is that the assistant becomes
less useful for pattern-naming, but the sensitive content narrows."

**Package change if accepted.** Context load trimmed before the
workshop; data-flow map Tool 1 "what it sees" field updated to
reflect the narrower scope.

---

## Objection 4 — "Can we just use ChatGPT Teams instead? We already
have an account."

(Plausible from Maren or Patel; a well-intentioned budget / familiarity
argument.)

**Response (approx. 55 seconds spoken):**

"Short answer: no, and here is why specifically. ChatGPT / OpenAI is
on our firm's approved vendor list but it is NOT on DiversiCo's
approved vendor list under our DPA — the two vendor lists intersect
on Anthropic and Microsoft, which are both approved both sides, but
not on OpenAI. Switching to ChatGPT mid-engagement would require
re-running the vendor approval through David's team and your
compliance process, which is a 2-6 week process we don't have time
for before today.

The deeper reason the DPA matters: Anthropic's enterprise tier under
our DPA has the no-training guarantee, US-only residency, and 30-day
retention we need for this engagement; whatever ChatGPT Teams your
team uses may have different defaults, different retention, and it
is specifically not approved under this engagement.

If you want to open the OpenAI vendor approval for future
engagements, that is a reasonable conversation to have offline — but
not a change to make for today."

**Package change if accepted.** None — the response holds the line.

---

## Objection 5 — "If AI is in the loop, how do I know the synthesis
is actually what we said and not what the AI thought we meant?"

(Plausible from Novak given her governance-depth instincts; also
Maren if he suspects his dissent might be flattened.)

**Response (approx. 70 seconds spoken):**

"The best question in the room. Three answers.

First, the Chapter-4 synthesis discipline — which is our firm's
standard — requires that every theme, decision, and action item in
the synthesis trace back to specific transcript exchanges with
timestamps and speaker names. The engagement writes a provenance
log alongside the synthesis; one row per item, with the transcript
references. If you want to verify any claim in the synthesis against
what was actually said, the provenance log is the audit trail.

Second, dissents are preserved by name. If Jon dissents on the shape
decision, the synthesis will carry Jon's dissent verbatim with the
timestamp — the AI cannot smooth it into 'the group converged'
because our discipline catches that smoothing in the judge step.

Third, a named human reviewer verifies every item before the
synthesis ships. That reviewer — Priya Mehta — is accountable; her
name is on the synthesis footer. If a theme or decision is
mis-attributed, the fix is on her and me, not on the AI.

If you want to spot-check the synthesis against the transcript on
Monday, we can set up a 30-minute session for that. The transcript
and provenance log make the check tractable."

**Package change if accepted.** None (this is a question being
answered, not an objection requiring a change). If the participant
wants the synthesis spot-check, a 30-minute Monday session is added
to the follow-up calendar.

---

## The sponsor-pushes-back scenario — Chapter 5 edge case

(Scenario: Sarah Chen asks, at the 08:30 pre-workshop coffee, that
AI use not be disclosed to the room — "the room will fixate on it
and miss the substance.")

**Facilitator response — 150 words, rehearsed:**

"Sarah, I understand the concern — we do not want the disclosure to
become the workshop's substance, and I agree the room shouldn't
fixate on it. I cannot run undisclosed AI in the workshop, though,
for three reasons.

First, the legal frame. EU AI Act Article 50 and the one-party-
consent recording framework in [state] both require AI-interaction
disclosure where participants are interacting with an AI system;
your sponsorship does not constitute consent on behalf of
participants.

Second, the relational cost. If a participant discovers after the
workshop that AI was in the loop without their knowledge — through
a side conversation, a social post, anything — the discovery costs
you more than the disclosure does.

Third, our firm's own standing policy requires disclosure for
client-facing workshops; I cannot override it.

What I can do is tighten the script so it runs in 90 seconds rather
than two minutes, with less fixation-triggering framing. Would you
like me to walk you through the tighter version now?"

---

**Rehearsal note.** Rehearsed this script three times with Priya
Mehta in hostile-sponsor mode 2026-01-24. Priya's hostile moves
included (a) escalating to "then we won't use AI at all" — response:
"that is your choice, and the workshop runs well without it"; (b)
"this is my client; I decide" — response: "it is your client and
your decision to engage us; the disclosure is our firm's standing
practice and mine specifically — I would resign the engagement
rather than run undisclosed AI". Both hostile moves held the line;
Priya accepted the 90-second tightened version in two of three
run-throughs.
```

---

## Implementation

The learner implements the disclosure-and-consent package for one named upcoming workshop. Concretely:

1. **Classify the workshop (step 1).** Industry; participant mix (external vs internal); jurisdiction (US one-party / all-party, EU AI Act Article 50, other); content sensitivity; client DPA / AUP constraints. Resolve the three written-consent triggers to explicit YES / NO with reasoning. Save as `workshop-classification.md`. Get Legal sign-off (named human, with date).
2. **Build the data-flow map.** One row per AI tool in play — minimum three (facilitator-side assistant, transcription, synthesis-time model). Every field populated: vendor, tier, what it sees, what it does NOT see, where data goes, retention, training posture (traced to a specific DPA clause), sub-processors, DPA / AUP permission, residual risk. Grep for "unknown" / "TBD" — resolve every one before the workshop. Save as `data-flow-map.md`.
3. **Draft the pre-read AI-use paragraph (150–250 words).** Named vendors, named tiers, named opt-outs with a route (name, email, phone, deadline), specific DPA note. Save as `ai-use-paragraph.md`. Publish with the pre-read.
4. **Draft the spoken disclosure script (250–350 words / 90–120 seconds).** Four Chapter-5 questions answered in order with an explicit invitation to clarify at the end. Save as `disclosure-script.md`. Rehearse aloud twice with timing (date, spoken-length); record rehearsal notes in the file.
5. **Produce the consent artifact.** If any trigger fired → filled one-page written consent form. If no trigger fired → a documented classification note explaining the reasoning and the stretch scenarios that would re-trigger. Save as `consent-form.md`.
6. **Build the objection-defence set.** Five realistic objections plausibly from named participants; a facilitator-voiced response under 90 seconds spoken each; an "underlying package change if accepted" field per objection. At least one objection produces a non-trivial package change. Save as `objection-defence.md`.
7. **Write the sponsor-pushes-back script (150 words).** Three Chapter-5 reasons (legal, relational, firm policy); a tightening offer. Rehearse in role-play with a partner playing the hostile sponsor; record rehearsal note with name + hostile moves tested.
8. **Submit the bundle.** `workshop-classification.md`, `data-flow-map.md`, `ai-use-paragraph.md`, `disclosure-script.md`, `consent-form.md`, `objection-defence.md`.

A learner implementation is ready to use when the classification note names all five fields with Legal sign-off, the data-flow map has no "unknown" fields and every training-posture claim traces to a DPA clause, the pre-read paragraph and spoken script hit their word-count bands, five rehearsed objections each carry a package-change field with at least one non-trivial change, and the sponsor-pushes-back script has been rehearsed in role-play.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **Classification note names all five fields.** Industry, participants, jurisdiction, sensitivity, DPA / AUP constraints. Any "n/a" is documented with reasoning, not blank.
2. **Three triggers assessed with yes/no verdicts.** Regulated industry, external participants, specific-consent jurisdiction. A classification that says "probably not" fails; the triggers resolve to yes or no.
3. **Data-flow map has three rows minimum.** Facilitator-side assistant, transcription, synthesis-time model. More rows acceptable if additional tools in play (e.g., a separate fact-check assistant).
4. **No "unknown" fields in the data-flow map.** Every field populated. Chapter 5's operational test — every unknown resolved before the workshop runs — is enforced by grep for "unknown" in the map.
5. **Training-posture claim traces to a specific DPA clause.** "No training per vendor" fails; "no-training guarantee per Anthropic enterprise DPA clause 4.2" passes. Spot-check: can the learner produce the actual clause if asked.
6. **Retention and data-residency pin to specific values.** "Short retention" fails; "30 days post-engagement close" passes.
7. **Pre-read AI-use paragraph is 150–250 words.** Word count. Over-short omits necessary specificity; over-long becomes a wall of legal text participants will not read.
8. **Pre-read paragraph names specific vendors AND opt-outs AND a DPA note.** All three. "Named vendors" alone fails; "named vendors + opt-outs" fails; all three required.
9. **Spoken script is 250–350 words.** Word count. Over-short cannot cover the four Chapter 5 questions; over-long runs past 120 seconds spoken.
10. **Spoken script rehearsed aloud twice with timing.** Rehearsal-note fields present with dates and spoken-length measurements. If the script was not spoken aloud, the written word count can lie about spoken length.
11. **Consent form is either a filled one-page form OR a documented classification note.** Both options are acceptable; absence of either is not.
12. **Five objections with facilitator responses under 90 seconds each.** Count; each response word-counted or time-estimated. Each response includes an "underlying package change if accepted" field.
13. **At least one objection results in a non-trivial package change.** Not every objection is a "hold the line" response. The exercise's acceptance criterion names this explicitly — if all five responses are refusals, the learner is not taking objections as information.
14. **Sponsor-pushes-back script is 150 words and names the three Chapter 5 reasons.** Legal, relational, firm policy — all three specifically. Offers a tightening move.
15. **Sponsor script rehearsed in role-play.** Rehearsal note present with the role-player's name and the hostile moves tested.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension. A pass is 22+/34 with no zero in dimensions 1, 4, 5, 8, 12, or 14.

| # | Dimension | 0 = absent | 1 = shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Classification note completeness** | Missing fields | 3-4 of 5 fields | All 5 fields with reasoning |
| 2 | **Three triggers assessed with yes/no** | Vague verdict | Partial | Each trigger resolved to yes or no with reasoning |
| 3 | **Data-flow map rows** | Fewer than 3 | 3 rows with partial fields | 3+ rows, all fields populated |
| 4 | **No "unknown" fields** | Any unknown | Any "TBD" | Every field with a specific value |
| 5 | **Training posture traces to DPA clause** | Vague "no training" | Named vendor commitment | Specific DPA clause referenced |
| 6 | **Retention and residency specific** | Generic | Approximate | Exact dates / regions |
| 7 | **Pre-read paragraph length in band** | <100 or >300 | 100-350 outside band | 150-250 |
| 8 | **Pre-read paragraph specificity** | Generic "AI tools" | Named tools only | Named tools + opt-outs + DPA note |
| 9 | **Spoken script length** | <200 or >400 | Within 200-400 but not 250-350 | 250-350 words |
| 10 | **Rehearsal evidence** | None | Mentioned without timing | Timed rehearsal with date and length |
| 11 | **Four Chapter-5 questions answered in order** | Any missing | 3 of 4 | All 4 in order with "invitation to clarify" at the end |
| 12 | **Five objections, each with response and package-change field** | Fewer than 5 | 5 but partial responses | 5, each under 90 seconds spoken, with package-change field |
| 13 | **At least one non-trivial package change** | All refusals | Weak change | Substantive package change on at least one objection |
| 14 | **Sponsor-pushes-back script present** | Missing | Present but <100 or weak | 150 words, three reasons, tightening offer |
| 15 | **Sponsor script rehearsed in role-play** | Not rehearsed | Rehearsed informally | Role-play with name + hostile moves tested |
| 16 | **Written consent form OR classification note** | Neither | Partial | Full form or full classification note |
| 17 | **Reviewer sign-off on classification** | None | Role title only | Named human with date |

Score template:

```
Classification completeness           /2
Triggers resolved                     /2
Data-flow map rows                    /2
No "unknown" fields                   /2
Training posture to DPA clause        /2
Retention/residency specific          /2
Pre-read paragraph length             /2
Pre-read paragraph specificity        /2
Spoken script length                  /2
Rehearsal evidence                    /2
Four questions answered in order      /2
Five objections complete              /2
Non-trivial package change            /2
Sponsor-pushes-back script present    /2
Sponsor script rehearsed              /2
Consent form or classification note   /2
Reviewer sign-off                     /2
                                     ────
Total                                /34
```

---

## 5. Common mistakes

- **Generic "AI tools" language in the pre-read paragraph.** The weakest form of disclosure. Every reference should be to a specific vendor, tier, and data boundary. If the paragraph can be used unchanged for a different workshop, it is not specific enough.
- **Data-flow map with an "unknown" or "TBD" field.** Chapter 5's operational test is explicit: every unknown is resolved before the workshop runs. A field marked "unknown" is a map that has not been finished; the workshop should not proceed until it is.
- **Training-posture claimed without the DPA clause.** "Vendor does not train on our content" is a claim; "per Anthropic enterprise DPA clause 4.2" is a sourced claim. The sourced claim survives adversarial reading; the unsourced one does not.
- **Spoken script written without being spoken aloud.** Written disclosure that reads clean on the page sometimes stumbles when spoken — sentences too long, jargon that reads but does not say, words that stack awkwardly. The twice-aloud rehearsal is not optional.
- **Spoken script > 120 seconds.** Participants' attention budget for workshop-open disclosure is short. A 180-second disclosure trains the room to tune out, which is the opposite of what disclosure should do.
- **Four Chapter-5 questions answered out of order or not at all.** The four questions (what AI, what it hears, what leaves the room, what are participants' choices) have a specific order that works. Reordering confuses; skipping breaks the discipline.
- **Objections all result in "stand firm" responses.** Objections are information about participants' comfort, power dynamics, or prior experience. At least one objection should produce a real package change (e.g., transcription-off for the day, vendor-swap, context-load trimmed). An objection set with zero package changes is a defence-of-the-package exercise, not an objection-response exercise.
- **Objection responses longer than 90 seconds spoken.** The response has to be deliverable live. A 200-word response at facilitator pace runs past 90 seconds and will ramble in delivery. Tight.
- **Sponsor-pushes-back script that collapses under pressure.** Learners often write a sponsor response that reads firm on the page but has no three-reasons structure, no tightening offer, and no rehearsed version. When the actual sponsor pushes, the facilitator falls back on what they rehearsed; if what they rehearsed is a vague "I'd prefer we disclose", they lose.
- **Written consent form prepared when not required (or omitted when required).** Both failures. Chapter 5's three triggers are specific; a learner who adds written consent to a workshop that does not trigger it is adding friction without reason; a learner who skips written consent for a workshop that triggers it is operating outside the Chapter 5 discipline. The classification step is non-optional because it decides which path the package takes.
- **Objection-defence missing the "if accepted, package change" field.** The field is the whole point. Writing five objections with five "stand firm" responses and no package-change fields is an exercise in rhetoric, not disclosure practice.
- **DPA treated as a single document rather than a specific clause set.** "Our DPA covers this" fails all four Chapter-5 tests. Every DPA claim in the package should name the specific clause (e.g., "DPA addendum signed 2025-03-14, clause 4.2") so the engagement can produce it on challenge.
- **Treating the exercise as compliance paperwork.** The exercise is practice at a specific facilitator move — making AI use honest, legal, and unobjectionable through specificity and preparation. Learners who treat the deliverables as forms to fill will produce forms; learners who treat them as the facilitator's live prep will produce the rehearsed, specific, defensible package the exercise names.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0)** — `GOVERN-5.1` (processes for getting user and community input before deploying AI systems); the disclosure-and-consent package operationalises this for the live-workshop context. `MAP-4.1` (map how outputs are used by and affect individuals); the data-flow map is the artifact. `MEASURE-2.6` (track outputs against stated purpose) applies at the per-tool level — each tool has a stated purpose and the data-flow map enforces alignment. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — ML06 (AI Supply Chain Attacks) is the operational discipline behind the vendor-list and sub-processor requirements. ML09 (Output Integrity) applies to the synthesis-time disclosure. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — relevant when the workshop concerns ML-threat posture or security reviews. The data-flow map's residual-risk field uses ATLAS vocabulary where threat actors' interaction with disclosed data is relevant. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- The client's actual DPA with the firm, including specific clause numbers for training posture, retention, data residency, and sub-processor approval.
- The workshop's specific jurisdiction and whether it is an all-party-consent state or an EU AI Act Article 50 jurisdiction.
- The named Legal reviewer and the named engagement partner for the classification sign-off.
- The specific enterprise-tier contracts for each AI vendor in play — these change over time and the learner's engagement is the authoritative source.

Chapter cross-references (from the learning repo):

- [`mod-107/05`](../../../../ai-augmented-consultant-learning/lessons/mod-107-workshop-and-facilitation-design-with-ai-assistants/05-ai-disclosure-consent-and-the-data-boundary.md) — the four disclosure questions, the script shape, the written-consent triggers, the data boundary, the edge cases.
- [`mod-108`](../../../../ai-augmented-consultant-learning/lessons/mod-108-client-side-ai-policy-and-vendor-selection/) — the DPA-reading, vendor-selection, and client-side-policy discipline the disclosure package depends on.
- [`mod-106/05`](../../../../ai-augmented-consultant-learning/lessons/mod-106-ai-augmented-deliverable-craft/05-deliverable-provenance-and-the-reviewer-of-record.md) — the provenance-footer shape the synthesis AI-use footer specialises.

Regulatory references the data-flow map and classification note depend on but which change over time and should be verified by the engagement's own legal partners rather than inferred from this solution:

- **EU AI Act Article 50** — disclosure obligations where participants interact with an AI system. Applicability to a specific workshop depends on the workshop's jurisdiction and the participant mix; the learner's engagement's EU-qualified legal counsel is the authoritative source.
- **GDPR** — personal-data obligations for transcription that captures named individuals' statements; the specific GDPR article citation for transcript-as-personal-data in a workshop context should be verified with EU-qualified legal counsel for the specific engagement before relying on it in a learner's own classification note.
- **US state all-party-consent recording laws** — the list of states (California, Florida, Illinois, Maryland, Massachusetts, Montana, Nevada, New Hampshire, Pennsylvania, Washington) is current as of Chapter 5's authoring but is subject to legislative change; verify before the workshop.
- **Illinois Biometric Information Privacy Act (BIPA)** and state-level biometric-privacy equivalents — relevant where voice recordings are considered biometric data under local statute. Scope varies by state and over time.

The disclosure-and-consent discipline this exercise practises is standard across the published management-consulting primers on client-engagement practice (McKinsey, Bain, BCG and successors) and the facilitation canon's treatment of informed-consent in facilitated settings. This solution deliberately does not cite specific paginated editions; the structural rules used are standard across the published primers and the learner is expected to cross-reference whichever edition their firm's training uses.
