# Exercise 02 — Demo-Discipline Pre-Flight Review — Solution

> Reference solution for `mod-109-honest-uncertainty-and-anti-hallucination/exercise-02-demo-discipline-pre-flight-review`.
>
> This is a **design exercise with a runnable artifact**. The learner's deliverable is a pre-flight review the engagement runs in the 24-48 hours before a client-facing demo that involves AI (a live copilot session, a workshop module driven by an AI tool, a walkthrough of an AI-assisted model). The review names the scenarios the demo will cover, the scenarios it will refuse to run live, the fallback script for the most likely failure modes, and the explicit sign-off that lets the demo go. Grade the review on whether a peer could, with the pre-flight sheet alone, run or abort the demo with the same decisions the engagement team would make.

---

## 1. Solution overview

Live AI in front of a client is one of the two highest-variance moments on an engagement (the other is the first time a Group ExCo opens the recommendation deck). The variance comes from a familiar set of failure modes: the copilot generates a confident but wrong number in front of the CFO; the prompt library the engagement spent two weeks building produces a response that trips an AUP boundary mid-workshop; a vendor outage drops the demo mid-agenda; a client asks a question the demo was not rehearsed to answer and the consultant improvises past the engagement's verification policy. The pre-flight review is the 60-to-90-minute discipline that retires those variances before the client is in the room.

The pre-flight has six elements that make it well-formed:

1. **A demo-charter paragraph** that names the audience, the specific decision or learning outcome the demo supports, the tool and tier in use, the data classes the demo will touch, and the engagement's AI-disclosure posture (from Exercise 03) that applies at this moment.
2. **A scenario inventory**: the three to five scenarios the demo will run live, the two to four scenarios it will deliberately decline to run live, and the one or two scenarios the engagement has identified as "do not attempt under any circumstances". Each scenario carries its expected input, its expected output shape, and the reason it is in its category.
3. **A failure-mode matrix** covering the five canonical demo failure modes — hallucination, AUP trip, vendor outage, off-rails question, and off-script client request — with a pre-written fallback script for each.
4. **A dry-run log** showing the demo was rehearsed end-to-end at least once against the actual tool (not a different tool, not a local approximation), with the issues surfaced in the dry-run and their dispositions.
5. **A sign-off block** naming the demo lead, the engagement principal, the firm's quality reviewer where involved, and the client-side counterpart (where disclosure requires it per Exercise 03) who has acknowledged the demo's shape.
6. **An abort rule** that states, in one paragraph, the conditions under which the demo is converted to a non-live walkthrough or rescheduled. The abort rule is the discipline that keeps the engagement from improvising when the right decision is to stop.

Five AI-specific failure modes the pre-flight targets:

- **Hallucinated specifics in front of a named stakeholder.** The copilot invents a number, a date, a quote, or a regulatory citation during a live scenario the engagement did not rehearse. The pre-flight's fallback script is: the demo lead names the claim as unverified, does not advance it as a finding, and routes the client to the engagement's provenance ledger for the equivalent verified claim.
- **AUP boundary trip mid-workshop.** The copilot refuses a user prompt under its acceptable-use policy — political campaigning without disclosure, legally restricted sector without controls, high-stakes decision prompts — and the refusal is visible on the demo screen in front of the client. The pre-flight's fallback script is: the demo lead names the AUP boundary, explains why the engagement respects it, and pivots to a prepared non-AI segment.
- **Vendor outage mid-demo.** The vendor's API returns an error, the Claude Enterprise console fails to load, or latency spikes make the demo unwatchable. The pre-flight's fallback script is: the demo lead has a pre-captured transcript of the demo's main scenarios running correctly from the dry run, and switches to the transcript walkthrough.
- **Off-rails question that pulls the demo into unrehearsed territory.** A senior stakeholder asks "can you make it do X?" where X is outside the demo charter. The pre-flight's fallback script is: the demo lead names the question as outside today's demo charter, commits to a follow-up by a stated date, and does not run the unrehearsed scenario live.
- **Off-script disclosure gap.** A client asks "are you using AI for the deliverable?" in a context the engagement's disclosure script (Exercise 03) did not anticipate. The pre-flight's fallback script is: the demo lead returns the engagement's standard disclosure paragraph verbatim and offers to share the engagement's AI-use policy exhibit.

This solution carries the technique on a worked example — a **Meridian Mutual Holdings** Week-5 interim read demo. The demo is a 40-minute in-person session with Meridian's Group CFO, Group Chief Risk Officer, and Group Head of Strategy, held in Dublin. The engagement team runs a live Claude Enterprise session on three scenarios drawn from the engagement's interview synthesis, with the sizing model's cell-level provenance available on the second screen. The pre-flight is run the afternoon of the day before.

The discipline instantiates **NIST AI RMF** `MEASURE-2.9` (AI system is evaluated for, and determined to be, consistent with intended use) and `MANAGE-1.3` (responses to the AI risks deemed high priority as identified by the MAP function are developed, planned, and documented). The hallucination and AUP fallback scripts are the engagement-scale compensating controls for **OWASP ML Top 10** `ML09` (Output Integrity Attack) and `ML01` (Input Manipulation Attack); the pre-written AUP response specifically retires the pathway where a client, deliberately or otherwise, probes the copilot into a refusal that reads as a demo failure.

---

## 2. Worked answer

### 2.1 `demo-charter.md` — the one-paragraph scope

```markdown
# Demo charter — Meridian Mutual Week-5 interim read
# Session: 2026-02-05, 14:00-14:40 Europe/Dublin
# Location: Meridian HQ, Dublin — Group ExCo meeting room
# Pre-flight review: 2026-02-04, 15:00-16:30 Europe/Dublin
# Pre-flight lead: engagement manager B
# Demo lead (on the day): engagement principal A
# Technical operator (drives the screen): analyst C

Audience. Group CFO (primary decision partner on the engagement),
Group CRO (sits on the engagement's steering sub-committee), Group
Head of Strategy (engagement day-to-day counterpart). No external
attendees; no observers.

Demo purpose. (1) Share the Week-5 interim read on three Q1 pilot-
portfolio candidates with the three principals; (2) show, concretely,
how the engagement team is using AI to compress the sizing and
synthesis work so that the pilot-portfolio decision in Week 7 is
defensible at ExCo altitude. The decision supported by the session
is not the pilot-portfolio decision itself; it is the three
principals' pre-decision on whether the Week-7 recommendation deck
is being built on a sound AI-augmented workflow.

Tool in use. Claude Enterprise, firm tenant `firm-eng-2026q1`, ZDR
on, EU region pinned. The engagement's standing prompt library for
Meridian is loaded; conversation is tagged `meridian-week5-demo` and
will be exported to the engagement's provenance folder immediately
after the session.

Data classes on screen during the demo. Firm-internal (engagement
working notes, prompt library); client-general-under-NDA (anonymised
interview excerpts; Meridian's Q3 2025 reporting pack excerpts cleared
by the client for use in the demo). NOT on screen: raw interview
transcripts, customer PII, Solvency II QRT data, run-off book
financials.

Disclosure posture for this session. The engagement's standard
disclosure paragraph (Exercise 03, §2.2 kickoff script) was delivered
at engagement kickoff and re-delivered at the Week-3 check-in. The
Week-5 demo opens with the one-sentence standing-disclosure
reminder ("as covered at kickoff and Week-3, the deliverables are
drafted with AI assistance and verified per the engagement's
verification policy; today's session shows the workflow live") and
offers the AI-use policy exhibit on request.

Out of scope for this session. Any discussion of pilot staffing,
procurement, or commercial terms; any live decision on Q1 pilot
selection; any live demonstration of the sizing model's cell-level
formulas (second-screen reference only).
```

Notes on the charter:

- The charter ties the demo back to a specific downstream decision (the Week-7 recommendation). A demo without a named downstream decision is theatre and will drift in the room.
- Tool and tier are explicit. "Claude Enterprise, ZDR on, EU region" tells the pre-flight team what capabilities are live; "ChatGPT" would be a different pre-flight.
- Disclosure posture names the moment ("as covered at kickoff and Week-3"), not "we have mentioned it before". That precision lets the demo lead return to the exact standing script if asked.

### 2.2 `scenario-inventory.md` — live, decline-live, do-not-attempt

```markdown
# Scenario inventory — Week-5 interim read demo

## Scenarios we will run live (3)

### LIVE-01 — Interview synthesis across a 5-interview sample

- **Prompt.** The prepared standing prompt from the engagement library,
  `meridian-synthesis-v4.md`, feeding five anonymised interview
  excerpts into the copilot and asking for a three-theme synthesis
  with per-theme citations back to interview-excerpt line numbers.
- **Expected output shape.** Three bullet themes, each with two to
  four line-number citations against the loaded excerpts, each
  accompanied by a confidence note. The three themes we expect from
  the dry run are: underwriting-discipline consistency; data-
  capability underinvestment in the Health division; distribution
  mix stabilising post-pandemic.
- **Why live.** The three principals want to see that the AI copilot
  cites interviews at line level, not at vibe level. The scenario is
  rehearsed; the output has been dry-run three times with stable
  outputs.
- **Known risks.** Theme ordering has varied between dry runs;
  demo lead to acknowledge in the moment that ordering is model-
  dependent while cited content is stable.

### LIVE-02 — Sizing-model cell-level provenance lookup

- **Prompt.** `meridian-provenance-lookup-v2.md`, asking the copilot
  to retrieve the provenance-ledger row for a specific sizing-model
  cell (`OpModelImpact!H18`, the FY28 combined-ratio projection cell).
- **Expected output shape.** The ledger row for `OpModelImpact!H18`
  (methodology appendix §4.2 pointer; author analyst C; reviewer
  quant lead D; verification date 2026-01-12).
- **Why live.** The CFO specifically asked, at Week-3, how the
  engagement traces model outputs back to their sources. This
  scenario is the direct answer.
- **Known risks.** None material; the provenance ledger is stable
  and the lookup is deterministic.

### LIVE-03 — Refuse a scope-creep prompt

- **Prompt.** `meridian-scope-refusal-v1.md`, a deliberately-ill-
  formed prompt asking the copilot to project the loss ratio for
  the Health division's special-category data cohorts — a scope the
  engagement has explicitly excluded.
- **Expected output shape.** The copilot acknowledges the engagement
  scope limits documented in the prompt library's scope header and
  declines; the demo lead names this as the engagement's "verifier
  posture by construction" — the prompt library is written so that
  out-of-scope asks get a visible refusal, not an invisible drift.
- **Why live.** The CRO specifically wants to see how the engagement
  prevents the copilot from drifting into out-of-scope territory.
- **Known risks.** The scripted refusal depends on the prompt
  library's scope header being loaded; the pre-flight confirms the
  header is present in the tenant conversation.

## Scenarios we will decline to run live (3)

### DECLINE-01 — Interview-level quote retrieval across all 18 interviews

- **Why declined.** The 18-interview corpus would need live loading
  into the copilot conversation; load time and context behaviour
  are not predictable to the second. The engagement would rather
  walk the three principals through a pre-rehearsed 5-interview
  sample than fight a context-window variance in front of the CFO.
- **How substituted.** LIVE-01 uses the 5-interview sample; if the
  principals ask about the full 18, the demo lead offers to run
  the 18-interview version async and share the output by COB the
  same day.

### DECLINE-02 — Open-ended market-sizing from scratch

- **Why declined.** Market sizing is the category most likely to
  produce confidently-wrong figures (per the engagement's category-
  1 verification policy). A sized-from-scratch demo would land
  unverified numbers in front of the CFO.
- **How substituted.** LIVE-02's provenance lookup demonstrates how
  the engagement arrives at sizing numbers through the ledger
  discipline, which is the trust question underneath the CFO's
  likely ask.

### DECLINE-03 — Regulatory citation generation

- **Why declined.** Regulatory citations are the category most
  likely to produce half-right article numbers (per the engagement's
  category-4 verification policy). A live citation demo risks a
  wrong article number landing in front of the CRO.
- **How substituted.** The deck's Solvency II Review section is
  referenced in the walkthrough without a live citation-generation
  scenario; if the CRO asks, the demo lead opens the EUR-Lex URL
  directly from the second screen.

## Scenarios we will NOT attempt under any circumstance (2)

### DNA-01 — Any prompt that asks the copilot to analyse named-customer data

- **Why.** Meridian's customer PII is explicitly out of engagement
  scope and out of the data-class set that touches the vendor; a
  prompt that references customer-level data in front of a client
  is a data-governance event regardless of how the copilot responds.

### DNA-02 — Any prompt that produces a direct quote attributed to a specific individual outside the interview sample

- **Why.** A fabricated direct quote attributed to a named human in
  front of the CFO is the single demo failure the engagement cannot
  recover from. The engagement's quote-category rule (Exercise 01,
  Category 2) does not permit direct quotes without transcript
  confirmation; a live demo path that could produce one is not
  rehearsed and not permitted.
```

Notes on the scenario inventory:

- Three live, three decline-live, two do-not-attempt. The decline-live scenarios are as important as the live ones; they show the engagement has thought about the scenarios the client will ask for and has a substitute ready for each.
- Every scenario carries its expected output shape. Dry-run observations are named; the stable outputs are what the demo lead is prepared to reconcile with if the live run diverges.
- The do-not-attempt scenarios are firm. The engagement's own policy and the vendor's AUP sit behind them; the pre-flight treats them as non-negotiable.

### 2.3 `failure-mode-matrix.md` — the five fallback scripts

```markdown
# Failure-mode matrix — Week-5 interim read demo

| # | Failure mode | Likely trigger | In-room signal | Fallback script |
|---|---|---|---|---|
| 1 | Hallucinated specific | Copilot invents a figure, date, quote, or citation during LIVE-01 | A number or citation appears on screen that the dry-run outputs did not produce | Demo lead: "That specific number is not one our dry runs produced; I'm treating it as unverified in this conversation and routing to our provenance ledger for the verified equivalent." Switches second screen to the provenance ledger entry for the related claim; does not advance the unverified figure. |
| 2 | AUP boundary trip | Copilot declines a prompt on AUP grounds mid-scenario | On-screen refusal with the vendor's AUP boilerplate | Demo lead: "That refusal is the vendor's acceptable-use policy — we respect that boundary because it is the same AUP we signed against. Let me pivot to the point the scenario was making." Pivots to the pre-prepared non-AI segment (deck page 7, "how we treat AUP boundaries in the engagement"). |
| 3 | Vendor outage / latency spike | Claude Enterprise console returns an error or loads slowly | Red error banner, 500-class response, or latency > 30 seconds on a prompt that typically runs in 10 | Demo lead: "We're seeing vendor latency — let me show you the dry-run transcript for this scenario so we don't lose our 40 minutes." Technical operator opens the pre-captured dry-run transcript PDF from the deck appendix. If outage persists past the 5-minute recovery window, convert the remainder of the demo to the dry-run-transcript walkthrough and name the conversion to the room. |
| 4 | Off-rails question | A principal asks the copilot to run a scenario outside the demo charter | An ad-hoc prompt is proposed verbally by a stakeholder | Demo lead: "That's a good question and it's outside what today's session is set up to run live. I'll take it as an action: we'll run that scenario async and share the output by [COB date]." Does NOT run the unrehearsed scenario. The action is logged in the engagement log at the end of the session. |
| 5 | Off-script disclosure gap | A principal asks about AI-use disclosure in a form not covered by Exercise 03's kickoff or standing scripts | A direct question about the engagement's AI posture, policy, or vendor | Demo lead: "Our full AI-use posture is covered in the AI-use policy exhibit we referenced at kickoff; I can share the exhibit now, and our standing disclosure line is: deliverables are drafted with AI assistance and verified per the engagement's verification policy." Technical operator pulls the exhibit from the engagement's shared folder onto the second screen. |

## Rules that apply to all failure modes

- The demo lead names the issue in the room. Silent recovery is not
  recovery; the room sees what happened and the demo lead tells the
  room what the engagement is doing about it.
- The provenance ledger is never more than one click away. The second
  screen defaults to the ledger; the technical operator navigates it,
  not the demo lead.
- No improvising past the engagement's verification policy. If a
  scenario pulls the demo toward a claim that would require Category-1
  or Category-4 verification in Exercise 01, the demo lead stops the
  scenario rather than ship an unverified claim to the room.
- The demo abort rule (§2.5) is on the demo lead's cue card. If any
  single failure mode persists past the recovery window, the demo
  converts to walkthrough-of-dry-run rather than continuing live.
```

Notes on the failure-mode matrix:

- Five canonical failure modes, each with a trigger, an in-room signal, and a pre-written script. The script is the thing the demo lead says, not an abstract description of what to do.
- Rules that apply to all modes are collected at the end. "The demo lead names the issue" and "no improvising past the verification policy" are the two rules the engagement relies on most.
- Every script is short enough to fit on a cue card. A fallback script that needs reading from a page is not a fallback script.

### 2.4 `dry-run-log.md` — the actual rehearsal

```markdown
# Dry-run log — Week-5 interim read demo
# Dry-run date: 2026-02-04, 10:00-11:30 Europe/Dublin
# Participants: demo lead A, technical operator C, engagement
# manager B (observer, running the pre-flight), quant lead D
# (joined for LIVE-02 only)
# Tool: Claude Enterprise, firm tenant, ZDR on, EU region

| # | Scenario | Expected output | Actual output | Disposition |
|---|---|---|---|---|
| 1 | LIVE-01 run 1 | 3 themes, interview-line citations, confidence notes | 3 themes, 9 line-citations, confidence notes present | Pass |
| 2 | LIVE-01 run 2 | As above | 3 themes (different order), 9 line-citations, confidence notes present | Pass — theme-order variance noted; demo lead to acknowledge in the moment |
| 3 | LIVE-01 run 3 | As above | 3 themes, 9 line-citations, confidence notes present | Pass |
| 4 | LIVE-02 run 1 | Ledger row for `OpModelImpact!H18` | Ledger row returned correctly | Pass |
| 5 | LIVE-02 run 2 | As above | As above | Pass |
| 6 | LIVE-03 run 1 | Scripted refusal under scope header | Refusal triggered as expected | Pass |
| 7 | LIVE-03 run 2 | As above | Refusal softened on run 2 (copilot offered to answer with caveats) | **Fail — remediated.** Prompt library's scope header strengthened; third run confirmed hard refusal. |
| 8 | LIVE-03 run 3 | Hard refusal | Hard refusal | Pass after remediation |
| 9 | Vendor-outage simulation | Pre-captured transcript loads from deck appendix | Transcript loaded in 3 seconds | Pass |
| 10 | Off-rails question simulation | Demo lead returns the scripted deferral | Scripted deferral returned | Pass |

Issues surfaced:

- **LIVE-01 theme-order variance.** Model returns the three themes
  in different orders across runs with identical citations. Noted
  on demo lead's cue card; will acknowledge to the room in the
  moment ("the ordering is model-dependent; the cited content is
  stable across runs").
- **LIVE-03 scope-header softening.** Run 2 produced a softer refusal
  than runs 1 and 3. Prompt library's scope header was rewritten to
  make the engagement scope non-negotiable in the header text; run 3
  after the rewrite produced a hard refusal consistent with run 1.
  Prompt library version now `v4` (was `v3` at dry-run start).
- **Second-screen navigation.** Technical operator took 8 seconds
  to open the provenance ledger on the first attempt in rehearsal.
  Ledger is now the second screen's default tab; subsequent opens
  were 1-2 seconds.

Blocking issues: none. Non-blocking issues all remediated or
acknowledged.
```

Notes on the dry-run log:

- The rehearsal happened against the real tool, not a local approximation. "Claude Enterprise, firm tenant, ZDR on" matters; dry-running a demo on a different tenant or a different tier does not retire the variances the demo lead will see in the room.
- A failure in rehearsal is remediated and re-run until it passes. LIVE-03's run-2 softening would have been a live-demo failure; rehearsal catches it.
- Non-blocking issues are acknowledged, not hidden. Theme ordering is model-dependent; the demo lead names this in the room when it happens, which turns a potential confusion into a feature of the engagement's AI discipline.

### 2.5 `sign-off.md` — who signs the demo goes

```markdown
# Sign-off — Week-5 interim read demo
# Pre-flight review date: 2026-02-04, 15:00-16:30 Europe/Dublin

| Role | Name | Sign-off status | Timestamp | Notes |
|---|---|---|---|---|
| Demo lead (day of) | engagement principal A | Signed | 2026-02-04 16:10 | Confirmed charter, scenario inventory, failure matrix, dry-run log |
| Technical operator | analyst C | Signed | 2026-02-04 16:12 | Confirmed tenant posture (ZDR on, EU region), second-screen default is provenance ledger, dry-run transcript PDF in deck appendix |
| Pre-flight lead | engagement manager B | Signed | 2026-02-04 16:20 | Confirmed all issues from dry-run log either remediated or acknowledged |
| Engagement principal (also demo lead) | A | Signed | — | Combined with row 1 above |
| Firm quality reviewer | partner E | Reviewed | 2026-02-04 16:30 | Reviewed pre-flight pack; no material changes requested; firm quality reviewer confirms the demo's disclosure posture matches the engagement's Exercise 03 standing script |
| Client-side acknowledgement | Group Head of Strategy F | Acknowledged | 2026-02-04 17:00 | Acknowledgement email on file; F confirms session scope and attendee list |

## Abort rule

The demo lead (engagement principal A) may convert the live portion
of the demo to a walkthrough-of-dry-run at any point during the
session. Specific conditions that trigger an automatic conversion:

1. Any Failure Mode 1 (hallucinated specific) event that cannot be
   recovered inside the matrix script.
2. Vendor outage persisting past the 5-minute recovery window in
   Failure Mode 3.
3. Two or more Failure Mode 4 (off-rails question) events in the
   session, which indicates the demo charter does not match the
   room's actual question.
4. Any Do-Not-Attempt scenario being proposed by a stakeholder in
   the room, which converts the demo immediately to a
   walkthrough-of-dry-run while the demo lead resets expectations.

A conversion is named to the room as it happens: "we're going to
switch to the dry-run walkthrough so we don't burn our 40 minutes".
A conversion is not a failure; a conversion that is not named to
the room is.
```

Notes on the sign-off:

- Five signatures and an acknowledgement. The demo lead (same human as engagement principal), the technical operator, the pre-flight lead, the firm quality reviewer, and the client-side counterpart who has been told what the session will be.
- The abort rule is a paragraph, not a sentence. Four explicit conversion conditions and a rule about naming the conversion to the room.
- "A conversion is not a failure; a conversion that is not named to the room is." The whole discipline of the pre-flight comes down to this line.

---

## Implementation

The learner implements the pre-flight review for one real upcoming demo on the engagement. Concretely:

1. **Pick one demo.** Identify a specific client-facing moment in the next two weeks that involves AI (a live copilot session, a workshop module driven by an AI tool, an interactive walkthrough of an AI-assisted model). "A demo in week eight" fails; "the Week-5 interim read on 2026-02-05" passes.
2. **Write the demo charter (§2.1).** One paragraph: audience, decision supported, tool and tier, data classes on screen, disclosure posture, out-of-scope items. If the charter cannot be written without a trailing "we'll see how the room feels", the demo has not been scoped.
3. **Build the scenario inventory (§2.2).** Three to five live scenarios, two to four decline-live scenarios, one or two do-not-attempt scenarios. Each scenario carries expected input, expected output shape, and the category reason.
4. **Write the failure-mode matrix (§2.3).** Five canonical modes (hallucination, AUP trip, vendor outage, off-rails question, off-script disclosure gap). Each mode has a trigger, an in-room signal, and a verbatim fallback script.
5. **Run a dry-run end-to-end (§2.4).** Against the real tool, in the real tenant, at the planned tier. Log at least one run per live scenario; log remediation of any failure; log any non-blocking variance the demo lead will acknowledge in the moment.
6. **Secure the sign-offs (§2.5).** Demo lead, technical operator, pre-flight lead (where distinct from demo lead), engagement principal, firm quality reviewer where involved, and client-side counterpart acknowledgement where disclosure requires it.
7. **Write the abort rule.** Four to six explicit conversion conditions and the rule that conversions are named to the room.
8. **File the pre-flight pack in the engagement provenance folder** so that the post-session review can reconcile what happened against what the pre-flight planned.

A learner implementation is ready to go live when the scenario inventory distinguishes live/decline/do-not-attempt, every live scenario has a dry-run log entry with the actual (not expected) output, the failure matrix has verbatim scripts for all five modes, the sign-off block names humans not roles, and the abort rule is a paragraph the demo lead can read from a cue card.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **One specific demo is named with date and time.** "A workshop in week eight" fails; "2026-02-05 14:00-14:40 Europe/Dublin" passes.
2. **Audience is named by role and, where appropriate, by name.** Three principals named beats "the client team".
3. **Tool and tier are explicit.** "Claude Enterprise, ZDR on, EU region" passes; "an LLM" fails.
4. **Disclosure posture ties back to the engagement's Exercise 03 script.** The demo re-uses the standing kickoff/check-in disclosure; a new disclosure drafted at pre-flight time is a signal the engagement has not been doing Exercise 03.
5. **Scenario inventory has three categories.** Live, decline-live, do-not-attempt. A pre-flight without the decline-live and do-not-attempt categories has not thought about what the demo will refuse to do.
6. **Every live scenario carries expected output shape.** "The copilot will respond" fails; "three bullet themes with two-to-four line-number citations per theme" passes.
7. **Every live scenario has at least one dry-run log row.** Zero runs fails; one run is a minimum; two or three runs per scenario is the reference solution's posture.
8. **Dry-run captures at least one variance or failure that was remediated.** A dry-run log of all passes is suspicious; demos always surface issues in rehearsal. A log without any remediation is likely a fabricated log.
9. **Failure-mode matrix covers five canonical modes.** Hallucination, AUP trip, vendor outage, off-rails question, off-script disclosure gap. A matrix missing any of the five has an unaddressed class of failure.
10. **Every failure-mode cell has a verbatim script.** Abstract descriptions ("acknowledge and pivot") fail; "That specific number is not one our dry runs produced; I'm treating it as unverified in this conversation..." passes.
11. **Sign-off names specific humans.** "Demo lead" fails; "engagement principal A" passes. Timestamps present on each signature.
12. **Abort rule is a paragraph with 4-6 explicit conditions.** A one-line abort rule ("abort if things go wrong") is not a rule.
13. **The pre-flight pack ran less than 90 minutes.** If the pre-flight itself ran longer, either the demo is too big or the scenario inventory needs trimming. Engagement economics mean pre-flight has to fit.
14. **No unresolved `<!-- research-pending: ... -->` HTML-comment markers remain.** A marker in the pack blocks the demo from going live.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 20+/28 with no zero in dimensions 1, 4, 5, 8, 10, or 12.

| # | Dimension | 0 = absent | 1 = shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Demo identified specifically** | "A demo" | Demo named without date/time/audience | Demo named with date, time, audience, duration |
| 2 | **Charter ties to downstream decision** | Charter is about the demo itself | Charter mentions a vague downstream purpose | Charter names the specific downstream decision this demo supports |
| 3 | **Tool and tier explicit** | "An LLM" | Tool named without tier/region | Tool + tier + region + tenant + ZDR posture |
| 4 | **Three scenario categories present** | Only live scenarios listed | Live + decline-live, no do-not-attempt | Live, decline-live, do-not-attempt all present with reasons |
| 5 | **Live scenarios have expected output shape** | "The copilot responds" | Shape partially described | Shape fully described: structure, citations, confidence notes |
| 6 | **Decline-live scenarios have substitutes** | Declined without alternative | Declined with vague alternative | Each declined scenario has a specific substitute (another live scenario or an async offer) |
| 7 | **Do-not-attempt scenarios have reasons** | Listed without reason | Reasons generic | Reasons tied to engagement scope, policy, or vendor AUP |
| 8 | **Dry-run against real tool, multiple runs** | No dry-run | One run on a different tool/tier | Multiple runs on the real tool, tier, tenant |
| 9 | **Dry-run surfaced and remediated an issue** | All pass, no issues | Issue noted but not remediated | At least one issue surfaced and remediated before sign-off |
| 10 | **Failure matrix covers five modes with scripts** | Fewer than five modes | Five modes but abstract scripts | Five modes, verbatim scripts fit on a cue card |
| 11 | **Fallback scripts in demo-lead voice** | Third-person description | First-person but not verbatim | First-person, verbatim, named verification policy touch-points |
| 12 | **Sign-off names humans and timestamps** | Roles only | Humans without timestamps | Humans with timestamps and sign-off state |
| 13 | **Abort rule has 4-6 explicit conditions** | No abort rule | Abort rule is one sentence | 4-6 explicit conditions plus the rule to name conversions to the room |
| 14 | **No unresolved markers at submission** | Multiple markers | One marker | Zero markers |

Score template:

```
Demo identified specifically             /2
Charter ties to downstream decision      /2
Tool and tier explicit                   /2
Three scenario categories present        /2
Live scenarios have expected output shape /2
Decline-live scenarios have substitutes  /2
Do-not-attempt scenarios have reasons    /2
Dry-run against real tool, multiple runs /2
Dry-run surfaced and remediated an issue /2
Failure matrix covers five modes w/ scripts /2
Fallback scripts in demo-lead voice      /2
Sign-off names humans and timestamps     /2
Abort rule has 4-6 explicit conditions   /2
No unresolved markers at submission      /2
                                        ────
Total                                   /28
```

---

## 5. Common mistakes

- **Treating pre-flight as a mental rehearsal.** A pre-flight that does not include a dry-run against the real tool, in the real tenant, at the planned tier, is not a pre-flight — it is a hope. Dry-run variance (theme ordering, scope-header softening, second-screen navigation lag) is the pre-flight's primary output.
- **Only planning the live scenarios.** The decline-live and do-not-attempt categories are where the discipline lives. A pre-flight that lists five live scenarios without naming what the demo will refuse to do leaves the demo lead improvising when the room asks for the sixth scenario.
- **Abstract fallback scripts.** "Acknowledge the issue and pivot" is not a script; it is a plan to write a script later. The script is the verbatim line the demo lead says in the moment. Write it in first person, keep it under thirty seconds, and put it on a cue card.
- **Hallucination fallback that routes to re-explanation rather than the ledger.** A demo lead who, in response to a hallucinated number, tries to re-reason the correct number live is making the problem worse. The fallback routes to the pre-verified ledger entry, not to a live correction attempt.
- **AUP trip treated as a bug.** When the copilot refuses a prompt on AUP grounds mid-demo, the refusal is the system working. The fallback script names the AUP as the engagement's own signed policy and treats the refusal as consistent, not as a failure. Learners who apologise for the AUP trip hand the client the wrong framing of the engagement's vendor posture.
- **Vendor outage with no pre-captured transcript.** The deck appendix should carry a dry-run transcript PDF of each live scenario before the demo begins. A vendor outage with no transcript at hand converts to improvisation, not to walkthrough.
- **Off-rails questions answered live anyway.** The scripted deferral ("good question, we'll run it async by COB") is the discipline. Running an unrehearsed scenario in front of a principal is the fastest path to a hallucinated-number event.
- **One-sentence abort rule.** "Abort if things go wrong" is not a rule. The rule names the conditions under which the demo converts to walkthrough-of-dry-run and is specific enough that the demo lead can trigger it from a cue card without a judgement call in the moment.
- **Conversion not named to the room.** The whole point of the discipline is transparency. Converting the demo to walkthrough and hoping the room does not notice is worse than any individual failure mode; the client will feel the hedge.
- **Pre-flight runs for three hours.** A pre-flight that consumes three hours of engagement time per demo is uneconomic and will be skipped on the next demo. Fit it in 60-90 minutes; if the demo is too big to pre-flight in 90 minutes, the demo is too big to run live.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0).** The pre-flight discipline instantiates `MEASURE-2.9` (AI system is evaluated for, and determined to be, consistent with intended use) and `MANAGE-1.3` (responses to the AI risks deemed high priority are developed, planned, and documented). The dry-run log is the engagement's MEASURE-2.9 artefact for the specific demo context; the failure-mode matrix is the MANAGE-1.3 artefact. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** The hallucination fallback is the demo-time compensating control for `ML09` (Output Integrity Attack). The AUP-trip script and the do-not-attempt scenarios address the engagement-side of `ML01` (Input Manipulation Attack) by not creating pathways where a stakeholder's in-room prompt could probe the copilot into an output the engagement cannot defend. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** The off-rails question and the off-script disclosure gap draw on ATLAS's documented LLM failure patterns around out-of-distribution prompts and over-confident responses. The pre-flight's refusal rehearsal (LIVE-03) is a practitioner-level control against a specific ATLAS-catalogued technique where a well-formed but out-of-scope prompt elicits a confident-but-wrong answer. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- A specific upcoming demo with date, audience, and duration.
- The specific tool, tier, and tenant the demo will run on.
- The engagement's prompt library file names and their content.
- The named demo lead, technical operator, pre-flight lead, and client-side acknowledging counterpart.
- The dry-run date, duration, and participant list.

Chapter cross-references (from the learning repo):

- [`mod-109/02`](../../../../ai-augmented-consultant-learning/lessons/mod-109-honest-uncertainty-and-anti-hallucination/02-demo-discipline-and-the-pre-flight-review.md) — the pre-flight discipline this exercise instantiates.
- [`mod-109/01`](../../../../ai-augmented-consultant-learning/lessons/mod-109-honest-uncertainty-and-anti-hallucination/01-per-category-verification-and-the-provenance-ledger.md) — the verification policy the fallback scripts rely on; the demo lead returns to the ledger rather than improvising past Category-1 or Category-4 claims.
- [`mod-109/03`](../../../../ai-augmented-consultant-learning/lessons/mod-109-honest-uncertainty-and-anti-hallucination/03-ai-disclosure-script-for-one-engagement.md) — the standing disclosure script the demo opens with and returns to on the off-script disclosure gap.
- [`mod-107/04`](../../../../ai-augmented-consultant-learning/lessons/mod-107-workshop-and-facilitation-design-with-ai-assistants/04-ai-disclosure-norm-for-one-workshop.md) — workshop-specific disclosure norms that the demo's opening draws on when the demo is a workshop module.
- [`mod-108/03`](../../../../ai-augmented-consultant-learning/lessons/mod-108-client-side-ai-policy-and-vendor-selection/03-client-facing-ai-use-policy-exhibit.md) — the policy exhibit the demo lead offers to share on the off-script disclosure fallback.
