# Exercise 03 — Cost-Reduction Waterfall and Sensitivity — Solution

> Reference solution for `mod-105-ai-augmented-quantitative-analysis-and-modelling/exercise-03-cost-reduction-waterfall-and-sensitivity`.
>
> This is a **design exercise with a runnable artifact**. The learner's deliverable is a cost-reduction waterfall — the bridge from a base-year cost base to a target-year cost base, decomposed into named levers, each sized, each owned — plus a sensitivity exhibit that shows which lever moves the aggregate most. Grade on (a) the identity closure of the waterfall, (b) the defensibility of each lever's sizing against evidence, and (c) the honesty of the risk-adjusted view versus the gross view.

---

## 1. Solution overview

A cost-reduction waterfall is where consulting most often loses credibility — not because the levers are implausible, but because the arithmetic is unexamined and the risk is unstated. The failure mode is a slide where six levers sum to $90m of "identified savings," the aggregate equals the client's stretch target, and nobody has disclosed that two of the levers overlap, one of them cannot start until month 14, and one of them depends on a counterparty that has not been engaged. The number is confident and the story collapses on first review.

This exercise builds the waterfall in the opposite order:

1. **Start from the base.** The base-year cost base is sourced line by line from the client's P&L and a cited current-state data pull. There is no waterfall without a base that ties to reported financials.
2. **Enumerate levers with AI breadth, select with human judgement.** The assistant proposes a long candidate list of cost-reduction levers categorised by mechanism (automation, sourcing, mix, policy, consolidation, scope-out). The human prunes to the levers the organisation can actually execute at the engagement's horizon, with named owners.
3. **Size each lever two ways.** `Gross impact` is the mechanical lever math (`units × $ per unit`). `Risk-adjusted impact` is `gross × (probability of execution at horizon) × (probability of realisation if executed) × (no-double-count factor)`. The waterfall exhibit shows both, with the risk-adjusted bar as the headline.
4. **Enforce overlap rules.** Two levers acting on the same spend pool do not simply add — they interact. Every pair of levers hitting the same base pool gets an explicit overlap factor, and the aggregate `no-double-count` adjustment is a line on the waterfall.
5. **Produce a sensitivity exhibit over the atomic drivers.** Each lever's atomic drivers (volume, unit price, adoption rate, timing) are perturbed independently; the tornado chart ranks levers by aggregate sensitivity. Sensitivity is not optional — a waterfall without one is a point estimate the reviewer cannot interrogate.
6. **Record every assumption.** `assumptions.csv` carries the inputs to every lever, with source, date, and provenance (`H` / `A` / `A→H` / `R`).

The pattern is the direct application of **NIST AI RMF** `MEASURE-2.9` (model explainability) and `MANAGE-2.3` (escalation of material uncertainty to humans), surfaced at the deliverable level: the risk-adjusted bar makes uncertainty visible on the exhibit itself, instead of burying it in an appendix. It is a specific mitigation against **OWASP ML Top 10 ML09 — Output Integrity Attack** at the arithmetic layer (AI-generated lever math frequently fails overlap and timing rules) and against the broader anti-pattern of confident single-number cost cases. `MITRE ATLAS AML.T0051 — LLM Prompt Injection` applies only to the extent the assistant is retrieving benchmark values; the mitigation is to keep benchmarks human-sourced and to treat assistant-proposed benchmarks as leads, not sources.

The headline on the deliverable is the risk-adjusted aggregate. The gross aggregate is shown, but it is explicitly labelled "pre-risk" and never used as the commitment.

---

## 2. Worked answer

### 2.1 Frame the waterfall before enumerating levers

Four decisions are locked in before any lever is named. Omitting any of them makes the waterfall ambiguous and the sensitivity misleading.

```
WATERFALL FRAME — WF-2026-Q4-001

SPONSOR
  [Client]'s COO, scoping a cost programme for FY2027 with
  investment-committee review in Q1 2027.

SCOPE
  Cost base in-scope: [specific P&L lines — e.g., "variable CoR,
    customer-facing opex excluding commissions, and platform opex
    excluding depreciation"]
  Out-of-scope:      [e.g., "commissions (treated as revenue-coupled),
                      D&A, interest, tax, restructuring charges"]
  Business unit:     [BU, product, geography]
  Period:
    BASE YEAR:  FY2025 actuals, source S-01 (audited financials
                 reconciled to P&L line IDs)
    TARGET YEAR: FY2027 run-rate at [end of Q4 2027 | annualised
                 from Q4 2027]
  Currency:     [currency], FX source S-02 if applicable

HORIZON RULES
  A lever that cannot achieve run-rate by target-year-end does not
  count toward the target aggregate. Partial-year impact is shown
  on a separate exhibit for transition planning but is not in the
  headline waterfall.

OVERLAP RULES
  Any two levers acting on the same P&L sub-line are flagged for
  overlap. The default policy is sequential application:
    Pool_after_both = Pool × (1 − L_1) × (1 − L_2)
  which is strictly less than Pool × (1 − L_1 − L_2). The waterfall
  shows an explicit "no-double-count" line equal to the delta.

RISK ADJUSTMENT
  Risk-adjusted impact = gross × P_exec × P_realise × (1 − overlap)
    P_exec     probability the lever is executed at horizon
    P_realise  probability the modelled impact materialises if executed
    overlap    pool-share lost to other levers on the same pool

RISK-ADJUSTMENT CALIBRATION
  P_exec and P_realise are not pulled from the air. They are calibrated
  against the client's historical delivery rate on comparable programmes,
  with source S-03 (post-mortem of prior programmes). Where no priors
  exist, a documented default (e.g., 70% × 70% = 49% for a first-of-kind
  lever) is used and flagged as such.

ASSUMPTION-LOG DISCIPLINE
  Every input number lives in assumptions.csv with:
    assumption_id | lever_id | field | value | unit | source |
      date | retrieved | provenance | notes
```

The risk-adjustment calibration is the field most consulting cost cases skip. Without it, `P_exec × P_realise` becomes a decorative multiplier that is either 1.0 (no credit for risk) or 0.5 (cautious-looking but arbitrary). Anchoring to the client's historical delivery rate makes the number interrogable.

### 2.2 Enumerate levers: AI proposes, human selects

The assistant is prompted for breadth across mechanism categories. The learner then selects the subset that fits the client's execution capacity.

```
LEVER ENUMERATION PROMPT (verbatim)

You are proposing candidate cost-reduction levers for a specified
cost base.

INPUT
  P&L lines in scope:     [...]
  Base-year totals:       [per line, from the base]
  Business context:       [one paragraph]
  Horizon:                [target-year run-rate date]
  Known constraints:      [e.g., "no layoffs in-scope for Q1 2027",
                           "incumbent vendor contract renews
                           Q3 2027", "regulated geography"]

TASK
  Produce a candidate list of levers. Target 20–40 candidates. Each
  lever includes:

    lever_id | category | P&L line targeted | mechanism in one line |
      atomic drivers you would measure | gross-impact identity equation |
      prerequisites | estimated time-to-impact | known risk factors

  Categories (use these codes; add others if needed):
    AUT  automation / self-service
    SRC  sourcing, renegotiation, consolidation
    MIX  product/customer/channel mix shift
    POL  policy change (pricing, discounting, approval)
    CON  organisational consolidation / span-of-control
    SCP  scope-out (stop doing a thing)
    TEC  tooling or platform modernisation
    LOC  location or workforce-model change

  Rules:
    - Do not pre-rank. Include levers whose magnitude is unknown.
    - For each lever, state the gross-impact IDENTITY equation
      (e.g., "spend_pool × adoption_rate × price_reduction").
    - For any lever you believe has HIGH overlap with another in
      the list, say so in the known-risk-factors column.
    - Do not populate values for drivers. Use [value] placeholders.

PROHIBITED
  - Do not assert a lever is "a quick win" or "low-hanging fruit"
    without a rationale grounded in the identity equation.
  - Do not invent benchmarks. If a benchmark would help size the
    lever, name the kind of benchmark you would want — do not
    fabricate the number.
```

For the worked example (a mid-market SaaS provider with $240m of in-scope spend across hosting, customer-facing opex, and platform opex), the assistant typically returns ~30 candidates. A representative slice:

```
LEVER CANDIDATES — WF-2026-Q4-001 (slice, 6 of ~30)

L-01 | SRC | Hosting | Renegotiate primary cloud provider via
      committed-use discount; extend term from 1yr to 3yr.
      Atomic drivers: current_commit, discount_bps_vs_list,
        committed_term_years, elasticity_to_commit
      Identity: spend × (1 − discount_bps/10,000)
      Prereq:   capacity forecast within ±15% of realised
      TTI:      3 months to sign; realisation from month 4
      Risks:    overlaps with L-02 (reserved-instance mix)

L-02 | SRC | Hosting | Shift on-demand to reserved/savings-plan mix.
      Identity: on_demand_spend × savings_mix_pct × savings_rate
      Prereq:   stable workload fingerprint
      TTI:      1–2 months per workload
      Risks:    overlaps with L-01

L-07 | AUT | Services delivery | Template-ise onboarding to reduce
      hours per engagement.
      Identity: engagements × hours_saved × fully_loaded_cost_per_hour
      Prereq:   templates authored; delivery team trained
      TTI:      4 months
      Risks:    revenue impact if service hours reduce billable

L-11 | SCP | Marketing | Discontinue three channels under cost-per-SQL
      threshold [X].
      Identity: channel_spend × (1 − retention_of_SQL_pipeline)
      Prereq:   SQL attribution reconciled
      TTI:      1 month
      Risks:    pipeline risk; overlaps with L-13 (reallocation)

L-13 | MIX | Marketing | Reallocate from discontinued channels to
      highest-ROAS channel.
      Identity: freed_spend × (ROAS_target − ROAS_discontinued)
      Prereq:   ROAS instrumentation
      TTI:      2 months
      Risks:    saturation in target channel; overlaps with L-11

L-18 | POL | Discounting | Tighten standard discount guardrails
      from X% to Y%.
      Identity: deals × size × discount_pts_tightened
      Prereq:   sales ops policy change; forecast-call discipline
      TTI:      2 months to adopt; realisation from Q2
      Risks:    win-rate elasticity, not yet characterised
```

### 2.3 Select levers: the shortlist is the plan

The human applies three tests to each candidate:

- **Owner test.** Is there a named owner who moves this lever? If no, flag and either assign or drop.
- **Horizon test.** Does the lever reach run-rate by target-year-end? If no, demote to transition plan.
- **Materiality test.** Is the gross impact above the materiality floor (default: $500k gross, or 0.1% of in-scope base, whichever is higher)? If below, batch with similar levers or drop.

The surviving shortlist is typically 8–15 levers, each with a one-paragraph description, atomic drivers, prerequisites, and an owner.

### 2.4 Size each lever (gross and risk-adjusted)

Every lever has one row in `levers.csv`:

```
levers.csv — WF-2026-Q4-001

lever_id | category | pool_id | pool_base_value | identity_equation |
  atomic_driver_1 ... atomic_driver_k |
  gross_impact | p_exec | p_realise | risk_adj_impact |
  overlap_adjustment | net_contribution | owner | TTI | notes
```

Worked numbers for L-01 (hosting renegotiation; placeholder figures for structure):

```
L-01  Hosting renegotiation
  pool_id:              POOL-HOSTING
  pool_base_value:      $62.4m (FY2025 hosting spend, S-10)
  identity:             pool_base × (1 − discount_bps/10,000)
  atomic drivers:
    current_commit     = $48m  (commit) + $14.4m (on-demand) (S-10)
    discount_bps_vs_list = 1,350 bps at 3yr term (S-11, vendor proposal)
    committed_term     = 3 years
  gross_impact:         $48m × 13.5% = $6.48m
  p_exec:               0.85 (analog prior-programme rate, S-03)
  p_realise:            0.90 (committed-use realisation rate, S-03)
  risk_adj_impact
     before overlap:    $6.48m × 0.85 × 0.90 = $4.96m
  overlap:              shares POOL-HOSTING with L-02; see §2.5
  net_contribution:     to be set after the overlap pass
  owner:                VP Infrastructure
  TTI:                  signed Q1 2027; full run-rate Q2 2027
```

Three disciplines the row enforces:

- **`pool_base_value` resolves to a source.** Not estimated.
- **The identity equation is explicit.** A reviewer can perturb any atomic driver and recompute the gross.
- **`p_exec` and `p_realise` are cited.** `S-03` points to the prior-programmes post-mortem; a lever whose risk factors are "0.8 × 0.8 (default)" is marked as such and is a lower-trust row.

### 2.5 Overlap pass: the no-double-count line

Every pair of levers hitting the same `pool_id` is adjusted. Three pools, sequential policy applied within each pool:

```
OVERLAP PASS — WF-2026-Q4-001

POOL-HOSTING  ($62.4m base; levers L-01, L-02, L-04)
  Sequential: Pool_after = Base × ∏(1 − L_i_fraction)
  L-01 fraction of base:  $6.48m / $62.4m  = 10.4%
  L-02 fraction of base:   $2.70m / $62.4m =  4.3%
  L-04 fraction of base:   $0.80m / $62.4m =  1.3%
  Naive additive gross:                       $9.98m
  Sequential gross:        Base × (1 − 0.104)(1 − 0.043)(1 − 0.013)
                         = $62.4m × 0.846    = $52.8m
                         savings = $9.6m
  No-double-count adjustment:                 −$0.38m

POOL-MARKETING ($28m base; levers L-11, L-13)
  L-11 is a cut; L-13 is a reallocation from the cut.
  Treatment: L-11's gross is net of L-13's reallocation; L-13's
  gross is the differential ROAS on the reallocated spend only.
  No double-count because the two are composed, not independent.

POOL-SERVICES-DELIVERY ($14.2m)
  L-07 only. No overlap.

AGGREGATE OVERLAP ADJUSTMENT
  −$0.38m on gross aggregate (−$0.26m on risk-adjusted aggregate)
```

The overlap adjustment is a separate bar on the waterfall exhibit. Burying it inside each lever's number hides the dependency.

### 2.6 The waterfall exhibit

```
WATERFALL — WF-2026-Q4-001
In-scope FY2025 cost base → FY2027 run-rate target
All values $m unless noted.

                                                  GROSS      RISK-ADJ
  BASE (FY2025 actuals, S-01)                     240.0      240.0

  Lever bars (ordered by risk-adj magnitude):
    L-01 Hosting renegotiation (SRC)              −6.5       −4.9
    L-02 Reserved/savings mix (SRC)               −2.7       −2.0
    L-07 Services onboarding templates (AUT)      −3.8       −2.3
    L-11 Marketing channel prune (SCP)            −3.2       −1.9
    L-13 Marketing reallocation (MIX, composed)   −1.4       −0.9
    L-18 Discount guardrail (POL)                 −2.1       −1.1
    L-04 Hosting right-sizing (TEC)               −0.8       −0.5
    L-21 G&A procurement consolidation (SRC)      −1.6       −1.0

  Overlap adjustment (no-double-count, §2.5)      +0.4       +0.3
  Volume/mix growth into target year (S-04)       +3.1       +3.1
  Inflation on residual base (S-05)               +4.8       +4.8
  Target-year investments (new hires, S-06)       +2.0       +2.0

  FY2027 run-rate target                          228.0      231.5

  Reduction from base                             −12.0      −8.5
  Reduction % of in-scope base                     5.0%       3.5%

  Identity closure:  base + Σ(bars) = target (within 0.3%)

  Risk-adjusted is the headline. Gross is shown pre-risk.
```

The ordering choice (risk-adjusted magnitude) is deliberate. Ordering by gross magnitude hides which levers are confident and which are speculative; ordering by risk-adjusted magnitude shows the real priority for the delivery office.

### 2.7 Sensitivity: the tornado exhibit

Each lever's atomic drivers are perturbed independently to ±25% of their current value (or to ±1σ of a measured distribution if one exists). The sensitivity is the resulting swing on `risk_adj_aggregate`.

```
TORNADO — WF-2026-Q4-001 (risk-adjusted aggregate swing)

Atomic driver                              perturbation   swing $m
───────────────────────────────────────────────────────────────────
L-01 discount_bps_vs_list                  ±25%            ±1.24
L-01 current_commit                        ±15%            ±0.74
L-18 win_rate_elasticity                   ±1σ             ±1.10
L-07 hours_saved_per_engagement            ±25%            ±0.58
L-01 p_exec                                ±0.10           ±0.58
L-11 SQL_pipeline_retention                ±0.10           ±0.48
L-02 savings_mix_pct                       ±25%            ±0.50
...

TAKEAWAY
  Three drivers (L-01 discount bps, L-18 win-rate elasticity,
  L-01 current commit) jointly explain ~55% of the risk-adjusted
  aggregate swing. Measurement and hedging priorities fall on
  these three.
```

Sensitivity is not a validation exhibit. It is a *prioritisation* exhibit — the drivers the delivery office should instrument and track most closely are the ones at the top of the tornado, not the ones with the biggest nominal impact.

### 2.8 Decision rationale

Five design choices deserve defence:

**Why risk-adjusted is the headline, not gross.** A commitment made against gross is a commitment the client will miss. The risk-adjusted aggregate is the number that aligns with historical delivery rates; the gross is shown for completeness but is never the commitment. Clients routinely resist this framing and consultants routinely yield; this solution does not.

**Why the overlap adjustment is a separate bar.** Burying overlap inside each lever's number loses the dependency that two levers interact. The reviewer who challenges "why is L-01 only $4.9m when the vendor proposal says 13.5%" needs to see the overlap bar to answer the challenge without re-opening the math.

**Why `p_exec` and `p_realise` are calibrated to priors.** "0.8 × 0.8" and "0.6 × 0.7" and "0.9 × 0.9" produce materially different aggregates on the same gross. Without calibration to the client's actual history, the risk adjustment is arbitrary and the risk-adjusted bar provides false precision. Anchoring to the prior-programmes post-mortem is the discipline that makes the number more than decorative.

**Why sensitivity ranks by driver, not by lever.** A lever with ten atomic drivers can be more sensitive to a secondary driver than to its primary. Ranking by driver surfaces the actual measurement priorities — "instrument L-01's discount bps and L-18's win-rate elasticity first" — which a lever-level sensitivity would collapse into less actionable advice.

**Why horizon is a hard gate, not a column.** A lever that cannot reach run-rate by target-year-end does not appear in the headline aggregate. Showing it in the aggregate with a "ramping" footnote systematically overstates the deliverable. Transition-plan levers go on a separate exhibit.

---

## Implementation

The learner builds the waterfall against a real cost base.

### File layout

```
engagement-folder/
├── frame.md                § 2.1
├── ai-lever-list.md        § 2.2  the raw assistant output
├── levers.csv              § 2.4  the sized shortlist
├── assumptions.csv         every input number, one per row
├── overlap-analysis.md     § 2.5
├── waterfall.md            § 2.6  the exhibit
├── sensitivity.md          § 2.7  the tornado
├── risk-calibration.md     § 2.1 + §2.4 — client-priors used for
│                                   p_exec and p_realise
└── workbook.{xlsx|py|sql}  the computational realisation
```

### `assumptions.csv` header

```csv
assumption_id,lever_id,field,value,unit,source,date,retrieved,provenance,notes
```

Column discipline:

- `assumption_id` is primary key; every number in the waterfall or the sensitivity references one.
- `lever_id` is `BASE` for base-pool values that are not lever-specific.
- `provenance`: `H` (human-sourced), `A` (AI-proposed, human-accepted), `A→H` (AI-proposed, substantially rewritten), `R` (AI-proposed, rejected, kept in the log for audit).

### Minimal `workbook.py` sketch (illustrative; the learner picks tools)

```python
# waterfall.py — illustrative skeleton, not a working model
from dataclasses import dataclass
from math import prod

@dataclass
class Lever:
    lever_id: str
    pool_id: str
    pool_base: float
    gross_identity: callable        # takes (atomic_drivers_dict) → gross
    atomic_drivers: dict            # name -> value
    p_exec: float
    p_realise: float
    owner: str
    tti_months: int
    provenance: str                 # H | A | A->H | R

    def gross(self) -> float:
        return self.gross_identity(self.atomic_drivers)

    def risk_adj(self) -> float:
        return self.gross() * self.p_exec * self.p_realise

def pool_sequential(base: float, fractions: list[float]) -> float:
    """Pool_after = base × ∏(1 − f_i); return savings."""
    return base - base * prod(1 - f for f in fractions)

def waterfall_closure(base, bars, target, tolerance=0.005) -> dict:
    computed = base + sum(bars)
    delta = abs(computed - target) / max(abs(target), 1e-9)
    status = "IDENTITY-OK" if delta <= tolerance else "IDENTITY-BREAK"
    return {"status": status, "computed": computed,
            "stated": target, "delta_pct": delta}

def tornado(levers, perturbations):
    """perturbations: {(lever_id, driver): +/- fraction}
    Returns swings on risk-adjusted aggregate, sorted descending."""
    swings = []
    base_total = sum(l.risk_adj() for l in levers)
    for (lid, driver), delta in perturbations.items():
        lever = next(l for l in levers if l.lever_id == lid)
        original = lever.atomic_drivers[driver]
        lever.atomic_drivers[driver] = original * (1 + delta)
        up = sum(l.risk_adj() for l in levers)
        lever.atomic_drivers[driver] = original * (1 - delta)
        dn = sum(l.risk_adj() for l in levers)
        lever.atomic_drivers[driver] = original
        swings.append((lid, driver, (up - dn) / 2))
    return sorted(swings, key=lambda t: -abs(t[2]))
```

The language is not the point. What matters is that the waterfall closes on every revision and the sensitivity recomputes under perturbation without manual rework.

### Submission ready when

- `frame.md` locks scope, period, overlap policy, and risk-adjustment calibration.
- `assumptions.csv` has a row per input with source and provenance; spot-checks resolve.
- `levers.csv` has gross and risk-adjusted per lever, with owner and TTI.
- `waterfall.md` exhibit identity-closes (base + bars = target within 0.5%).
- `overlap-analysis.md` enumerates every pool with ≥ 2 levers.
- `sensitivity.md` ranks atomic drivers by risk-adjusted swing.
- `workbook` recomputes under perturbation; identity closure is callable.

---

## 3. Validation steps

1. **Base ties to audited financials.** The base-year in-scope total reconciles to the P&L line IDs in `S-01`. A base that does not tie is a fail.
2. **Every input number is in `assumptions.csv`.** Spot-check five randomly selected cells; each resolves.
3. **Horizon gate is enforced.** No lever in the headline aggregate reaches run-rate after target-year-end.
4. **Materiality floor is applied.** Levers below the floor are either batched or dropped, not shown as separate bars.
5. **Overlap analysis exists for every shared pool.** Any pool with two or more levers has a sequential-application computation.
6. **`p_exec` and `p_realise` are calibrated.** Either against prior-programme data (with source) or against a documented default that is flagged.
7. **Waterfall identity closes within 0.5%.** `base + Σ(bars) = target`.
8. **Risk-adjusted is the headline.** Gross is shown pre-risk but not used as the commitment.
9. **Sensitivity ranks atomic drivers.** A tornado showing lever-level aggregates without the atomic-driver decomposition is incomplete.
10. **Provenance mix is documented.** `H`, `A`, `A→H`, `R` counts appear in the deliverable footer.
11. **Rejected AI levers are logged.** An empty `R` column is a flag that the selection step was skipped.

---

## 4. Rubric / review checklist

Grade 0 / 1 / 2 per dimension. Pass = 18+/28, no single zero in dimensions 1, 5, 7, or 8.

| # | Dimension | 0 = absent | 1 = present but shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Frame discipline** | Freeform scope | Scope + period only | Scope, period, overlap policy, horizon gate, risk-adj calibration |
| 2 | **Base tie** | Base does not reconcile | Reconciles to P&L total, not to lines | Reconciles to line IDs in audited financials |
| 3 | **Lever breadth** | Short, obvious list | 10–15 candidates | 20–40 AI candidates, categorised, with rejection log |
| 4 | **Lever selection discipline** | Everything shortlisted | Horizon or materiality applied | Owner + horizon + materiality all applied explicitly |
| 5 | **Lever sizing identity** | Hand-waved numbers | Gross only | Gross and risk-adjusted per lever, each tied to atomic drivers |
| 6 | **Risk-adjustment calibration** | Default multipliers unlabelled | Documented default | Calibrated to client prior programmes, cited |
| 7 | **Overlap handling** | Additive sum | Overlap noted inline | Sequential-application on every shared pool; explicit no-double-count bar |
| 8 | **Waterfall closure** | Does not close | Closes but not documented | Closes within 0.5%, closure logged, visible on exhibit |
| 9 | **Horizon gate** | Transition levers in headline | Some leakage | Headline aggregate contains only run-rate-at-horizon levers |
| 10 | **Sensitivity tornado** | Absent | Lever-level only | Atomic-driver ranking with tangible prioritisation takeaway |
| 11 | **Headline framing** | Gross as commitment | Both shown, ambiguous | Risk-adjusted as headline; gross pre-risk-labelled |
| 12 | **Provenance log** | Absent | Partial | Columned per assumption; `R` rows present |
| 13 | **Workbook executability** | Static document | Formulae only | Identity closure + tornado recompute under perturbation |
| 14 | **Reviewer round-trip** | Cannot trace a bar | Trace with effort | Reviewer can trace any bar to (atomic driver, source, overlap, risk adj) in under two minutes |

Score template:

```
Frame discipline                /2
Base tie                        /2
Lever breadth                   /2
Lever selection discipline      /2
Lever sizing identity           /2
Risk-adjustment calibration     /2
Overlap handling                /2
Waterfall closure               /2
Horizon gate                    /2
Sensitivity tornado             /2
Headline framing                /2
Provenance log                  /2
Workbook executability          /2
Reviewer round-trip             /2
                               ────
Total                          /28
```

---

## 5. Common mistakes

- **Additive aggregation on a shared pool.** Two 15% levers on the same pool do not sum to 30%; sequential application is required. The no-double-count bar is not optional.
- **Using gross as the commitment.** Clients will miss the commitment; consultants will be blamed. Risk-adjusted is the headline.
- **`0.8 × 0.8` as the universal risk adjustment.** Without calibration against the client's prior-programme delivery rate, the multiplier is decorative. Calibrate, or flag the default.
- **Levers that cannot reach run-rate by target-year-end in the headline aggregate.** Transition levers systematically overstate the deliverable. Horizon gate is binary.
- **Materiality-below-floor levers shown as separate bars.** Clutter the exhibit and dilute the signal. Batch or drop.
- **Benchmarks fabricated by the assistant and accepted as sources.** Benchmarks are human-sourced; AI proposes leads.
- **Sensitivity run at the lever level.** Loses the actionable "instrument this driver first" signal. Rank atomic drivers.
- **±25% perturbation applied to drivers with σ ≤ 3%.** Over-stated ranges mislead. Use measured distributions where available; use a documented rule where not.
- **Owner column populated with "to be identified."** Nameless levers do not execute. If no owner exists, that is itself a finding.
- **Overlap between a cut lever and a reallocation lever treated as independent.** L-11 (cut) and L-13 (reallocation of what was cut) are composed, not independent; the composition rule is explicit in §2.5.
- **A tree of assumptions without a provenance log.** Reviewers cannot distinguish assistant-authored from human-authored inputs. Provenance is a column, not a footer note.
- **Shipping without the waterfall closure check.** A single `[identity-break]` on a bar invalidates the aggregate.
- **Ignoring the inflation and target-year-investments bars.** Reductions are reported against the target, not against the base. Pretending the residual base does not inflate hides a ~4%+ headwind.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0)** — `MEASURE-2.9` on model explainability (the risk-adjusted bar makes uncertainty visible on the deliverable itself); `MANAGE-2.3` on escalation of material uncertainty to humans (the horizon gate and overlap analysis are explicit escalations rather than silent adjustments). <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — `ML09: Output Integrity Attack`. The identity-closure and overlap-adjustment checks mitigate the characteristic arithmetic failure mode of AI-drafted cost cases. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — `AML.T0051: LLM Prompt Injection` applies where the assistant retrieves benchmark figures from the open web; keeping benchmark sourcing on the human side narrows the injection surface for the sizing step. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference deliberately does not invent):

- The client's audited FY2025 P&L and the FY2027 run-rate target.
- The client's prior-programme post-mortems used to calibrate `p_exec` and `p_realise`.
- The vendor proposals, contract samples, and policy documents that anchor the atomic drivers.
- The owner role for each lever and the time-to-impact against the client's actual change-control cadence.

The waterfall-with-sensitivity pattern is a standard cost-programme technique across consulting methodology. This solution does not cite a specific paginated edition of that literature; the learner is expected to cross-reference whatever operational-planning canon their firm uses.
