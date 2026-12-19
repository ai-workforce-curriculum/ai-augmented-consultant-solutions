# Exercise 04 — Independent Practice Rate and Utilisation Model — Solution

> Reference solution for `mod-110-engagement-economics-and-ai-leverage/exercise-04-independent-practice-rate-and-utilisation-model`.
>
> This is a **design exercise with a runnable artifact**. The learner's deliverable is a day-rate (or hourly-rate) and utilisation model for an independent consulting practice of one person, built explicitly on the AI-leverage realities of 2026: what AI copilots compress, what they do not, what tooling and liability costs the independent carries that a firm consultant does not, and how the independent prices against those realities instead of simply halving a prior firm rate. Grade on whether the model's inputs are transparent (every assumption is traceable), whether the output rate is defensible against both a firm's rate card and a freelance-platform rate card, and whether the utilisation model reserves enough non-billable time to actually sustain the practice under AI-leverage conditions.

---

## 1. Solution overview

A rate card for an independent consultant is where engagement economics become personal. The consultant who leaves a firm and prices by halving their old chargeout rate ends up at a day rate that cannot sustain a practice. The consultant who prices by looking at freelance platforms ends up anchored to work that does not resemble their target engagements. The consultant who prices by multiplying a desired take-home by a round number ends up with a rate that is accidentally too low, too high, or detached from the specific economics of AI-assisted solo practice. The AI-leveraged independent practice rate is instead a reckoning from the bottom up: the full set of costs the practice carries (not just subsistence), the realistic billable-day capacity under AI leverage (which is not "I'll bill 220 days a year"), the target-outcome margin the practice earns (not survives on), and the pricing signals from the actual target market segment.

The rate and utilisation model has seven elements that make it well-formed:

1. **A target annual take-home.** The number the consultant wants to earn after tax, retirement contribution, insurance, and all costs — not revenue, not pre-tax income, take-home. Everything else in the model is driven from this.
2. **A full cost stack.** Subsistence (what the consultant pays themselves monthly), employer-side taxes and social insurance, professional-liability insurance (specific to AI-assisted deliverables), tooling (AI copilots at consumer-pro or team tiers), professional membership and continuing education, business development time, administrative overhead, accounting and legal, retirement and pension, and a buffer for non-billable periods and tax-year volatility.
3. **A utilisation model.** Billable days per year, grounded in a working-days baseline of ~220 and adjusted for business development, administrative, continuing education, holiday, sickness, and non-billable practice-management time. AI leverage changes the *content* of billable days but rarely their *count* in a solo practice — a key realism.
4. **A day rate (or hourly rate) derived from the two above.** Target take-home × (1 + cost stack multipliers) ÷ billable days. The number falls out of the inputs, not the other way around.
5. **A rate stack by engagement type.** Not every engagement sells at the same rate: ad-hoc advisory, fixed-fee projects, retainer, workshop facilitation, and expert-witness or specialist panels have different rate levels and different utilisation patterns. The stack makes this visible.
6. **A market calibration.** The rate is cross-checked against the market segment the practice actually targets — ex-firm consultants' independent rates, specialist boutiques' rates, firm equivalent rates adjusted for independent delivery. Not freelance-platform rates (which anchor to a different market) and not pre-AI firm rates (which anchor to a different economics).
7. **A revision discipline.** The rate card is reviewed annually (or at a named cadence), the utilisation model is reviewed quarterly, and the assumption register is kept alongside the rate so the consultant knows *why* a rate is at its current level and under what conditions it should move.

Five AI-specific independent-practice realities the discipline targets:

- **AI leverage compresses engagement delivery, not practice overhead.** An AI copilot shortens a deck production day; it does not shorten the day the consultant spends on business development, administration, continuing education, or practice-management. The realistic utilisation gain from AI is 5-15% more client-facing days per year in a solo practice, not 30-50%.
- **Risk ownership is total.** A firm consultant shares professional-liability risk with the firm's balance sheet; an independent consultant carries the full risk. AI-assisted deliverables (fabricated figures, misattributed quotes) create new tail-risk exposure that AI-specific professional-liability coverage is still evolving to price. The independent's rate must absorb this.
- **Tooling cost is the consultant's own, not an overhead line.** An independent at 2026 enterprise-tier AI copilot pricing pays EUR 1,500 - 4,000 per year for the AI tooling a firm consultant uses as part of a tenanted subscription. This is a visible cost, not a subsidised one.
- **Utilisation ceiling is lower than at a firm.** A firm consultant's 75-85% utilisation is possible because the firm sells engagements, carries bench overhead, and provides administrative scaffolding. An independent's realistic ceiling is 55-65% of working days on billable work; the rest is practice overhead. Models that assume firm-equivalent utilisation collapse by month four.
- **Rate-card segmentation matters more than at a firm.** The firm consultant sells at one blended rate. The independent sells five or six products — advisory, projects, retainer, workshop, expert work — at five or six rates, and the practice's economics depend on managing that mix over the year.

This solution produces a worked rate and utilisation model for an independent consultant leaving a European strategy firm (same market as the Meridian engagement from Exercises 01-03) with 8-10 years of experience, specialising in financial-services strategy and AI-adoption governance, operating as a sole-trader or single-person company in Ireland. The numbers are illustrative and traceable to the assumption table; a learner from a different geography, specialism, or seniority runs the same model structure against their own inputs.

The discipline connects to **NIST AI RMF** `GOVERN-2.1` (roles and responsibilities for AI risk management are documented — including the independent's accountability for AI-assisted outputs), `GOVERN-5.1` (organizational — in this case, individual-practice — processes manage AI risks and benefits), and `MANAGE-1.3` (responses to AI system risks are prioritized based on impact — the professional-liability line in the cost stack). It also implements, at the individual-practice level, the engagement-workflow compensating control against **OWASP ML Top 10** `ML09` (Output Integrity Attack): the independent's rate explicitly absorbs the risk that fabricated copilot output reaches a client.

---

## 2. Worked answer

### 2.1 Target take-home

```
TARGET TAKE-HOME — FY2026 INDEPENDENT PRACTICE PLAN

Target annual take-home after all costs and taxes:    EUR 120,000

Rationale (not for client-facing; practice internal):
  Target is the net income the consultant transfers to their
  personal account after all practice costs, employer and employee
  taxes, retirement contributions, and insurance. Not revenue;
  not profit-before-tax; not pre-dividend. Take-home.

  Comparable: this target is in the range of a senior-manager /
  principal at a European strategy firm after bonus and tax
  (approximately — exact firm-level equivalents vary by tier and
  jurisdiction).

  Target is realistic for a fourth-year independent practice in
  this segment; not realistic in year one, where ramp-up and
  utilisation gaps compress take-home.
```

### 2.2 Full cost stack

```
COST STACK — INDEPENDENT PRACTICE, IRELAND, FY2026 (all EUR)

(A) PERSONAL / HOUSEHOLD                                        Annual
  Subsistence transfer (12 × EUR 10,000)                      120,000
  Retirement contribution (occupational pension or PRSA)       14,400
  Life/income-protection insurance (practice-dependent)          3,600
  Private health insurance                                       2,400
    Sub-total                                                 140,400

(B) EMPLOYER-SIDE TAXES AND SOCIAL INSURANCE (ILLUSTRATIVE)
  Income tax, USC, PRSI, and corporate tax on the practice
  entity (depending on vehicle — sole-trader vs. limited
  company). For a limited-company director drawing a salary
  plus dividends, the effective combined tax drag on the
  practice entity's revenue to deliver EUR 140,400 of
  (A) is typically 35-45% depending on reliefs and vehicle
  choice.
  Worked at 40% effective drag on (A):                         93,600
    Sub-total (A + B illustrative)                            234,000

  NOTE: this is a planning estimate. The learner's
  jurisdiction-specific tax computation belongs to their
  accountant and is not performed in this model. The 40%
  figure is representative for a Dublin-domiciled limited
  company with standard reliefs; it is not a quoted rate.

(C) PRACTICE OPERATING COSTS
  Professional-liability insurance (incl. AI-specific
    rider or endorsement at 2026 availability)                  4,200
  AI tooling (enterprise LLM at team/pro tier +
    code assistant + metered API buffer)                        2,400
  Productivity tooling (office suite, project tooling,
    file storage with legal-hold capacity)                        600
  Professional membership and continuing education              1,800
  Accounting and bookkeeping                                     3,600
  Legal (contract templates, periodic review, entity
    maintenance)                                                1,200
  Website, business cards, portfolio assets                       900
  Marketing-content production (periodic)                        600
  Business travel and client-entertainment                      2,400
  Mobile phone, business broadband, VPN                           900
  Office space (co-working or home-office allowance)           3,600
  Equipment amortisation (laptop, screen, headset
    on a 3-year cycle)                                           800
    Sub-total                                                  23,000

(D) BUFFER AND CONTINGENCY
  Non-billable periods buffer (3 months' subsistence
    transfer floor):                                           30,000
  Tax-year volatility reserve (10% of A+B+C above):            25,700
  Rate-card revision reserve:                                   5,000
    Sub-total                                                  60,700

TOTAL PRACTICE REVENUE REQUIRED (A + B + C + D):              317,700
```

Notes on the cost stack:

- **Take-home target drives the stack.** The consultant does not compute the rate first; they compute the revenue required to deliver the take-home, then back out the rate from that revenue and from realistic utilisation.
- **Tax drag is an estimate, not a calculation.** The 40% effective drag is a reasonable planning placeholder for an Irish limited-company practice; the real number belongs to the consultant's accountant. The model is honest that this number is illustrative.
- **AI-tooling cost is a visible line.** EUR 2,400 per year. At enterprise/team tier this is small, but hiding it in "productivity tooling" obscures the specific AI-leverage economics.
- **Professional-liability includes an AI-specific rider line.** As of 2026, professional-liability insurance for consulting services increasingly carries explicit AI-assisted-deliverable exclusions or endorsements; the independent prices for a policy that covers AI-assisted work, which costs more than a non-AI equivalent. <!-- research-pending: specific 2026 AI-endorsement pricing ranges from major UK/IE PI insurers — not verified against published rate cards -->
- **Buffer is three months, not six.** A six-month buffer is prudent in year one; by year four, three months is the working floor. A model with no buffer is the model that collapses on the first delayed invoice.

### 2.3 Utilisation model

```
UTILISATION MODEL — INDEPENDENT PRACTICE, FY2026

Working days baseline
  Calendar days                                          365
  Weekends                                              -104
  Public holidays (Ireland 2026)                         -10
  Personal leave (plan 20 days)                          -20
  Sick days (plan 5 days, average)                        -5
                                                       -----
  Gross working days                                    226

Non-billable allocations (on gross working days)
  Business development (BD): 1 day/wk average
    across 45 working weeks                              -45
  Practice administration, invoicing, chasing,
    proposal writing: 0.5 day/wk                         -22
  Professional-liability, insurance,
    contract and legal admin: 0.2 day/wk                  -9
  Continuing education and reading                       -12
  Firm-approved-copilot tooling maintenance,
    prompt library versioning, token-spend
    reconciliation (practice-specific AI overhead)        -5
  Marketing content and visibility                        -8
                                                       -----
  Total non-billable days                               101
                                                       -----

NET BILLABLE DAYS AVAILABLE                            125

AI-leverage uplift (modest; see notes)
  Modest uplift from AI leverage in BD content
  (faster proposal drafting, faster research
  for pitches, faster one-pagers):                      +6
                                                       -----

NET BILLABLE DAYS TARGET                               131

Utilisation on working days                            131 / 226 = 58%
```

Notes on the utilisation model:

- **58% utilisation on working days.** This is realistic for a solo independent practice in year four. Models that assume >70% usually have under-counted business development, continuing education, or practice overhead.
- **AI uplift of +6 days is small.** AI compresses the content of a BD day; it does not compress the client's decision timeline for a sales cycle. AI uplift at solo-practice scope is in the 5-15% range of billable days, not 30-50%.
- **BD is one day a week, not one day a month.** The consultant who plans one BD day a month plans a practice that stops selling in month two. One day a week average across the year is a sustaining investment.
- **Continuing education is budgeted as days.** Not "I'll read on weekends"; weekends are where the practice recovers. If continuing education is not budgeted as working-days, it will not happen.

### 2.4 Day rate

```
DAY RATE — INDEPENDENT PRACTICE, FY2026

Revenue required (from §2.2)                        EUR 317,700
Net billable days target (from §2.3)                        131

Baseline day rate                                   EUR   2,425

Rate-card segmentation (below) rebalances the rate
against engagement mix; the EUR 2,425 is the
blended internal benchmark, not the published
rate.
```

### 2.5 Rate-card segmentation

```
RATE CARD — INDEPENDENT PRACTICE, FY2026

Product                       Pub. day rate   Discount   Target days
                                                             per year
----------------------------- -------------- ----------- -----------
Ad-hoc advisory (hourly)      EUR 350/hr                    20 days
  (billed in half-days min)

Fixed-fee projects (2-6 wks)  EUR 2,500/day   10-20%        65 days
  (published rate; deal-
  specific discount allowed
  within range)

Retainer (3-6 month minimum)  EUR 2,200/day                 30 days
  (lower effective rate,
  guaranteed utilisation,
  priority access)

Workshop facilitation         EUR 3,200/day                 10 days
  (1-3 day workshops;
  includes 0.5-1 day prep
  per workshop day)

Expert / panel work           EUR 400/hr                     6 days
  (speaking, expert witness,
  content partnership)

Total planned billable days                                 131 days
```

Revenue projection (planned):

```
Advisory       20 × EUR 350/hr × 8 hrs                     EUR 56,000
Projects       65 × EUR 2,500 × 0.85 average discount    EUR 138,125
Retainer       30 × EUR 2,200                              EUR 66,000
Workshops      10 × EUR 3,200                              EUR 32,000
Expert         6 × EUR 400/hr × 8 hrs                      EUR 19,200
                                                       ────────────
Planned billable revenue                                   EUR 311,325

Gap to revenue required (EUR 317,700)                       EUR  6,375
(≈ 2% shortfall; absorbed by (D) buffer or by
 lifting advisory or expert day count by 2-3 days)
```

Notes on the rate card:

- **Advisory is hourly, projects are daily.** Not because the economics are different — because clients buy advisory in half-day bites and projects in full-engagement commitments. Advisory billed as a day is often under-billed; projects billed hourly invite scope-shaving.
- **Retainer rate is lower.** The retainer client buys guaranteed utilisation; the practice buys predictable revenue. The ~12% discount against the project rate is the market price of the certainty.
- **Workshop rate is higher.** Workshop days include 0.5-1 day of unpaid preparation each; the headline day rate absorbs the prep.
- **Expert work is specialist-scope only.** Expert-witness and content-partnership work is a small share of days but a high effective rate. The practice does not compete here on volume; it reserves it for high-leverage engagements.
- **No AI-productivity rebate line on the rate card.** The practice has priced AI leverage into its utilisation model (modest), its tooling cost (visible), and its cost stack (AI-specific PI line). It does not offer a separate rebate for AI productivity; the pricing defence here mirrors Exercise 03 at individual scale.

### 2.6 Market calibration

```
MARKET CALIBRATION — EUROPEAN STRATEGY INDEPENDENT, 2026

Comparable segment: ex-firm strategy independents in Ireland,
UK, and Benelux, 8-10 years' experience, financial-services
and AI-adoption specialism.

Day-rate range for the segment:
  Senior independent at project scope          EUR 2,000-3,000
  (published list rate; actual billings vary)

  Retainer effective rate                      EUR 1,800-2,400

  Workshop and expert-specialist day           EUR 2,800-4,000

Firm equivalents for context:
  European strategy firm principal day rate
  (list, per firm rate cards)                  EUR 3,500-5,500

  → Independent rate at ~55-70% of firm
     equivalent is the standard pattern for
     clients who are buying from the same
     consultant outside the firm's overhead
     and bench.

Below-market anchors (do not price against):
  Freelance platform rates                     EUR 500-1,500/day
  (different market segment; these clients
   are not the independent's target).

  Sub-market "I'll take anything" ex-firm
  rates in year one                            EUR 1,200-1,800/day
  (survival pricing; defensible as a ramp
   tactic but not as a steady-state rate).

Our published project rate (EUR 2,500/day) is:
  → mid-range of the target segment
  → ~55% of a European strategy firm principal's list rate
  → ~2-3x freelance-platform anchor (correct — different market)

Rate is defensible against firm rate cards (it is lower,
reflecting that the client is not buying firm overhead) and
against the independent segment (it is mid-range, with
workshop and expert rates at the upper end where the practice
differentiates).
```

### 2.7 Revision and governance discipline

```
REVISION DISCIPLINE

Annual (end-Q4 each year):
  • Review cost stack against actuals; update tax drag with
    accountant's reconciliation.
  • Review rate card against market data; adjust list rates
    if segment has moved >10%.
  • Review utilisation model against prior year's actuals;
    re-baseline BD and admin days if actuals diverged.
  • Confirm AI-specific professional-liability coverage
    renewal; price any endorsement changes.

Quarterly:
  • Reconcile billable days booked vs plan.
  • Reconcile revenue by product vs plan.
  • Flag if utilisation drops below 45% for two consecutive
    quarters (practice-viability signal; triggers an active
    BD response).
  • Flag if any single client exceeds 40% of trailing-
    12-month revenue (concentration risk).

Per engagement:
  • Scope and fee negotiated against this rate card, not
    against ad-hoc client offers.
  • Discounts above 20% off list require a written reason
    in the engagement log (e.g. strategic account, pro-bono,
    learning engagement).
  • Reviewer-of-record discipline (mod-109/04) applies to
    every AI-assisted client deliverable the independent
    ships; without a firm behind them, the independent's
    own signature carries the full professional posture.

AI-specific:
  • Token spend reconciled monthly; if monthly spend trends
    above EUR 300 for two months, review prompt library and
    usage patterns.
  • Copilot outputs on client-visible artifacts undergo
    the same per-category verification policy as a firm
    engagement (mod-109/01); no shortcuts because the
    practice is solo.
```

### 2.8 One-page practice summary

```
INDEPENDENT PRACTICE — RATE & UTILISATION MODEL — FY2026 ONE-PAGER

TARGETS
  Take-home                EUR 120,000 / year
  Revenue required         EUR 317,700
  Billable days target     131 days
  Utilisation (working)    58%

RATE CARD (published)
  Advisory (hourly)        EUR 350/hr, half-day minimum
  Projects                 EUR 2,500/day
  Retainer                 EUR 2,200/day
  Workshop                 EUR 3,200/day (prep included)
  Expert                   EUR 400/hr

COST STACK
  Personal + tax drag      EUR 234,000 (74%)
  Practice operating       EUR  23,000 ( 7%)
  Buffer + contingency     EUR  60,700 (19%)

AI POSTURE
  Tooling cost visible     EUR 2,400 / year
  PI with AI endorsement   EUR 4,200 / year
  Utilisation uplift       +6 days / year (modest)
  Reviewer-of-record       Consultant signs every artifact;
                           per-category verification applies

GOVERNANCE
  Rate review              Annual (Q4)
  Utilisation reconcile    Quarterly
  Client concentration     Flag at >40% of trailing 12m
  Discount discipline      >20% off list requires written reason
```

---

## Implementation

The learner implements the rate card and utilisation model for their own independent practice (or a specific planned practice). Concretely:

1. **Fix the target annual take-home (§2.1).** A specific number after tax, retirement contribution, insurance, and all costs — not revenue, not pre-tax income. Every downstream calculation is driven from this single number.
2. **Build the full cost stack (§2.2).** Four sub-sections — personal/household, employer-side taxes and social insurance, practice operating costs, and buffer/contingency — each totaled separately, with a grand-total revenue-required figure. AI tooling appears as a visible line; professional-liability insurance explicitly addresses AI-assisted-deliverable coverage.
3. **Build the utilisation model (§2.3).** Start from the working-days baseline (~226 after weekends, public holidays, personal leave, and sickness). Enumerate each non-billable allocation (BD, admin, insurance/legal, continuing education, AI-tooling maintenance, marketing). Add a modest AI-leverage uplift of 5-15% to billable days — not 30-50%. Compute utilisation as billable days / working days.
4. **Derive the day rate (§2.4).** Revenue required ÷ net billable days = baseline day rate. Rate is an output of the model, not an input that was chosen first and justified backward.
5. **Build the segmented rate card (§2.5).** Four or more products — ad-hoc advisory (hourly), fixed-fee projects (daily), retainer (daily, discounted), workshop facilitation (higher day rate absorbing prep), and expert or panel work (hourly, specialist-scope). Target days per product. The revenue projection must reconcile to the revenue-required figure within 5%.
6. **Calibrate to the market (§2.6).** Three anchors: the independent segment range for the practice's specialism and geography (mid-range target), the firm equivalent at ~55-70% (context), and the below-market anchors explicitly ruled out (freelance platforms, year-one survival pricing). Position the practice's published project rate against each.
7. **Write the revision discipline (§2.7).** Three cadences: annual rate-card review, quarterly utilisation reconciliation, and per-engagement rate-card discipline (discount limits, reviewer-of-record, verification policy). AI-specific controls on token spend and copilot outputs are named.
8. **Produce the one-page practice summary (§2.8).** Targets, rate card, cost stack headline, AI posture, governance. Standalone-readable; the consultant refers to this page before every scoping or pricing conversation.

A learner implementation is ready to adopt when the target take-home is a specific after-tax number, the cost stack has four sub-sections with totals and names tax drag as a planning estimate, AI tooling is a visible line, PI explicitly addresses AI-assisted coverage, the utilisation model starts from the working-days baseline and enumerates each non-billable item, the AI-leverage uplift is 5-15%, the day rate is derived from revenue required ÷ billable days, the rate card has 4+ products with target days, the revenue projection reconciles within 5%, the market calibration references three anchors, the revision discipline covers annual, quarterly, and per-engagement cadences, and the one-page summary fits on one page.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **Target take-home is a number, not a range.** The model is driven from a specific target; a range makes every downstream calculation ambiguous.
2. **Target take-home is after tax, not before.** A model driven from pre-tax revenue will produce a rate that ends up under-delivering take-home.
3. **Cost stack has personal, tax-drag, operating, and buffer sections, each totaled separately.** Four sub-totals plus the grand total.
4. **Tax drag is named as a planning estimate, not as a calculated rate.** The learner acknowledges that the precise tax number belongs to their accountant.
5. **AI tooling is a visible line.** Not inside "productivity tooling" or "overhead".
6. **Professional-liability insurance has an AI-specific line or note.** The learner addresses whether their PI policy covers AI-assisted deliverables and prices accordingly; at minimum the solution contains a marker that this coverage must be confirmed.
7. **Utilisation model shows working-days baseline before non-billable allocations.** The 226-day start is explicit; the non-billable items are each enumerated.
8. **Business development is at least 15-20% of working days.** A BD allocation of <10% is a practice that stops selling.
9. **AI-leverage uplift is modest.** 5-15% of billable days is defensible. >25% signals the learner has conflated engagement-level compression with solo-practice utilisation.
10. **Day rate derives from revenue required ÷ billable days.** Rate is an output, not an input.
11. **Rate card has 4+ products.** Not every engagement sells at the same rate.
12. **Revenue projection reconciles to revenue required within 5%.** If the projection has a >5% gap, the rate card is mis-calibrated.
13. **Market calibration references three anchors.** Independent segment (mid-range), firm equivalent (at ~55-70%), and below-market anchors explicitly ruled out.
14. **Revision discipline has annual, quarterly, and per-engagement cadences.**
15. **One-page practice summary is standalone-readable.**
16. **No unresolved `<!-- research-pending: ... -->` markers remain in the submission** *except* for the two markers the reference solution itself leaves (AI-specific PI pricing, and jurisdictional tax drag). Learners submitting from a firm engagement context may replace these with researched numbers; learners submitting as an educational exercise may leave the markers with a stated reason.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension. A pass is 22+/32 with no zero in dimensions 1, 3, 7, 10, 11, or 13.

| # | Dimension | 0 = absent | 1 = shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Target take-home is after-tax number** | Pre-tax or missing | After-tax but range | After-tax single number |
| 2 | **Comparable to a segment** | Missing | Qualitative | Specific firm-level equivalent |
| 3 | **Cost stack with 4 sub-sections** | Missing or single line | Partial | All four with totals |
| 4 | **Tax drag honestly labelled as estimate** | Missing | Mentioned | Explicit note on accountant-owned calculation |
| 5 | **AI tooling as visible line** | Hidden | Present | Visible with vendor class and cost |
| 6 | **PI AI-specific posture** | Absent | Mentioned | Priced or market-noted |
| 7 | **Utilisation from working-days baseline** | Missing | Partial | 226-day baseline with each non-billable item enumerated |
| 8 | **BD allocation 15-20%+** | <10% | 10-15% | 15-20%+ |
| 9 | **AI-leverage uplift modest** | 0 or >30% | 20-30% | 5-15% |
| 10 | **Day rate derived from inputs** | Rate first | Partial derivation | Revenue ÷ billable days |
| 11 | **Rate card with 4+ products** | 1-2 | 3 | 4+ with target days |
| 12 | **Revenue reconciles within 5%** | >10% gap | 5-10% gap | <5% gap |
| 13 | **Market calibration with 3 anchors** | None | 1-2 anchors | Independent segment + firm equivalent + ruled-out below-market |
| 14 | **Revision discipline** | Missing | Annual only | Annual + quarterly + per-engagement |
| 15 | **One-page summary standalone-readable** | Missing | Over one page | One page carrying targets, rates, costs, AI posture, governance |
| 16 | **No unresolved markers (beyond allowed)** | Multiple | Several | Zero or allowed-only |

Score template:

```
Target take-home after-tax            /2
Comparable to segment                 /2
Cost stack 4 sub-sections             /2
Tax drag honestly estimated           /2
AI tooling visible line               /2
PI AI-specific posture                /2
Utilisation working-days baseline     /2
BD allocation 15-20%+                 /2
AI-leverage uplift modest             /2
Day rate derived from inputs          /2
Rate card 4+ products                 /2
Revenue reconciles within 5%          /2
Market calibration 3 anchors          /2
Revision discipline all three cadences /2
One-page standalone summary           /2
No unresolved markers (beyond allowed) /2
                                     ────
Total                                /32
```

---

## 5. Common mistakes

- **Halving the prior firm chargeout rate.** The firm chargeout rate includes bench overhead, administrative scaffolding, business-development subsidy, and firm-profit margin at a ~50% target. The independent's rate is not half of that number; it is derived from the independent's own cost stack and utilisation, and happens to land at 55-70% of the firm rate because those are the independent's actual economics.
- **Using freelance-platform rates as the anchor.** Freelance-platform rates (EUR 500-1,500/day) are for a different market: time-and-materials project work under client supervision, with the client absorbing much of the risk. The independent at Group-strategy scope is selling into a different market where the rate is 2-3x higher. Anchoring to the wrong market compresses the rate below viability.
- **Target take-home is pre-tax.** A model driven from a EUR 120,000 pre-tax target produces a take-home of roughly EUR 70-80,000 after tax, which is not what the consultant actually wants. The model has to start from the take-home number, not from a tidy pre-tax round number.
- **Ignoring the tax drag.** Independent consultants without an accountant-reconciled tax plan routinely under-price by 20-40%. The model's 40% effective drag is not a quoted rate; it is a planning placeholder that forces the consultant to confirm with their accountant before locking the rate.
- **Hiding tooling cost in overhead.** The EUR 2,400 AI tooling line is small but visible; hiding it conceals the specific AI-leverage economics of the practice. In a pricing conversation with a client who asks "how much does your AI cost you?", the consultant has a visible answer.
- **Treating AI-leverage as a 30-50% utilisation uplift.** AI compresses the *content* of a billable day; it does not compress the *count*. A solo practice's utilisation ceiling is set by business development and administration, not by delivery speed. 5-15% of billable days is a defensible uplift; above that, the model has conflated engagement-level compression with practice-level capacity.
- **Business development as "I'll sell when I'm not billing".** BD is a budgeted allocation of working days, not a residual. A practice that treats BD as residual stops selling as soon as it gets busy and then has a lean period starting three months later when the pipeline dries.
- **No buffer.** A rate model with no buffer collapses at the first late invoice. Three months' subsistence transfer, at minimum, in reserve; year-one practices should plan six.
- **Flat rate card.** Selling advisory, projects, retainers, workshops, and expert work all at the same rate under-prices the differentiated products (workshop, expert) and over-prices the volume products (advisory, retainer). The segmented rate card is the revenue-mix tool the practice runs on.
- **No concentration monitoring.** An independent practice with 60% of revenue from a single client is a practice that collapses when that client's procurement cycle shifts. The 40%-of-trailing-12-month flag is a conservative threshold; a practice without any concentration monitoring is flying blind.
- **Forgetting that the independent signs every artifact.** Without a firm behind them, the independent's own signature is the reviewer-of-record line. AI-assisted deliverables go through the same per-category verification policy, the same reviewer-of-record discipline, and the same provenance ledger as a firm engagement. The rate absorbs that discipline; the consultant does not shortcut it because the engagement is small.
- **Rate review once, then never again.** Market conditions move; AI tooling costs move; tax reliefs move; the consultant's segment moves. A rate reviewed annually with the quarterly reconciliation discipline is a rate that stays defensible; a rate set once and never revisited is a rate that drifts into either over-pricing (losing deals) or under-pricing (losing margin).

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0).** The independent-practice discipline instantiates `GOVERN-2.1` (roles and responsibilities for AI risk management are documented — the independent is the named responsible party for AI-assisted outputs), `GOVERN-5.1` (organizational/individual-practice processes manage AI risks and benefits), and `MANAGE-1.3` (responses to AI system risks are prioritized based on impact — the professional-liability line and the reviewer-of-record discipline in the cost stack). <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** The reviewer-of-record discipline and the professional-liability posture in the independent's cost stack are the practice-level compensating controls for `ML09` (Output Integrity Attack). The independent's rate absorbs the cost of catching fabricated copilot output before it reaches a client. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** ATLAS catalogues LLM failure modes that affect practice-level risk ownership; the AI-specific PI line in the cost stack and the per-category verification discipline in the governance section are the practice-level mitigations against those failure modes. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- The learner's actual jurisdiction-specific tax computation (the 40% effective drag is a planning placeholder; the real number belongs to an accountant).
- The learner's actual professional-liability insurance quote for AI-assisted consulting (the EUR 4,200 figure is illustrative; 2026 AI-specific endorsement pricing varies by insurer and is not quoted from a public rate card — flagged `<!-- research-pending -->` in §2.2).
- The learner's actual target take-home (the EUR 120,000 figure is illustrative for a senior-manager-equivalent in European strategy work in Ireland).
- The learner's actual market segment comparables (the EUR 2,000-3,000 independent segment range and the EUR 3,500-5,500 firm equivalent range are illustrative and plausible for the European strategy segment in 2026, but should be verified against the learner's own market intelligence; the solution deliberately does not cite a public rate card because public-rate-card data at this level is not reliably published).
- The learner's own copilot tooling tier and token-spend experience (the EUR 2,400 figure is representative for a solo consultant at team-tier enterprise LLM access + a code assistant + a modest metered buffer).

Chapter cross-references (from the learning repo):

- `mod-110/04` — the independent-practice rate and utilisation concept this exercise instantiates.
- `mod-110/01` — the AI-adjusted pyramid (Exercise 01), which provides the role-level economics that the independent's rate is calibrated against at ~55-70% of firm-principal equivalent.
- `mod-110/02` — the WBS and burn plan (Exercise 02), which gives the independent the engagement-level planning discipline for their project-rate work.
- `mod-110/03` — the pricing-defence brief (Exercise 03), which gives the independent the pricing-defence arguments at individual scale.
- `mod-108` — client-side AI policy and vendor-selection; the independent chooses tooling against the same approved-copilot discipline a firm consultant would.
- `mod-109/01` — the per-category verification policy; the independent applies it to their own AI-assisted client deliverables.
- `mod-109/04` — the sign-off chain and provenance ledger; the independent carries the reviewer-of-record line themselves.
- `mod-106/05` — the reviewer-of-record discipline that the independent's practice embeds at the sign-off boundary.
- `mod-112` — career ladder and next-step positioning; the independent-practice model in this exercise is one of the outcomes that mod-112 plans toward.
