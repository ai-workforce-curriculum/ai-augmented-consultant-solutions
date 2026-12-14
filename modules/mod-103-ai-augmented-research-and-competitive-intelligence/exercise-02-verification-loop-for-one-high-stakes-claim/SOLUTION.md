# Exercise 02 — Verification Loop for One High-Stakes Claim — Solution

> Reference solution for `mod-103-ai-augmented-research-and-competitive-intelligence/exercise-02-verification-loop-for-one-high-stakes-claim`.
>
> This is a **design exercise with an implementation stub**. The learner's deliverable is a single `verification-loop-[id].md` file that selects one high-stakes claim from a prior AI-assisted research memo, walks it through a fixed four-stage verification protocol, and ends with a **verdict** (`confirmed`, `corrected`, `retracted`, or `cannot-verify-in-scope`). Grade on whether the protocol was followed step-by-step and on the honesty of the verdict, not on whether the original claim survived.

---

## 1. Solution overview

Desktop research produced by AI assistants is cheap to generate and expensive to defend. A single high-stakes claim — a number quoted into a board deck, a regulatory statement that will change a go-to-market plan, a named executive's position used to anchor an interview agenda — can carry an entire recommendation. If the claim is wrong, the recommendation is wrong. No general-purpose "fact-check it" discipline survives contact with a 2,000-word memo; the cost of verifying every sentence equally is prohibitive, so most teams verify nothing and absorb the risk.

The **verification loop** is the inverse posture. It is a *per-claim* workflow, invoked when a single claim is identified as high-stakes, run end-to-end in bounded time, and ending with a written verdict. The loop does not try to verify everything; it tries to verify **the one thing that matters**, and to say so cleanly.

The protocol has four stages, run in order. Skipping a stage is a protocol failure, not an optimisation. The stages are:

1. **Framing.** Restate the claim in a form that is falsifiable by a single primary source, with a stake statement that names what breaks if the claim is wrong.
2. **Primary-source retrieval.** Locate the authoritative primary source for the claim: the regulatory filing, the government register entry, the peer-reviewed paper, the named executive's quoted statement in a transcribed context. The AI assistant can suggest sources; the human retrieves and opens the source.
3. **Independent corroboration or contradiction.** Find a second, independent source that either corroborates or contradicts the primary. "Independent" means not downstream of the primary source — a news article paraphrasing the regulator is not independent of the regulator.
4. **Adversarial read.** Deliberately reframe the claim to look for a reading under which it is false or misleading. This stage is the model-agreeableness counterweight and is often where the claim actually fails.

The loop ends with one of four verdicts, each with a mandated downstream action:

- `confirmed` — the primary and the independent corroborate; the adversarial read did not surface a reading under which the claim fails. Promote the claim into the deliverable with its cited primary.
- `corrected` — the primary source says something related to but not identical with the AI-rendered claim. Rewrite the claim to match the primary source, cite the primary, and flag the AI rendering as "corrected."
- `retracted` — the primary source does not exist, contradicts the claim, or the independent source materially contradicts the primary. Remove the claim from the deliverable; record the retraction.
- `cannot-verify-in-scope` — the claim is in principle verifiable but the primary source is behind access the engagement does not hold (private data room, paywalled subscription, pending FOIA). Hold the claim back pending access; note the dependency.

A claim that is neither promoted (confirmed) nor removed (retracted) must have a named downstream action. Silent `cannot-verify-in-scope` is the most common failure mode: a claim stays in the memo because it was never explicitly held back.

This exercise is the natural downstream of exercise-01's reconciliation — every `divergent` row and every post-cutoff `single-source` row in the reconciliation is a candidate for the verification loop. The loop is also the primary human-in-the-loop control described by **NIST AI RMF** `MANAGE-2.3` (routing uncertainty to humans) and `MEASURE-2.11` (evaluating the trustworthiness of AI-generated content via independent means).

---

## 2. Worked answer

### 2.1 Selecting the one claim

A verification loop runs on **one** claim. The selection itself is a decision the learner must make and justify. The rule is: pick the claim whose failure would be most costly to the deliverable, not the claim that is most interesting. The selection note is part of the submission.

Three candidate claims typical of a competitive-intelligence memo, ordered by stake:

| Candidate claim | Stake if wrong |
|---|---|
| "Regulator X will impose a licensing regime effective 2026-07-01 that requires Firm P to re-paper its customer contracts." | Entire go-to-market scenario changes; informs a $-signed recommendation. **Highest stake.** |
| "Analyst A sized the segment at $[X] billion in 2025 under a baseline scenario." | Market-sizing footnote; wrong number embarrasses, does not destroy. |
| "Firm T announced a JV with Firm P in Q3 2026." | Named firm activity; wrong attribution misleads strategy, but is easily corrected. |

The worked example runs the loop on the regulatory claim. The selection note:

```
VL-ID: VL-05
Selected claim (verbatim from the memo):
  "Regulator X will impose a licensing regime effective 2026-07-01
   that requires Firm P to re-paper its customer contracts before
   that date, with a penalty of [Y] USD per non-conforming contract
   after the effective date."

Why this one:
  This claim is load-bearing for the Q4 strategic review. The build/
  buy/partner recommendation flips depending on whether Firm P faces
  a hard 2026-07-01 deadline. If the claim is wrong, the entire
  recommendation flips. It also carries a specific number (penalty
  per non-conforming contract) that is unlikely to be accurate from
  parametric model memory and must be checked against the instrument
  itself.

Expected effort:
  3–6 hours. One regulator register lookup, one legal-database
  retrieval, one conversation with a named subject-matter contact
  if the register entry is ambiguous.
```

### 2.2 Stage 1 — Framing

The claim as rendered by the AI is typically a composite of three or four atomic sub-claims. Each sub-claim is written out separately in a form that is individually falsifiable. A composite claim that is "80% correct" is 80% retracted, not confirmed.

```
STAGE 1 — FRAMING
VL-05, stage opened 2026-12-13 11:02 UTC

Composite claim restated as atomic sub-claims:

  S1 — There exists a specific regulatory instrument issued by
       Regulator X.
  S2 — The instrument imposes a licensing regime (not a notification,
       disclosure, or guidance regime).
  S3 — The effective date of the instrument is 2026-07-01.
  S4 — The instrument applies to Firm P (specifically, to Firm P's
       class of activity in the jurisdiction).
  S5 — Firm P will need to re-paper its customer contracts before
       the effective date to remain compliant.
  S6 — Non-conforming contracts after the effective date incur a
       penalty of [Y] USD each.

Stake statement:
  The build/buy/partner recommendation presented at the Q4 review
  depends on S3 (effective date) and S5 (re-papering requirement).
  If S3 is wrong (date later, date earlier, or no fixed date), the
  acquisition timing analysis is wrong. If S5 is wrong (no re-paper
  required, or required differently), the integration cost estimate
  is wrong. S1, S2, S4 are threshold claims — if any is wrong, the
  entire composite is retracted.

Falsifiability check:
  Each sub-claim is individually testable against a single primary
  source: the instrument itself as published in the regulator's
  official register. S4 additionally requires reading Firm P's
  jurisdiction and activity class against the instrument's scope.
  S6 requires the penalty schedule in the instrument's enforcement
  provisions.
```

This framing stage is where many verification loops already produce a verdict. A claim that cannot be restated as a set of falsifiable sub-claims cannot be verified; the verdict is `cannot-verify-in-scope` with "claim is not falsifiable as stated" as the reason, and the claim is held back from the deliverable without needing stages 2–4.

### 2.3 Stage 2 — Primary-source retrieval

Primary source for a regulatory claim is the regulator's own instrument as published in the official register, not a secondary article describing it. The AI assistant may suggest where to look; the human retrieves and opens the actual document.

```
STAGE 2 — PRIMARY-SOURCE RETRIEVAL
VL-05, stage opened 2026-12-13 11:34 UTC

AI-suggested sources (from the original memo's citations):
  1. [URL in the AI memo]  — points to Regulator X "news room" article
     summarising the licensing regime. SECONDARY source; summary of
     a primary instrument.
  2. [URL in the AI memo]  — points to a legal-industry blog post
     dated 2026-08. SECONDARY; downstream of the regulator press
     release.

Primary source located by the human:
  Regulator X, Official Register, instrument reference [REG-X-2026-NNN],
  published 2026-07-15, effective 2026-07-01 (where the effective date
  precedes publication by two weeks under the regulator's expedited-
  effectiveness provision).

  [citation: Regulator X, Register of Instruments, instrument
   REG-X-2026-NNN, pages 1–42, 2026-07-15, URL to the official
   register entry]

Status of sub-claims after reading the primary:

  S1 — There exists a specific instrument.                CONFIRMED
       REG-X-2026-NNN is the instrument.

  S2 — Licensing regime, not notification.                CORRECTED
       The instrument is a two-tier regime: a licensing tier for
       firms meeting criteria A and B, and a notification-only tier
       for firms meeting criterion A alone. Firm P meets A alone
       under the facts in the deal data room, which means the
       NOTIFICATION tier applies — not the licensing tier.

  S3 — Effective date 2026-07-01.                         CONFIRMED
       Section 1(2) of the instrument states "this instrument takes
       effect on 1 July 2026." Expedited-effectiveness provision
       cited above.

  S4 — Applies to Firm P.                                 CONFIRMED
       Firm P falls within the scope definition in Section 2(1)(c).

  S5 — Re-papering required before effective date.        CORRECTED
       Under the notification tier applicable to Firm P (see S2),
       re-papering is NOT required. Notification of existing
       customer relationships above a threshold is required within
       180 days of the effective date, not before. The AI-rendered
       claim conflated the two tiers.

  S6 — Penalty of [Y] USD per non-conforming contract.    RETRACTED
       The licensing-tier penalty schedule contains per-contract
       penalties but the amount cited in the AI memo is not the
       figure in Section 11 of the instrument. Additionally, under
       the notification tier applicable to Firm P (see S2), the
       penalty regime is a flat penalty for late notification, not
       per-contract. The cited figure does not appear in the
       instrument at all.
```

This stage has already materially changed the verdict. The AI-rendered composite claim is partly confirmed, partly corrected, partly retracted. The verification loop's protocol is what caused those three different fates to be surfaced; a surface-level "yes the regulation is real" would have let the retracted penalty number survive into the deliverable.

### 2.4 Stage 3 — Independent corroboration

A primary source may itself be misread. An independent second source is used to corroborate or contradict the reading of the primary, not to replace it. "Independent" means not downstream of the primary. For a regulatory instrument, acceptable independents include: a published legal-practice note by a named law firm that reads the instrument, a statement by the regulator on the record in a separate venue (parliamentary testimony, speech transcript), or a named case citing the instrument.

```
STAGE 3 — INDEPENDENT CORROBORATION
VL-05, stage opened 2026-12-13 12:12 UTC

Independent source:
  Law firm [LF], practice note "[Title]," published 2026-08-22,
  authored by [named partner]. The practice note reads the
  instrument and walks through the two-tier scope, worked through
  with illustrative facts.
  [citation: LF, practice note, pages 3–7, 2026-08-22, URL]

Independent corroboration outcome:

  The practice note's reading of the instrument matches the human
  reading in Stage 2 for sub-claims S1, S2, S3, S4, and S5. The
  notification-tier characterisation in S2/S5 is explicitly worked
  through in the practice note using a fact pattern materially
  similar to Firm P.

  The practice note does not address S6 (penalty amount) directly;
  it references the enforcement schedule generically. S6 therefore
  remains dependent on the primary source alone — which, per Stage
  2, retracted the specific figure.

Independence check:
  The practice note is authored by a law firm, not by the regulator
  or by the AI assistant's training corpus. It is downstream of the
  primary instrument (it reads the instrument) but is not downstream
  of the AI-rendered claim or the regulator's press release.
  Satisfactorily independent for corroboration purposes.
```

### 2.5 Stage 4 — Adversarial read

The adversarial read is the stage most often skipped. The protocol forces the verifier to deliberately look for a reading of the claim — now already partly confirmed, partly corrected, partly retracted — under which the remaining confirmed sub-claims would still mislead the sponsor.

```
STAGE 4 — ADVERSARIAL READ
VL-05, stage opened 2026-12-13 12:48 UTC

Prompt to self (and to an AI assistant used only in this stage as a
devil's-advocate aide):

  "Assume everything in Stage 2 and Stage 3 is technically correct.
   Under what reading of the confirmed and corrected sub-claims
   would the sponsor still be misled when they act on this
   corroborated claim?"

Candidate adversarial readings explored:

  A1 — "Notification tier is less onerous than licensing tier" is
       true in form but may be misleading in substance: if the
       notification threshold catches a large share of Firm P's
       customer base, the operational lift is comparable to a
       re-papering exercise. The deliverable should surface the
       threshold number, not just the tier assignment.

  A2 — The two-tier scope is based on criteria A and B as of the
       instrument's publication. If Firm P's business activity
       changes (or is reclassified post-acquisition), it may enter
       the licensing tier retroactively. The deliverable should
       name this as a dependency in the acquisition thesis.

  A3 — The 180-day notification window runs from the effective
       date (2026-07-01). If the acquisition closes after that
       date, the acquirer inherits a partially-run notification
       clock. The deliverable should flag the timing dependency.

  A4 — The AI-rendered penalty figure [Y] USD, now retracted, may
       have been drawn from a draft version of the instrument
       that was revised before publication. The verifier should
       record the possibility that the figure existed at some
       point in the public record — if so, the rendering was not
       fabricated; it was stale. Either way the current
       deliverable must not cite [Y].

Adversarial-read findings to promote into the deliverable:

  - Notification threshold (A1) must be stated alongside the
    tier assignment.
  - Reclassification risk (A2) is a dependency to flag in the
    acquisition thesis.
  - 180-day clock timing (A3) is a deal-timing dependency.
  - Stale-figure note (A4) is held internally only; it does not
    enter the deliverable but is logged against the AI memo so
    the next commission knows to probe penalty figures harder.
```

### 2.6 The verdict

Every verification loop ends with a single verdict line, backed by the stage logs above. The verdict is the record the deliverable cites; the stages are the evidence.

```
VERDICT
VL-05, closed 2026-12-13 13:22 UTC

Verdict: CORRECTED (composite)

Breakdown:
  S1 — CONFIRMED  (REG-X-2026-NNN exists, primary-cited)
  S2 — CORRECTED  (two-tier regime; Firm P is in notification tier)
  S3 — CONFIRMED  (effective 2026-07-01)
  S4 — CONFIRMED  (Firm P in scope)
  S5 — CORRECTED  (no re-papering required; 180-day notification
                    window from effective date)
  S6 — RETRACTED  (penalty figure [Y] not in instrument)

Downstream action:
  - Rewrite the claim in the memo to reflect the notification-tier
    characterisation. The corrected claim is drafted below.
  - Remove penalty figure [Y] from the memo entirely.
  - Add the adversarial-read findings (A1, A2, A3) as explicit
    dependencies in the acquisition thesis.
  - Log the stale-figure note against the AI memo's citations
    (A4) for next-commission intake.

Corrected claim (replaces the AI-rendered claim):
  "Regulator X instrument REG-X-2026-NNN (effective 2026-07-01)
   establishes a two-tier scope. Under the facts in the current
   data room, Firm P falls within the notification tier, which
   requires notification of in-scope customer relationships
   within 180 days of the effective date — not a re-papering
   exercise. The regulator's scope criteria are summarised in
   Section 2 of the instrument and in [LF] practice note pages
   3–7. Reclassification risk and acquisition-timing dependencies
   are flagged separately."

Citations in the corrected claim:
  - Regulator X, Register of Instruments, REG-X-2026-NNN,
    Sections 1(2), 2(1)(c), and 2 generally, 2026-07-15,
    [URL to the official register entry].
  - [LF], practice note "[Title]", pages 3–7, 2026-08-22, [URL].
```

### 2.7 Decision rationale

Four design choices in this solution deserve explicit defence:

**Why atomic sub-claims.** A composite claim that is partly right and partly wrong gets paraphrased into "basically right" in the absence of sub-claim decomposition. Decomposing into S1–S6 forces each piece to carry its own verdict. The result here — three confirmed, two corrected, one retracted — is not the verdict a human would have given from a surface read.

**Why primary source is non-negotiable.** The AI memo cited secondary summaries, which omitted the two-tier structure in S2. Secondary summaries routinely drop structural detail that is load-bearing for a specific client. A verification loop that stops at the secondary is a verification loop that confirms the AI memo's mistake.

**Why "independent" is defined negatively.** "Independent" cannot be defined by vibe. If the second source cites the first (or is otherwise downstream of the first), their agreement is evidence of nothing new. Negative definition — "not downstream of the primary" — is the operative test.

**Why the adversarial read is mandatory even after a successful stage 3.** The claim was already corrected by the time stage 4 opened. Stage 4 still surfaced three dependencies (A1, A2, A3) that would have gone into the deliverable incorrectly without it, and one internal note (A4) that improves the next commission. Skipping stage 4 because the earlier stages went well is the exact behaviour the protocol exists to prevent.

---

## Implementation

The learner implements the loop on one of their own claims. The implementation is a sequence of files and a clock.

1. **Select the claim.** Write the selection note in §2.1's form: verbatim claim, stake statement, expected effort. One claim only.
2. **Open the verification-loop file.** `verification-loop-[id].md`. Opens with the selected claim and the stake statement. A fresh VL id per claim.
3. **Run Stage 1 — Framing.** Decompose into atomic sub-claims. If decomposition is not possible, verdict is `cannot-verify-in-scope` and the loop ends here.
4. **Run Stage 2 — Primary-source retrieval.** The human opens the primary source. AI suggestions are logged but the human reads the source. Each sub-claim gets a stage-2 status (`confirmed`, `corrected`, `retracted`, `cannot-verify-in-scope`).
5. **Run Stage 3 — Independent corroboration.** A named, non-downstream second source corroborates or contradicts. The independence check is written out.
6. **Run Stage 4 — Adversarial read.** Deliberately look for readings under which the now-corroborated claim still misleads. Promote findings as dependencies.
7. **Write the verdict.** One line (`confirmed`, `corrected`, `retracted`, `cannot-verify-in-scope`). Composite verdicts are allowed and mirror the sub-claim breakdown.
8. **Execute the downstream action.** Rewrite the claim, remove it, hold it back — whichever the verdict dictates. The rewrite is drafted in the loop file so a reviewer can see what text the loop produced.
9. **Log into the engagement's verification index.** `verification-index.md` lists every VL-id, its verdict, and its downstream action for fast reviewer scan.

A submission is ready when the engagement folder contains the loop file for the selected claim and an updated verification index that includes it.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **Exactly one claim is verified end-to-end.** More than one in a single loop file is a protocol violation; split into multiple VL files.
2. **The claim is verbatim from the source memo.** No rewording between the memo and the Stage 1 restatement. The restatement into sub-claims is additive, not substitutive.
3. **Stake statement names what breaks.** Vague stake ("important for the deliverable") is a fail; specific stake ("the build/buy/partner recommendation flips on S3") is a pass.
4. **Every sub-claim has a Stage 2 status.** No unaddressed sub-claims. A `cannot-verify-in-scope` at the sub-claim level is allowed and must name why.
5. **Primary source is primary.** A press release describing a regulation is not primary; the regulation is. A news article citing a filing is not primary; the filing is.
6. **Independent source is not downstream.** The independence check is written out; "because it cites different URLs" is not an independence argument.
7. **Adversarial read is present.** At least one adversarial reading is explored even when stages 2 and 3 confirm. A loop with no stage 4 is incomplete.
8. **Verdict matches the stage breakdown.** A `confirmed` verdict with any sub-claim `retracted` is inconsistent. A composite verdict names its components.
9. **Downstream action is executed, not just named.** The rewritten claim is in the loop file; the removed claim is confirmed removed; the held-back claim is in the hold-back log.
10. **Verification index is updated.** Someone reading the engagement's index can find the VL-id and its verdict without opening the loop file.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 14+/20 with no single zero in dimensions 2, 4, 5, or 8.

| # | Dimension | 0 = absent | 1 = present but shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Claim selection** | Low-stake claim picked | Reasonable claim, stake not spelled out | High-stake claim, stake statement names what breaks |
| 2 | **Atomic decomposition** | Composite claim verified as a block | Partial decomposition | Each atomic sub-claim individually falsifiable |
| 3 | **Primary-source identification** | Secondary treated as primary | Primary located but not opened | Primary opened, cited with section/page, read against the claim |
| 4 | **Primary-source verdicts** | Sub-claim verdicts missing | Some sub-claims unaddressed | Every sub-claim has a Stage 2 verdict |
| 5 | **Independence of second source** | Second source is downstream of primary | Independence asserted, not checked | Independence check written out, passes a negative-definition test |
| 6 | **Adversarial read quality** | Skipped | Present but perfunctory | Multiple adversarial readings explored; findings promoted as dependencies |
| 7 | **Verdict consistency** | Verdict contradicts the sub-claim breakdown | Verdict partially aligned | Verdict (composite if needed) matches the breakdown exactly |
| 8 | **Downstream action executed** | Action named, not done | Partially done | Rewrite drafted in the loop file; removal / hold-back confirmed |
| 9 | **Verification index updated** | No entry | Entry present but missing verdict | Entry present with verdict and downstream pointer |
| 10 | **Reviewer round-trip** | Reviewer cannot audit the verdict | Reviewer can audit with effort | Reviewer can audit each sub-claim from the loop file alone |

Score template:

```
Claim selection                /2
Atomic decomposition           /2
Primary-source identification  /2
Primary-source verdicts        /2
Independence of second source  /2
Adversarial read quality       /2
Verdict consistency            /2
Downstream action executed     /2
Verification index updated     /2
Reviewer round-trip            /2
                              ────
Total                         /20
```

---

## 5. Common mistakes

- **Running the loop on the AI's most-confident claim.** Confidence is a model artifact, not a correctness signal. Pick the claim whose failure costs the most, not the one that reads most fluently.
- **Treating a press release as primary.** The press release paraphrases the instrument. Open the instrument.
- **Conflating "two sources agreed" with "corroborated."** If the second source cites the first, their agreement is tautological. Independence test is required.
- **Skipping Stage 4 when Stages 2 and 3 confirm.** The adversarial read is where the sponsor's actual misreading risk is surfaced. The protocol's value is its mandatory nature.
- **Issuing a single-line verdict on a composite claim.** "Confirmed" on a six-sub-claim composite hides the failures. Composite verdicts are allowed and preferred for composite claims.
- **Naming a downstream action without doing it.** "To be rewritten" is not a rewrite. The rewrite goes in the loop file so a reviewer can see it.
- **Letting `cannot-verify-in-scope` silently keep a claim in the memo.** The whole point of the verdict is to hold the claim back. `cannot-verify-in-scope` without a hold-back is indistinguishable from `confirmed`.
- **Using the AI assistant in Stage 2.** The AI can suggest sources; the human retrieves them. An AI summarising the primary source is a secondary source wearing primary-source clothing.
- **Using the same AI assistant in Stage 3 as in the original memo.** The independence failure is obvious: the assistant's priors are shared across chats. Stage 3 wants a non-model source.
- **Logging the loop without updating the index.** A reviewer scanning the engagement needs the index. A loop that is not indexed does not exist from the reviewer's point of view.
- **Burning the loop on a claim that cannot be falsified.** Stage 1 should catch non-falsifiable claims and close the loop at `cannot-verify-in-scope`. A learner who runs stages 2–4 on an unfalsifiable claim has wasted the effort and produced a confident-looking verdict that is meaningless.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0)** — `MANAGE-2.3` (routing uncertainty to humans) and `MEASURE-2.11` (evaluating trustworthiness of AI-generated content via independent means). The verification loop is the engagement-level instantiation of both. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — `ML09: Output Integrity Attack` names the class of risks where plausible AI output misleads downstream consumers; per-claim verification loops reduce the probability that a single bad claim survives into a deliverable. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — `AML.T0051: LLM Prompt Injection` covers the vector by which a maliciously crafted retrieved document steers an assistant's output; Stage 3's non-downstream second source is the operative mitigation at the engagement layer. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- The actual claim being verified and the source memo it came from.
- The actual primary source (regulator register entry, filing, peer-reviewed paper, transcript).
- The actual independent source used in Stage 3, with the independence check applied against the specific engagement's source landscape.
- The downstream action as actually executed in the engagement's deliverable.

The verification-loop protocol borrows from investigative journalism, legal-practice fact-checking, and audit-evidence hierarchies. This solution does not cite a specific paginated edition of those canons to avoid misattribution; the technique as described is standard across published verification-methods primers and the learner is expected to cross-reference whatever source their practice uses.
