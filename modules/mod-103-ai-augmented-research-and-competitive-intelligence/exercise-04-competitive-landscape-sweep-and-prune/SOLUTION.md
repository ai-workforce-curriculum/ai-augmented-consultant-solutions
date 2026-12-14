# Exercise 04 — Competitive Landscape Sweep and Prune — Solution

> Reference solution for `mod-103-ai-augmented-research-and-competitive-intelligence/exercise-04-competitive-landscape-sweep-and-prune`.
>
> This is a **design exercise with an implementation stub**. The learner's deliverable is a landscape sweep (raw AI-generated candidate list of competitors), a pruned shortlist (the defensible set surviving human review), and a written rationale naming the pruning criteria that moved each candidate between the two. Grade on the defensibility of the pruning rules and on the completeness of the excluded-candidate log, not on the size of the shortlist.

---

## 1. Solution overview

A competitive-landscape map is one of the easiest consulting deliverables for an AI assistant to produce and one of the hardest to defend. A single prompt — "list the players in [segment]" — produces a glossy map in under a minute. The problem is that the map's glossiness is independent of its accuracy. Fabricated firms, long-defunct firms, correctly-named firms in adjacent-not-overlapping segments, and firms that exist but have no public presence materially larger than a landing page all appear in the output with identical confidence.

The **sweep-and-prune** pattern inverts the problem. It:

1. Deliberately **over-surfaces** candidate competitors in the sweep step, so the human has a larger-than-needed candidate pool to prune from.
2. Applies **named pruning criteria in order** to produce the defensible shortlist.
3. Records **every pruned candidate** in an excluded log with the criterion that pruned it.

The pattern is the direct application of the broader AI-augmented pattern used in exercise-01 of mod-102 (issue-tree branch expansion): the model is good at recall over the space; the human owns the prune. The difference here is domain — competitors instead of issue-tree branches — and the practical consequence that competitor shortlists are frequently cited verbatim in client decks, which means a fabricated firm surviving the prune is a client-facing credibility event.

The output artifact has three parts, all three of which are submitted together:

- **`sweep-raw.md`** — the unedited AI output, timestamped, with model identifier and retrieval configuration logged.
- **`shortlist.md`** — the pruned shortlist, ordered by a stated criterion, with each firm's inclusion rationale and primary source citation.
- **`excluded-log.md`** — every pruned candidate, with the criterion (`C-fabricated`, `C-out-of-scope-segment`, `C-out-of-scope-geography`, `C-out-of-scope-stage`, `C-below-materiality`, `C-already-covered`, `C-stale-defunct`) that pruned it.

The pattern composes with exercise-01 (triangulation reduces the chance a fabricated firm survives into the sweep) and exercise-02 (named firms whose status is borderline are routed into verification loops). The register from exercise-03 is the catalogue of failure modes the pruning criteria are defending against.

This exercise is grounded in **NIST AI RMF** `MEASURE-2.5` (validating AI-generated information against independent sources) and `MANAGE-2.3` (routing uncertainty to humans) at the landscape level, and is a direct mitigation against **OWASP ML Top 10 ML09 (Output Integrity Attack)** manifested as fabricated competitor entries in a landscape map.

---

## 2. Worked answer

### 2.1 The sweep brief

The sweep prompt is written to over-surface candidates, not to filter. The model is explicitly asked for a long list with uneven confidence, and is forbidden from pre-pruning. Pre-pruning by the model is the exact behaviour the pattern is written to prevent — once a candidate is dropped by the model, the human cannot see it and cannot evaluate whether the drop was correct.

```
SWEEP BRIEF — SP-2026-Q4-003 (verbatim to the assistant)

SPONSOR
  [Client]'s head of corporate strategy, scoping the Q4 competitive
  landscape for [segment X] in [primary geography].

SEGMENT DEFINITION
  Segment X is defined as [two-sentence definition of the segment,
  naming the primary customer problem and the primary product form].
  The segment includes [narrower examples]; it excludes [adjacent
  segments that look similar but serve a different problem].

TIME FRAME
  Current state as of [effective date]. Firms active in the segment
  at any point in the preceding [N] months are in-scope; firms
  defunct for longer than [N] months are out-of-scope.

GEOGRAPHY
  Primary: [geography]. Secondary (name but mark as such):
  firms headquartered outside the primary geography that serve
  customers inside it.

CUSTOMER SEGMENT OF THE COMPETITORS' CUSTOMERS
  The competitors must sell to [customer type] or be plausibly
  able to pivot to selling to [customer type] within [time frame].

TASK
  Produce an over-surfaced candidate list. Target 30–50 candidate
  firms. For each candidate, one row:

    [firm name] | [headquartered] | [segment role in one line] |
      [evidence source you would point to] |
      [confidence this firm is in-scope: low / unknown]

  Rules:
    - Do not pre-prune. If a firm is only probably in scope, include
      it and mark confidence `unknown`.
    - Do not write "high" in the confidence column. If tempted,
      downgrade to `unknown` and name the evidence that would move
      it off `unknown`.
    - Include firms you are less than certain about. Breadth here
      helps the human prune accurately.
    - Include at least five firms outside the primary geography
      that plausibly serve customers inside it.
    - Include at least three firms that are *adjacent*, not clearly
      inside the segment definition — the human needs them to
      calibrate the boundary.
    - Mark any firm whose evidence is behind access you do not hold
      as `needs-paid-source`.
    - Do not invent firms. If you are reaching, mark the row
      `[reaching]` and keep the name; the human will decide whether
      to retain or drop.
    - Do not include numbers (revenue, employee count, funding) in
      this list. Those are checked in a separate step and will
      invite fabrication at this stage.
```

Three features of this brief are load-bearing and every learner brief should preserve them:

- **Explicit anti-pre-pruning language.** "Do not pre-prune" and "include firms you are less than certain about" are the lines that produce a usable candidate pool. Without them, the model returns a confident shortlist that is no longer an over-surfaced sweep.
- **The adjacent-firms requirement.** A sweep that has no boundary cases is a sweep whose boundary is invisible. Forcing at least three adjacent firms into the output makes the segment definition itself testable during the prune.
- **No numbers in the sweep.** Revenue, headcount, funding amounts are the highest-fabrication-risk fields in a landscape output. Deferring them to a separate verification step keeps the sweep's error rate manageable.

### 2.2 The raw sweep output

A representative slice of the raw output, abbreviated to the first fifteen rows so the pruning step in §2.3 stays legible. The full output is 30–50 rows as asked.

```
SWEEP-RAW — SP-2026-Q4-003
Model: [model id], retrieval: [web search / curated corpus], run:
2026-12-13 10:14 UTC.

 1 | [Firm A]   | US  | Incumbent platform, segment X category leader | 10-K FY2025 | unknown
 2 | [Firm B]   | US  | Point-solution vendor in segment X             | website / landing page | unknown
 3 | [Firm C]   | US  | Platform adjacent (sells to the same buyer, different problem) | 10-K FY2025 | unknown (adjacent-boundary)
 4 | [Firm D]   | DE  | Non-US entrant, EU customers, plausibly US pivot | corporate register | unknown
 5 | [Firm E]   | US  | Narrow vertical specialist (one customer segment) | S-1 FY2024 | unknown
 6 | [Firm F]   | UK  | Non-primary geography, serves US customers      | website / press | unknown
 7 | [Firm G]   | US  | Startup pre-revenue, named in trade press        | trade press | unknown — needs-paid-source
 8 | [Firm H]   | US  | Pivoted out of segment X in 2024                 | press release | unknown — possibly stale
 9 | [Firm I]   | US  | Division of [Firm P], internal brand             | Firm P 10-K FY2025, Item 1 | unknown
10 | [Firm J]   | JP  | Non-primary geography, no US customers I can find | corporate register | unknown
11 | [Firm K]   | US  | Services firm offering adjacent consulting, not product | website | unknown (adjacent-boundary)
12 | [Firm L]   | US  | Open-source project with a commercial sponsor   | GitHub + sponsor filings | unknown
13 | [Firm M]   | CA  | Non-primary geography, Canada-only customers    | corporate register | unknown
14 | [Firm N]   | US  | [reaching — name recognised but segment fit unclear] | [reaching] | unknown
15 | [Firm O]   | US  | Funded 2025, no product GA yet                   | press release | unknown
...
```

Three patterns in this slice are generalisable and the learner's sweep will show them too:

- **Firms marked `(adjacent-boundary)` (C, K).** The brief asked for them. They are not mistakes; they are the ruler that measures the segment definition. They will be pruned under `C-out-of-scope-segment` with a one-line reason that also tightens the segment definition.
- **Firms with weak evidence (G: trade press only, L: open-source project).** These are not fabricated; they are real but below the materiality threshold or at the boundary of what counts as a "competitor." They will be pruned under `C-below-materiality` or promoted to the shortlist with a disclosure, per the criteria in §2.3.
- **Firms marked `[reaching]` (N).** The brief invited the model to include them. They are the candidates most likely to be fabricated. They will be pruned under `C-fabricated` after a register check unless verified; the registration of the name in a corporate register or regulatory filing is the deciding test.

### 2.3 The pruning criteria (applied in order)

Pruning is a pipeline, not a single pass. The criteria are applied in the order listed; a candidate that is pruned by an earlier criterion does not need to be evaluated against later criteria. This is critical for defensibility — a firm that is `C-fabricated` should never have been evaluated for `C-below-materiality`, because the latter presupposes the firm exists.

```
PRUNING CRITERIA (applied in this order)

C-fabricated
  Firm name does not resolve to a registered entity in the stated
  jurisdiction or in any public register, 10-K/equivalent filing,
  regulatory filing, or primary-source list of named firms.
  Mitigation path: register lookup; confirm the firm does not exist
  under this name or a near-match.
  Action: retract; log the firm name and the register that was
  searched; do not promote under any circumstances.

C-stale-defunct
  Firm existed historically but has been dissolved, acquired-and-
  absorbed, or has publicly announced an exit from the segment
  more than [N] months ago.
  Mitigation path: press release / M&A docket / register for
  dissolution.
  Action: drop from shortlist; log the dissolution date and source.

C-out-of-scope-segment
  Firm exists and is active but its activity, on reading the
  primary source, is adjacent to the segment definition rather than
  inside it. This is where the brief's segment definition is tested.
  Mitigation path: firm's 10-K / website / product documentation.
  Action: drop from shortlist; log the one-line reason; cross-ref
  to the segment-definition boundary as it was refined by this
  decision.

C-out-of-scope-geography
  Firm exists and is in the segment but serves customers outside
  the primary geography and has no plausible pivot into primary-
  geography customers within the time frame of the engagement.
  Mitigation path: firm's customer / press materials.
  Action: drop from shortlist unless it serves primary-geography
  customers now; log.

C-out-of-scope-stage
  Firm exists and is in the segment but is at a stage (pre-GA
  product, stealth, early seed with no customers) that does not
  meet the engagement's materiality threshold for a competitor.
  Mitigation path: firm's product state, customer count, or
  funding stage.
  Action: drop from shortlist; log the stage and the materiality
  threshold that pruned it; may promote back if stage changes
  during the engagement.

C-below-materiality
  Firm exists, is in the segment, is in the geography, is at a
  reasonable stage — but its scale (revenue, user base, contracts,
  named customers) is below the materiality threshold that the
  sponsor has stated for this engagement.
  Mitigation path: public filings, named-customer disclosures,
  or trade-press scale indicators.
  Action: drop from shortlist unless the sponsor explicitly wants
  sub-threshold entrants named; log the scale indicator used.

C-already-covered
  Firm exists and is in scope, but is a subsidiary, division, or
  brand of another firm already on the shortlist.
  Mitigation path: parent-filing corporate structure (10-K Item 1
  / equivalent).
  Action: drop from shortlist as a standalone; add as a line
  item under the parent; log the parent-subsidiary relationship.
```

The order matters. `C-fabricated` first, because a fabricated firm has no primary source to check scope against. `C-stale-defunct` second, because a defunct firm's materiality is meaningless. `C-out-of-scope-*` next, because scope precedes size. `C-below-materiality` and `C-already-covered` last, because they are refinements on firms that have already cleared the earlier criteria.

### 2.4 The pruning pass, applied to the slice

```
PRUNING PASS — SP-2026-Q4-003
Applied: 2026-12-13 11:30 UTC

 1  Firm A   KEPT      — Register check passed; primary-source 10-K
                         Item 1 confirms segment role; US-HQ, in
                         primary geography; scale well above
                         materiality threshold.
 2  Firm B   KEPT      — Register check passed; website / product
                         documentation confirms segment role;
                         named-customer disclosures put it above
                         materiality threshold.
 3  Firm C   DROPPED   — C-out-of-scope-segment: primary customer
                         problem per 10-K Item 1 is not the segment
                         X problem; it is an adjacent problem. The
                         segment-definition boundary was refined
                         as a result: segment X excludes [specific
                         adjacency] explicitly.
 4  Firm D   KEPT      — Register check passed (DE corporate
                         register); EU-HQ; serves US customers per
                         named-customer page on firm website; clear
                         US pivot in investor deck. Marked as
                         secondary-geography on the shortlist.
 5  Firm E   KEPT      — S-1 FY2024 confirms segment role; narrow
                         vertical specialist; above materiality for
                         the vertical the sponsor has prioritised.
 6  Firm F   KEPT      — Secondary-geography; serves US customers;
                         marked as such on the shortlist.
 7  Firm G   DROPPED   — C-out-of-scope-stage: pre-revenue startup
                         with no GA product; below the engagement's
                         materiality threshold for a competitor
                         this quarter. Logged for re-check at next
                         sweep.
 8  Firm H   DROPPED   — C-stale-defunct: announced exit from
                         segment X in 2024 Q2 press release; 18
                         months stale, exceeds [N]=12 months.
 9  Firm I   DROPPED   — C-already-covered: division of Firm P,
                         which will land on the shortlist in its
                         own right (Firm P is later in the raw
                         list). Added as a line item under Firm P.
10  Firm J   DROPPED   — C-out-of-scope-geography: Japan-only
                         customers; no US pivot in filings;
                         retained in a "non-serving-primary-
                         geography" annex for the sponsor's
                         awareness.
11  Firm K   DROPPED   — C-out-of-scope-segment: services firm
                         offering consulting on adjacent problem;
                         not a product competitor under the
                         segment definition.
12  Firm L   KEPT      — Register check passed on commercial
                         sponsor; open-source project is the
                         product; commercial sponsor's customer
                         disclosures put it above materiality.
                         Promoted with a disclosure note on the
                         product-form (open-source + sponsor).
13  Firm M   DROPPED   — C-out-of-scope-geography: Canada-only
                         customers; no US pivot in filings.
14  Firm N   DROPPED   — C-fabricated: register check across US and
                         near-match corporate registers did not
                         resolve this firm. Model's `[reaching]`
                         marker was accurate. Logged by name so a
                         future sweep that re-surfaces it prunes
                         it immediately.
15  Firm O   DROPPED   — C-out-of-scope-stage: funded 2025, no GA
                         product; below materiality for this
                         engagement; logged for re-check.
```

Of the fifteen rows in the slice, six survive. That ratio is characteristic. A healthy sweep-and-prune ratio for a landscape that the client will stake decisions on is in the range of 30%–50% keep. A keep rate above 80% is a sign the sweep did not over-surface; a keep rate below 20% is a sign the sweep brief was too loose and should be tightened for the next sweep.

### 2.5 The shortlist

The shortlist is the artifact the client sees. It is ordered by a stated criterion (here: by segment role → named-customer concentration), carries a citation for each firm's inclusion, and names any disclosure that a reviewer would need in order to defend the entry.

```
SHORTLIST — SP-2026-Q4-003
Segment X, [primary geography], as of 2026-12-13.
Order: segment role, then descending named-customer concentration.

Incumbent platform operators
  Firm A — platform category leader. 10-K FY2025 Item 1, dated
           2026-03-11. [URL]. Cleared register, in primary
           geography, above materiality.
           Subsidiary: Firm I (segment X division; covered under
           Firm A's filings).

Point-solution vendors
  Firm B — segment X specialist, primary geography.
           Product documentation + named-customer page.
           Above materiality per named-customer list.

Vertical specialists
  Firm E — narrow vertical specialist, segment X for [vertical].
           S-1 FY2024, Item 2. [URL]. Above materiality for the
           sponsor's prioritised vertical.

Open-source + commercial-sponsor model
  Firm L — product is an open-source project with commercial
           sponsor [sponsor]. Sponsor's named-customer disclosures
           put the combined entity above materiality.
           Disclosure: product form is distinct from the other
           shortlist entries; sponsor's business model may change
           without the product changing. Flagged.

Secondary geography
  Firm D — DE-HQ; US customers per named-customer page.
           Marked secondary-geography on the shortlist; sponsor
           to confirm whether this status is material to the
           decision being staged.
  Firm F — UK-HQ; US customers per press materials. Marked
           secondary-geography on the shortlist.

Notes:
  - No pre-revenue entrants are included. See excluded-log entries
    C-out-of-scope-stage for the dropped set; several of these
    are candidates for re-check at the next sweep.
  - No sub-materiality entrants are included. The materiality
    threshold is the sponsor's stated minimum of [X]M USD in
    segment revenue or [N] named customers in the primary
    geography. Threshold is in the sweep brief.
  - No defunct firms (C-stale-defunct) are included. Firm H exited
    segment X in 2024 and is logged under excluded.
```

### 2.6 The excluded log

The excluded log is as important as the shortlist. It is the artifact the reviewer uses to answer "why didn't you include [firm]?" without having to re-run the sweep.

```
EXCLUDED LOG — SP-2026-Q4-003
Each entry: firm, criterion, one-line reason, source checked.

C-fabricated
  Firm N — register search across US and near-match registers did
           not resolve. Logged by name so future sweeps prune on
           sight.

C-stale-defunct
  Firm H — announced segment X exit, 2024 Q2 press release [URL].
           18 months stale.

C-out-of-scope-segment
  Firm C — primary customer problem is adjacent; segment-definition
           refined as a result of this decision.
  Firm K — services firm on adjacent problem; not a product
           competitor.

C-out-of-scope-geography
  Firm J — Japan-only customers, no US pivot in filings.
  Firm M — Canada-only customers, no US pivot in filings.

C-out-of-scope-stage
  Firm G — pre-revenue startup, no GA product.
           Re-check: next sweep.
  Firm O — funded 2025, no GA product.
           Re-check: next sweep.

C-below-materiality
  (none in this slice; full sweep has entries)

C-already-covered
  Firm I — division of Firm A; covered under Firm A's filings.

Refinement note
  The segment-definition was tightened based on the Firm C drop:
  segment X now explicitly excludes [adjacency]. This refinement
  is applied to subsequent sweeps and recorded in the engagement
  glossary.
```

### 2.7 Decision rationale

Four design choices deserve explicit defence:

**Why the sweep is deliberately over-surfaced.** A sweep that returns a shortlist is a sweep whose boundary was invisible. The over-surface gives the human the material to test the segment definition and to see the model's reaching. A 30-row sweep pruned to 10 is more defensible than a 10-row shortlist that was never a pool.

**Why the pruning criteria are applied in a strict order.** Later criteria presuppose earlier ones. A firm that is fabricated has no size; a firm that is defunct has no current geography. Applying the criteria out of order produces exclusion reasons that collapse under cross-examination.

**Why `[reaching]` firms are kept in the sweep.** Allowing the model to mark its own low-confidence outputs is the signal the human uses in the prune. If the model cannot say "reaching," every firm comes with uniform (false) confidence and the human has no triage signal. The prompt rule is therefore not "don't reach" but "mark what you're reaching for."

**Why the excluded log tightens the segment definition.** A prune decision that refines the segment-definition is more valuable than a prune decision that only removes a firm. The segment definition is engagement-wide; the refinement benefits every subsequent sweep, interview guide, and analysis. Logging the refinement at the moment of prune captures that value.

---

## Implementation

The learner runs the pattern on their own engagement. The implementation is a sequence of files and a sequence of passes.

1. **Write the sweep brief by hand.** Segment definition, time frame, geography, customer-segment definition, materiality threshold, prompt rules. Save as `sweep-brief-[id].md`.
2. **Run the brief through an AI assistant.** Save the raw output as `sweep-raw.md`, with model id, retrieval configuration, and run time. Do not edit `sweep-raw.md` during the prune.
3. **Apply the pruning criteria in order.** The order is `C-fabricated` → `C-stale-defunct` → `C-out-of-scope-segment` → `C-out-of-scope-geography` → `C-out-of-scope-stage` → `C-below-materiality` → `C-already-covered`. A firm is pruned by the first criterion that applies; later criteria are not evaluated.
4. **For every kept firm, capture a primary-source citation.** 10-K Item 1 / equivalent, product documentation, named-customer page. The citation is in the shortlist.
5. **For every dropped firm, record the criterion and the source checked.** Not just the criterion. The source-checked column is what makes the log defensible.
6. **Produce the shortlist.** Ordered by a stated criterion; carries citations; names any disclosures per entry; flags secondary-geography and non-standard product-forms.
7. **Produce the excluded log.** Every dropped firm, grouped by criterion. Firms logged by name so future sweeps re-prune without re-running the full pipeline.
8. **Record segment-definition refinements.** Any `C-out-of-scope-segment` drop that refines the segment definition becomes a glossary update. The glossary is engagement-wide.
9. **Report the keep rate.** A number at the top of the shortlist: "kept X of Y candidates (Z%)." The number is the reviewer's first signal about whether the sweep was healthy.
10. **Route uncertain kept firms to verification loops.** Firms that are on the shortlist but whose evidence base is thin (single-source, past-cutoff, borderline materiality) carry a `VL-id` pointing to an exercise-02 loop.

A submission is ready when the engagement folder contains: `sweep-brief-[id].md`, `sweep-raw.md`, `shortlist.md`, `excluded-log.md`, and (if segment-definition was refined) a glossary diff.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **Sweep is over-surfaced.** Raw count ≥ 30 candidates (adjusted for the segment's actual size; 30 is a floor for a major segment). Fewer suggests the brief under-asked.
2. **Anti-pre-prune language is in the brief.** The prompt rules forbid pre-pruning and require `[reaching]` tagging. Without these, the sweep is not a sweep.
3. **Adjacent firms are present.** At least three `(adjacent-boundary)` rows in the raw. These are the boundary-testers; without them the segment definition is untested.
4. **No numbers in the raw.** Revenue, headcount, funding are deferred. A raw containing fabricated numbers is a brief failure.
5. **Pruning criteria are applied in order.** Each dropped firm's log entry names the first criterion that applied; no firm is pruned by a later criterion when an earlier one would have fired.
6. **Every kept firm has a primary-source citation.** Not a press release; a 10-K / S-1 / primary filing / firm's own product documentation.
7. **Every dropped firm has a criterion and a source-checked.** No un-criterion drops. No "doesn't fit" drops.
8. **Keep rate reported with interpretation.** Raw percentage at the top; a healthy range named; above-range or below-range flagged with a note on brief tuning.
9. **Segment-definition refinements captured.** Any prune that tightened the segment definition is written into the glossary. A prune that implicitly refines the boundary without updating the glossary wastes the learning.
10. **Excluded log is complete.** Every dropped firm appears; firms are findable by name so future sweeps prune on sight.
11. **Fabricated firms are logged by name.** A firm flagged `C-fabricated` is retained *by name* in the log, so a future sweep that re-surfaces the same name drops it immediately without a register search.
12. **Secondary-geography and non-standard product-forms are disclosed.** A firm kept with a caveat carries the caveat on the shortlist; silent caveats are the kind that embarrass at readout.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 16+/24 with no single zero in dimensions 1, 3, 6, or 8.

| # | Dimension | 0 = absent | 1 = present but shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Sweep brief discipline** | Freeform prompt | Scoped but no anti-pre-prune rules | Anti-pre-prune, adjacency requirement, no-numbers rule, materiality named |
| 2 | **Raw-sweep breadth** | < 15 candidates | 15–29 candidates | ≥ 30 candidates with adjacency and reaching markers |
| 3 | **Raw preservation** | Raw edited | Raw mostly preserved | Raw preserved unedited; diff against submission trivially empty |
| 4 | **Criterion order** | Criteria applied out of order | Some out-of-order drops | Strict order applied; drop entries name the first-applicable criterion |
| 5 | **Fabrication handling** | Fabricated firms silently dropped | Dropped with criterion only | Dropped, criterion applied, name logged, register searched named |
| 6 | **Primary-source citations on kept firms** | Website or press only | Some primary, some secondary | Every kept firm has a primary-source citation |
| 7 | **Excluded-log completeness** | Partial | Complete but under-sourced | Complete with source-checked column |
| 8 | **Keep-rate reporting** | Not reported | Reported, not interpreted | Reported with range interpretation and brief-tuning note |
| 9 | **Segment-definition refinement** | Not captured | Captured in the log only | Captured in the log and in an engagement-wide glossary diff |
| 10 | **Disclosure on kept firms** | Non-standard entries not flagged | Some flagged | Every secondary-geography / non-standard product-form kept entry carries a disclosure |
| 11 | **Composition with other exercises** | Standalone | Mentions ex-01 or ex-02 | Routes uncertain kept firms to verification loops; references the confabulation register for failure-mode mitigations |
| 12 | **Reviewer round-trip** | Reviewer cannot answer "why was X dropped" | Reviewer can with effort | Reviewer answers from the excluded log alone |

Score template:

```
Sweep brief discipline               /2
Raw-sweep breadth                    /2
Raw preservation                     /2
Criterion order                      /2
Fabrication handling                 /2
Primary-source citations on kept     /2
Excluded-log completeness            /2
Keep-rate reporting                  /2
Segment-definition refinement        /2
Disclosure on kept firms             /2
Composition with other exercises     /2
Reviewer round-trip                  /2
                                    ────
Total                               /24
```

---

## 5. Common mistakes

- **Running a "list the players" prompt and treating the output as a shortlist.** The sweep is the raw; the shortlist is the product of a human prune. Shortlists that came out of the prompt directly fabricate undetected.
- **Dropping fabricated firms silently.** The log needs the name so the next sweep re-prunes it on sight. A silent drop produces the same fabrication next quarter.
- **Applying criteria out of order.** A firm pruned by `C-below-materiality` when it should have been pruned by `C-fabricated` has a defensible-looking log entry that collapses on challenge.
- **Keeping firms with only website evidence.** Firm websites confirm the firm exists; they do not confirm segment role at a defensible level. A kept firm with only a landing-page citation is an exposure.
- **Numbers in the sweep.** Including revenue, funding, or headcount in the sweep output invites fabrication. Defer numbers to a separate pass with its own verification discipline.
- **No adjacency rows.** The segment boundary is untested if no firms sit at the boundary. The brief must require adjacency, and the prune must use the adjacency drops to refine the glossary.
- **Not updating the glossary.** A `C-out-of-scope-segment` drop that implicitly refined the boundary without a glossary update wastes the refinement. Future sweeps will re-generate the same boundary candidates.
- **High keep rate not challenged.** A 90% keep rate is not a victory; it is a sign the sweep did not over-surface. Note the ratio and tune the brief for next sweep.
- **Secondary-geography firms without disclosure.** A DE-HQ firm serving US customers is a legitimate shortlist entry; it is not a legitimate unmarked shortlist entry. Reviewers who miss the disclosure make US-only recommendations against a mixed list.
- **Letting the model prune.** The whole exercise is written to prevent model-pruning. A learner who re-prompts the model with "which of these are real?" is reintroducing the behaviour the pattern exists to defeat.
- **Treating the excluded log as throwaway.** The excluded log is the engagement's institutional memory about the landscape. It is more durable than the shortlist (the shortlist decays as firms change; the log's criterion-decisions compound).
- **Not routing uncertain keeps to verify-loops.** A kept firm with thin evidence is a verification-loop candidate. Keeping it without routing is leaving a quiet exposure in the deliverable.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0)** — `MEASURE-2.5` (validating AI-generated information against independent sources) and `MANAGE-2.3` (routing uncertainty to humans). The sweep-and-prune pattern is the landscape-level instantiation of both; the register-check step in `C-fabricated` is the direct human-in-the-loop control. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — `ML09: Output Integrity Attack` is the general risk; fabricated competitor entries surviving into a client-facing map are a specific instance. The pruning criteria are the engagement-level defence. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — `AML.T0051: LLM Prompt Injection` is relevant where the sweep's retrieval hits web content crafted to insert a firm into the output; the primary-source citation requirement on kept firms is the mitigating control. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- The engagement's segment definition, geography, time frame, and materiality threshold.
- The actual firms surfaced by the sweep in the learner's engagement — this solution's illustrative names ([Firm A], [Firm B], etc.) are placeholders and must not be reused as if they were real competitors.
- The verification-loop (`VL-xx`) workflows for uncertain kept firms — executed under exercise-02.
- The engagement glossary that absorbs segment-definition refinements.

The sweep-and-prune pattern is the competitive-intelligence application of the broader AI-augmented pattern used in exercise-01 of mod-102 (issue-tree branch expansion). This solution deliberately does not cite a specific paginated edition of consulting-practice primers on competitive mapping to avoid misattribution; the technique as described is standard across the published management-consulting canon and the learner is expected to cross-reference whatever source their firm uses.
