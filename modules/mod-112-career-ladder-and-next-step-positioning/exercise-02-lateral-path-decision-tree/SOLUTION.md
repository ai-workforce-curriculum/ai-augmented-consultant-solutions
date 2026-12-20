# Exercise 02 — Lateral-Path Decision Tree — Solution

> Reference solution for `mod-112-career-ladder-and-next-step-positioning/exercise-02-lateral-path-decision-tree`.
>
> This is a **design exercise with a runnable artefact**. The learner's deliverable is a scored decision tree across the five credible lateral paths from [Chapter 2](../../../../ai-augmented-consultant-learning/lessons/mod-112-career-ladder-and-next-step-positioning/02-lateral-paths-map.md) plus the "stay the firm-ladder course" null option from [Chapter 1](../../../../ai-augmented-consultant-learning/lessons/mod-112-career-ladder-and-next-step-positioning/01-the-firm-ladder-under-ai-leverage.md), a shortlisted top-two paths with explicit reasoning, three disconfirming observations that would push the consultant off the top path, and a 6-month viability test with dated actions. Grade on whether the scoring is against *the consultant's fit* rather than absolute desirability, whether the disconfirming evidence is falsifiable (not a hedge), whether the 6-month actions plausibly produce visible signal by week 12, and whether the null option (Path 0) is reconciled explicitly.

---

## 1. Solution overview

A lateral-path decision tree is **not** a career ranking, a jobs-list, or a market survey. It is an internal decision artefact that forces the consultant to make the move-or-stay call on specifics — scoring each path against their actual fit, naming what would push them off the path (not just what would pull them onto it), and attaching a six-month calendar that will produce disconfirming or confirming evidence. Chapter 2's operating principle — *do not make the move on vibes, do not stay unmoved on vibes* — is what the artefact instantiates.

The artefact has five parts:

1. **The six-row working table.** Five paths (Path 1 in-house AI Transformation / Enablement Lead; Path 2 firm-side people-manager; Path 3 delivery management of an AI engineering team; Path 4 independent / fractional practice; Path 5 specialist AI governance advisor) plus Path 0 (stay firm-ladder course), each with a one-sentence description of what the path is.
2. **The scoring columns.** The four Chapter-2 discriminating questions (engagement cadence vs. long-horizon ownership; internal-politics appetite; technical / build depth; risk tolerance and runway) scored on a +2/+1/0/−1/−2 scale, plus the two reality-check columns (portfolio readiness; named relationships) scored 0–2. The scoring is against the consultant's fit, not the path's absolute desirability.
3. **The ranking.** Row totals, two highest rows as the shortlist, top row as the "lean."
4. **The shortlist narrative.** 150–200 words per top-two path, grounded in Chapter 2's "when this path is credible" checklist, stating what the next-6-to-12-month move would look like concretely.
5. **The 6-month viability test.** Three specific actions with dates that would confirm or disconfirm the top path, plus three disconfirming observations written in advance as falsifiers, plus explicit reconciliation with Path 0 (the firm-ladder null option).

The whole thing closes in a one-page decision memo (with the scoring table permitted to spill to a second page).

The honesty disciplines the exercise targets:

- **Scoring against fit, not against desirability.** A path that scores low for the consultant is not a bad path — it is just not their path this cycle. Path 4 (independent) is highly fit-dependent on runway, risk tolerance, and pipeline math; Path 3 (engineering EM) is highly fit-dependent on shipped-build experience. A consultant who scores every path at +2 because they "could see themselves doing" each one has not read the discriminating questions.
- **Writing falsifiers before actions.** Most people write the exercise, write the viability actions, and then confirmation-bias their way through them without noticing. Writing three specific disconfirming observations *before* the actions means the consultant has to notice when the observations come in — a 6-month call with hiring compensation 30% below firm-side comp is a falsifier whether or not the consultant wants to see it.
- **Visible signal by week 12.** A six-month viability test whose first signal lands at month 5 has been too passive. Chapter 2's note is specific: the three actions should plausibly produce visible evidence by week 12. "Four informational conversations with named in-house transformation leads over the next 12 weeks" produces signal by week 12; "send a few emails and see what happens" does not.
- **Explicit null option.** Chapter 1's firm-ladder read is one option, not the default. The exercise makes Path 0 (stay firm-ladder course) carry the same scoring discipline as the lateral paths. If Path 0 is the lean, the two partner conversations and one engagement commitment that would confirm it are named; if a lateral is the lean, the specific promotion, sponsor conversation, or engagement opportunity that would make Path 0 compete is named.
- **Fit scoring can surprise.** The scoring is worth more when the result surprises the consultant. If the consultant's pre-reading was "Path 1 obviously" and the scoring returns Path 5 and Path 0 as the top two, that is signal, not noise — the exercise has exposed a reading the consultant was not paying attention to.

This solution carries the technique on a worked example: **Consultant N, senior consultant at a Big Four strategy practice in the US market, 5 years tenure, target review cycle ~9 months out, has 6 months of runway in a liquid-asset reserve.** The persona composes with [Exercise 01](../exercise-01-firm-ladder-positioning-self-review/SOLUTION.md)'s "Consultant M" with one year of additional tenure and a slightly different portfolio tilt — M's engagements are retail + public-sector + governance-adjacent; N's five most recent engagements are two retail, two financial-services, and one governance-adjacent, with the governance engagement unusually formative. The learner substitutes their own portfolio, horizon, and runway.

---

## 2. Worked answer

### 2.1 Six-row working table — the paths plus the null option

```
LATERAL-PATH WORKING TABLE — six rows

Path   One-sentence description                                             Sibling-track
---    -------------------------------------------------------------------- ---------------------
0      Stay the firm-ladder course: next step manager (Chapter 1 step 3→4), None (mod-112 ch 1)
       target September 2026 review cycle at Big Four US strategy practice.

1      In-house AI Transformation / Enablement Lead — own a company's       ai-enablement-lead
       multi-year AI adoption programme as a full-time executive inside     (level 45)
       the client; cadence shifts from 6-16 week engagements to 12-36
       month programme arcs.

2      Firm-side people-manager — step up at the current firm into first-   ai-augmented-team-
       level manager of 5-30 consultants and analysts; cadence stays        manager (level 40)
       client-facing, centre of gravity shifts to staffing, coaching,
       and review-cycle work for the team.

3      Delivery management of an AI engineering team — EM-of-ICs for a      ai-engineering-manager
       team shipping AI product (RAG, agents, evaluation harnesses,          (level 45)
       model-serving); cadence shifts from engagement rhythm to sprint
       rhythm.

4      Independent / fractional practice — leave the firm and operate as    (see mod-110 ch 7
       solo, expert-network-affiliated, fractional-executive, or 2-10        for economics)
       person boutique; AI stack amplifies solo capacity; own BD,
       pricing, contracting end-to-end.

5      Specialist AI governance advisor — concentrate practice in AI        ai-risk-engineer,
       governance / risk / policy / compliance, either as specialist         senior-ai-governance-
       inside a firm's governance practice or as independent / boutique     architect (peers)
       advisor to CAIOs, General Counsel, Chief Compliance Officers.
```

Every row is a *destination*, not a stop; the move changes the career ladder underneath. Hybrids exist (Path 5 inside Path 4, for example) but they compose cleanly only when the primary path is settled. For scoring purposes the hybrids route through whichever row carries the primary cadence.

### 2.2 Scoring — the four discriminating questions

Scale: **+2** strong fit for the consultant's situation; **+1** moderate fit; **0** neutral or mixed; **−1** moderate misfit; **−2** strong misfit. The scoring is against the consultant's *fit*, not the path's absolute desirability.

Consultant N's own self-read on each question is written first; the scoring follows.

```
QUESTION 1 — Engagement cadence vs. long-horizon ownership
N's self-read: "I like the 6-16 week rhythm on about 70% of engagements
                I have done; the governance engagement (12-month arc)
                was uncomfortable for the first 4 months and grounding
                by month 7. I notice I settle into longer arcs but do
                not prefer them. Call it +1 for engagement cadence,
                −1 for 12-36 month ownership."

Path 0 (stay firm): engagement cadence preserved                  +2
Path 1 (in-house): 12-36 month arc dominates                      -1
Path 2 (firm manager): engagement cadence preserved, internal
                       talent cadence overlays                    +1
Path 3 (AI eng EM): sprint rhythm is weekly, quarterly planning;
                    different rhythm but similar to engagement     0
Path 4 (independent): engagement cadence preserved                +1
Path 5 (specialist): engagement cadence preserved, sometimes
                     stretched (governance arcs)                  +1
```

```
QUESTION 2 — Internal-politics appetite
N's self-read: "I have sat on three firm-side task forces and been
                written up well in each. I do not love firm politics
                but I am competent at them. I would not want to live
                in them for two years running. In-house politics
                (12-36 months inside one company's ExCo) is a
                different game I have not played. Call it +1 for
                firm politics, 0 for in-house politics, −2 for
                full-time political-operator roles."

Path 0 (stay firm): firm politics +1                              +1
Path 1 (in-house): in-house ExCo politics for 2-3 years; I'm
                   neutral at best                                 0
Path 2 (firm manager): firm politics amplified (staffing,
                       review cycle, calibration meetings)        +1
Path 3 (AI eng EM): engineering-org politics; different kind;
                    I have no reading yet                          0
Path 4 (independent): political surface is BD + client
                      politics only; smaller                      +2
Path 5 (specialist inside firm): similar to Path 2 at firm         +1
```

```
QUESTION 3 — Technical / build depth or interest
N's self-read: "My last five engagements include zero shipped-build
                work. I have partnered with engineering peers on one
                engagement where the client's own team shipped; I
                read one of the sibling tracks in the ai-engineering
                curriculum but have not written production code since
                a side project two years ago. I am comfortable with
                technical conversations at the strategic level and
                know I would need 9-12 months of deliberate build
                work to close the gap for a Path 3 EM role. Call it
                −2 for Path 3 specifically; 0 for Path 5 (governance
                depth, not build depth); +1 for strategy/judgement
                shapes."

Path 0 (stay firm): strategy/judgement work                       +1
Path 1 (in-house): program execution; build-adjacent; technical
                   fluency required                                0
Path 2 (firm manager): strategy/judgement at team scope           +1
Path 3 (AI eng EM): build-depth gap is real; closable but 9-12
                    months of deliberate work minimum              -2
Path 4 (independent): practice-area-dependent; my portfolio is
                      strategy + governance                       +1
Path 5 (specialist): governance depth composes with my
                     portfolio                                    +1
```

```
QUESTION 4 — Risk tolerance and runway
N's self-read: "I have 6 months of runway in a liquid-asset reserve,
                no dependents, modest fixed-cost base. My risk
                tolerance is medium — I would take the independent
                move if the pipeline math worked, but I am not
                comfortable going sub-3-months of runway at any point.
                The firm-side paths are W-2 cash-flow comfort; the
                independent path is 6-12 month pipeline lag."

Path 0 (stay firm): W-2, highest cash-flow comfort                +2
Path 1 (in-house): W-2 (plus equity / vesting); comparable        +2
Path 2 (firm manager): W-2, same as Path 0                        +2
Path 3 (AI eng EM): W-2, equity-weighted; comparable               +1
Path 4 (independent): 6-12 months pipeline lag; my 6 months
                      runway is below the Chapter-2 recommended
                      band                                         -1
Path 5 (specialist inside firm): W-2 same as Path 0               +2
Path 5 (specialist independent / boutique): same as Path 4         -1
```

### 2.3 Reality-check columns beyond Chapter 2's four

Scale: **0** no readiness; **1** partial readiness; **2** credible readiness for a 6-month move.

Column A — portfolio readiness. Do N's last 2–4 engagements credibly compose into evidence for this path?
Column B — named relationships. Does N have 2+ named people in this path's ecosystem who could introduce them to a first opportunity?

```
RELIABILITY CHECK — portfolio readiness + named relationships

Path   Portfolio readiness (A)                  Named relationships (B)
       0 = no, 1 = partial, 2 = credible        0 = none, 1 = 1-2, 2 = 3+
----   --------------------------------------   -------------------------------------
0      2 - Strong Big Four strategy portfolio;  2 - Retail-sector partner
       manager-case workstream evidence              sponsor is actively staffing;
       exists.                                       second partner interest building
                                                     via governance engagement.

1      1 - Governance-adjacent engagement        1 - Former client CAIO (financial-
       composes; retail + fin-services                services) has mentioned "would hire
       composes partially. No direct in-house       you" in passing; 1 named relation-
       programme ownership yet.                     ship. Not actively building.

2      2 - Acting-manager story on one           2 - Firm-side sponsors; staffing
       engagement; staffing-partner readings         partner knows the manager-case
       support a case.                              is coming. Multiple named people.

3      0 - No shipped-build work in the last     0 - One former consultant is now
       5 years. Technical-conversation only.         a staff engineer at a scale-up
                                                     but engagement is cold.

4      1 - Portfolio exists but concentrated in  1 - Umbrex visited once; 1 former
       Big Four work; brand is firm, not             client has asked about fractional
       personal. Fractional variant more             advisory. Not actively building
       credible than fully independent.             the ecosystem.

5      1 - Governance engagement composes;       1 - IAPP connections via last
       portfolio tilts toward strategy with         engagement; 1 named relationship
       some governance content. Need 2-3            on the governance surface. Not
       more to be a true specialist.                yet 3+.
```

### 2.4 Row totals and ranking

The four discriminating-question scores on a +2/−2 scale sum to a nominal range of −8 to +8 per row. The two reality-check columns on 0–2 scale add up to 0–4. Row total range is −8 to +12.

```
ROW TOTALS — Consultant N

Row            Q1    Q2    Q3    Q4    Realty A   Realty B   TOTAL
-----------    ---   ---   ---   ---   --------   --------   -----
Path 0         +2    +1    +1    +2    2          2          +10
(stay firm)

Path 1         -1     0     0    +2    1          1          +3
(in-house)

Path 2         +1    +1    +1    +2    2          2          +9
(firm mgr)

Path 3          0     0    -2    +1    0          0          -1
(AI eng EM)

Path 4         +1    +2    +1    -1    1          1          +5
(indep/frac)

Path 5a        +1    +1    +1    +2    1          1          +7
(specialist
inside firm)

Path 5b        +1    +2    +1    -1    1          1          +5
(specialist
independent)
```

Shortlist: **Path 0 (+10) and Path 2 (+9).** Lean: **Path 0, by a point, with Path 2 close enough that the scoring is noisy.**

Observations on the ranking:

- Path 0 and Path 2 are both firm-side; the firm-side bias is not a surprise given N's 5-year tenure, strong portfolio, and partner-sponsor relationship. The bias is honest, not an artefact.
- Path 5a (specialist inside firm) at +7 is the third row — closer to the shortlist than Path 4 or Path 1. The governance-adjacent engagement did more to the reading than N had noticed; if the next engagement is also governance-adjacent, the row's portfolio-readiness and named-relationship columns move to 2/2 and the row ties Path 2.
- Path 1 (in-house) scored low on Q1 (engagement cadence preference) and low on reality checks (no in-house-ecosystem named relationships yet). It is a +3, not viable in the 6-month window without substantial relationship work.
- Path 3 (AI eng EM) at −1 is not a 6-month move for N given the build-depth gap. It is not a bad path; it is not N's path this cycle.
- Path 4 (independent) at +5 is credible in a 12-month view but not a 6-month move given the runway constraint and the portfolio-readiness band.

The scoring surprised N on exactly one dimension: Path 5a was higher than the pre-exercise intuition, which placed Path 5 as "a stretch." The exercise's own note — "the scoring is worth more when it surprises you" — applies: the next engagement selection decision should preserve the Path 5 option if a governance-adjacent engagement is available.

### 2.5 Shortlist narrative — Path 0 (lean) and Path 2 (runner-up)

**Path 0 — Stay the firm-ladder course (lean).**
Path 0 scored +10. Three of the four discriminating questions line up with N's situation: engagement cadence preserved; firm politics are a known quantity, not a mystery; W-2 cash-flow comfort suits the current 6-month runway. The AI-adjusted obligations for the manager step (Chapter 1 step 3→4) are clear from [Exercise 01](../exercise-01-firm-ladder-positioning-self-review/SOLUTION.md)'s scoresheet pattern — N is 8/12 on the AI-adjusted column and 8/10 on the pre-AI column, with three uneven lines that close through the current governance-adjacent engagement and the next manager-case engagement. The next 6–12 months look like: (a) close out the governance engagement with a published sign-off chain and a client-visible change-framing conversation at general counsel altitude; (b) accept the next staffing with a C-minus-1 counterpart in a practice adjacent to retail to open a second partner-sponsor relationship (per the pressure-test feedback in Exercise 01); (c) pre-register one publication with the retail partner for a Q2 2026 release (Exercise 03 Track 3). Chapter 2's "when this path is credible" check for Path 0 — that the firm-rubric manager case is reachable in the review window — is cleanly yes on the current pattern. The move is "don't move this year, compound the position, re-review in September."

**Path 2 — Firm-side people-manager (runner-up).**
Path 2 scored +9, within noise of Path 0. The difference between Path 0 and Path 2 is subtle: Path 0 is the current cycle at the current firm; Path 2 is the exact same promotion viewed as a destination rather than a step. Scoring them as different rows is a quirk of the exercise structure — in N's situation the Path-0-to-Path-2 "move" is simply what happens if the September review clears. N scored Q2 (internal politics) at +1 for Path 2 and +1 for Path 0 for the same reason: the firm politics do not change, but the staffing meeting / calibration / review-cycle load at the manager altitude does rise. The "when this path is credible" checklist for Path 2 — one full-cycle analyst development story, acting-manager engagement experience, partner-sponsor sign-off — is at 1.5 / 3 on N's current evidence (one full-cycle story, one acting-manager engagement, sponsor sign-off on the retail side). The 6-month viability test is identical to Path 0's; the difference is only how N narrates the destination to themselves.

Path 2 as a separate row is retained in the memo because if the September review defers the manager case, Path 2 becomes a separate 12-month decision (stay at firm for another full promotion cycle, or move laterally at that point) rather than a continuation of Path 0.

### 2.6 Disconfirming evidence — three specific observations that would push N off Path 0 within 6 months

Chapter 2 calls these falsifiers, and separates them from hedges. A falsifier is an observation that can be checked and that, if it occurs, forces re-reading of the decision. "If it doesn't feel right" is a hedge; "if my partner sponsor does not confirm the manager case at the April calibration" is a falsifier.

```
DISCONFIRMING OBSERVATIONS — Path 0

Observation 1: At the mid-year calibration meeting on 2026-07-15, the
               retail partner sponsor does not confirm the manager
               case as "on-track for September," or names a specific
               obligation (people-management full-cycle, publication,
               trusted-advisor/cross-partner staffing) that is still
               open and not plausibly closeable by the review.
               If this occurs: the September case is unlikely to
               land; Path 0 is deferred by a cycle. Re-open the
               decision tree at 2026-08-01 with the shortlist
               reconsidered under a 12-month horizon.

Observation 2: Between now (2026-01) and 2026-06-30, no second
               partner outside the retail sponsor actively asks to
               staff N (currently one — the governance partner on
               the current engagement). The firm's manager case
               requires cross-partner demand; one-partner cases are
               refused at calibration more often than they land.
               If this occurs: the trusted-advisor column of the
               firm rubric is the failing line. Re-open the
               decision tree with a specific focus on Path 1 and
               Path 5a as alternatives where the partner-sponsor
               structure is different.

Observation 3: The firm's September 2026 review-cycle communications
               (typically arriving late July or early August)
               explicitly tighten the people-management or BD/
               Practice-Contribution bars at the manager step
               beyond the 2024-2026 norm — signalling that the
               manager case this cycle has a harder gate than N's
               current evidence clears.
               If this occurs: Path 0 becomes less likely to land
               even on strong Chapter-1 AI-adjusted evidence. The
               Path 2 "destination" reading collapses and Path 5a
               or Path 1 become the 12-month alternatives to
               investigate.
```

The three observations are falsifiable in the sense that each can be checked on a date. They are also deliberately not symmetric — observation 1 reads the partner, observation 2 reads cross-partner demand, observation 3 reads the firm-system gate. If all three observations clear by their check dates, Path 0 is confirmed; if one lands, the decision tree re-opens for that specific reason.

### 2.7 6-month viability test — three dated actions

The viability test is designed so that visible evidence lands by week 12. Chapter 2's note — "if the three actions cannot plausibly produce signal by week 12, they are too passive" — shapes the actions' selection.

```
6-MONTH VIABILITY TEST — Path 0 as the lean, 2026-01-15 to 2026-07-15

Action A — Close the governance engagement well (6-12 weeks out):
  What:   Install the mod-109 ch 6 sign-off chain on the full
          three-exhibit numeric spine; carry one solo general-
          counsel-altitude change-framing conversation; deliver
          the Phase 1 close at the steering committee with Phase
          2 extension signed.
  Date:   Sign-off chain: 2026-02-28. Change-framing conversation:
          2026-03-31. Phase 1 close + Phase 2 signed: 2026-03-31.
  Signal: Partner sign-off on the sign-off chain (2026-03-15
          steering committee) is the first visible evidence;
          lands at week 9.

Action B — Open a second partner-sponsor relationship (12 weeks):
  What:   Schedule a work-shaping conversation with one additional
          partner in a practice adjacent to retail (digital, or
          financial-services strategy). Carry a one-page memo of
          what engagement-shaping work N can offer. Have the
          conversation produce an active staffing interest for
          a Q2 / Q3 engagement.
  Date:   Conversation scheduled by 2026-02-15. First meeting by
          2026-03-15. Active staffing interest by 2026-04-15.
  Signal: The second partner either confirms interest in Q2
          staffing or does not. Lands by week 13 at the latest.

Action C — Pre-register a publication and secure partner co-author
           (12 weeks):
  What:   Pre-register a memo on a specific point of view (e.g.,
          "the honest reading of jagged-frontier evidence in
          regulated workflows" composing retail + financial
          services + governance engagement patterns). Secure
          partner co-author sign-up. Draft complete by end of Q1.
  Date:   Pre-registration note to retail partner: 2026-02-01.
          Partner co-author sign-up confirmed: 2026-02-28.
          First draft complete: 2026-03-31. Target publication:
          2026-06-30 (Q2; precedes September review by 10 weeks,
          per Chapter-4 pacing rule "setting a publication date
          the week before review is a tell").
  Signal: Partner sign-up by 2026-02-28 is the first visible
          test; lands at week 7. If the partner declines or
          hedges, Action C is a sign the publication track
          will not land cleanly this year and the Path 2
          runner-up weighting rises.

If all three actions land by their check dates — Path 0 is confirmed
as the active commitment through the September review cycle, and the
decision memo is re-opened at 2026-07-15 (mid-year calibration) with
the three disconfirming observations checked honestly.

If one or more actions miss their check dates — the memo is
re-opened immediately at the check-date to assess whether the Path 0
lean still clears.
```

### 2.8 Reconciliation with Path 0

Path 0 is the lean, so the reconciliation here is the inverse of the Chapter-2 structure: not "what would make Path 0 compete with a lateral lean" but "what two partner conversations and one engagement commitment confirm the step is reachable in the firm-rubric window."

```
PATH 0 CONFIRMATION — two partner conversations + one engagement
                      commitment

Partner conversation 1: Retail-sector partner sponsor, by 2026-02-15.
  Agenda: Walk the Exercise 01 memo + this decision tree past the
          sponsor. Explicit ask: "If the three Q1 actions land, is
          the September manager case on track in your reading?"
          Capture the response as a one-sentence read in the
          decision memo.

Partner conversation 2: Second partner (adjacent practice), by
                        2026-03-15.
  Agenda: Work-shaping conversation (per Action B). Explicit ask:
          "Given the September review target, is there a Q2 or Q3
          engagement in your practice where I would be in the
          manager-shape role?" Capture the answer, including the
          specific engagement shape, as a one-sentence read.

Engagement commitment: Phase 2 extension on the current governance-
                      adjacent engagement, signed by 2026-03-31.
  Why this specific commitment: Phase 2 produces (a) the sign-off
  chain maintained across a second phase (not first-installation);
  (b) continued client relationship at C-minus-1 altitude; (c)
  the economics defensibility conversation under extension
  pricing (mod-110 ch 3-4). All three feed the manager case
  directly.
```

If Path 0 had *not* been the lean, the reconciliation would instead have named what specific firm-side promotion, sponsor conversation, or engagement opportunity could make Path 0 compete with the lateral. The structure is symmetric; the content is the direction of travel.

### 2.9 The one-page decision memo

The memo compresses §2.1–§2.8 to a single page with the scoring table permitted to spill. The four named sections are *scoring sheet*, *shortlist narrative*, *disconfirming-evidence list*, *6-month viability test*.

```
ONE-PAGE DECISION MEMO — Consultant N, 2026-01-15

Scoring (full table on page 2)
  Path 0 (stay firm):            +10   LEAN
  Path 2 (firm manager):          +9   runner-up
  Path 5a (specialist in firm):   +7
  Path 4 (indep/frac):            +5
  Path 5b (specialist indep):     +5
  Path 1 (in-house):              +3
  Path 3 (AI eng EM):             -1

Shortlist
  Lean — Path 0. Firm-ladder manager case at the September 2026
  review cycle at the current Big Four US strategy practice, with
  three uneven AI-adjusted obligations (sign-off chain, change-
  framing at client altitude, engagement economics defence)
  closing through the current governance-adjacent engagement's
  Phase 2 extension and one further manager-shape engagement.
  Runner-up — Path 2. Same firm-side destination viewed as a
  lateral; if September defers, re-opens as a 12-month decision.

Disconfirming observations (falsifiers, not hedges)
  1. 2026-07-15 mid-year calibration: partner sponsor does not
     confirm manager case as on-track, or names a specific open
     obligation. Re-open decision tree at 2026-08-01.
  2. By 2026-06-30: no second partner outside retail is actively
     staffing. Trusted-advisor column of firm rubric fails;
     re-open with Path 1 / Path 5a as alternatives.
  3. By 2026-08-01: firm's September review communications
     tighten the manager-step gate beyond current norms.
     Path 0 landing likelihood drops; investigate Path 5a /
     Path 1 at 12-month horizon.

6-month viability test (three actions with dates)
  A. Close governance engagement well — sign-off chain 2026-02-28;
     change-framing conversation 2026-03-31; Phase 1 close +
     Phase 2 signed 2026-03-31.
  B. Open second partner-sponsor — conversation by 2026-03-15;
     active staffing interest by 2026-04-15.
  C. Pre-register publication with partner co-author — pre-
     registration 2026-02-01; co-author sign-up 2026-02-28;
     target publication 2026-06-30.

Path 0 confirmation (if lean holds)
  Partner conversation with retail sponsor, 2026-02-15; partner
  conversation with adjacent-practice partner, 2026-03-15;
  governance engagement Phase 2 signed, 2026-03-31.

Re-review dates
  2026-03-31 after Q1 close. 2026-04-15 after Phase 2 extension
  signed. 2026-07-15 at mid-year calibration. 2026-08-01 after
  firm communications. 2026-09-15 after review cycle.
```

The memo is one page in a monospace rendering at the firm's default page size; the scoring table at §2.4 is page 2 as allowed. The memo is for N's own file — not circulated. Chapter 2's note on privacy applies: do not share this artefact at the current firm unless the partner-sponsor relationship is explicitly open to it.

---

## Implementation

The learner implements the lateral-path decision tree for their own situation. Concretely:

1. **Transcribe the six rows (§2.1).** The five Chapter-2 paths plus Path 0 (stay firm-ladder course), each with a one-sentence description of what the path is. Hybrids either roll into their primary row or split with a suffix (5a / 5b) where the scoring would differ materially.
2. **Write a one-sentence self-read per discriminating question (§2.2).** Engagement cadence vs. long-horizon ownership; internal-politics appetite; technical / build depth; risk tolerance and runway. The self-read anchors the scoring to the learner's fit, not to the path's absolute desirability.
3. **Score all six rows on each discriminating question.** Scale +2 / +1 / 0 / −1 / −2. A learner scoring every path at +2 has not read the discriminating questions.
4. **Score all six rows on the two reality-check columns (§2.3).** Portfolio readiness (0–2) and named relationships (0–2). A row with 0 on either reality column is a 3-year plan, not a 6-month decision.
5. **Compute row totals and rank (§2.4).** Top two are the shortlist; top row is the lean. If the scoring surprised the learner, flag the surprise explicitly rather than re-scoring to the pre-exercise reading.
6. **Write the shortlist narrative (§2.5).** 150–200 words per top-two path, grounded in Chapter 2's "when this path is credible" check, naming the specific 6–12 month move concretely.
7. **Write three disconfirming observations for the top path (§2.6).** Each is a falsifier on a specific check date, not a hedge. "If it doesn't feel right" is not admissible; "If my partner sponsor does not confirm the manager case at the April calibration" is.
8. **Write three 6-month viability actions (§2.7).** Each action produces visible evidence by week 12. Passive actions ("send some emails") are rewritten until signal lands inside the 12-week window.
9. **Reconcile Path 0 explicitly (§2.8).** If Path 0 is the lean: two partner conversations and one engagement commitment that confirm the step is reachable. If a lateral is the lean: the specific firm-side promotion, sponsor conversation, or engagement opportunity that would make Path 0 compete.
10. **Compress to the one-page decision memo (§2.9).** Four named sections (scoring, shortlist narrative, disconfirming observations, viability test). One page in the learner's standard rendering; the scoring table may spill to a second page.

A learner implementation is ready to submit when all six rows are scored on the four discriminating questions plus the two reality-check columns, the scoring is against the learner's fit (per-question self-reads present), row totals and ranking are computed, the shortlist narrative is 150–200 words per path grounded in the "when this path is credible" check, three falsifiers with check dates are named for the top path, three dated viability actions produce visible signal by week 12, Path 0 is reconciled explicitly with named conversations and commitments, the one-page memo exists with four named sections, role titles only appear throughout, runway is stated as a specific month figure, and no unresolved research markers remain.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **The six rows are transcribed with one-sentence descriptions.** Five paths from Chapter 2 plus Path 0 (stay firm-ladder course from Chapter 1). Hybrids are either rolled into their primary row or split with suffix (5a / 5b).
2. **All six rows are scored on the four Chapter-2 discriminating questions.** Scale +2 / +1 / 0 / −1 / −2. Scoring is against the consultant's *fit*, not the path's absolute desirability — a one-sentence self-read per question documents the fit basis.
3. **All six rows are scored on the two reality-check columns.** Portfolio readiness (0–2) and named relationships (0–2). A row with 0 on either reality column is a 3-year plan, not a 6-month decision.
4. **Per-row totals are computed and the rows are ranked.** Top two are the shortlist; top row is the lean; the next two rows are visible to the memo.
5. **The shortlist narrative is 150–200 words per top-two path.** Each narrative grounds in Chapter 2's "when this path is credible" check; each names the specific 6–12 month move concretely.
6. **Three disconfirming observations are named for the top path.** Each is a falsifier (observable condition on a date), not a hedge ("if it doesn't feel right"). Each has a specific check date.
7. **Three 6-month viability actions are listed for the top path, each with a date.** Each action plausibly produces visible evidence by week 12.
8. **Path 0 is reconciled explicitly.** If lean: two partner conversations + one engagement commitment that confirms the step is reachable. If not lean: what specific firm-side promotion / sponsor conversation / engagement opportunity would make Path 0 compete with the lateral.
9. **The one-page decision memo exists with four named sections** (scoring, shortlist narrative, disconfirming observations, viability test). One page in the learner's standard rendering; scoring table may spill to a second page.
10. **No per-person names of colleagues or clients in the artefact.** Role titles only.
11. **Scoring surprise is honestly acknowledged.** If a path the learner had not pre-selected lands in the shortlist, the memo flags it rather than scoring it away. If no scoring surprise occurred, the learner either read themselves honestly before scoring or has not scored honestly — either is legitimate but the reading is named.
12. **If Path 4 is the lean**, the viability test pairs with the year-one P&L model from mod-110 ch 7 at least directionally.
13. **No unresolved `<!-- research-pending: ... -->` markers remain in the submission.**

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension. A pass is **22 / 30** with no zero in dimensions 1, 2, 4, 6, 7, or 9.

| # | Dimension | 0 = absent | 1 = shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Six rows transcribed** | <6 rows or Path 0 omitted | 6 rows without one-sentence descriptions | 6 rows with concise one-sentence descriptions each |
| 2 | **Chapter-2 four-question scoring** | Not done or wrong scale | Scored but not against learner's fit | +2/−2 scale, against learner's fit, with per-question self-read |
| 3 | **Reality-check columns** | Absent | One column | Portfolio readiness + named relationships, 0–2 scale, specific evidence |
| 4 | **Row totals and ranking** | Absent | Totals without ranking | Totals + top two shortlist + lean |
| 5 | **Shortlist narrative (top 2)** | Absent | One narrative or <75 words | 150–200 words per path, grounded in "when this path is credible" |
| 6 | **Disconfirming observations** | Absent or hedges | Specifics without check dates | Three falsifiers with check dates |
| 7 | **6-month viability actions** | Absent or passive | Actions without dates | Three dated actions, visible signal by week 12 |
| 8 | **Path 0 reconciliation** | Absent | Mentioned but not reconciled | Explicit reconciliation (lean or not) with named conversations / commitments |
| 9 | **One-page decision memo** | Absent | Spills to many pages | One page + allowed scoring page 2 |
| 10 | **Fit scoring, not desirability** | All +2s or random | Mixed | Every score has a one-line fit rationale |
| 11 | **Scoring surprise acknowledged or absence explained** | Not addressed | Mentioned | Treated as signal or explicitly flagged as absent |
| 12 | **Privacy discipline (role titles only)** | Named individuals | Mixed | Role titles only throughout |
| 13 | **Runway + risk acknowledged specifically** | Not addressed | Mentioned generically | Specific month figure + specific risk tolerance |
| 14 | **Pairing with Chapter 4 / Exercise 03 visible** | Not addressed | Mentioned | Explicit pointer: the top-path target becomes the 12-month plan target |
| 15 | **No unresolved markers at submission** | Multiple | One | Zero |

Score template:

```
Six rows transcribed                             /2
Chapter-2 four-question scoring                  /2
Reality-check columns                            /2
Row totals and ranking                           /2
Shortlist narrative (top 2)                      /2
Disconfirming observations (falsifiers)          /2
6-month viability actions                        /2
Path 0 reconciliation                            /2
One-page decision memo                           /2
Fit scoring, not desirability                    /2
Scoring surprise acknowledged                    /2
Privacy discipline                               /2
Runway + risk acknowledged specifically          /2
Pairing with Chapter 4 / Exercise 03             /2
No unresolved markers                            /2
                                               ────
Total                                           /30
```

---

## 5. Common mistakes

- **Scoring for absolute desirability, not fit.** "Path 4 sounds great so I'll score it +2 everywhere" is not a decision tree. The scoring is against the learner's situation — runway, risk tolerance, portfolio tilt, named relationships, specific pulls. A Path that scores −1 for the learner is not a bad path; it is just not their path this cycle. The per-question self-read in §2.2 is what forces fit scoring.
- **Writing confirmers instead of falsifiers.** "I'll have a great conversation with a transformation lead" is a confirmer. "If my first three in-house informational conversations come back with comp 30% below my current comp" is a falsifier. The exercise asks for falsifiers deliberately — confirmers are confirmation bias in a bullet point.
- **Hedges dressed up as falsifiers.** "If it doesn't feel right" is a hedge. "If my partner sponsor does not confirm the manager case at the April calibration" is a falsifier. Feeling is not falsifiable; a specific observable on a date is.
- **Six-month actions with first signal at month 5.** Chapter 2's rule is visible signal by week 12. "Send a few emails and see what happens" is too passive. "Four informational conversations with named in-house transformation leads over the next 12 weeks" produces signal by week 12 whether the conversations go well or poorly.
- **Omitting Path 0.** The null option is not optional in this exercise. Even for a learner who is sure they will leave the firm, naming what would make the firm-ladder course compete produces a cleaner lateral decision. A decision tree that skips Path 0 has not considered the strongest alternative.
- **Treating hybrids as one row.** A hybrid like Path 5-inside-Path-4 (specialist advisor operating independently) is genuinely a different fit from Path 5-inside-a-firm. Splitting the row (5a inside firm, 5b independent) surfaces this; collapsing them loses it. The worked example above splits only where the scoring would differ materially.
- **No runway number.** "Reasonable runway" is not runway. "6 months of liquid-asset reserve with no dependents and modest fixed-cost base" is runway. Path 4's Q4 scoring (−1 in the worked example) depends on this specific figure; without it, the scoring is unmoored.
- **Shortlist narrative that restates the scoring.** The 150–200 word narrative is where the pattern becomes legible to the learner (and to the pressure-test reader, if the stretch goal is taken). A narrative that says "Path 0 scored +10 because Q1=+2 Q2=+1..." is a restatement; a narrative that says "Path 0 is the lean because the current engagement portfolio is 3 quarters of the way to a manager case at a firm whose rubric reads as clearing at the September review" is a read.
- **No re-review dates.** A decision made in January 2026 and not re-opened until September 2026 is a decision made on January-2026 information. The memo's §2.7 and §2.8 name specific re-review dates (2026-02-15, 2026-03-15, 2026-04-15, 2026-07-15, 2026-08-01) so the decision is re-read when the falsifiers or confirmers arrive.
- **Named individuals in the artefact.** The memo is for the learner's own file. Role titles ("retail-sector partner sponsor," "former client CAIO") avoid the privacy problem. Partner, client, and peer names should not appear.
- **The scoring surprised the learner and they scored it away.** If the pre-exercise reading was "Path 1 obviously" and the scoring returns Path 5a in the top three, the correct move is to flag the surprise and let it influence the next engagement selection. The incorrect move is to re-score Path 1 upward to match the pre-reading. The exercise is worth less when the scoring is reverse-engineered to the lean.
- **No pairing with Exercise 03.** The decision tree chooses the target; the deliberate-practice plan (Exercise 03) allocates the 12-month calendar against the target. A memo that is written without a pointer to the plan tends to drift; a memo whose "lean" is treated as the 12-month plan's input stays live.
- **Taking the memo past only a sympathetic reader.** The stretch goal of walking the memo past two readers with different biases is where the pressure test adds real value — the firm-side peer will push for Path 0, the external contact will push for whichever lateral they are on, and the divergence between the two is often where the real reading lives. A memo pressure-tested only by someone who will agree with the lean is under-tested.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework 1.0.** The Path 5 (specialist AI governance advisor) viability conversation reads directly through `GOVERN-1.4` (organisational practices for risk oversight) and `MAP-1` (context, scope, deployment setting). A Path 5 lean that cannot demonstrate reading of the Framework is not a credible Path 5 lean. <https://www.nist.gov/itl/ai-risk-management-framework>

- **OWASP Machine Learning Security Top 10.** `ML09` (Output Integrity Attack) is the technical frame the governance surface targets; a Path 5 lean demonstrates fluency with the ML Top 10 shape at the advisory altitude without re-performing the technical depth. <https://owasp.org/www-project-machine-learning-security-top-10/>

- **MITRE ATLAS.** The specialist advisor's engagement surface — model-risk engagements, red-team commissioning, adversarial testing scoping — composes with ATLAS as the catalogue of patterns. A Path 5 lean reads ATLAS end-to-end; a Path 0 or Path 2 lean cites it when the governance-adjacent engagements call for it. <https://atlas.mitre.org/>

Sibling-track references (from Chapter 2) the memo points at when scoring lateral rows:

- [`ai-enablement-lead`](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning) — the Path 1 destination at level 45 on the AI Workforce ladder. The learner reads this track before Path 1 can be a credible lean.
- [`ai-augmented-team-manager`](https://github.com/ai-workforce-curriculum/ai-augmented-team-manager-learning) — the Path 2 destination at level 40 on the AI Workforce ladder.
- [`ai-engineering-manager`](https://github.com/ai-engineering-curriculum/ai-engineering-manager-learning) — the Path 3 destination at level 45 on the AI Engineering ladder.
- [`ai-risk-engineer`](https://github.com/ai-governance-curriculum/ai-risk-engineer-learning) and [`senior-ai-governance-architect`](https://github.com/ai-governance-curriculum/senior-ai-governance-architect-learning) — the Path 5 sibling-track depth references.

Chapter and intra-module anchors:

- `mod-112/01` — [the firm ladder under AI leverage](../../../../ai-augmented-consultant-learning/lessons/mod-112-career-ladder-and-next-step-positioning/01-the-firm-ladder-under-ai-leverage.md).
- `mod-112/02` — [the lateral-paths map](../../../../ai-augmented-consultant-learning/lessons/mod-112-career-ladder-and-next-step-positioning/02-lateral-paths-map.md) — the direct input to this exercise.
- `mod-110/07` — independent / fractional practice economics (the Path 4 realism check).
- [Exercise 01](../exercise-01-firm-ladder-positioning-self-review/SOLUTION.md) — upstream artefact; the two-ladder read and signal-gap plan feed this exercise.
- [Exercise 03](../exercise-03-deliberate-practice-plan-12-months/SOLUTION.md) — downstream artefact; the lean from this decision tree becomes the target in the 12-month plan.

Community anchors mentioned in Chapter 2 and worth checking against the learner's Path 4 assessment (the learner verifies current status at the time of the decision; these are not endorsements):

- Umbrex — <https://umbrex.com/>
- Catalant — <https://gocatalant.com/>
- GLG, Guidepoint, AlphaSights — <https://glginsights.com/>, <https://www.guidepoint.com/>, <https://www.alphasights.com/>
- Toptal Consulting, A-Team — <https://www.toptal.com/consulting>, <https://www.a.team/>
- Chief, Pavilion — <https://chief.com/>, <https://www.joinpavilion.com/>
- IMC USA (CMC credential) — <https://www.imcusa.org/>

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- The learner's actual runway number and fixed-cost base.
- The learner's actual named relationships on each path's ecosystem.
- The learner's actual engagement portfolio composition over the last 2–4 engagements.
- The learner's actual firm's published review rubric and timing.
- The learner's actual visa / immigration / family constraints that affect runway and location.

Downstream artefacts this memo feeds:

- [Exercise 03 — Deliberate-Practice Plan for the Next 12 Months](../exercise-03-deliberate-practice-plan-12-months/SOLUTION.md) reads the top path as the 12-month target; the six-track weighting in Exercise 03 depends on which path is the lean.
