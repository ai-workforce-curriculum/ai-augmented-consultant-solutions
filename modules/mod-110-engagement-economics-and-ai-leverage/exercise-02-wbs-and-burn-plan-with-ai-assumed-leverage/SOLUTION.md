# Exercise 02 — WBS and Burn Plan with AI-Assumed Leverage — Solution

> Reference solution for `mod-110-engagement-economics-and-ai-leverage/exercise-02-wbs-and-burn-plan-with-ai-assumed-leverage`.
>
> This is a **design exercise with a runnable artifact**. The learner's deliverable is a Work Breakdown Structure (WBS) plus a week-by-week budget burn plan for one engagement, where the AI-leverage assumptions that reduce hours in the plan are made *explicit at the task level*, tagged with the specific copilot used, the human reviewer of record, and the reversion plan if the AI assumption fails to hold mid-engagement. Grade on whether the engagement manager could run the plan without re-doing the math, whether the AI assumptions are falsifiable, and whether the reversion plan is specific enough to execute in-flight.

---

## 1. Solution overview

A WBS says what the engagement delivers; a burn plan says when the money is spent and whether the engagement is on, under, or over track. Under AI assist, both artifacts fail in a predictable new way: the planner multiplies the entire engagement by a single "AI productivity factor" (0.7x, 0.8x, "AI gets us 25% faster") and ships a plan that is wrong for every task individually and wrong for the whole engagement on net. One global multiplier is an aspiration dressed as a plan. The AI-leveraged burn plan is instead a task-by-task reckoning of (a) which tasks the AI copilot genuinely compresses, (b) which tasks it does not touch, (c) which tasks it makes marginally slower because of the verification step it introduces, and (d) what happens if the assumption underlying any of those tags turns out to be wrong in week three.

The AI-assumed-leverage burn plan has six elements that make it well-formed:

1. **A WBS decomposed to task level.** Tasks are small enough that an AI-leverage assumption can be stated specifically ("first-draft interview synthesis for interview #7"), not generically ("do synthesis"). Typical WBS depth: workstream → work-package → task. Task duration is measured in hours, not days.
2. **Task-level AI-leverage tags.** Four tags per task: a copilot-use class (`A` AI-drafts-first, `B` AI-reviews-after-human, `C` AI-not-used, `D` AI-mandatory-not-used-for-this-task-and-here-is-why); a compression estimate (hours saved vs. baseline, with sign — some tasks lose hours to verification); the named copilot (which one, from the mod-108 approved list); and the human reviewer-of-record.
3. **A week-by-week burn plan.** Planned hours per week per role per workstream, derived from the task-level plan, rolled up to totals. The plan shows baseline hours (no AI), AI-adjusted hours (with the leverage assumption held), a conservative floor (AI assumption partially fails), and a pessimistic floor (AI assumption fully fails).
4. **An AI-assumption register.** The engagement-level assumptions the plan rests on — "copilot C1 compresses interview synthesis by ~40% at acceptable quality", "copilot C2 reduces sizing-model cell scaffolding by ~50%", "the per-category verification policy adds ~15 minutes per client-facing claim" — each stated as a falsifiable hypothesis with a mid-engagement check date and a reversion plan.
5. **An in-flight reversion plan per assumption.** If assumption A1 fails — the copilot's drafts turn out to require heavy rewriting rather than light verification — the plan states, in advance, which hours get re-staffed, which deliverable is de-scoped, which conversation happens with the client, and which fallback workflow is activated. Reversion without rehearsal is ad-hoc; the plan rehearses the reversion in writing.
6. **A week-by-week margin trajectory.** Cumulative burn in EUR vs. planned, with early-warning thresholds. A plan that tracks only hours and not margin cannot tell the firm whether the engagement is still economically viable mid-flight.

Five AI-specific planning realities the discipline targets:

- **Compression is not uniform across tasks.** Synthesis of structured content compresses heavily; ad-hoc client-facing coordination does not. Research against primary sources compresses more than research against proprietary data rooms. A global productivity multiplier is almost always wrong at the task level, and the task-level errors cancel each other only by accident.
- **Verification is a *task*, not a background overhead.** Per-category verification ([[verification-policy]]) adds minutes per claim. Those minutes land on named humans at named weeks. A plan that treats verification as "included in review" has not planned verification at all.
- **Some AI-assisted tasks take longer net.** A copilot-drafted paragraph with four fabricated citations costs 10 minutes to draft and 40 minutes to repair. A plan that tags that task as "AI-accelerated" without acknowledging the repair-hours is a plan that will blow its margin mid-engagement.
- **Assumptions must be falsifiable mid-flight.** The engagement is 10 weeks; the compression assumption is tested in week three, not week nine. Early-warning thresholds let the engagement reverse-staff before margin is lost; late signals are useless.
- **Reversion is a planning deliverable, not an incident response.** If the AI assumption breaks in week four, the firm does not have time to invent a new staffing shape from scratch. The reversion plan is a pre-written, approved alternative pyramid that can be activated on 48 hours' notice.

This solution continues the **Meridian Mutual Holdings** engagement from Exercise 01 (`MERIDIAN-GT-2026-01`): the same 10-week Group Transformation strategy engagement, the same three workstreams (W1 interview synthesis, W2 quantitative sizing, W3 Group ExCo recommendation deck), and the same AI-adjusted pyramid. The WBS and burn plan are the time-dimensional view of the staffing shape Exercise 01 produced.

The discipline instantiates **NIST AI RMF** `MANAGE-1.3` (responses to AI system risks are prioritized based on impact — the reversion plan), `MANAGE-2.3` (mechanisms for AI system monitoring and response to risks are implemented — the mid-engagement assumption check), and `MEASURE-3.1` (approaches and metrics for AI risks are assessed and documented — the task-level leverage tags). It also implements an engagement-level control against **OWASP ML Top 10** `ML09` (Output Integrity Attack): the plan budgets the human hours to repair fabrications and treats that repair budget as a visible margin line, not a hidden absorption.

---

## 2. Worked answer

### 2.1 WBS — Meridian Group Transformation engagement

The WBS is decomposed to task level. Task durations are in hours. Each task receives four tags (defined after the table).

```
WBS — MERIDIAN-GT-2026-01
Legend
  Tag 1 (copilot-use class):
    A = AI-drafts-first (copilot produces initial draft; human verifies)
    B = AI-reviews-after-human (human drafts first; copilot proposes edits)
    C = AI-not-used (classical workflow; no copilot in the task)
    D = AI-prohibited-for-this-task (explicit rationale)
  Tag 2 (compression): hours saved vs baseline (negative = net slower)
  Tag 3 (copilot): C1 = enterprise LLM; C2 = code assistant; "-" = none
  Tag 4 (reviewer-of-record): P = Principal; SA1/SA2 = Senior Associate W1/W2;
         RS = Regulatory Specialist

WORKSTREAM W1 — INTERVIEW SYNTHESIS (18 interviews, five country executives)
  WP1.1  Interview preparation (18 × 2.0 hrs = 36 hrs)
    1.1a  Draft interview guide per interviewee        A  −3    C1   SA1
    1.1b  Participant background research             A  −6    C1   SA1
    1.1c  Pre-briefing calls with client PMO          C   0    -    P
    1.1d  Logistics / scheduling / room setup          C   0    -    SA1
  WP1.2  Interview conduct (18 × 1.5 hrs = 27 hrs)
    1.2a  Interviews (live, in-person or VC)           C   0    -    SA1
    1.2b  Live note-taking during interview            C   0    -    SA1
  WP1.3  Transcript processing (18 × 2.5 hrs = 45 hrs)
    1.3a  Transcript cleanup from recording            A  −9    C1   SA1
    1.3b  Coding against synthesis frame               A  −12   C1   SA1
    1.3c  Human verification of coded passages         C  +6    -    SA1
    1.3d  Direct-quote verification (Cat 2 rule)       C   0    -    SA1
  WP1.4  Cross-interview synthesis (28 hrs)
    1.4a  First-draft thematic synthesis               A  −8    C1   SA1
    1.4b  Synthesis statement verification (Cat 8)     C  +4    -    P
    1.4c  Country-level findings narrative             A  −6    C1   SA1
    1.4d  Synthesis review workshop with team          C   0    -    P
  WP1.5  Synthesis deck (16 hrs)
    1.5a  First-draft deck narrative + layout          A  −6    C1   SA1
    1.5b  Per-category verification pass (all claims) C  +5    -    P
    1.5c  Reviewer-of-record sign-off                  C   0    -    P

  W1 subtotal (baseline):                              152 hrs
  W1 subtotal (AI-adjusted):                           113 hrs
  W1 compression:                                      −39 hrs (−26%)

WORKSTREAM W2 — QUANTITATIVE SIZING (3 operating-model options, bridge to FY28)
  WP2.1  Frame + methodology (24 hrs)
    2.1a  P&L frame definition (per mod-105/02)        C   0    -    P
    2.1b  Driver tree sketch                           B  −2    C1   SA2
    2.1c  Methodology appendix skeleton               A  −3    C1   SA2
    2.1d  Methodology sign-off with client            C   0    -    P
  WP2.2  Data extraction + reconciliation (36 hrs)
    2.2a  Client data-room liaison                     D   0    -    SA2
                                                             (prohibited: C1 has
                                                              no access to data
                                                              room)
    2.2b  Pack-to-model reconciliation                C   0    -    SA2
    2.2c  Benchmark retrieval (EIOPA, Eurostat)        A  −4    C1   SA2
    2.2d  Benchmark comparability notes (Cat 5)        C  +4    -    SA2
  WP2.3  Model build (62 hrs)
    2.3a  Cell-level scaffolding across option A/B/C   A  −16   C2   SA2
    2.3b  Sensitivity ranges per driver                B  −4    C2   SA2
    2.3c  Scenario band construction (per mod-105/04)  C  +2    -    SA2
    2.3d  Model identity-check pass                    B  −2    C2   SA2
    2.3e  Primary-source cell-value verification       C  +4    -    SA2
  WP2.4  Methodology appendix (18 hrs)
    2.4a  First-draft methodology prose                A  −4    C1   SA2
    2.4b  Regulatory citation audit (Cat 4)            C  +3    -    RS
    2.4c  Comparability narrative (Cat 5)              C  +2    -    SA2
  WP2.5  Model sign-off (10 hrs)
    2.5a  Internal model walkthrough                   C   0    -    P
    2.5b  Reviewer-of-record sign-off                  C   0    -    P
    2.5c  Model provenance ledger finalization         C  +1    -    SA2

  W2 subtotal (baseline):                              150 hrs
  W2 subtotal (AI-adjusted):                           126 hrs
  W2 compression:                                      −24 hrs (−16%)

WORKSTREAM W3 — GROUP ExCo RECOMMENDATION DECK (120 hrs)
  WP3.1  Recommendation shape (18 hrs)
    3.1a  Storyline draft against hypothesis           B  −3    C1   P
    3.1b  Partner review (internal)                    C   0    -    P
    3.1c  Dry-run with engagement team                 C   0    -    P
  WP3.2  Deck production (56 hrs)
    3.2a  First-draft narrative per section            A  −14   C1   SA1/SA2
    3.2b  Chart production (linked to W2 model)        A  −8    C1   SA2
    3.2c  Chart polish and ExCo brand alignment        C   0    -    SA1
    3.2d  Methodology appendix integration             C   0    -    SA2
    3.2e  Per-category verification pass across deck   C  +10   -    P
  WP3.3  Pre-reads and dry-runs (30 hrs)
    3.3a  Pre-read packet drafting                     A  −4    C1   SA1
    3.3b  Dry-run #1 with Group Strategy Director      C   0    -    P
    3.3c  Dry-run #2 with Group CFO                    C   0    -    P
    3.3d  Final edits post dry-run                     B  −2    C1   P
  WP3.4  ExCo session (8 hrs)
    3.4a  ExCo meeting attendance                      C   0    -    P
    3.4b  Live follow-up Q&A support                   C   0    -    P
  WP3.5  Post-ExCo close (8 hrs)
    3.5a  Sign-off chain (per mod-109/04)              C   0    -    P
    3.5b  Provenance ledger close-out                  C   0    -    SA1
    3.5c  Engagement retro                             C   0    -    P

  W3 subtotal (baseline):                              120 hrs
  W3 subtotal (AI-adjusted):                           99 hrs
  W3 compression:                                      −21 hrs (−18%)

WBS SUBTOTAL (three workstreams, baseline):           422 hrs (task-level)
WBS SUBTOTAL (three workstreams, AI-adjusted):        338 hrs (task-level)

Note: the WBS task totals above are the *task-line* hours.
The engagement's full labour totals in Exercise 01 include
engagement-management overhead (Principal and EP time across
coordination, client management, internal reviews that are not
discrete WBS tasks). The reconciliation to the Exercise 01
pyramid totals is given in §2.6.
```

Notes on the WBS:

- **Tasks are small.** The smallest task is 1 hour; the largest is ~16 hours. Tasks that would exceed 20 hours are decomposed further so the AI-leverage tag has a chance of being right.
- **Negative compressions are visible.** Several `C`-class tasks carry positive hours (verification, comparability notes, per-category sweep). These are the verification burden; hiding them inside "review" would under-plan the engagement.
- **`D` (prohibited) tasks are explicit.** Data-room liaison is tagged `D` with the rationale that the copilot has no access to the Meridian data room (per mod-108 vendor-selection outcome). The tag protects the plan from a well-meaning associate trying to accelerate it.
- **Each task names a reviewer-of-record.** The reviewer-of-record discipline is not a gate at the end of the engagement; it is a per-task accountability line.

### 2.2 Week-by-week burn plan (AI-adjusted)

The weekly burn plan takes the task-level plan and lays it over 10 calendar weeks. It is the hours-per-week-per-role plan the engagement manager runs the team against.

```
WEEKLY HOURS — AI-ADJUSTED PLAN — MERIDIAN-GT-2026-01
Weeks 1-10 (2026-01-05 → 2026-03-16)

Role                     W1   W2   W3   W4   W5   W6   W7   W8   W9  W10   Total
----------------------- ---- ---- ---- ---- ---- ---- ---- ---- ---- ---- -------
Engagement Partner       6    8    6    8    8    8    8    10   10   8      80
Principal/EM             52   55   50   50   50   50   50   50   50   43    500
Senior Assoc W1          48   48   48   48   48   32   32   32   32   32    400
Senior Assoc W2          40   42   42   42   42   42   42   42   42   44    420
Associate W1             20   22   22   22   22   22   22   22   25   26    225
Associate W2             30   32   32   32   32   32   32   32   30   31    315
Analyst W1 research      22   22   22   22   22   14   14   14   14   14    180
Analyst W2 data          24   24   24   24   24   22   22   22   22   17    225
Analyst W3 deck          4    4    6    8    12   14   18   20   24   25    135
AI-copilot operator      8    8    8    8    8    8    8    8    8    8      80
Quality Partner          1    2    2    2    4    4    4    4    4    3      30
Regulatory Specialist    2    4    6    6    8    8    8    8    6    4      60
                       ---- ---- ---- ---- ---- ---- ---- ---- ---- ----  -------
Weekly total            257  271  268  272  280  256  260  264  267  255    2,650

Running total          257  528  796 1068 1348 1604 1864 2128 2395 2650
% of plan               10   20   30   40   51   61   70   80   90  100
```

Notes on the weekly shape:

- **Analyst W3 (deck production) ramps late.** W3 analyst hours start small and grow through the final weeks. A plan that distributes analyst hours uniformly across 10 weeks produces a deck drafted before the recommendation stabilises.
- **Analyst W1 (research) steps down in week 6.** The research-intensive weeks are the first half of the engagement; the second half is verification and synthesis. The step-down is a task-level signal that AI is helping, not a flat percentage haircut.
- **Principal hours are near-flat.** Principal review load is distributed across the engagement, not back-loaded. A plan that back-loads Principal review to weeks 8-10 collapses when the deck is not actually ready for review in week 8.

### 2.3 Weekly burn plan (EUR)

```
WEEKLY BURN — AI-ADJUSTED PLAN — EUR

Role                 €/hr   W1     W2     W3     W4     W5     W6     W7     W8     W9    W10   Total
------------------- ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ -------
Engagement Partner   520   3,120  4,160  3,120  4,160  4,160  4,160  4,160  5,200  5,200  4,160  41,600
Principal/EM         320   16,640 17,600 16,000 16,000 16,000 16,000 16,000 16,000 16,000 13,760 160,000
Senior Assoc W1      220   10,560 10,560 10,560 10,560 10,560 7,040  7,040  7,040  7,040  7,040  88,000
Senior Assoc W2      220   8,800  9,240  9,240  9,240  9,240  9,240  9,240  9,240  9,240  9,680  92,400
Associate W1         170   3,400  3,740  3,740  3,740  3,740  3,740  3,740  3,740  4,250  4,420  38,250
Associate W2         170   5,100  5,440  5,440  5,440  5,440  5,440  5,440  5,440  5,100  5,270  53,550
Analyst W1 research  130   2,860  2,860  2,860  2,860  2,860  1,820  1,820  1,820  1,820  1,820  23,400
Analyst W2 data      130   3,120  3,120  3,120  3,120  3,120  2,860  2,860  2,860  2,860  2,210  29,250
Analyst W3 deck      130    520    520    780   1,040  1,560  1,820  2,340  2,600  3,120  3,250  17,550
AI-copilot operator  170   1,360  1,360  1,360  1,360  1,360  1,360  1,360  1,360  1,360  1,360  13,600
Quality Partner      380    380    760    760    760  1,520  1,520  1,520  1,520  1,520  1,140  11,400
Regulatory Spec.     320    640  1,280  1,920  1,920  2,560  2,560  2,560  2,560  1,920  1,280  19,200
                           ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ -------
Weekly labour cost         56,500 60,640 58,900 60,200 62,120 57,560 58,080 59,420 59,430 55,390 588,200
AI tooling (metered)          840   840   840   840   840   840   840   840   840   840    8,400
Travel/logistics            6,000 4,500 4,500 4,500 4,000 4,000 4,500 3,500 3,500 3,000   42,000
                           ------ ------ ------ ------ ------ ------ ------ ------ ------ ------ -------
Weekly cost                63,340 65,980 64,240 65,540 66,960 62,400 63,420 63,760 63,770 59,230 638,640
Running cost               63,340 129,320 193,560 259,100 326,060 388,460 451,880 515,640 579,410 638,640

Running cost % of 980k fee  6.5    13.2   19.8   26.4   33.3   39.6   46.1   52.6   59.1   65.2

Projected margin at close:  980,000 − 638,640 = 341,360   (34.8%)
```

Notes on the burn plan:

- **Labour costs land at EUR 588k; total direct cost EUR 638k.** Direct engagement margin is EUR 341k (35%). Lower than the Exercise 01 top-line of 40% because the task-level plan reveals verification hours that the role-level pyramid rounded into blended hours. The number that defends to the partner is the task-level one.
- **Cumulative burn tracks ~10% per week.** Engagement managers watch the weekly running total; a week whose running-total % jumps by >12% or lags by >3 points against plan is a signal.
- **Tooling cost is on the surface.** A visible EUR 8,400 line is small but non-zero. The engagement cannot hide it.

### 2.4 AI-assumption register

```
AI-ASSUMPTION REGISTER — MERIDIAN-GT-2026-01

ID    Assumption                                      Owner   Check date  Reversion
----- ----------------------------------------------- ------- ----------- ------------------
A1    Copilot C1 compresses first-draft interview     SA1     End of W2   See R1 below
      synthesis per transcript by ~40% at a quality
      level requiring <20 min/transcript to repair.

A2    Copilot C2 compresses sizing-model cell-level   SA2     End of W3   See R2 below
      scaffolding by ~45%, with identity checks
      passing on first pass for ≥80% of nested
      formulas.

A3    Per-category verification policy adds           P       End of W2   See R3 below
      ~15 minutes per client-facing claim on average,
      with no category exceeding 25 minutes/claim.

A4    Copilot C1 first-draft deck narrative requires  P       End of W6   See R4 below
      <2 hours of rewriting per section at reviewer
      pass (section-level, not line-level).

A5    Regulatory citations in AI-drafted methodology  RS      End of W3   See R5 below
      prose fail Cat 4 verification at ≤15% rate.

A6    Tooling cost per week stays below EUR 1,000     Operator End of W4  See R6 below
      including metered API spend.

A7    Copilot C1 operator time (prompting + metering) Operator End of W2   See R7 below
      stays within 0.2 FTE; not drawing from other
      role budgets.
```

Each assumption has:

- A specific, falsifiable claim with a numeric threshold.
- A named owner who checks it.
- An explicit check date (not "we'll see").
- A reversion plan (below).

### 2.5 Reversion plans

```
R1 — IF A1 FAILS (C1 interview-synthesis compression <25% or repair >25 min/transcript)
     Within 48 hrs:
     • Associate W1 moves from 0.5 → 0.8 FTE for remaining weeks (+54 hrs over W3-W10).
     • Analyst W1 moves from 0.4 → 0.6 FTE for remaining weeks (+36 hrs).
     • C1 use on interview synthesis demoted from Tag A (AI-drafts-first) to Tag B
       (AI-reviews-after-human) for interviews 10-18.
     • Principal review pattern unchanged (hours already budgeted).
     • Incremental cost: ~€14k (within 2% of fee).
     Client conversation: none required. Internal re-staffing.

R2 — IF A2 FAILS (C2 compression <25% or identity-check pass <60%)
     Within 48 hrs:
     • Associate W2 moves from 0.7 → 0.9 FTE for W4-W10 (+56 hrs).
     • Analyst W2 data moves from 0.5 → 0.65 FTE (+27 hrs).
     • C2 demoted to Tag C (AI-not-used) for new scenario work; existing scaffolding
       retained with intensified identity-check pass.
     • Incremental cost: ~€15k.
     Client conversation: none required. Model shape unchanged.

R3 — IF A3 FAILS (per-category verification exceeds 25 min/claim on >1 category)
     Within 48 hrs:
     • Senior Assoc verification hours increase +0.05 FTE each.
     • Principal review hours increase +5 hrs/week for remaining weeks.
     • Regulatory specialist on-call days increase from 1/wk to 2/wk.
     • Incremental cost: ~€20k.
     Client conversation: none required. Scope unchanged.

R4 — IF A4 FAILS (C1 deck first-draft requires >4 hrs rewrite per section)
     Within 48 hrs:
     • Principal time on W3 increases by 20 hrs across W7-W9.
     • C1 use on deck narrative demoted to section-skeleton-only (Tag B).
     • Analyst W3 hours increase by 15 hrs for post-draft craft.
     • Incremental cost: ~€11k.
     Client conversation: none required.
     If also A1 has failed: see R-COMPOUND below.

R5 — IF A5 FAILS (Cat 4 regulatory-citation failure rate >25%)
     Within 48 hrs:
     • Regulatory specialist increases from 0.15 → 0.25 FTE for remaining weeks (+40 hrs).
     • All AI-drafted regulatory citations are reverted to a human-drafted mode;
       C1 role in the methodology appendix is downgraded to editorial, not source.
     • Principal signs a modified reviewer-of-record note stating that all Cat 4
       citations in the final artifact were human-drafted and specialist-reviewed.
     • Incremental cost: ~€13k.
     Client conversation: none required.

R6 — IF A6 FAILS (tooling cost >€1,500/wk sustained)
     Within 1 week:
     • Operator reviews prompt library for inefficient patterns.
     • Cap on exploratory prompting; prompts outside the versioned library
       require operator approval.
     • If still over after 1 week: escalate to Principal; option to reduce
       Tag-A tasks to Tag-B on lower-value work packages.

R7 — IF A7 FAILS (operator time >0.3 FTE)
     Within 1 week:
     • Operator role grows to 0.3 FTE formally; drawdown on Associate W2 margin
       (which has slack per task-level plan).
     • Flags whether the plan under-estimated prompt-engineering time for the
       engagement's actual complexity; feeds forward to next engagement's planning.

R-COMPOUND — IF A1 AND A4 BOTH FAIL
     The engagement is operating without the compression it priced on.
     Within 1 week:
     • Engagement Partner reviews the fee position with the client's
       Group Strategy Director. Options:
       (a) Hold scope, absorb margin compression (expected direct margin
           drops from 35% to ~15%; still above firm's engagement margin floor
           of 10%).
       (b) Re-scope W3 deck to recommendation-only (no methodology appendix
           in the ExCo artifact; appendix delivered separately post-ExCo).
       (c) Extend engagement by 2 weeks at pro-rated additional fee.
     • Partner's recommendation lands in writing by end of week 7 at latest.
     • R-COMPOUND is the only reversion that requires a client conversation.
```

Notes on the reversion plans:

- **Most reversions are internal re-staffing.** R1-R7 do not involve a client conversation. The firm absorbs the margin impact; the client sees an engagement that stayed on scope and on time. Only R-COMPOUND breaches that boundary, and it is written in advance so the Partner is not improvising under time pressure.
- **Each reversion has a numeric incremental cost.** The firm can see, before the engagement even starts, the worst-case margin at each failure mode. This matters for Exercise 03 (pricing defence): a plan whose reversion costs are not quantified is a plan whose risk is unknown.
- **Reversion plans are rehearsed, not improvised.** The 48-hour window is possible only because the plan exists in writing; without it, 48 hours after an assumption fails is spent writing the plan the firm should have had.

### 2.6 Margin-trajectory thresholds

```
MARGIN-TRAJECTORY EARLY-WARNING THRESHOLDS

Weekly running cost vs plan                Signal      Action
------------------------------------------ ----------- --------------------------
Running cost within ±3% of plan            Green       Continue; weekly review.
Running cost 3-7% over plan                Amber       Engagement manager runs
                                                       assumption check at next
                                                       owner's next check date.
                                                       Operator pulls token-spend
                                                       and task-tag diagnostics.
Running cost >7% over plan sustained 2 wks Red         Partner review. One or
                                                       more reversion plans
                                                       activated; AI-assumption
                                                       register re-baselined.
Running cost 5% under plan sustained       Watch       Likely the plan over-reserved
                                                       verification time or a
                                                       compressibe task compressed
                                                       more than assumed. Harvest
                                                       the saving at close, do
                                                       not promise it mid-flight.
```

### 2.7 Reconciliation to Exercise 01 pyramid

```
Pyramid total hours (AI-adjusted):           2,650 hrs
Task-level WBS (three workstreams):          338 hrs
Engagement-management overhead
  (principal and EP time across
  coordination, client management,
  internal reviews not in WBS):              Principal 200 hrs, EP 80 hrs,
                                              Operator 80 hrs, QP 30 hrs,
                                              Specialist 40 hrs
                                              = 430 hrs
Workstream-level role hours over 10 wks:     Senior Associates 820,
                                              Associates 540, Analysts 540
                                              = 1,900 hrs (above the WBS
                                              task-level numbers because
                                              role hours include inter-task
                                              overhead, meetings, and ad-hoc
                                              client support)
Reconciliation note: the task-level WBS sum is the floor; the role-level
pyramid in Exercise 01 includes engagement-management overhead and
inter-task slack. The reconciliation is intentional; a plan where the
task-level sum equals the role-level sum has no slack and will fail
on week three.
```

---

## Implementation

The learner implements the WBS and AI-leveraged burn plan for one specific engagement. Concretely:

1. **Decompose the WBS to task level (§2.1).** Workstream → work-package → task. Task duration is in hours, not days; the smallest task is ~1 hour and the largest is ~16-20 hours. Tasks that would exceed 20 hours are decomposed further so the AI-leverage tag has a chance of being right.
2. **Tag every task with four tags.** Copilot-use class (`A` AI-drafts-first, `B` AI-reviews-after-human, `C` AI-not-used, `D` AI-prohibited-for-this-task), compression estimate in hours (with sign), the named copilot (from the firm's approved list), and the human reviewer-of-record. A task with fewer than four tags is incomplete.
3. **Build the week-by-week hours burn plan (§2.2).** Planned hours per week per role, derived from the task-level plan and rolled up to totals. Each week sums to a weekly total; the running total shows % of plan by week.
4. **Build the week-by-week EUR burn plan (§2.3).** Hours × blended rate per role per week, plus AI-tooling cost (metered) and travel/logistics as visible lines. Weekly cost, running cost, and running cost as a % of fee.
5. **Write the AI-assumption register (§2.4).** Five to ten falsifiable assumptions with numeric thresholds. Each assumption has a specific claim, a named owner, a check date before week four, and a pointer to its reversion plan.
6. **Write a reversion plan per assumption (§2.5).** Each reversion has a 48-hour internal response posture, a specific re-staffing or scope move, a quantified incremental cost, and a flag for whether it requires a client conversation. At least one compound reversion (what happens when two assumptions fail together) must be present.
7. **Set numeric early-warning thresholds (§2.6).** Running cost ±3% green, 3-7% amber, >7% red sustained two weeks, and a watch band for under-run. Each band has a named action; thresholds without actions are decoration.
8. **Reconcile to the Exercise 01 pyramid (§2.7).** Task-level WBS total vs role-level pyramid total. The two do not need to match; the difference must be *named* as engagement-management overhead and inter-task slack. A reconciliation that forces the numbers to match has eliminated the slack.

A learner implementation is ready to run when the WBS is decomposed to task level in hours, every task carries all four tags, the compression column contains both positive and negative lines, at least one `D` (prohibited) task is present with rationale, the weekly burn plan shows hours *and* EUR with running cost %, the AI-assumption register has 5-10 falsifiable assumptions each with owner and check date, every assumption has a written reversion with 48-hour posture and a quantified cost, at least one compound reversion is present, at least one reversion identifies a scenario requiring a client conversation, the early-warning thresholds are numeric, and the reconciliation to the pyramid names its slack sources.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **WBS is decomposed to task level (hours, not days).** A WBS with task durations in days does not permit task-level leverage tagging.
2. **Every task has all four tags.** Copilot-use class, compression estimate, named copilot, reviewer-of-record. A task with fewer than four tags is incomplete.
3. **Compression estimates include negative values.** A task-level plan where no task has a positive (slower-with-AI) line is a plan that has not reckoned with verification burden.
4. **At least one `D`-class (prohibited) task is present.** If no task uses the prohibited tag, the learner has not thought about where the copilot must *not* run.
5. **Weekly burn plan maps every WBS task to a calendar week.** No task floats outside the 10-week window.
6. **Weekly burn plan shows hours *and* EUR.** Hours alone cannot tell the engagement whether it is still economically viable.
7. **Running cost % is shown by week.** Engagement managers need the running number to know whether they are green, amber, or red.
8. **AI-assumption register has 5-10 falsifiable assumptions.** Each assumption has a numeric threshold, owner, check date, and reversion pointer.
9. **Every assumption has a written reversion plan.** Reversion plans have a 48-hour internal response posture and a quantified incremental cost.
10. **At least one reversion is a *compound* reversion** (what happens when two assumptions fail together). The compound reversion is the one that acknowledges correlated failure.
11. **At least one reversion identifies a scenario requiring a client conversation.** Not every reversion is internal; the plan must know which ones breach the client-facing boundary.
12. **Early-warning thresholds are numeric** (±3% green, 3-7% amber, >7% red, or an explicit firm-chosen scheme).
13. **Reconciliation to the staffing pyramid is explicit.** The task-level sum and the role-level sum do not need to match, but their difference needs to be *named* (engagement-management overhead, inter-task slack).
14. **No unresolved `<!-- research-pending: ... -->` markers remain in the submission.**

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension. A pass is 20+/28 with no zero in dimensions 1, 2, 7, 8, 9, 10, or 11.

| # | Dimension | 0 = absent | 1 = shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **WBS decomposed to tasks in hours** | WBS in days or workstream-level | Partial decomposition | Every task in hours, ≤20 hrs each |
| 2 | **Tasks carry all four tags** | Tags missing | Tags partial | Every task: class, compression, copilot, reviewer |
| 3 | **Compression includes negatives** | All positive or zero | A single negative | Multiple negative lines tied to verification tasks |
| 4 | **At least one D-class task** | None | One, with weak rationale | One or more with specific prohibited-use rationale |
| 5 | **Weekly burn in hours per role** | Missing | Totals only | Role × week × hours table |
| 6 | **Weekly burn in EUR** | Missing | Total only | EUR per role per week + running cost |
| 7 | **Running cost %** | Missing | Final only | Weekly running % against fee |
| 8 | **AI-assumption register with falsifiable claims** | Missing or qualitative only | Numeric thresholds but no owners or dates | 5-10 assumptions, each with threshold, owner, date |
| 9 | **Written reversion plans** | Missing | 1-2 reversions | Every assumption has a reversion with 48-hr posture and cost |
| 10 | **Compound reversion** | Missing | Vague | Explicit scenario, action, cost, client-conversation flag |
| 11 | **At least one client-conversation reversion** | Missing | Mentioned without script | Written in advance; Partner action named |
| 12 | **Numeric early-warning thresholds** | Qualitative only | Numeric green/amber only | Full green/amber/red/watch with actions |
| 13 | **Reconciliation to pyramid** | Absent | One-line note | Table + commentary on slack sources |
| 14 | **No unresolved markers** | Multiple | One | Zero |

Score template:

```
WBS at task level                         /2
Four tags per task                        /2
Compression includes negatives            /2
At least one D-class task                 /2
Weekly burn in hours                      /2
Weekly burn in EUR                        /2
Running cost %                            /2
Falsifiable AI-assumption register        /2
Written reversion plans                   /2
Compound reversion                        /2
Client-conversation reversion identified  /2
Numeric early-warning thresholds          /2
Reconciliation to pyramid                 /2
No unresolved markers                     /2
                                        ────
Total                                   /28
```

---

## 5. Common mistakes

- **Applying a single AI-productivity multiplier across the whole engagement.** "Everything is 25% faster" is a plan that is wrong for every task and only accidentally right in aggregate. Task-level tagging is the correction: synthesis compresses, verification does not, client-facing coordination does not, data-room liaison does not.
- **Treating verification as background overhead.** Per-category verification is a *task* — specific minutes on named claims by named reviewers. A plan that bundles verification into "review time" has not planned verification at all and will blow margin in the final week.
- **Ignoring negative compression lines.** Some tasks are *slower* with AI because the copilot output needs repair. If the plan does not show any negative lines, the plan has not accounted for repair hours and will discover them during execution instead of before.
- **No `D` (prohibited) tasks.** If every task is tagged A, B, or C, the learner has not thought about where the copilot must not run. The prohibited tag is part of the discipline: data-room liaison, client-relationship conversations, judgement-call reviewer-of-record sign-off, and any task that requires reasoning about client-specific regulatory exposure.
- **Weekly burn plan in hours only.** Hours do not tell the engagement whether it is still economically viable. EUR running cost against fee is the signal the engagement manager runs the week against; without it, the first signal of trouble is late.
- **AI-assumption register with qualitative claims.** "The copilot will be useful" is not an assumption; it is a hope. Assumptions have numeric thresholds ("compresses by ~40% with <20 min/transcript repair"), owners, check dates, and reversion plans.
- **No reversion plans, or reversion plans without cost estimates.** The reversion plan's value is that it is pre-written and pre-costed. A plan that says "if the copilot does not work, we will re-staff" is not a plan.
- **Reversion plans that all require a client conversation.** Most reversions are internal re-staffing. A plan where every failure mode breaches the client-facing boundary has either over-promised in the SOW or over-staffed the copilot expectations in the plan.
- **No compound reversion.** Correlated failures are the dangerous ones. If A1 and A4 fail together — the copilot compresses neither synthesis nor deck narrative — the engagement is operating outside the margin it priced on. The compound reversion is the Partner's pre-rehearsed answer.
- **Running cost thresholds that are qualitative ("watch closely").** Engagement managers run the week against numbers, not adjectives. A threshold without a number is a threshold that will not fire in time.
- **Reconciliation to the pyramid that forces the numbers to match.** The task-level WBS sum will always be smaller than the pyramid sum because the pyramid includes engagement-management overhead and inter-task slack. The reconciliation names those sources; a plan that makes them equal has eliminated the slack and will fail.
- **Burning the under-run saving mid-engagement.** If a copilot over-compresses in weeks 1-3 (plan was conservative), the engagement manager's temptation is to claim the saving in week 4 by promising more scope. The reference reversion plan explicitly says: harvest at close, do not promise mid-flight. Mid-engagement savings routinely reverse out by week 8.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0).** The task-level leverage tags and the mid-engagement assumption checks instantiate `MANAGE-1.3` (responses to AI system risks are prioritized based on impact), `MANAGE-2.3` (mechanisms for AI system monitoring and response to risks are implemented), and `MEASURE-3.1` (approaches and metrics for AI risks are assessed and documented) at engagement scope. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** The verification task lines in the WBS and the reversion plans are the engagement-workflow compensating control for `ML09` (Output Integrity Attack). The plan budgets the human hours required to catch fabricated figures, misattributed quotes, and half-right regulatory citations, and names the reversion if those hours turn out to be insufficient. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** ATLAS documents LLM failure modes (hallucinated content, over-confident synthesis) as adversary-adjacent patterns. The reversion plans are the engagement-level mitigations when those failure modes manifest as mid-engagement surprises rather than anticipated risks. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- The firm's actual blended rate per role level (figures used in the burn plan are illustrative placeholders).
- The firm's actual engagement-margin floor (used in R-COMPOUND).
- The firm's token-cost rate (used in the AI tooling line).
- The engagement's actual deliverable list and sub-WBS beyond the three workstreams covered here.
- The names of the Partner, Principal, Senior Associates, Associates, Analysts, Operator, Quality Partner, and Regulatory Specialist (the engagement's actual team).

Chapter cross-references (from the learning repo):

- `mod-110/02` — the burn-plan and WBS concept this exercise instantiates.
- `mod-110/01` — the AI-adjusted pyramid (Exercise 01) that this plan reconciles against.
- `mod-108` — vendor selection and client-side AI policy underlying the approved-copilot posture.
- `mod-109/01` — the per-category verification policy that drives the verification-task lines.
- `mod-106/05` — the reviewer-of-record discipline referenced in every task's Tag 4.
- `mod-105/02` — the driver-tree P&L the W2 methodology appendix is built against.
