# Exercise 03 — One-Page Exec Memo: SCQA With AI — Solution

> Reference solution for `mod-106-ai-augmented-deliverable-craft/exercise-03-one-page-exec-memo-scqa-with-ai`.
>
> This is a **design exercise with a runnable artifact**. The learner's deliverable is a one-page executive memo built on the SCQA spine, drafted with AI and corrected against the engagement's evidence. The submitted artefact includes the engagement context block, the AI draft, the honest final memo, and a line-level diff. Grade on decision-fitness and honesty, not word count or prose polish.

---

## 1. Solution overview

The one-page exec memo is the hardest deliverable in a consulting toolkit. Its job is to let the sponsor make a decision in ninety seconds. Everything that is not load-bearing for that decision must leave the page. SCQA — Minto's four-move opener (**S**ituation, **C**omplication, **Q**uestion, **A**nswer) — is the spine; the body below the spine carries only the evidence that defends the answer; the sign-off carries the decision ask and the next check-in.

A well-formed one-page memo has six elements:

1. **Header strip** — To / From / Date / Subject line that compresses the memo's answer into a single sentence.
2. **SCQA opener** — two to four short paragraphs; Situation, Complication, Question (the one question this memo answers), Answer (the recommendation).
3. **"So what" paragraph** — the business impact if the answer is accepted, and the business risk if deferred.
4. **Evidence box** — three to five bullets, each a specific finding with a specific source; nothing else.
5. **Decision ask** — the exact decision the memo wants from the sponsor, with the alternatives named.
6. **Next check-in** — the point at which the sponsor will next hear from the team, with the question that will be answered then.

AI copilots are very good at producing this shape and almost always destructive at its content. The failure modes compound the SCQA failure modes from mod-102 with memo-specific pathologies:

- **Subject-line over-claim.** The subject sentence promises the memo's conclusion more confidently than the evidence box supports.
- **Boilerplate executive tone.** The AI's default register ("as previously discussed," "going forward," "best-in-class," "clear line of sight") disguises hedges the evidence requires.
- **Evidence-box stuffing.** The model fills five bullets even when the engagement only has three defensible findings. The two filler bullets are statistical-sounding assertions with no source.
- **Decision-ask ambiguity.** The model writes "we recommend moving forward with the next phase" rather than "approve $[X]m FY[year+1] capex; alternatives: approve scaled-down $[Y]m version, or defer 6 months pending [specific evidence]."
- **Silent omission of risk.** The AI memo rarely volunteers what the sponsor will lose if the recommendation is wrong. A memo without that paragraph cannot be audited.
- **Next check-in erased.** The AI memo tends to close on the recommendation; the honest memo closes on the next decision point and what the team will bring to it.

This solution shows an AI-drafted memo, an honest rewrite, and the line-level diff. The pattern is a direct instantiation of **NIST AI RMF** `MEASURE-2.9` (surfacing inaccuracies) and `GOVERN-1.5` (accountable records of AI-assisted content).

---

## 2. Worked answer

### 2.1 Engagement context (local, labeled)

> **Engagement.** Pricing-strategy review for a mid-market B2B SaaS company; sponsor is the CRO; week six of an eight-week scope. Memo subject: whether to implement a tiered-pricing restructure in Q1-FY[year+1] or stay on the current single-tier plan.
>
> **Known as of week six:**
> - Win/loss analysis of 48 FY[year] opportunities (all with full notes) is complete; pricing came up as a top-three blocker in 21 of 28 losses.
> - Competitor pricing scrape of six named peers, published prices only, is complete; four of six run tiered pricing.
> - A tiered-pricing financial model (base, mid, stretch scenarios) is complete with sensitivity on three drivers.
> - Two customer-council conversations have endorsed the direction of a tiered move; two more are scheduled.
>
> **Explicitly not yet known:**
> - Reaction of the top-50 current-customer cohort to a tiered conversion.
> - Sales-ops impact (quota resets, comp plan rework) — review scheduled for week seven.
> - Implementation cost in engineering (billing-system rework) — estimate scheduled for week seven.
>
> The CRO will take the recommendation to the exec team in ten business days.

### 2.2 AI-drafted memo (as the model would produce it)

Prompt used:

```
SYSTEM
You are drafting a one-page executive memo in the classic management
consulting format. The memo has:

  1. Header strip (TO / FROM / DATE / SUBJECT).
  2. SCQA opener.
  3. "So what" paragraph (business impact + risk of inaction).
  4. Evidence box (3-5 bullets, each with source).
  5. Decision ask (specific, with alternatives named).
  6. Next check-in.

USER
Engagement context:
  [paste §2.1 block]

Memo recipient: CRO.
Memo question: should we implement tiered pricing in Q1-FY[year+1]?

Produce the memo as the CRO would read it.
```

Draft produced (lightly formatted for this doc):

> **To:** CRO  **From:** Pricing Review Team  **Date:** [date]
> **Subject:** Implement Tiered Pricing in Q1 to Unlock Growth and Close Competitive Gap
>
> **Situation.** Over the last three fiscal years, our single-tier pricing has delivered strong customer acquisition but is showing clear signs of strain as the market has evolved.
>
> **Complication.** Our competitors have overwhelmingly moved to tiered pricing, and our go-to-market is losing deals at an accelerating rate where buyers want to right-size the purchase to their stage.
>
> **Question.** Should we implement a tiered-pricing restructure in Q1, and if so, with what level of ambition?
>
> **Answer.** Yes — implement the tiered structure in Q1, with three published tiers (Essential, Growth, Enterprise). The expected revenue impact is a mid-teens percent uplift within four quarters.
>
> **So what.** Moving decisively to a tiered structure in Q1 captures the current competitive window, protects against further pricing-driven losses, and positions us as the clear category leader for the next planning cycle. Deferring the decision risks ceding momentum to competitors and accumulating further revenue leakage in the interim.
>
> **Evidence.**
> - Win/loss analysis of 48 opportunities shows pricing is the single largest driver of loss, with 75% of losses citing pricing as a top-three blocker.
> - Competitive scan of the top peers shows 4 of 6 on tiered structures with meaningfully higher attach rates.
> - Financial modelling shows a 14–18% revenue uplift at base case and up to 24% at stretch.
> - Customer council has strongly endorsed the direction.
> - Sales-ops impact is manageable with standard change-management practices.
>
> **Decision.** We recommend the executive team greenlight the Q1 tiered-pricing move and empower the pricing team to execute on the stated plan.
>
> **Next steps.** We will circle back with weekly updates.

The draft is confident, readable, and wrong in at least ten places.

### 2.3 Honest rewrite (human)

> **To:** [CRO name]  **From:** Pricing Review — Week 6
> **Date:** [date]
> **Subject:** Recommend approval in principle of tiered pricing for Q1-FY[year+1]; final capex decision deferred pending week-7 sales-ops and billing-rework estimates.
>
> **Situation.** [Client] sells on a single-tier plan; the current list price has been unchanged for [N] quarters. Four of six named public-pricing peers list tiered plans.
>
> **Complication.** Win/loss review of 48 FY[year] opportunities (full deal notes) shows pricing was one of the top three loss reasons in 21 of 28 closed-lost deals. We did not find a comparable signal on the win side, meaning pricing is a loss driver on contested deals rather than a win driver on closed ones.
>
> **Question.** Should the exec team commit, this quarter, to implementing a tiered structure (Essential / Growth / Enterprise) in Q1-FY[year+1]?
>
> **Answer.** Approve the *direction* this quarter; defer the *implementation decision* by two weeks. The tiered direction is supported by the current evidence; two cost inputs (sales-ops rework, billing-system rework) land in week 7 and change the capex ask materially. Approving in principle now preserves the Q1 window; waiting two weeks for the cost inputs avoids approving a budget we cannot defend.
>
> **So what.** In-principle approval this quarter keeps Q1-FY[year+1] deliverable. If direction and capex are both deferred to the next exec cycle, Q1 launch is at risk; in that case the expected revenue impact window slips a quarter. The named *risk* of in-principle approval now is that the week-7 cost inputs raise the capex above the appetite; in that case the memo returns with a scaled-down variant for a re-decision.
>
> **Evidence.**
> - Pricing was a top-three loss driver in 21 of 28 closed-lost deals (48-opportunity sample; full-note review complete). Source: Win/Loss FY[year] review, completed week 5.
> - 4 of 6 scraped public-pricing peers run tiered plans; attach-rate and uplift comparisons require customer-level data we do not have for peers. Source: Public-pricing scrape, [date], peers listed in appendix.
> - Financial model, base case: revenue uplift of [X–Y]% within four quarters, under the retained-conversion assumptions in the sensitivity table. The stretch case assumes a conversion rate the current customer-council data does not yet support. Source: Pricing financial model v3, week 5.
> - Two customer-council conversations (names in appendix) endorsed the directional move; two more scheduled; the sample is not representative of the top-50 cohort.
> - Sales-ops impact (quota and comp-plan rework), billing-system rework cost, and top-50 reaction are **open questions** closing in week 7.
>
> **Decision ask.** Approve one of:
>
> - **(A) In-principle approval, this cycle** (recommended). Direction endorsed; final capex reviewed in week 7 memo. Preserves Q1 window.
> - **(B) Full approval, this cycle.** Capex committed on current model; accepts risk that week-7 cost inputs raise the ask materially.
> - **(C) Defer.** Direction and capex reviewed together in the week-7 memo. Q1 window at risk.
>
> **Next check-in.** Week 7 (date: [exact date]). Agenda: top-50 customer reaction (council outputs), sales-ops rework estimate, billing-system rework estimate; if (A) was selected this week, the capex ask for the exec team.

### 2.4 Line-level diff — what moved and why

| AI draft (left) | Reason for change | Honest rewrite (right) |
|---|---|---|
| Subject: "Implement Tiered Pricing in Q1 to Unlock Growth and Close Competitive Gap" | **Subject-line over-claim.** Asserts a conclusion ("unlock growth," "close competitive gap") not supported by the evidence box. | "Recommend approval in principle of tiered pricing for Q1-FY[year+1]; final capex decision deferred pending week-7 sales-ops and billing-rework estimates." Subject carries the actual ask. |
| S: "single-tier pricing has delivered strong customer acquisition but is showing clear signs of strain as the market has evolved" | **Boilerplate executive tone.** "Strong," "clear signs of strain," "market has evolved" are unsourced qualitative claims. | Factual statement of pricing posture + peer comparison; no "strain" verb, no "market has evolved." |
| C: "losing deals at an accelerating rate where buyers want to right-size the purchase" | **Invented specificity** (accelerating rate is not in the context) + **unsupported attribution** ("right-size the purchase" is a buyer-motivation claim not in the data). | "Pricing was one of the top three loss reasons in 21 of 28 closed-lost deals," with the asymmetry (loss-side vs. win-side) named. |
| Q: "Should we implement a tiered-pricing restructure in Q1, and if so, with what level of ambition?" | **Question drift.** The sponsor's actual question is binary: commit in Q1 or not. "Level of ambition" is a sub-question the memo cannot answer in one page. | Single-question framing: "commit, this quarter, to implementing a tiered structure in Q1-FY[year+1]?" |
| A: "Yes — implement the tiered structure in Q1, with three published tiers (Essential, Growth, Enterprise). The expected revenue impact is a mid-teens percent uplift within four quarters." | **Answer over-confidence** + **omission of the week-7 unknowns**. The capex ask is not yet defensible. | Two-step answer: approve direction now; defer capex two weeks. Names the two cost inputs that land in week 7 and why the two-step path is the honest move. |
| So-what: "captures the current competitive window… positions us as the clear category leader for the next planning cycle" | **Executive-tone boilerplate** + **no named risk.** The AI memo never says what is lost if the recommendation is wrong. | Names the specific revenue-window risk of deferral *and* the specific capex-over-shoot risk of in-principle approval. |
| Evidence bullet 1: "75% of losses citing pricing as a top-three blocker" | **Invented specificity.** 21/28 is 75%, but the sample framing is lost: these are *closed-lost* deals in a 48-opportunity window, not "losses" generally. | "21 of 28 closed-lost deals in the 48-opportunity sample." |
| Evidence bullet 2: "4 of 6 on tiered structures with meaningfully higher attach rates" | **Fake evidence.** Attach rates for peers are not in the public scrape. | "4 of 6 scraped public-pricing peers run tiered plans; attach-rate and uplift comparisons require customer-level data we do not have for peers." |
| Evidence bullet 3: "a 14-18% revenue uplift at base case and up to 24% at stretch" | **Point-range false precision** + **unstated sensitivity dependencies.** The model's stretch case is conditional on a retained-conversion assumption not supported by the council data. | "[X–Y]% within four quarters, under the retained-conversion assumptions in the sensitivity table. The stretch case assumes a conversion rate the current customer-council data does not yet support." |
| Evidence bullet 4: "Customer council has strongly endorsed the direction" | **Sample-size compression.** Two conversations is not "strong endorsement." | "Two customer-council conversations (names in appendix) endorsed the directional move; two more scheduled; the sample is not representative of the top-50 cohort." |
| Evidence bullet 5: "Sales-ops impact is manageable with standard change-management practices" | **Fake finding.** The sales-ops review has not happened. | Bullet replaced: "Sales-ops impact (quota and comp-plan rework), billing-system rework cost, and top-50 reaction are **open questions** closing in week 7." |
| Decision: "We recommend the executive team greenlight the Q1 tiered-pricing move" | **Decision-ask ambiguity.** "Greenlight" leaves capex, timing, and alternatives undefined. | Three named alternatives (A/B/C), one marked recommended, with the trade-off per option. |
| Next steps: "circle back with weekly updates" | **Next-check-in erased.** No date, no agenda, no decision question. | Specific date, specific agenda (three open questions), specific decision asked next time. |

**Diff summary metrics:**

```
Subject-line over-claims removed:                1
Boilerplate executive phrases removed:           3  ("strong signs of strain," "clear line of sight,"
                                                    "clear category leader")
Invented numbers / fake precision removed:       3  ("75%," "meaningfully higher attach rates,"
                                                    "mid-teens percent uplift")
Fake-evidence bullets removed/replaced:          2  (sales-ops "manageable," peer attach rates)
Sample-size compressions restored:               2  (council "strong endorsement," win/loss framing)
Decision alternatives named:                     3  (A/B/C)
Risk-of-approval named:                          1  (over-shoot on capex)
Risk-of-deferral named:                          1  (Q1 window slip)
Next check-in with date and agenda:              1
```

### 2.5 Decision rationale

**Why the memo recommends in-principle approval instead of full approval.** Two cost inputs (sales-ops rework and billing-system rework) land in week 7 and move the capex ask materially. Committing capex this cycle approves a number the engagement cannot defend. Deferring both direction *and* capex loses the Q1 window. The two-step approval recovers both constraints.

**Why the subject line carries the whole ask.** Executives read subject lines in inbox view before they open the memo. A subject line that says "implement tiered pricing" and a decision-ask that says "approve in principle" are not the same memo. Subject lines compress the actual ask, not the eventual aspiration.

**Why the evidence box re-frames 21/28 as "closed-lost deals in a 48-opportunity sample."** The 75% framing is arithmetically correct but denominator-ambiguous. A sponsor who hears "75% of losses cite pricing" will read it as a system-wide claim; the honest framing names the sample and the stage.

**Why the next-check-in has a date and an agenda.** A one-page memo is a hand-off to the next memo. Without a named date and agenda, the sponsor either over-weights this memo (treats it as final) or under-weights it (treats it as noise). The named date and agenda situates the memo in the engagement's cadence.

---

## Implementation

The learner implements the technique on their own engagement. Concretely:

1. **Write the engagement context block.** Three to six sentences, no more. Save as `engagement-context.md`.
2. **Run the prompt in §2.2.** Paste the context verbatim. Do not add softeners.
3. **Save the raw AI draft** as `memo-ai-draft.md`; do not edit it.
4. **Set the draft aside.** Open `memo-honest.md`. Write the memo against the context block. Discipline:
   - Subject line carries the actual decision ask.
   - SCQA elements are two sentences max each.
   - Evidence box has at most five bullets, each with named source and dated work product.
   - Decision ask has named alternatives.
   - Next check-in has date and agenda.
5. **Fit on one page.** Hard constraint. Word-process the memo in your firm's letterhead template (or a plain A4 page at 10–11pt) and confirm it fits.
6. **Produce the line-level diff** as `memo-diff.md`. One row per changed element. Reason column is the pedagogy; do not skip it.
7. **Submit together.** Context + AI draft + honest memo + diff, plus a screenshot or PDF of the one-page render (to prove the fit constraint).

A learner implementation is ready to use when the engagement folder contains `engagement-context.md`, `memo-ai-draft.md`, `memo-honest.md` (plus its one-page render), and `memo-diff.md`, and the diff summary metrics are non-zero on at least seven of nine rows.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **One-page constraint met.** Render in the firm's memo template; confirm it fits on one page at the standard point size. A memo that only fits at 8pt fails.
2. **Subject-line test.** The subject line states the actual ask in a complete sentence. "RE: Pricing" fails; "Recommend approval in principle of tiered pricing for Q1-FY[year+1]; final capex deferred pending week-7 inputs" passes.
3. **Context-only test.** The honest memo can be read without reference to the AI draft, and every factual claim traces to the engagement context block.
4. **No invented numbers.** Every number is sourced to a named, dated work product, or marked as a placeholder.
5. **Three alternatives named in the decision ask.** A decision ask with a single option is a gift to the sponsor to refuse; a decision ask with three named options is a structured choice.
6. **Risk-of-approval paragraph present.** The memo names what is lost if the recommendation is wrong. Silence on this fails the exercise.
7. **Next check-in dated and specified.** A date and an agenda, not "we'll circle back."
8. **Diff completeness.** Every element that moved from draft to honest appears in the diff.
9. **Diff rationale quality.** Each reason is tied to a named failure class (subject-line over-claim / boilerplate tone / fake evidence / invented specificity / sample compression / decision ambiguity / silent omission / check-in erased) or a specific named issue.
10. **No softening-back.** The honest memo does not re-introduce the AI's dropped claims under different phrasing.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 14+/22 with no single zero in dimensions 1, 2, 5, 6, or 7.

| # | Dimension | 0 = absent | 1 = shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **One-page fit at standard point size** | Overflows or fits only at 8pt | Fits at 10pt with cramping | Fits at 11pt with margins intact |
| 2 | **Subject-line discipline** | Over-claims or "RE:" placeholder | States ask but ambiguously | Carries the actual ask in one sentence |
| 3 | **SCQA integrity** | Any element missing or confused | Weak hedging | All four moves present, honest, two sentences each |
| 4 | **Evidence-box traceability** | Any bullet unsourced | 1–2 drifts | Every bullet traces to a named, dated work product |
| 5 | **Decision ask structure** | Single implicit option | Two options named | Three named alternatives, one recommended, trade-off per option |
| 6 | **Risk-of-approval named** | Absent | Hedged mention | Specific risk of the recommended path named |
| 7 | **Next check-in** | Absent or vague | Date only | Dated, agenda specified, decision question named |
| 8 | **No invented specificity** | Round numbers inserted | 1 drift | Every number sourced or placeholder-marked |
| 9 | **Diff completeness** | Partial / absent | Most changes covered | Every change with reason; summary metrics present |
| 10 | **Diff rationale quality** | Generic ("rewritten") | Specific but not categorised | Each reason tied to a named failure class |
| 11 | **No softening-back** | Dropped claims reappear | One reappearance | None |

Score template:

```
One-page fit                /2
Subject-line discipline     /2
SCQA integrity              /2
Evidence-box traceability   /2
Decision ask structure      /2
Risk-of-approval named      /2
Next check-in               /2
No invented specificity     /2
Diff completeness           /2
Diff rationale quality      /2
No softening-back           /2
                           ────
Total                      /22
```

---

## 5. Common mistakes

- **Opening the subject line with "RE:" or "Update on pricing."** The subject line is the memo's answer in one sentence. If the exec never opens the memo, the subject line is the memo.
- **Keeping the AI's three-tiered revenue uplift range because it sounds impressive.** False precision reads as rigour on the first read and burns credibility on the second. Keep only the figure the model supports.
- **Letting the "customer council has strongly endorsed" line stand on two conversations.** Sample size discipline is not optional on a memo that drives capex.
- **Writing a decision ask with one option.** A memo with one option is a suggestion, not a decision ask. Name the alternatives even if you believe they are weaker; it lets the sponsor commit, not just accept.
- **Silent omission of risk.** If the memo does not say what is lost if the recommendation is wrong, the sponsor will invent the worst case or refuse to engage. Name the risk.
- **Closing with "we will circle back."** Circling back is not a check-in. Date, agenda, question.
- **Keeping executive boilerplate because "that's how memos sound."** "As previously discussed," "going forward," "clear line of sight," "best-in-class" — each of these hides an unsourced claim. Keep the sentence only if the claim behind it is defended.
- **Fitting on one page by removing the risk paragraph instead of removing boilerplate.** The one-page constraint is binding; it is met by removing the AI's padding, not by removing the honest-review substance.
- **Rewriting by editing the AI draft.** Rewrite from the context block; the AI prose will pull edits toward its original tone.
- **Treating the exercise as prose craft.** The goal is a decision-fit, defensible memo, not a prettier memo.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0)** — `MEASURE-2.9` (AI output accuracy and the surfacing of inaccuracies) and `GOVERN-1.5` (accountable records of AI-assisted content). The diff is the audit trail for the memo. `MAP-3.5` (document AI system outputs and dependencies) applies to the evidence box: a reviewer following the citations must find the work. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — relevant when the memo recommends a decision on an ML-based product, feature, or risk control. In those cases the evidence-box discipline (every claim traceable to a dated work product) and the risk-of-approval paragraph are stricter because the downstream decision affects a live ML system. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — relevant when the memo concerns an ML-stack incident or defensive capability investment. Attribution claims and threat-model claims are the memos where the AI draft most reliably over-claims; MITRE ATLAS vocabulary provides the categories to use (tactic / technique / case study) instead of inventing one. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- The engagement's context block, as of the current engagement week, with dated work products.
- The sponsor's actual question, in the sponsor's framing.
- The alternatives the memo considers, with real trade-offs sourced to the engagement.
- The next check-in's date, which depends on the engagement's cadence.

The SCQA / Pyramid Principle structure originates with Barbara Minto. The one-page memo / executive-communication discipline is developed in the management-consulting training tradition (McKinsey / Bain / BCG and successors). This solution deliberately does not cite specific paginated editions to avoid misattribution; the structural rules used are standard across published management-consulting primers and the learner is expected to cross-reference whichever edition their firm's training uses.
