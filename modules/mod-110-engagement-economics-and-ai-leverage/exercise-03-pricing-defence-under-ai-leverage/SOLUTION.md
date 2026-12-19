# Exercise 03 — Pricing Defence Under AI Leverage — Solution

> Reference solution for `mod-110-engagement-economics-and-ai-leverage/exercise-03-pricing-defence-under-ai-leverage`.
>
> This is a **design exercise with a runnable artifact**. The learner's deliverable is a written pricing-defence brief for one engagement that the Partner can read into the chair of a renegotiation conversation when the procurement counterparty says "if AI is doing the work, why hasn't the price come down?" The brief states the firm's pricing position, names the three or four questions the client will actually ask, and gives the written, pre-rehearsed answers — anchored in the WBS, the AI-adjusted pyramid, the risk-ownership position, and the outcome commitments the fee rests on. Grade on whether the Partner could walk into the conversation with this brief and hold the price; whether the arguments are honest about where AI did and did not reduce cost; and whether the written concession ladder is sequenced from least to most costly.

---

## 1. Solution overview

The pricing conversation after AI leverage is predictable and difficult. The client — correctly — knows AI copilots are compressing some of the hours in the engagement. The firm — also correctly — knows the hours are not compressing uniformly, that risk ownership has not shifted, and that the fee has to cover the engagement-management overhead, verification burden, and professional-liability exposure that the client's procurement model does not see. The failure mode is to walk into the renegotiation with a defensive posture ("we deserve the margin") or an abstract one ("AI doesn't change the value of our judgment") and lose the price not because the argument is wrong but because the argument is unrehearsed.

The pricing-defence brief has six elements that make it well-formed:

1. **A written pricing position in two sentences.** The firm's fee at list, the firm's floor, the walk-away. No modifiers. The Partner reads these two sentences before anything else.
2. **A disclosure-grade margin statement.** What the firm earns at the fixed fee given the AI-adjusted staffing pyramid (Exercise 01), what the firm earns at the baseline (pre-AI) staffing pyramid, and the tooling cost on the surface. The margin statement is not showed to the client; it is the number the Partner argues *from*, and it must be honest.
3. **A value-based pricing frame.** The engagement is priced against the value of the outcome, not the cost of the inputs. The brief states what the engagement delivers — a Group ExCo recommendation with a specific decision and investment implication — and what that outcome is worth to the client in euro. Fees priced against value-at-decision are defensible against hour-shaving; fees priced against hours are not.
4. **An answer book for the four questions the client will ask.** Not every possible objection; the four that procurement procurement counterparties actually use. Each answer is in writing, rehearsed, and traceable back to the WBS and the pyramid. Length per answer: 3-5 sentences spoken aloud.
5. **A concession ladder.** Three or four sequenced concessions, from least to most costly to the firm, that the Partner releases only if the client holds on price. Concessions are deliberately *not* price-cuts; they are scope, timing, or risk-transfer moves that defend the price while giving the client a win.
6. **A walk-away calculus.** The specific engagement economics at which the firm walks. Not "we won't take unprofitable work"; the actual EUR floor and the written criteria under which the engagement is better declined than taken at a lower fee.

Five AI-specific pricing realities the discipline targets:

- **Hour compression is not margin compression at parity.** The client sees analyst hours that used to be in the proposal and are no longer visible. The client does not see the Principal review hours that went up, the verification burden that was added, the tooling cost that landed on the P&L, or the AI-copilot operator role that did not exist. A pricing defence that does not name these additions to the firm argues from the client's model, not the firm's.
- **Risk ownership did not transfer.** If a fabricated figure reaches the client's Board and causes an incident, the professional liability sits with the firm, not the copilot vendor. The firm is still signing the deliverable with its reviewer-of-record's initials. The fee carries that risk premium; AI does not reduce it.
- **Value is at decision, not at pages shipped.** A Group ExCo recommendation that redirects EUR 60M of operating-model investment is priced against the EUR 60M, not against the page count of the deck. Pricing against value survives hour-shaving; pricing against hours does not.
- **Market pricing has not fully re-anchored.** Clients will often push on price by claiming "the market has moved"; the firm's defence against that is a written reference set of recent comparable engagements at comparable prices from peer firms. If the firm has no reference set, the client sets the anchor; if it has one, the firm sets it.
- **Concessions are a lever, not a loss.** Concessions sequenced from least to most costly are a controlled release. Concessions given up front, uninvited, or in random order signal that the fee was negotiable and that worse concessions are available.

This solution continues the **Meridian Mutual Holdings** engagement from Exercises 01 and 02 (`MERIDIAN-GT-2026-01`): the same 10-week Group Transformation strategy engagement, fixed fee EUR 980,000, three workstreams, AI-adjusted pyramid at ~29% hour compression, projected engagement margin ~35% at list. The pricing-defence brief is the written artifact the Partner reads into the week-2 procurement renegotiation conversation that Meridian's procurement office has signalled.

The discipline connects to **NIST AI RMF** `GOVERN-1.2` (the characteristics of trustworthy AI are integrated into organizational policies and procedures — the firm's pricing policy embeds the risk-ownership position) and `GOVERN-5.1` (organizational practices are in place to address AI risks and benefits — the pricing defence is one such practice). It also implements an engagement-level control around **OWASP ML Top 10** `ML09` (Output Integrity Attack) by making risk-ownership visible in the fee: the firm's fee covers the human hours and professional liability that keep fabricated output off the client's artifacts, and the brief names that trade in the pricing conversation.

---

## 2. Worked answer

### 2.1 The two-sentence pricing position

```
PRICING POSITION — MERIDIAN-GT-2026-01

List fee:      EUR 980,000 fixed, inclusive of travel and tooling.
Defensible floor:   EUR 880,000 fixed, inclusive of travel and tooling.
Walk-away:      EUR 820,000 (engagement declined below this).
Scope at all three price points is identical; concessions below release
scope or timing, not price, in a defined ladder (§2.5).

Partner-level approval for floor: already given (2026-01-02, EP sign-off
on renegotiation posture).
```

This fits on the top of the brief and is the Partner's anchor. Every other sentence in the brief defends these three numbers.

### 2.2 Disclosure-grade margin statement (internal)

```
INTERNAL MARGIN STATEMENT — not for client sharing

At list fee EUR 980,000:
  AI-adjusted labour cost          EUR 588,200
  Tooling cost                     EUR   8,400
  Travel, logistics, printing      EUR  42,000
  Direct engagement cost           EUR 638,600
  Direct engagement margin         EUR 341,400     (34.8%)

At floor fee EUR 880,000:
  Direct engagement margin         EUR 241,400     (27.4%)

At walk-away fee EUR 820,000:
  Direct engagement margin         EUR 181,400     (22.1%)

Firm-level engagement margin floor (policy): 20% direct.
  → Walk-away at EUR 820,000 corresponds to 22.1% direct margin,
    above firm floor by 2.1 points. Any lower fee drops below floor
    and is not Partner-approvable under firm policy.

Baseline (pre-AI equivalent staffing) at list fee:
  Labour cost at 3,740 hrs         EUR 729,300
  Direct engagement margin         EUR 207,200     (21.1%)

Economic interpretation:
  - At list fee, AI leverage adds ~14 points of direct margin.
  - At floor fee, AI leverage effectively subsidises the client's
    procurement counterparty. Direct margin at floor (27.4%) is
    still ~6 points above the baseline margin at list (21.1%).
  - The engagement is viable at floor. Below walk-away, it is not.
  - Every price cut of EUR 60,000 removes one FTE-month of firm
    margin. That matters more than the discount looks on paper.

Reversion risk layer (from Exercise 02):
  R-COMPOUND (A1+A4 fail) at list fee: direct margin drops to ~15%.
  R-COMPOUND at floor fee: direct margin drops to ~7% — below firm
  floor. The floor does not absorb a compound reversion scenario.
  The Partner is aware that holding the floor commits the firm to
  the AI-leverage assumptions holding.
```

Notes on the margin statement:

- The margin statement is explicitly internal. Showing it to the client reframes the conversation around the firm's economics, which is the losing frame. The brief instructs the Partner to argue from value (§2.3), not from this table.
- The AI-adjusted margin is *not* hidden from the Partner. Dishonest internal numbers produce bad pricing decisions.
- The reversion-risk note is critical: the floor is set assuming the AI assumptions in Exercise 02 hold. If the Partner wants a floor that survives R-COMPOUND, the floor is EUR 920,000, not EUR 880,000. The Exercise asks the firm to be deliberate about this.

### 2.3 Value-based pricing frame

```
VALUE FRAME — MERIDIAN-GT-2026-01

The engagement delivers:
  A Group ExCo-adopted recommendation on operating-model shape
  (options A, B, C) for FY2027-FY2029, with:
    • An investment commitment of ~EUR 60-90M in the chosen shape
    • A combined-ratio improvement target of ~120-150 bps
    • A three-year change plan and governance structure
    • The regulatory engagement posture for the Solvency II Review

Value to Meridian:
  Expected EBITDA uplift at target combined-ratio improvement
  (1.3 pts median on a ~EUR 4.1B GWP base): ~EUR 50M annualised,
  stabilising from FY2028. Present value at 10% discount over
  five years: ~EUR 190M.

  Capital efficiency uplift from the operating-model shape
  (indicative, from client's own 2025 strategic review):
  ~EUR 15M annualised.

  Combined PV of decision over five years: ~EUR 240M.

Our fee at list:   EUR 980,000.
Fee as a share of five-year PV:   ~0.4%.

Comparable framing:
  The fee is less than 0.5% of the five-year PV of the decision
  this engagement informs. The engagement does not create the
  value — Meridian's execution does — but it shapes the decision
  the value depends on, and a 0.5% fee against a decision of this
  size is well within the pricing range for Group strategy work
  from comparable firms.

  (Comparable-engagement reference set: three recent
  Group-strategy engagements at European mutual and composite
  insurers in the EUR 800k-1.1M range, with similar duration,
  similar ExCo-level deliverable, and similar workstream shape.
  Available to the Partner on request as Appendix PF-1.)
```

Notes on the value frame:

- The value frame does not need the client to agree with the exact PV number. It needs the client to accept the *order of magnitude* — "a fee under half a percent of a five-year value is a reasonable fee". The order of magnitude is harder to attack than the specific figure.
- The reference set exists but is not in the brief. The Partner uses it if the procurement counterparty invokes "the market". If procurement does not, the reference set is not necessary to the conversation.
- The value frame is the honest answer to "if AI is doing the work, why hasn't the price come down?" The price has not come down because the price was never a function of the hours.

### 2.4 Answer book — four client questions

```
QUESTION 1 — "If AI is doing the work, why hasn't the price come down?"

Partner's answer (3-4 sentences, rehearsed):
  "The fee was never a function of the hours. It is a function of
  the quality of the decision this engagement informs — a decision
  that commits ~EUR 60-90M of investment and shapes your capital
  efficiency and combined ratio for the next three years. AI
  changes how the hours are distributed inside our team; it does
  not change the scope of the decision, the risk ownership that
  sits with us, or the value at stake for you. We've already
  passed meaningful AI-productivity gains to you — this is a
  10-week engagement where one generation ago it would have been
  13 — and we've absorbed the tooling cost and the new review
  burden onto our side of the ledger."

Rationale (not spoken):
  Lead with value, not hours. Concede that AI compressed the
  duration (true) and that the firm absorbed the review burden
  (true). Do not concede that AI made the fee negotiable; that
  framing is a trap.

QUESTION 2 — "Our benchmark says engagements like this are now
done for EUR 750k. Can you match that?"

Partner's answer:
  "We'd want to understand that benchmark before we respond to
  it. The engagements we track in this space — European mutual
  and composite Group-strategy work with ExCo-adopted
  recommendations and a Solvency II regulatory read — have been
  priced in the EUR 800k to 1.1M range through the past 18 months.
  Benchmarks below that range are typically for one of three
  different kinds of work: advisory-only without an ExCo-adopted
  recommendation, scope-limited to a single country, or without
  the quantitative sizing model your team asked for. If your
  benchmark is one of those shapes, we can scope a smaller
  engagement that matches. If the benchmark is for this full
  scope at EUR 750k, we'd like to see the comparable so we can
  understand what's being priced."

Rationale (not spoken):
  Do not accept the benchmark. Price procurement benchmarks are
  often (a) deliberately low, (b) compared against a different
  scope, or (c) from a firm the client would not actually hire.
  The response invites the client to produce the comparable; if
  they cannot, the benchmark collapses. If they can, the firm
  has new information and can decide whether to match or not.
  Partner retains the option; concedes nothing yet.

QUESTION 3 — "Your proposal said 2,650 engagement hours. Our
procurement rate is EUR 280/hr blended. 2,650 × 280 = 742,000.
Where is the gap?"

Partner's answer:
  "Blended hour math is useful for internal budgeting but it
  misses the engagement's economics on both sides. Our hours
  include the Partner and Principal time that carries the risk
  of the deliverable — a Principal reviewer-of-record whose
  initials will land on the artifact the Board sees — and the
  Quality Partner and Regulatory Specialist time that sits
  behind that risk posture. Those hours bill above the blended
  rate because they carry the liability. On your side, the
  procurement blended rate assumes a different risk allocation
  — it works for staff augmentation, not for sign-and-own
  Group-strategy work. The fee reflects where the risk sits.
  If you'd like, I can walk you through the role-level staffing
  and the rate blend, but the right conversation is about the
  value of the decision and the risk ownership, not the
  blended-hour multiplication."

Rationale (not spoken):
  Procurement blended-hour math is the most common challenge.
  The Partner refuses to argue inside that math because it
  assumes away the risk-ownership structure. The answer offers
  a role-level walk-through — which the Partner will give if
  invited — but steers the conversation back to value and risk.

QUESTION 4 — "We're asking all our strategy providers for a
25% AI-productivity rebate effective this quarter. Can you
commit?"

Partner's answer:
  "We've passed productivity gains through in how we structure
  engagements — shorter durations, tighter deliverables, and in
  this case, a scope that would have been 13 weeks is now 10 at
  the same fee, which is a meaningful productivity pass-through
  already. A flat 25% rebate at a fixed fee is a different thing;
  it's a price-floor policy, not a productivity policy, and it
  typically doesn't survive the first engagement where the
  AI-leverage assumption turns out to be wrong — because the
  rebate was set before anyone knew whether the leverage would
  hold on the specific scope. We're open to a two-part fee
  structure where a small outcome-linked component is tied to
  the engagement's actual AI-leverage experience — if the
  engagement runs under the planned hours materially, we rebate;
  if it runs at or above, no rebate. That puts the AI-leverage
  question where it actually lives, which is in the execution
  not the contract."

Rationale (not spoken):
  Do not accept a blanket AI-productivity rebate. The response
  (a) names the existing pass-through (duration compression),
  (b) distinguishes "productivity policy" from "price-floor
  policy" and names the trap, and (c) offers a specific,
  limited, outcome-linked alternative that keeps the firm in
  control of the margin while giving the client a concrete win.
  The outcome-linked alternative is itself a concession; the
  Partner releases it only if the client holds hard on the 25%
  frame and only as part of the concession ladder below.
```

### 2.5 Concession ladder

Concessions are sequenced from least costly (released first) to most costly (released last, and only if walk-away is the alternative). Each concession has an estimated cost to the firm so the Partner knows what is being given away.

```
CONCESSION LADDER — MERIDIAN-GT-2026-01

C1 — Travel-and-expense cap
  Offer:  "We'll cap billable T&E at EUR 35,000 inclusive; firm
          absorbs anything above."
  Firm cost:  ~EUR 7,000 (travel plan in current burn plan is
              EUR 42,000; EUR 35,000 is defensible with careful
              scheduling).
  When to release: As an opening concession if the client's push
                   on the fee is procurement-driven and relatively
                   mild. Rarely offered first in a serious
                   renegotiation; often enough to resolve a soft
                   push.

C2 — Deferred-payment schedule
  Offer:  "We'll move from 40/40/20 payment to 30/30/40 with the
          final 40% due 30 days after ExCo sign-off."
  Firm cost:  ~EUR 3,000 in working-capital cost. Nominal
              revenue unchanged.
  When to release: When the client's push is about cash timing,
                   not price. Procurement sometimes dresses cash
                   concerns as price concerns.

C3 — Scope-de-link: methodology appendix as a separate workstream
  Offer:  "The methodology appendix becomes a separate workstream
          delivered at week 11 (one week after ExCo), reducing
          the critical-path burden in the engagement window. Fee
          reduction: EUR 40,000."
  Firm cost:  ~EUR 25,000 after re-staffing the appendix
              workstream at a lower-blended-rate post-ExCo shape.
  Partner note: C3 is the firm's preferred price-cutting
              concession because the scope reduction is real and
              the Group CFO office has in prior conversations
              signalled that the methodology appendix is less
              time-sensitive than the recommendation. The
              concession converts price into timing, which the
              firm can defend.

C4 — Outcome-linked rebate (from Question 4 answer)
  Offer:  "Two-part fee: EUR 950,000 base + up to EUR 30,000
          rebate contingent on engagement running >15% under
          planned hours at close."
  Firm cost:  Expected ~EUR 15,000 (expected-value of rebate
              given current AI-leverage assumption).
  When to release: When the client wants an "AI rebate" and
                   will not accept the fee as fixed.

C5 — Risk-sharing clause on model accuracy (bounded)
  Offer:  "If the sizing model's base-case EBITDA bridge is off
          by >15% in the FY2026 actuals readout, the firm
          credits EUR 40,000 against a future engagement with
          Meridian."
  Firm cost:  Expected ~EUR 10,000 (low probability event with
              bounded downside).
  When to release: When the client raises execution-risk
                   concerns specifically.

C6 — Fee reduction to floor (EUR 880,000)
  Offer:  Direct price cut of EUR 100,000.
  Firm cost:  EUR 100,000 revenue; ~EUR 100,000 direct margin.
  When to release: Only after C3 or C4 has been offered and
                   rejected, and only if the client's walk-away
                   signal is credible. Direct price cuts are
                   the last concession before walk-away.

C7 — Fee reduction to walk-away (EUR 820,000)
  Offer:  Direct price cut of EUR 160,000.
  Firm cost:  EUR 160,000 revenue; ~EUR 160,000 direct margin.
  When to release: Only at the walk-away threshold. Below this,
                   the firm declines.

SEQUENCE
  Default sequence in a serious renegotiation:
    (open) → C1 or C2 → C3 → C4 → C6 → walk away if below
            EUR 820k.
  C5 is an interjection released only if the client's push is
  risk-framed; it is not part of the price-concession sequence.
```

Notes on the ladder:

- **Scope concessions come before price concessions.** C3 (de-link methodology appendix) is released before C6 (direct price cut). The firm would rather give up a week of appendix time than EUR 100,000 of revenue.
- **Outcome-linked concessions are structured as options, not promises.** C4 rebates against *actual under-run*, not against promised productivity. If the AI-leverage assumption does not hold mid-engagement (per Exercise 02 R-COMPOUND), the rebate is not triggered. The firm is not writing an un-funded rebate cheque.
- **Direct price cuts have an audit trail.** C6 and C7 are released with the written reason captured in the engagement file; if the firm cuts price it does so visibly, with a named Partner-level approval and a note to the firm's pricing committee.

### 2.6 Walk-away calculus

```
WALK-AWAY CRITERIA — MERIDIAN-GT-2026-01

The engagement is declined if any of the following holds:

  (a) Fee below EUR 820,000. Below this, direct margin drops
      below firm floor of 20% and the engagement is not
      approvable.

  (b) Client requires removing per-category verification
      (Mod-109/01 discipline) or reviewer-of-record discipline
      (Mod-106/05) from the engagement scope. The firm does
      not release quality discipline for price.

  (c) Client requires the firm to accept a sub-10-year scope
      liability cap specific to this engagement. Standard firm
      liability terms cover the engagement; bespoke liability
      caps that narrow the firm's professional posture are
      declined without Partner-group review.

  (d) Client requires copilot output to ship directly to
      client-visible artifacts without reviewer-of-record
      sign-off. This is a non-negotiable; see (b).

  (e) Client requires the firm to transfer tooling cost to
      Meridian's tenant (which would move the vendor
      relationship outside the firm's approved-copilot
      posture). See mod-108 vendor-selection outcome.

The walk-away decision belongs to the Engagement Partner,
with EP sign-off. The EP has pre-approved the EUR 820,000
floor; any walk-away above that level is a Partner call;
any walk-away below is firm policy.

Economic frame for walk-away:
  The engagement at EUR 820,000 earns EUR 181,400 direct margin.
  Declining the engagement frees 2,650 hours of firm capacity
  for other revenue at an average margin of 25% on the firm's
  current pipeline. 2,650 hours × EUR 195 blended × 25% =
  EUR 129,000. Declining the engagement at walk-away gives up
  EUR 181,400 of certain margin for EUR 129,000 of expected
  margin from alternative deployment. The firm takes the
  engagement at walk-away. The walk-away is set at the floor
  of 20% margin, not at the alternative-deployment margin,
  because below 20% the firm is accepting below-portfolio
  returns and the policy is to decline.
```

### 2.7 One-page Partner brief

```
MERIDIAN-GT-2026-01 — PRICING-DEFENCE BRIEF — Partner one-pager

POSITION
  List:   EUR 980,000.  Floor: EUR 880,000.  Walk-away: EUR 820,000.
  Scope identical at all three. Concessions below release scope or
  timing, not price, until C6.

ARGUE FROM
  Value:   ~0.4% of a EUR 240M five-year decision PV.
  Risk:    Firm carries professional liability and sign-off; AI
           changes where hours fall inside team, not where risk
           sits.
  Honesty: Already passed 13→10 week duration compression and
           absorbed tooling and review burden. Not hiding this.

DO NOT ARGUE FROM
  Blended-hour math. The right conversation is value and risk.

FOUR LIKELY QUESTIONS (answers in §2.4 of full brief):
  Q1 Why hasn't the price come down? → value not hours
  Q2 Benchmark says 750k. → produce the comparable or re-scope
  Q3 2,650 hrs × 280 = 742k. → risk, not blended-hour math
  Q4 25% AI rebate. → outcome-linked option (C4), not blanket

CONCESSION SEQUENCE
  C1 T&E cap (€7k) → C2 payment schedule (€3k) → C3 methodology
  de-link (€25k) → C4 outcome-linked rebate (€15k expected) → C6
  direct price cut to floor (€100k) → walk away.

WALK-AWAY if
  Fee below €820k; quality discipline removed; bespoke liability
  cap requested; copilot ships direct-to-client; tooling tenant
  transfer.

INTERNAL
  AI-adjusted direct margin at list: 34.8%.
  At floor: 27.4%. At walk-away: 22.1%. Firm floor: 20%.
  Floor assumes AI-leverage assumptions in Exercise 02 hold;
  R-COMPOUND at floor drops margin to ~7% which is below floor
  — hold the floor only with awareness of this.
```

---

## Implementation

The learner implements the pricing-defence brief for one engagement facing a procurement-driven AI-leverage renegotiation. Concretely:

1. **Fix the two-sentence pricing position (§2.1).** List fee, defensible floor, and walk-away as explicit numbers, with EP sign-off status on the floor. These three numbers anchor every other sentence in the brief.
2. **Draft the internal margin statement (§2.2).** AI-adjusted labour, tooling, travel, direct cost and direct margin at list, floor, and walk-away, with the firm's margin floor policy and a reversion-risk note tying the floor to the AI-leverage assumptions from Exercise 02. Explicitly marked internal; not for client sharing.
3. **Write the value frame (§2.3).** Name the engagement's decision, the investment commitment it informs, the five-year present value to the client, and the fee as a share of that PV. Reference the comparable-engagement set without listing it in the brief itself.
4. **Build the four-question answer book (§2.4).** The four questions a procurement counterparty actually asks (hour-based pricing, benchmark pricing, blended-hour math, AI-productivity rebate). Each answer: 3-5 sentences spoken aloud, plus a non-spoken rationale paragraph. Each answer is traceable back to the WBS, the pyramid, or the risk posture.
5. **Sequence the concession ladder (§2.5).** Four to seven concessions, ordered least-to-most costly to the firm, with a firm-cost estimate for each. Scope and timing concessions precede any direct price cut; at least one outcome-linked option is present. C1 opens, C6 (direct cut to floor) is the last before walk-away.
6. **Write the walk-away calculus (§2.6).** Five criteria: fee floor, quality-discipline integrity, liability-cap integrity, direct-ship prohibition, tenant-transfer prohibition. Include the alternative-deployment economics showing that declining at walk-away is defensible by portfolio math, not emotional.
7. **Produce the one-page Partner brief (§2.7).** Position, argue-from, do-not-argue-from, the four likely questions and pointers to their answers, the concession sequence, the walk-away conditions, and the internal margin headline. This is what the Partner reads into the renegotiation.
8. **Rehearse the Partner into the brief.** The brief's value is that it is rehearsed; an unrehearsed brief is a document, not a defence. The Partner reads the one-pager and walks each of the four answers aloud before the client conversation.

A learner implementation is ready for use when the two-sentence position is first in the brief, the internal margin statement is explicitly internal and quantitative, AI-adjusted vs baseline margin is explicit, the reversion-risk note is present, the value frame is specific with a named decision and PV, the four-question answer book covers each of the four procurement-counterparty questions with spoken-rehearsed answers, the concession ladder is sequenced least-to-most costly with scope/timing before price cuts, an outcome-linked concession is present, the walk-away calculus names five criteria with an alternative-deployment comparison, and the one-page Partner brief fits on one page and is standalone-readable.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **Two-sentence pricing position is first in the brief.** List, floor, walk-away, with EP approval status. A brief that opens with narrative instead of numbers signals that the Partner has not been given an anchor.
2. **Internal margin statement is present, named as internal, and quantitative.** List, floor, walk-away margins with direct cost, tooling, and firm margin floor. A brief that obscures its own margin position is unusable by the Partner.
3. **AI-adjusted vs baseline margin comparison is explicit.** The learner shows what AI leverage added (the honest number the Partner argues from), not just the AI-adjusted number alone.
4. **Reversion-risk note is present in the margin statement.** The floor is defensible only if the AI assumptions hold; the brief names this so the Partner does not hold a floor that exposes the firm to below-floor margin under R-COMPOUND.
5. **Value frame is specific and quantified.** Not "the engagement is valuable"; a named decision, a named investment commitment, a named five-year PV, and the fee as a share of the PV.
6. **Comparable-engagement reference set is referenced.** The learner does not need to list all comparables in the brief, but the brief acknowledges that comparables exist and are available on request.
7. **Answer book covers four client questions.** Each answer is in writing, 3-5 spoken sentences, with a non-spoken rationale. The four questions are the ones the client will actually ask (hour-based pricing, benchmark pricing, blended-rate math, AI rebate) — not a laundry list of possible objections.
8. **Concession ladder has 4-7 steps, sequenced least-to-most costly.** Each step has a firm-cost estimate.
9. **At least two scope or timing concessions precede any direct price cut.** C3 (scope de-link) before C6 (direct cut) is the pattern; a ladder that opens with a direct cut is not a ladder.
10. **Outcome-linked concession is present.** The brief offers at least one outcome-linked option that structures the client's "AI productivity" push as an option, not a blanket.
11. **Walk-away calculus has five criteria.** Fee floor, quality-discipline integrity, liability-cap integrity, direct-ship prohibition, tenant-transfer prohibition. Learners may substitute firm-specific criteria but may not omit the first two.
12. **Walk-away has an alternative-deployment comparison.** The brief shows that declining at walk-away vs. accepting is a defensible choice by the firm's portfolio economics, not an emotional one.
13. **One-page Partner brief is present and standalone-readable.** The Partner reads only this page into the renegotiation; the full brief backs it up.
14. **No unresolved `<!-- research-pending: ... -->` markers remain in the submission.**

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension. A pass is 20+/28 with no zero in dimensions 1, 2, 5, 7, 8, 11, or 13.

| # | Dimension | 0 = absent | 1 = shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Two-sentence pricing position** | Missing | List only | List, floor, walk-away, EP approval status |
| 2 | **Internal margin statement** | Missing | AI-adjusted only | AI-adjusted + baseline + floor margin + firm floor |
| 3 | **Reversion-risk note on floor** | Missing | Mentioned | Quantified against R-COMPOUND or equivalent |
| 4 | **AI-productivity disclosure** | Hidden | Mentioned vaguely | Explicit — passed through where and absorbed where |
| 5 | **Value frame is quantified** | "Valuable" | PV mentioned without basis | Named decision + investment + PV + fee as % |
| 6 | **Comparable reference set referenced** | Missing | "There are comparables" | Range and shape referenced; full set available on request |
| 7 | **Answer book covers four questions** | Fewer than three | Three generic | Four specific, 3-5 sentences spoken + non-spoken rationale each |
| 8 | **Concession ladder sequenced** | Random order | Partially sequenced | 4-7 concessions, least-to-most costly, each costed |
| 9 | **Scope/timing before price cuts** | Opens with price cut | One scope concession | Multiple scope/timing before any direct cut |
| 10 | **Outcome-linked concession** | Missing | Mentioned | Specified mechanism + trigger + expected cost |
| 11 | **Walk-away criteria** | Price only | Price + one other | Five criteria incl. quality-discipline integrity |
| 12 | **Walk-away alternative-deployment framing** | Missing | Qualitative | Quantitative comparison |
| 13 | **One-page Partner brief standalone-readable** | Missing | Over one page | Fits on one page; carries position, argue-from, questions, ladder, walk-away, internal margin |
| 14 | **No unresolved markers** | Multiple | One | Zero |

Score template:

```
Two-sentence pricing position         /2
Internal margin statement             /2
Reversion-risk note                   /2
AI-productivity disclosure            /2
Value frame quantified                /2
Comparable reference set referenced   /2
Answer book 4 questions               /2
Concession ladder sequenced           /2
Scope/timing before price cuts        /2
Outcome-linked concession             /2
Walk-away criteria (5)                /2
Walk-away alternative framing         /2
One-page Partner brief                /2
No unresolved markers                 /2
                                    ────
Total                               /28
```

---

## 5. Common mistakes

- **Arguing from margin, not value.** The Partner who opens with "we deserve the margin" is already losing. The right opening is "this fee is less than half a percent of a decision that shapes EUR 240M over five years". The margin conversation is for the internal file, not the renegotiation conversation.
- **Hiding the AI-productivity pass-through.** The firm has already passed through the duration compression. Hiding this makes the firm look defensive; disclosing it ("already 13→10 weeks") demonstrates that AI productivity is not absent, it has been credited.
- **Showing the internal margin statement to the client.** The internal statement is the Partner's anchor; it is not the client's conversation. A firm that shares its internal margin position in a renegotiation has given the client the floor-plus-20%-floor math and lost the pricing frame.
- **Accepting a blended-hour-rate challenge inside its own math.** The procurement challenge "2,650 hrs × EUR 280 = EUR 742k" is a trap. The right answer re-frames the conversation to risk ownership and value; it does not multiply hours differently to produce a higher number inside the same frame.
- **Concession ladder that opens with a direct price cut.** If the ladder's first step is EUR 50,000 off the fee, the ladder is not a ladder; it is a slide. Scope and timing concessions come first because they signal that the firm has options and that the fee was not arbitrary.
- **Blanket AI-productivity rebate as a concession.** Agreeing to a 25% rebate against unverified productivity is writing an un-funded cheque against assumptions that may not hold. The right alternative is an outcome-linked rebate against *actual under-run*, which costs the firm nothing unless the AI-leverage assumption holds.
- **Walk-away without alternative-deployment framing.** "The firm will not take unprofitable work" is a stance, not a calculus. The right walk-away is backed by "the 2,650 hours earn the firm EUR X at an alternative deployment at Y% margin; below the walk-away fee the firm is better declining the engagement."
- **Walk-away criteria that are price-only.** The firm's walk-aways include quality-discipline integrity, liability-cap integrity, direct-ship prohibitions, and tenant-transfer prohibitions. A walk-away list that is only a price number has not thought about the other ways the engagement can go wrong.
- **No one-page Partner brief.** The full brief is the working artifact; the one-pager is what the Partner reads into the conversation. A brief without a one-pager assumes the Partner will internalise 10 pages before the meeting, which never happens.
- **Treating the renegotiation as adversarial.** The right posture is collaborative: the client has a legitimate interest in understanding AI productivity, the firm has a legitimate interest in defending value and risk. The answers in the answer book should sound like a partner-level professional explaining a position, not like a vendor bracing for attack.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0).** The pricing-defence posture instantiates `GOVERN-1.2` (the characteristics of trustworthy AI are integrated into organizational policies and procedures — the firm's pricing policy embeds the risk-ownership position) and `GOVERN-5.1` (organizational practices are in place to address AI risks and benefits — the pricing defence is one such practice). <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** The risk-ownership position in the pricing defence is the engagement-contract-level control that pairs with `ML09` (Output Integrity Attack): the firm's fee covers the human hours and professional liability that keep fabricated output off the client's artifacts, and the brief names that trade in the pricing conversation. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** ATLAS catalogues LLM failure modes that affect engagement-level risk ownership; the walk-away criteria include "copilot output ships direct-to-client without reviewer-of-record" because releasing that control is releasing the compensating control against ATLAS-documented failure modes. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- The firm's actual engagement-margin floor policy.
- The firm's actual list-rate and blended-rate tables.
- The firm's actual alternative-deployment pipeline margin (used in the walk-away calculus).
- The engagement-specific comparable reference set (the EUR 800k-1.1M range used here is illustrative).
- The client's actual decision shape and value-at-stake (the EUR 240M five-year PV used here is illustrative, grounded in the Meridian scope from Exercise 01 but not verified against Meridian's public disclosures — in a real engagement this would be built from the client's own strategic-review documents).
- The names of the Partner, Engagement Partner, and pricing-committee approvers.

Chapter cross-references (from the learning repo):

- `mod-110/03` — the pricing-defence concept this exercise instantiates.
- `mod-110/01` — the AI-adjusted pyramid (Exercise 01) that provides the margin basis.
- `mod-110/02` — the WBS and burn plan (Exercise 02) that provides the reversion-risk layer.
- `mod-108` — client-side AI policy and vendor-selection; underpins the tooling-tenant walk-away criterion.
- `mod-109/01` — the per-category verification policy that is one of the quality-discipline integrity criteria in walk-away.
- `mod-106/05` — the reviewer-of-record discipline whose integrity is another walk-away criterion.
- `mod-101` — the role ladder and engagement contract where the firm's liability posture is originally fixed.
