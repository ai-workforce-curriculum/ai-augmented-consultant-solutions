# Exercise 02 — Driver-Tree P&L with AI Assist — Solution

> Reference solution for `mod-105-ai-augmented-quantitative-analysis-and-modelling/exercise-02-driver-tree-p-and-l-with-ai-assist`.
>
> This is a **design exercise with a runnable artifact**. The learner's deliverable is a driver-tree P&L — a single page that decomposes revenue and cost line items down to the atomic levers an operator can actually move, with each node tied to an input in a model workbook. Grade on (a) the correctness of the identity arithmetic at every node, (b) the traceability from each atomic driver back to a cited source, and (c) the honesty of the AI-assist handoff — which nodes were human-drafted, which were AI-proposed, and how AI proposals were adjudicated.

---

## 1. Solution overview

A P&L is a reporting artifact. A driver tree is an operating artifact. The two are routinely confused: the client asks "how do we grow EBITDA 300bps" and receives a line-item P&L with narrative, which answers the reporting question and completely misses the operating one. Growth and margin come from a small number of drivers that the organisation can actually influence; the driver tree is the explicit decomposition that names them, assigns them to owners, and makes their sensitivity legible.

An AI assistant is unusually good at the two things driver-tree work demands most: proposing candidate decompositions over a wide space (volume × price × mix × take-rate × churn × attach × unit cost × ...) and catching identity errors ("your sub-nodes don't sum to the parent"). It is unusually bad at the thing a driver tree most needs: knowing which drivers are actually controllable by *this* organisation, on *this* time horizon, with *these* data available. The **assist-then-anchor** pattern separates the two:

1. **AI proposes the candidate decomposition breadth-first.** For each P&L line, the assistant generates candidate driver subtrees, each with explicit identity equations. Candidates are generated redundantly — several alternative decompositions per line — so the human can compare rather than accept the first plausible tree.
2. **The human anchors drivers to data and ownership.** Each proposed driver is accepted, rejected, or deferred by three tests: (a) is there a cited data source for its current value, (b) is there a named owner inside the client who moves this driver, and (c) is the move-size defensible at the engagement's horizon.
3. **Identity arithmetic is enforced at every node.** Child nodes must sum, multiply, or combine (per an explicit identity equation at the parent) to the parent value. The assistant is used to check these identities on every pass; a node that does not close is marked `[identity-break]` and does not ship.
4. **AI proposes sensitivity ranges from the atomic drivers; the human bounds them.** A range of ±20% on an input the client cannot move by more than ±3% is a sensitivity exhibit that misleads. Bounding is a human judgement call at the engagement level.
5. **A provenance log records which nodes came from where.** `H` = human-drafted, `A` = AI-proposed and human-accepted, `A→H` = AI-proposed and substantially rewritten, `R` = AI-proposed and rejected (logged with reason).

This is a direct application of **NIST AI RMF** `GOVERN-3.2` (human oversight of AI outputs at decision points) and `MEASURE-2.3` (interpretability of AI-assisted outputs — a tree with a provenance log is interpretable; a tree without is not). The identity-checking step is a specific mitigation against **OWASP ML Top 10 ML09 — Output Integrity Attack** and against the broader "confidently wrong arithmetic" failure mode that assistants exhibit when asked to produce complex nested math. `AML.T0051 — LLM Prompt Injection` in the **MITRE ATLAS** matters here only to the extent the assistant is fetching benchmarks from the open web; the mitigation is to keep the assistant on the decomposition side of the workflow and to require human sourcing of benchmark values.

The deliverable is a single, dense, printable page (the driver tree) plus a workbook that implements it. The page is what the client reviewer looks at; the workbook is what an analyst can interrogate.

---

## 2. Worked answer

### 2.1 Fix the P&L frame before decomposing

The driver tree collapses if the P&L frame is ambiguous. Three fields are fixed before the assistant is engaged.

```
P&L FRAME — DT-2026-Q4-001

SPONSOR
  [Client]'s CFO office, preparing the FY2027 operating-plan review.

UNIT OF ANALYSIS
  [Business unit | product line | geography slice | legal entity].
  The driver tree decomposes this unit's P&L only; shared-service
  allocations and corporate overhead are handled separately in [...].

REPORTING PERIOD
  Base year: FY2025 actuals (source: [audited financials, S-01]).
  Plan year: FY2027.
  Bridge years: FY2026 forecast per [S-02].

P&L STRUCTURE
  Revenue
    − Variable cost of revenue
      = Gross margin
        − Customer-facing opex (sales, marketing, services)
          = Contribution margin
            − Fixed opex (R&D, G&A, platform)
              = EBITDA

DRIVER-TREE DEPTH
  Target: every revenue and cost line decomposed down to drivers an
  operator can move by a named lever (pricing action, hiring plan,
  sourcing change, product-mix decision). Stop decomposing when the
  next level is not actionable.

DATA AVAILABILITY
  Identify, for each candidate driver, whether a cited current value
  exists:
    - internal systems of record (CRM, ERP, billing)
    - audited financials
    - operational dashboards
    - benchmarks (with cited source)
  Drivers with no cited current value are flagged `[no-data]` and
  either sourced or dropped.
```

The data-availability field is where most driver trees quietly fail. A beautiful decomposition against drivers no one can measure is a slide; it is not a planning tool.

### 2.2 Assist: AI proposes candidate decompositions

The assistant is prompted to propose multiple decompositions per line so the human can compare. The prompt is explicit that the model is proposing *shape*, not committing *values*. Numbers in the output are placeholders tied to data-availability flags, not sourced figures.

```
DRIVER-TREE PROPOSAL PROMPT (verbatim)

You are proposing a driver-tree decomposition for one P&L line.

INPUT
  P&L line:       [e.g., "Revenue"]
  Unit of analysis: [BU / product / geography]
  Business model:   [e.g., "B2B SaaS, named-user seat pricing, with a
                     consumption add-on; multi-year contracts"]
  Available data:   [list of systems the client can query]
  Horizon:          [plan-year]

TASK
  Produce 2–3 ALTERNATIVE decompositions of the input line into
  drivers. For each alternative:

    1. State the top-level IDENTITY equation.
       Example:
         Revenue = Customers × ARPU
         Revenue = (Seats × Price_per_seat_net_of_discount)
                 + (Consumption_units × Price_per_unit)
         Revenue = New_business + Expansion + Renewal − Churn
    2. Decompose each child one further level with its own identity
       equation, down to drivers plausibly measurable in the systems
       named in "Available data."
    3. Mark each terminal driver with one of:
         [ops-lever]     — a lever an operator could move
         [structural]    — a structural fact (market size, cohort size)
         [composite]     — needs further decomposition before planning
    4. For each terminal driver, state the DATA ANCHOR you would
       expect:
         [CRM]   [ERP]   [billing]   [ops-dashboard]   [benchmark]
         [no-data]    — if no anchor exists today
    5. Identify one or two IDENTITY RISKS in the decomposition —
       places where the child nodes may not cleanly sum/multiply
       to the parent (e.g., overlap between "New_business" and
       "Expansion" if an existing customer buys a new product).

RULES
  - Do not populate numbers for any node. Use the token [value] in
    the position where a number will go.
  - Do not assert the decomposition "the right one." Produce
    alternatives so the human can compare.
  - Do not invent data anchors. If a driver is not measurable in the
    named systems, mark it [no-data].

OUTPUT FORMAT
  One block per alternative:
    ALTERNATIVE A
      TOP IDENTITY: [equation]
      TREE:
        Revenue [value]
        ├── Child_1 [value]                     [ops-lever] [CRM]
        │   ├── GrandChild_1a [value]           [ops-lever] [CRM]
        │   └── GrandChild_1b [value]           [structural] [benchmark]
        └── Child_2 [value]                     [composite] [ERP]
            ...
      IDENTITY RISKS:
        - [risk 1]
        - [risk 2]
```

For the worked example (B2B SaaS with seat-based pricing and a consumption add-on), the assistant typically produces three alternatives for the Revenue line:

- **Alternative A — customer × ARPU.** Revenue = Customers × ARPU. Simple; easy to decompose. Weakness: ARPU is composite and collapses the seat / consumption / discount mix the client actually manages.
- **Alternative B — stream decomposition.** Revenue = Seat_revenue + Consumption_revenue + Services_revenue. Each stream has its own driver subtree. Strength: aligns to the sales organisation's pricing levers. Weakness: over-indexes on product lines and under-indexes on customer segment, so cohort effects are hidden.
- **Alternative C — cohort flow.** Revenue = Opening_ARR + New_business − Churn + Expansion − Contraction (plus services). Strength: makes churn and expansion explicit, which is the right frame for a SaaS investor committee. Weakness: requires cohort data the client may or may not have.

The human picks one as the primary (usually C for SaaS) and lifts the strongest subtree from each alternative into the primary. A single alternative is rarely the right tree; a composite is.

### 2.3 Anchor: the human attaches data, ownership, and move-size

Once the primary tree is selected, every node undergoes three tests. Nodes that pass become the tree. Nodes that fail are marked `[no-data]`, `[no-owner]`, or `[no-move]` and either dropped or remediated.

```
NODE ADJUDICATION RECORD — DT-2026-Q4-001

For each node in the primary tree:

  node_id:            DT-R.1.2.3
  description:        Net-new logos in [segment] closed by direct sales
  identity equation:  parent_node = Σ(this_node, ...)
  current value:      [figure]  source: S-??
  plan-year target:   [figure]  rationale: [one line]
  data anchor:        CRM: /reports/closed-won-by-segment
  owner:              VP Sales, [segment] team
  move-size at horizon: [range]  rationale: [reference to historical
                                              cohort performance or
                                              named analog]
  provenance:         H | A | A→H | R
```

Three features of this record are load-bearing and should not be omitted:

- **Owner is named by role.** Nameless drivers never move; "head of sales" moves drivers. If no owner exists, the node is flagged — often this surfaces a gap in the client's operating model, which is itself a finding.
- **Move-size is bounded by precedent, not by wishful thinking.** A driver the client has never moved by more than 5% does not get a 20% assumption without an articulated reason. This is what makes the sensitivity exhibit (§2.6) defensible.
- **Provenance is a column, not a comment.** The grading rubric requires tracing each node back to its origin. A tree in which every node is `H` is suspicious (the assistant was not used well); a tree in which every node is `A` is also suspicious (the assistant was over-trusted). A healthy mix with explicit `R` rows is the signature of a real adjudication.

### 2.4 Identity arithmetic: enforced at every node

A driver tree whose child nodes do not sum (or multiply, per the parent's identity equation) to the parent is useless as a planning tool and dangerous as a deliverable, because the error compounds through the tree. The identity check happens at every pass.

```
IDENTITY CHECK PROMPT (verbatim, run at every revision)

You are verifying identity closure in a driver tree.

INPUT
  node_id:            [parent node id]
  parent_value:       [parent value]
  identity equation:  [the equation the parent claims]
  children:           [list of (child_id, child_value)]

TASK
  Apply the identity equation to the children's values.
  Return one of:
    IDENTITY-OK          delta ≤ tolerance (default 0.5%)
    IDENTITY-BREAK       delta > tolerance; report the computed
                         value, the stated parent value, and the
                         delta
    IDENTITY-UNDEFINED   the identity equation does not apply to
                         the children listed (e.g., additive equation
                         with a multiplicative mix of children)

PROHIBITED
  - Do not "round away" a delta larger than tolerance.
  - Do not propose a correction value.
```

The output of this pass is a list of `[identity-break]` nodes. Each one is resolved before the tree ships: either the children are wrong, the parent is wrong, or the identity equation is the wrong one (which usually means a child is overlapping another — e.g., an "expansion" node that double-counts a customer in "new business").

The identity check is also run on bridge arithmetic (from base year to plan year). A base-year EBITDA plus the sum of all driver movements must equal the plan-year EBITDA within the same tolerance; otherwise the bridge has a leak.

### 2.5 The driver-tree exhibit

The deliverable page is a single dense exhibit. For the worked example (SaaS Revenue → Contribution margin), a representative skeleton:

```
DT-2026-Q4-001 — DRIVER TREE
Unit: [BU-X], FY2025 actual → FY2027 plan
All values in [currency millions] unless noted.

EBITDA               FY25 A        FY27 P          Δ
                     [E25]         [E27]           [+Δ]
│
├── CONTRIBUTION MARGIN
│   (= Revenue − Variable CoR − Customer-facing opex)
│   [CM25]           [CM27]       [+Δ]
│   │
│   ├── REVENUE   (Alternative C selected)
│   │   = Opening_ARR + New − Churn + Expansion − Contraction + Services
│   │   [R25]         [R27]       [+Δ]
│   │   │
│   │   ├── Opening_ARR       [structural] [billing]   provenance H
│   │   │   [...]
│   │   │
│   │   ├── NEW_BUSINESS      [ops-lever] [CRM]        provenance A
│   │   │   = Logos × ACV
│   │   │   ├── Logos                                  [CRM]
│   │   │   │   = Pipeline × Win-rate
│   │   │   │   owner: VP Sales   move-size: ±[X]%
│   │   │   └── ACV            [ops-lever] [CRM]
│   │   │       = Seats × Price_per_seat_net
│   │   │       │   ├── Seats_per_logo       owner: Prod Mktg
│   │   │       │   └── Price_per_seat_net
│   │   │       │       = List_price × (1 − Discount)
│   │   │       │       ├── List_price        [pricing] (benchmark S-10)
│   │   │       │       └── Discount          owner: Rev Ops
│   │   │
│   │   ├── CHURN             [ops-lever] [billing]    provenance A→H
│   │   │   = Opening_ARR × Gross_churn%
│   │   │   ├── Gross_churn%        owner: CS
│   │   │   │   driver: segment mix × tenure × product
│   │   │   │
│   │   ├── EXPANSION         [ops-lever] [CRM+billing] provenance A
│   │   │   = Base × Net_expansion%
│   │   │
│   │   ├── CONTRACTION       [ops-lever]              provenance H
│   │   │
│   │   └── SERVICES          [structural+lever]       provenance A
│   │       = Projects × Avg_project_margin
│   │
│   ├── VARIABLE CoR
│   │   = Hosting + Payment_processing + Third-party licences
│   │   ├── Hosting_per_consumption_unit  [ops-lever] (unit econ)
│   │   ├── Payment_processing_%          [structural]
│   │   └── 3P_licence_cost_per_seat      [ops-lever] (sourcing)
│   │
│   └── CUSTOMER-FACING OPEX
│       = Sales_cost + Marketing_cost + Services_delivery_cost
│       ├── Sales_cost
│       │   = Reps × Fully-loaded_cost_per_rep
│       │   ├── Reps                 owner: VP Sales   move-size [capped]
│       │   └── Fully-loaded_cost    owner: Finance
│       ├── Marketing_cost           owner: CMO
│       │   programmes × cost_per_programme
│       └── Services_delivery_cost
│
└── FIXED OPEX
    = R&D + G&A + Platform
    ├── R&D_headcount               owner: CTO
    ├── G&A                         [capped against revenue scale]
    └── Platform_cost               (driver: capacity × utilisation)

IDENTITY STATUS
  All parent-child relations pass the §2.4 check at 0.5% tolerance.
  Base-to-plan bridge closes to within 0.3% of plan EBITDA.

PROVENANCE COUNTS
  H:    12 nodes  (human-drafted)
  A:     9 nodes  (AI-proposed, human-accepted)
  A→H:   4 nodes  (AI-proposed, substantially rewritten)
  R:     3 nodes  (AI-proposed, rejected — see adjudication log)

TREE-WIDE FLAGS
  [no-data] nodes:    0 in primary tree (1 remediated from AI
                      proposal, 2 dropped at the adjudication step)
  [no-owner] nodes:   0
  [no-move]  nodes:   0
```

Three things a reviewer should check at a glance on this exhibit:

- **The identity status is a clean pass.** A single `[identity-break]` on the tree invalidates the bridge and the sensitivity exhibit.
- **The provenance counts are present and mixed.** No all-human (AI unused) and no all-AI (AI over-trusted).
- **No tree-wide flags.** `[no-data]`, `[no-owner]`, `[no-move]` are the three failure modes most trees die of, and they are visible in the footer.

### 2.6 Sensitivity from the atomic drivers (preview of exercise-04)

The driver tree makes sensitivity cheap. For each atomic (terminal) driver with an `[ops-lever]` flag, the sensitivity exhibit shows:

- Current value
- Plan-year target
- Historical move-range (what has the client moved this by, year over year)
- Named-analog move-range (what have comparable firms moved this by)
- Modelled EBITDA impact at ±1 unit of movement

The sensitivity exhibit is the subject of exercise-04; the driver tree is the structure it depends on. A reasonable sensitivity exhibit against an unidentity-closed tree is impossible.

### 2.7 Decision rationale

Five design choices deserve defence:

**Why the AI proposes multiple alternatives, not one tree.** Any single decomposition is a frame; it hides what it does not decompose. Proposing three alternatives forces the human to see three frames and compose the best parts of each. "The right tree" is rarely in any one alternative.

**Why identity arithmetic is enforced at every node, not just the top.** Nested arithmetic errors compound. A 3% break at a mid-level node can produce a 20% error at a leaf. The only way to guarantee the tree bridges is to check every parent-child relation. This is also the step where the AI is most useful — identity checking is mechanical and the assistant does it quickly.

**Why owner and move-size are structural fields, not annotations.** A driver tree is a planning tool; planning requires named owners and bounded moves. Fields that are easy to forget are easy to omit; forcing them as columns disciplines the decomposition.

**Why provenance is a column, not a footer note.** Reviewer trust in the tree depends on knowing which nodes were the human's judgement and which were the assistant's. A hidden provenance is a hidden dependency.

**Why `[no-data]` nodes are dropped from the primary tree.** A plan built on unmeasured drivers is a plan that cannot be course-corrected mid-year. Dropping unmeasured drivers is a stronger discipline than carrying them with a disclaimer; the disclaimer gets lost in the retelling, the drop does not.

---

## Implementation

The learner builds an actual tree for a real engagement unit. The artifacts in the deliverable are listed below; a workbook template is sketched.

### File layout

```
engagement-folder/
├── frame.md                § 2.1
├── ai-proposals/
│   ├── revenue-alt-A.md    § 2.2
│   ├── revenue-alt-B.md
│   ├── revenue-alt-C.md
│   ├── cor-alt-A.md
│   ├── opex-alt-A.md
│   └── ...                 (alternatives per P&L line)
├── adjudication-log.md     § 2.3   one row per node
├── sources.csv             source register for anchored values
├── identity-checks.md      § 2.4   every parent-child closure report
├── driver-tree.md          § 2.5   the exhibit
└── workbook.{xlsx|py|sql}          the computational realisation
```

### Minimal `workbook.py` sketch (illustrative; the learner picks tools)

The workbook makes the identity equations executable. A Python sketch:

```python
# driver_tree.py — illustrative skeleton, not a working model
from dataclasses import dataclass, field
from typing import Callable

@dataclass
class Node:
    node_id: str
    description: str
    value_fy25: float
    value_fy27: float | None = None
    identity: Callable | None = None   # takes children, returns parent
    children: list["Node"] = field(default_factory=list)
    owner: str | None = None
    data_anchor: str | None = None
    provenance: str = "H"              # H | A | A->H | R
    move_size: tuple[float, float] | None = None

    def check(self, tolerance: float = 0.005) -> dict:
        if not self.children:
            return {"node": self.node_id, "status": "LEAF"}
        if self.identity is None:
            return {"node": self.node_id, "status": "IDENTITY-UNDEFINED"}
        computed = self.identity([c.value_fy25 for c in self.children])
        delta = abs(computed - self.value_fy25) / max(abs(self.value_fy25), 1e-9)
        status = "IDENTITY-OK" if delta <= tolerance else "IDENTITY-BREAK"
        return {
            "node": self.node_id,
            "status": status,
            "computed": computed,
            "stated": self.value_fy25,
            "delta_pct": delta,
        }

def sum_identity(xs): return sum(xs)
def product_identity(xs):
    out = 1.0
    for x in xs: out *= x
    return out

# Example: Revenue = Opening_ARR + New - Churn + Expansion - Contraction + Services
# modelled as Revenue = sum(components with signed values)
```

The language does not matter. What matters is that `check()` is callable on every node and the result is logged in `identity-checks.md`. A workbook that is a static spreadsheet without a check routine is harder to maintain through revisions.

### Adjudication log row template

```
node_id | description | identity | current | plan | anchor | owner | move_size | provenance | notes
```

Every node has one row. The `notes` column carries the `[no-data]` → remediation path, `R` rejection reasons, and anything surfaced in the identity check.

A submission is ready when: the tree closes identity at every node, the base-to-plan bridge closes to within tolerance, every node has an owner and a data anchor (or is explicitly flagged and dropped), the adjudication log has one row per node, and the provenance counts are non-trivially mixed.

---

## 3. Validation steps

1. **P&L frame is fixed before any decomposition.** Unit of analysis, reporting period, and P&L structure are declared in `frame.md`. A tree whose frame drifted mid-exercise is a fail.
2. **Multiple alternatives were proposed per line.** `ai-proposals/` contains at least two alternatives per revenue and major cost line.
3. **The primary tree is a composite.** No single alternative dominates; the submission records which subtree came from which alternative.
4. **Every node has identity, anchor, owner, and move-size.** Spot-check five randomly selected nodes; each has all four fields populated.
5. **Identity checks pass at every node.** `identity-checks.md` contains a `IDENTITY-OK` for every parent node.
6. **Base-to-plan bridge closes within 0.5% of plan EBITDA.** Larger closures indicate a leak and are investigated before shipping.
7. **No `[no-data]`, `[no-owner]`, or `[no-move]` flags remain on the primary tree.** Flagged nodes are either remediated or dropped.
8. **Provenance is mixed and documented.** All-H trees indicate AI was not used; all-A trees indicate AI was over-trusted. Both fail the review.
9. **Rejected AI proposals are logged with reason.** An adjudication without `R` rows is suspicious.
10. **Workbook is runnable or statically valid.** A reviewer can modify an input and the tree re-closes identity automatically.

---

## 4. Rubric / review checklist

Grade 0 / 1 / 2 per dimension. Pass = 16+/24, no single zero in dimensions 1, 4, 5, or 8.

| # | Dimension | 0 = absent | 1 = present but shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **P&L frame discipline** | Freeform | Unit named, period loose | Unit, period, P&L structure, data availability all fixed |
| 2 | **Multiple AI alternatives** | One alternative | Two per revenue line only | 2–3 alternatives per revenue and major cost line, with named strengths/weaknesses |
| 3 | **Primary tree composition** | Pure A-alternative lifted | Primary = A with light edits | Composite tree drawn from the best subtrees across alternatives |
| 4 | **Identity closure** | Leaks | Top-level closes; mid-level breaks | Every parent-child relation closes within 0.5% |
| 5 | **Base-to-plan bridge** | Does not close | Closes but not documented | Closes within tolerance and the closure is logged |
| 6 | **Data anchor per node** | Many `[no-data]` nodes survive | Some anchors absent | Every node anchored or explicitly flagged and dropped |
| 7 | **Owner per node** | Missing | Role-level only | Named role/team for every actionable node |
| 8 | **Move-size bounds** | Unbounded ±N% guesses | Bounded but not justified | Bounded against historical or named-analog precedent |
| 9 | **Provenance mixedness** | All H or all A | Mixed but undocumented | Columned provenance with explicit `R` rows and rejection reasons |
| 10 | **Workbook executability** | Static document | Formulae but no re-check path | Identity checks are callable; the tree re-closes under perturbation |
| 11 | **Exhibit legibility** | Multi-page, cluttered | One page, dense but noisy | Single-page exhibit with identity status, provenance counts, flags in footer |
| 12 | **Reviewer round-trip** | Cannot trace a node | Trace with effort | Reviewer can trace any node to (source, identity, owner, move-size, provenance) in under two minutes |

Score template:

```
P&L frame discipline            /2
Multiple AI alternatives        /2
Primary tree composition        /2
Identity closure                /2
Base-to-plan bridge             /2
Data anchor per node            /2
Owner per node                  /2
Move-size bounds                /2
Provenance mixedness            /2
Workbook executability          /2
Exhibit legibility              /2
Reviewer round-trip             /2
                               ────
Total                          /24
```

---

## 5. Common mistakes

- **Accepting the first AI decomposition.** The prompt is deliberately multi-alternative. A learner who runs it once and copies the output has not done the exercise.
- **Decomposing until the tree is pretty, not until it is actionable.** A fourth-level driver that nobody owns is noise. Stop at the deepest actionable layer.
- **Letting `[no-data]` nodes survive with a disclaimer.** Unmeasured drivers are not plan-able. Drop them or source them.
- **Skipping owner assignment.** Nameless drivers never move. If the client has no owner for a driver, that is itself a finding.
- **Identity closure "to within 5%."** 0.5% is the default tolerance for a reason: higher tolerances mask arithmetic errors that stack through the tree.
- **Multiplicative identities with additive children (or vice versa).** Mixing `+` and `×` at the same parent without an explicit equation produces `IDENTITY-UNDEFINED`. Choose one.
- **Overlap between "new business" and "expansion."** Classic SaaS leak: a customer who bought product A and later product B is counted in both. Resolve by definition.
- **Unbounded ±20% sensitivity on inputs the client has never moved more than 3%.** Sensitivity exhibits built on fantasy ranges mislead decisions.
- **A tree that is 100% AI-authored.** Over-trust. The exercise is an assist, not a hand-off.
- **A tree that is 100% human-authored.** Under-use. If the assistant proposed nothing, the breadth-first proposal step was skipped.
- **A static workbook with no re-check path.** Revisions always happen; a workbook that cannot re-close identity on perturbation is a dead-end document.
- **Shipping the tree without the provenance counts footer.** Reviewers look at the footer; its absence tells them the discipline was skipped.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0)** — `GOVERN-3.2` on human oversight of AI outputs at decision points; `MEASURE-2.3` on the interpretability of AI-assisted outputs. The provenance log and identity-check steps are the engagement-level instantiation of both. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — `ML09: Output Integrity Attack` names the risk that an AI output contains confident-but-wrong content. The identity-arithmetic enforcement is a specific mitigation against nested arithmetic errors that otherwise compound through a tree. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — `AML.T0051: LLM Prompt Injection` applies when the assistant is fetching benchmark values from the open web. Keeping the assistant on the decomposition and identity-check side of the workflow (not the sourcing side) narrows the injection surface. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference deliberately does not invent):

- The client's audited base-year P&L and the plan-year target.
- The owner role for each actionable node.
- The historical move-range for each driver (the empirical basis for the move-size bound).
- The named-analog comparables used for benchmark moves where client history is thin.
- The data anchor for each node (CRM report ID, ERP query, dashboard URL — specific enough that a reviewer can re-run it).

Driver-tree decomposition is a standard operating-model technique across consulting methodology. This solution does not cite a specific paginated edition of that literature; the learner is expected to cross-reference whatever operational-planning canon their firm uses.
