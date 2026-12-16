# Exercise 04 — Hostile-Reviewer Pre-Flight Checklist — Solution

> Reference solution for `mod-106-ai-augmented-deliverable-craft/exercise-04-hostile-reviewer-pre-flight-checklist`.
>
> This is a **design exercise with a runnable artifact**. The learner's deliverable is a reusable pre-flight checklist that an engagement team runs against an AI-touched deliverable (slide deck, memo, exhibit, model) the day before external review, plus a dry-run application of the checklist against a real deliverable. Grade on the checklist's hostility, not on its politeness.

---

## 1. Solution overview

A hostile reviewer is not a person; it is a role every consulting deliverable needs to survive. The role has a job description: find the weakest claim, the unsupported citation, the hedged source compressed into a confident verb, the chart whose title doesn't match the chart, the number with a denominator that does not exist. Over a career, hostile reviewers come in three forms:

- **The client-side sceptic** (CFO, legal counsel, operations SME) who knows the business better than the engagement team and reads deliverables looking for where the team got it wrong.
- **The expert witness / regulator / auditor** who reads the deliverable on the day the engagement is cited in a lawsuit, an investigation, or a regulatory filing.
- **The friendly future-you** who re-reads the deliverable two years later and asks "would I defend this today?"

AI-touched deliverables fail hostile review in characteristic ways that general consulting prose does not. The checklist in this exercise targets *those specific failure modes*. It is not a general editing checklist; those exist elsewhere.

A pre-flight checklist that catches the AI-era failure modes is organized into six domains. Each domain is a stack of yes/no questions with named failure signatures; a deliverable is cleared when every question in every domain passes, or carries a named explicit exception.

1. **Provenance domain** — which elements of the deliverable were AI-touched, and is each AI touch disclosed where a reviewer can find it?
2. **Numbers domain** — is every number sourced, dated, scoped, and defensible under "where did this come from" questioning?
3. **Citations domain** — is every citation real (not a hallucinated reference), current, and properly scoped?
4. **Claims-vs-evidence domain** — does every load-bearing claim trace to a specific dated work product in the evidence pack?
5. **Scope and uncertainty domain** — are the questions the engagement is *not* answering named? Is confidence stated where confidence is owed?
6. **Reputational-honesty domain** — do adjectives, verbs, and framing carry only the confidence the evidence supports?

The deliverable from this exercise is (a) a reusable checklist file the team keeps in its engagement root and amends per engagement, and (b) a dry-run application of that checklist against a real deliverable, with findings and either remediations or named exceptions.

The checklist is the engagement-level instantiation of **NIST AI RMF** `MANAGE-2.3` (verify AI-assisted artefacts before downstream use) and `GOVERN-1.5` (accountable records). Where ML-system claims are in-scope, `OWASP ML Top 10` and `MITRE ATLAS` inform the "what could the hostile reviewer attack" questions in the relevant domains. See References.

---

## 2. Worked answer

### 2.1 The checklist (the reusable deliverable)

The checklist is a markdown file. Learners copy it into their engagement's root and amend per engagement. Items are yes/no; a deliverable is cleared only when every applicable item passes or carries a named explicit exception.

```markdown
# Pre-Flight Checklist — AI-Touched Deliverable
# Engagement: [engagement code]       Deliverable: [name/version]
# Reviewer: [name]                    Review date: [date]
# Target review audience: [sponsor / regulator / expert / public]

## Domain 1 — Provenance

[ ] P-1.  Every page/section/slide/exhibit that was AI-touched has
         its provenance recorded in the engagement log
         (`engagement-ai-log.md`). "Touched" means drafted, edited,
         or substantively restructured by a model.

[ ] P-2.  The AI tool, model name, and prompt summary are recorded
         for each touch. A reviewer can reproduce the prompt from
         the log.

[ ] P-3.  Where the deliverable goes to a regulated audience
         (client legal, financial regulator, auditor), the
         deliverable itself discloses its AI-authored elements
         to the reviewer. No silent authorship.

[ ] P-4.  The engagement-AI-log is signed off by the responsible
         senior on the engagement; the log is not the model's
         self-report.

## Domain 2 — Numbers

[ ] N-1.  Every number in the deliverable has a source citation
         or a `[placeholder]` marker. No naked numbers.

[ ] N-2.  Every number's denominator is named (e.g., "21 of 28
         closed-lost deals in a 48-opportunity sample," not "75%").

[ ] N-3.  Every number's date is named. A reader can tell whether
         the figure is current.

[ ] N-4.  Every number's scope is named (geography, business
         unit, product, cohort). "Revenue" is never acceptable;
         "US commercial recurring revenue, FY[year]" is.

[ ] N-5.  Round numbers are audited. A "15-20% uplift" range with
         no sensitivity table is a model-plausible number, not
         a modelled number.

[ ] N-6.  Where a number is a model output, the model file and
         version are named in the citation.

[ ] N-7.  Where a number is an interview-derived qualitative
         finding (e.g., "6 of 7 BU heads describe…"), the
         "number of interviews" is treated as a sample, not as
         confirmation.

## Domain 3 — Citations

[ ] C-1.  Every external citation (academic paper, standard,
         statute, dataset, book) is a real citation. Reviewer
         can find the source via the URL or canonical identifier
         in the footnote.

[ ] C-2.  No citation points to a URL that is dead, redirects
         to a different page, or 404s.

[ ] C-3.  No citation attributes a claim to an author or body
         that did not make it. Hallucinated attributions are a
         hard fail.

[ ] C-4.  Where a standard is cited (NIST AI RMF function,
         OWASP ML Top 10 risk, MITRE ATLAS tactic/technique),
         the specific element is named (`MEASURE-2.9`, not
         "NIST AI RMF").

[ ] C-5.  Where a statute or regulation is cited, the section
         and the version/date are named.

[ ] C-6.  Internal citations (to engagement work products)
         name the specific file and the date of the file's
         latest material revision.

## Domain 4 — Claims vs. evidence

[ ] E-1.  Every load-bearing claim traces to a dated engagement
         work product. "Load-bearing" = if the claim is wrong,
         the recommendation is wrong.

[ ] E-2.  The evidence pack is attached to or named by the
         deliverable (appendix, drive folder, repo path).

[ ] E-3.  No claim is louder than its evidence. "Analysis
         confirms" requires an analysis the evidence pack
         contains, not a model-synthesised summary.

[ ] E-4.  Chart titles say what the chart shows, not what the
         engagement concludes. Exhibit-title / content integrity
         is checked separately per exhibit (see Exercise 02).

[ ] E-5.  Where the deliverable recommends action, the trigger
         condition and the counter-condition (what would change
         the recommendation) are named.

## Domain 5 — Scope and uncertainty

[ ] S-1.  The question the deliverable answers is stated
         explicitly.

[ ] S-2.  The questions the deliverable *does not* answer but
         a reviewer might reasonably expect to see answered are
         explicitly named. Adjacent questions are flagged.

[ ] S-3.  Where the deliverable commits to a recommendation,
         the confidence level is named ("strong" / "working
         hypothesis" / "directional"), with the specific
         evidence that would change it.

[ ] S-4.  Pending work items that the sponsor might expect
         ("peer benchmarks," "savings modelling," "security
         review") are disclosed with target delivery dates.

[ ] S-5.  Where numbers depend on assumptions not stated in
         the body of the deliverable, those assumptions are
         listed in an assumptions log.

[ ] S-6.  The "if we are wrong, what happens" paragraph is
         present on any deliverable that recommends action.

## Domain 6 — Reputational honesty

[ ] R-1.  Adjectives are audited against evidence. "Leading,"
         "best-in-class," "flagship," "clear line of sight,"
         "world-class" are flagged for removal or sourcing.

[ ] R-2.  Verbs are audited for compression. "Confirms,"
         "demonstrates," "shows" require the thing to have
         confirmed/demonstrated/shown. "Suggests,"
         "is consistent with," "we observed" are accurate
         for sample-based findings.

[ ] R-3.  Peer and competitor references cite specific named
         entities, not anonymous aggregates. "Industry best
         practice" is not acceptable unless the industry
         has a specific body that wrote the practice down.

[ ] R-4.  Named incidents, cases, benchmarks are cross-checked
         against primary sources. AI-generated "example cases"
         are not acceptable unless they are real cases the
         team has read.

[ ] R-5.  Where a comparison is drawn to a prior client or
         prior engagement, the comparison is sourceable and
         de-identified per firm policy.

[ ] R-6.  Deliverable does not claim expertise the engagement
         team does not have (e.g., "our pricing economists
         find…" when the engagement team has no pricing
         economist on staff).

## Sign-off

[ ] SO-1. All applicable items pass, or carry a named explicit
         exception recorded in the exception log.
[ ] SO-2. Exception log reviewed by the responsible senior.
[ ] SO-3. Deliverable cleared for external review at the
         target audience level named at the top of this
         checklist.

Responsible senior: __________________   Date: __________
```

### 2.2 Worked example — dry-run against a deliverable

The learner picks one real deliverable from their engagement and runs the checklist. The reference below uses the memo from Exercise 03 (§2.2 — the AI-drafted version, not the honest rewrite) as the target, to make the integration with the module visible.

**Deliverable under review:** `memo-ai-draft.md` (AI-drafted pricing memo, pre-rewrite).
**Target audience:** CRO; downstream executive team.
**Date of review:** [date].

**Findings:**

- **Fail P-1 / P-2.** The deliverable is fully AI-drafted but there is no entry in `engagement-ai-log.md`. **Remediation:** record the prompt, model, and tool version used; signed by engagement lead.
- **Fail N-1.** "Mid-teens percent uplift within four quarters" — no citation to the pricing model. **Remediation:** replace with sourced range or `[placeholder]`.
- **Fail N-2.** "75% of losses" — denominator ambiguous (closed-lost in a 48-opportunity sample vs. all losses generally). **Remediation:** restate as "21 of 28 closed-lost deals in the 48-opportunity sample."
- **Fail N-4.** "revenue uplift of 14–18%" — scope not named (which cohort, which geography, over what measurement window). **Remediation:** source the sensitivity analysis and name the scope.
- **Fail C-1 / C-4.** No citations present at all. **Remediation:** every claim cites its source; standards (if referenced) are cited to the specific function.
- **Fail E-1.** "Sales-ops impact is manageable with standard change-management practices" — no engagement work product supports this. The sales-ops review is scheduled for week 7. **Remediation:** remove the bullet or rephrase as pending.
- **Fail E-5.** The recommendation ("greenlight the Q1 tiered-pricing move") does not name a counter-condition — nothing in the memo says what would change the recommendation. **Remediation:** add counter-condition paragraph or move to a two-step approval.
- **Fail S-1.** The question answered is ambiguous ("Should we implement a tiered-pricing restructure in Q1, and if so, with what level of ambition?" — two questions). **Remediation:** single-question framing.
- **Fail S-2.** Adjacent questions not named. **Remediation:** flag out-of-scope items (sales-ops, billing-rework, top-50 reaction).
- **Fail S-6.** "If we are wrong" paragraph absent. **Remediation:** add the risk-of-approval paragraph.
- **Fail R-1.** "Clear category leader" — unsourced reputational claim. **Remediation:** remove, or source to a specific market-position analysis.
- **Fail R-2.** "Customer council has strongly endorsed" — verb-compression on a two-conversation sample. **Remediation:** restate as "two customer-council conversations endorsed the direction; two more scheduled."

**Count:** 12 fails; 0 passes with exception; the remainder of items not applicable or trivially passed.

**Verdict:** NOT CLEARED for external review. Return to engagement team for remediation.

The checklist produced the honest-rewrite agenda. The remediations, taken together, reproduce the honest memo from Exercise 03.

### 2.3 Decision rationale

**Why the checklist is six domains, not a flat list.** A flat 40-item checklist produces checkbox fatigue; reviewers skim. Six domains force the reviewer to pause between semantically distinct categories of failure. The domain boundary is where the mind re-orients.

**Why every failure is a yes/no with a named exception path.** Scoring on a scale invites argument ("is this a 2 or a 3?"); yes/no removes the argument and surfaces the real decision ("do we accept this exception?"). The exception log is the record of judgement calls; without it, the hostile reviewer's attacks are repeated engagement after engagement.

**Why provenance is Domain 1.** If the engagement team does not know which elements the AI touched, no other domain can be audited reliably. Provenance is the gate.

**Why reputational honesty is its own domain.** Adjectives and verbs are the hardest category to self-police — engagements normalise tone and lose track of which adjectives were earned. A separate domain forces a fresh pass that is not entangled with evidence-checking.

**Why the responsible senior signs the checklist, not the AI tool.** The accountable record is a human sign-off. An AI-generated completion certificate is a lie.

**Why "if we are wrong, what happens" is a mandatory item.** A hostile reviewer will ask it. A deliverable that cannot answer it loses the room even if every other item passes. Running the item against the deliverable before the review surfaces the answer the team will need to have.

---

## Implementation

The learner implements the checklist on their own engagement. Concretely:

1. **Copy the checklist** in §2.1 into `engagement-root/pre-flight-checklist.md`. Amend per engagement — add items that address engagement-specific hostile-reviewer concerns (regulatory specifics, named adversaries, named sponsor hot buttons). The amendments go in a "Local additions" block at the bottom.
2. **Create an `engagement-ai-log.md`** — one entry per AI-touched deliverable element, with prompt summary, model, tool, and author. This is the artefact Domain 1 audits against.
3. **Pick one real deliverable** (slide deck, memo, exhibit, model output) that is going out this week.
4. **Run the checklist** against it. Record findings in `preflight-dry-run.md`, one finding per failed item, with a specific remediation or a named exception.
5. **Produce the exception log** `preflight-exceptions.md` if any items are accepted-with-exception. Each entry: item ID, deliverable element, reason exception is accepted, senior sign-off.
6. **Return to the deliverable** and implement the remediations. Re-run the checklist. Repeat until every applicable item passes or carries an accepted exception.
7. **Submit together.** Checklist (with local additions) + AI log + dry-run findings + exception log + before/after deliverable snapshots.

A learner implementation is ready to use when the engagement folder contains `pre-flight-checklist.md`, `engagement-ai-log.md`, `preflight-dry-run.md`, `preflight-exceptions.md`, and the deliverable itself has been materially changed between the pre-run and post-run snapshots.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **Checklist completeness.** All six domains are present. Items are yes/no, not scored. Every item has a named failure signature that distinguishes pass from fail.
2. **Local additions are engagement-specific.** The "Local additions" block carries items relevant to this engagement, not generic. A reviewer reading only the additions can tell what the engagement is about.
3. **AI log exists and is signed.** `engagement-ai-log.md` has at least one entry per deliverable element audited, signed by a named human.
4. **Dry-run is real.** The deliverable the checklist was run against is a real engagement deliverable, not a toy example.
5. **Findings are specific.** Each finding cites the specific element of the deliverable that failed, not "the memo is too confident."
6. **Remediations are executable.** Each finding carries a remediation that can be done in one editing pass.
7. **Exceptions are justified.** Every exception has a reason (not just "ok as is") and a senior sign-off.
8. **Before/after is visible.** The deliverable has materially changed between the two snapshots.
9. **Checklist is reusable.** The checklist is parameterised (engagement code, deliverable name, target audience) and would run against a different deliverable without modification.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 14+/22 with no single zero in dimensions 1, 3, 5, or 6.

| # | Dimension | 0 = absent | 1 = shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Domain coverage** | Missing one or more of the six domains | All domains present but thin | All six domains with full named items |
| 2 | **Item specificity** | Items are vague ("check for accuracy") | Items name failure categories | Items name failure signatures with examples |
| 3 | **Provenance discipline** | No AI log | AI log present but incomplete | AI log complete, signed, per-element |
| 4 | **Numbers domain rigor** | No denominator / date / scope checks | Some checks | All five number dimensions audited |
| 5 | **Citations domain** | No URL / standards / statute version checks | Partial | Full citation-integrity audit |
| 6 | **Dry-run quality** | Dry-run is toy or absent | Dry-run on real deliverable but findings generic | Dry-run on real deliverable with specific findings and remediations |
| 7 | **Exception discipline** | No exception log | Exceptions present but not justified | Exceptions justified, signed, auditable |
| 8 | **Reusability** | Checklist is engagement-specific only | Partial parameterisation | Fully parameterised; a different engagement could adopt it as-is |
| 9 | **Before/after delta** | Deliverable unchanged | Minor changes | Material remediations visible between snapshots |
| 10 | **Hostile-reviewer coverage** | Only catches friendly-reviewer issues | Catches some hostile-reviewer issues | Catches the specific AI-era failure modes named in the overview |
| 11 | **Sign-off discipline** | No human sign-off | Sign-off present but not named | Named senior signs the checklist and the exception log |

Score template:

```
Domain coverage                /2
Item specificity               /2
Provenance discipline          /2
Numbers domain rigor           /2
Citations domain               /2
Dry-run quality                /2
Exception discipline           /2
Reusability                    /2
Before/after delta             /2
Hostile-reviewer coverage      /2
Sign-off discipline            /2
                              ────
Total                         /22
```

---

## 5. Common mistakes

- **Writing a checklist that is really an editing checklist.** Grammar, spelling, formatting are not the hostile-reviewer domain. A hostile-reviewer checklist targets claims, numbers, citations, scope, and tone.
- **Omitting the provenance domain.** Without a record of what the AI touched, the other domains cannot be audited. Provenance is first for a reason.
- **Yes/no items phrased so generously everything passes.** "Are numbers accurate?" is a feel-good checkbox. "Is every number's denominator, date, and scope named in the citation?" is a hostile-reviewer item.
- **Scoring items 1-5 instead of yes/no.** Scoring invites argument and hides failure. Yes/no with a named exception path is the honest structure.
- **Running the checklist against a toy deliverable.** The exercise's whole point is to reveal real engagement failure modes. A toy deliverable passes trivially and teaches nothing.
- **Accepting exceptions without justification.** An unjustified exception is not an exception; it is skipping the item.
- **Running the checklist once and shipping.** The checklist produces remediations; the remediations produce a changed deliverable; the changed deliverable runs through the checklist again.
- **Signed off only by the AI "I have completed this checklist."** The accountable record is a named human.
- **Keeping "team analysis" and "industry best practice" as acceptable sources.** These phrases are the textbook AI-assisted-citation failure modes; they belong on the fail list.
- **Treating reputational honesty as cosmetic.** Adjectives and verbs carry claims. A memo that says "clear line of sight to a world-class operating model" promises operational excellence the engagement has no evidence for.
- **Writing a checklist that is not reusable.** The checklist should run against the next deliverable on this engagement and the first deliverable on the next engagement with only header edits.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0)** — `MANAGE-2.3` (verify AI-assisted artefacts before downstream use) is the direct backing for Domain 4 (claims-vs-evidence) and Domain 6 (reputational honesty). `GOVERN-1.5` (accountable records) is the backing for Domain 1 (provenance) and the responsible-senior sign-off. `MEASURE-2.9` (surfacing output inaccuracies) is the backing for Domain 2 (numbers) and Domain 3 (citations). `MAP-3.5` (document AI system outputs and dependencies) is the backing for the AI log. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — relevant when the deliverable makes claims about an ML-based product, feature, or control. The checklist's numbers and citations domains apply with stricter standards; the reputational-honesty domain has to screen ML-system claims specifically (e.g., accuracy / fairness / drift claims presented without cohort, baseline, or measurement window). <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — relevant when the deliverable makes claims about threats to AI/ML systems or defences against them. The citations domain requires that tactic/technique references name the specific ATLAS identifier; attribution claims about adversarial actors are the single most common place hostile reviewers (especially regulators and legal) attack, and ATLAS vocabulary is the honest vocabulary. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- The actual deliverable the dry-run is against.
- The engagement-specific "Local additions" block on the checklist.
- The specific regulatory, legal, or client-contract context that shapes the hostile-reviewer role for this engagement.
- The named senior who signs off on the engagement's pre-flight.

The hostile-reviewer discipline draws on the long tradition of adversarial review in management consulting (McKinsey / Bain / BCG "ghost case" and "red team" practices; the Pyramid Principle's internal-review culture) and on the broader risk-management posture codified in NIST AI RMF. This solution deliberately does not cite specific paginated editions to avoid misattribution; the practices used are standard across published consulting and risk-management primers, and the learner is expected to cross-reference whichever edition their firm's training uses.
