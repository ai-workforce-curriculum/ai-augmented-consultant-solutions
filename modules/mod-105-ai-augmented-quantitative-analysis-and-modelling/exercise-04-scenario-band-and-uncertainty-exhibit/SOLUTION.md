# Exercise 04 — Scenario-Band and Uncertainty Exhibit — Solution

> Reference solution for `mod-105-ai-augmented-quantitative-analysis-and-modelling/exercise-04-scenario-band-and-uncertainty-exhibit`.
>
> This is a **design exercise with a runnable artifact**. The learner's deliverable is a scenario-band exhibit — a decision-relevant forecast that reports a band, not a point, and names the drivers that generate the band's width — plus a one-page uncertainty exhibit that explains to a non-technical reviewer what the band does and does not promise. Grade on (a) the honesty of the band construction (no false precision, no pseudo-Monte-Carlo theatre), (b) the discipline of the assumption log that generates the band, and (c) the legibility of the exhibit to a reviewer who does not share the model.

---

## 1. Solution overview

Consulting deliverables fail at communicating uncertainty for two opposite reasons. The first is **false precision**: a single number ("$127.3m by FY2028") that implies accuracy the model cannot deliver. The second is **theatrical uncertainty**: a Monte Carlo output with ten thousand runs, a 90% confidence interval of [$74m, $186m], and no indication of which input drove the width — which is a point estimate with extra steps, because the reviewer still cannot act on the result.

A **scenario band** is the honest middle. It names three to five scenarios on a decision-relevant axis (not on an arbitrary optimistic/pessimistic axis), it reports a number per scenario, and it attaches an **uncertainty exhibit** that decomposes the band's width into the drivers that produced it. The exhibit is a planning tool, not a confidence tool — the reviewer uses it to decide which scenario to commit against, which drivers to instrument, and which contingencies to hold.

The **assist-then-anchor** pattern applies to scenario work with a specific adjustment:

1. **AI proposes the axis of uncertainty, not the numbers.** The assistant generates candidate framings for the scenario axis (regulatory outcome, macro condition, customer-adoption rate, competitive response, product-ship date). The human selects the axis that aligns with the sponsor's actual decision.
2. **Scenarios are discrete and named.** Not "low / base / high" (which are not decision-relevant and invite anchoring bias) but the actual states of the world ("Rule 2026-34 adopted as drafted" vs. "diluted in enforcement guidance" vs. "struck down on judicial review"). Each scenario has a label a sponsor can repeat without ambiguity.
3. **Each scenario has a one-paragraph narrative and an input-vector delta from the base.** Running the base model with the scenario's input deltas produces the scenario's number. The number is an output of the assumption delta, not an input.
4. **The band's width is decomposed.** The uncertainty exhibit shows which drivers contribute what share of the gap between the lowest and highest scenario numbers. This is a sensitivity tornado on *scenarios*, not on arbitrary perturbations.
5. **Probability weighting is optional, and when used is cited.** A weighted expected value with no stated prior is false precision wearing statistical clothing. Probabilities are either cited (prediction-market odds, analyst-poll median, named-expert elicitation) or omitted. "Use 40/40/20 as a reasonable split" is not a defensible prior.
6. **AI assists legibility of the exhibit.** Once the band is built, the assistant drafts the one-page narrative that explains it to a non-technical reviewer. The human edits for accuracy; the assistant's draft is checked against the model, not the model against the draft.

This solution is a direct instantiation of **NIST AI RMF** `MEASURE-2.9` (model explainability) and `MAP-5.1` (document impacts and dependencies for downstream consumers). The scenario-band exhibit is a specific mitigation against the **OWASP ML Top 10 ML09 — Output Integrity Attack** pattern of a single AI-generated number presented with inappropriate confidence. `MITRE ATLAS AML.T0051 — LLM Prompt Injection` applies where the assistant retrieves scenario-defining facts (regulatory drafts, analyst forecasts); mitigation is to treat those retrievals as leads to primary sources, not as sources themselves.

The deliverable is two artifacts: the scenario-band exhibit (numbers + width decomposition) and the uncertainty exhibit (the one-page explainer). A reviewer should be able to read the second in ninety seconds.

---

## 2. Worked answer

### 2.1 Frame the decision before naming scenarios

Scenario work collapses when the scenarios are not tied to a specific decision. The frame fixes the decision first.

```
SCENARIO FRAME — SB-2026-Q4-001

SPONSOR
  [Client]'s investment committee, deciding whether to greenlight a
  $[X]m build-out of [capability Y] over FY2027–FY2028.

DECISION
  Specifically: approve the build-out, approve a scaled-down variant,
  defer the decision 6 months pending [specified evidence], or
  decline.

DECISION-RELEVANT METRIC
  FY2028 EBITDA contribution from [capability Y], at run-rate.
  (Secondary: FY2028 revenue from [capability Y]; cash-flow
   break-even date; ROIC vs cost-of-capital hurdle.)

DECISION THRESHOLD
  Committee approves at EBITDA_FY28 ≥ $[T]m (equivalent to ROIC
  of [...] over [...]).

TIME HORIZON
  FY2027 ramp; FY2028 run-rate reported as the headline.

AXIS OF UNCERTAINTY (SELECTED FROM §2.2)
  [Named axis]; see §2.2 for the alternative axes the assistant
  proposed and the rationale for selecting this one.

NUMBER OF SCENARIOS
  Three scenarios in the headline band. (Five appear in an
  appendix for sensitivity completeness; three in the headline
  because committee attention is finite and three-vs-five is a
  communication choice, not a modelling one.)

BASE MODEL
  Driver-tree P&L from exercise-02 (DT-2026-Q4-001). Scenarios
  are applied as input-vector deltas to that model; the model
  is not re-structured per scenario.
```

Three features of this frame are load-bearing:

- **The metric is decision-relevant.** FY2028 EBITDA aligns with the committee's actual approve/defer threshold. Reporting FY2028 revenue instead would invite a different argument.
- **The axis of uncertainty is the selected one from a candidate list.** The assistant proposes candidates; the human selects. The selection rationale is recorded (see §2.2) so a reviewer can see what was *not* chosen.
- **Scenarios apply to a shared base model.** If each scenario reruns a different model structure, the scenarios are incomparable and the band is meaningless.

### 2.2 Candidate axes of uncertainty (AI breadth, human select)

The scenario axis is the single most consequential modelling choice in the exercise. The assistant is prompted to propose multiple axes so the human can compare.

```
AXIS PROPOSAL PROMPT (verbatim)

You are proposing candidate axes of uncertainty for a scenario analysis.

INPUT
  Decision:                [verbatim from §2.1]
  Decision-relevant metric: [...]
  Decision threshold:       [...]
  Time horizon:             [...]
  Material prior facts:     [cite-anchored list — regulatory drafts,
                             macroeconomic forecasts, named competitor
                             announcements, customer-adoption signals
                             the client has observed]

TASK
  Propose 4–6 candidate axes of uncertainty. Each axis:

    axis_id | axis_name | description | discrete scenarios on this axis |
      driver(s) in the base model affected | observability (what signal
      would tell us which scenario is real) | time to resolution

  Rules:
    - Axes must be distinct.  "Adoption fast/slow" and "churn
      low/high" are two different axes, not two states on one axis,
      unless adoption and churn are mechanically coupled in the
      base model (in which case say so).
    - Scenarios on each axis must be named states of the world.
      "Low / base / high" is not acceptable; "Rule adopted as
      drafted / diluted in enforcement guidance / struck down" is.
    - The axis must be decision-relevant. An axis along which every
      scenario clears the decision threshold is not useful.
    - For each axis, state the observable signal that would move
      the decision-maker from one scenario to another.

PROHIBITED
  - Do not pre-rank the axes.
  - Do not invent regulatory drafts, analyst forecasts, or customer
    signals. If a fact would help define the axis, name the kind of
    fact needed — do not fabricate.
```

For the worked example (a build-out whose returns depend on a pending regulatory change, a customer-adoption curve, and a competitive-response question), the assistant typically returns five candidates:

```
AXIS CANDIDATES — SB-2026-Q4-001

X-01 | Regulatory outcome
      - Rule-2026-34 adopted as drafted, effective 2027-07-01
      - Rule-2026-34 diluted in enforcement guidance (dates and
        details public before FY2027-Q4)
      - Rule-2026-34 struck on judicial review (no earlier than
        FY2028-Q2)
      Drivers hit:        addressable_population, attach_rate
      Observability:      agency publication, court docket
      Time to resolution: 6–18 months

X-02 | Customer-adoption pace
      - Lead-indicator cohort hits 40% adoption by end of FY2027
      - Cohort hits 25% adoption
      - Cohort hits 15% adoption
      Drivers hit:        attach_rate × time, churn
      Observability:      quarterly cohort dashboard
      Time to resolution: 4–8 quarters

X-03 | Incumbent competitive response
      - No material response until FY2028
      - Incumbent launches competing bundle Q3 2027
      - Incumbent prices below cost for 4 quarters
      Drivers hit:        win_rate, discount_pct, churn
      Observability:      competitor announcement, pricing changes
                          observed in sales cycles
      Time to resolution: 1–4 quarters

X-04 | Macro condition
      - Mid-case macro per [cited forecast baseline]
      - Recession starting 2027-H2 (−1.5pp GDP over 4 quarters)
      - Sustained expansion (+0.8pp vs baseline)
      Drivers hit:        new_business, expansion, churn jointly
      Observability:      macro data releases
      Time to resolution: continuous

X-05 | Internal build quality / timing
      - On-time, in-spec launch
      - 3-quarter slip, no scope cut
      - On-time but with a scope cut that removes feature set [F]
      Drivers hit:        start of ramp, win_rate at launch
      Observability:      internal programme status
      Time to resolution: 1–3 quarters

SELECTION (human-authored)
  X-01 selected as the primary axis. Rationale: the committee's
  decision is dominated by whether Rule-2026-34 holds; macro
  (X-04) and competitive (X-03) effects are at least an order of
  magnitude smaller in sensitivity (verified against the exercise-02
  driver tree). X-05 is held as a parallel axis in the appendix
  because build-timing is controllable by the client and should
  be scenarioed but should not define the headline.
```

The explicit rejection of `low / base / high` is deliberate. Those labels appear in every weak scenario deliverable and they are not decision-relevant. "Rule adopted / diluted / struck" is.

### 2.3 Build the scenarios: narrative + input-vector delta

Each selected scenario gets a one-paragraph narrative written by the human, and a vector of input deltas applied to the base model. The output is the scenario's number.

```
SCENARIOS — SB-2026-Q4-001, on axis X-01

S-01 | ADOPTED AS DRAFTED
  Narrative:
    Rule-2026-34 takes effect 2027-07-01 as drafted. The in-scope
    addressable population expands by [X]% because [reason tied to
    the rule text, cited to S-30]. Attach rate on the new addressable
    population ramps per our modelled curve. Incumbents do not
    accelerate their compliance roadmaps (they rely on the agency's
    stated grace period).
  Input deltas (applied to DT-2026-Q4-001):
    addressable_population  +[X]%   (S-30, rule text section [...])
    attach_rate_curve       baseline
    win_rate                baseline
    discount_pct            baseline
    churn                   baseline
    ramp_start              2027-07-15
  Modelled EBITDA_FY28 contribution:  $[a]m
  Modelled revenue_FY28:              $[a']m

S-02 | DILUTED IN ENFORCEMENT GUIDANCE
  Narrative:
    The agency issues enforcement guidance in [period] that narrows
    the rule's scope by [cited mechanism]. Addressable population
    expansion is approximately half of S-01's. Timing slips to
    2027-Q4 as the market awaits the final guidance.
  Input deltas:
    addressable_population  +[X/2]%  (S-31, draft guidance analysis)
    attach_rate_curve       baseline shifted 1 quarter right
    ramp_start              2027-10-15
  Modelled EBITDA_FY28 contribution:  $[b]m

S-03 | STRUCK ON JUDICIAL REVIEW
  Narrative:
    An injunction in FY2027 halts enforcement, and a merits ruling
    in FY2028 vacates the rule. Addressable-population expansion
    does not materialise; some incumbents reverse early compliance
    investments. Win-rate pressure increases as incumbents compete
    on the unchanged base market.
  Input deltas:
    addressable_population  no change vs pre-rule
    win_rate                −[W]pp   (S-32, incumbent commentary)
    churn                   +[C]pp   on new logos acquired in
                                     anticipation of the rule
    ramp_start              N/A (programme replanned; this scenario
                                 carries a reinvestment write-down
                                 of $[R]m shown as a one-time)
  Modelled EBITDA_FY28 contribution:  $[c]m
```

Three disciplines this record enforces:

- **Deltas are to inputs, not to outputs.** "EBITDA goes down $20m" is not a scenario; "attach rate falls 3pp" is a scenario input that produces the EBITDA change through the base model.
- **Every delta carries a citation.** `S-30`, `S-31`, `S-32` resolve to rows in the source register. Un-sourced deltas are the mechanism by which scenarios become opinions.
- **Deltas are to the base model from exercise-02.** Scenarios do not restructure the model; a scenario that would restructure the model indicates the axis is wrong.

### 2.4 The scenario-band exhibit

The exhibit is a single chart (bar or horizontal band) plus a table. The chart shows the three scenario numbers on the decision-relevant metric; the table shows the input deltas that produced each number; the exhibit footer names the width decomposition from §2.5.

```
SCENARIO BAND — SB-2026-Q4-001
Metric: FY2028 EBITDA contribution, run-rate, $m
Axis:   X-01 Regulatory outcome of Rule-2026-34
Base model: DT-2026-Q4-001

  Decision threshold ($[T]m) ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─

  S-01 Adopted as drafted               [a]m ████████████████████
       (clears threshold by $[a-T]m)

  S-02 Diluted in enforcement           [b]m ████████████
       guidance
       (clears threshold by $[b-T]m)

  S-03 Struck on judicial review       [c]m ████
       (misses threshold by $[T-c]m)

  Scenario-band width (S-01 − S-03):   $[a-c]m

INPUT DELTAS (one row per scenario; see §2.3 for rationale)
  Scenario | population Δ | attach Δ | win_rate Δ | churn Δ |
             ramp start   | one-time
  S-01     | +X%          | baseline | baseline   | baseline|
             2027-07-15   | —
  S-02     | +X/2%        | shifted  | baseline   | baseline|
             2027-10-15   | —
  S-03     | 0            | baseline | −Wpp       | +Cpp    |
             N/A          | −$[R]m

WIDTH DECOMPOSITION (see §2.5)
  Addressable-population delta:   [p%] of band width
  Win-rate response:              [q%]
  Churn response:                 [r%]
  Ramp-start timing:              [s%]
  One-time reinvestment write-down: [t%]

PROBABILITY WEIGHTING
  [Prior source and date] implies S-01: [P1], S-02: [P2], S-03: [P3].
  Probability-weighted EBITDA_FY28: $[E]m.
  Weighting is optional reporting; see §2.6 for the honest reading.
```

The threshold line is the single most important mark on the chart. A band that straddles the threshold tells the committee which uncertainty has to resolve before the decision is safe; a band that clears the threshold on every scenario tells them the uncertainty is not decision-blocking.

### 2.5 Width decomposition

The band's width is $a − c. Each scenario applied several input deltas; the decomposition asks what share of the width each delta is responsible for. This is computed by applying each scenario's deltas one at a time, starting from the base, and attributing the incremental change to that delta.

```
WIDTH DECOMPOSITION — SB-2026-Q4-001
Band width: $[a − c]m (S-01 minus S-03)

Attribution, one factor at a time (order-preserving):

Starting point: base EBITDA_FY28 under baseline assumptions = $[E_base]m

Apply S-03's adverse deltas:
  (a) Addressable-population gap (S-03 is 0 vs S-01's +X%):
                                            ΔEBITDA = −$[Δa]m
  (b) Win-rate reduction (−Wpp):            ΔEBITDA = −$[Δb]m
  (c) Churn increase (+Cpp):                ΔEBITDA = −$[Δc]m
  (d) Ramp replan (no ramp vs mid-year):    ΔEBITDA = −$[Δd]m
  (e) One-time reinvestment write-down:     ΔEBITDA = −$[Δe]m

Running total = [a] − [Δa + Δb + Δc + Δd + Δe] = [c]   (identity-OK)

Attribution shares:
  (a) population        [Δa / (a − c)] %
  (b) win rate          [Δb / (a − c)] %
  (c) churn             [Δc / (a − c)] %
  (d) ramp              [Δd / (a − c)] %
  (e) one-time          [Δe / (a − c)] %

ORDER SENSITIVITY NOTE
  Attribution shares depend on the order deltas are applied
  because the drivers interact in the base model. The exhibit
  shows one order; a second order (reversed) is in the appendix.
  Shares that swing by more than ±5 percentage points between
  orders are flagged.
```

The order-sensitivity note is the honest disclosure. Attribution in nonlinear models is order-dependent; pretending otherwise misleads a reviewer. If the shares are stable across orders, the attribution is robust and the exhibit says so; if they are not, the exhibit says that too.

### 2.6 Probability weighting (optional and disciplined)

A weighted expected value is a single number that invites the same false-precision failure the band was meant to avoid. The rule in this solution is strict:

- **If a cited prior exists** (prediction market odds, an analyst poll with a median probability, an expert-elicitation protocol), it is reported with its source and date.
- **If no cited prior exists**, probability weighting is omitted. "Our judgement is 40/40/20" is not a defensible prior; it is a story about the storyteller's confidence.
- **The weighted number is never the headline.** The headline is always the band. The weighted number is a row in the footer labelled "Probability-weighted expected value (per prior [...] )" with the band still prominent above it.

For the worked example:

```
PROBABILITY WEIGHTING — SB-2026-Q4-001

Prior source:   [cited expert elicitation panel, date, methodology]
                       (S-40 — honest alternative: cite an analyst
                        poll, a regulatory-outcome prediction market,
                        or an internally conducted calibration
                        exercise with documented questions)
Prior values:   S-01: 0.45   S-02: 0.35   S-03: 0.20
Weighted EBITDA_FY28:
                0.45·[a] + 0.35·[b] + 0.20·[c] = $[E]m

Reading of this number:
  Not a forecast; an average of a trinomial over a discrete axis.
  The decision does NOT rest on $[E]m being above or below the
  threshold. The decision rests on the band and on the probability
  of the worst case materialising.
```

### 2.7 The uncertainty exhibit (the one-page explainer)

The second deliverable is a one-page explainer for a non-technical committee member. It is written last, after the band is built, and the assistant drafts it under constraint. The human edits for accuracy against the model.

```
UNCERTAINTY EXHIBIT — SB-2026-Q4-001 (one page)

WHAT THIS EXHIBIT DOES
  Shows FY2028 EBITDA from [capability Y] under three regulatory
  outcomes of Rule-2026-34. The exhibit is a planning tool, not a
  forecast — it names which outcomes clear the committee's approval
  threshold and which do not.

WHAT THE THREE SCENARIOS MEAN
  Adopted as drafted  — rule takes effect as written, mid-2027.
                        The capability's addressable population
                        expands by [X]%; our modelled EBITDA
                        contribution is $[a]m.
  Diluted in guidance — the agency narrows the rule post-publication.
                        Addressable-population expansion is roughly
                        half of the first case; EBITDA is $[b]m.
  Struck in court     — the rule is vacated on judicial review.
                        Addressable-population expansion does not
                        materialise; we also face competitive
                        pressure on the existing base and a one-time
                        reinvestment write-down. EBITDA is $[c]m.

WHAT MOVES THE NUMBERS THE MOST
  (From the width decomposition, §2.5.)
  The rule's effect on the addressable population drives roughly
  [p]% of the gap between the best and worst scenarios. Win-rate
  and churn under the "struck" scenario together drive [q+r]%.
  Ramp timing drives [s]%. The one-time reinvestment write-down
  drives [t]%.

WHAT THIS EXHIBIT DOES NOT PROMISE
  - No probability is attached unless a cited prior exists.
  - Scenarios are discrete; the real world will land between them.
  - Macro and internal-build-quality axes are in the appendix,
    not here; they are smaller than the regulatory axis and
    including them would clutter the decision.
  - Numbers inherit the base model's uncertainty (see §2.5 of
    DT-2026-Q4-001).

WHAT THE COMMITTEE CAN DO WITH THIS
  - Approve, if the probability of the "struck" scenario is
    acceptable to the committee given its $[T−c]m miss.
  - Scale down the build-out so that the "struck" scenario does
    not fall below the threshold (sized at $[...]m lower capex).
  - Defer the approve/decline decision until the enforcement
    guidance (S-02 signal) resolves — expected within [N] months.
  - Decline, if the band width is too large given the committee's
    risk appetite.

ASSUMPTIONS LIKELY TO BE CHALLENGED
  - Attach-rate curve on the newly addressable population
    (assumes [curve], S-20).
  - Incumbent response timing in the "struck" scenario (assumes
    [response], S-32).
  - Size of the one-time reinvestment write-down (assumes [...],
    S-33).

HOW TO READ THE BAND
  The dashed line is the committee's approval threshold. Bars
  that cross the line pass; bars below the line miss. The
  committee's decision depends on the probability of the bars
  below the line, not on the average height of all bars.
```

The exhibit is one page. A reviewer who does not read the model should be able to defend the decision after reading this page. If the exhibit is longer than one page, the committee does not read it and the model's discipline is wasted.

### 2.8 Decision rationale

Five design choices deserve defence:

**Why scenarios are discrete and named, not low/base/high.** "Low/base/high" invites anchoring bias (reviewers default to the base) and is not decision-relevant. Named states of the world ("rule adopted / diluted / struck") force the discussion onto the right axis — the one the decision actually turns on.

**Why the headline is the band, not a weighted expected value.** The weighted expected value is a single number that invites the same false precision the band is meant to avoid. The band preserves the structure of the uncertainty: a committee sees the worst case and asks "what if that happens," which is the question the decision requires.

**Why probability weighting requires a cited prior.** Uncited priors are stories about the storyteller's confidence. The discipline is strict because the alternative is so common in consulting decks (40/40/20 everywhere, with no justification).

**Why the width decomposition exists.** A band without a width decomposition tells a committee "there is uncertainty" but not "where it comes from." The decomposition makes the drivers of uncertainty actionable: instrument this driver, hedge that driver, defer until this signal resolves.

**Why order sensitivity is disclosed.** Attribution in nonlinear models is order-dependent. Presenting a single ordering as if it were the ordering misleads. The appendix contains the reversed ordering; the exhibit flags drivers whose share swings materially.

---

## Implementation

The learner builds a scenario band against a real decision.

### File layout

```
engagement-folder/
├── frame.md                § 2.1
├── axis-proposals.md       § 2.2   AI-proposed axes with rejection log
├── scenarios.md            § 2.3   narrative + input deltas per scenario
├── band-exhibit.md         § 2.4
├── width-decomposition.md  § 2.5
├── probability-note.md     § 2.6   either cites a prior or states that
│                                   none is used
├── uncertainty-exhibit.md  § 2.7   the one-page explainer
├── assumptions.csv         every input delta, one row
└── workbook.{xlsx|py|sql}  runs base + scenarios + decomposition
```

### `assumptions.csv` header

```csv
assumption_id,scenario_id,field,value_base,value_scenario,unit,source,date,retrieved,provenance,notes
```

Every delta has a row. `provenance`: `H` / `A` / `A→H` / `R`. Rejected AI-proposed deltas are kept with `R` and a rejection reason.

### Minimal `workbook.py` sketch (illustrative)

```python
# scenarios.py — illustrative skeleton, not a working model
from dataclasses import dataclass, field
from itertools import permutations

@dataclass
class Scenario:
    scenario_id: str
    name: str
    deltas: dict           # input name -> override value
    one_times: float = 0.0 # negative = write-down
    narrative_source: str = ""

def run_model(base_inputs: dict, deltas: dict, one_times: float, base_model):
    inputs = {**base_inputs, **deltas}
    return base_model(inputs) + one_times

def width_decomposition(base_inputs, worst_scenario, order, base_model):
    """Order-sensitive attribution of the band width.
    order: list of delta keys defining the application order.
    Returns [(delta_key, incremental_impact), ...] closing to full width."""
    inputs = dict(base_inputs)
    prev = base_model(inputs) + 0.0
    impacts = []
    for key in order:
        inputs[key] = worst_scenario.deltas[key]
        current = base_model(inputs)
        impacts.append((key, current - prev))
        prev = current
    # one-time last
    current = prev + worst_scenario.one_times
    impacts.append(("one_time", current - prev))
    return impacts

def check_order_sensitivity(base_inputs, worst_scenario, base_model):
    """Try two orders and flag deltas whose share swings > 5pp."""
    keys = list(worst_scenario.deltas.keys())
    forward = width_decomposition(base_inputs, worst_scenario, keys, base_model)
    reverse = width_decomposition(base_inputs, worst_scenario,
                                  list(reversed(keys)), base_model)
    total = sum(v for _, v in forward)
    share_f = {k: v/total for k, v in forward}
    share_r = {k: v/total for k, v in reverse}
    flags = {k: abs(share_f[k] - share_r[k]) for k in share_f}
    return {"forward": forward, "reverse": reverse,
            "flagged": {k: f for k, f in flags.items() if f > 0.05}}
```

The workbook makes the band re-computable under input edits, and the decomposition re-attributable under order changes. A static exhibit without this backing is brittle; the first client question invalidates it.

### Submission ready when

- `frame.md` names the decision, metric, threshold, horizon, and axis selection.
- `axis-proposals.md` lists ≥ 4 candidate axes from the AI step with a documented selection.
- `scenarios.md` has 3 scenarios (headline), each with narrative, input deltas, and cited sources.
- `band-exhibit.md` shows the band, the threshold line, the input-delta table, and the width decomposition footer.
- `width-decomposition.md` is order-sensitivity-checked.
- `probability-note.md` either cites a prior or explicitly declines to weight.
- `uncertainty-exhibit.md` is one page and readable in ninety seconds.
- `assumptions.csv` resolves every delta to a source and provenance.
- `workbook` re-runs scenarios and decomposition under perturbation.

---

## 3. Validation steps

1. **Decision is named.** `frame.md` states the approve/scale-down/defer/decline decision, not a generic "evaluate uncertainty."
2. **Metric is decision-relevant.** The reported metric matches the committee's actual threshold. Reporting revenue for an EBITDA decision is a fail.
3. **Axis of uncertainty is the decision-dominant axis.** The width decomposition confirms the selected axis dwarfs alternatives. An axis selected for narrative convenience fails.
4. **Scenarios are named states of the world.** "Low / base / high" is a fail. Scenario labels are sentences a committee member can repeat.
5. **Every delta has a source.** Spot-check five randomly selected deltas; each resolves to `assumptions.csv`.
6. **Scenarios share the base model.** No structural re-modelling per scenario.
7. **Threshold line is drawn on the exhibit.** A band without the threshold mark is incomplete.
8. **Width is decomposed and order-sensitivity-disclosed.** Shares present; order flags present for shares that swing more than ±5pp.
9. **Probability weighting is either cited or absent.** Uncited priors are a fail.
10. **One-page uncertainty exhibit exists and is one page.** Over-length is a fail.
11. **Rejected AI proposals are logged.** `R` rows in `assumptions.csv` and the axis-rejection list in `axis-proposals.md`.
12. **Workbook re-runs on perturbation.** A reviewer modifies one delta; the band and the decomposition update.

---

## 4. Rubric / review checklist

Grade 0 / 1 / 2 per dimension. Pass = 18+/28, no single zero in dimensions 1, 3, 4, 7, or 10.

| # | Dimension | 0 = absent | 1 = present but shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Decision frame** | Generic scenario question | Decision named, metric vague | Decision, metric, threshold, horizon all explicit |
| 2 | **Axis candidate breadth** | One axis | 2–3 candidate axes | 4–6 AI-proposed axes with documented selection |
| 3 | **Axis selection discipline** | Chosen for narrative | Chosen for breadth | Selected because it dominates width under the exercise-02 model |
| 4 | **Scenario naming** | Low/base/high | Named but generic | Named states of the world with cited definitions |
| 5 | **Input-delta sourcing** | Deltas unsourced | Some sourced | Every delta in `assumptions.csv` with publisher, section, date |
| 6 | **Shared base model** | Each scenario re-modelled | Shared with ad-hoc edits | Scenarios are pure input vectors applied to one base |
| 7 | **Threshold line on exhibit** | Absent | Present but unlabelled | Present, labelled, used to shape the committee options |
| 8 | **Width decomposition** | Absent | Present, no order check | Present with order-sensitivity check and flagged drivers |
| 9 | **Probability-weighting discipline** | Uncited prior used | Prior documented but weighting dominates headline | Either cited prior (and band remains headline) or no weighting |
| 10 | **Uncertainty exhibit legibility** | Multi-page, technical | One page but dense | One page, 90-second read, assumptions-to-be-challenged listed |
| 11 | **AI provenance log** | Absent | Partial | Columned, with `R` rows for rejections |
| 12 | **Workbook executability** | Static | Formulae only | Band + decomposition recompute under perturbation |
| 13 | **Appendix completeness** | Appendix missing | Appendix with secondary axes | Appendix with alternative axes AND reversed-order decomposition |
| 14 | **Reviewer round-trip** | Cannot defend after reading one page | Can defend with effort | Non-technical reviewer can defend the decision after the one-page exhibit alone |

Score template:

```
Decision frame                   /2
Axis candidate breadth           /2
Axis selection discipline        /2
Scenario naming                  /2
Input-delta sourcing             /2
Shared base model                /2
Threshold line on exhibit        /2
Width decomposition              /2
Probability-weighting discipline /2
Uncertainty exhibit legibility   /2
AI provenance log                /2
Workbook executability           /2
Appendix completeness            /2
Reviewer round-trip              /2
                                ────
Total                           /28
```

---

## 5. Common mistakes

- **Low / base / high scenarios.** Non-decision-relevant, anchoring-biased, and typically chosen to produce the band width the author wants. Named states of the world are the only acceptable labels.
- **Uncited probability weighting.** "We'll use 40/40/20 as a reasonable split" is not a prior; it is a decorative multiplier. Cite or omit.
- **The weighted expected value as the headline.** Collapses the band into a single number, defeating the exercise.
- **Deltas applied to outputs rather than inputs.** "In this scenario EBITDA is $20m lower" is a conclusion, not a scenario. Inputs change; outputs result.
- **Per-scenario model re-modelling.** Makes scenarios incomparable and the band meaningless. Scenarios are input vectors into one base model.
- **No threshold line on the exhibit.** A band without the threshold line hides the decision. Draw it.
- **Width decomposition without order-sensitivity disclosure.** Nonlinear models produce order-dependent attribution. Disclose and flag.
- **A multi-page uncertainty exhibit.** Committee attention is finite. One page or it does not get read.
- **Scenarios the committee cannot act on.** If no scenario changes the decision, the axis is wrong — revisit §2.2.
- **Assuming the AI-proposed axis without challenge.** The selection step is where human judgement is most needed. Record the rejection reasons for the unselected axes.
- **Not updating the uncertainty exhibit when the band changes.** Revisions of the model that do not propagate to the one-page exhibit produce a stale deliverable the committee sees.
- **Pretending macro, competitive, and build axes do not exist.** They do; they belong in the appendix with their own smaller bands. Headline on the dominant axis; secondary axes acknowledged.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0)** — `MEASURE-2.9` on model explainability (the width decomposition is the explainability artifact for a scenario band); `MAP-5.1` on documenting impacts and dependencies for downstream consumers (the uncertainty exhibit is the downstream-reader's artifact). <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — `ML09: Output Integrity Attack`. The discipline around uncited priors and point-estimate headlines mitigates the characteristic failure of AI-drafted forecast decks: single confident numbers produced without a legible dependency on inputs. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — `AML.T0051: LLM Prompt Injection` applies when the assistant retrieves scenario-defining facts (regulatory drafts, analyst forecasts). Treating those retrievals as leads to primary sources rather than as sources themselves is the mitigation. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference deliberately does not invent):

- The committee's actual decision and threshold.
- The regulatory, macroeconomic, or competitive primary sources that anchor each scenario's input deltas.
- Any cited prior used for probability weighting (prediction-market odds, analyst poll, expert-elicitation protocol with documented questions).
- The exercise-02 driver-tree model the scenarios are applied to.
- The attach-rate curves, incumbent-response assumptions, and reinvestment write-down estimates that inform the deltas.

The scenario-band-with-uncertainty-exhibit pattern draws on standard scenario-planning methodology (notably the emphasis on discrete named states of the world rather than symmetric optimistic/pessimistic bands). This solution does not cite a specific paginated edition of that literature; the learner is expected to cross-reference whatever scenario-planning canon their firm uses.
