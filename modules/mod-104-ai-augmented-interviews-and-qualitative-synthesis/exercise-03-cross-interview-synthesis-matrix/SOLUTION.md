# Exercise 03 — Cross-Interview Synthesis Matrix — Solution

> Reference solution for `mod-104-ai-augmented-interviews-and-qualitative-synthesis/exercise-03-cross-interview-synthesis-matrix`.
>
> This is a **design exercise with an implementation stub.** The learner's deliverable is a cross-interview matrix in workpaper form (rows = themes, columns = interviews, cells = {empty | verbatim-quote-with-timestamp | paraphrase | disconfirm}), a patch log recording what Shape F proposed when a new interview was added, and a one-page synthesis memo. Grade on cell-by-cell traceability and preservation-of-divergence, not on how many "strong" rows survive.

---

## 1. Solution overview

A per-interview coded summary (Exercise 02) survives on the discipline of verbatim-verified quotes against one transcript. A cross-interview matrix has to extend that discipline across three to five transcripts and keep it legible to an engagement partner who will walk the matrix cell-by-cell. The failure mode at the cross-interview scale is not confabulated quotes — those are already caught at the per-interview step. The failure modes here are more structural:

- **Merged across interviews** — a theme description stitches a quote from interview A with a quote from interview B and synthesises a compound claim neither interview supports on its own.
- **Framework-smuggled at the corpus level** — the Shape B-corpus pass collapses distinct interviewee vocabularies ("we're drowning in Excel" + "nobody has time for another training" + "the data wasn't the data the business ran on") into a corpus-level label ("organisational readiness") that no single interviewee used.
- **Single-anchor inflation** — a theme claimed as cross-interview when only one interview actually bears it when cells are checked. The model's prose implies corroboration that the quotes do not provide.
- **Sentiment averaged** — three stakeholders disagree on a theme; the model produces a mean sentiment ("mixed") that smooths real divergence into an unactionable label.
- **Model-assigned strength labels** — a Shape B-corpus pass proposes `strong / moderate / weak`. Those labels are the consultant's call because only the consultant has the corpus-level mental model (hypothesis status, prior-interview trail, engagement time horizon). Taking the model's strength label at face value is the specific move this exercise exists to prevent.
- **Divergence collapsed to consensus** — when two stakeholders disagree, the easy write-up is the one that averages them into a bland middle. The exercise's rule is that divergence is its own cell state and sometimes its own finding.

This exercise teaches the **synthesis-under-supervision** pattern:

1. **Catalogue the bundle.** Interviews are rows in a header table — ID, role, date, sub-branch pressure-tested. The header disciplines what counts as a column in the matrix.
2. **Shape B-corpus widens; the consultant populates cells.** The model proposes cross-interview themes and candidate anchors. The consultant walks back to each per-interview summary and the underlying transcript to populate the actual cells.
3. **Preserve divergence as a cell state, not a conflict to resolve.** A `disconfirm` cell is as informative as a supporting-quote cell — often more so. The row carries both.
4. **Strength is consultant-owned.** The model does not set `strong / moderate / weak / single-anchor`; the consultant does, after the cell populations are walked.
5. **Simulate the patch move.** A new interview is added via Shape F; the patch is audited against the same failure modes and applied by hand. Patch provenance is preserved.
6. **Draft finding sentences only for `strong` and `moderate` rows.** Single-anchor rows are leads; they do not become findings in the client-facing deliverable yet.

The pattern maps to external guidance as:

- **NIST AI Risk Management Framework** — `MEASURE-2.5` on validating AI-generated artifacts against independent reference material (the per-interview summaries, each already verbatim-verified against a transcript); `MANAGE-2.3` on routing uncertainty — in particular, divergence between stakeholders — to human judgement rather than collapsing it into a model-generated consensus. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — `ML09: Output Integrity Attack` names the generic risk that an AI output reads plausible but misrepresents its supporting evidence. The cell-by-cell walk is the engagement-level mitigation at the corpus-synthesis step.
- **MITRE ATLAS** — `AML.T0051: LLM Prompt Injection` covers the vector by which content in a bundled corpus (an interview that was itself produced by a different team with a different agenda; a coded summary with embedded instructions) steers the corpus-level theme set. The constraint that every cell traces back to a specific interview's verified anchor quote blocks the vector at the theme-promotion step.

The matrix is a workpaper, not an exhibit. It is where a partner audits the engagement's claims. The synthesis memo on top of it is the engagement-team briefing document, not the client-facing deliverable.

---

## 2. Worked answer

The worked example below operates against a bundle of four synthetic interviews drawn from the same engagement as Exercise 02. Labels like `[Client]`, `[Sub-Function]`, `[Function Y]` are deliberate placeholders; a learner's bundle would substitute real (or clearly-marked synthetic) summaries. Everything that follows shows the shape of the artifact, not a template for the content.

### 2.1 Bundle catalogue — header table at the top of `matrix.md`

```
# Cross-interview synthesis matrix — MR-2026-Q4
# Engagement: AI-assisted [Sub-Function] at [Client]
# Matrix version: v2, 2026-12-20 10:00 UTC (post-patch)
# Coded summaries bundled: 4 (I-002, I-003, I-004, I-006)
# Patch simulated: I-005 added via Shape F run
#                  patches/shape-f-i005-2026-12-20-0845.md

## Interview catalogue (column headers)

| ID    | Role (non-attributed)     | Date       | Sub-branch pressure-tested                                   | Charter-relevance |
|-------|---------------------------|------------|--------------------------------------------------------------|-------------------|
| I-002 | Head of Analytics         | 2026-12-11 | Branch 2 (data readiness and governance); cross-cutting      | High              |
| I-003 | Chief Data Officer        | 2026-12-13 | Branch 2 sub-1 (data ownership) and sub-3 (governance)       | High              |
| I-004 | Head of [Function Y]      | 2026-12-18 | Branch 2 sub-1 and sub-3 from [Function Y] side              | High              |
| I-005 | Supply-chain operations   | 2026-12-19 | Branch 2 sub-1 cross-functional; adds Branch 3 (change mgmt) | High              |
|       | (added via Shape F patch) |            |                                                              |                   |
| I-006 | Lead merchandising analyst | 2026-12-16 | Branch 2 sub-1 at the IC level; Branch 3 cross-cutting       | Moderate          |

Every entry is traceable to a verified coded summary in summaries/{id}-summary.md.
I-005 was held out of the initial Shape B-corpus run to simulate the Shape F
patch move in Step 5; see patches/ directory.
```

### 2.2 `prompts/shape-b-corpus.md` — the commission

Shape B-corpus takes the engagement context and the four coded summaries (I-002, I-003, I-004, I-006) as input. I-005 is held out.

```
ROLE
  You are a senior management consultant producing a cross-interview
  synthesis for a four-interview bundle. You are not writing the
  client-facing deliverable; you are producing a candidate theme set,
  anchor quotes, and sentiment reads that the lead consultant will
  audit against each per-interview summary and the matrix will be
  populated by hand.

CONTEXT
  (Paste the engagement charter one-liner, the issue-tree sub-branches
  the bundle covers, the if/then hypothesis under test, and a one-line
  per-interview context for each of I-002, I-003, I-004, I-006 here
  verbatim. The four verified coded summaries are attached as files.)

TASK
  Produce a candidate cross-interview theme set with:
  (1) 4–8 proposed themes labelled in the interviewees' own vocabulary
      where you can infer it — not in framework vocabulary unless an
      interviewee used it.
  (2) For each theme: a short description, the interviews that carry
      it with one verbatim-verified anchor quote per interview (drawn
      from the per-interview summaries, which have already been
      verbatim-verified against transcripts). Flag themes that only
      one interview carries as "single-anchor".
  (3) A convergent / divergent marker per theme at the corpus level.
      For divergent themes, give both sides of the divergence with a
      verbatim-verified anchor from each side.
  (4) A per-interview sentiment read per theme — one word per
      interview — only if the quoted words carry the sentiment
      without context. Do not average sentiments across interviews.
  (5) An "implied-but-not-seen" list: themes you expected to find
      but did not, naming which interview you expected to carry it
      and why. This supports the engagement team's decision on
      follow-up interviews.

OUTPUT FORMAT
  Theme 1: {label in interviewees' own vocabulary}
    Description: ...
    Corpus marker: convergent | divergent | single-anchor
    Cells:
      I-002: "verbatim quote" [timestamp]           sentiment: X
      I-003: "verbatim quote" [timestamp]           sentiment: Y
      I-004: "verbatim quote" [timestamp]           sentiment: Z
      I-006: — (silent)
    Divergence (if marked): Side A at {I-003}; Side B at {I-004}.
  Theme 2: ...
  ...
  Implied-but-not-seen:
  - ...

NEGATIVE CONSTRAINTS (do not cross)
  - Do not propose a strength label (strong / moderate / weak). The
    consultant assigns strength; the model does not.
  - Do not average sentiments across interviews. Report each
    interviewee's sentiment separately. If divergent, name it.
  - Do not merge quotes from different interviews into a composite
    sentence. One quote per cell, verbatim, from that interview's
    coded summary.
  - Do not import framework vocabulary the interviewees did not use.
    If a label does not exist in any interviewee's words, invent
    one from their words, not the consulting canon.
  - Do not promote an "implied-but-not-seen" theme into the main
    theme set. Those are the engagement team's leads, not findings.
  - Do not collapse divergence into a single consensus statement.
    Both sides of a divergence must appear as separate cells.
```

### 2.3 Raw AI output — `runs/notebooklm-2026-12-19-1515.md` (abbreviated)

```
RUN METADATA
  Tool:          NotebookLM (enterprise)
  Model:         Gemini-grounded (NotebookLM 2026-Q4)
  Date / time:   2026-12-19 15:15 UTC
  Subscription:  [Client] enterprise DPA, no-train in force
  Input:         summaries/i-002, i-003, i-004, i-006 (coded summaries,
                 each verbatim-verified against its transcript)

Theme 1: The data wasn't the data the business ran on
  Description: Across I-002, I-003, and I-004, the engagement's
    central hypothesis (data readiness as the binding constraint
    on AI-assisted [Sub-Function]) is supported by independent
    statements from analytics, data-governance, and [Function Y]
    stakeholders. I-006 (merchandising analyst) gives the IC-level
    operational confirmation.
  Corpus marker: convergent
  Cells:
    I-002: "The cleaning layer has been load-bearing for a decade
            and nobody has written down the rules in it." [00:19]
           sentiment: resigned
    I-003: "We have data governance; we don't have data ownership
            at the operational grain." [00:22]           sentiment: directive
    I-004: "The model learned a world that wasn't the one we were
            trading in." [00:10]                         sentiment: pragmatic
    I-006: "If I'm on holiday the nine-o'clock stops working."
           [00:14]                                       sentiment: wry

Theme 2: Single data owner at the operational grain
  Description: Three of four interviews name the absence of a
    single accountable data owner for [Sub-Function] inputs as the
    binding constraint on model deployment.
  Corpus marker: convergent
  Cells:
    I-002: "Somebody has to sign off on which feed wins when
            they disagree. That somebody doesn't exist today."
           [00:31]                                       sentiment: directive
    I-003: "The governance committee rules on policy, not on
            which feed is source-of-truth for Tuesday's
            replenishment." [00:25]                     sentiment: directive
    I-004: "What we need is somebody who can walk into a room and
            say 'this feed is the source of truth for
            replenishment and every team downstream is going to
            use it.'" [00:15]                           sentiment: directive
    I-006: — (silent)

Theme 3: The top-hundred-SKU first-mover bet
  Description: The replenishment workflow on the top-hundred SKUs
    is the first-mover candidate because the data there is clean
    and the demand signal is high-volume.
  Corpus marker: single-anchor
  Cells:
    I-002: — (silent)
    I-003: "If I had to pick, I'd pick the thing where we have
            real data today, not the thing where we might." [00:34]
           sentiment: pragmatic
    I-004: "Replenishment on the top hundred SKUs. Those are clean,
            they're high-volume, we have real demand signal."
           [00:13]                                       sentiment: confident
    I-006: — (silent)
  Note: Two interviews touch the "first-mover" shape (I-003 and I-004)
    but only I-004 names top-hundred-SKU replenishment specifically.
    I-003's quote is a general pragmatism. Classify as single-anchor
    for the specific claim; the general claim (first-mover posture)
    has a second anchor.

Theme 4: Change-management and the analyst population
  Description: The analyst population's response to model-for-
    spreadsheet replacement is the Branch 3 risk. I-006 is the
    IC voice; I-004 flagged it as a follow-up.
  Corpus marker: divergent
  Cells:
    I-002: "The analytics team will not love losing the cleaning
            layer. It's where their judgement lives." [00:38]
           sentiment: cautious
    I-003: — (silent)
    I-004: "You'll learn things from them that nobody above them
            is going to tell you." [00:23]              sentiment: pragmatic
    I-006: "If someone replaces the spreadsheet I run every
            morning with a model, I want to know what my job
            looks like on day one." [00:12]             sentiment: unsettled
  Divergence: I-002 and I-006 read the analyst population's
    reaction as a change-management obstacle (both frame it as
    identity-relevant to the analysts); I-004 reads it as a
    source of useful information for the engagement. Not a direct
    contradiction, but different operational implications.

Theme 5: Governance posture as "another 2022"
  Description: The engagement's "not-yet" counter-hypothesis is
    supported by I-003 and I-004: if the governance work does not
    happen first, a 2026 attempt reproduces the 2022 failure mode.
  Corpus marker: convergent (two-anchor)
  Cells:
    I-002: — (silent; I-002 is analytics, not governance)
    I-003: "If we try the same 2022 move and we're surprised by
            the same answer, that's on us." [00:40]     sentiment: directive
    I-004: "If the governance work doesn't happen first, 2026 is
            another 2022." [00:21]                      sentiment: pragmatic
    I-006: — (silent)

Theme 6: Organisational readiness
  Description: Across I-002, I-003, I-004, and I-006, a
    corpus-level organisational readiness picture emerges on
    which the engagement's downstream recommendation rests.
  Corpus marker: convergent
  Cells:
    (anchors pulled from Themes 1, 2, 4, 5; see those cells)

Implied-but-not-seen:
  - Procurement / IT view on the model-vendor side. None of the
    bundle's four interviews touch procurement. If the engagement
    is going to recommend a 2026 model-vendor engagement, a
    procurement interview is needed.
  - Executive sponsor (the [Function Y] EVP) on budget and
    sequencing. The CDO (I-003) touched sequencing; the budget
    question is not in the bundle.
```

### 2.4 `patches/audit-shape-b-corpus.md` — the corpus-level audit

Before any theme is translated into a matrix row, the audit against the four cross-interview failure modes is done.

```
AUDIT — Shape B-corpus run notebooklm-2026-12-19-1515

(a) Merged across interviews
    - Theme 1: the "description" field synthesises I-002's cleaning-
      layer statement with I-004's "world we were trading in"
      metaphor into one claim. The *cells* are not merged — each
      interview carries its own anchor quote. But the *description*
      is a model-level paraphrase that no single interview makes
      verbatim. Rewrite the description to be a neutral summary of
      what the cells show, not a synthesised claim.
    - Theme 6 (organisational readiness) is entirely merged. The
      "description" field claims a "corpus-level readiness picture"
      with no cells of its own, just pointers back to Themes 1, 2,
      4, 5. This is the model proposing a meta-theme over the other
      themes. Purge Theme 6 — the engagement does not need it; the
      first five themes are already the readiness picture.

(b) Framework-smuggled at the corpus level
    - Theme 6 label "Organisational readiness" is the one concrete
      framework-smuggle in this run. Already purged under (a).
    - Theme 4's "change-management and the analyst population"
      uses "change management", which is engagement vocabulary
      only one interviewee (I-004) used implicitly. Replace the
      label with the interviewees' own frame — something like
      "The analyst population: identity, not training". The
      interviewees did not say "change management", they described
      the human reaction.
    - Theme 2 label is close to the interviewees' own vocabulary
      but borderline. "Single data owner at the operational grain"
      is close to I-003's "data ownership at the operational
      grain"; acceptable.

(c) Single-anchor inflation
    - Theme 3 is correctly flagged as single-anchor for the
      specific top-hundred-SKU claim. The model's note at the
      bottom of the theme is honest about it. No action.
    - Theme 5 is a two-anchor claim (I-003, I-004) and is correctly
      marked convergent. No inflation.
    - Theme 4 claims four cells but the divergence sides are
      between two pairs; check the divergence is not inflation.
      The I-002 cell ("analytics team will not love losing") and
      the I-006 cell ("I want to know what my job looks like")
      are both change-management-shaped and on the same side of
      the divergence. The I-004 cell ("you'll learn things from
      them") is on the other side. The three-vs-one split holds;
      not inflation.

(d) Sentiment averaged
    - The model did not average sentiments. Each cell carries its
      own sentiment label. Verify each against its coded summary's
      own sentiment assignment (Exercise 02):
        I-002 "resigned" — matches summary's label.
        I-003 "directive" — matches.
        I-004 "pragmatic" — matches.
        I-006 "wry" — summary says "rueful". Minor variant; acceptable.
      No averaging; no overreach caught at this layer.

OUTCOME: Purge Theme 6. Relabel Theme 4. Rewrite Theme 1's
description. Everything else survives the audit.
```

### 2.5 Matrix body — rows built by walking back to each summary

The matrix is populated by hand from the per-interview summaries and the underlying transcripts. The model's cell populations are the starting point; the consultant's walk is what populates the matrix.

```
## Matrix body

### Row 1 — The data wasn't the data the business ran on
Branch 2 (data readiness and governance) / sub-1 (data ownership)
Corpus marker: convergent
Strength: STRONG (consultant-assigned; four independent anchors
across three stakeholder vantage points — analytics, data
governance, [Function Y] — plus IC-level confirmation).

| Interview | Cell                                                         | Sentiment |
|-----------|--------------------------------------------------------------|-----------|
| I-002     | quote: "The cleaning layer has been load-bearing for a decade and nobody has written down the rules in it." [00:19] | resigned  |
| I-003     | quote: "We have data governance; we don't have data ownership at the operational grain." [00:22] | directive |
| I-004     | quote: "The model learned a world that wasn't the one we were trading in." [00:10] | pragmatic |
| I-006     | quote: "If I'm on holiday the nine-o'clock stops working." [00:14] | wry       |

Row notes: Description rewritten per audit (a). The row synthesises
four distinct angles on the same hypothesis — analytics' custodial
view, governance's structural view, [Function Y]'s operational view,
and the IC-level fragility pattern.

Draft finding sentence: Across four interviews spanning analytics,
data governance, [Function Y] operations, and the IC level, the
data pipeline supporting [Sub-Function] is custodial rather than
owned — the business logic lives in a cleaning layer maintained by
individual contributors whose absence breaks the workflow.

### Row 2 — Single data owner at the operational grain
Branch 2 / sub-1 (data ownership) and sub-3 (governance)
Corpus marker: convergent
Strength: STRONG (three independent stakeholder anchors; I-006 silent,
which is honest — the IC-level interviewee is not positioned to
speak to operational ownership).

| Interview | Cell                                                         | Sentiment |
|-----------|--------------------------------------------------------------|-----------|
| I-002     | quote: "Somebody has to sign off on which feed wins when they disagree. That somebody doesn't exist today." [00:31] | directive |
| I-003     | quote: "The governance committee rules on policy, not on which feed is source-of-truth for Tuesday's replenishment." [00:25] | directive |
| I-004     | quote: "What we need is somebody who can walk into a room and say 'this feed is the source of truth for replenishment and every team downstream is going to use it.'" [00:15] | directive |
| I-006     | — (silent; out of scope for this interviewee)                | n/a       |

Draft finding sentence: The absence of a single accountable data
owner at the operational grain — not the existence of a governance
committee — is what the engagement's three senior stakeholders
converge on as the specific prerequisite for an AI-assisted
[Sub-Function] rollout.

### Row 3 — If we had to pick one thing: top-hundred-SKU replenishment
Branch 2 / orthogonal (forward-looking recommendation)
Corpus marker: single-anchor (on the specific claim)
Strength: SINGLE-ANCHOR (I-004 names top-hundred-SKU specifically;
I-003 is first-mover-shaped but not SKU-specific).

| Interview | Cell                                                         | Sentiment |
|-----------|--------------------------------------------------------------|-----------|
| I-002     | — (silent)                                                   | n/a       |
| I-003     | paraphrase: general first-mover-pragmatic posture, SKU not named [00:34] | pragmatic |
| I-004     | quote: "Replenishment on the top hundred SKUs. Those are clean, they're high-volume, we have real demand signal." [00:13] | confident |
| I-006     | — (silent)                                                   | n/a       |

Row notes: Treated as a lead, not a finding. The engagement has
one SKU-specific anchor and one general-first-mover anchor. For
promotion to a finding, a second interview (plausibly supply chain
on the warehouse-feed cleanliness of those SKUs) is needed.

Draft finding sentence: (not drafted — single-anchor row.)

### Row 4 — The analyst population: identity, not training
Branch 3 (change management)
Corpus marker: divergent
Strength: MODERATE (two anchors on one side, one anchor on the other,
no silent interviewees in-scope for the row; the divergence is itself
part of the row).

| Interview | Cell                                                         | Sentiment |
|-----------|--------------------------------------------------------------|-----------|
| I-002     | quote: "The analytics team will not love losing the cleaning layer. It's where their judgement lives." [00:38] | cautious  |
| I-003     | — (silent)                                                   | n/a       |
| I-004     | quote: "You'll learn things from them that nobody above them is going to tell you." [00:23] | pragmatic |
| I-006     | DISCONFIRM / IC-level: "If someone replaces the spreadsheet I run every morning with a model, I want to know what my job looks like on day one." [00:12] | unsettled |

Row notes: The divergence is preserved as its own cell state. I-002
and I-006 read the analyst-population reaction as identity-relevant
(the spreadsheet is where their judgement lives, the morning
routine is their job); I-004 reads the same population as a source
of useful information. Both sides are verbatim-anchored. The
engagement's follow-up is to decide whether the divergence is
itself the finding — the leadership team may not have discussed
openly what losing the analyst-maintained cleaning layer means.

Draft finding sentence: The analyst population's response to a
model-for-spreadsheet replacement is identity-adjacent, not
training-adjacent — two senior stakeholders describe the cleaning
layer as "where their judgement lives" while the operational head
treats the analysts as a source of information the model is
displacing. Whether the leadership team has discussed this openly
is itself a follow-up.

### Row 5 — Another 2022
Branch 2 / sub-3 (governance)
Corpus marker: convergent (two-anchor)
Strength: MODERATE (two independent senior anchors; I-002 and
I-006 out of scope for the "governance-first or no" question at
their level).

| Interview | Cell                                                         | Sentiment |
|-----------|--------------------------------------------------------------|-----------|
| I-002     | — (out of scope)                                             | n/a       |
| I-003     | quote: "If we try the same 2022 move and we're surprised by the same answer, that's on us." [00:40] | directive |
| I-004     | quote: "If the governance work doesn't happen first, 2026 is another 2022." [00:21] | pragmatic |
| I-006     | — (out of scope)                                             | n/a       |

Draft finding sentence: Two senior stakeholders — the CDO and the
head of [Function Y] — independently frame the engagement's
2026 recommendation as governance-first, explicitly invoking the
2022 attempt as the counter-example.
```

### 2.6 Shape F patch simulation — adding I-005

I-005 (supply-chain operations) is added to the bundle after the initial Shape B-corpus run. Shape F is the patch commission.

```
# patches/shape-f-i005-2026-12-20-0845.md
# Raw Shape F patch (abbreviated)

ROLE
  You are extending an existing cross-interview matrix with one new
  interview. Do not re-propose the existing themes; only report
  patches to the matrix that this new interview warrants.

CONTEXT
  (Existing matrix.md pasted in verbatim; coded summary for I-005
  attached as a file.)

TASK
  (1) For each existing theme, report whether I-005 adds a new cell
      (verbatim quote, paraphrase, or disconfirm), is silent, or is
      out of scope.
  (2) If I-005 warrants a new row (a theme the bundle did not yet
      carry), propose it with the same per-interview cell structure
      as existing rows and name which interview(s) might also carry
      it on a re-read of their summaries.
  (3) Flag any proposed strength transition for an existing row:
      single-anchor → moderate when a second anchor appears;
      moderate → strong when the threshold N is crossed. Do not
      assign the strength; propose it.

OUTPUT FORMAT
  Patch 1 (existing Row 1): I-005 adds... | silent | out of scope
  Patch 2 (existing Row 2): ...
  ...
  Proposed new row: ...

NEGATIVE CONSTRAINTS
  - Do not re-propose existing rows' labels, descriptions, or cells.
  - Do not re-assign strength for a row unless the new interview
    changes the anchor count; only propose the transition.
  - Do not merge I-005's quotes with existing anchors into
    composite cells.
```

Raw patch (abbreviated, showing the audited result):

```
Patch 1 (Row 1 — data wasn't the data): I-005 adds a cell.
  Verbatim anchor from I-005 summary: "The warehouse feed we send
  upstream is the one we use ourselves; if that's wrong, every
  spreadsheet in the building is wrong." [00:16]
  Proposed sentiment: directive.

Patch 2 (Row 2 — single data owner): I-005 silent on the
  "single owner" shape. Not out of scope — the interviewee named
  the ownership question; they did not propose a solution shape.
  Record as silent, not out-of-scope.

Patch 3 (Row 3 — top-hundred-SKU): I-005 PROPOSES DISCONFIRM.
  Verbatim anchor: "If you tell me the top hundred are clean I'll
  ask you which top hundred, because our top hundred and
  merchandising's top hundred aren't the same list." [00:22]
  Proposed strength transition: single-anchor → unchanged; the
  claim that the top-hundred SKUs are clean is now contested, so
  the row stays below finding-threshold.

Patch 4 (Row 4 — analyst population): I-005 silent.

Patch 5 (Row 5 — another 2022): I-005 silent on the "another 2022"
  shape; out of scope for the supply-chain interviewee.

Proposed new row (Shape F output):
  Row 6 — "The feed we send is the feed we use"
  Branch 2 / sub-1 (data ownership) — cross-functional flavour
  I-005 verbatim: "The warehouse feed is the operational truth of
  the warehouse; what forecasting does with it is forecasting's
  problem, but the feed itself isn't downstream of anyone." [00:19]
  I-005 verbatim: "Supply-chain data has one authoritative source
  and it's us. If forecasting wants to argue with that it should
  argue with us, not with the feed." [00:24]
  Model proposes re-reading I-004's summary for whether the
  "org-chart question in disguise" quote belongs here — strongly
  likely.
```

### 2.7 `patches/audit-shape-f-i005.md` — patch audit

The patch is audited against the same cross-interview failure modes before any of it is applied to `matrix.md`.

```
PATCH AUDIT — Shape F run shape-f-i005-2026-12-20-0845.md

(a) Merged across interviews
    - Patch 3 is a disconfirm cell on an existing row; it does not
      merge. Clean.
    - Proposed Row 6 is new and does not merge. Clean.

(b) Framework-smuggled
    - Patch 3's disconfirm cell is in the interviewee's vocabulary
      ("which top hundred"). Clean.
    - Proposed Row 6 label is directly in the interviewee's
      vocabulary ("the feed we send is the feed we use").
      Acceptable.

(c) Single-anchor inflation
    - Proposed Row 6 has two I-005 anchors but only I-005 as an
      interview. Flag as single-anchor until I-004's "org-chart
      question in disguise" is cross-walked and confirmed as the
      [Function Y] side of the same theme.
    - Walk-back to I-004 summary — Row 5 at [00:18]: the quote
      "The data question is really an org-chart question in
      disguise" is present and does fit Row 6. Add I-004 as a
      second cell on Row 6.
    - Row 6 with I-005 and I-004 anchors: two interviews. Promote
      to "moderate (two-anchor divergent)" strength — I-005's
      position is "the feed is us, downstream is you"; I-004's
      position is "the data question is an org-chart question".
      These are the same question viewed from opposite sides; the
      row carries both as a divergence.

(d) Sentiment averaged
    - No averaging. Each cell carries its own sentiment.

PATCH APPLICATION DECISIONS:
  - Patch 1 (Row 1): APPLY. New cell added with I-005 anchor.
  - Patch 2 (Row 2): APPLY as "silent". I-005 column added with
    "— (silent)".
  - Patch 3 (Row 3): APPLY as DISCONFIRM cell on Row 3. Strength
    stays single-anchor on the "SKUs are clean" claim; the
    disconfirm cell is itself the lead the engagement follows up
    with the merchandising analyst.
  - Patch 4 (Row 4): APPLY as "silent".
  - Patch 5 (Row 5): APPLY as "out of scope".
  - Proposed Row 6: APPLY with I-005 and I-004 as anchors.
    Divergence preserved: I-005's "feed is us, forecasting is
    downstream" vs. I-004's "data is really an org-chart question".

REJECTED PATCH ELEMENTS: none in this run.
```

Updated matrix includes Row 6 after the patch:

```
### Row 6 — The feed we send is the feed we use
Branch 2 / sub-1 (data ownership) — cross-functional divergence
Corpus marker: divergent (two-anchor)
Strength: MODERATE (consultant-assigned after patch; two anchors
on opposite sides of the divergence; I-002 silent, I-003 cross-
walked as silent on this specific org-chart framing, I-006 out
of scope).

| Interview | Cell                                                         | Sentiment |
|-----------|--------------------------------------------------------------|-----------|
| I-002     | — (silent)                                                   | n/a       |
| I-003     | — (silent on this framing)                                   | n/a       |
| I-004     | quote: "The data question is really an org-chart question in disguise." [00:18] | pragmatic |
| I-005     | quote: "Supply-chain data has one authoritative source and it's us. If forecasting wants to argue with that it should argue with us, not with the feed." [00:24] | directive |
| I-006     | — (out of scope)                                             | n/a       |

Row notes: The divergence is the finding. Both senior stakeholders
agree that ownership of the warehouse feed is contested; they
disagree on which side is authoritative. This is the row the
engagement surfaces to a steering-committee discussion the client's
leadership has not yet had.

Draft finding sentence: The authoritative-source question for the
warehouse-management feed is contested between supply-chain
operations and [Function Y]; both sides recognise the contest, and
the engagement's recommendation depends on surfacing this to a
steering-committee discussion the client's leadership has not yet
had openly.
```

### 2.8 Strength transitions log

Every strength label is consultant-assigned. The transitions this run produced:

```
STRENGTH TRANSITIONS

Row 1: strength set to STRONG after bundle of 4 (pre-patch).
  I-005 adds a fifth anchor (post-patch) — stays STRONG.
Row 2: set to STRONG after bundle of 4. I-005 silent — unchanged.
Row 3: single-anchor at bundle of 4 (I-004 only on the specific
  claim). I-005 adds a DISCONFIRM cell. Stays single-anchor on the
  "SKUs are clean" claim; the disconfirm cell itself is now the
  engagement's lead. No promotion.
Row 4: set to MODERATE at bundle of 4 (three-vs-one divergence,
  I-003 silent). I-005 silent — unchanged.
Row 5: set to MODERATE at bundle of 4 (two senior anchors). I-005
  out of scope — unchanged.
Row 6: created at bundle of 5 (post-patch). Set to MODERATE
  (two anchors on opposite sides of the divergence; I-002, I-003,
  I-006 silent or out of scope).

Engagement's definition of thresholds (recorded for audit):
  single-anchor → moderate: two independent anchors at the required
    stakeholder depth for the branch.
  moderate → strong: three or more independent anchors spanning
    distinct stakeholder vantage points (not three anchors from the
    same functional team).
```

### 2.9 `synthesis-memo.md` — one page on top of the matrix

```
# Synthesis memo — MR-2026-Q4 cross-interview matrix
# Matrix: matrix.md v2 (post-patch, 5 interviews)
# Memo version: v1, 2026-12-20 11:15 UTC
# Audience: engagement team (not client-facing)

## What the matrix shows at the engagement's current state

Five interviews across analytics, data governance, [Function Y],
supply-chain operations, and the IC level. The matrix has six
rows; two are at STRONG, three at MODERATE, one at SINGLE-ANCHOR.

### Load-bearing findings (STRONG and MODERATE rows)

1. **The data pipeline supporting [Sub-Function] is custodial, not
   owned** (Row 1, STRONG, four stakeholder angles plus IC-level).
   The business logic lives in a cleaning layer whose rules are
   not written down, and whose maintainers' absence breaks the
   workflow.

2. **The absence of a single accountable operational data owner is
   the specific prerequisite**, not the existence of a governance
   committee (Row 2, STRONG, three independent senior anchors). The
   engagement's recommendation treats "operational-grain data
   ownership" as the gating decision.

3. **The analyst population's response is identity-adjacent, not
   training-adjacent** (Row 4, MODERATE, divergent). Two senior
   stakeholders and the IC-level interviewee describe the cleaning
   layer as "where their judgement lives" and the morning routine
   as "my job"; the operational head treats the same population as
   a source of information. The divergence is itself the finding.

4. **"Another 2022" is a live counter-hypothesis** (Row 5, MODERATE,
   two senior anchors). The CDO and the head of [Function Y]
   independently frame the 2026 recommendation as governance-first,
   explicitly invoking the 2022 attempt as the counter-example.

### Load-bearing divergences (findings in their own right)

**The feed-ownership divergence** (Row 6, MODERATE, divergent).
Supply-chain operations and [Function Y] both recognise the
warehouse-feed ownership question is contested; they disagree on
which side is authoritative. This is the row the engagement
surfaces to a steering-committee discussion the client's
leadership has not yet had openly.

### Leads (SINGLE-ANCHOR rows)

**Top-hundred-SKU replenishment as first-mover** (Row 3). I-004
names it specifically; I-005 disconfirms the "cleanliness"
premise ("our top hundred and merchandising's top hundred aren't
the same list"). The lead points to a necessary follow-up with the
merchandising analyst (I-006 did not touch this specific SKU
question) and a reconciliation between supply-chain and
merchandising on "top-hundred" definition.

### Purge pattern

The Shape B-corpus pass produced:
- 1 meta-theme ("Organisational readiness") that synthesised other
  themes without its own cells → purged.
- 1 framework-smuggled label ("change management") → relabelled.
- 1 minor model-side sentiment variant (I-006 "wry" vs. summary
  "rueful") → accepted as variant.
- 0 composited quotes at the cross-interview scale (the Exercise 02
  pass catches these upstream).
- 0 strength labels proposed by the model (the prompt bars it).

The Shape F patch pass produced:
- 1 new row proposal that cross-walked cleanly to an existing
  summary (I-004) — applied as a two-anchor divergent row.
- 1 disconfirm cell on a single-anchor row — applied; the row
  stays below finding-threshold but the disconfirm is itself the
  engagement's lead.
- 0 rejected patch elements.

### Implied-but-not-seen

The bundle does not include procurement / IT on the model-vendor
side, or the [Function Y] EVP on budget and sequencing. Two
additional interviews are recommended before the engagement's
recommendation set is complete.
```

### 2.10 Decision rationale

Five choices in this solution deserve explicit defence:

**Why the matrix is a workpaper, not an exhibit.** The matrix has to be auditable at the cell level. Slide-shape matrices, mind-maps, and visualisations that collapse cell contents under their own weight lose the walk-back audit the engagement partner depends on. A Markdown table or a spreadsheet survives the audit; a slide does not.

**Why divergence is a row state, not a defect to resolve.** When the client's leadership team has not talked openly about a disagreement between two of their functions, the matrix row that preserves both sides verbatim is often the single most actionable finding. Collapsing the disagreement into an averaged consensus loses the specific thing the engagement is positioned to surface.

**Why strength is consultant-assigned, not model-assigned.** The model has the local corpus-level view but lacks the engagement's time horizon, the stakeholder-sponsorship landscape, the branch-level hypothesis status, and the sample-size discipline across the broader programme. "Strong" in the matrix means the engagement can carry this to a finding; that is a judgement about the engagement, not about the corpus.

**Why Shape F is a patch commission, not a re-run.** Re-running Shape B-corpus with the new interview added would erase the first run's audit trail and the pruning decisions from it. The patch commission preserves the matrix's state and reports what the new interview changes — the audit trail stays intact, and the consultant can see exactly what the new interview added, removed, or disconfirmed.

**Why the synthesis memo is an engagement-team document, not a client-facing deliverable.** The memo is the briefing a partner reads before the next steering-committee meeting. It names load-bearing findings, load-bearing divergences, leads, implied-but-not-seen gaps, and the purge pattern. A client-facing version would carry only the findings; the engagement team needs the rest.

---

## Implementation

The learner applies the pattern to their own bundle. The discrete steps the exercise prescribes, operated end-to-end:

1. **Catalogue the bundle.** Interview ID, role (non-attributed), date, sub-branch pressure-tested, charter-relevance, link to the verified coded summary. Header table at the top of `matrix.md`.
2. **Fill Shape B-corpus.** Carry every negative constraint: no model-assigned strength, no sentiment averaging, no quote merging across interviews, no framework-vocabulary labels, no promotion of implied-but-not-seen themes. Save as `prompts/shape-b-corpus.md`.
3. **Run Shape B-corpus** with 3–5 verified coded summaries as input. Save raw output as `runs/{tool}-{YYYY-MM-DD-HHMM}.md` with metadata.
4. **Audit the proposed themes** against the four cross-interview failure modes (merged-across-interviews, framework-smuggled, single-anchor inflation, sentiment averaged). Record each finding in `patches/audit-shape-b-corpus.md`.
5. **Translate surviving themes into matrix rows.** Walk back to each per-interview summary to populate cells. Each cell is one of {empty / verbatim-quote-with-timestamp / paraphrase / disconfirm}. Do not accept the model's cell populations without the walk-back.
6. **Simulate the patch move.** Hold one interview out of Step 2 or 3 (or pick one and pretend it is new). Run Shape F; save as `patches/shape-f-{new-interview-id}.md`. Audit the patch against the same failure modes; apply by hand.
7. **Mark strength transitions.** Record each transition (single-anchor → moderate; moderate → strong) with the reason. Define and record the engagement's threshold.
8. **Preserve divergence.** Divergent rows carry both sides as cells. If one side has only paraphrases, decide whether to re-interview or to scope the row out until it can be supported bi-directionally.
9. **Draft finding sentences for STRONG and MODERATE rows.** One or two lines each; honest sample size and role-level attribution. Do not draft for single-anchor rows.
10. **Write the one-page synthesis memo** on top of the matrix. Load-bearing findings, load-bearing divergences, leads, implied-but-not-seen, purge pattern.

Submission is ready when the folder contains: `summaries/` (the verified coded summaries from Exercise 02), `prompts/shape-b-corpus.md`, the raw `runs/` file, `patches/audit-shape-b-corpus.md`, `patches/shape-f-{new-id}.md`, `patches/audit-shape-f-{new-id}.md`, `matrix.md`, and `synthesis-memo.md`.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **Bundle catalogue at the top of `matrix.md`.** Every interview listed by ID, role, date, sub-branch, charter-relevance; traceable to a verified coded summary in `summaries/`.
2. **Shape B-corpus prompt has the four parts explicit** and carries all the negative constraints (no model-assigned strength; no sentiment averaging; no cross-interview quote merging; no framework vocabulary; no promotion of implied-but-not-seen themes).
3. **Raw run preserved** with tool / model / subscription / date / time metadata.
4. **Audit against the four cross-interview failure modes** recorded in `patches/audit-shape-b-corpus.md` with specific theme names and the findings.
5. **Cells are populated by walking back** to each per-interview summary and transcript, not by accepting the model's proposed cells. Every cell carrying a quote has the quote verbatim-verified against the per-interview summary (which was itself verbatim-verified against the transcript).
6. **Cell states are from the allowed set**: empty, verbatim-quote-with-timestamp, paraphrase, disconfirm. "Paraphrase" is permitted but should be rare and explicit; "disconfirm" is a legitimate cell state and should appear where warranted.
7. **Strength labels are consultant-assigned** and traceable to a threshold recorded in the strength-transitions log. The model did not propose strength (the negative constraint in the prompt).
8. **Divergence is preserved** as a cell state. Rows marked divergent have both sides with verbatim anchors; if one side has only paraphrases, the row carries a note on what is needed for bi-directional support.
9. **Shape F patch applied by hand.** The patch run file is preserved; the patch audit is recorded; rejected patch elements are named with reasons.
10. **Strength transitions logged** with the transition reason.
11. **Draft finding sentences only for STRONG and MODERATE rows.** Single-anchor rows do not have finding sentences.
12. **Synthesis memo is one page**, names 3–5 load-bearing findings, 1–2 load-bearing divergences, the leads (single-anchor rows), the implied-but-not-seen gap, and the purge pattern.
13. **No framework vocabulary** the interviewees did not use remains in any row label or description.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 18+/26 with no single zero in dimensions 1, 4, 5, 7, 8, 10, or 12.

| # | Dimension | 0 = absent | 1 = present but shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Bundle catalogue** | Missing or incomplete | Present but missing sub-branch or charter-relevance | Full catalogue: ID, role, date, sub-branch, charter-relevance, link to summary |
| 2 | **Shape B-corpus prompt completeness** | Topic + "synthesise these" | Four parts but constraints partial | Four parts explicit; every negative constraint carried |
| 3 | **Raw output preservation** | Edited before audit | Present, lightly reformatted | Preserved verbatim with tool/model/datetime/subscription metadata |
| 4 | **Cross-interview failure-mode audit** | None or informal | Two or three modes addressed | All four (merged-across-interviews, framework-smuggled, single-anchor inflation, sentiment averaged) addressed with specific theme names |
| 5 | **Cell-level traceability** | Cells populated from model output without walk-back | Some cells walked back | Every cell populated by walking back to each per-interview summary and transcript; every quote cell verbatim-verified |
| 6 | **Allowed cell states** | Free-text cells | Mostly allowed states, some free-text | Every cell is one of {empty, verbatim-quote-with-timestamp, paraphrase, disconfirm}; disconfirm appears where warranted |
| 7 | **Strength consultant-assigned** | Model's strength labels retained | Some adjusted, some retained | All strength labels consultant-assigned; threshold recorded; model did not propose strength |
| 8 | **Divergence preservation** | Collapsed to consensus | One side verbatim, one side paraphrased without note | Both sides verbatim-anchored; divergent cells marked explicitly |
| 9 | **Shape F patch run preserved and audited** | Absent | Run preserved; audit informal | Run preserved; audit against the four failure modes; rejected patch elements named |
| 10 | **Strength transitions logged** | None | Transitions mentioned informally | Each transition logged with the reason and the engagement's threshold definition |
| 11 | **Draft finding sentences discipline** | Finding sentences on single-anchor rows | Finding sentences present, some on single-anchor rows | Only on STRONG and MODERATE rows; honest sample-size and role-level attribution |
| 12 | **Synthesis memo completeness** | Missing or incomplete | Present but missing divergences or leads | One page; 3–5 findings; 1–2 divergences; leads named; implied-but-not-seen named; purge pattern summarised |
| 13 | **Framework-vocabulary purge** | Framework labels throughout | Some labels in interviewees' words, some not | No framework vocabulary the interviewees did not use remains in row labels or descriptions |

Score template:

```
Bundle catalogue                         /2
Shape B-corpus prompt completeness       /2
Raw output preservation                  /2
Cross-interview failure-mode audit       /2
Cell-level traceability                  /2
Allowed cell states                      /2
Strength consultant-assigned             /2
Divergence preservation                  /2
Shape F patch run preserved and audited  /2
Strength transitions logged              /2
Draft finding sentences discipline       /2
Synthesis memo completeness              /2
Framework-vocabulary purge               /2
                                        ────
Total                                   /26
```

---

## 5. Common mistakes

- **Accepting the model's cell populations without the walk-back.** The model's proposed cells are the starting point; the consultant's walk to each per-interview summary and transcript is what populates the actual matrix. Cells that were not walked back are not cells.
- **Collapsing divergence into consensus.** The row that preserves both sides of a disagreement is often the single most actionable finding on the matrix. Averaging the sides into a bland middle ("mixed sentiment", "somewhat supportive") destroys the finding.
- **Letting the model assign strength.** `Strong / moderate / weak / single-anchor` is a consultant judgement grounded in the engagement's time horizon, sponsorship landscape, and sample-size discipline. The model does not have that context. Bar the model from proposing strength in the prompt and assign it by hand with a recorded threshold.
- **Averaging sentiments across interviews.** Each cell carries its own sentiment; corpus-level sentiment is a conversation the engagement has, not a label the model produces.
- **Merging quotes across interviews into composite cells.** Each cell is a quote from that interview, not a synthesis of quotes from several. If the row's description needs to synthesise, it synthesises the cell contents in prose — it does not merge quotes.
- **Smuggling framework vocabulary at the corpus level.** "Organisational readiness", "change-management posture", "data-maturity stage N" — these are labels no single interviewee used. Replace with the interviewees' own words.
- **Promoting implied-but-not-seen themes.** The model proposes them as an engagement-team service; they are leads, not findings. They do not become rows on the matrix.
- **Drafting finding sentences for single-anchor rows.** A single-anchor row is a lead. A finding sentence for it would overclaim; the client reviewer reading the deliverable would believe the engagement had corpus-level support that does not exist.
- **Treating Shape F as a re-run.** Re-running Shape B-corpus with the new interview added erases the audit trail. Shape F is a patch commission; it preserves the matrix state and reports deltas.
- **Rejecting all Shape F patch elements silently.** The audit should name rejected patch elements with reasons. A silent rejection destroys the audit trail and makes the patch process look like a rubber-stamp.
- **No implied-but-not-seen in the synthesis memo.** The memo names the interviews the engagement does *not* yet have. Omitting this makes the matrix look more complete than it is.
- **Treating the matrix as an exhibit.** The matrix is a workpaper. The client-facing exhibits (voice-of-stakeholder, sentiment map) are derived from the matrix in Chapter 5. The matrix itself is auditable at the cell level and lives in the workpaper repo.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0)** — `MEASURE-2.5` on validating AI-generated artifacts against independent reference material (the per-interview summaries, each already verbatim-verified against a transcript); `MANAGE-2.3` on routing uncertainty — including stakeholder divergence — to human judgement rather than collapsing it into a model consensus. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — `ML09: Output Integrity Attack` names the generic risk that a model output reads plausible but misrepresents its supporting evidence. The cell-by-cell walk-back is the engagement-level mitigation at the corpus-synthesis step. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — `AML.T0051: LLM Prompt Injection` covers the vector by which content in a bundled corpus steers the corpus-level theme set. The constraint that every cell traces back to a specific interview's verified anchor quote blocks the vector at the theme-promotion step. <https://atlas.mitre.org/>

Local module references cited in this solution:

- Chapter 3 of this module, for the seven named failure modes that recur at the cross-interview scale.
- Chapter 4 of this module, for the matrix shape and the strength-transition discipline.
- Chapter 5 of this module, for the one-minute walk-back audit the matrix supports.
- Exercise 02 of this module, for the verified coded summaries that feed this matrix.
- `mod-103/02` (source triangulation), for the "two-report, one-source" failure mode that reappears at the interview scale.

Items the learner is expected to supply (and that this reference solution deliberately does not invent):

- The real (or clearly-marked synthetic) bundle of 3–5 verified coded summaries.
- The specific tool and model used for Shape B-corpus and Shape F.
- The engagement's strength-threshold definition.
- The real matrix cells (verbatim quotes with timestamps from the learner's transcripts).
- The real patch decisions and finding sentences — these differ by engagement.

The synthesis-under-supervision pattern is a direct application of classical qualitative-synthesis discipline (Kvale on meaning condensation; Rubin & Rubin on cross-interview comparison; Braun & Clarke on thematic synthesis). This solution does not cite a specific paginated edition of that literature to avoid misattribution; the technique as described is standard across published qualitative-methods primers and the learner is expected to cross-reference whatever canon their firm uses.
