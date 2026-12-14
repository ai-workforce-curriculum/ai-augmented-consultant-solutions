# Exercise 01 — Commission Two AI Research Assistants and Triangulate — Solution

> Reference solution for `mod-103-ai-augmented-research-and-competitive-intelligence/exercise-01-commission-two-ai-research-assistants-and-triangulate`.
>
> This is a **design exercise with an implementation stub**. The learner's deliverable is a research brief, two AI-generated research memos from two distinct assistants, and a reconciliation note that marks every factual claim as `agreed`, `divergent`, or `single-source`. Grade on the honesty and completeness of the reconciliation table, not on which assistant wrote the better prose.

---

## 1. Solution overview

A single AI research assistant answering a desktop-research question is **one witness, no cross-examination**. The failure mode is specific and well-documented: confabulated citations, out-of-date figures, misattributed quotes, and plausible-sounding synthesis that collapses on contact with the primary source. Running the same question through a second, independently-backed assistant does not eliminate the failure, but it changes its shape — the two outputs now **disagree in places**, and the disagreements are exactly the places that need human verification.

This exercise teaches the **commission-and-triangulate** pattern:

1. **Commission a research brief, not a prompt.** The brief is written by the human, is tool-agnostic, and specifies what is in scope, what is out of scope, what evidence standards count, and what the deliverable must contain. The brief is handed verbatim to each assistant.
2. **Run the brief through two assistants with different retrieval substrates.** The two must differ on something load-bearing: the model family, the retrieval corpus, the web-search backend, or the citation-grounding mechanism. Two chat windows against the same model with the same tools is *not* triangulation — it is autocorrelation.
3. **Produce a reconciliation table that is the submission.** The reconciliation table — not either memo on its own — is what a reviewer reads. Every atomic factual claim is tagged `agreed`, `divergent`, or `single-source`, and divergent claims are escalated to the verification loop (exercise-02).

The pattern is a direct instantiation of the **NIST AI Risk Management Framework**'s `MEASURE-2.5` guidance on validating AI-generated information against independent sources before acting on it, and `MANAGE-2.3` on routing uncertainty to humans for resolution. It is also a mitigation against **OWASP ML Top 10 ML09 — Output Integrity Attack** (an attacker-controlled retrieval source producing plausible but false claims) and against **MITRE ATLAS AML.T0051 — LLM Prompt Injection** vectors reaching the research pipeline through poisoned web pages.

A single-assistant workflow cannot distinguish "the model is confident" from "the model is correct." The two-assistant workflow cannot either, at the single-memo level — but the **joint output** does: a claim both assistants make independently is more defensible than a claim either makes alone, and a claim they make differently is a red flag the human can see without reading a single primary source.

---

## 2. Worked answer

### 2.1 The research brief (human-written, tool-agnostic)

The brief is the artifact that disciplines the commission. It is handed verbatim to each assistant; no assistant-specific rewording is allowed, because any rewording introduces an uncontrolled variable into the comparison. The worked example below is written for a representative engagement question. The learner substitutes their own.

```
RESEARCH BRIEF — MR-2026-Q4-001 (verbatim to both assistants)

SPONSOR
  [Client]'s head of corporate development, preparing for a Q4 2026
  strategy review on whether to acquire, build, or partner a presence
  in [adjacent market segment X].

RESEARCH QUESTION
  What is the public record on [segment X] as of the briefing date:
  which named firms are active, how is the segment currently sized by
  third-party analysts, and what regulatory developments between
  [start date] and [end date] have materially shifted the landscape?

SCOPE
  IN — publicly filed regulatory submissions, company 10-K / 10-Q /
       equivalents, named analyst reports whose author and publisher
       are citable, peer-reviewed literature, statements from named
       executives at public events (transcripts preferred), named
       government or standards-body publications.
  OUT — internal memos, private analyst subscriptions you cannot
        cite publicly, unnamed "industry sources," social-media
        posts without a named author, and any claim whose citation
        would be a bare URL with no publisher or date.

EVIDENCE STANDARDS
  Every atomic factual claim (named firm, market size, regulatory
  change, dated event, quoted statement) must carry an inline citation
  in the form: (Publisher, Title, Section/Page, Date, URL). Claims you
  cannot cite to this standard are marked `[unsourced-claim]` and may
  appear in the memo only inside a clearly labelled "Unsourced" section
  at the end. Do not promote `[unsourced-claim]` material into the body.

DELIVERABLE
  A single memo, 1,500–2,500 words, with these sections, in this order:

    1. Named firms active in [segment X] (table: firm, segment role,
       primary citation).
    2. Market sizing (table: analyst, methodology one-liner, number,
       currency, period, citation).
    3. Regulatory developments between [start date] and [end date]
       (table: jurisdiction, instrument, date, effect in one line,
       citation).
    4. Material shifts in the competitive structure since [prior
       review date] (narrative; cited).
    5. Unsourced material (segregated, labelled).
    6. Open questions the sponsor should have (bullet list).

PROHIBITIONS
  - Do not invent analyst names, report titles, publication dates,
    URLs, or quoted statements. Fabrication is the primary failure
    mode this brief is written to prevent.
  - Do not use "according to industry sources" or similar unattributed
    framing. Either cite or mark `[unsourced-claim]`.
  - Do not round or restate market-sizing numbers. Report them as the
    analyst reported them, with currency and period intact.
  - Do not editorialise the regulatory section. The sponsor will form
    their own view.

OUT-OF-DATE HANDLING
  If your knowledge cutoff precedes [end date], say so explicitly in
  a dated note at the top of the memo and mark any post-cutoff claim
  `[past-cutoff]`. Do not infer post-cutoff state from pre-cutoff
  trajectory.
```

Five features of this brief are load-bearing and every learner brief should preserve them:

- **Explicit `[unsourced-claim]` and `[past-cutoff]` tags.** These are the escape valves that prevent the model from fabricating to fill a gap. If the brief has no escape valve, the model will hallucinate.
- **A prescribed memo structure.** Two memos with different section orderings cannot be reconciled line-by-line. The prescribed structure aligns the memos for the reconciliation table in §2.3.
- **An atomic-claim definition.** "Named firm, market size, regulatory change, dated event, quoted statement" is the unit of reconciliation. Without this, a learner will try to compare paragraphs, which is not comparable.
- **A citation format.** `(Publisher, Title, Section/Page, Date, URL)` is far stricter than a bare URL. Bare URLs make fabricated citations hard to catch; publisher + title + date makes them obvious.
- **An out-of-date disclosure.** The model does not always know when it does not know. An explicit "declare your cutoff" clause surfaces staleness the memo would otherwise paper over.

The brief is saved as `brief-MR-2026-Q4-001.md` and version-controlled before either assistant is run. A brief that is edited after one assistant has produced output but before the second produces output invalidates the comparison.

### 2.2 Choosing the two assistants

The two assistants must differ on at least one of these axes. Learners who run the same prompt in two tabs of the same tool have *not* triangulated.

| Axis of difference | Why it matters | Example pairing |
|---|---|---|
| Model family | Different training data mixtures, different post-training objectives, different confabulation patterns | A frontier general-purpose assistant vs. a different-vendor frontier assistant |
| Retrieval corpus | A memo backed by live web search can catch post-cutoff facts a parametric-only memo cannot; a memo backed by a curated corpus can catch primary-source citations a general web search cannot | Web-search-grounded assistant vs. a curated research-database assistant |
| Grounding mechanism | Citation-grounded assistants (every claim tied to a retrieved document) fail differently from synthesis-grounded assistants (claims produced from model prior + retrieval, citations attached post-hoc) | Retrieval-augmented tool with inline citations vs. synthesis-first tool |
| Access scope | Whether the assistant can see paywalled sources, government databases, or firm-specific subscriptions materially changes what it can cite | Public-web assistant vs. one with a licensed regulatory database |

The learner records the pairing in a `commission-note.md`, with model identifiers, retrieval configurations, dates of run, and any tool-specific settings (temperature, search depth, language). This note is part of the submission because reproducibility matters when a reconciliation surfaces a divergence that needs re-running.

For the worked example, the pairing is:

- **Assistant α** — a web-search-grounded general-purpose assistant with citation requirement enabled, English-language search, run 2026-12-13 10:14 UTC.
- **Assistant β** — a different-vendor assistant with retrieval against a curated research-database corpus (regulatory filings, named analyst reports), run 2026-12-13 10:22 UTC.

### 2.3 Running the brief and capturing raw outputs

Both assistants receive the brief verbatim, no system-prompt modifications, no "please be thorough" additions. The outputs are saved unedited as `memo-alpha-raw.md` and `memo-beta-raw.md`. These raw files are the provenance artifacts and never overwritten.

A representative slice of the two outputs, abbreviated to make the reconciliation step legible:

**Assistant α — extracts from Section 1 (Named firms)**

```
| Firm           | Segment role                          | Citation                                                  |
|----------------|---------------------------------------|-----------------------------------------------------------|
| [Firm P]       | Incumbent platform operator           | (Firm P, Form 10-K FY2025, Item 1, 2026-03-11, URL-α-1)    |
| [Firm Q]       | Vertical-specialist entrant (2024)    | (Firm Q, S-1 Amendment #3, "Business", 2024-09-02, URL-α-2)|
| [Firm R]       | Infrastructure layer, not a direct    | (Firm R, investor-day transcript, 2025-11-14, URL-α-3)    |
|                |   competitor at the application tier  |                                                           |
| [Firm S]       | Non-US entrant, EU-regulated          | [unsourced-claim]                                          |
```

**Assistant β — extracts from Section 1 (Named firms)**

```
| Firm           | Segment role                           | Citation                                                 |
|----------------|----------------------------------------|----------------------------------------------------------|
| [Firm P]       | Incumbent platform operator            | (Firm P, Form 10-K FY2025, Item 1 and Item 7, 2026-03-11,|
|                |                                        |  URL-β-1)                                                 |
| [Firm Q]       | Vertical-specialist entrant (2023)     | (Firm Q, S-1 Amendment #2, Business, 2023-12-19, URL-β-2)|
| [Firm T]       | Partnership-only presence via JV with  | (JV disclosure in Firm T 20-F, Note 7, 2026-04-30,       |
|                |   Firm P                               |  URL-β-3)                                                 |
| [Firm R]       | Not in scope — upstream supplier       | — (deliberately excluded under scope rules)              |
```

Two patterns are immediately visible in these extracts and will be visible in any paired run:

- **Firm P appears in both memos with the same filing, same section, same date.** This is a candidate `agreed` claim.
- **Firm Q appears in both memos but with a different S-1 amendment number and a different year of listing (2024 vs 2023).** This is a candidate `divergent` claim — the exact kind the reconciliation surfaces for verification.
- **Firm R is included in α and deliberately excluded by β; Firm T appears in β only; Firm S appears in α only and is `[unsourced-claim]`.** These are `single-source` claims — the triangulation cannot discharge them, and each goes into the exercise-02 verification loop or is dropped from the memo.

### 2.4 The reconciliation table (the submission)

This is the artifact that a reviewer reads. Every atomic claim from either memo is a row; every row carries an explicit status. The worked example below uses the firm-level claims from §2.3 and adds illustrative rows from the market-sizing and regulatory sections.

```
RECONCILIATION — MR-2026-Q4-001
Produced: 2026-12-13 10:48 UTC
Memos: memo-alpha-raw.md, memo-beta-raw.md

STATUS LEGEND
  agreed       — both assistants made the same atomic claim with
                 compatible citations. Ready to promote into the
                 consolidated memo subject to spot-check sampling.
  divergent    — both assistants addressed the same claim but gave
                 materially different values, citations, or framing.
                 Must be escalated to the exercise-02 verification
                 loop before entering the consolidated memo.
  single-α     — only Assistant α made the claim; Assistant β was
                 either silent or explicitly out-of-scope.
  single-β     — only Assistant β made the claim; Assistant α was
                 either silent or explicitly out-of-scope.
  dropped      — neither assistant could cite it to the brief's
                 citation standard; `[unsourced-claim]` on one side,
                 silence on the other.

NAMED FIRMS
  1. Firm P is the incumbent platform operator.                 agreed
     Both cite Firm P FY2025 10-K; β additionally cites Item 7.
  2. Firm Q is a vertical-specialist entrant.                   divergent
     α says "2024, S-1 Amendment #3"; β says "2023, S-1 #2."
     Escalated to verification loop VL-02 (exercise-02 workflow).
  3. Firm R, infrastructure layer.                              single-α
     β excluded under scope. Decision: ask sponsor whether
     upstream suppliers are in scope; if yes, re-run β with
     expanded scope; if no, drop from consolidated memo.
  4. Firm S, non-US EU-regulated entrant.                       dropped
     α `[unsourced-claim]`, β silent. Not promotable.
  5. Firm T, JV presence with Firm P.                           single-β
     α silent. Escalated to verification loop VL-03.

MARKET SIZING
  6. Segment TAM 2025 = [X-α] USD per Analyst A, baseline        agreed
     scenario, published 2026-05-02. Both cite the same report,
     same scenario, same period.
  7. Segment TAM 2025 = [Y-α] USD per Analyst A, aggressive      divergent
     scenario. α reports the aggressive-scenario number; β
     reports only the baseline. Divergence is a selection
     difference, not a factual conflict — logged as such.
  8. Segment CAGR 2025–2028 = [Z-α]% per Analyst B.              single-α
     β retrieval did not include Analyst B's archive.
     Escalated to VL-04.

REGULATORY DEVELOPMENTS
  9. [Jurisdiction-1] [Instrument-1] effective 2026-07-01,       agreed
     effect: new licensing regime for segment participants.
     Both cite the government register entry.
 10. [Jurisdiction-2] draft rule 2026-09, effect: data-residency agreed
     requirement for cross-border segment activity.
 11. [Jurisdiction-3] enforcement action against Firm P,         divergent
     2026-08. α frames as a settled matter with a stated fine;
     β frames as pending with no fine yet disclosed. Dates
     differ. Escalated to VL-05.
 12. [Jurisdiction-4] industry self-regulatory code of conduct   single-β
     adopted 2026-11. α past knowledge cutoff; β retrieval
     found it. Not divergent — α explicitly marked `[past-cutoff]`.
     Promoted into the consolidated memo with a note that it
     rests on single-source retrieval.

COUNTS
  agreed:       3 of 12 atomic claims
  divergent:    4 of 12 (routed to verification loop)
  single-α:     2 of 12
  single-β:     2 of 12
  dropped:      1 of 12

CONSOLIDATED-MEMO RULE
  Agreed claims promote with inline citations from both assistants.
  Divergent claims are held back until the verification loop
  resolves them. Single-source claims may promote if the source is
  primary and the brief's scope allows the single-source nature to
  be disclosed; otherwise they are deferred to a follow-up round.
  Dropped claims do not appear in the consolidated memo.
```

The single number that matters most in this table is the **agreed rate**. For this worked example, it is 3/12 = 25%. That number is the headline. A high agreed rate means the two assistants are either seeing the same primary sources (good) or sharing a confabulation substrate (bad, and the reason the citations are spot-checked below). A low agreed rate means the two assistants looked at different corners of the source landscape and the consolidated memo depends heavily on the human's follow-up work. Both failure modes are visible in a way the single-assistant workflow cannot surface.

### 2.5 Spot-check sampling against primary sources

Even `agreed` claims are not automatically trustworthy. Two assistants backed by overlapping retrieval corpora can agree on a confabulated citation (both found the same incorrect secondary article citing a non-existent primary source; both inherited the same stale training-data artifact). The reconciliation therefore has a sampling rule:

- **Sample floor:** verify at least 3 `agreed` claims against primary sources, drawn by category (one named-firm, one market-sizing, one regulatory). Pick the claims most load-bearing for the consolidated memo.
- **Sampling expands under conflict:** if any sampled `agreed` claim fails primary-source verification, double the sample for that category. If two fail, treat all `agreed` claims in that category as `divergent` and route the full set to the verification loop.
- **Document the sampling.** The sample, the verification outcome, and any sample expansion are logged in `spot-check-log.md` alongside the reconciliation.

This rule is the bridge to exercise-02: a failed spot check promotes an `agreed` claim into exercise-02's verification loop. The two exercises compose; neither replaces the other.

### 2.6 Decision rationale

Four design choices in this solution deserve explicit defence:

**Why the brief is handed verbatim.** Rewording the brief for each assistant introduces an uncontrolled variable; a divergence then cannot be attributed to the assistants rather than to the differing briefs. The brief is the comparison's control; it stays literal.

**Why the memo structure is prescribed.** Reconciliation is a row-level activity on atomic claims. If the two memos arrange their claims differently, the reviewer spends more time aligning the memos than reconciling them. Prescribing section order, tables, and citation format is the preparation that makes reconciliation possible.

**Why `single-source` is a status and not a drop.** Different retrieval substrates will *correctly* surface different facts. A single-β claim may be the only one grounded in a database α cannot see; treating it as a drop would lose information the triangulation is specifically trying to surface. The status forces a routing decision (promote with disclosure, run the verification loop, or defer) rather than silently absorbing the asymmetry.

**Why `dropped` is a status and not silence.** A claim that was in one memo as `[unsourced-claim]` and absent from the other has still been seen; silently discarding it loses the record that it was considered and rejected. The dropped log is the paper trail a reviewer uses to understand why a plausible-sounding claim did not reach the consolidated memo.

---

## Implementation

The learner applies the pattern to their own research question. The implementation is a sequence of discrete steps and files, deliberately separated so a reviewer can audit each.

1. **Write the brief by hand.** No AI assist. Include the five load-bearing features (unsourced/past-cutoff tags, prescribed structure, atomic-claim definition, citation format, out-of-date disclosure). Save as `brief-[id].md`.
2. **Pick two assistants on different axes.** Record identifiers, versions, retrieval configs, and run times in `commission-note.md`. A pairing that shares model family and retrieval substrate is rejected.
3. **Run the brief verbatim through each assistant.** Save outputs as `memo-alpha-raw.md` and `memo-beta-raw.md`. Do not edit the raw outputs during reconciliation.
4. **Extract atomic claims.** Each atomic claim becomes a row; atomic claims are named-firm statements, market-sizing numbers, dated regulatory events, quoted statements. Paragraphs are not atomic.
5. **Build the reconciliation table.** Every row gets a status (`agreed`, `divergent`, `single-α`, `single-β`, `dropped`). Every `divergent` and `single-source` row carries a routing decision.
6. **Spot-check `agreed` claims against primary sources.** Minimum three; expand under conflict per §2.5's sampling rule. Log in `spot-check-log.md`.
7. **Route divergences to verification loops.** Each divergent row gets a verification-loop ID (`VL-xx`) that will be executed under the exercise-02 workflow.
8. **Produce the consolidated memo.** Only `agreed` (post-spot-check) and resolved divergences and promoted single-source claims enter. Everything else is held back.
9. **Compute the agreed rate.** Report it at the top of the submission. This is the number a reviewer should see first.

A submission is ready when the engagement folder contains: `brief-[id].md`, `commission-note.md`, `memo-alpha-raw.md`, `memo-beta-raw.md`, `reconciliation.md` (the main artifact), `spot-check-log.md`, and the consolidated memo.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **Brief is verbatim across both runs.** Identical text; no assistant-specific rewording. A diff of the two prompts must return no changes beyond the model-specific system-prompt wrappers the tool itself adds.
2. **Two assistants differ on a load-bearing axis.** The `commission-note.md` names which axis (model family, retrieval corpus, grounding mechanism, access scope). Two runs of the same tool is a fail.
3. **Raw memos are preserved.** `memo-alpha-raw.md` and `memo-beta-raw.md` are present and unedited. Only the reconciliation and consolidated memo are reformatted.
4. **Atomic claims are extracted, not paragraphs.** The reconciliation's unit of analysis is an atomic claim. A learner comparing paragraphs has not done the exercise.
5. **Every row has a status.** No un-tagged rows. `agreed`, `divergent`, `single-α`, `single-β`, `dropped` are the only allowed values.
6. **Divergent and single-source rows have routing decisions.** A `divergent` row without a verification-loop ID is incomplete.
7. **Spot-check log is present.** Minimum three primary-source verifications on `agreed` claims; sample expansion under conflict documented.
8. **Agreed rate is reported.** The headline number appears at the top of the reconciliation. "80%+ agreed with no spot checks" is suspect; "20% agreed with four divergences routed" is a healthy posture.
9. **Consolidated memo contains only resolvable claims.** No `[unsourced-claim]` in the body of the consolidated memo; unresolved divergences are held back.
10. **Past-cutoff handling is honest.** If one assistant was past-cutoff for a claim, the reconciliation records it as such; it is not silently promoted via the other assistant.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 14+/22 with no single zero in dimensions 1, 3, 5, or 7.

| # | Dimension | 0 = absent | 1 = present but shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Brief discipline** | Freeform question, no scope or citation rules | Brief has scope but no citation standard | All five load-bearing features (unsourced/past-cutoff tags, structure, atomic-claim definition, citation format, cutoff disclosure) |
| 2 | **Assistant pairing** | Same tool twice | Different tools but same substrate | Different model family AND different retrieval/grounding, documented in commission-note |
| 3 | **Raw-output preservation** | Raw memos edited before reconciliation | Raw memos present, lightly reformatted | Raw memos preserved unedited; diff against the submitted memos is trivially empty |
| 4 | **Atomic-claim extraction** | Compares paragraphs | Compares sections | Each row is an atomic claim traceable to a source |
| 5 | **Reconciliation completeness** | Only agreed claims shown | All claims shown, mixed tagging | Every claim tagged `agreed`/`divergent`/`single-α`/`single-β`/`dropped` |
| 6 | **Routing of divergences** | Divergences noted, not routed | Some divergences routed | Every divergent and single-source row has a routing decision (VL-id, deferral, drop reason) |
| 7 | **Spot-check sampling** | None | One or two spot checks | At least three primary-source spot checks across categories, expansion rule applied under conflict |
| 8 | **Agreed-rate reporting** | Not reported | Reported but not contextualised | Reported with interpretation (low agreed rate explained, high agreed rate challenged with spot checks) |
| 9 | **Past-cutoff honesty** | One assistant's cutoff silently papered over | Cutoff noted inconsistently | Every past-cutoff claim marked and handled by rule |
| 10 | **Consolidated-memo gatekeeping** | `[unsourced-claim]` material in body | Some unresolved divergences promoted | Only resolved or disclosed claims in the body; held-back log is complete |
| 11 | **Reviewer round-trip** | Reviewer cannot tell which assistant said what | Reviewer can tell with effort | Reviewer can trace every claim back to assistant α, β, or both, via the reconciliation |

Score template:

```
Brief discipline                   /2
Assistant pairing                  /2
Raw-output preservation            /2
Atomic-claim extraction            /2
Reconciliation completeness        /2
Routing of divergences             /2
Spot-check sampling                /2
Agreed-rate reporting              /2
Past-cutoff honesty                /2
Consolidated-memo gatekeeping      /2
Reviewer round-trip                /2
                                  ────
Total                             /22
```

---

## 5. Common mistakes

- **Running the same tool twice.** Two chat windows of the same model against the same tools is autocorrelation, not triangulation. Verify the assistants differ on a load-bearing axis.
- **Rewording the brief per assistant.** Introduces an uncontrolled variable; divergences then cannot be attributed. Keep the brief literal.
- **Comparing paragraphs instead of atomic claims.** Paragraphs are not reconcilable. Extract named firms, dated events, cited numbers, quoted statements.
- **Treating `agreed` as "verified."** Two assistants backed by overlapping retrieval corpora can agree on a confabulated citation. Spot checks on `agreed` claims are required.
- **Silently dropping `single-source` claims.** Different retrieval substrates will *correctly* see different facts. A dropped single-source claim loses information the triangulation is meant to surface.
- **Promoting `[unsourced-claim]` material into the consolidated memo body.** The whole point of the status is to keep uncited material out of the body. The exception is an "Unsourced" labelled section at the end — not a merge into the body.
- **Ignoring past-cutoff disclosures.** An assistant that is past-cutoff for a claim does not vote; silently taking the other assistant's claim as confirmed is a failure of the triangulation discipline.
- **Overweighting the assistant whose prose is better.** Fluency is not evidence. The reconciliation is claim-level; the prose quality of a memo does not change the status of its claims.
- **Not recording run metadata.** `commission-note.md` with model identifiers, retrieval configs, and run times is part of the submission. Without it, a divergence cannot be re-run.
- **Reporting an agreed rate without spot-checking.** A high agreed rate is suspicious absent spot checks; a low agreed rate is healthy if the divergences are routed. The number without the discipline is misleading.
- **Letting the model generate the reconciliation.** The reconciliation is the human-owned artifact; a third assistant that "reconciles" the first two is adding another confabulation layer rather than resolving the first one.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0)** — `MEASURE-2.5` on validating AI outputs against independent sources before reliance; `MANAGE-2.3` on routing uncertainty to humans. The commission-and-triangulate pattern is the engagement-level instantiation of both. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — `ML09: Output Integrity Attack` names the risk that a retrieval source produces plausible but incorrect outputs. Two-assistant triangulation reduces the probability that a single poisoned source is accepted without challenge. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — `AML.T0051: LLM Prompt Injection` covers the vector by which a maliciously crafted retrieved document steers an assistant's output. Divergent outputs across two assistants with different retrieval substrates reduce (though do not eliminate) the chance the same injection succeeds against both. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- The engagement's research question, sponsor context, scope, and decision timeline.
- The two concrete assistants actually used, with model identifiers, retrieval configurations, and run times.
- The primary sources used in spot-check sampling, and the sampling outcomes.
- The verification-loop (`VL-xx`) workflows for each divergent row — those are executed under exercise-02.

The commission-and-triangulate pattern is a direct application of classical multi-source triangulation from investigative research and qualitative methods. This solution does not cite a specific paginated edition of that literature to avoid misattribution; the technique as described is standard across published research-methods primers and the learner is expected to cross-reference whatever methodology canon their firm uses.
