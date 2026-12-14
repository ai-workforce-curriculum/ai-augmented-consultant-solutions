# Exercise 03 — Confabulation Risk Register per Category — Solution

> Reference solution for `mod-103-ai-augmented-research-and-competitive-intelligence/exercise-03-confabulation-risk-register-per-category`.
>
> This is a **design exercise**. The learner's deliverable is a per-category confabulation risk register — a table of claim categories, named failure modes, their observable signals, and the pre-commit mitigations that reduce each risk — plus a short written rationale for category boundaries. Grade on the operational specificity of the mitigations (can a reviewer run them tomorrow?), not on the breadth of the taxonomy.

---

## 1. Solution overview

"The model hallucinated" is not a useful incident report. It is the same category of description as "the car broke down" — technically true, actionable for nobody. A research-grade response to AI confabulation needs to decompose the single phenomenon into **named failure modes per claim category**, each with its own observable signal and its own mitigation. The register is the artifact that makes this concrete.

Two observations motivate the per-category structure:

- **Confabulation modes differ by claim type.** A fabricated citation (fake author, fake journal) fails differently from a correctly-attributed-but-stale number, which fails differently from a plausible-but-non-existent regulatory provision, which fails differently from a named executive quote misattributed from one person to another. Treating them as a single risk ("hallucination") produces mitigations that are too generic to operate.
- **Mitigations transfer within a category and not across categories.** A citation-verification check (does the publisher exist, does the author exist at that publisher, is the title retrievable) works for every citation claim and works for no non-citation claim. A date-sanity check works for every dated event claim and works for no undated claim. Bundling the mitigations by category is what makes the register usable.

The register has six claim categories, each a row group in the table. The categories are chosen to be **exhaustive of the typical competitive-intelligence memo** and **mutually exclusive at the atomic-claim level**. Each row inside a category names:

- A specific confabulation mode (not "hallucination" — e.g., "fabricated author on a real journal").
- An observable signal that distinguishes this mode from its neighbours (what a reviewer would see).
- A pre-commit mitigation that reduces the probability of the mode surviving into the deliverable (what a reviewer would do before signing off).
- A verification-loop pointer (how this mode routes into the exercise-02 workflow if the signal fires).

This register is a direct instantiation of the **NIST AI RMF** `MAP-5.1` activity (identify and catalogue the AI-specific risks introduced by the system in context) and feeds `MANAGE-1.3` (prioritise and plan mitigations). It is also the engagement-level artifact that names the risks referenced by **OWASP ML Top 10 ML06 (AI supply-chain attacks, where a poisoned upstream produces plausible-but-wrong claims), ML08 (model skewing from training-data drift that manifests as stale facts), and ML09 (output integrity attacks)**, and by **MITRE ATLAS tactics TA0005 (Execution) and TA0013 (Exfiltration)** where the vector is content the AI confidently emits rather than content it secretly leaks.

The register does not promise to prevent confabulation. It promises to make confabulation *visible* in categories where it is otherwise invisible, and to route it to a human who can verify or retract. The underlying model behaviour is unchanged; what changes is what the engagement team sees.

---

## 2. Worked answer

### 2.1 The six categories

The categories below are chosen so that any atomic claim in a typical desktop-research memo falls into exactly one. Learners whose practice differs (e.g., a scientific-literature review) should adapt the categories while preserving the two tests: exhaustive at memo-scope, mutually exclusive at claim-scope.

| Category | What a claim in this category looks like |
|---|---|
| **C1 — Citation claims** | "According to [publisher], [author], [title], [date], [URL]." — an attribution that purports to point to a retrievable source. |
| **C2 — Named-entity claims** | "[Named firm] is active in [segment]"; "[Named person] holds position [role]"; "[Named instrument] has property [X]." — attributions of a property to a named entity. |
| **C3 — Dated-event claims** | "[Event] occurred on [date]"; "[Instrument] takes effect on [date]"; "[Earnings release] was published [date]." — attributions of an event to a date. |
| **C4 — Quantitative claims** | "[Market] was sized at [X] [currency] in [period]"; "[Firm]'s revenue grew [Y]% over [period]." — attributions of a number to a referent and a period. |
| **C5 — Quoted-statement claims** | "[Named person] said [quoted text] on [date] at [venue]." — attributions of a verbatim statement to a speaker and venue. |
| **C6 — Causal claims** | "[Cause] produced [effect] because [mechanism]"; "[Firm X]'s share loss is driven by [factor]." — attributions of causation. |

A worked rationale on the boundaries:

- C1 vs C2: a citation claim names a document; a named-entity claim names an entity. "Reuters reported that Firm P acquired Firm Q" decomposes into one C1 (the Reuters report, with its attributes) and one C2 (Firm P's activity).
- C3 vs C4: a date on its own is C3; a number on its own is C4. "Firm P reported $X in revenue on date D" decomposes into one C4 (revenue number) and one C3 (reporting date).
- C5 is separated from C1 because a quoted statement has different verification mechanics (transcript existence, speaker attribution at the venue) from a cited document.
- C6 is separated from the rest because causal claims are not individually verifiable — they are evaluated against evidence, not against a primary source. The mitigations are qualitatively different.

### 2.2 The register

```
CONFABULATION RISK REGISTER — ENGAGEMENT MR-2026-Q4-001
Version: 1.0, dated 2026-12-13
Owner: [engagement lead]
Scope: desktop-research outputs from AI-assisted commissions in
       this engagement, specifically the memos produced under
       exercise-01 and routed through exercise-02 verification.
```

**C1 — Citation claims**

| ID | Confabulation mode | Observable signal | Pre-commit mitigation | Routes to |
|---|---|---|---|---|
| C1-M1 | Fabricated publisher | Publisher name does not resolve to a real organisation | Resolve publisher domain + organisation-of-record lookup before promotion | Verify-loop (exercise-02) |
| C1-M2 | Fabricated author on a real publisher | Publisher exists, but author has no byline at the publisher | Author-byline lookup at the publisher's author index | Verify-loop |
| C1-M3 | Real author + real publisher, non-existent title | Author and publisher exist, title produces zero publisher-site results | Retrieve the title from the publisher's own search/archive | Verify-loop |
| C1-M4 | Everything real, URL invented | URL 404s or resolves to a different document | HEAD-check the URL and compare title at the destination | Verify-loop |
| C1-M5 | Everything real, date wrong | Document retrievable but with a different publication date | Compare the memo's cited date against the document's masthead date | Correction-in-place |
| C1-M6 | Everything real, stale access | Document retrievable at the time of model training, 404 now | URL check returns 404 but Wayback Machine resolves | Correction-in-place with Wayback URL |
| C1-M7 | Mis-section citation | Document and date correct, cited section/page does not contain the claim | Open the cited section and read for the claim | Verify-loop |

**C2 — Named-entity claims**

| ID | Confabulation mode | Observable signal | Pre-commit mitigation | Routes to |
|---|---|---|---|---|
| C2-M1 | Fabricated firm | Firm name does not resolve to a registered entity in any jurisdiction's register | Register lookup in the stated jurisdiction | Retract |
| C2-M2 | Real firm, misattributed segment | Firm exists; stated activity is not in its filings or on its site | Firm's own 10-K / annual report / "About" page for scope | Verify-loop |
| C2-M3 | Real firm, outdated role attribution | Firm exists; role attribution reflects a prior organisational state | Firm's current masthead or filings for current role | Correction-in-place |
| C2-M4 | Real person, wrong firm | Person exists; stated employer is incorrect | Person's current public profile or firm's current masthead | Correction-in-place |
| C2-M5 | Fabricated person | Person name does not resolve to any public profile | Cross-check against firm's masthead or professional registries | Retract |
| C2-M6 | Real firm, fabricated product or SKU | Firm exists; stated product does not appear in filings, catalogues, or press | Firm's own product page / catalogue / investor-day deck | Verify-loop |

**C3 — Dated-event claims**

| ID | Confabulation mode | Observable signal | Pre-commit mitigation | Routes to |
|---|---|---|---|---|
| C3-M1 | Fabricated event | Event does not appear in named-event trackers (regulator calendar, press-release aggregators, earnings calendars) | Cross-check the named date in at least one date-of-record source | Retract |
| C3-M2 | Real event, wrong date | Event exists but date differs by one or more days | Compare against the event's own press release or filing | Correction-in-place |
| C3-M3 | Real event, imputed date | Event is real; model imputed a date from context rather than retrieving it | Primary-source date present; if absent, flag `[date-imputed]` and verify | Verify-loop |
| C3-M4 | Real date, wrong jurisdiction | Instrument effective on the cited date in a different jurisdiction than stated | Instrument register entry for jurisdiction confirmation | Correction-in-place |
| C3-M5 | Real date, wrong tier of event | "Final rule" cited when the event was a "proposed rule" on the same date | Instrument type confirmation in the register | Correction-in-place |

**C4 — Quantitative claims**

| ID | Confabulation mode | Observable signal | Pre-commit mitigation | Routes to |
|---|---|---|---|---|
| C4-M1 | Fabricated number | Number does not appear in the cited source | Open the source; search for the number verbatim; verify currency and period match | Retract |
| C4-M2 | Real number, wrong period | Number appears in the source but for a different fiscal or calendar period | Period check against the cited table / line item | Correction-in-place |
| C4-M3 | Real number, wrong scope (segment, geography, consolidated) | Number is a line item in a different cut of the same report | Scope check against the segment/geography header in the source | Correction-in-place |
| C4-M4 | Real number, wrong currency | Number correct in a local currency but reported in a different currency | Currency header check | Correction-in-place |
| C4-M5 | Rounded restatement | Number is a rounded version of the source's figure, no rounding disclosed | Compare precision; round only if the source rounded | Correction-in-place |
| C4-M6 | Analyst-scenario misattribution | Number is from the aggressive or conservative scenario, reported as baseline | Scenario label check in the analyst's table | Correction-in-place |
| C4-M7 | Growth-rate confabulation | CAGR or growth rate computed from inconsistent endpoints | Recompute from the raw endpoints in the source | Correction-in-place |

**C5 — Quoted-statement claims**

| ID | Confabulation mode | Observable signal | Pre-commit mitigation | Routes to |
|---|---|---|---|---|
| C5-M1 | Fabricated quote | Quote does not appear in any transcript, filing, or recording | Transcript search at the stated venue | Retract |
| C5-M2 | Real quote, wrong speaker | Statement exists in a transcript but was made by a different speaker | Speaker-attribution check in the transcript | Correction-in-place |
| C5-M3 | Real quote, wrong venue | Statement exists but at a different venue or on a different date | Venue/date check against the transcript masthead | Correction-in-place |
| C5-M4 | Paraphrase presented as quote | Statement is a paraphrase of a real position; quoted as verbatim | Verbatim match check; if paraphrase, de-quote and attribute | Correction-in-place |
| C5-M5 | Stitched quote | Two real fragments from separate statements combined into one | Segment-by-segment match against the transcript | Retract or de-stitch with disclosure |

**C6 — Causal claims**

| ID | Confabulation mode | Observable signal | Pre-commit mitigation | Routes to |
|---|---|---|---|---|
| C6-M1 | Narrative-fit causation | Causal story fits the narrative; no supporting evidence in the memo | Require at least one piece of supporting evidence per causal claim | Rewrite as hypothesis, route to hypothesis-driven workflow (mod-102) |
| C6-M2 | Reversed direction | Cause and effect swapped in time or logic | Timeline check and mechanism re-read | Correction-in-place |
| C6-M3 | Confounder-neglect | Named cause may be a confounder for a third variable | Enumerate at least one plausible alternative explanation | Rewrite with alternative explanations surfaced |
| C6-M4 | Magnitude mismatch | Named cause insufficient in scale to produce the stated effect | Back-of-envelope sizing check | Correction-in-place or retract |
| C6-M5 | Single-case induction | One client's experience extrapolated to a general claim | Name the single case; de-generalise the claim | Correction-in-place |

### 2.3 How the register is used in the engagement

The register is not an academic taxonomy; it is a **checklist bound to the review step** of every AI-authored memo in the engagement. The operational workflow is:

1. **Atomic-claim extraction (prerequisite).** Each AI-authored memo is decomposed into atomic claims (the same decomposition as exercise-01 §2.3 and exercise-02 §2.2). Each atomic claim is tagged with its C-category.
2. **Signal scan.** For each atomic claim, the reviewer scans against the signals in the register row for that category. Scanning is fast — most signals are visible without reading the source (URL that 404s, absence of a byline, wrong currency header).
3. **Mitigation execution.** Where a signal fires, the reviewer executes the pre-commit mitigation in the register. If the mitigation clears the claim, mark the row `scan-passed`; if it does not, route per the register's "Routes to" column.
4. **Routing to verify-loop.** `Verify-loop` routings open an exercise-02 loop; `Correction-in-place` routings are small enough to execute inline with a note; `Retract` routings remove the claim and log the retraction.
5. **Register update after incident.** When a confabulation mode is observed in the engagement that is not in the register, the register is updated before the next commission. This is the engagement's local learning.

A worked slice of the signal scan on a representative paragraph:

```
AI memo sentence:
  "According to Reuters (2025-03-11), Firm P acquired Firm Q for
   $4.2bn under an all-cash tender."

Atomic claims and category tags:
  (i)   "Reuters" is a C1 publisher. Known-real; C1-M1 cleared.
  (ii)  "2025-03-11" cited date for a Reuters article is a C1 date
        attribute. Check against the Reuters URL masthead (C1-M5).
  (iii) "Firm P acquired Firm Q" is a C2 named-entity activity
        claim. Check against Firm P's 8-K filing (C2-M2) and
        regulator filings (C2-M1 cleared, both firms real).
  (iv)  "$4.2bn" is a C4 quantitative claim. Check against the
        8-K's stated consideration (C4-M1, C4-M4).
  (v)   "All-cash tender" is a C2 attribute of the transaction
        structure. Check against the tender offer document
        (C2-M6: product/structure attribute).

Scan outcome on this sentence:
  C1 date [C1-M5]       — Reuters article at the URL shows
                          "Updated 2025-03-12"; original 2025-03-11
                          confirmed in masthead. Cleared.
  C2 activity [C2-M2]   — Firm P 8-K confirms the acquisition.
                          Cleared.
  C4 number [C4-M1]     — 8-K lists consideration of $4.15bn plus
                          assumed debt; "$4.2bn" is a rounded
                          restatement. Trigger C4-M5; correct to
                          "$4.15bn plus assumed debt." Correction-
                          in-place.
  C2 structure [C2-M6]  — 8-K confirms all-cash tender. Cleared.
```

One sentence, one correction-in-place, four clearances. The register makes the correction visible and inexpensive; without it, the rounded number survives into the deliverable because "basically right" is the default disposition.

### 2.4 Decision rationale

Four design choices in this register deserve explicit defence:

**Why six categories and not twelve.** A larger taxonomy improves precision but destroys adoption. Reviewers stop using a register whose categorisation is itself a tax. Six categories is the smallest number that covers typical competitive-intelligence output; a scientific-literature engagement would expand C1 (citations have more structure in that context), a market-research engagement might expand C4 (more quantitative sub-modes). The size of the taxonomy should match the review budget, not aim for completeness in the abstract.

**Why "observable signal" is a separate column.** A register that pairs "failure mode" with "mitigation" skips the step where the reviewer actually detects the failure. Signals are the detection step: they name *what the reviewer sees* that indicates the mode is present. A signal-less register is a register that can only be used by someone who already knows the claim is wrong.

**Why mitigations are pre-commit, not post-incident.** A post-incident mitigation is how a wrong claim is corrected after it ships. A pre-commit mitigation is how a wrong claim is prevented from shipping. The register focuses on pre-commit because the cost of a shipped bad claim (retraction, trust damage, possible regulatory exposure) is an order of magnitude higher than the cost of the pre-commit check.

**Why C6 (causal claims) route to the hypothesis-driven workflow.** Causal claims are not falsifiable by checking a single source. They are hypotheses that require a design — the design is covered in mod-102. The register's job for C6 is to recognise the category and route; the register's job is not to resolve causation inside the research workflow. Any register that promises to resolve causal claims from AI output is overclaiming.

---

## Implementation

The learner builds a register for their own engagement class. The implementation is a single file with a disciplined scope.

1. **Scope the register.** Name the engagement (or the engagement class) the register covers. A register scoped to "all AI output" is too broad; a register scoped to "desktop-research memos for competitive intelligence in [sector]" is operable.
2. **Adopt or adapt the six categories.** C1–C6 are the baseline. Adaptation requires a short note on why the engagement class needs a different categorisation (e.g., a scientific-literature engagement expands C1 into C1a–C1c for different citation types).
3. **Populate each category with modes.** A mode is a named failure pattern; the test is "would a reviewer recognise this one as distinct from the next?" Fewer well-defined modes beat more vaguely-defined ones.
4. **Write a signal for every mode.** A signal is what the reviewer *sees*. "The claim is wrong" is not a signal; "the URL returns 404" is.
5. **Write a pre-commit mitigation for every mode.** The mitigation is an action: lookup, retrieval, comparison, recompute. "Be careful" is not a mitigation.
6. **Write a routing for every mode.** `Verify-loop`, `Correction-in-place`, `Retract`, or `Rewrite-as-hypothesis`. No un-routed modes.
7. **Add the signal-scan workflow.** A short section at the top names how the register is used in review (prerequisite claim extraction, scan, mitigation, routing).
8. **Version the register.** `Version: 1.0, dated [YYYY-MM-DD]`. Engagements that observe new modes bump the version and log the trigger incident.

A submission is ready when the register is populated for the engagement's categories, every mode has all four columns filled, and the signal-scan workflow is bound to the engagement's review step.

---

## 3. Validation steps

These checks apply to the learner's register, not to this reference solution.

1. **Six (or deliberately-adapted) categories, exhaustive and mutually exclusive.** A test atomic claim should land in exactly one category. A claim that lands in zero categories or two categories indicates a boundary that needs fixing.
2. **Every mode has all four columns.** ID, mode, signal, mitigation, routing. No blank cells.
3. **Signals are observable without reading the source.** A signal that requires reading the source is a mitigation, not a signal. The whole point of the signal column is fast triage.
4. **Mitigations are actions, not attitudes.** "Be sceptical" is not a mitigation. "Open the source and search for the number verbatim" is.
5. **Routings name a downstream workflow.** `Verify-loop`, `Correction-in-place`, `Retract`, `Rewrite-as-hypothesis`. No ad-hoc routings.
6. **C6 (causal) routes to the hypothesis-driven workflow.** Causal claims are not resolvable in the research workflow and must route out.
7. **Workflow binding is named.** The register's signal-scan step is bound to the engagement's review step; a register that is not bound to a workflow is a document, not a control.
8. **Versioning is present.** Version number, date, owner, scope. Un-versioned registers decay silently.
9. **At least two modes per category.** A category with one mode either does not need to exist or is under-decomposed.
10. **No "miscellaneous" category.** A miscellaneous bucket is where modes go to not be mitigated. If a mode does not fit, extend a category or define a new one.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 14+/20 with no single zero in dimensions 1, 3, 4, or 7.

| # | Dimension | 0 = absent | 1 = present but shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Category design** | Ad-hoc list | Mostly MECE | Exhaustive at memo-scope, mutually exclusive at claim-scope, boundary rationale written |
| 2 | **Mode specificity** | "Hallucination" at the mode level | Named failure patterns, some overlap | Each mode distinct, recognisable from its signal alone |
| 3 | **Signal observability** | Signals require reading the source | Signals partly fast-triage | All signals observable without opening the primary source |
| 4 | **Mitigation operability** | "Be careful" | Partial action verbs | Every mitigation is a named action with a named target |
| 5 | **Routing completeness** | Some modes un-routed | All routed but to generic buckets | Every mode routes to a named downstream workflow |
| 6 | **Workflow binding** | Register not bound to review | Bound informally | Signal-scan step bound to the engagement's review checklist |
| 7 | **Versioning** | None | Date only | Version + date + owner + scope + trigger log |
| 8 | **Coverage per category** | Several categories under-populated | All ≥ one mode | All ≥ two modes with observable signals |
| 9 | **Causal-claim handling** | C6 modes treated as resolvable in the register | C6 present but routing unclear | C6 routes to hypothesis-driven workflow explicitly |
| 10 | **Reviewer round-trip** | Reviewer cannot execute from the register alone | Reviewer can execute with context | Reviewer can execute every mitigation from the register alone |

Score template:

```
Category design             /2
Mode specificity            /2
Signal observability        /2
Mitigation operability      /2
Routing completeness        /2
Workflow binding            /2
Versioning                  /2
Coverage per category       /2
Causal-claim handling       /2
Reviewer round-trip         /2
                           ────
Total                      /20
```

---

## 5. Common mistakes

- **"Hallucination" as a mode.** The single mode is the single mitigation: "verify everything." It is not operable. Decompose into named modes.
- **Signals that are not observable.** A signal that requires reading the source is a mitigation. The signal column should give the reviewer the triage decision cheaply.
- **Mitigations that are attitudes.** "Be sceptical," "consider carefully," and "apply judgement" are not mitigations. Mitigations are verbs with objects.
- **Ad-hoc routings.** Routings must land in a named downstream workflow (verify-loop, correction-in-place, retract, rewrite-as-hypothesis). "Review" is not a routing.
- **Missing C6 or misplacing C6.** Causal claims routinely look like factual claims. A register without C6 absorbs causation into C2 or C4, both of which have factual-verification mitigations that will mislead. C6 must exist and must route out.
- **A miscellaneous category.** The bucket for "doesn't fit" is where the next failure mode will hide. If a mode doesn't fit, grow the taxonomy.
- **One-mode categories.** A category whose contents are a single mode is almost always under-decomposed. Open it up or merge the mode into its neighbour.
- **No versioning.** Registers decay. An un-versioned register is one that has not been updated in a year and no one knows that.
- **No workflow binding.** A register unsigned by the engagement's review step is a document. The point of the register is to be a control.
- **Overclaiming.** A register that promises to prevent all confabulation is overclaiming. The register promises to make confabulation visible and route it; the model's behaviour is not changed by the register's existence.
- **Confusing the register with the verification loop.** The register is a triage control; the verification loop is a deep check for a specific claim. The register routes to the loop; neither replaces the other.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0)** — `MAP-5.1` (identify and catalogue AI-specific risks introduced in context) and `MANAGE-1.3` (prioritise and plan mitigations). The register is the engagement-level instantiation of MAP-5.1's catalogue function; the routings realise MANAGE-1.3's prioritisation. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — relevant risks named in the register: `ML06` (AI Supply-Chain Attacks, where poisoned upstream data produces plausible-but-wrong claims; mapped to C1-M6 stale access and parts of C4), `ML08` (Model Skewing, mapped to C3 and C4 modes involving stale facts), and `ML09` (Output Integrity Attack, the general case for the whole register). <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — `AML.T0051: LLM Prompt Injection` is the vector for several C1 and C5 modes where a poisoned retrieved document steers the assistant's quotation or citation; the register's signal-scan step is the layered defence at the deliverable boundary. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- The engagement-specific category adaptations (scientific literature vs. market research vs. regulatory intelligence).
- Observed-in-practice modes from the engagement's own incident log; the register's value increases as it absorbs local experience.
- The engagement's review checklist that the signal-scan step is bound to.

The register pattern borrows from classical reliability engineering (FMEA — Failure Mode and Effects Analysis) and from security threat registers. This solution does not cite a specific paginated edition of either canon to avoid misattribution; the technique as described is standard across published risk-management primers and the learner is expected to cross-reference whatever source their firm uses.
