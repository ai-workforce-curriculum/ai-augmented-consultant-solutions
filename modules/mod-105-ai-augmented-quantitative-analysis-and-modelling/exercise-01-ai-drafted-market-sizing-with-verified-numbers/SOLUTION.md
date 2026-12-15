# Exercise 01 — AI-Drafted Market Sizing with Verified Numbers — Solution

> Reference solution for `mod-105-ai-augmented-quantitative-analysis-and-modelling/exercise-01-ai-drafted-market-sizing-with-verified-numbers`.
>
> This is a **design exercise with a runnable artifact**. The learner's deliverable is a market-sizing model (top-down **and** bottom-up), a **source register** that ties every input number to a primary citation, and a **reconciliation note** that explains the gap between the two sizings. Grade on the traceability of each number and on the honesty of the reconciliation, not on the size of the market.

---

## 1. Solution overview

A market-sizing deliverable fails in exactly one way that matters: a number on a client slide cannot be traced back to a primary source. The number could be right, wrong, out-of-date, misread, or invented — all five produce the same on-slide artifact, and only the source register distinguishes them. AI-drafted sizings make this failure mode easier to commit (the assistant will propose plausible numbers with plausible-looking citations) and harder to detect (the prose is fluent, the arithmetic is internally consistent, and the citations may not exist at all).

The **draft-then-verify** pattern inverts the usual AI-assisted flow:

1. **The AI drafts the structure, not the numbers.** Top-down segmentation, bottom-up build-up, assumption list, cross-check logic — the assistant produces the *shape* of the model. Numbers are placeholders.
2. **The human (not the assistant) sources every input.** Each cell in the model is backed by a row in `sources.csv` with publisher, title, section/page, date, URL, retrieved-date, and the extracted raw figure. No source, no cell.
3. **Top-down and bottom-up are built independently and reconciled.** Two sizings of the same market, from different data substrates, produce a gap. The gap — not either number on its own — is the headline, because the gap's size and direction are what a reviewer can actually interrogate.
4. **AI assists verification by cross-reading, not by sourcing.** Once the human has populated `sources.csv`, the assistant can re-read each primary source and challenge the extracted figure. The assistant is used as a second pair of eyes, not as the first.

This is the engagement-level instantiation of **NIST AI RMF** `MEASURE-2.5` (validate AI-generated information against independent sources before relying on it) and `MANAGE-2.3` (route uncertainty to humans). It is a direct mitigation against **OWASP ML Top 10 ML09 — Output Integrity Attack** (poisoned retrieval producing confident but false market numbers) and against **MITRE ATLAS AML.T0051 — LLM Prompt Injection** vectors reaching the sizing pipeline through adversarial content in web-scraped reports.

A single-shot AI sizing is the thing to avoid: "Size market X" → a glossy TAM/SAM/SOM paragraph with no cited inputs. The exercise is explicitly the opposite discipline.

---

## 2. Worked answer

### 2.1 Scope the sizing before any number is produced

Every market-sizing engagement has an implicit question that is almost never the explicit question. "How big is the market for X?" decomposes into at least seven sub-questions whose answers change the number by an order of magnitude. The scope note — written by the human, verbatim to the assistant — pins them down.

```
SIZING SCOPE — MSZ-2026-Q4-001

SPONSOR
  [Client]'s head of corporate development, preparing a Q4 2026
  investment committee review on entering [segment X].

SIZING QUESTION
  What is the serviceable addressable market (SAM) for [product/service]
  sold to [customer type] in [geography] in [reporting year], expressed
  in [currency], at [price-realization point: list price / net of discount /
  net of discount and churn], under the definition given below?

DEFINITIONS (load-bearing; every number ties to these)
  PRODUCT        [precise definition, including boundary cases that are in
                  and out — e.g., "SaaS subscription with named-user pricing,
                  excluding consumption-based variants"]
  CUSTOMER       [precise definition — e.g., "mid-market firms with 250 to
                  2,500 FTEs, excluding public sector and regulated utilities"]
  GEOGRAPHY      [primary country/region, with explicit secondary scope]
  PERIOD         [e.g., "calendar year 2025 actuals, calendar year 2026 forward"]
  CURRENCY       [currency, and FX rate + source for conversions]
  PRICE POINT    [list / discount-adjusted / net-of-churn — pick one]

OUTPUT
  Three numbers, each with a one-paragraph derivation and inline source
  refs to rows in sources.csv:
    TAM   — total addressable, upper bound under broadest reasonable scope
    SAM   — serviceable addressable, under the definitions above
    SOM   — serviceable obtainable, under a stated market-share assumption
            with a cited analog

  Two methodologies, run independently:
    TOP-DOWN     — start from a published market total, apply filters
                   derived from the definitions above
    BOTTOM-UP    — start from an enumerable population (firms, seats,
                   transactions), apply price × attach-rate × penetration

  A reconciliation note that explains the gap.

EVIDENCE STANDARDS
  Every input number is a row in sources.csv with:
    source_id | publisher | title | section_or_page | date | url |
      retrieved | raw_figure | raw_units | notes
  No cell in the model is populated from assistant memory. If the
  assistant surfaces a candidate number, it is treated as a lead,
  not as a source — the lead is run to its publisher and the row
  is created from the primary document.

PROHIBITIONS
  - Do not invent analyst names, report titles, publication dates,
    URLs, or numbers.
  - Do not round intermediate numbers. Round only the three final
    outputs, and record the rounding rule.
  - Do not restate a published number in different units without
    showing the conversion and citing the FX or unit source.
  - Do not use an analog firm's market share as the SOM assumption
    without naming the analog and defending the comparability.

OUT-OF-DATE HANDLING
  If a source is older than [staleness threshold, e.g. 18 months],
  flag the cell with `[stale]` and record the search attempt for
  a newer primary. Do not replace a stale primary with a confident
  guess.
```

Four features of this scope are load-bearing and every learner scope should preserve them:

- **Price-realization point.** A SAM at list price, a SAM net of discount, and a SAM net of discount and churn differ by 20–60% in most software and services markets. Not fixing this upfront produces a reconciliation that is actually a definitions fight.
- **Top-down and bottom-up as independent runs.** If the bottom-up is calibrated to match the top-down (or vice versa) the reconciliation is tautological and the gap-as-headline discipline is lost.
- **Source-ID discipline.** Every cell carries a `source_id` that resolves to a row in `sources.csv`. Un-sourced cells block submission.
- **Lead vs. source distinction.** The assistant can name candidate publishers and candidate numbers. That is a lead. It becomes a source only after the human has fetched the primary document and populated the `sources.csv` row from it.

### 2.2 Build the top-down sizing

Top-down starts from a published market total and applies filters to land on the SAM. The classic failure mode is to accept the published total at face value and stack three dubious filters on top of it, each with a one-line justification, and declare the output defensible. The discipline below forces the opposite: the published total is interrogated first, and each filter is a cell with a source.

**Top-down template (illustrative, with placeholder numbers; every `S-xx` resolves to a source register row):**

```
TOP-DOWN BUILD — MSZ-2026-Q4-001

A. Published market total (TAM-candidate)
   [Publisher], [Report title], [Year of data], [Geography]
   Raw figure:  [currency] [X.XXX] billion
   Source:      S-01
   Notes:       [Publisher] defines the market as [definition]. Boundary
                comparison vs our scope note:
                  — PRODUCT overlap:  [in scope by X%, out by Y%]
                  — CUSTOMER overlap: [in scope by X%]
                  — GEOGRAPHY:        [matches / subset / superset]
                  — PERIOD:           [matches / adjust via growth rate to
                                       our target period, S-02]

B. Filter 1 — PRODUCT boundary adjustment
   Applied factor:  [P%]
   Rationale:       [one line]
   Source:          S-03 (analyst segmentation) or derived (show math)
   Running figure:  [currency] [Y.YYY] billion

C. Filter 2 — CUSTOMER segment filter
   Applied factor:  [C%]
   Rationale:       [one line]
   Source:          S-04 (national statistics agency on firm-size
                     distribution) or derived
   Running figure:  [currency] [Z.ZZZ] billion

D. Filter 3 — PRICE-REALIZATION adjustment
   List-to-net discount applied: [D%]
   Churn-adjusted:                [K%]
   Source:                        S-05 (reference customer contract set
                                    OR analyst "net revenue retention"
                                    benchmark)
   Running figure:                [currency] [W.WWW] billion

E. SAM (top-down)
   [currency] [W.WWW] billion, as of [effective date], at [price point].

F. SOM (top-down, under a stated share assumption)
   Share assumption: [S%] of SAM over [horizon], anchored to
                     [analog firm X]'s observed share in [analog market Y]
                     over [analog period Z].  Source: S-06.
   SOM:              [currency] [V.VVV] billion.
```

Three observations about this build that a reviewer should be able to confirm:

- **Every filter has a source** — no filter is "industry judgment" without a citable anchor. "Reference customer contracts" is a valid source when the client provides them, but the `sources.csv` row still records *which* customers and *what effective date*.
- **The published total's definition is diffed against the scope note.** This is the most skipped step and the one that most often produces an order-of-magnitude error. If the publisher's PRODUCT definition is twice as broad as the engagement's, the TAM-candidate is roughly twice too large before any filter is applied.
- **SOM's share anchor is a named analog.** "We'll target 5% share" with no analog is a wish. "Firm X took 4.7% of analog market Y over three years" with a source is a defensible assumption, and the reviewer can interrogate the comparability.

### 2.3 Build the bottom-up sizing

Bottom-up starts from a counted or published population (firms, seats, transactions, visits, devices) and multiplies through price and attach to land on the same SAM. The two sizings are built in parallel; the human does not look at the top-down result while finalizing the bottom-up build.

**Bottom-up template (illustrative):**

```
BOTTOM-UP BUILD — MSZ-2026-Q4-001

A. Addressable population
   [Entity being counted], [geography], [year]
   Raw count:   [N] [entities]
   Source:      S-10 (national statistics, trade association, or
                 regulator)
   Scope filter: [exclusions applied, each cited]
   Filtered:    [M] entities

B. Average unit of consumption
   Unit:         [seats per firm | transactions per year | devices per
                  household | ...]
   Average:      [U]
   Distribution: [median, p10, p90 — matters for sensitivity]
   Source:       S-11 (survey, platform usage report, customer sample)

C. Price per unit
   List:         [currency] [L]
   Net of discount: [currency] [L × (1 − D)]
   Source:       S-12 (platform pricing page retrieved [date],
                 analyst benchmark, or contract sample)

D. Attach / penetration
   Attach rate today: [A%]
   Target period attach: [A'%]
   Source:       S-13 (industry survey OR analog category penetration
                 curve)

E. SAM (bottom-up)
   = M × U × L_net × A'%
   = [currency] [B.BBB] billion
```

The bottom-up's failure modes are different from the top-down's: the entity count is usually the right order of magnitude (national statistics are reliable); the average unit of consumption is where the model lives or dies (seat counts per firm, transactions per customer, devices per household — the distribution is wide and the mean is often wrong). The template records the distribution, not only the mean, so the sensitivity exercise in exercise-04 has something to pull on.

### 2.4 Reconcile top-down vs. bottom-up (the headline)

Running the two independently produces two SAM numbers. They will differ. The gap — expressed as a percentage of the smaller of the two, with direction — is the output a client reviewer wants to see first.

```
RECONCILIATION — MSZ-2026-Q4-001
Produced: 2026-12-14

Top-down SAM    = [currency] W.WWW billion   (§2.2)
Bottom-up SAM   = [currency] B.BBB billion   (§2.3)
Gap             = (W − B) / min(W, B) = [G%]
Direction       = top-down [higher | lower] than bottom-up

GAP DECOMPOSITION
  Expressed as a bridge from bottom-up to top-down:

    B.BBB    bottom-up SAM
    + [+/−]  product-boundary definition difference:
              top-down publisher counts [X] which our bottom-up excludes
              because [...]. Source refs: S-01 vs. the scope note.
    + [+/−]  customer-segment definition difference:
              top-down publisher uses firms-with-N-FTE threshold [X];
              bottom-up uses [Y]. Source refs: S-04 vs. S-10.
    + [+/−]  price-point difference:
              top-down applied D=[D1] (S-05); bottom-up used D=[D2] (S-12).
    + [+/−]  period difference:
              top-down figure is calendar [Yr1]; bottom-up is [Yr2];
              bridge applied via growth rate from S-02.
    + [+/−]  residual (unexplained gap)
    ───────
    W.WWW    top-down SAM

RECOMMENDED REPORT NUMBER
  The report headline is either (a) the lower of the two with the gap
  disclosed, (b) the midpoint with the gap disclosed, or (c) a range
  (bottom-up SAM to top-down SAM). The choice depends on the sponsor's
  decision threshold.

  For MSZ-2026-Q4-001, the sponsor's decision threshold is [...]. The
  gap is [G%], which is [larger | smaller] than the sponsor's decision
  threshold of [T%]. Recommended report format: [chosen format], with
  the reconciliation bridge as a backup exhibit.

OPEN QUESTIONS
  - Can the sponsor supply a contract sample that collapses the
    price-point difference?
  - Is there a more recent primary than S-10 (addressable population)
    to collapse the period difference?
  - Is the residual gap large enough to indicate a definition error
    that has not been identified?
```

The reconciliation bridge is the single artifact a reviewer should spend the most time on. A gap of 10% with every bucket explained is a strong deliverable. A gap of 50% with "residual" absorbing most of it is a flag that the definitions are not as clean as the scope note claims, and the sizing is not yet shippable.

### 2.5 Verification pass with AI as second reader

Once the human has populated `sources.csv` and both builds are complete, the assistant is used to challenge the extraction — not to source it. The pattern is deliberate and adversarial.

```
AI VERIFICATION PROMPT (verbatim, run per source)

You are verifying one row of a market-sizing source register. You will
not add information, generate missing figures, or fill blanks. You will
only challenge what the human extracted against the primary source.

INPUT
  source_id:      [S-xx]
  publisher:      [...]
  title:          [...]
  section_or_page:[...]
  date:           [...]
  url:            [...]
  retrieved:      [...]
  raw_figure:     [...]
  raw_units:      [...]
  notes:          [...]
  context:        [the sentence/table in the model that uses this
                    source]

TASK
  Open the primary at the URL above. Locate the section or page named.

  Return one of:
    CONFIRMED    — figure matches the primary at the cited section,
                   units match, period matches
    FIGURE-MISMATCH   — figure differs; report the primary figure and
                        the delta
    UNITS-MISMATCH    — units differ; report the primary units
    PERIOD-MISMATCH   — period differs; report the primary period
    CITATION-BAD      — the section/page does not contain this claim;
                        report what the section actually says
    NOT-FOUND         — the URL does not resolve, is paywalled, or
                        the document has changed since retrieval
    OUT-OF-SCOPE      — the primary's definition does not match the
                        scope-note definition for this input

REPORT FORMAT
  one line: VERDICT | primary_figure | primary_period | notes

PROHIBITED
  - Do not substitute a different source.
  - Do not "correct" the figure using your own knowledge.
  - Do not downgrade CITATION-BAD to CONFIRMED because the figure
    "sounds right."
```

Any row that comes back `FIGURE-MISMATCH`, `UNITS-MISMATCH`, `PERIOD-MISMATCH`, `CITATION-BAD`, `NOT-FOUND`, or `OUT-OF-SCOPE` is held back from the build until the human has re-sourced it. `CITATION-BAD` in particular is the signature of a fabricated or stale citation the assistant produced earlier in the drafting flow — exactly the failure the draft-then-verify pattern is written to catch.

### 2.6 Decision rationale

Five design choices in this solution deserve explicit defence:

**Why the assistant drafts structure, not numbers.** Numbers from an assistant arrive with model-level confidence that is uncorrelated with correctness. Structure (TAM/SAM/SOM, top-down vs. bottom-up, scope-note fields, the reconciliation bridge) is the low-risk, high-value contribution: the model knows how sizings are usually built, and the human can inspect the shape before any number is at risk.

**Why top-down and bottom-up are built in parallel, not in series.** Building bottom-up first and then "cross-checking" against top-down (or vice versa) collapses the two into one — because the second build is calibrated to match the first and the gap disappears. Parallel independent builds preserve the gap, and the gap is the thing that disciplines the deliverable.

**Why the gap is the headline.** A single SAM number is a claim; a gap is a diagnosis. Reviewers can interrogate a gap decomposition in a way they cannot interrogate a single number. The gap also gives the sponsor a way to ask smaller, cheaper questions ("can we close the price-point difference by looking at contract samples?") instead of commissioning a second sizing from scratch.

**Why AI verification is adversarial.** Letting the assistant "help" at the verification step by filling blanks reintroduces the exact failure the exercise is designed to prevent. The verification prompt is deliberately a six-way verdict with no "best effort" fallback. A row that cannot be verified cleanly is held back, not softened.

**Why the SOM share anchor must be a named analog.** "We'll target X% share" is a frequently-cited sentence in consulting decks and is frequently indefensible. Forcing a named analog with a cited share (and a comparability defence) converts a wish into an assumption that can be interrogated. The sensitivity exercise (exercise-04) will pull on this assumption directly.

---

## Implementation

The learner applies the pattern to their own sizing question. The deliverable is a directory with the artifacts below. A template skeleton is given here; the learner fills values and sources.

### File layout

```
engagement-folder/
├── scope-note.md          § 2.1   human-written, verbatim to assistant
├── sources.csv            § 2.1   every input number, one row per
├── top-down-build.md      § 2.2   top-down SAM derivation
├── bottom-up-build.md     § 2.3   bottom-up SAM derivation
├── reconciliation.md      § 2.4   gap + decomposition + report choice
├── ai-verification-log.md § 2.5   one entry per source, verdicts
└── consolidated-sizing.md         three numbers, references, gap, scope
```

### sources.csv (header row; the learner populates rows)

```csv
source_id,publisher,title,section_or_page,date,url,retrieved,raw_figure,raw_units,notes
S-01,,,,,,,,,
S-02,,,,,,,,,
```

Column discipline:

- `source_id` is the primary key referenced from every model cell.
- `publisher` and `title` are the two fields that make a fabricated citation hardest to disguise. Bare URLs do not satisfy this column.
- `date` is the publication date of the primary, not the retrieval date. `retrieved` is the retrieval date.
- `raw_figure` and `raw_units` record the figure *as the primary reports it*, before any unit conversion or restatement. Conversions happen downstream, with their own source for the conversion factor.
- `notes` records any boundary ambiguity (what the primary includes/excludes, how its definition diffs against the scope note).

### Minimal `top-down-build.md` skeleton

```
TOP-DOWN BUILD — [sizing-id]
Effective date: [...]
Currency: [...]

A. Published market total (TAM-candidate)
   Source: S-??
   Raw figure: [...] [units]
   Definition diff vs scope note:
     - PRODUCT:  [...]
     - CUSTOMER: [...]
     - GEOGRAPHY: [...]
     - PERIOD:    [...]

B. Filter 1 — [name]
   Factor: [X%]
   Source: S-??
   Rationale: [one line]
   Running: [...]

... (repeat per filter)

E. SAM (top-down): [...]
F. SOM (top-down):
   Share anchor: [analog] [period] [share%]  Source: S-??
   SOM: [...]
```

### Minimal `bottom-up-build.md` skeleton

```
BOTTOM-UP BUILD — [sizing-id]

A. Addressable population: N = [...]              Source: S-??
   Scope filters applied: [...] → M = [...]       Sources: S-??, S-??
B. Average unit of consumption: U = [...]         Source: S-??
   Distribution (median, p10, p90): [...]
C. Price per unit: L = [...] (list), L_net = [...] (net)   Sources: S-??, S-??
D. Attach / penetration: A = [...]                Source: S-??
E. SAM (bottom-up) = M × U × L_net × A = [...]
```

### Minimal `reconciliation.md` skeleton

```
RECONCILIATION — [sizing-id]

Top-down SAM:   [...]
Bottom-up SAM:  [...]
Gap:            [G%]  ([direction])

Bridge from bottom-up to top-down:
  [+/−] product-boundary diff:    [...]   Sources: [S-?? vs S-??]
  [+/−] customer-segment diff:    [...]
  [+/−] price-point diff:         [...]
  [+/−] period diff:              [...]
  [+/−] residual:                 [...]

Recommended report format: [lower + gap | midpoint + gap | range]
Rationale vs sponsor decision threshold: [...]
```

### Minimal `ai-verification-log.md` skeleton

```
AI VERIFICATION LOG — [sizing-id]

| source_id | verdict | primary_figure | primary_period | notes |
|-----------|---------|----------------|-----------------|-------|
| S-01      | CONFIRMED | [...]        | [...]           | [...] |
| S-02      | FIGURE-MISMATCH | [...]  | [...]           | [...] |
| ...       |         |                |                 |       |

RESOLUTION
  S-02 held back; re-sourced from [...] on [...], new row S-02B in
  sources.csv, model updated, re-verified.
```

A submission is ready when the engagement folder contains all seven files, every model cell references a `source_id` present in `sources.csv`, and every row in `sources.csv` has a verdict row in `ai-verification-log.md`.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference.

1. **Scope note is complete and present.** Six definition fields (PRODUCT, CUSTOMER, GEOGRAPHY, PERIOD, CURRENCY, PRICE POINT) are populated. A scope note missing PRICE POINT is a fail.
2. **Every model cell carries a `source_id`.** Spot-check five randomly selected cells across both builds — each resolves to a row in `sources.csv`.
3. **`sources.csv` columns are populated.** `publisher`, `title`, `section_or_page`, `date`, `url` are all present. Bare URLs without publisher/title/date fail the check.
4. **Top-down and bottom-up are independent.** The two builds were produced in parallel. A reviewer asking "which did you build first and how did you cross-check" gets an answer consistent with independence — not "I built bottom-up and tweaked it to match."
5. **Reconciliation has a decomposed bridge.** Every bucket (product, customer, price, period, residual) has a signed value and a source reference. A reconciliation that is only `Gap = X%` without decomposition is incomplete.
6. **Residual gap is plausibly small.** If the residual bucket is larger than the explained buckets, the definitions are not clean. The submission flags this and proposes a next step.
7. **AI verification log is present and complete.** One row per source. Non-`CONFIRMED` verdicts have a resolution.
8. **SOM share anchor is a named analog with a citation.** A SOM derived from an unsupported share assumption fails the check.
9. **No post-cutoff or stale figures are promoted silently.** Figures older than the scope note's staleness threshold are tagged `[stale]` and either refreshed or carried forward with disclosure.
10. **Three headline numbers are reported with a gap.** TAM, SAM, SOM each carry the gap-aware qualifier agreed in §2.4 (lower-plus-gap, midpoint-plus-gap, or range).

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 16+/24 with no single zero in dimensions 1, 3, 5, or 8.

| # | Dimension | 0 = absent | 1 = present but shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Scope note discipline** | Freeform question, no definitions | Some definitions, missing price point or period | All six definition fields, including PRICE POINT and staleness threshold |
| 2 | **Source register coverage** | Many cells unsourced | Every cell sourced but `sources.csv` has bare URLs | Every cell sourced; every row has publisher, title, section, date, URL, retrieved-date, raw figure, raw units |
| 3 | **Top-down build** | Single filter, no definition diff | Multiple filters, thin rationale | Filters each cited, publisher-vs-scope definition diff applied, SOM share anchored to a named analog |
| 4 | **Bottom-up build** | Point estimates only | Means recorded, no distribution | Population, unit of consumption (with distribution), price, attach — each cited; distribution recorded for sensitivity |
| 5 | **Independence of the two builds** | Bottom-up calibrated to top-down | Mild cross-contamination | Two builds produced in parallel; gap preserved |
| 6 | **Reconciliation bridge** | Gap stated, not decomposed | Gap decomposed into two buckets | Full five-bucket bridge (product, customer, price, period, residual) with signed values and source refs |
| 7 | **Residual honesty** | Residual larger than explained buckets, not flagged | Residual flagged but no next step | Residual flagged, named, and routed (e.g., contract sample to collapse price-point diff) |
| 8 | **AI verification log** | Absent | One or two spot verifications | One verdict per source; non-`CONFIRMED` rows resolved |
| 9 | **SOM share anchor** | Unsupported share | Named analog without defence | Named analog, cited share, comparability defence |
| 10 | **Report-format choice** | Single number, no gap disclosed | Number plus gap, no choice rationale | Lower/midpoint/range choice justified against the sponsor's decision threshold |
| 11 | **Staleness handling** | Stale figures promoted silently | Flagged but not refreshed | Flagged, refreshed or carried forward with explicit disclosure |
| 12 | **Reviewer round-trip** | Reviewer cannot trace a number | Reviewer can trace with effort | Reviewer can trace every output number to a `source_id` in under two minutes |

Score template:

```
Scope note discipline               /2
Source register coverage            /2
Top-down build                      /2
Bottom-up build                     /2
Independence of the two builds      /2
Reconciliation bridge               /2
Residual honesty                    /2
AI verification log                 /2
SOM share anchor                    /2
Report-format choice                /2
Staleness handling                  /2
Reviewer round-trip                 /2
                                   ────
Total                              /24
```

---

## 5. Common mistakes

- **Letting the assistant source the numbers.** The entire pattern is built to prevent this. The assistant produces leads; the human sources. A cell populated from assistant memory is a fabrication risk.
- **Accepting the published total at face value.** The publisher's PRODUCT / CUSTOMER / GEOGRAPHY / PERIOD definition almost never matches the engagement's. The definition diff against the scope note happens before any filter is applied.
- **Calibrating the bottom-up to match the top-down.** Collapses the gap and loses the diagnostic. Two builds stay independent until the reconciliation step.
- **Treating "industry judgment" as a source.** `sources.csv` has no `industry-judgment` column. Every input resolves to a cited primary or a client-supplied artifact with provenance.
- **Bare URLs.** A URL without publisher, title, and date is an un-auditable citation. Fabricated URLs are hardest to catch under this format.
- **Rounding intermediate numbers.** Rounding compounds. Only the final three reported outputs are rounded, and the rounding rule is recorded.
- **Unit conversions without a cited factor.** "$X billion" ≠ "€X billion"; converting without citing the FX source and date obscures a dependency that can move the SAM by 10–20%.
- **A SOM share plucked from the air.** "We'll target 5%" with no analog is a wish. The named-analog rule in §2.2 is non-negotiable.
- **Silently promoting a stale figure.** Figures older than the staleness threshold carry a `[stale]` tag and either get refreshed or get disclosed in the reconciliation.
- **Letting the gap stay in a "residual" bucket.** A residual larger than the explained buckets means the definitions are wrong, not that the model is approximate. Shrink the residual before shipping.
- **Shipping a single SAM number with no gap disclosed.** The gap is the headline. A single number without the gap is a weaker deliverable than a range with the gap decomposed.
- **Skipping AI verification on `agreed`-looking rows.** The verification pass exists to catch exactly the rows that look fine. Two internally-consistent memos can agree on a fabricated primary.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0)** — `MEASURE-2.5` on validating AI-generated information against independent sources before reliance; `MANAGE-2.3` on routing uncertainty to humans. The draft-then-verify pattern is the sizing-level instantiation of both. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — `ML09: Output Integrity Attack` names the risk that a retrieval source produces plausible but incorrect outputs. Source-register discipline plus adversarial AI verification reduces the probability that a poisoned or fabricated figure survives into the deliverable. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — `AML.T0051: LLM Prompt Injection` covers the vector by which a maliciously crafted retrieved document steers an assistant's output. Keeping the assistant on the structure-and-verification side of the workflow (not the sourcing side) narrows the injection surface for the sizing step. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference deliberately does not invent):

- The engagement's sizing question, sponsor context, scope, and decision threshold.
- The concrete primary sources (publisher, title, section, date, URL, retrieval date, raw figures and units).
- The analog firm and analog market used to anchor the SOM share assumption.
- The reconciled report number(s) at the chosen format (lower + gap, midpoint + gap, or range), and the gap decomposition against the sponsor's decision threshold.

The top-down / bottom-up / reconciliation pattern is a standard market-sizing technique across consulting methodology; this solution does not cite a specific paginated edition of that literature to avoid misattribution, and the learner is expected to cross-reference whatever sizing canon their firm uses.
