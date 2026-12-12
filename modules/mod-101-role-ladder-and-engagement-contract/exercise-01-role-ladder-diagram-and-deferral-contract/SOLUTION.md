# Exercise 01 — Role Ladder Diagram and Deferral Contract — Solution

> Reference solution for `mod-101-role-ladder-and-engagement-contract/exercise-01-role-ladder-diagram-and-deferral-contract`.
>
> This is a **design exercise**. The learner's deliverable is a diagram plus a short written contract; grade on structure and defensibility, not prose length.

---

## 1. Solution overview

The exercise asks the learner to do two things together, because they only make sense as a pair:

1. **Draw a role ladder** that locates the AI-augmented consultant honestly inside the leverage pyramid of a real consulting operation. Not "where I want to be," but where the market actually pays for the work being done.
2. **Write a deferral contract** that names, in advance, the specific decisions the human will keep and the specific decisions the AI tool is allowed to make. The contract is the governance artifact that lets the ladder position be real instead of aspirational.

The two artifacts bind each other. A ladder diagram without a deferral contract is a résumé bullet. A deferral contract without a ladder diagram is a tool policy with no accountable owner. The pair answers the two questions every engagement sponsor eventually asks: *who is responsible for the output?* and *what did the machine actually do?*

The deferral contract pattern is consistent with the **NIST AI Risk Management Framework** (`GOVERN` and `MANAGE` functions), which treats role clarity, escalation paths, and incident response as governance primitives rather than nice-to-haves. See the References section for the authoritative link.

---

## 2. Worked answer

### 2.1 Role ladder diagram (worked example)

The ladder below is a composite drawn from publicly visible titles across strategy (MBB-style), Big 4 advisory, and independent practice. The learner's version should use the ladder of whichever firm or practice shape they are actually targeting; the *structure* of the exercise is what matters, not these specific title strings.

```
Level │ Typical title (composite)       │ Classical leverage           │ Shift under AI augmentation
──────┼─────────────────────────────────┼──────────────────────────────┼─────────────────────────────────
  L1  │ Analyst / Business Analyst     │ Research, data pulls, deck   │ Compresses hard. Most L1
      │                                 │ formatting, model mechanics  │ research/formatting work
      │                                 │                              │ becomes AI-first, human-verified.
      │                                 │                              │ L1s who stay employable move
      │                                 │                              │ earlier into L2 synthesis.
──────┼─────────────────────────────────┼──────────────────────────────┼─────────────────────────────────
  L2  │ Associate / Consultant         │ Workstream owner on one      │ Partial compression. Issue
      │                                 │ module; interviews; first    │ trees, SCQA drafts, exhibit
      │                                 │ pass synthesis               │ drafts move to AI-first. Human
      │                                 │                              │ keeps interviews, judgment
      │                                 │                              │ calls, cross-exhibit synthesis.
──────┼─────────────────────────────────┼──────────────────────────────┼─────────────────────────────────
  L3  │ Engagement Manager /           │ Owns the workplan, the       │ Low compression. AI assists
      │ Senior Consultant              │ story, the client            │ plan drafting and risk
      │                                 │ relationship at module level │ scanning; the judgment, the
      │                                 │                              │ client trust, and the "is this
      │                                 │                              │ the right answer" call stay
      │                                 │                              │ fully human.
──────┼─────────────────────────────────┼──────────────────────────────┼─────────────────────────────────
  L4  │ Principal / Associate          │ Content authority; sells     │ Negligible compression. Added
      │ Partner / Director             │ follow-on; mentors EMs       │ load: now also owns the
      │                                 │                              │ engagement's AI policy, model
      │                                 │                              │ risk, and provenance story.
──────┼─────────────────────────────────┼──────────────────────────────┼─────────────────────────────────
  L5  │ Partner / Managing Director    │ Owns the client; signs the   │ No compression. Carries
      │                                 │ opinion; carries the firm's  │ firm-level accountability for
      │                                 │ reputation                   │ AI-involved deliverables and
      │                                 │                              │ for the deferral contract
      │                                 │                              │ itself.
```

**How to read this ladder honestly.** The "classical leverage" column is what the ladder paid for before AI copilots were available. The "shift" column is what changed. Two patterns are worth naming explicitly, because they drive the deferral contract:

- **Compression at the bottom.** Work the firm once paid an L1 to do is now done faster by an L2 plus a copilot. The L1 role does not disappear, but its surviving responsibilities skew toward verification, provenance, and the parts of synthesis that require live human judgment. This is a structural shift, not a cycle. A learner who positions themselves at L1-as-researcher-only is pricing themselves against an increasingly capable machine.
- **Load addition at the top.** Partners and principals now own a second deliverable they did not own five years ago: *the story of how AI was used on this engagement*. That story has to survive a hostile reviewer. The deferral contract is the artifact that makes that story reviewable.

An honest learner diagram will:

1. Place themselves at a specific level (not a range).
2. Mark which classical responsibilities at that level are being compressed by AI.
3. Mark which responsibilities at the *level above* they are already doing in practice. (This is the real argument for promotion under AI leverage — the floor rose, so the ceiling has to rise too.)
4. Name the specific AI tools in use (not "AI" generically).

A Mermaid rendering of the same structure, for learners who prefer a diagram file:

```mermaid
flowchart TB
    L5[L5 Partner / MD<br/>Owns opinion & firm risk]
    L4[L4 Principal / Director<br/>Content authority + AI policy owner]
    L3[L3 Engagement Manager<br/>Workplan, story, client trust]
    L2[L2 Associate / Consultant<br/>Workstream, interviews, synthesis]
    L1[L1 Analyst<br/>Verification, provenance, model checks]
    L1 --> L2 --> L3 --> L4 --> L5

    classDef compressed fill:#fde,stroke:#a33,color:#000
    classDef stable fill:#eef,stroke:#339,color:#000
    classDef loaded fill:#efe,stroke:#393,color:#000
    class L1 compressed
    class L2 compressed
    class L3 stable
    class L4 loaded
    class L5 loaded
```

### 2.2 Deferral contract (worked example)

The deferral contract is a short, written document that a consultant signs with their own engagement team (and ideally shares with the client sponsor) **before** AI copilots are used on substantive deliverables. It names, task class by task class, what the AI is permitted to do unsupervised, what requires human review before external use, and what the AI is not permitted to do at all. It also names the events that revoke the contract mid-engagement.

A worked template follows. The learner's version should fill in every bracketed field; empty brackets are a grading flag.

```
───────────────────────────────────────────────────────────────────────────
DEFERRAL CONTRACT  —  AI-Augmented Engagement Operating Terms
───────────────────────────────────────────────────────────────────────────
Engagement:        [engagement code / client name — internal use]
Role on ladder:    [L_, exact title as used by the firm]
Primary AI tools:  [named products + version + hosting mode]
Data classes in use: [public / client-shared internal / client-confidential / regulated]
Effective:         [start date]
Signatory (human): [consultant name + email]
Reviewer:          [EM or Principal + email]
───────────────────────────────────────────────────────────────────────────

SECTION A — Decisions the AI is permitted to make unsupervised
(Standing authorization; outputs go into working files, not into client-visible artifacts.)
  A1. Generate candidate structures for issue trees, SCQA drafts, question
      ladders, and exhibit outlines on topics drawn from public information
      or the engagement's shared corpus.
  A2. Summarize documents the consultant has already read, for personal recall.
  A3. Draft code for local analysis on data classified public or
      client-shared internal. Code runs locally; AI does not keep the data.
  A4. Reformat, paraphrase, and tighten prose the consultant has already
      written, where the underlying claims are unchanged.

SECTION B — Decisions requiring human review before external use
(AI drafts; a named human signs before the artifact leaves the team.)
  B1. Any numeric claim that will appear in a client-visible exhibit.
      Review = source-trace to primary document plus arithmetic re-check.
  B2. Any named-entity claim (person, company, product, standard, incident)
      that will appear in a client-visible artifact. Review = source-trace.
  B3. Any synthesis statement ("the pattern across interviews is …") that
      will appear in a read-out. Review = re-read the underlying notes.
  B4. Any recommendation, risk call, or qualified opinion.
  B5. Any communication that will land in a client inbox or channel.

SECTION C — Decisions the AI is not permitted to make at all
(Hard limits. Breach triggers Section E revocation.)
  C1. No AI tool processes data classified regulated (health, financial PII,
      government-restricted, legal privilege) without a written exception
      from [compliance owner], referencing the client-side AI use policy.
  C2. No AI tool is used to generate client-named case studies, metrics,
      or incidents from the model's parametric memory. Case material must
      come from sources the human has read.
  C3. No AI tool signs, approves, or sends a client-facing communication
      autonomously. A human presses send.
  C4. No AI tool is used to paraphrase a disclosure, disclaimer, or
      methodology note that is in the deliverable for compliance reasons.

SECTION D — Provenance and audit
  D1. Every client-visible artifact carries an AI disclosure note
      [location in deliverable template].
  D2. Prompts and outputs that materially shaped a client artifact are
      retained in the engagement folder for [retention period] under
      [storage location].
  D3. For numeric claims: the trace from claim → cited source → raw data
      is reproducible by another team member without the original author.

SECTION E — Revocation triggers
This contract is revoked (the AI tool is pulled from the engagement, and
the consultant notifies the reviewer in Section 0 within one business
day) if any of:
  E1. A material hallucination is found in a draft that reached review
      — regardless of whether review caught it.
  E2. The client updates their AI use policy in a way that narrows what
      Section A or B permits.
  E3. A revocation event affecting the tool vendor (breach, suspension,
      policy change) is disclosed by the vendor or reported by a
      credible source.
  E4. A Section C breach, whether by the consultant or by a teammate
      operating under this contract.

SECTION F — Review cadence
This contract is re-read and re-signed at [weekly/bi-weekly] team
syncs for the duration of the engagement. The re-read is not a
rubber-stamp; the reviewer must name at least one decision from the
preceding period and locate it in Section A, B, or C.

───────────────────────────────────────────────────────────────────────────
Signed (human):            Date:
Reviewer countersign:      Date:
───────────────────────────────────────────────────────────────────────────
```

### 2.3 Decision rationale

Four design choices in the template deserve explicit defence because learners tend to get them wrong:

**Why the ladder and the contract travel together.** A ladder position is a claim about what work the consultant is accountable for. An AI tool is a lever that changes which parts of that work are done by a human. If the tool's scope is not written down, two bad things happen: (a) the consultant quietly assumes the AI has done more than it has, and ships hallucinations; (b) the firm quietly assumes the human has done more than they have, and misprices the engagement. The contract is the artifact that keeps both sides honest.

**Why Section C exists as a hard-limit list rather than a review-escalation list.** Some decisions are not reviewable at speed — regulated-data processing, autonomous client communication, compliance-text paraphrase. Treating them as "needs extra review" rather than "not permitted" creates a culture where enough review pressure collapses the limit. The hard-limit framing is consistent with the **NIST AI RMF** `MANAGE-2` guidance to pre-identify unacceptable risks rather than trade them off case-by-case under engagement pressure.

**Why revocation triggers include "hallucination reached review, even if caught."** If a hallucination reached the review stage, the drafting control failed; review is the backup, not the control. Treating a caught hallucination as a near-miss (not a save) is the only way the drafting process gets fixed. This echoes the incident-response posture in **NIST AI RMF** `MANAGE-4`: a near-miss is reportable.

**Why the contract is re-signed on a cadence rather than filed once.** Engagement context drifts. The data in scope changes (a client sends a new document; the client issues a new policy). The tools update (a vendor rolls out a new feature; a vendor has an outage). A signed-once contract rots. A re-signed contract is a weekly five-minute forcing function to notice that something changed.

---

## Implementation

The reference artifacts above are templates; the learner implements them on their own engagement. Concretely:

1. **Pick the ladder.** Open the firm's actual published or internal titles list (not the composite in §2.1). Copy the five rows you work closest to. Mark the row you are formally at today, and the row you argue you are already doing work from.
2. **Annotate the AI shift.** Working row by row, write one phrase per row for what AI compresses, what it leaves alone, and what new load it adds. Use the shape of §2.1's third column as the pattern; do not copy its wording.
3. **Fill the contract header.** In the Section 0 header, name the engagement, your ladder row, the specific AI products with version and hosting mode, and the data classes in scope. If any field has brackets left, stop — the contract is not yet implementable.
4. **Derive Section A / B / C from the crosswalk in `exercise-02`.** Each line in A, B, or C should cite the crosswalk row it comes from. A deferral contract whose Section A, B, C do not trace to a crosswalk row is a template, not an engagement artifact.
5. **Name the reviewer and sign.** Pick a specific human reviewer (engagement manager or principal). Both sign and date. Save the signed PDF into the engagement folder root with a predictable filename.
6. **Schedule the re-read.** Put the re-sign check-in on the team's recurring calendar invite before the first substantive AI use. The cadence must exist in a calendar, not only in Section F prose.
7. **Wire Section E triggers into monitoring.** For E3 (vendor revocation events), subscribe to the tool vendor's status/security page. For E1 (hallucination reached review), add a one-line entry to the engagement's review log whenever a draft is caught.

A learner implementation is ready to use when steps 1–7 have been completed in order and the engagement folder contains: a role-ladder diagram image/PDF, a signed deferral contract PDF, and a calendar invite for the re-sign cadence.

---

## 3. Validation steps

These checks apply to the learner's submission (their ladder diagram + their deferral contract), not to this reference solution.

1. **Specificity check.** Every bracketed field in the contract template is filled in. Every row of the ladder has a concrete title, not "junior/mid/senior."
2. **Named tool check.** Section 0 ("Primary AI tools") names specific products, specific versions, and specific hosting mode (SaaS / API / self-hosted / local). Generic "AI" is a fail.
3. **Data-class check.** The data classes listed in Section 0 appear again in Section C hard-limit rules. If regulated data is in scope, Section C1 cannot be the default template language — it has to name the specific compliance owner and the specific written exception path.
4. **Ladder-contract linkage check.** For the learner's own ladder level, at least one Section A permission and one Section B review requirement are tied to responsibilities on that row of the ladder. A contract whose scope is invariant to the ladder position is a template, not a deferral contract.
5. **Revocation-trigger check.** All four Section E triggers are present, worded in the active voice, and name who gets notified.
6. **Round-trip check.** A reviewer who reads only the deferral contract (not the ladder diagram) can state (a) what ladder level the signer sits at, and (b) at least two responsibilities at that level that the contract constrains. If they can't, the two artifacts aren't talking to each other.
7. **Signature check.** Both signature lines (signer and reviewer) are named and dated, not left blank.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 10+/16 with no single zero in dimensions 1, 4, 5, or 6.

| # | Dimension | 0 = absent | 1 = present but shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Ladder honesty** | Lists a level with no justification | Picks a level, names some responsibilities | Picks a level and names which responsibilities above/below the row the submitter already does in practice |
| 2 | **AI-shift annotation** | Ladder doesn't mention AI at all | Mentions AI generically on some rows | Each row names what AI compresses, what it leaves alone, and what load it adds |
| 3 | **Section A specificity** | Section A is empty or says "drafting things" | Section A lists task types | Section A lists task types and bounds them (data class, draft-only vs external-facing) |
| 4 | **Section B review pattern** | No review step defined | Says "human reviews" without naming the check | Names the review check per rule (source-trace, arithmetic re-check, re-read notes) |
| 5 | **Section C hard limits** | No hard limits, or limits phrased as "normally we would…" | Lists limits in advisory tone | Lists limits in prohibitive tone, with an exception path that names an owner |
| 6 | **Provenance / audit** | No provenance | Mentions a disclosure | Disclosure location + retention + reproducibility rule |
| 7 | **Revocation triggers** | None listed | Lists some | All four classes (quality, client policy, vendor, breach) with notification path |
| 8 | **Cadence** | No re-read cadence | Mentions review | Named cadence + the five-minute test ("name one decision from the last period") |

Score template:

```
Ladder honesty           /2
AI-shift annotation      /2
Section A specificity    /2
Section B review pattern /2
Section C hard limits    /2
Provenance / audit       /2
Revocation triggers      /2
Cadence                  /2
                        ────
Total                    /16
```

---

## 5. Common mistakes

- **"AI" without specificity.** Submissions that say "we use AI for research" and stop. This fails dimensions 2 and 3 and usually fails 5 as well, because without a named tool there is no named data path to protect.
- **Ladder-washing.** Placing oneself one level above where the firm has formally placed them, by counting responsibilities the submitter does occasionally. The exercise is honesty, not pitching. If the two levels really are in contention, the exercise is to make the contention visible in the diagram, not to paper it over.
- **Soft Section C.** Writing hard limits as "normally we don't…" or "we try to avoid…". Section C has to read as a stop sign, not a speed bump.
- **Review as a theatre.** Section B rules that say "a human reviews" without naming what the human actually does. The review check (source-trace, arithmetic re-check, re-read of underlying notes) is the control. "A human reviews" is not a control.
- **One-time signature.** Treating the contract as paperwork rather than as a weekly forcing function. The re-signature cadence is where the contract earns its keep.
- **Treating the deferral contract as the firm's AI use policy.** The firm's policy is upstream; the deferral contract is the engagement-level instantiation. If the two are identical, one of them is doing no work.
- **Omitting the client-side AI use policy intake.** Section C1 references the *client's* policy, not the firm's. Many engagements have both, and the stricter one governs. Submissions that only reference the firm's policy miss the half that most often blocks tool choice at kickoff.
- **No named reviewer.** A contract that the signer signs alone is self-review. The countersignature is load-bearing; without it, Section E revocation has no addressee.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0)** — the `GOVERN`, `MAP`, `MEASURE`, and `MANAGE` function structure, including role clarity under `GOVERN-3`, context mapping under `MAP-1`, and incident response under `MANAGE-4`. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — relevant for Section C1 (regulated data handling) and Section E3 (vendor-triggered revocation) when the engagement touches ML systems. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — threat framework referenced in Section E3 when evaluating a tool-vendor revocation event against known adversarial ML patterns. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- The learner's firm-specific role ladder and title conventions.
- The learner's firm-specific AI use policy and the client's AI use policy.
- The learner's firm-specific data classification scheme and retention requirements.

Any specific consulting-firm ladder details beyond the composite shape in §2.1 (precise McKinsey/BCG/Bain/Big-4 title strings, promotion tenures) must be replaced with the learner's own firm's published or internal ladder before use. This reference deliberately keeps the ladder as a composite rather than naming a single firm's taxonomy.
