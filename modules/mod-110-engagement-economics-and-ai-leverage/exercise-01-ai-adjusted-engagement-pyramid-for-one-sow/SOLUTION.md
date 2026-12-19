# Exercise 01 — AI-Adjusted Engagement Pyramid for One SOW — Solution

> Reference solution for `mod-110-engagement-economics-and-ai-leverage/exercise-01-ai-adjusted-engagement-pyramid-for-one-sow`.
>
> This is a **design exercise with a runnable artifact**. The learner's deliverable is a staffing pyramid for one specific Statement of Work that explicitly reconciles (a) the classical pyramid a firm would have staffed pre-AI with (b) the AI-adjusted pyramid the engagement actually ships with, (c) the AI-copilot roles that absorbed the displaced hours, and (d) the review and supervision roles that got *heavier* because AI shifted the risk surface. Grade on whether a partner could approve the AI-adjusted pyramid in a staffing meeting without re-doing the math, and whether the review-supervision roles have been named rather than silently expanded.

---

## 1. Solution overview

A pre-AI engagement pyramid is a staffing shape. A post-AI pyramid is a staffing shape plus a disclosure about where the displaced work went and who carries the new risk. The common failure mode is to quietly shrink the base of the pyramid without naming what the AI copilots are doing, who reviews their output, and how the engagement's margin is actually earned. That failure mode has two downstream costs: the proposal gets priced as if the junior hours were real (margin inflation without defensibility) and the quality system gets staffed as if nothing had changed (risk inflation without visibility).

The AI-adjusted pyramid has five elements that make it well-formed:

1. **A pre-AI baseline pyramid.** The engagement's classical shape — partner, principal/engagement manager, senior associate, analyst — with hours per role per week for the full SOW duration. The baseline is not aspirational; it is what the firm would have staffed one AI-copilot generation ago on the same scope.
2. **An AI-adjusted pyramid.** The same role list, same SOW, but with hours re-allocated. Analyst and senior-associate hours typically compress; manager and principal hours typically hold or expand because supervision load goes up. Named named named: each role shows base hours, AI-adjusted hours, and the delta with sign and short reason.
3. **An explicit AI-copilot role card.** AI copilots are listed as named tooling entries (not as generic "AI assist") with per-task time budgets, estimated token spend, the human reviewer of record for each copilot's output, and the source-type requirement the copilot output must meet before it reaches a client artifact.
4. **A supervision and review overlay.** The pyramid shows where supervision load *rose* under AI assistance — because fabricated numbers, misattributed quotes, and plausible-but-wrong citations require more scrutiny, not less. The overlay is explicit; "we'll just review more" without hours is unstaffed risk.
5. **A margin and risk reconciliation.** Two short tables: (a) hours × blended rate × AI-tooling cost → engagement margin at list price and at the defensible floor; (b) the top three AI-specific failure modes the pyramid guards against, each with the supervisory role that catches them.

Five AI-specific economic realities the discipline targets:

- **Analyst hours compress unevenly.** Research synthesis, first-draft deck generation, boilerplate memo writing, and model-cell-population compress heavily. Client-facing interview scheduling, workshop logistics, data-room negotiation, and in-person observation do not compress at all. A pyramid that pretends uniform compression under-staffs the non-compressible work.
- **Senior review load grows.** A copilot-generated draft looks finished before it is verified; the reviewer reads polished prose that may carry fabricated figures. The seniors who carry the per-category verification policy ([[verification-policy]]) spend more minutes per deliverable, not fewer.
- **Principal time shifts from review to strategy.** With AI absorbing drafting, the principal spends less time on red-lining paragraphs and more time on client positioning, scope management, and the handful of judgement calls that cannot be delegated. A pyramid that cuts principal hours proportionally to analyst hours misreads this shift.
- **Tooling is a line-item, not overhead.** AI-copilot subscriptions and metered API costs are a visible, attributable engagement cost. Hiding them in "overhead" distorts margin, prevents the partner from defending pricing, and lets the firm over-commit copilot usage without an owner.
- **Supervision is not free risk absorption.** The firm carries the professional risk of fabricated client-facing claims whether or not its staffing pyramid acknowledges the review burden. Shifting hours from "do" to "verify" is a risk choice; failing to shift them is a riskier choice.

This solution carries the technique on a worked example — a staffing pyramid for the **Meridian Mutual Holdings** engagement (the Dublin-headquartered European mutual insurance group used across mod-108 and mod-109), a 10-week Group Transformation strategy engagement that produces interview synthesis decks, a quantitative sizing model, and a Group ExCo recommendation deck. The pyramid covers all three workstreams; the worked example shows the baseline and the AI-adjusted shape side-by-side with the supervisory overlay, tooling cost line, and a margin reconciliation.

The discipline instantiates **NIST AI RMF** `GOVERN-2.1` (roles and responsibilities for AI risk management are documented), `GOVERN-3.2` (human oversight at AI-assisted decision points), and `MANAGE-1.3` (responses to AI system risks are prioritized based on impact) at the engagement scale. It also implements an engagement-level control against **OWASP ML Top 10** `ML09` (Output Integrity Attack): the pyramid names the humans who catch fabricated copilot output before it reaches the client, and budgets their hours. **MITRE ATLAS** documents LLM hallucination and misattribution as adversary-adjacent failure modes; the supervisory overlay is the engagement-level mitigation.

---

## 2. Worked answer

### 2.1 SOW frame

```
SOW FRAME — MERIDIAN-GT-2026-01
SPONSOR
  Meridian Mutual Holdings, Group CFO office; delivery sponsor: Group
  Strategy Director.

OBJECTIVE
  Deliver a Group Transformation strategy recommendation to the
  Group ExCo by end of week 10, with three workstreams:
    W1 — Interview synthesis across 18 Group and country-level
         executives (Ireland, Germany, Spain, Netherlands, France).
    W2 — Quantitative sizing model: operating-model options A/B/C,
         bridge from FY2025 actuals to FY2028 target state.
    W3 — Group ExCo recommendation deck + methodology appendix.

DURATION
  10 weeks: 2026-01-05 → 2026-03-16.

PRICING MODE
  Fixed-fee: EUR 980,000 (inclusive of all travel and tooling).
  Firm retains the tooling-cost line separately for margin tracking.

AI POSTURE
  Approved copilots (per mod-108 vendor approval):
    - Firm-approved enterprise LLM (tenant-isolated, no training on
      client data) for research synthesis, first-draft deck writing,
      and memo generation.
    - Firm-approved code assistant for sizing-model cell-level
      scaffolding (read-only against desensitised data extracts).
  Prohibited uses: no copilot access to Meridian's data room; all
  client data is handled through firm-tenant tooling only.

QUALITY POSTURE
  Per-category verification policy (mod-109/01) applies.
  Reviewer-of-record discipline (mod-106/05) applies.
  Sign-off chain and provenance ledger (mod-109/04) applies.
```

The SOW frame fixes the scope of the pyramid. Without it, the pyramid is a staffing wish; with it, the pyramid can be defended line by line against the deliverable list.

### 2.2 Baseline (pre-AI) pyramid

The baseline is the pyramid the firm would have staffed one copilot generation ago on the same scope. It is not aspirational; it is the floor against which AI-adjusted hours are measured.

```
BASELINE PYRAMID — pre-AI equivalent staffing for MERIDIAN-GT-2026-01
Duration: 10 weeks

Role                               Headcount   Hrs/wk   Total hrs
--------------------------------- ----------- -------- -----------
Engagement Partner (EP)            0.2 FTE     8        80
Principal / Engagement Manager     1.0 FTE     45       450
Senior Associate — W1 interview    1.0 FTE     45       450
Senior Associate — W2 quant        1.0 FTE     45       450
Associate — W1 interview support   1.0 FTE     45       450
Associate — W2 model build         1.0 FTE     45       450
Analyst — W1 research              1.0 FTE     45       450
Analyst — W2 data extraction       1.0 FTE     45       450
Analyst — W3 deck production       1.0 FTE     45       450
                                                       ──────
Total                                                  3,680 hrs
Quality Partner (firm overhead)    0.05 FTE    2        20
Specialist — Regulatory            0.1 FTE     4        40
                                                       ──────
Firm-level support                                     60 hrs
                                                      ═══════
GRAND TOTAL                                           3,740 hrs
```

Notes on the baseline:

- The pyramid is "two senior associates, two associates, three analysts" below the principal — a classical 1:2:2:3 shape for a mid-complexity strategy engagement.
- Three analysts is not accidental: deck production, desk research, and data extraction are three distinct full-time jobs at this scope pre-AI.
- The Engagement Partner's 0.2 FTE is the classical "two half-days a week" partner overlay.
- Specialist time (regulatory) is scoped for Solvency II review questions that come up in the quantitative work.

### 2.3 AI-adjusted pyramid

The AI-adjusted pyramid uses the same role list and the same SOW. Hours shift; the shape changes; the shape change is defensible line by line.

```
AI-ADJUSTED PYRAMID — MERIDIAN-GT-2026-01
Duration: 10 weeks

Role                               Headcount   Hrs/wk   Total hrs   Δ vs base   Reason for delta
--------------------------------- ----------- -------- ----------- ----------- --------------------------------
Engagement Partner (EP)            0.2 FTE     8        80          0          Client positioning and ExCo
                                                                                 prep unchanged. Partner time is
                                                                                 not compressible by copilots.
Principal / Engagement Manager     1.0 FTE     50       500         +50        Review-of-record load rises;
                                                                                 per-category verification
                                                                                 (mod-109) runs through principal
                                                                                 on client-visible artifacts.
Senior Associate — W1 interview    1.0 FTE     40       400         −50        Interview scheduling and
                                                                                 logistics unchanged; synthesis
                                                                                 drafting compresses with copilot
                                                                                 assistance. Net −50.
Senior Associate — W2 quant        1.0 FTE     42       420         −30        Model-shape design unchanged;
                                                                                 cell-level scaffolding
                                                                                 compresses with code assistant.
                                                                                 Verification time rises.
Associate — W1 interview support   0.5 FTE     45       225         −225       Interview transcript cleanup,
                                                                                 coding, and synthesis compress
                                                                                 heavily under copilot assist.
                                                                                 Role halves, not eliminated —
                                                                                 live-interview note-taking still
                                                                                 required.
Associate — W2 model build         0.7 FTE     45       315         −135       Cell-population compresses;
                                                                                 methodology-appendix authoring
                                                                                 and comparability-note writing
                                                                                 (Cat 5 claims) do not.
Analyst — W1 research              0.4 FTE     45       180         −270       Desk research compresses most
                                                                                 heavily; what remains is
                                                                                 primary-source retrieval and
                                                                                 verification for figures the
                                                                                 copilot proposed.
Analyst — W2 data extraction       0.5 FTE     45       225         −225       Boilerplate extraction compresses;
                                                                                 client-data-room liaison and
                                                                                 schema reconciliation do not.
Analyst — W3 deck production       0.3 FTE     45       135         −315       First-draft deck generation
                                                                                 compresses heavily; chart-level
                                                                                 polish, methodology appendix
                                                                                 formatting, and provenance
                                                                                 footer discipline remain.
                                                                     ──────
Subtotal (engagement team)                                 2,480     −1,200
Quality Partner (firm overhead)    0.08 FTE    3         30         +10        Sampling across more AI-assisted
                                                                                 artifacts than one generation ago.
Specialist — Regulatory            0.15 FTE   6         60         +20        More regulatory citations survive
                                                                                 drafting under AI-assist;
                                                                                 specialist adjudicates the
                                                                                 ambiguous ones.
                                                                     ──────
Firm-level support                                        90        +30
                                                                    ═══════
TEAM GRAND TOTAL                                          2,570     −1,170

Role: AI-copilot operator (dedicated)   0.2 FTE    8     80         new        Named operator who runs copilot
                                                                                 prompts, logs token spend, and
                                                                                 maintains per-task prompt
                                                                                 library. Accountability for
                                                                                 copilot output lands here before
                                                                                 going to the reviewer-of-record.

                                                                    ═══════
GRAND TOTAL (incl. operator)                              2,650     −1,090
```

Notes on the AI-adjusted shape:

- **Analyst layer compresses, does not disappear.** Three analysts at 1.0 FTE become 1.2 FTE combined. The remaining analyst hours are the non-compressible parts of the three roles — not uniform cuts across them. An approach that drops the analyst layer entirely mis-reads which analyst work actually compresses.
- **Associate layer compresses meaningfully.** 2.0 FTE becomes 1.2 FTE. Associate-level work is the heaviest beneficiary of copilot assist (first-draft synthesis, cell-level scaffolding) and the compression is defensible.
- **Senior associate layer compresses modestly.** 2.0 FTE becomes 1.9 FTE. Senior associates still own the workstream craft, and their verification load partially offsets their drafting compression.
- **Principal time rises.** +50 hours. The review-of-record discipline runs through the principal on every client-visible artifact; the per-category verification policy consumes principal time that pre-AI was consumed by senior associates. This is the single most important line in the pyramid; a staffing proposal that *cuts* principal hours under AI assist has misread the risk shift.
- **Engagement Partner time unchanged.** The partner does not review deck drafts; the partner positions the engagement, reviews the recommendation, and carries the client-relationship weight. Copilots do not touch that role.
- **AI-copilot operator is a new, named role.** Not a tool line; a human role. A specific team member (a senior associate or associate) carries 0.2 FTE of explicit copilot-operator time, logs token spend, and keeps the prompt library versioned. Without a named operator, copilot use is diffuse, unmeasured, and uncontrolled.
- **Quality Partner and Specialist both tick up.** Both sample across more AI-assisted artifacts than one generation ago. Their incremental hours are small but non-zero; ignoring them is the classical quality-cost-shift error.

Net: 2,650 hours (AI-adjusted, including the operator role) vs. 3,740 hours (baseline). Headline compression of ~29%.

### 2.4 AI-copilot role cards

Each named copilot is a line item with a per-task time budget, estimated token spend, the human reviewer-of-record for its output, and the source-type requirement its output must meet before reaching a client artifact.

```
COPILOT ROLE CARD — C1
Name            Firm-approved enterprise LLM (research synthesis + drafting)
Tenant          Firm-isolated tenant; no training on Meridian data.
Workstream use  W1 interview synthesis drafts; W3 first-draft deck narrative;
                W2 methodology-appendix prose only (no numerical outputs).
Operator        Named AI-copilot operator (0.2 FTE engagement role).
Time budget     ~12 hrs/wk of active prompting across workstreams.
Token spend     Estimated 2.8M prompt + 0.9M completion tokens over 10 weeks;
                priced at firm's internal token-cost rate (tracked for margin).
Reviewer-of-record
                Principal for client-visible artifacts; senior associate for
                internal working papers.
Source rule     Per per-category verification policy (mod-109/01): every
                quantitative figure, direct quote, named-entity attribution,
                regulatory citation, methodology comparison, historical fact,
                forward-looking projection, and synthesis statement proposed by
                this copilot is treated as draft-only until a human has
                verified it against the required source type and logged the
                verification in the provenance ledger.
Failure mode guarded against
                ML09 (Output Integrity): fabricated numbers, misattributed
                quotes, half-right regulatory citations.

COPILOT ROLE CARD — C2
Name            Firm-approved code assistant (sizing-model cell scaffolding)
Tenant          Firm-isolated tenant; read-only against desensitised extracts
                staged in the firm's own data environment, not against
                Meridian's data room.
Workstream use  W2 sizing-model cell-level scaffolding only. Does not touch
                the methodology, the scenario definitions, or the write-up.
Operator        Senior Associate — W2 quant (as primary user; logs prompts).
Time budget     ~4 hrs/wk.
Token spend     Estimated 0.4M prompt + 0.2M completion tokens.
Reviewer-of-record
                Senior Associate — W2 quant (first review), Principal
                (second review on client-visible model outputs).
Source rule     Every proposed cell is treated as a draft; cell values are
                verified against the primary data source (Meridian pack or
                regulator publication) per Cat 1 rule.
Failure mode guarded against
                ML09 output-integrity failure in arithmetic; "confidently wrong
                arithmetic" in complex nested formulas.
```

Notes on the copilot role cards:

- Named named named. "Enterprise LLM" is not a role card; "firm-approved enterprise LLM, tenant-isolated, used for W1 interview synthesis drafts and W3 first-draft deck narrative with named reviewer-of-record" is.
- Token budgets are *estimates*, not caps. They give the firm a margin signal; actual metering lives in the firm's cost-tracking layer.
- Prohibited uses are explicit (no copilot access to Meridian's data room; no copilot in the methodology or scenario-definition layers of the sizing model). The absence of a prohibited-uses line is a staffing pyramid that does not know what its tools do.

### 2.5 Supervision and review overlay

```
SUPERVISION OVERLAY — where AI assist raised the review burden
                                                          Added hrs over
Supervisory activity                                    10 weeks (vs base)
----------------------------------------------------- ------------------
Principal review of W1 synthesis drafts                     +18
Principal review of W3 deck drafts (per-category)           +22
Senior Associate review of W2 cell scaffolding               +8
Quality Partner sampling over AI-assisted artifacts         +10
Regulatory specialist adjudication of citations              +8
AI-copilot operator reconciliation of token spend
  and prompt-library versioning                              +80
                                                     ────────
                                                            +146 hrs
```

Notes on the overlay:

- The overlay is a view onto the AI-adjusted pyramid, not a new column of hours. The +146 total is the explicit rise in supervision hours already reflected in the AI-adjusted role totals.
- Principal review time rises because polished-looking copilot drafts need *more* scrutiny per claim than hand-drafted analyst drafts, not less. The pyramid acknowledges this cost explicitly.
- The operator's 80-hour line is not "supervision of the copilot" in an anthropomorphic sense; it is the engagement discipline of running, metering, and versioning the tool.

### 2.6 Margin and risk reconciliation

```
MARGIN RECONCILIATION — MERIDIAN-GT-2026-01

                                 Hours    Blended rate    Cost (EUR)
                                                    (EUR/hr)
----------------------------------- ------- ----------------- ----------
Engagement team labour              2,570          195         501,150
AI-copilot operator overhead          80           170          13,600
Firm-level support (QP + Spec)        90           260          23,400
                                                           ──────────
Labour cost                                                   538,150

AI tooling cost (metered)                                       8,400
  — enterprise LLM token-cost (est.)                            7,000
  — code assistant token-cost (est.)                            1,400
Travel, logistics, printing                                    42,000
                                                           ──────────
Direct engagement cost                                         588,550

Fixed fee                                                     980,000
Direct engagement margin                                      391,450
Direct margin %                                                   40%

Comparable baseline (pre-AI equivalent)
  Labour cost at 3,740 hrs                                     729,300
  Tooling cost                                                   1,500
  Travel, logistics, printing                                   42,000
  Direct engagement cost (baseline)                            772,800
  Direct margin at same fixed fee                              207,200
  Direct margin %                                                 21%
```

Notes on the margin reconciliation:

- Direct engagement margin rises from 21% to 40% at the same fixed fee. That is the economic reality the firm must disclose — to itself, then selectively to the client — rather than hide inside overhead.
- Blended labour rate is the firm's internal benchmark; the numbers above are illustrative placeholders tied to the worked example, not a quoted firm rate. The learner supplies their own blended rate from firm data.
- AI tooling cost is a visible line. At scale it is small, but the discipline of visibility is non-negotiable; the moment it is hidden in overhead, it grows without an owner.
- Margin reconciliation drives [[pricing-defence]] (Exercise 03). The AI-adjusted pyramid is the economic basis for defending the fixed fee when the client inevitably asks "if AI is doing the work, why is the price the same?"

```
RISK RECONCILIATION — top three AI-specific failure modes

Failure mode                           Supervisory role catching it
-------------------------------------- ------------------------------
Fabricated quantitative figure         Principal (per-category Cat 1)
  reaches Group ExCo deck              + Senior Associate W2
Misattributed direct quote             Principal (per-category Cat 2)
  in W1 synthesis                      + speaker sign-off within 1 BD
Half-right regulatory citation         Regulatory Specialist
  (Solvency II Review article)         (per-category Cat 4)
```

### 2.7 One-page staffing summary

```
MERIDIAN-GT-2026-01 — AI-ADJUSTED STAFFING PYRAMID — one-page

           ┌──────────────────────────────┐
           │  Engagement Partner  0.2 FTE  │  80 hrs      Δ   0
           └──────────────────────────────┘
       ┌──────────────────────────────────────┐
       │     Principal / EM       1.0 FTE      │  500 hrs    Δ +50
       └──────────────────────────────────────┘
   ┌──────────────────────┐   ┌──────────────────────┐
   │ Senior Assoc W1  1.0  │   │ Senior Assoc W2  1.0 │  400+420  Δ −80
   └──────────────────────┘   └──────────────────────┘
   ┌──────────────┐   ┌──────────────┐
   │ Assoc W1 0.5  │   │ Assoc W2 0.7 │              225+315  Δ −360
   └──────────────┘   └──────────────┘
┌──────────┐  ┌──────────┐  ┌──────────┐
│ An W1 0.4 │  │ An W2 0.5 │  │ An W3 0.3 │          180+225+135  Δ −810
└──────────┘  └──────────┘  └──────────┘
   ┌──────────────────────────────────────┐
   │ AI-copilot operator   0.2 FTE          │  80 hrs    (new)
   └──────────────────────────────────────┘
     Firm-level: QP 0.08 FTE (30), Spec 0.15 FTE (60)    90 hrs    Δ +30

Total AI-adjusted hours (incl. operator): 2,650      Δ vs baseline: −1,090
Direct margin at fixed fee EUR 980,000:   40%        (baseline 21%)

Copilots: C1 (enterprise LLM) — reviewer: Principal; C2 (code assistant) —
reviewer: Senior Assoc W2 → Principal (second).

Supervisory roles explicit: Principal (per-category verification of all
client-visible artifacts), Senior Associates (workstream craft and cell
review), Regulatory Specialist (Cat 4 adjudication), Quality Partner
(sampling of AI-assisted artifacts), AI-copilot operator (metering,
prompt-library versioning).
```

This one page is what the partner approves in a staffing meeting. The underlying tables (§2.2–§2.6) are the working papers behind it.

---

## Implementation

The learner implements the AI-adjusted engagement pyramid for one specific SOW. Concretely:

1. **Fix the SOW frame (§2.1).** Sponsor, objective, workstreams, duration, pricing mode, AI posture, quality posture. The frame is the scope the pyramid will be defended against line by line; without it, the pyramid is a staffing wish.
2. **Build the baseline pre-AI pyramid (§2.2).** Role, headcount, hrs/wk, total hrs for each role in the classical pyramid shape the firm would have staffed one copilot generation ago. The baseline is the floor against which AI-adjusted hours are measured; it is not aspirational and not a straw.
3. **Build the AI-adjusted pyramid (§2.3).** Same role list, same SOW, hours re-allocated. Each role shows base hours, AI-adjusted hours, delta with sign, and a one-line reason distinguishing compressible work from non-compressible work. Principal and EP hours hold or rise; analyst and associate hours compress unevenly; the AI-copilot operator appears as a named human role.
4. **Write the AI-copilot role cards (§2.4).** One card per named copilot. Each card carries the copilot name, tenant isolation posture, workstream use, operator, time budget, token-spend estimate, reviewer-of-record, source rule, and the specific failure mode the copilot is guarded against. No "AI assist" placeholders.
5. **Draft the supervision overlay (§2.5).** Enumerate the review activities whose hours rose under AI assistance and the incremental hours each one carries over the engagement. The overlay is a view onto the AI-adjusted pyramid, not a new column of hours.
6. **Reconcile margin and risk (§2.6).** Two tables: hours × blended rate × AI-tooling cost → engagement margin at list and at the defensible floor, with AI-tooling as a visible line; and the top three AI-specific failure modes the pyramid guards against, each with the supervisory role catching them.
7. **Produce the one-page staffing summary (§2.7).** The page the partner approves in a staffing meeting: pyramid shape, delta, margin headline, copilots, supervisory roles. Standalone-readable.
8. **Reconcile the numbers.** Baseline total, AI-adjusted total, and delta sum consistently across every table. Any discrepancy fails the submission; a 10-hour gap means the author has lost track of a role.

A learner implementation is ready to adopt when the baseline and AI-adjusted pyramids are both present with per-role deltas, every delta is defended against compressible-vs-non-compressible work, Principal hours hold or rise, the AI-copilot operator is a named human role with FTE, every copilot has a complete role card, the supervisory overlay is explicit with hours, the margin reconciliation shows AI-adjusted vs baseline at the same fee with tooling as a visible line, the risk reconciliation names three failure modes with supervisory catchers, the one-page summary fits on one page and is partner-ready, and all numbers reconcile across tables.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **A baseline pre-AI pyramid is present and separately totalled.** Without the baseline there is nothing to compare against; the AI-adjusted shape cannot be defended.
2. **Every role in the baseline appears in the AI-adjusted pyramid with a delta.** A disappeared role must be explicitly deleted with a one-line reason.
3. **The delta for every role has a stated reason.** "Analyst 1 goes from 450 to 180" is not enough; the reason must distinguish compressible work (research synthesis, boilerplate drafting) from non-compressible work (primary-source retrieval, interview logistics).
4. **Principal hours do not drop proportionally to analyst hours.** The AI-adjusted pyramid shows principal hours holding or rising. A proportional cut signals the learner has not accounted for the review-of-record load shift.
5. **AI-copilot operator is a named human role.** Tools without a named human operator are an abdication of tool governance.
6. **At least one copilot role card per workstream.** Each card names the copilot, the tenant isolation posture, the workstream use, the time budget, the token-spend estimate, the reviewer-of-record, the source rule, and the failure mode guarded against.
7. **Supervisory overlay enumerates the review activities whose hours rose.** Principal review, senior associate review, quality partner sampling, specialist adjudication — all accounted for.
8. **Margin reconciliation compares AI-adjusted to baseline at the same fee.** The learner shows that compression translates to margin and that tooling cost is a visible line, not hidden in overhead.
9. **Risk reconciliation names the three top failure modes and the supervisory role catching each.** `ML09`-class fabrication, misattributed quotes, and regulatory half-citations are the AI-specific risks to name; a learner may substitute an engagement-specific third failure mode but may not omit the fabrication line.
10. **A one-page summary is present and standalone-readable.** The partner reads this in a staffing meeting; it must carry the pyramid, the delta, the margin headline, and the copilot and supervisory roles without the reader having to flip back.
11. **Numbers reconcile.** Baseline total, AI-adjusted total, and delta sum consistently across the baseline, adjusted, overlay, and reconciliation tables. A 10-hour discrepancy fails the submission.
12. **No unresolved `<!-- research-pending: ... -->` markers remain in the submission.**

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 18+/26 with no zero in dimensions 1, 2, 4, 6, 8, or 9.

| # | Dimension | 0 = absent | 1 = shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Baseline pyramid present** | No baseline | Baseline present but missing a role layer | Full baseline with role, headcount, hrs/wk, total hrs |
| 2 | **AI-adjusted pyramid with per-role delta** | No deltas | Deltas present without reasons | Every delta has sign, magnitude, and a reason tied to compressible vs non-compressible work |
| 3 | **Compressible vs non-compressible distinction** | Uniform cuts | Partial distinction | Analyst layer compresses unevenly across tasks with a stated rationale |
| 4 | **Principal hours hold or rise** | Principal hours drop proportionally | Principal hours flat with no reason | Principal hours up, tied to per-category review and reviewer-of-record discipline |
| 5 | **Engagement Partner hours unchanged** | EP hours cut | EP hours cut with weak reason | EP hours unchanged with reason tied to client-positioning work |
| 6 | **AI-copilot operator is a named human role** | No operator | Operator mentioned without FTE | Named role, FTE, hours, and accountability lines explicit |
| 7 | **Copilot role cards complete** | No cards | Cards present but missing fields | Every card has name, tenant, use, operator, time, tokens, reviewer, source rule, failure-mode |
| 8 | **Supervisory overlay** | Absent | Lists activities without hours | Activities + incremental hours + why each rose |
| 9 | **Margin reconciliation** | Absent | Shows AI-adjusted cost only | AI-adjusted vs baseline at same fee, with tooling as a visible line |
| 10 | **Risk reconciliation names three failure modes + supervisory catcher** | Absent | 1–2 failure modes | Three failure modes each with named supervisory role |
| 11 | **One-page summary is partner-ready** | No summary | Summary that fails to carry the headline numbers | One page with pyramid, delta, margin, copilots, supervisors |
| 12 | **Numbers reconcile across tables** | Multiple discrepancies | One discrepancy | All tables tie |
| 13 | **No unresolved markers at submission** | Multiple markers | One marker | Zero markers |

Score template:

```
Baseline pyramid present              /2
AI-adjusted pyramid with delta        /2
Compressible vs non-compressible      /2
Principal hours hold or rise          /2
EP hours unchanged                    /2
AI-copilot operator named human       /2
Copilot role cards complete           /2
Supervisory overlay                   /2
Margin reconciliation                 /2
Risk reconciliation                   /2
One-page partner-ready summary        /2
Numbers reconcile                     /2
No unresolved markers                 /2
                                    ────
Total                               /26
```

---

## 5. Common mistakes

- **Cutting the analyst layer uniformly.** Three analysts at 1.0 FTE do not compress into "0.3 FTE of analyst time". Research synthesis compresses heavily; interview logistics and data-room liaison do not. Uniform cuts produce a pyramid that under-staffs the non-compressible work and fails in week three.
- **Dropping the analyst layer entirely.** Analysts become more valuable, not less, under AI assist: they are the humans who verify that the copilot-proposed figures match primary sources. A pyramid with zero analysts is a pyramid whose Principal is doing hours of per-category verification the Principal should be reviewing, not performing.
- **Cutting Principal hours in proportion to analyst hours.** The common accounting error. Principal hours go *up* under AI assist because review-of-record load shifts upward from the senior-associate layer. A staffing proposal that cuts principal hours signals that the author does not understand how review authority shifts.
- **Treating AI copilots as tooling, not as role cards.** "Enterprise LLM subscription" is a cost line; it is not a named role in the engagement. A role card names the copilot, its tenant posture, its time budget, its operator, its reviewer-of-record, and the failure mode it guards against. Without the role card, copilot use is diffuse and unmeasured.
- **Omitting the AI-copilot operator.** Without a named human operator, copilot use spreads across the team without accountability. Token spend goes unmeasured, prompt quality drifts, and no one owns the tool's output when the client asks "who wrote this paragraph".
- **Hiding tooling cost in overhead.** Token cost is a small line at engagement scale, but hidden costs grow without an owner. The margin reconciliation must show the tooling cost as a visible line; otherwise the firm cannot price defensibly in Exercise 03.
- **Ignoring the review-burden shift.** Saying "we'll just review more" without hours is unstaffed risk. The supervisory overlay (§2.5) makes the review-burden shift explicit; its absence is a pyramid that quietly transfers risk from the firm's quality system to the Principal's weekends.
- **Claiming uniform ~50% compression.** Mid-complexity strategy engagements of this shape compress ~25-35% on *team hours*, not 50%. Headline compression numbers above ~40% in a worked example signal the author has over-compressed non-compressible roles (EP, Specialist) or dropped supervisory load. The number the learner lands on is defensible if and only if every delta is defended per-role.
- **Treating the pre-AI baseline as straw.** The baseline is the shape the firm would actually have staffed one generation ago on the same scope. A baseline that is obviously too heavy (to make AI savings look bigger) is dishonest and undermines the pricing defence that follows.
- **Treating the AI-adjusted pyramid as a one-off estimate.** The pyramid is a living artifact across the 10 weeks. Actual hours by week are logged against the plan; variances are the signal that the AI assumptions are holding or breaking. A pyramid never revisited is a pyramid that cannot earn its planned margin.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0).** The AI-adjusted pyramid instantiates `GOVERN-2.1` (roles and responsibilities for AI risk management are documented — the copilot role cards and the AI-copilot operator role), `GOVERN-3.2` (human oversight at AI-assisted decision points — the reviewer-of-record discipline carried through to each copilot), and `MANAGE-1.3` (responses to AI system risks are prioritized based on impact — the risk reconciliation names the three failure modes and the supervisory role catching each). <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** The supervisory overlay is the engagement-workflow compensating control for `ML09` (Output Integrity Attack): fabricated figures, misattributed quotes, and half-right regulatory citations are the consulting-workflow equivalent of an output-integrity failure. The AI-adjusted pyramid budgets the human hours required to catch them. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** ATLAS catalogues LLM failure modes (hallucinated content, misattribution, over-confident synthesis) as adversary-adjacent patterns. The pyramid's supervisory overlay and copilot role cards are the engagement-level mitigations against those failure modes in a consulting context. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- The firm's actual blended labour rate per role level.
- The firm's actual token-cost rate and approved copilot list.
- The engagement's actual deliverable surface — which decks, models, and memos are in scope for the pyramid.
- The names of the Principal, Senior Associates, Associates, Analysts, AI-copilot operator, Quality Partner, and Regulatory Specialist who will carry the roles.

Chapter cross-references (from the learning repo):

- `mod-110/01` — the AI-adjusted pyramid concept this exercise instantiates.
- `mod-108` — vendor-selection and client-side AI policy that underpins the copilot approval posture in §2.1.
- `mod-109/01` — the per-category verification policy that drives the Principal review-hour uplift.
- `mod-106/05` — the reviewer-of-record discipline that the pyramid relies on at the shipping gate.
