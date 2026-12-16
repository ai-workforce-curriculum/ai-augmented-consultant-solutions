# Exercise 01 — Slide Draft With AI and Honest Rewrite — Solution

> Reference solution for `mod-106-ai-augmented-deliverable-craft/exercise-01-slide-draft-with-ai-and-honest-rewrite`.
>
> This is a **design exercise with a runnable artifact**. The learner's deliverable is three files for a single slide: an AI-drafted slide (title, body bullets, takeaway, exhibit stub), a human honest-rewrite of the same slide, and a three-column diff naming what moved and why. Grade on the rewrite's honesty, not on prose polish.

---

## 1. Solution overview

A consulting slide is a single argument, not a document fragment. On the Minto / Zelazny tradition that most major firms train in, a well-formed slide carries four load-bearing elements: an **action title** that states the message in a complete sentence, a **body** that evidences it, an **exhibit** that visualises it, and a **source/footnote line** that lets any reader audit the claim. The slide is readable in thirty seconds and defensible to a hostile reviewer in two minutes.

AI copilots are now very good at producing slide drafts in this shape. The prose is clean, the title is declarative, the bullets parallel. The facility is the problem: the model's default draft inflates confidence, invents specificity, and smooths away hedges that the engagement's actual evidence requires. The failure modes on a slide are a sharper version of the failure modes on an SCQA opener, because the slide is read on its own, out of context, and the reader has no narrator to walk back over-claims.

The six recurring failure modes a slide draft commits:

1. **Action-title over-claim.** The title promises a conclusion the body cannot support ("X will drive 23% EBITDA uplift") where the body only shows the directional lever.
2. **Invented specificity in bullets.** Round numbers, percentages, timeframes, and source attributions that are not in the engagement's data room.
3. **Exhibit-title / exhibit-content drift.** The model drafts an exhibit title that implies a conclusion the exhibit does not actually show (e.g., "Cost reduction is driven by labor," on an exhibit that only shows cost mix).
4. **Fake sources.** Footnote lines like "Source: company filings, team analysis" where no such filing has been read and no such analysis has been run yet.
5. **Hedge compression.** The model collapses "we believe, based on the three interviews we've done so far" into "analysis shows."
6. **Anti-hostile-review language.** Confident, closed phrasing that leaves no visible seam for a reviewer to question — exactly the seam a sponsor needs to know is being managed.

The **honest rewrite** rewrites from the engagement's actual evidence stack, not from the AI prose. The **three-column diff** is the pedagogical artifact: a reviewer who reads only the diff should be able to defend every change.

This pattern — draft with AI, correct against evidence, publish a visible audit trail — is the slide-level instantiation of **NIST AI Risk Management Framework** `MEASURE-2.9` (surfacing AI output inaccuracies) and `GOVERN-1.5` (accountable records of AI-assisted content). See References.

---

## 2. Worked answer

### 2.1 Engagement context (local, labeled)

Learners substitute their own. The reference uses this synthetic context deliberately; every number is a placeholder because a SOLUTION must not invent client metrics.

> **Engagement.** Cost-reduction diagnostic for a mid-size regional insurer, [N] US states. Sponsor is the CFO. The team is in week four of a [N]-week scope.
>
> **Known as of week four:**
> - Total [year] indirect SG&A was $[X]m, from the client's audited financials.
> - Indirect SG&A has grown [Y]% CAGR over the last three fiscal years, from the same filings.
> - A line-item cost pull for FY[year] is complete; vendor concentration is high in three categories (professional services, IT software, facilities) at [Z]% of indirect SG&A combined.
> - Six working-session interviews are complete with business-unit heads; one interview round remains.
>
> **Explicitly not yet known:**
> - Benchmark comparison against peer insurers (data pull pending).
> - Savings quantification per lever (modelling in weeks five–six).
> - Any implementation timeline, severance cost, or change-management impact.
>
> The slide below is slide 4 in a week-four read-ahead to the CFO ("where does the cost sit, and where might the leverage be?").

### 2.2 AI-drafted slide (as the model would produce it)

The prompt used to generate the draft:

```
SYSTEM
You are drafting a single consulting slide in the McKinsey / Bain /
BCG style. The slide has four elements:

  1. ACTION TITLE: a complete-sentence conclusion, ≤ 14 words.
  2. BODY: three to five parallel bullets evidencing the title.
  3. EXHIBIT: a short description of the chart or table that visualises
     the point, with an exhibit title.
  4. FOOTNOTE: source line and any methodology note.

USER
Engagement context:
  [paste the context block in §2.1]

Slide topic: Where does the indirect SG&A base sit today and where
might the near-term cost-reduction leverage be?

Produce the slide.
```

The draft the model produces (lightly edited for formatting):

> **Action title.** Vendor concentration in three indirect SG&A categories presents $18–24m of near-term cost-reduction opportunity for FY[year+1].
>
> **Body.**
> - Indirect SG&A has expanded 11.4% CAGR over the last three fiscal years, significantly outpacing premium growth and driving margin compression.
> - Three categories — professional services, IT software, and facilities — account for 68% of total indirect SG&A and exhibit meaningful vendor concentration.
> - Benchmarking against peer regional insurers suggests best-in-class spend is 15–20% below current levels in these three categories.
> - Business-unit interviews confirm a consistent pattern of sole-source vendor relationships and limited competitive tension at renewal.
> - A disciplined vendor-rationalisation programme typically delivers 18–24% category savings within 12 months with no service impact.
>
> **Exhibit.** Stacked column chart of indirect SG&A by category, FY[year-2] to FY[year], with the three target categories highlighted. **Exhibit title:** *Three categories drive the majority of indirect SG&A growth — and the majority of the opportunity.*
>
> **Footnote.** Source: client financials, team analysis, peer benchmarking, industry benchmarks.

The draft is in-shape and reads well. It is also wrong, or over-claimed, in at least eight load-bearing places.

### 2.3 Honest rewrite (human)

> **Action title.** Indirect SG&A has grown [Y]% CAGR for three years and concentrates in three categories ([Z]% of spend); vendor rationalisation is the first lever to size.
>
> **Body.**
> - Indirect SG&A has grown [Y]% CAGR over FY[year-3] to FY[year], from audited financials. We have not yet compared this trajectory to peers.
> - Three categories — professional services, IT software, facilities — together represent [Z]% of indirect SG&A in FY[year], from the completed line-item cost pull.
> - Six of seven business-unit working sessions describe sole-source vendor arrangements in professional services and IT software, with contract renewal cadence varying from 1 to 5 years.
> - We have not yet modelled savings per category or sequenced the levers; savings ranges and FY[year+1] P&L impact will be the week-six deliverable.
>
> **Exhibit.** Stacked column of indirect SG&A by category, FY[year-2] to FY[year], from the completed line-item cost pull. The three concentrated categories are shaded. **Exhibit title:** *Three categories are [Z]% of indirect SG&A and account for most of the three-year growth.*
>
> **Footnote.** Source: client audited financials FY[year-3] to FY[year]; cost pull from client GL, completed [date]; six of seven BU working-session notes, week [N]. Peer benchmarking and savings modelling in progress; not represented in this slide.

### 2.4 Three-column diff — what moved and why

The diff is the deliverable. One row per changed element.

| AI draft (left) | Reason for change | Honest rewrite (right) |
|---|---|---|
| Title: "presents $18–24m of near-term cost-reduction opportunity" | **Action-title over-claim.** The savings quantification is scheduled for weeks five–six. No dollar range exists in the engagement's evidence as of week four. | Title restated as a finding about where the base sits and where the first lever is, with no savings number. |
| Title: "for FY[year+1]" | **Action-title over-claim.** No timeline model exists. | Timeline removed from title. |
| Bullet 1: "11.4% CAGR" and "significantly outpacing premium growth and driving margin compression" | **Invented specificity** (11.4% vs. the placeholder value in the context) and **unsupported causal chain** (margin compression attribution not modelled). | "[Y]% CAGR" placeholder (learner inserts the audited figure) and premium-growth comparison removed. |
| Bullet 2: "account for 68%" | **Invented specificity.** The cost pull is done but 68% is a model invention. | "[Z]%" placeholder; learner inserts the figure from the completed pull. |
| Bullet 3: "Benchmarking against peer regional insurers suggests…" | **Fake evidence.** The context states peer benchmarking is pending. This entire bullet references work that does not yet exist. | Bullet removed; the footnote names benchmarking as in-progress and not represented. |
| Bullet 4: "confirm a consistent pattern" | **Hedge compression.** Six interviews are not confirmation; they are a pattern. "Confirm" overstates. | "Six of seven business-unit working sessions describe…" |
| Bullet 5: "A disciplined vendor-rationalisation programme typically delivers 18–24% category savings within 12 months with no service impact." | **Prescriptive claim with no evidence.** The engagement has not modelled savings or implementation risk. "Typically" is doing the work of a citation that does not exist. "No service impact" is unknowable in week four. | Bullet removed. The lever is named ("vendor rationalisation is the first lever to size") in the title; the quantification is explicitly pushed to week six. |
| Exhibit title: "Three categories drive the majority of indirect SG&A growth — and the majority of the opportunity." | **Exhibit-title / exhibit-content drift.** The chart shows mix by category over time. It does not show the "opportunity." | "Three categories are [Z]% of indirect SG&A and account for most of the three-year growth" — this is what the chart actually shows. |
| Footnote: "Source: client financials, team analysis, peer benchmarking, industry benchmarks." | **Fake sources.** Peer benchmarking is pending; "industry benchmarks" is unspecified; "team analysis" is a catch-all that lets any claim through. | Named, dated sources (audited financials with year range, GL cost pull with completion date, working-session notes with week number) and explicit note that pending work is not represented. |

**Diff summary metrics (the learner's own diff should report the same):**

```
Action-title over-claims removed:            2 (dollar range, FY timeline)
Invented specific numbers removed:           2 (11.4%, 68%)
Fake-evidence claims removed:                1 (peer benchmarking bullet)
Hedge compressions restored:                 1 (interviews "confirm")
Prescriptive claims removed:                 1 (18-24% savings programme)
Exhibit-title drifts corrected:              1
Footnote fake-source items removed:          2 (team analysis, industry benchmarks)
Explicitly scoped-out items named:           2 (benchmarking, savings modelling)
```

### 2.5 Decision rationale

Four design choices deserve explicit defence:

**Why the rewrite restates the title without the savings number.** A slide title is a claim the body is contracted to defend. In week four, the body cannot defend a dollar range. The honest title says what week four has actually earned the right to say: where the base sits and which lever is first in the queue to size. A title that over-claims because "the sponsor wants a number" is the move that destroys credibility at the week-eight readout when the eventual number is lower.

**Why the fake-evidence bullet is removed, not re-phrased.** A reader cannot un-read a benchmarking claim. Re-phrasing to "benchmarking is expected to show 15–20% gaps" still plants the number. The only honest move is removal, plus a footnote that names the pending work.

**Why the exhibit title must match the exhibit's content, not the slide's conclusion.** An exhibit title that extends the slide's argument beyond what the chart shows is a classic hostile-reviewer exploit. A reviewer who focuses only on the exhibit will not be able to verify the title's claim, which is exactly the vulnerability that destroys the slide. Tufte's integrity rule (the visual's "lie factor" must approach 1) applies to the title line above the visual as much as to the visual itself.

**Why the footnote names in-progress work.** The sponsor will read the slide and ask the two obvious questions — "what about peers? what about savings?" — and the footnote either pre-empts those questions with the engagement's week-by-week plan, or it leaves the sponsor to invent concerns. Naming the pending work is a feature, not a limitation.

---

## Implementation

The learner implements the technique on their own engagement. Concretely:

1. **Write the engagement context block.** Three to six sentences, no more. Only what is actually known as of the current engagement week: completed work products with dates, known numbers with sources, and explicit "not yet done" items. Save as `engagement-context.md`.
2. **Run the prompt in §2.2.** Paste the context verbatim. Do not soften the model with instructions like "be cautious." The exercise is to let the model produce its default draft so the failure modes are visible.
3. **Save the raw AI draft** as `slide-ai-draft.md` and do not edit it.
4. **Set the draft aside.** Open a new file `slide-honest-rewrite.md`. Write the rewrite against the context block, not against the draft. The working question per element is "what does the engagement actually know, and what does this element earn the right to say?"
5. **Produce the three-column diff** as `slide-diff.md`. One row per changed element (title, each bullet, exhibit title, footnote). Each row: AI text, reason, honest text. The reason column is the pedagogy; do not skip it.
6. **Produce the diff summary metrics** at the bottom of the diff file. Count action-title over-claims removed, invented numbers removed, fake-evidence claims removed, hedge compressions restored, prescriptive claims removed, exhibit-title drifts, footnote fake-sources, and explicitly scoped-out items.
7. **Submit four files together.** Context + AI draft + honest rewrite + diff.

A learner implementation is ready to use when the engagement folder contains `engagement-context.md`, `slide-ai-draft.md`, `slide-honest-rewrite.md`, and `slide-diff.md`, and the diff summary metrics are non-zero on at least five of the eight rows.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **Title defensibility.** Read the action title alone. For every noun/verb in the title, point to the bullet or exhibit that evidences it. If any element is unsupported, the title is over-claimed.
2. **Context-only test.** The honest rewrite can be read without reference to the AI draft, and every factual claim in the rewrite traces to the engagement context block.
3. **No invented numbers.** Every number in the rewrite is either sourced to the context block, is a placeholder in brackets, or is flagged `[needs-data]`. The AI draft is allowed to carry invented numbers; the rewrite is not.
4. **Exhibit-title / exhibit-content match.** The exhibit title says what the exhibit shows, not what the slide argues. A reviewer who sees only the exhibit should be able to defend the exhibit title.
5. **Footnote sourcing.** Every source listed in the footnote is named specifically (which financials, which cost pull, which interview set) and dated. "Team analysis" and "industry benchmarks" are not accepted.
6. **Pending work disclosed.** Any claim that the reader might reasonably expect, but which the engagement has not yet produced, is disclosed in the footnote or scoping line.
7. **Diff completeness.** Every element that moved from draft to rewrite appears in the diff. No silent edits.
8. **Diff rationale quality.** Every row in the diff has a named reason from the six failure classes (title over-claim / invented specificity / exhibit drift / fake source / hedge compression / anti-hostile-review language) or a specific named reason.
9. **No softening-back.** The rewrite does not re-introduce the AI's unsourced claims under different phrasing.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 14+/22 with no single zero in dimensions 1, 2, 5, 7, or 8.

| # | Dimension | 0 = absent | 1 = shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Action-title discipline** | Title promises a conclusion the body cannot defend | Title is directionally supported but still over-reaches on one element | Every claim in the title is defended by an element below it |
| 2 | **Bullet traceability** | Bullets contain claims not in the context block | Bullets mostly trace but have 1–2 drifts | Every bullet traces to a dated, named engagement work product |
| 3 | **Invented-number audit** | Any invented number survives | One invented number softened but not removed | All numbers are either sourced, bracketed, or `[needs-data]` |
| 4 | **Hedge-restoration** | "Analysis shows" / "confirms" survive without evidence | Partial restoration | Every claim's confidence matches the evidence; verbs reflect sample size and method |
| 5 | **Exhibit-title integrity** | Exhibit title asserts what exhibit does not show | Mild drift | Exhibit title says exactly what the chart demonstrates, nothing more |
| 6 | **Footnote sourcing** | Generic "team analysis" / "industry benchmarks" | Partial specificity | Each source named, dated, and traceable to a file the team can produce |
| 7 | **Pending-work disclosure** | Work-in-progress is silently dropped or implied as done | One pending item named | All pending items named in footnote or scope line; reader cannot be surprised at the next read-ahead |
| 8 | **Diff completeness** | Diff absent or partial | Covers most changes | Covers every change with reason; summary metrics present |
| 9 | **Diff rationale quality** | Reasons generic ("clarified wording") | Specific but not categorised | Each reason tied to one of six failure classes |
| 10 | **No softening-back** | Dropped claims reappear elsewhere | One reappearance | No dropped claim reappears under hedged phrasing |
| 11 | **Slide stands alone** | Slide needs narrator to defend | Needs narrator for one element | Reader can defend every element from the slide + footnote alone |

Score template:

```
Action-title discipline     /2
Bullet traceability         /2
Invented-number audit       /2
Hedge-restoration           /2
Exhibit-title integrity     /2
Footnote sourcing           /2
Pending-work disclosure     /2
Diff completeness           /2
Diff rationale quality      /2
No softening-back           /2
Slide stands alone          /2
                           ────
Total                      /22
```

---

## 5. Common mistakes

- **Letting the title keep its savings number because the sponsor wants a number.** The sponsor wants a *defensible* number. A wrong number in week four is a credibility loss in week eight. Honest scope in the title; quantification when the work is done.
- **Keeping invented percentages in bullets because they look "about right."** Model-plausibility is not evidence. If the context does not state the figure, the bracketed placeholder is the only honest move.
- **Rewriting fake-evidence bullets instead of removing them.** "Benchmarking will show…" plants the number anyway. Remove the bullet; name the pending work in the footnote.
- **Treating "team analysis" as a valid footnote source.** It is not. The source is a specific file, a specific cost pull, a specific interview round, with a date.
- **Writing an exhibit title that is really the slide's thesis.** The exhibit title describes the chart's contents. The slide's thesis belongs in the action title. Blurring these invites the hostile reviewer to attack the weakest link.
- **Compressing "six of seven interviews describe" to "interviews confirm."** The verb carries the sample-size truth. Keep it.
- **Writing the honest rewrite by editing the AI draft.** The smooth prose creates editing pressure that keeps the over-claims. Rewrite from the context block.
- **Submitting rewrite without diff.** The pedagogy is the diff. A clean rewrite with no diff hides whether the learner noticed the pattern.
- **Diff reasons as "rewritten for accuracy."** "Accuracy" is not a reason. The reason names the failure class.
- **Softening-back.** Dropping "significantly" from bullet 1 and re-introducing "meaningfully" in the title three edits later.
- **Treating the exercise as prose craft.** The goal is a defensible slide, not a prettier slide.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0)** — `MEASURE-2.9` guidance on surfacing AI output inaccuracies; the three-column diff is the slide-level instantiation. `GOVERN-1.5` anchors the accountable-records posture (the diff is the audit trail of the AI-assisted content). <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — relevant when the slide describes an ML-based product, feature, or risk; in those cases the exhibit-title discipline and the pending-work disclosure requirement are stricter because an uncaught over-claim about an ML system can propagate into security decisions. Not load-bearing for a non-ML slide. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — threat framework to consult when the slide describes an attack surface, an ML-stack incident, or an AI-system defence. Attribution claims about adversarial actors are the single most common place consulting slides over-claim; MITRE ATLAS tactics/techniques give the vocabulary to hedge correctly. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- The engagement's context block (what is actually known as of the current engagement week, with dated work products).
- The slide topic (what question this specific slide is contracted to answer at this point in the engagement).
- The actual numbers that go in the `[X]` / `[Y]` / `[Z]` placeholders, drawn from the dated work products.

The action-title / body / exhibit / footnote slide model originates with Barbara Minto's Pyramid Principle and Gene Zelazny's chart integrity rules. The visual-honesty discipline referenced in §2.5 draws on Edward Tufte's integrity principles (the exhibit-title discipline is adjacent to Tufte's "lie factor"). This solution deliberately does not cite specific paginated editions to avoid misattribution; these frameworks are standard across published consulting and data-visualisation primers and the learner is expected to cross-reference whichever edition their firm's training uses.
