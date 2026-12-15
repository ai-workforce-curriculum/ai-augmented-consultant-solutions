# Exercise 04 — AI Interview Ethics and Consent Script — Solution

> Reference solution for `mod-104-ai-augmented-interviews-and-qualitative-synthesis/exercise-04-ai-interview-ethics-and-consent-script`.
>
> This is a **design exercise with a documentation output.** The learner's deliverable is a bundle that could be reviewed by the engagement partner and the client's legal team as a defensible consent-and-data posture for an interview programme: `scope-and-jurisdictions.md`, `consent-preamble.md`, `consent-script-spoken.md`, `data-handling-table.md`, `edge-cases.md`, and a sign-off checklist. Grade on the specificity of the per-engagement decisions and the honesty of the posture — not on the eloquence of the writing.
>
> **Important.** This solution does not produce legal advice. Every regulation named below is named by title only; the exact statutory text and current state must be verified by the client's legal and compliance teams for the applicable jurisdictions. Statements like "Illinois is a two-party consent jurisdiction" are the engagement's *working assumption* that legal confirms; they are not opinions on the law. The deliverables are first drafts for legal review.

---

## 1. Solution overview

The ethics of AI-assisted interviews reduce to three questions the interviewee can answer in plain language: *did I know, did I agree, and can I revoke?* Everything else — jurisdictional recording rules, the client's AI-governance posture, the record-status choice, the data-handling table, the edge-case register — is the operational scaffolding that makes those three answers true and keeps them true.

Two failure shapes recur, both driven by AI convenience rather than malice:

- **The quiet default.** A consultant leaves "AI companion" transcription on by default across all meetings; the interviewee is unaware; the derived artifacts end up in a vendor cloud outside the client's approved stack; a sensitive quote surfaces months later in a context the interviewee never signed up for. The engagement is in breach regardless of the consultant's good faith.
- **The over-generous disclosure.** A consultant promises "this is completely confidential" to extract candour, when the engagement contract requires the interview content (not just the finding) to be shared with named client sponsors. The interviewee speaks under a false premise. The consultant now chooses between betraying the promise and burying load-bearing evidence.

This exercise teaches the **consent-and-data posture** pattern:

1. **Answer the three pre-invite questions.** Jurisdictional recording rules for the specific interviewee / interviewer locations; the client's AI-governance posture (approved-vendor list, DPA, no-train, residency, retention); the record-status posture (non-attributed-with-role is the default) and the operational rule for off-the-record requests mid-call.
2. **Draft two consent artifacts — the written preamble and the spoken script.** The preamble is the "about this conversation" paragraph attached to the interview invite. The spoken script is the shorter, conversational version the interviewer says at the top of the call, ending with a yes-audible-on-the-recording ask. Both versions cover the same clauses; the register differs.
3. **Build the data-handling table.** One row per AI-consumable artifact of the engagement (audio, transcript, per-interview summary, Shape B-interview coded output, matrix, sentiment map, exhibit drafts). Four columns: where it lives, who has access, how long it is retained, how it is deleted.
4. **Walk the edge-case register.** Six specific mid-interview or post-interview situations the engagement must have decided its response to *before* they happen.
5. **Produce a sign-off checklist** for the engagement partner, the client's legal team, and the approved-vendor-list chain.

The pattern operates against external guidance as:

- **NIST AI Risk Management Framework** — `GOVERN-1`, `GOVERN-3`, and `GOVERN-5` on documented governance of AI use (approved tools, contractual posture, retention, deletion); `MANAGE-2.4` on the clear communication of risks and limitations to affected parties (here, the interviewee). The consent script and the data-handling table are the engagement-level operationalisation of both. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — `ML09: Output Integrity Attack` and the broader ML privacy considerations underline that interview content, once in a model's context, can surface in outputs the engagement cannot predict. The no-train posture, approved-vendor discipline, and scrubbing rules are the mitigations. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — `AML.TA0000: Reconnaissance` and `AML.T0000` tactics on sensitive-data exposure underline that an AI stack's audit trail (where data lives, who has access, how long retained, how deleted) is the contested surface a security review will test. The data-handling table is the engagement's answer. <https://atlas.mitre.org/>

Formal classical-ethics references the client's legal team will typically cite — Belmont (respect, beneficence, justice), the informed-consent tradition, the record-status conventions of journalism and qualitative research — sit behind the pattern. They are referenced by name in the deliverables but their application to a specific engagement is a legal decision, not a consultant decision.

The bundle a learner produces should be reviewable by a real client legal team in under 30 minutes — short sentences, plain language, named tools, named retention windows, named deletion procedures. Anything longer than that is a bundle the legal team will not read.

---

## 2. Worked answer

The worked example below is written for the same representative engagement used in Exercises 01–03 (AI-assisted [Sub-Function] at mid-market [Client], cross-jurisdictional team). Labels like `[Client]`, `[approved transcription vendor]`, `[approved summarisation vendor]`, and jurisdictional names are deliberate — the exercise is the *per-engagement decisions*, not a template.

### 2.1 `scope-and-jurisdictions.md`

```
# Scope and jurisdictions — engagement MR-2026-Q4
# Engagement: AI-assisted [Sub-Function] at [Client]
# Version: v1, 2026-12-14 09:00 UTC
# This document is the engagement's working posture; final
# regulatory determinations are the client's legal team's call.

## 1. Recording-consent rules

### 1.1 Who is on the call

For the interviews currently scheduled on this engagement,
participants are located as follows (role-level, not person-level):

- Lead consultant: Toronto, Ontario (Canada).
- Analyst / scribe: London (United Kingdom).
- Interviewees so far: four in Illinois (United States); one in
  California (United States); one in London (United Kingdom); one
  in Toronto (Canada).

### 1.2 Applicable recording-consent regimes (engagement's working
    assumption — client legal to confirm)

- **United States — state wiretap law.** The engagement treats the
  call as governed by the *strictest* applicable state. Illinois
  and California are commonly cited as two-party / all-party
  consent jurisdictions; so are Massachusetts, Pennsylvania, and
  Washington. For any interview where at least one participant is
  located in such a state, every participant's explicit consent is
  obtained and recorded.
- **United Kingdom.** UK GDPR and the Data Protection Act 2018
  govern the *processing* of the recording and derived artifacts,
  regardless of where the call took place, because the UK-located
  analyst is a party to the processing. Recording itself is not
  generally restricted beyond the processing regime.
- **European Economic Area.** None of the currently-scheduled
  interviewees are EU/EEA residents. If an EU/EEA interviewee is
  added, GDPR applies to the processing and the engagement's
  working assumption is that the client (as data controller) and
  the consultancy (as processor) must have a GDPR-compliant DPA
  in force before the interview.
- **Canada (Ontario).** PIPEDA and provincial equivalents govern
  the processing by the Toronto-located lead consultant.

### 1.3 Conservative default

The engagement operates as if the strictest applicable regime
applies, *for every interview*. Consequences:

- Explicit, audible consent is obtained from every participant
  before any recording begins.
- The recording starts *after* the consent-ask yes is given.
- Processing of the audio and derived artifacts is assumed to be
  subject to the strictest residency and retention posture among
  the regimes touching the engagement (currently: UK GDPR /
  Illinois wiretap).

### 1.4 Caveat (non-negotiable)

**The engagement is not providing legal advice.** The regime
determinations above are the engagement's working assumptions,
drafted for the client's legal team's review. Final determinations
are documented by [Client] legal in the engagement charter annex,
not by this document. Where this document and legal's
determination differ, legal's determination wins.

## 2. Client AI-governance posture

### 2.1 Approved-vendor stack (named by the engagement; subject
    to client-list confirmation)

- **Transcription:** [approved transcription vendor] (enterprise
  tier, on [Client]'s approved-vendor list as of the 2026-11
  AVL revision). DPA signed between [consultancy] and [vendor];
  [Client] DPA with [consultancy] references the sub-processor.
- **Summarisation / thematic coding:** [approved summarisation
  vendor] (enterprise tier under [Client]'s DPA, with no-train
  contractual clause verified in the signed order form and the
  vendor's current terms — not relied on from a marketing page).
- **Storage:** [Client]'s own cloud tenant, residency
  [region], via the [Client]-provisioned SharePoint / document
  workspace for the engagement.

### 2.2 DPA / no-train posture

- No-train: *contractually confirmed* for both [transcription
  vendor] and [summarisation vendor], checked against the current
  terms-of-service and the signed order form at 2026-12-14.
- DPA: [Client] ↔ [consultancy] signed 2026-11-04 (engagement
  charter annex B). [consultancy] ↔ [transcription vendor] DPA
  dated 2026-05 (annex C). [consultancy] ↔ [summarisation vendor]
  DPA dated 2026-07 (annex C).
- Vendor data-residency: [transcription vendor] configured to
  [region]; [summarisation vendor] configured to [region]. Both
  satisfy [Client]'s residency policy.

### 2.3 Default retention and deletion

- Audio: 180 days from interview date, then purged from vendor
  side and [Client] side.
- Transcript (clean, scrubbed): 2 years from engagement end.
- Per-interview summary (verified): 2 years from engagement end.
- Raw AI runs (Shape B-interview, Shape B-corpus, Shape F
  patches): retained with the workpaper for audit, 2 years from
  engagement end.
- Caveat: where [Client] DPA specifies a shorter window, the
  DPA wins. Reconcile in §3 of this document before kickoff.

## 3. Record-status posture

### 3.1 Engagement default

- **Non-attributed-with-role.** Interviewees appear in deliverables
  as "a head of [Function Y]", "a data-governance leader", etc.
  Quotes may appear verbatim with role-level attribution.
- **Named quotes** are permitted only after a specific re-ask of
  that interviewee for that quote in that context (the quote-check
  email, drafted in a stretch goal of Exercise 02).
- **Off-the-record requests mid-call:** honoured immediately. The
  timestamp range is flagged in the live notes; the segment is
  scrubbed from the transcript and excluded from thematic coding.

### 3.2 Exceptions

- **Sponsor interviews.** The engagement sponsor (currently the
  [Function Y] EVP) is assumed to be on-the-record for direction-
  setting portions of their interviews; any specific quote still
  carries a re-ask before being promoted to a named attribution.
- **Named-with-consent exhibits.** Where a voice-of-stakeholder
  exhibit requires a named quote, the quote-check email is sent to
  the specific interviewee before the exhibit enters partner
  pre-read, and a yes is on record before the exhibit ships.

### 3.3 Operational rule for off-the-record mid-call

1. Interviewer verbally acknowledges the request ("Of course —
   let's take this part off the record").
2. If the platform allows pause, the recording is paused.
3. If the platform does not allow pause, the interviewer states
   on the recording: "the next section through [cue] is
   off-the-record and will be scrubbed from the transcript."
4. Timestamp range is flagged in the live notes and in the
   scribe's parallel notes.
5. At the end of the call, the interviewer re-confirms by name:
   "Just to confirm — the [subject] part around [timestamp] will
   be scrubbed from the record."
6. Post-call, the analyst scrubs the timestamp range from the
   transcript and the audio where tooling permits; the summary
   notes the scrub explicitly.
```

### 2.2 `consent-preamble.md` (written preamble attached to the invite)

```
# Consent preamble — engagement MR-2026-Q4
# Attached to the interview invite as "About this conversation".
# Version: v2, 2026-12-14 10:10 UTC (draft for legal review).

About this conversation

Thanks for making time for us. This short note covers the
practicalities of the conversation so there are no surprises
when we meet.

Who we are. We are the [consultancy] team working with
[Client]'s [sponsor title] on evaluating whether and where
[Client] should invest in AI-assisted [Sub-Function], with a
focus on data readiness and governance. This conversation is
part of a small set of 5–8 interviews across the leadership
team and specific operational roles.

What we will do with the audio and the transcript. If you are
comfortable, we will record the audio of our call. A transcript
will be produced using [approved transcription vendor], which
is on [Client]'s approved-vendor list and contractually
configured under a no-training clause. The recording and the
transcript will live in [Client]'s own cloud environment;
only the engagement team (named below) and [Client]'s nominated
engagement sponsor will have access. The audio is retained for
180 days and then purged; the transcript, the per-interview
summary, and the engagement's cross-interview workpaper are
retained for two years after the engagement ends, after which
they are purged.

Which AI tools will touch the content. We use
[approved summarisation vendor] (enterprise tier, under
[Client]'s DPA with a no-training clause) to help us draft a
per-interview summary and to help identify cross-interview
themes. Every quote that appears in any downstream artifact is
verified against the transcript by a member of the engagement
team before it is used. Nothing from this conversation will be
sent to any tool outside the two named above.

How your views will appear in the deliverable. The default is
that you will appear as "a {role-level} we interviewed", not by
name. You may be quoted verbatim or paraphrased, with role-level
attribution. If a specific quote could identify you by role, we
will come back to you to check the exact wording and the
attribution before it is used that way — a short email, same
day where possible. Named quotes are used only with your
explicit yes.

Revocation and correction. You can:
- Stop the recording at any point in the call.
- Flag any section mid-call as off-the-record — we will scrub
  that section from the transcript and it will not inform our
  thematic coding or any deliverable.
- Withdraw consent after the call. If you withdraw within 14
  days of the interview, we will delete the audio, the
  transcript, the per-interview summary, and any derived matrix
  row supported only by your interview. Where a theme is also
  supported by other interviews, the theme survives; your
  specific quotes do not.
- Correct any quote you believe we have misrepresented.

Engagement team with access:
- [lead consultant name], [role]
- [analyst name], [role]
- [partner name], [role]
- [Client] engagement sponsor: [sponsor name and role]

Questions. Please reply to this email or raise anything at the
start of the call.

[Signature block]

Last updated: 2026-12-14; drafted for [Client] legal review.
```

### 2.3 `consent-script-spoken.md` (the spoken version)

```
# Spoken consent script — engagement MR-2026-Q4
# Version: v2, 2026-12-14 10:25 UTC (draft for legal review).
# Target: 60–90 seconds read aloud at ~140 words per minute.

(after greeting, before any substantive question)

Thanks again for the time. Quick orienting bits before we start,
if that's OK.

We're on the [consultancy] team working with [Client]'s
[sponsor title] on the AI-assisted [Sub-Function] question —
data readiness and governance in particular. Today is 45
minutes.

If you're comfortable, I'd like to record the audio and have a
transcript produced. We use [approved transcription vendor],
which is on [Client]'s approved list and on a no-training
contract; the recording and transcript stay in [Client]'s
environment, and only the engagement team — [names] — plus
[sponsor name] have access.

We use [approved summarisation vendor] under a no-training
contract to help us summarise and theme across interviews.
Every quote gets verified against the transcript before it
goes anywhere. Nothing goes to any tool outside those two.

In the deliverable, your views will appear as "a head of
[Function Y] we interviewed", not by name. If a specific quote
could identify you, I'll come back to check the exact wording
and attribution before we use it that way.

You can stop the recording at any point, flag anything as
off-the-record — I'll scrub it from the transcript — or come
back to me after the call to correct or withdraw. If you
withdraw within 14 days, we delete the audio, transcript, and
summary.

Does all of that work for you?

(wait for audible yes)

Great. I'll start the recording now.

(start recording)

## Log — read-aloud timing
- Read aloud 2026-12-14 10:40 UTC by [lead consultant].
- Timing: 78 seconds at a natural pace. Within target.
- Rewrites after the read-aloud pass:
    - "orienting bits" was originally "orientation points";
      "bits" is how the interviewer actually says it.
    - "we use ... we use ..." was originally "we utilise ...
      we leverage ..."; swapped for plain English.
    - "flag anything as off-the-record" was originally "request
      that any section be treated as off-the-record"; shortened
      so the clause is easy to say in one breath.
    - "come back to me" was originally "contact the engagement
      team"; warmer and more direct.
```

### 2.4 `data-handling-table.md`

```
# Data-handling table — engagement MR-2026-Q4
# Version: v2, 2026-12-14 11:00 UTC (draft for legal review).

Every AI-consumable artifact of the engagement is catalogued
below. Where the engagement's retention or deletion posture
conflicts with the [Client] ↔ [consultancy] DPA, the DPA wins;
mismatches are flagged in §7.

## 1. Audio recording

- Where it lives: [Client]'s cloud tenant, [region]. Captured
  via [approved transcription vendor], never stored on
  consultant or analyst laptops.
- Who has access: engagement team (lead consultant, analyst,
  partner) and [Client] engagement sponsor. Vendor support
  staff do not have access under the contractual configuration.
- Retention: 180 days from interview date.
- Deletion: automated purge from [vendor] configuration at 180
  days; the engagement operator also issues an explicit purge
  request via vendor admin console and logs the ticket number.
  Deletion includes vendor-side backups per the vendor's
  contractual deletion-of-backups clause (verified in the
  current order form).

## 2. Transcript (raw, pre-scrub)

- Where it lives: [Client]'s cloud tenant workspace, engagement
  folder. Auto-produced by [approved transcription vendor]
  and ingested into [Client] workspace.
- Who has access: engagement team only; the sponsor sees
  scrubbed transcripts, not raw.
- Retention: 7 days from interview date; purged after scrub
  pass is complete and the scrubbed version is filed.
- Deletion: scrub pass + hard delete; the scrubbed version
  (below) is the retained artifact.

## 3. Transcript (scrubbed, canonical)

- Where it lives: [Client]'s cloud tenant workspace, engagement
  folder, under version control (git / SharePoint versioning).
- Who has access: engagement team + sponsor (the sponsor sees
  the scrubbed version, not the pre-scrub).
- Retention: 2 years from engagement end.
- Deletion: scheduled purge at engagement-end + 2 years, via
  [Client]'s own data-lifecycle management; purge logged in
  the engagement wind-down note.

## 4. Per-interview summary (verified)

- Where it lives: engagement workpaper folder in [Client]
  tenant.
- Who has access: engagement team + sponsor.
- Retention: 2 years from engagement end.
- Deletion: scheduled purge with the scrubbed transcript; logged.

## 5. Shape B-interview raw run (per interview)

- Where it lives: engagement workpaper, `runs/` subfolder, in
  [Client] tenant.
- Who has access: engagement team only.
- Retention: 2 years from engagement end (preserved for audit).
- Deletion: scheduled purge with the summary; logged.

## 6. Shape B-corpus raw run (per batch) and Shape F patches

- Where it lives: engagement workpaper, `runs/` and `patches/`
  subfolders, in [Client] tenant.
- Who has access: engagement team only.
- Retention: 2 years from engagement end.
- Deletion: scheduled purge with the summaries; logged.

## 7. Cross-interview matrix

- Where it lives: engagement workpaper, in [Client] tenant.
- Who has access: engagement team + sponsor.
- Retention: 2 years from engagement end.
- Deletion: scheduled purge; logged.

## 8. Stakeholder-sentiment map (working version with names)

- Where it lives: engagement workpaper, access-restricted
  folder in [Client] tenant.
- Who has access: engagement team only (not sponsor).
- Retention: 2 years from engagement end.
- Deletion: scheduled purge; logged.

## 9. Exhibit drafts (non-attributed, for deliverable)

- Where it lives: engagement workpaper + partner-pre-read area,
  in [Client] tenant.
- Who has access: engagement team + sponsor + partner.
- Retention: 2 years from engagement end.
- Deletion: scheduled purge; logged.

## 10. Quote-check email thread (per named quote, where applicable)

- Where it lives: engagement email archive (consultancy
  tenant), with a copy of each confirmed quote and the
  interviewee's yes stored in the engagement workpaper.
- Who has access: engagement team.
- Retention: 2 years from engagement end.
- Deletion: scheduled purge.

## 11. DPA chain flag

If the [Client] ↔ [consultancy] DPA specifies retention
shorter than any of the above, the DPA wins. Reconcile before
kickoff; update this table and flag any tightening. (None
currently known; DPA review log is annex B of the engagement
charter.)
```

### 2.5 `edge-cases.md`

```
# Edge cases — engagement MR-2026-Q4
# Version: v1, 2026-12-14 11:30 UTC (draft for legal review).

Six situations the engagement has decided its response to
before the first interview.

## 1. Interviewee pauses and asks to go off-the-record mid-answer

Operational response:
1. Interviewer acknowledges verbally: "Of course — let's take
   this part off the record."
2. If the platform allows pause, pause the recording.
3. If pause is not available, state on the recording: "the
   next section is off-the-record and will be scrubbed."
4. In the live notes, flag the timestamp and bracket the
   expected end.
5. At the end of the call, re-confirm by name with the
   interviewee: "Just to confirm, the [subject] part around
   [timestamp] will be scrubbed."
6. Post-call, the analyst scrubs the timestamp range from the
   transcript; the audio is scrubbed where tooling permits.
   The scrub is noted explicitly in the per-interview summary
   header ("0:XX–0:YY scrubbed per Chapter 2; marker retained").
7. The fact-shape *can* inform later interviews — i.e., the
   interviewer may probe the same topic with a different
   interviewee — but the specific content and quote do not
   appear anywhere in any artifact.

## 2. A third party joins or is overheard

Operational response:
1. The interviewer pauses substantive questioning and
   re-confirms consent on the recording: "Thanks for joining —
   just so you know, we're recording and will produce a
   transcript; it will be used for [purpose]; everyone's views
   will appear as role-level attribution only. Does that
   work?"
2. If the third party confirms, the recording continues and
   the third party is logged in the interview metadata.
3. If the third party does not confirm, either (a) the third
   party leaves and the interview resumes; (b) the recording
   is stopped for the duration of their presence and resumed
   after; (c) if neither is possible, the interview is ended
   and rescheduled.
4. For overheard-but-not-participating third parties (an
   ambient voice, a passerby), the interviewer asks the
   interviewee whether they want to pause; the default is to
   pause and resume when the environment is private.

## 3. Interviewee revokes consent two weeks after the interview

Operational response:
1. Interviewer acknowledges in writing within one business day.
2. The engagement deletes: the audio recording; the raw
   transcript; the scrubbed transcript; the per-interview
   summary; the Shape B-interview raw run; any single-anchor
   matrix row supported only by this interview; the
   stakeholder-sentiment-map entry for this interviewee.
3. Themes that are also supported by other interviews survive;
   the specific quotes from the revoking interviewee are
   removed from any downstream exhibit.
4. If the revocation arrives after a deliverable has shipped
   with a quote from this interview, the engagement
   communicates with [Client] sponsor and partner; a corrected
   version of the deliverable is issued with the specific
   quote removed and the row re-anchored (or demoted) using
   other anchors.
5. The deletion is logged (date, interviewee ID, artifacts
   deleted, ticket number for vendor-side purge).
6. The 14-day window named in the consent preamble is the
   engagement's stated horizon; revocations outside the window
   are honoured operationally for future use of the material
   but may not be able to retract material already in a
   shipped deliverable.

## 4. Interviewee replies to the quote-check email: "please
   don't use any of my quotes"

Operational response:
1. Honoured in full. The specific quotes are removed from the
   exhibit draft and from any proposed cell in the matrix.
2. The matrix row is re-anchored using other interviews'
   quotes. If the row then falls to single-anchor on the
   remaining support, strength is re-assigned; if the row
   falls to no-anchor, the row is purged and a note is added
   to the synthesis memo.
3. The finding survives if other interviews support it; the
   interviewee's content informs it in the consultant's head,
   not in the deliverable. This is honest provenance.
4. The exchange and the decisions are logged in the quote-
   check thread for audit.

## 5. Transcription vendor has a security incident while
   transcripts are in their environment

Operational response:
1. Within 24 hours of engagement awareness: notify
   [Client] sponsor and [Client] legal. Share the vendor's
   initial advisory verbatim; do not editorialise.
2. Within 48 hours: audit which interviews' transcripts and
   audio were in the vendor environment during the affected
   window; log the list.
3. Issue an expedited vendor-side purge request for all
   affected artifacts; verify completion via ticket number.
4. Co-draft, with [Client] sponsor and legal, a communication
   to each affected interviewee that names what happened,
   what data was in the environment, the vendor's current
   status, and what the engagement is doing. The
   communication is read aloud among the team before sending
   so the tone is right.
5. Consider vendor swap for the remainder of the engagement.
   Decision is [Client] sponsor's + partner's; [consultancy]
   provides a swap plan on request.
6. Log the incident, the response timeline, and the decisions
   in the engagement risk register.

## 6. AI vendor silently changes default no-train posture
   between engagement start and end

Operational response:
1. Detection: the engagement subscribes to vendor-terms change
   notifications; an engagement-ops lead reviews vendor
   DPAs quarterly.
2. On detection, pause all new runs against the affected tool
   immediately. Audit which artifacts were processed by that
   tool during the period the no-train posture was unclear.
3. Within 48 hours, verify with vendor account representative
   what the actual contractual posture for this engagement
   was during the period. Vendor-side blog posts or marketing
   pages are not sufficient; the signed order form and the
   DPA are the artifacts.
4. If the posture was still no-train by contract (marketing
   page notwithstanding), log the finding, communicate it to
   [Client] legal, and resume runs.
5. If the posture was *not* no-train, assume the artifacts
   processed during the ambiguous period may have entered the
   vendor's training pipeline. Vendor swap for the remainder
   of the engagement is the default; communication to affected
   interviewees is co-drafted with [Client] legal.
6. Log the vendor's behaviour and the decisions in the
   engagement risk register and in the [`mod-108`](../mod-108)
   vendor-selection post-mortem.
```

### 2.6 Sign-off checklist (end of `consent-preamble.md`)

```
# Sign-off checklist — engagement MR-2026-Q4
# To be run before the FIRST interview on the engagement.
# Filed as the final page of consent-preamble.md and as a
# sibling file sign-off-checklist.md.

Pre-first-interview sign-offs:

[ ] Legal review of the consent preamble completed.
    Reviewer: [Client] legal
    Date: ____________
    Signed-off language is v____; any differences from v2 are
    captured in the engagement charter annex.

[ ] Legal review of the spoken consent script completed.
    Reviewer: [Client] legal
    Date: ____________
    Signed-off language is v____.

[ ] Engagement-partner sign-off on the data-handling table.
    Reviewer: [consultancy] partner
    Date: ____________
    Signed-off version is v____.

[ ] [Client] AVL confirmation for [approved transcription
    vendor] and [approved summarisation vendor].
    Reviewer: [Client] procurement / AI governance
    Date: ____________
    AVL revision referenced: ____________

[ ] DPA chain confirmed and dated.
    [Client] ↔ [consultancy]: dated ____________.
    [consultancy] ↔ [transcription vendor]: dated ___________.
    [consultancy] ↔ [summarisation vendor]: dated ___________.

[ ] Spoken-script practice completed.
    Read aloud by: [lead consultant], [analyst]
    Date: ____________
    Timing: ___ seconds.

Notes:
- All six boxes are blocking. A missing box blocks the first
  interview on the engagement.
- Mid-engagement re-signs are triggered by: (a) a vendor DPA
  change, (b) a change in interviewee jurisdiction mix that
  materially shifts the regime posture, (c) any revision to
  the consent preamble or spoken script beyond typographic.
```

### 2.7 Decision rationale

Six choices in this solution deserve explicit defence:

**Why the deliverables are drafted *for legal review*, not as legal advice.** The engagement is not qualified to make the final regulatory call on which U.S. state wiretap law applies, how GDPR interacts with UK GDPR on this specific interview, or whether a particular vendor's no-train clause is enforceable. Those are the client's legal team's decisions. The deliverables are first drafts that make legal's review fast (short, specific, named) and defensible (every regime named, every vendor named, every decision traceable).

**Why the conservative default is "strictest applicable regime for every interview".** The cost of over-consent is a 60–90 second script and an extra audible yes. The cost of under-consent is an engagement-ending incident. The asymmetry is extreme; the default handles it.

**Why the spoken script is read aloud and timed.** A clause that reads smooth on paper becomes a mouthful when spoken. An interviewer who stumbles on a clause will improvise around it under time pressure, and the improvisation is where the posture breaks. The read-aloud timing pass surfaces the mouthfuls and fixes them in the script, not in the room.

**Why the data-handling table has one row per artifact.** The temptation is to write a single paragraph on "data handling". A paragraph does not survive a legal review because the reviewer cannot audit it. A table with ten rows and four columns is auditable in minutes.

**Why the edge-case register is explicit and operationalised.** The question is not whether an off-the-record request will happen; it will. The question is whether the engagement has already decided what to do about it. Writing the operational response down *before* the request happens is the discipline that keeps the response consistent across interviews and across engagement-team members.

**Why AI-conducted interviews are explicitly out of scope.** The consent, data, voice-biometrics, and classical interview-ethics questions around AI voice agents form a different practice with a different legal review cadence. Treating them as a case of "AI-assisted human interviews" would smuggle the human-trust assumptions that do not hold when the interviewer is a model. The stretch goal in the exercise prescribes a specific paragraph for when a client proposes adding AI-conducted interviews; that paragraph is a scoping gate, not an operational script.

---

## Implementation

The learner applies the pattern to their own engagement. The discrete steps the exercise prescribes, operated end-to-end:

1. **Answer the three pre-invite questions.** In `scope-and-jurisdictions.md`: recording-consent rules (the jurisdictions each party is in; the conservative default); the client AI-governance posture (approved-vendor list, DPA, no-train, residency, retention); the record-status posture (default + exceptions + the operational rule for off-the-record mid-call).
2. **Draft the written consent preamble.** `consent-preamble.md`: engagement team, purpose, recording request, data residency, AI tools named, retention horizons, deliverable-attribution posture, revocation and correction. Plain language. Readable in under one minute.
3. **Draft the spoken consent script.** `consent-script-spoken.md`: same substance as the preamble, shorter, in the interviewer's voice, 60–90 seconds read aloud, ending with a yes/no ask.
4. **Read the spoken script aloud and time it.** Log the timing. Rewrite any clause that is hard to say. Record the rewrites.
5. **Build the data-handling table.** `data-handling-table.md`: one row per AI-consumable artifact (audio, raw transcript, scrubbed transcript, per-interview summary, Shape B-interview raw run, Shape B-corpus run, Shape F patches, matrix, stakeholder-sentiment map, exhibit drafts, quote-check thread). For each: where it lives, who has access, how long it is retained, how it is deleted.
6. **Walk the edge-case register.** `edge-cases.md`: short operational response to each of the six situations (off-the-record mid-call; third party joins or is overheard; post-interview revocation; "don't use my quotes" reply to the quote-check email; transcription vendor security incident; AI vendor silently changes no-train posture).
7. **Produce the sign-off checklist.** On the last page of `consent-preamble.md` (or a sibling file): legal review of preamble, legal review of spoken script, partner sign-off on data-handling, AVL confirmation, DPA chain confirmation, spoken-practice completion. Each with a date field the engagement fills at kickoff.

Submission is ready when the folder contains: `scope-and-jurisdictions.md`, `consent-preamble.md`, `consent-script-spoken.md`, `data-handling-table.md`, `edge-cases.md`, and the sign-off checklist (either embedded in `consent-preamble.md` or as a sibling file).

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **Jurisdictions are named, not generic.** `scope-and-jurisdictions.md` names the specific states / countries each party is located in, the applicable regimes (state wiretap law, GDPR, UK GDPR, CCPA, CPRA, PIPEDA, etc. as applicable), and the engagement's conservative default. Statements are framed as the engagement's working assumptions, with the client-legal-team-confirms caveat explicit.
2. **AI tool stack is named, not generic.** Both the transcription vendor and the summarisation vendor are named, with the tier, the DPA, the no-train posture, and the data-residency configuration.
3. **Record-status posture is explicit.** Default (non-attributed-with-role or whatever the engagement has decided), exceptions (sponsor interviews, named-with-consent exhibits), and the operational rule for off-the-record requests mid-call.
4. **Consent preamble covers every clause.** Engagement team + purpose + recording request + residency + AI tools + retention + deliverable-attribution posture + revocation + correction. Plain language. Readable in under one minute.
5. **Spoken script covers the same clauses, shorter.** 60–90 seconds when read aloud. Ends with a yes/no ask. The yes is what the recording captures.
6. **Spoken-script timing is logged.** A note in `consent-script-spoken.md` records the read-aloud timing and any rewrites that resulted from it. Not optional.
7. **Data-handling table covers every AI-consumable artifact.** Audio, raw transcript, scrubbed transcript, per-interview summary, Shape B-interview raw run, Shape B-corpus run, Shape F patches, matrix, stakeholder-sentiment map, exhibit drafts, quote-check thread. Four columns: where, who, retention, deletion. Named tools, named windows, named deletion procedures.
8. **Every retention window is a number**, not a vague phrase. "90 days", "2 years from engagement end" — not "until no longer needed".
9. **DPA chain is referenced.** The [Client] ↔ [consultancy] DPA and the [consultancy] ↔ vendor DPAs are named with their dates (or a flag that they are to be dated before kickoff). A mismatch between the table's retention and the DPA's retention is flagged with the "DPA wins" note.
10. **All six edge cases have operational responses.** Off-the-record mid-call; third party joins; revocation after the call; "don't use my quotes" reply to quote-check; transcription vendor security incident; AI vendor silent no-train change. Each with specific, operable steps.
11. **Sign-off checklist has all five items.** Legal review of preamble; legal review of script; partner sign-off on data handling; AVL confirmation; DPA chain confirmation; spoken-practice completion. Each with a date field.
12. **Nothing promises confidentiality the engagement cannot operationally hold.** No "completely confidential"; no "AI will not touch your content" if it will; no vague retention promises.
13. **Legal-review caveat explicit** in every deliverable that touches regulation. The engagement is not providing legal advice; final determinations are the client legal team's.
14. **AI-conducted interviews are out of scope** unless the stretch-goal paragraph is included; even then, the paragraph is a scoping gate, not an operational script.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 20+/28 with no single zero in dimensions 1, 2, 3, 6, 7, 10, or 12.

| # | Dimension | 0 = absent | 1 = present but shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Jurisdictional specificity** | Generic "may apply" phrasing | Jurisdictions named but regime named vaguely | Each participant's location named; each applicable regime named (state wiretap, GDPR, UK GDPR, CCPA/CPRA, PIPEDA, etc.); conservative default stated; legal-confirms caveat explicit |
| 2 | **Client AI-governance specificity** | "We use enterprise AI" | Vendors named but no DPA / residency / no-train detail | Named vendors, named tiers, DPA dates, no-train contract clause location, residency configuration |
| 3 | **Record-status posture** | Not stated | Default stated, no exceptions | Default + exceptions + operational rule for off-the-record mid-call |
| 4 | **Preamble clause completeness** | Missing clauses | Most clauses present | All nine clauses (team, purpose, recording, residency, AI tools, retention, attribution, revocation, correction) in plain language, under one-minute read |
| 5 | **Spoken script in interviewer's voice** | Reads like a legal document | Reads like a consultant | Reads like a conversation; short sentences; interviewer's rhythm |
| 6 | **Spoken-script timing log** | Absent | Timing noted informally | Read-aloud timing in `consent-script-spoken.md` with timing + rewrites that resulted from the pass |
| 7 | **Data-handling table completeness** | Fewer than half of the artifacts covered | Most artifacts, some columns vague | Every AI-consumable artifact in the engagement, four columns (where / who / retention / deletion), named tools and windows |
| 8 | **Retention windows are numbers** | Vague ("as long as needed") | Mixed (some numbers, some vague) | Every retention window a specific number |
| 9 | **DPA chain** | Not referenced | Named but no dates | Chain named with dates (or dated-before-kickoff flag); DPA-wins mismatch rule stated |
| 10 | **Edge-case register completeness** | Fewer than four cases | Four or five cases | All six cases with specific operational steps |
| 11 | **Sign-off checklist** | Absent | Partial | All five items with date fields; blocking rule stated |
| 12 | **No over-promise** | "Confidential", "AI won't touch your content" | Minor over-promise | Every promise is one the engagement can operationally hold |
| 13 | **Legal-review caveat** | Absent | Mentioned once | Explicit in every deliverable touching regulation; the engagement is explicitly not providing legal advice |
| 14 | **AI-conducted-interview scope** | Not addressed; AI-agent interviews conflated with AI-assisted human interviews | Addressed informally | Explicitly out of scope; stretch-goal paragraph (if included) is a scoping gate with named legal-review step |

Score template:

```
Jurisdictional specificity                 /2
Client AI-governance specificity           /2
Record-status posture                      /2
Preamble clause completeness               /2
Spoken script in interviewer's voice       /2
Spoken-script timing log                   /2
Data-handling table completeness           /2
Retention windows are numbers              /2
DPA chain                                  /2
Edge-case register completeness            /2
Sign-off checklist                         /2
No over-promise                            /2
Legal-review caveat                        /2
AI-conducted-interview scope               /2
                                          ────
Total                                     /28
```

---

## 5. Common mistakes

- **Writing universal templates instead of per-engagement decisions.** The point of the exercise is the specifics — which jurisdictions, which vendors, which record-status posture, which retention windows. A template with `[JURISDICTION]` placeholders that are never filled is not a deliverable.
- **Picking the loosest applicable regime and defending it.** Multi-jurisdictional engagements default to the strictest applicable regime for consent and the strictest applicable residency / retention posture for processing. The cost of over-consent is low; the cost of under-consent is engagement-ending.
- **Over-promising confidentiality.** "Completely confidential" promises what the engagement cannot hold if its scope requires sharing content with sponsors. Say what is actually true — non-attributed with role, re-ask for named quotes — and no more.
- **Promising that AI will not touch the content.** If the engagement uses AI for summarisation and coding, AI is touching the content. Say so, name the tools, name the posture (no-train, approved-vendor, residency-configured), and let the interviewee assess the posture. "We don't use AI" is a worse answer than a specific, defensible AI-use description.
- **Not reading the spoken script aloud.** A clause that reads smooth on paper becomes a mouthful spoken. The read-aloud pass is non-optional; skipping it is how a 90-second script becomes a 150-second script in the room and gets improvised around in the field.
- **Vague retention windows.** "Until no longer needed" is not a window. "90 days" is. Every row of the data-handling table has a number.
- **Skipping edge cases because "they won't happen".** They will. The off-the-record request will happen; the quote-check "don't use my quotes" reply will happen; the vendor incident will happen. The question is whether the engagement has decided its response before it happens.
- **No DPA-wins rule.** The data-handling table can accidentally commit to a retention window longer than the DPA allows. The rule that the DPA wins in any mismatch is non-negotiable and needs to be stated explicitly.
- **Treating AI-conducted interviews as a variant of AI-assisted human interviews.** They are a different practice with different consent, data, voice-biometrics, and interview-ethics questions. Explicitly out of scope for this exercise; if a client proposes adding them, the response is a scoping gate with legal review, not a modified consent script.
- **Deliverables longer than legal will read.** A 20-page consent posture is a 20-page posture that gets skimmed. Keep each document short and specific. The partner and legal review happens in under 30 minutes or does not happen at all.
- **No sign-off checklist.** The checklist is where "we have a consent posture" turns into "the first interview cannot start until the five boxes are ticked". Without the checklist, the boxes are ticked implicitly or not at all.
- **No mid-engagement re-sign trigger.** Vendors change terms; interviewee jurisdictions change; scripts get revised. Without a trigger list for re-sign, the posture drifts.
- **No legal-review caveat.** Every deliverable touching regulation should carry the caveat that the engagement is not providing legal advice and that the client's legal team is the authority on the applicable regimes. The caveat does not weaken the deliverables; it makes them defensible.
- **Silently scrubbing off-the-record segments without markers.** A transcript with a silently deleted section loses the audit trail that the section was excised by policy, not forgotten by mistake. The marker ("0:XX–0:YY scrubbed per Chapter 2") stays, even though the content is gone.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0)** — `GOVERN-1`, `GOVERN-3`, and `GOVERN-5` on documented governance of AI use (approved tools, contractual posture, retention, deletion); `MANAGE-2.4` on clear communication of risks and limitations to affected parties (the interviewee). The consent script and data-handling table are the engagement-level operationalisation. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — `ML09: Output Integrity Attack` and the broader ML privacy considerations underline that interview content, once in a model's context, can surface in outputs the engagement cannot predict. The no-train posture, approved-vendor discipline, and scrubbing rules are the mitigations at the ingestion step. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — `AML.TA0000: Reconnaissance` and related tactics on sensitive-data exposure underline that the AI stack's audit trail (where data lives, who has access, how long retained, how deleted) is the surface a security review will test. The data-handling table is the engagement's answer. <https://atlas.mitre.org/>

Regulatory frames the client's legal team will typically cite (named for completeness; final determinations are legal's):

- **General Data Protection Regulation (GDPR)** for processing of personal data of EU/EEA data subjects.
- **UK General Data Protection Regulation (UK GDPR) and the Data Protection Act 2018** for processing involving UK-based parties or data subjects.
- **California Consumer Privacy Act (CCPA) and California Privacy Rights Act (CPRA)** for processing involving California residents.
- **PIPEDA** (and applicable provincial equivalents) for processing involving Canadian data subjects.
- **U.S. state wiretap laws** — two-party / all-party consent for recording; the specific states that impose this requirement (commonly cited: California, Illinois, Massachusetts, Pennsylvania, Washington, among others) and the current state of each statute must be confirmed by legal at engagement start.

Local module references cited in this solution:

- Chapter 2 of this module, for the three pre-invite questions, the consent-script-as-artifact posture, and the data-handling discipline.
- Chapter 3 of this module, for the scrubbing rule that excludes off-the-record segments from thematic coding.
- `mod-108` on client-side AI policy and vendor selection, for the DPA and approved-vendor-list disciplines this exercise plugs into.
- Exercise 02 of this module, for the quote-check email thread the data-handling table catalogues.

Items the learner is expected to supply (and that this reference solution deliberately does not invent):

- The engagement's specific jurisdictional mix, named per interviewee / interviewer.
- The specific named AI tools in the engagement's stack and the specific DPA dates.
- The engagement's specific retention windows (where the DPA imposes them).
- The real sign-off dates and the actual timings of the spoken-script read-aloud.
- The real client legal team's determinations on each regime named.

The consent-and-data posture pattern is a direct application of classical research-ethics canon (Belmont principles of respect, beneficence, and justice; informed-consent tradition; institutional-review-board practice) combined with the regulatory frames named above. This solution does not cite a specific paginated edition of that canon to avoid misattribution; the engagement is expected to cross-reference whatever canon its client's legal and compliance teams use.
