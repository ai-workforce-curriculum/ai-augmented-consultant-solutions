# Exercise 03 — 30-Day Engagement Entry Plan — Solution

> Reference solution for `mod-101-role-ladder-and-engagement-contract/exercise-03-30-day-engagement-entry-plan`.
>
> This is a **design-leaning implementation exercise**. The learner's deliverable is a dated, week-by-week plan that reads as runnable on Monday morning — not a generic "entry 101" explainer. Grade on specificity, honest sequencing, and the AI-policy / provenance gates.

---

## 1. Solution overview

The exercise asks the learner to write the first 30 days of an AI-augmented consulting engagement as a plan a successor could pick up. The plan has to:

- Be dated day-by-day or at least week-by-week, with named deliverables.
- Name the stakeholders, interviews, and artifacts explicitly (as placeholders, not generic roles).
- Sequence the AI-policy intake *before* substantive AI tool use on client content.
- Name a deferral contract (from `exercise-01`) and a crosswalk of techniques to AI (from `exercise-02`) as pre-conditions, not as deliverables to be produced later.
- Include explicit gates: things that have to be true before the plan proceeds, and what happens if a gate fails.
- End the 30 days with a specific, dated read-out whose scope is set in week 1, not invented in week 4.

The structure below assumes a typical strategy/advisory engagement — a client-facing consultant at role level 30 on a small team, with a sponsor on the client side. The plan is phrased around a `Day 1` placeholder rather than calendar dates; the learner substitutes their own kickoff date and real stakeholder names.

---

## 2. Worked answer

### 2.1 Plan shape (one page)

```
Week 1  Context + contracts         Deliverable: engagement charter v1, deferral contract signed,
                                    AI-policy intake complete
Week 2  Problem definition + data   Deliverable: hypothesis map, data access confirmed, interview
                                    schedule locked
Week 3  Evidence gathering          Deliverable: 6–10 interviews completed, first exhibit set drafted,
                                    hypothesis map updated
Week 4  Synthesis + interim read    Deliverable: interim read-out held, hypothesis map re-pruned,
                                    30-day retro + plan for next 30
```

### 2.2 Week 1 — Context and contracts (Day 1 – Day 5)

**Purpose.** Before a single AI-generated artifact touches client content, three things must be true: the engagement's scope is written down, the client's AI use policy is read and reconciled with the firm's, and the engagement team has a signed deferral contract.

| Day | Activity | Output | AI role |
|---|---|---|---|
| 1 | Kickoff call with sponsor; walk through the SOW line by line; capture the sponsor's unspoken question (what are they afraid the answer will be?) | Kickoff notes; sponsor-fear statement (one line) | None on live call. Pre-call: AI drafts an agenda and a question ladder for the sponsor interview from the SOW; human edits. |
| 2 | Stakeholder map intake: who are the 10–15 people we will need to talk to? Who signs off on the final read-out? | Stakeholder map v0 with sponsor as source | AI proposes a template and probing questions. The names come from the sponsor, not from the model. |
| 3 | Client AI-policy intake: request the client's current written policy on third-party AI tool use with client data. Read it. If no written policy exists, agree a provisional one with the sponsor in writing. | Policy document on file; summary note on what is permitted / prohibited / requires exception | AI drafts the summary note from the policy text (not from parametric memory). Human verifies each clause against the source. |
| 4 | Reconcile firm policy and client policy. Strictest clause governs. Document the reconciliation. | Reconciled policy note; list of tools that are / are not usable on this engagement | AI drafts a side-by-side table; human owns the reconciliation calls. |
| 5 | Draft and sign the deferral contract (`exercise-01` artifact), referencing the reconciled policy and the data classes in scope. Distribute the signed contract to the engagement team. | Signed deferral contract | AI drafts the contract template; a named human signs, a named reviewer countersigns. |

**Week 1 gates (all must pass before Week 2 begins).**

- G1 — The charter is written, not oral. If the SOW was verbal at kickoff, a written charter v1 exists by end of Day 2.
- G2 — The client's AI use policy is on file, or a provisional policy is on file with the sponsor's written agreement. No AI tool touches client content until this is true.
- G3 — Deferral contract is signed. The signer and reviewer are both named and have countersigned.
- G4 — The engagement's data classes are enumerated (public / client-shared internal / client-confidential / regulated). The tool selection in the deferral contract Section 0 is consistent with the strictest class present.

**Failure handling.** If G2 fails — the client cannot produce a policy and will not agree to a provisional one by end of Week 1 — the plan pauses and the engagement partner is notified. AI tools are used on public material only (benchmarking, canon review) until G2 is met. This is a hard pause, not a soft note.

### 2.3 Week 2 — Problem definition and data (Day 6 – Day 10)

**Purpose.** Convert the SOW into a hypothesis map that we actually believe is falsifiable, and get the data access we need to test it.

| Day | Activity | Output | AI role |
|---|---|---|---|
| 6 | Issue tree workshop (internal, 90 min). Build the first draft of the issue tree from the sponsor-fear statement and the SOW. | Issue tree v1 | AI generates candidate branches; the team prunes them against the root question (see `exercise-02` row 3). |
| 7 | Hypothesis map: for each live branch, write the hypothesis in the form "we think X; we will believe it if we see evidence E; we will disbelieve it if we see counter-evidence C." | Hypothesis map v1 with disconfirming evidence listed per hypothesis | AI drafts the disconfirming-evidence prompts for each hypothesis; human owns the C column. |
| 8 | Data access intake: list every data asset the hypothesis map asks for; request access through the client's normal process. Classify each asset by data class. | Data access log with status per asset; sensitivity classification per asset | AI drafts the ask memo; no AI tool receives data until access is granted and the class is confirmed. |
| 9 | Interview target list and schedule: convert the stakeholder map into a schedule, grouped by hypothesis they can test. | Interview schedule v1 with 10–15 slots held in participants' calendars | AI drafts tailored outreach language per stakeholder type; human presses send. |
| 10 | Internal check-in: the EM / Principal re-reads the deferral contract against the Week 2 work and names one decision from Week 2 to locate in Section A, B, or C. If a decision does not fit any section, the contract is amended. | Re-signed contract if amended | AI assists diff review; human decides. |

**Week 2 gates.**

- G5 — Hypothesis map has disconfirming-evidence rows for every hypothesis. A hypothesis without a C-row is deleted or reworded until it has one.
- G6 — Data assets requested are each classified. Any regulated-class asset has a named compliance owner on the engagement side before any tool sees the data.
- G7 — Interviews are scheduled, not just targeted. A list of names is not a schedule.
- G8 — The deferral contract has been re-read and re-signed (either as-is or amended).

**Failure handling.** If G6 reveals that a regulated-class asset is required and no compliance exception path is available in time, the hypothesis that depends on it is explicitly labelled "unsupported in this engagement" in the hypothesis map, not quietly dropped. The read-out in Week 4 will name this unsupported hypothesis.

### 2.4 Week 3 — Evidence gathering (Day 11 – Day 20)

**Purpose.** Run the interviews. Pull the data. Do first-pass synthesis. Draft the first exhibits.

| Days | Activity | Output | AI role |
|---|---|---|---|
| 11–17 | Interview wave: 6–10 interviews across the stakeholder map. Each interview has a question ladder, and each interview produces a written note of what was heard. Notes are stored in a shared engagement folder with interviewee name, date, and consent note. | Interview notes (one per interview) | AI drafts question ladders (see `exercise-02` row 7), drafts post-interview note skeletons from recorded or dictated audio *where consent was captured*. AI does not run the live interview. |
| 13–18 | Data pull and local analysis: analyses run on data classified public or client-shared internal in tools permitted by the deferral contract. Regulated-class data stays in the client environment. | Analysis notebooks with source-cited inputs and reproducible outputs | AI drafts analysis code; human reviews the code before run on anything beyond public data; AI tool does not retain data (hosting mode per deferral contract Section 0). |
| 15–19 | First exhibit set: three to five candidate exhibits drafted against the strongest hypotheses. Titles are written *last*. | Exhibit drafts v1 | AI drafts exhibit variants and candidate titles; human writes the final title after the chart is locked (see `exercise-02` row 9). |
| 20 | Synthesis check-point (internal, 90 min): what do we now believe that we did not believe at Day 5? What hypothesis has been disconfirmed? What evidence is still thin? | Hypothesis map v2 with status per hypothesis (supported / unsupported / unresolved); exhibit set v2 | AI proposes cross-interview themes (see `exercise-02` row 8); human traces every quote to its note before the theme is accepted. |

**Week 3 gates.**

- G9 — Every interview note names the human interviewer and the consent captured. AI-generated summaries are flagged as such.
- G10 — Every quantitative claim in the exhibit set is sourced to a specific data pull or document, with the source note visible on the exhibit.
- G11 — At least one hypothesis has been disconfirmed by Day 20. If zero have been disconfirmed, either the hypothesis map was too safe or the evidence pass was too confirmation-biased; the team runs a deliberate disconfirm pass before Week 4 starts.
- G12 — Any case-study or named-entity claim produced by an AI tool has been verified against a primary document before it enters the exhibit set. Unverified claims are removed, not softened.

**Failure handling.** If G11 fails (no hypothesis has been disconfirmed by Day 20), the Week 4 read-out leads with that observation — treating it as a signal about the hypothesis map rather than as a reason to find a disconfirmation at speed.

### 2.5 Week 4 — Synthesis and interim read-out (Day 21 – Day 30)

**Purpose.** Hold the 30-day read-out. Reset the plan for the next phase of work.

| Days | Activity | Output | AI role |
|---|---|---|---|
| 21–23 | Read-out scoping: confirm who is in the room, what decisions the read-out needs to inform, and the storyline (SCQA) for the read-out. | Read-out scope note; SCQA v1 | AI drafts SCQA from the hypothesis map v2; human runs the covered-brief read-aloud test (see `exercise-02` row 1). |
| 24–26 | Read-out deck drafting. Each slide owns one hypothesis status or one recommendation; every number has a source; every quote traces to an interview note. | Read-out deck v1 and v2 | AI drafts prose and exhibit variants; human owns titles, the honest-uncertainty page, and the disclosure note. |
| 27 | Hostile pre-flight: the EM or Principal reviews the deck adversarially. What would a skeptical client reviewer attack? What claim does the evidence actually support? | Marked-up deck; list of claims softened or removed | AI drafts candidate attack lines; human owns the response. |
| 28 | Read-out held. Record the room's reactions, decisions requested, and open questions. | Read-out held; decision log | None in the room itself. |
| 29 | Post-read debrief: what was heard in the room that we did not predict? Where did the storyline not land? | Debrief note | AI drafts a debrief template; human owns the content. |
| 30 | 30-day retro and next-30 plan: what worked, what did not, what the deferral contract needs amended to, what the next 30 days deliver. | Retro note; next-30 plan; signed-and-re-signed deferral contract | AI drafts the retro template and the next-30 plan skeleton; human owns the calls. |

**Week 4 gates.**

- G13 — The read-out deck carries the AI-disclosure note specified in the deferral contract Section D1.
- G14 — The honest-uncertainty page is present, naming at least the hypothesis class that remains unresolved and the data classes that were unavailable.
- G15 — Every quote in the deck has a traceable interviewee ID and date.
- G16 — The next-30 plan is dated and names deliverables, not activities.

### 2.6 Rolling artifacts (maintained across all four weeks)

Five artifacts live for the full 30 days and are updated continuously; they are not one-shot deliverables.

1. **Engagement charter.** v1 at end of Week 1; versioned on every revision; current version is in the engagement folder root.
2. **Deferral contract.** Signed by end of Week 1; re-read and re-signed at the Week 2 check-in, the Week 3 synthesis check-point, and the Week 4 retro.
3. **Hypothesis map.** v1 at end of Week 2; status column (supported / unsupported / unresolved) is current as of each synthesis check-point.
4. **Data access log.** One row per asset; status (requested / granted / declined); class (public / internal / confidential / regulated); compliance owner for regulated rows.
5. **AI provenance ledger.** One row per AI-generated artifact that materially shaped a client-visible deliverable: date, tool, prompt reference, output location, reviewer who signed off on use.

### 2.7 Day-1 checklist (for the learner to lift)

For learners who want a cold-start checklist, the following list is the smallest viable Monday-morning action set:

```
Day 1 morning
  [ ] Confirm kickoff call with sponsor; agenda sent 24h in advance
  [ ] Request the client's written AI use policy (even if it is "none")
  [ ] Request the firm's current AI use policy addendum for this engagement type
  [ ] Open the engagement folder with a documented layout (see Rolling artifacts)

Day 1 afternoon
  [ ] Draft the deferral-contract template from exercise-01
  [ ] Draft the canon-crosswalk cover note from exercise-02 (for the engagement team, not the client)
  [ ] Name the reviewer who will countersign the deferral contract
  [ ] Draft a stakeholder-map intake template for Day 2

End of Day 1
  [ ] Written kickoff notes in the engagement folder
  [ ] Sponsor-fear statement (one line)
  [ ] AI-policy ask sent to the sponsor
```

### 2.8 Decision rationale (why this shape, not another)

- **Week 1 is not "doing work."** Week 1 looks light because the controls are heavy. A plan that puts substantive analysis in Week 1 either skips the AI-policy intake (unsafe) or does the policy intake in parallel with substantive work (common, and the main source of mid-engagement policy violations). Putting the policy intake up front is slow once; doing it mid-engagement is slow every time.
- **Interviews are concentrated in Week 3, not spread.** Spreading interviews across Weeks 2–4 looks defensible on a plan and is a mistake in practice. Concentrated interviews allow cross-interview synthesis at Day 20 while the interviews are still fresh; spread interviews force the synthesis to live in memory for weeks and produce the "I thought I remembered them saying X" failure mode.
- **Exhibit titles written last.** This is the single cheapest control against the most common AI-augmented failure in exhibit craft: the plausible title that over-claims what the chart shows. It belongs in the plan as a dated action, not as a nice-to-have.
- **The 30-day read-out is always held, even if results are thin.** A thin read-out at Day 28 is a working engagement; a cancelled read-out at Day 28 is a troubled engagement that is also quiet. Hold the room.

---

## Implementation

The plan in §2.1–§2.8 is a template; the learner's implementation is this template adapted to their real engagement. Concretely:

1. **Anchor the dates.** Replace every `Day N` placeholder with a calendar date keyed off the actual engagement kickoff. Put the resulting dates into the team calendar before Day 1, including the Day 28 read-out slot (held and declined-if-thin is cheaper to recover from than not-booked).
2. **Fill the stakeholder placeholders.** Replace generic roles (sponsor, EM, Principal, compliance owner) with real named people and email addresses. If a role has no named owner by end of Day 1, that is a Week 1 gate failure (G1/G3 escalation), not a note for later.
3. **Reconcile against `exercise-01`.** Produce the signed deferral contract on Day 5 as specified. If the engagement's data classes include regulated data, the Section C1 exception path must have a named compliance owner before Day 6 begins. This is the first implementation point where the three exercises bind into one engagement artifact set.
4. **Reconcile against `exercise-02`.** Confirm that the crosswalk exists and is referenced by at least three dated plan actions (candidates: row 1 covered-brief read-aloud on Day 21; row 3 pruning on Day 6; row 9 title-last on Day 15; row 8 quote trace on Day 20).
5. **Open the five rolling artifacts on Day 1.** Create the files for engagement charter, deferral contract, hypothesis map, data access log, and AI provenance ledger with their Day 1 headers filled in. Empty files are the signal that the artifact is alive and waiting; missing files mean the rolling discipline has not started.
6. **Wire the gates into the team's status update.** Every gate (G1–G16) becomes a bullet on the team's weekly status note with a `pass / fail / in-progress` marker. A gate that has no owner in the status note is a gate without an owner on the engagement.
7. **Execute the Day-1 checklist (§2.7) first.** That list is the smallest viable start; do not reorder or expand it before Day 1 is complete. Expansion happens on Day 2 once the sponsor-fear statement is captured and the engagement folder is open.
8. **Hold the read-out unconditionally.** On Day 28 the read-out is held regardless of result quality. A plan that implements everything else and then cancels the Day 28 read-out has given up the governance control the plan was built around.

A learner implementation is ready to run when steps 1–7 have been completed before Day 1, and step 8 is on the calendar as a non-negotiable.

---

## 3. Validation steps

Check the learner's submission against the following:

1. **Dated structure.** Plan is week-by-week and, within weeks, day-tagged for key actions. "Early in the engagement" fails; "Day 3" passes.
2. **Policy before tools.** AI-policy intake (both client-side and firm-side) is scheduled in Week 1, before any AI tool is used on client content. If AI-driven analysis is scheduled in Week 1 without this intake first, the plan fails.
3. **Named artifacts.** The plan produces named artifacts (charter, deferral contract, hypothesis map, data access log, provenance ledger), not activities. "We will do analysis" fails; "We will produce hypothesis map v2 with status per hypothesis" passes.
4. **Deferral contract linkage.** The deferral contract from `exercise-01` is referenced as a dated action in Week 1, and re-signed at a stated cadence.
5. **Crosswalk linkage.** At least three plan actions reference specific rows of the `exercise-02` crosswalk (e.g., "titles written last — crosswalk row 9").
6. **Gates with failure handling.** Every gate has a "what happens if this fails" clause. "Gates must pass" without the fail-path is incomplete.
7. **Regulated-data handling.** The plan names what happens if regulated-class data is required. The default is: hypothesis that depends on it is labelled unsupported, not quietly dropped.
8. **Read-out always held.** The Day 28 read-out is in the plan unconditionally, and the plan says what happens when results are thin.
9. **Rolling artifacts.** Five artifacts are named as rolling, not one-shot. A plan whose deferral contract is a Week 1 one-shot fails.
10. **Day-1 checklist.** A Monday-morning action list exists and is short enough to actually run.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 14+/22 with no zero in dimensions 2, 3, 4, or 7.

| # | Dimension | 0 = absent | 1 = present but shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Dated structure** | Non-dated prose | Weeks named, no day detail | Weeks named with day-tagged key actions |
| 2 | **Policy-before-tools sequencing** | AI tool use begins before policy intake | Policy intake is scheduled but after some tool use | Policy intake precedes all client-content AI tool use; a gate enforces it |
| 3 | **Named artifacts (not activities)** | Activities only | Mix of artifacts and activities | Each week produces named, versioned artifacts |
| 4 | **Deferral contract linkage** | Not referenced | Referenced once | Signed in Week 1, re-signed on a stated cadence |
| 5 | **Crosswalk linkage** | Not referenced | Referenced generally | ≥3 specific row citations tied to plan actions |
| 6 | **Interview craft** | Interviews run without preparation protocols | Interviews mentioned, prep implicit | Question ladders, consent capture, note-to-interviewee trace all in the plan |
| 7 | **Gates with failure handling** | Gates absent, or present with no failure clause | Some gates with vague failure handling | Every gate has a specific failure path, named owner, and a decision rule |
| 8 | **Regulated-data handling** | Not addressed | Mentioned | Explicit path for regulated-class data; hypothesis that requires it is labelled unsupported if the path fails |
| 9 | **Provenance ledger** | Absent | Mentioned | Ledger is a rolling artifact; every AI-shaped client artifact has a row |
| 10 | **Interim read-out** | Not scheduled, or scheduled conditionally | Scheduled on Day 28 | Scheduled unconditionally; plan names what happens when results are thin; disclosure + honest-uncertainty page specified |
| 11 | **Day-1 checklist** | None | Over-long or over-general | Short, specific, actionable on Monday morning |

Score template:

```
Dated structure                           /2
Policy-before-tools sequencing            /2
Named artifacts (not activities)          /2
Deferral contract linkage                 /2
Crosswalk linkage                         /2
Interview craft                           /2
Gates with failure handling               /2
Regulated-data handling                   /2
Provenance ledger                         /2
Interim read-out                          /2
Day-1 checklist                           /2
                                         ────
Total                                    /22
```

---

## 5. Common mistakes

- **Starting substantive AI-driven analysis in Week 1.** The most frequent failure. The AI-policy intake is a gate, not a parallel track. Learners who run analysis in Week 1 either skip the intake or produce an engagement in which the intake is retrospective theatre.
- **Treating the deferral contract as a Week 1 one-shot.** The contract is a rolling artifact. A plan with no re-sign cadence has given up the single cheapest governance control the engagement has.
- **Interviews spread across all four weeks.** Looks defensible, synthesises badly. Concentrate interviews in Week 3; synthesise while they are fresh.
- **Quietly dropping a hypothesis when regulated data is unavailable.** The disciplined move is to label the hypothesis as unsupported in the Week 4 read-out — making the engagement's actual coverage visible to the client — rather than erasing it from the hypothesis map.
- **"Analysis" without named data.** Plans that schedule "financial analysis" without a corresponding row in the data access log for the specific dataset. Analysis cannot start until its data has a classified row in the log and the strictest-class rule has been applied.
- **Exhibit titles written first.** Common, mechanical, and the single most common source of over-claim at the 30-day read-out. The plan has to schedule titles at the end of exhibit work, not at the start.
- **Cancelling the 30-day read-out because results are thin.** The read-out is the forcing function. Hold the room; use it to reset the hypothesis map honestly.
- **No provenance ledger.** A plan that doesn't track which AI-generated artifacts shaped which client-visible claims will not survive a post-engagement audit, and will not survive a hallucination complaint from the client.
- **Day-1 checklist that is a wish list.** Twenty items that would be nice to do on Monday morning. The checklist is the smallest viable set; keep it under ten items and make each one checkable by end of day.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0)** — `MAP-1` (context establishment), `MAP-3` (AI capabilities and limitations in deployment context), `GOVERN-3` (roles, responsibilities, lines of communication), `MANAGE-1` (prioritization of AI risks for action), `MANAGE-4` (ongoing monitoring and incident response). The Week 1 intake maps directly to `MAP-1`; the deferral contract re-sign cadence to `GOVERN-3`; the regulated-data failure path to `MANAGE-1`. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — relevant to Week 1 policy intake on engagements that involve ML systems directly (not just AI copilots). <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — adversarial-ML threat taxonomy relevant to the risk register that forms part of the Week 4 read-out when the engagement involves client-side ML. <https://atlas.mitre.org/>

Local exercise context cited:

- `exercise-01-role-ladder-diagram-and-deferral-contract/SOLUTION.md` — the deferral contract signed in Week 1 is the artifact defined in exercise 01.
- `exercise-02-classical-consulting-canon-crosswalk-to-ai-augmented-work/SOLUTION.md` — specific plan actions reference specific rows of the crosswalk defined in exercise 02.

Items the learner is expected to supply from their own engagement:

- The real stakeholder names (this reference solution deliberately keeps the stakeholder map as placeholders).
- The client's actual AI use policy and the firm's current policy addendum.
- The firm's data classification scheme.
- The engagement's actual kickoff date (the plan uses `Day 1` as an anchor).

If the learner's firm has a formal engagement-entry methodology (e.g., a branded "first 30 days" playbook) with specific named phases, the plan above should be reconciled to that methodology before use with a live client. This reference solution deliberately does not cite proprietary firm methodologies.
