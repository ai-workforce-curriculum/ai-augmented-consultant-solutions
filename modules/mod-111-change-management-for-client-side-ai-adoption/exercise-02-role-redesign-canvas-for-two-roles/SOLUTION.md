# Exercise 02 — Role-Redesign Canvas for Two Roles — Solution

> Reference solution for `mod-111-change-management-for-client-side-ai-adoption/exercise-02-role-redesign-canvas-for-two-roles`.
>
> This is a **design exercise with a runnable artifact**. The learner's deliverable is a role-redesign canvas for two specific roles from the workforce-impact map ([[workforce-impact-map]]), covering purpose, task mix, decision rights, skill profile, supervision, grading and pay, career pathway, hiring and reskilling, and governance of the AI assistants the redesigned role depends on. Grade on whether each canvas names *what the role is now for* (not just "what changed"), whether decision rights are explicit against the AI, whether the grading and career-path implications are reconciled with HR's existing grading framework, and whether the obligations under the EU AI Act (Articles 4, 14, 26(7)) and the national works-council statutes are addressed in the canvas rather than deferred.

---

## 1. Solution overview

A role-redesign canvas is not a job description. It is a change-management artifact that captures a specific before/after at role granularity, names what the redesigned role is *for*, specifies the decision rights the role holds over AI-assisted output, and surfaces the HR, grading, pay, career-path, hiring, and reskilling implications so that the AI Transformation Lead, HR business partner, and country legal counsel can execute against it. The canvas is what the works-council sits across the table from; the job description is what the role-holder eventually signs. Mixing the two produces an artifact that is neither.

Eight elements make a well-formed role-redesign canvas:

1. **Role identity and purpose statement.** One paragraph: the role's title (today and after redesign if different), the division/function it sits in, its reporting line, its purpose in a single sentence, and the one-sentence difference between the pre-AI purpose and the redesigned purpose. If the purpose statement is unchanged it must say so explicitly; a canvas that evades the purpose question has evaded the exercise.
2. **Task-mix before and after.** A side-by-side table: tasks today (from the workforce-impact map task inventory), hours/week baseline, hours/week after redesign, impact class (C/T/G/N/U), and a one-line reason. The task mix is the operational signature of the role; without it the canvas is a slogan.
3. **Decision rights against AI output.** The explicit catalogue: where the role is the decision-maker on AI-assisted output, where the role is the reviewer of record, where the role is bound by AI output, and where the role is required to disregard AI output. Decision rights are the Article 14 oversight implementation at the role level.
4. **Skill profile before and after.** The specific competencies added, removed, and retained. Each skill carries a proficiency level, a demonstration of proficiency, and whether it is a hiring bar, a reskilling target, or a continued-learning expectation.
5. **Supervision model.** Who supervises whom; what the supervisor samples; what the supervisor's cadence is; what tripwires escalate to the next tier. The supervision model is where Article 14 oversight is operationalised against the AI assistants the role uses.
6. **Grading, pay band, and career pathway.** The role's grade and pay band before and after, reconciled against HR's existing grading framework (internal job levelling, external benchmarks like Mercer or Willis Towers Watson where relevant). The career pathway: where this role grows into, and where it draws from.
7. **Hiring, reskilling, and transition path.** For each population of incumbents: the reskilling plan (modules, time, assessment), the hiring profile change for new entries, and the transition path for incumbents who do not reskill (including the statutory and collectively-agreed severance process where unavoidable).
8. **AI-system governance obligations the role depends on.** Named AI assistants the role uses, model-risk status of each, the oversight evidence the role generates (for Article 14 purposes), the Article 26(7) notification record for each, the Article 4 literacy requirement for the role, and the escalation path when the AI assistant fails.

Seven AI-specific role-redesign realities the discipline targets:

- **Redesign means the role has a new *purpose*, not just new *tasks*.** A claims handler whose first-draft correspondence is now AI-generated is *not* a "faster claims handler". Their purpose has shifted toward verification, explainability, and complex-case adjudication. Canvases that enumerate task changes without re-stating the purpose produce redesigned task bundles with stale role identities — unsustainable for HR, confusing for the role-holder, and unapprovable by a works-council.
- **Decision rights must be explicit against each AI assistant.** A role-holder who reviews AI-drafted output needs to know *when they can accept the draft as-is*, *when they must verify a specific claim against a specific source type*, *when they must redraft*, and *when they must disregard the AI output entirely* (for example, when the output falls into a prohibited-use category). Vague "human in the loop" language in a canvas produces a role-holder who defaults to accepting the draft.
- **Supervision is a function of the AI being supervised, not of the role.** A claims supervisor supervising five handlers who use three different AI assistants carries a different supervision burden than a supervisor overseeing five handlers who use one. The canvas names the AI assistants, not just the role.
- **Grading is how HR knows whether to pay the redesigned role more.** The new skills (model literacy, explainability, oversight, verification) may justify a grade uplift; without the uplift stated in the canvas, HR has no mandate to adjust pay, and the reskilling business case fails. A redesign that silently expands the role without a grading conversation is a pay-compression incident in waiting.
- **Reskilling is not training.** A canvas that treats reskilling as "complete three e-learning modules" has mis-sized the challenge. Reskilling for a redesigned role with a changed purpose requires practice, mentoring, assessment, and a period of supervised operation; the canvas carries the plan, not a module list.
- **Severance is a last resort, legally bounded, and visible in the canvas.** Where reskilling cannot absorb all incumbents, the canvas names the statutory and collectively-agreed severance process (not a fabricated process) and the country-level legal and HR owner of the process. Hiding severance under "transition" is dishonest; naming it explicitly is how a works-council trusts the canvas enough to agree to the redesign.
- **The canvas is a joint artifact.** Consultant drafts; HR validates against grading and precedent; country legal validates against statutory process; Transformation Lead validates against the overall change roadmap; works-council / employee representation sits across the table from the canvas and consults. A canvas that was never shown to any of these parties is a consultant document, not a redesign.

This solution carries the technique on two roles redrawn from the workforce-impact map in [[workforce-impact-map]]: **Claims Handler (personal lines)** and **Fraud Investigator / SIU Analyst**. The two are chosen deliberately: the Claims Handler role compresses (FTE falls) and redesigns toward verification / exception / explanation; the SIU Analyst role transforms (FTE flat to slightly up) and redesigns toward oversight and pattern discovery. The two canvases together exercise the full set of redesign patterns — compression with reskilling, transformation with specialisation — and are the two most important roles to redesign for the Meridian Mutual Holdings engagement because both intersect the planned AI-assisted claims fraud triage system.

The discipline instantiates **NIST AI RMF 1.0** `MAP-3.4` (impact on the rights, opportunities, and access of individuals affected by AI), `GOVERN-2.1` (roles and responsibilities for AI risk management documented — the decision-rights section is the role-level operationalisation), `GOVERN-3.2` (human oversight at AI-assisted decision points — the supervision model), and `MANAGE-1.3` (responses prioritised by impact — the explicit tripwires). It instantiates **EU AI Act** Article 4 (AI literacy), Article 14 (human oversight), Article 26(7) (worker information), Article 50 (transparency toward affected persons). It implements an operating-model control against **OWASP ML Top 10** `ML09` (Output Integrity Attack) via the decision-rights catalogue and the supervision model.

---

## 2. Worked answer

### 2.1 Canvas structure (template)

Both canvases below follow the same eight-section structure for consistency:

```
ROLE CANVAS — [Role name], [Division / Function]
Version: 0.x (draft for HR + works-council review)
Drafted by: Engagement team, under [consulting firm]
Validated by: Group HR BP (grading), Country Legal (statutory process),
               Group AI Transformation Lead (change roadmap)
Effective from: [date, pending works-council consultation outcome]

1. Role identity and purpose
2. Task mix before and after
3. Decision rights against AI
4. Skill profile before and after
5. Supervision model
6. Grading, pay band, career pathway
7. Hiring, reskilling, transition path
8. AI-system governance obligations the role depends on
```

### 2.2 Canvas 1 — Claims Handler, Personal Lines

```
ROLE CANVAS — CLAIMS HANDLER, PERSONAL LINES
Division: Group P&C, Personal Lines (Ireland, Germany, Netherlands,
          France, Spain; US P&C run-off book scope excluded).
Reporting line: Claims Team Leader → Claims Operations Manager →
          Head of Claims (Personal Lines) → Division COO.

1. Role identity and purpose
-------------------------------------------------------------------
Role title (today):    Claims Handler, Personal Lines (Grade C3).
Role title (redesigned): Claims Specialist, Personal Lines (Grade C3,
                        with a Senior stream at Grade C4 — see §6).

Purpose today:
  Resolve personal-lines motor and household claims end-to-end within
  policy and service-level commitments, with authority up to defined
  settlement limits and referral above.

Purpose after redesign:
  Own the fair, accurate, and explainable settlement of personal-lines
  claims where AI-assisted triage and drafting are the default
  first-pass, carrying decision authority on acceptance, modification,
  or rejection of AI-assisted output and personal authority on the
  exceptions and complex cases AI does not resolve.

Purpose delta — single sentence:
  The role moves from "doing claims work" to "deciding and explaining
  the outcome of AI-assisted claims work", with complex-case
  adjudication becoming a growing share of the role rather than an
  edge-case.

2. Task mix before and after
-------------------------------------------------------------------
Baseline is 100 hrs/month (approx one FTE, net of leave).
After redesign is also 100 hrs/month; the mix inside the 100 changes.

Task                                   Hrs/mo    Hrs/mo    Impact   Reason
                                       baseline  redesign  class
------------------------------------  ---------  --------  ------  ---------------------------------
FNOL triage and routing                   15        3        C     AI triage absorbs; exception
                                                                    cases flow back to handler.
Document intake and OCR-to-structured      8        1        C     IDP absorbs; handler verifies
 extraction                                                         exceptions.
Low-complexity claim adjudication         25        8        C     Rules engine + AI absorbs
 (motor own-damage < EUR 7,500,                                     straight-through portion;
 household contents < EUR 3,500)                                    exceptions remain.
Standard customer correspondence           10        2        C     AI drafts; handler verifies.
 drafting
Review and sign-off of AI-drafted          0        18        N     New dominant activity: per-
 correspondence and adjudication                                    category verification against
 recommendations                                                    source types.
Complex claim investigation (bodily       15        30        T     Headroom created by compressed
 injury, total-loss, disputed                                       tasks is spent on complex work.
 household, subrogation)
Fraud-flag follow-up where triggered       2        4        T     AI triage flags more cases per
 by AI triage                                                       handler; handler verifies
                                                                    before SIU escalation.
Customer explanation of AI-informed        0        10        N     Art 50 transparency; policy-
 decisions                                                          holder has a right to the
                                                                    reasoning, in plain language.
Policy-wording interpretation at           6        8        G     Edge cases become a larger
 claim edge-cases                                                   share because the easy claims
                                                                    are straight-through.
Coaching of newer handlers and             4        6        G     Senior stream grows coaching
 apprentices                                                        responsibility.
Continuing professional development        5        5        U     Statutory + CII / sector bodies'
 (CII, conduct)                                                     professional-standing cycle.
Team meetings, triage huddles,            10        5        T     Compresses with better AI-
 queue reviews                                                      informed queue management.
                                       ────────  ────────
Total hrs/mo                              100       100

Role-level FTE delta at the role group:    −30% at the role group
(per [[workforce-impact-map]] §2.3). Interpretation: the redesigned
role is a smaller team of specialists per team leader, not a smaller
amount of work per handler.

3. Decision rights against AI
-------------------------------------------------------------------
The AI assistants in scope for the role are:
  A1 — Claims triage / severity-coding model (internal narrow-purpose,
       candidate Annex III §5 — pending classification by counsel).
  A2 — Claims correspondence drafting assistant (firm-approved LLM,
       tenant-isolated; from mod-108 vendor-selection matrix).
  A3 — Fraud-triage model (feeds SIU; handler sees the flag).

Decision right                         A1           A2           A3
                                       (triage)     (drafting)   (fraud flag)
-------------------------------------  -----------  -----------  ------------
Can the handler accept the AI output   Yes, within  Yes, after   N/A — flag
 without additional verification?      policy       per-category routes to SIU
                                       authority    source        for case
                                       limit and    check;        prioritisation.
                                       audit log.   handler is
                                                    reviewer of
                                                    record.
Can the handler modify the AI          Yes.         Yes, with     N/A.
 output?                                            an edit log.
Must the handler verify specific        Yes:        Yes:          N/A.
 claims against a specific source      claimed       per-category
 type?                                 damages       policy
                                       vs policy    (mod-109/01):
                                       terms;       figures Cat 1,
                                       prior-claims  quotes Cat 2,
                                       history.     citations Cat 4.
Can the handler reject the AI          Yes, with    Yes.          N/A — the
 output in favour of their own         a recorded                  flag is
 decision?                             reason.                     advisory
                                                                   until SIU
                                                                   decides.
Must the handler disregard the AI       Yes, when   Yes, when     N/A.
 output?                               policy       the output
                                       cover is at  requires a
                                       issue        regulatory
                                       (routes to   citation the
                                       senior       handler
                                       handler or    cannot
                                       technician). verify.
Does the handler sign the outcome?     Yes, under   Yes, under    N/A — SIU
                                       their own    their own     signs; but
                                       authority.   authority.    handler
                                                                  signs the
                                                                  disposition
                                                                  of the flag
                                                                  (pursued /
                                                                  released).
Is the AI output bound on the           No — the    No.           N/A.
 handler?                              handler is
                                       the
                                       decision-
                                       maker.

Supporting principle: AI output is never bound on the handler. Any
clause, product, or system that purported to make the AI output
binding would fall outside Article 14 oversight and would be
unlawful for an Annex III candidate system.

4. Skill profile before and after
-------------------------------------------------------------------
Added for the redesigned role:
  S1 — Model literacy proportionate to Art 4: understands what the
       claims triage and drafting assistants are and are not
       capable of; can describe to a customer why the triage made
       a decision in plain language.
       Proficiency: Working. Demonstration: pass a 90-minute
       scenario-based assessment co-designed with Compliance.
       Hiring bar? For new hires to the redesigned role, yes.
       Reskilling target for incumbents? Yes, by month 6 of the
       transition.
  S2 — Per-category verification practice: executes the per-
       category verification policy against claim figures, quotes,
       and citations in AI-drafted correspondence.
       Proficiency: Competent. Demonstration: QA-sample 10 cases
       with defect rate ≤ 5%.
       Hiring bar? No — trained in post.
       Reskilling target? Yes, by month 3.
  S3 — Explainability communication: translates AI-informed
       decisions into customer-facing language without introducing
       inaccuracy.
       Proficiency: Competent. Demonstration: 20 recorded
       explanations reviewed by supervisor with pass mark.
       Reskilling target? Yes, by month 6.
  S4 — Complex-case adjudication: bodily-injury, subrogation,
       total-loss, disputed cover.
       Proficiency: Working (C3), Competent (C4 senior stream).
       Demonstration: case portfolio with supervised sign-off.
       Reskilling target? Yes, continuous — a share of handlers
       progress to the C4 senior stream through this path.

Retained from today:
  S5 — Insurance product knowledge (personal-lines wordings and
       endorsements across the five EEA markets).
  S6 — Regulatory conduct (IDD, consumer-duty, complaint-handling).
  S7 — Customer-handling (empathy, de-escalation, vulnerable-customer
       protocols).
  S8 — Service-level discipline (case ageing, prioritisation).

Removed or materially de-emphasised:
  Deep manual-OCR and document-handling skill. Retained as
  exception skill, de-emphasised as core.
  Boilerplate correspondence drafting. Retained as exception skill.
  Manual triage queue management. Largely replaced by AI-informed
  queue tooling; retained for exceptions.

5. Supervision model
-------------------------------------------------------------------
Line supervision:
  Claims Team Leader supervises 6-8 Claims Specialists post-
  redesign (vs 10-12 Claims Handlers pre-redesign). Span of
  control narrows because remaining work is on average more
  cognitive and requires more coaching.

Sample what, at what cadence:
  - 5% of all claim decisions where A1 or A2 was used, reviewed
    against the per-category verification policy; weekly sample
    by Team Leader.
  - 100% of claim decisions > EUR 25,000 regardless of AI use;
    sign-off by Team Leader.
  - 100% of claim decisions where the handler rejected the AI
    output; Team Leader reviews the reason log monthly.
  - 10% of customer-facing explanations of AI-informed decisions;
    reviewed by Team Leader monthly.
  - Random 2% independent-assurance sample by Claims QA function;
    monthly.
  - Annual skills re-assessment by HR L&D against S1-S4.

Tripwires:
  - Defect rate on sampled per-category verification > 10% in any
    month → sample intensifies to 20% and training refresh is
    triggered.
  - Handler's AI-accept rate > 95% sustained over two months →
    supervisor conversation and recalibration (too-accepting
    pattern).
  - Handler's AI-reject rate > 40% sustained over two months →
    supervisor conversation (model is drifting or handler needs
    recalibration).
  - Customer complaint trend tied to AI-informed decisions
    exceeds 10% over sector-benchmark baseline → escalation to
    Compliance and model-risk.
  - Any Article 14 oversight failure (handler was unable to
    intervene when required) → immediate suspension of the
    specific AI assistant for the specific pattern, model-risk
    engagement, Compliance notification.

6. Grading, pay band, career pathway
-------------------------------------------------------------------
Grading before:
  Grade C3 (operator / specialist tier).
  Pay band: EUR [band] per year across the five EEA markets with
  local indexing (band supplied by Group Reward; this canvas
  carries the band ID, not the amount).

Grading after:
  Grade C3 for the Claims Specialist stream.
  Grade C4 for the Senior Claims Specialist stream (new senior
  tier within the role family, accessible via S4 complex-case
  adjudication proficiency).

Pay implications:
  C3 band is unchanged. The HR grading rationale: the redesigned
  task mix is the same grade of cognitive complexity
  on average — more verification and explanation, less rote
  processing.
  C4 band exists today; the new path is that a share of C3 Claims
  Specialists progress to C4 within 18-36 months via the complex-
  case adjudication path. HR expects ~15-20% of the post-redesign
  C3 population to reach C4 over the horizon (the exact share
  depends on business volume of complex cases).

Career pathway in:
  - Apprentice / Claims Assistant (C2).
  - Lateral from Customer-Service Agent (FNOL) after S1-S3
    reskilling.
  - External hire with insurance background and S1 (model
    literacy) hiring bar.

Career pathway out:
  - Senior Claims Specialist (C4, same role family).
  - Claims Technician / Complex-Case Specialist (C5, after
    deepened S4).
  - Claims Team Leader (C4 management track).
  - Fraud Investigator / SIU Analyst (specialty lateral, requires
    SIU training) — note the cross-reference to §2.3.
  - Compliance / Conduct Officer (lateral, requires Compliance
    training).

7. Hiring, reskilling, transition path
-------------------------------------------------------------------
Incumbent population:
  ~X FTE across five EEA markets at role-group baseline (learner
  supplies X). Workforce-impact map predicts ~−30% role-group
  FTE over 36 months.

Reskilling plan (incumbents):
  Month 0  — notification to incumbents + works-council /
             employee-representation briefing per country statute
             (see §8).
  Months 1-3 — S2 (verification practice) and the first half of
              S1 (model literacy). Mix of e-learning, instructor-
              led practice, supervised cases.
  Months 4-6 — S3 (explainability) and remainder of S1. Shadowing
              and recorded explanations.
  Months 6-12 — supervised operation on live cases with 10% QA
              sample.
  Months 12-18 — formal reassessment; progression to full C3
                proficiency or extended supervision.
  Years 2-3 — opt-in path to S4 (complex-case adjudication) for
              C4 progression.

Reskilling take-up expectation:
  70-80% of incumbents take the reskilling path. Country variance
  is material; the specific take-up target is set per country by
  the division HR BP with the local works-council / employee
  representation.

Hiring profile change (new entries to the role):
  S1 model literacy as a hiring bar.
  Prior insurance experience preference weighted toward claims and
  conduct / complaint handling.
  Degree requirement unchanged.
  Starting training scaled down by one quarter because new hires
  arrive with S1 at the hiring bar.

Transition path for incumbents who do not reskill (voluntarily
 or because reskilling does not succeed):
  Priority 1: internal redeployment to adjacent roles with
   equivalent grade (Customer Service exception handling,
   Complaint Handling, Policy Operations exception management,
   apprentice coaching, QA).
  Priority 2: assisted-mobility to other Group functions.
  Priority 3: voluntary severance per each country's statutory
   and collectively-agreed process.
  Priority 4: compulsory severance only after priorities 1-3 are
   demonstrably exhausted and only through the statutory process
   under country Legal and HR oversight.

Country-specific statutory process owners:
  - Ireland: Group HR (Ireland), Group ER, Group Legal (counsel of
    record for ICE Act 2006 obligations).
  - Germany: DE Country HR, Betriebsrat (BetrVG §§90-92 covered;
    timing determined by works-council engagement).
  - France: FR Country HR, CSE (code du travail L.2312-8 et seq.).
  - Netherlands: NL Country HR, Ondernemingsraad (WOR Art 25).
  - Spain: ES Country HR, comité de empresa (ET Art 64).

8. AI-system governance obligations the role depends on
-------------------------------------------------------------------
AI assistant   Model-risk       Oversight evidence      Art 26(7)      Art 4 literacy    Escalation
               status           the role generates      status         requirement       path on
                                                                                         failure
------------  -------------    --------------------    -------------  ----------------  ---------------
A1 — Claims    Pending Annex    Decision log +         Notification    S1 at proficiency Team Leader →
 triage        III classific-    reason log on each     complete to     Working;          Operations
               ation; TEVV      AI accept, modify,     affected        Art 4 evidence    Manager → Head
               sign-off per     reject, disregard.     workforce via   collected via     of Claims →
               model-risk       Sample reviewed by     works-council  reskilling plan.  Compliance →
               before pilot;    Team Leader.           consultation.                     Model-risk →
               post-market                                                                AI Council.
               monitoring
               mandatory.
A2 — Claims    Not Annex III    Per-category           Covered by     S1 at proficiency Team Leader →
 drafting      candidate at     verification log       engagement-     Working; S3       Operations
               current          per claim; edit log;   wide notice;    assessment.       Manager → Head
               posture (firm-   reviewer of record     specific                          of Claims →
               approved         discipline.            individual                         Compliance.
               LLM, narrow                             notifications
               use); governed                          not required.
               by mod-108
               tool-selection
               matrix.
A3 — Fraud     Pending Annex    Disposition log       Notification   Awareness-level    Handler flags
 triage        III classific-   on each flag           complete.      only; SIU owns    to SIU → SIU
               ation; TEVV      (pursued / released    Separate       deep literacy.    accepts /
               and Art 14      with reason).          notification                      returns →
               engagement by                           to SIU team.                     Compliance if
               SIU                                                                      pattern.
               (primary) +
               claims
               (secondary).

Art 14 operational requirement:
  The role-holder has the capacity to intervene in the AI output
  (accept, modify, reject, disregard). Tools must present the AI
  output with the source evidence and confidence signal needed to
  intervene meaningfully. If a tool prevents intervention, the
  tool is suspended pending reconfiguration.

Model-risk partnership:
  Any pattern the role-holder observes that suggests drift (false-
  positive clusters, systematic under-valuation, systemic bias)
  is logged and routed to the Model-Risk function. The role-holder
  is NOT required to diagnose the model; they are required to
  escalate the pattern.
```

### 2.3 Canvas 2 — Fraud Investigator / SIU Analyst

```
ROLE CANVAS — FRAUD INVESTIGATOR / SIU ANALYST
Division: Group P&C, Special Investigations Unit (Group-level
          function reporting into Group Chief Risk Officer, with
          dotted-line support to divisional Heads of Claims).
Reporting line: SIU Team Leader → SIU Head → Group CRO.

1. Role identity and purpose
-------------------------------------------------------------------
Role title (today):      Fraud Investigator / SIU Analyst (Grade C4).
Role title (redesigned): Senior Investigator (C4) / Investigations
                        Lead (C5 — existing grade, slightly expanded
                        remit). New side-stream: Fraud Model Steward
                        (C4, data-literacy-heavy) for 1-2 FTE within
                        the SIU.

Purpose today:
  Detect, investigate, and refer fraud in personal and SME P&C
  claims using rule-based scoring, investigator judgement, and
  documentary evidence, to protect the Group's loss ratio and
  comply with statutory reporting obligations.

Purpose after redesign:
  Direct, verify, and continuously improve the Group's AI-assisted
  fraud triage pipeline, while retaining personal authority on
  investigation, interview, documentary evidence synthesis, case-
  file build, and referral; feed structured model-feedback to the
  Data Science and Model-Risk functions to keep the pipeline fair,
  accurate, and compliant with Article 14 oversight.

Purpose delta — single sentence:
  The role moves from case-level investigator to pipeline-level
  director + case-level investigator on the cases AI triage
  surfaces and on the proactive patterns investigators find on
  their own.

2. Task mix before and after
-------------------------------------------------------------------
Baseline is 100 hrs/month (approx one FTE).

Task                                   Hrs/mo    Hrs/mo    Impact   Reason
                                       baseline  redesign  class
------------------------------------  ---------  --------  ------  ---------------------------------
Manual rules review and threshold        12         3        C     AI triage replaces the rules-
 tuning                                                             scoring layer; investigator
                                                                    steps back from rule tuning.
Case prioritisation from flagged         10         4        T     AI prioritises; investigator
 pool                                                               reviews and over-rides on
                                                                    judgement.
Interview planning and conduct           20        20        U     Judgement-heavy; unchanged.
Documentary evidence gathering           18         8        T     AI-assisted summarisation
 and synthesis                                                      compresses; investigator
                                                                    verifies against primary source.
Network / ring analysis                   8        12        G     Graph analytics widens the
                                                                    surface area the investigator
                                                                    can cover.
Case-file build and referral              8         5        T     AI-assist drafts first-pass
 package                                                            file; investigator reviews, signs.
Audit of AI-driven fraud triage           0         10        N     Art 14 oversight; false-
 decisions (false-positives,                                        positive review; recoverability
 recoverability)                                                    monitoring.
Model-feedback loop to Data Science       0         10        N     Structured observations on
 / Model-Risk                                                       feature drift, cluster shifts,
                                                                    subgroup effects.
Proactive-fraud scheme detection          6        12        G     Time freed from rules tuning
                                                                    reinvested in pattern discovery.
Supervisory / regulatory reporting        4         4        U     Statutory; unchanged.
Continuing professional development       4         4        U     IFIG / professional-standing
                                                                    cycle.
Internal training (upskilling
 claims handlers on fraud flags)          2         4        G     Expanded internal training due
                                                                    to AI-assisted flow.
Team meetings and casework review         8         4        T     Compresses with better case
                                                                    dashboards.
                                       ────────  ────────
Total hrs/mo                              100       100

Role-level FTE delta at the role group:
  +3% (approximately flat) per [[workforce-impact-map]] §2.3.
  Interpretation: the SIU retains or slightly grows headcount,
  with internal re-weighting toward a new Fraud Model Steward
  side-stream and continued investigator depth on complex cases.

3. Decision rights against AI
-------------------------------------------------------------------
AI assistants in scope:
  A3 — Fraud-triage model (internal narrow-purpose, candidate
       Annex III §5 — pending classification by counsel).
  A4 — Documentary-evidence summarisation assistant (firm-approved
       LLM, tenant-isolated).
  A5 — Network / graph-analytics tool (vendor model; vendor is in
       the mod-108 vendor-selection matrix with DPA redline).

Decision right                         A3           A4           A5
                                       (triage)     (evidence)   (graph)
-------------------------------------  -----------  -----------  ------------
Can the investigator accept the AI     Yes, with    No — always   Yes, with
 output without additional             a logged     verify        a logged
 verification?                         reason;      summaries     reason.
                                       always      against source
                                       reviewable  documents.
                                       at the
                                       audit layer.
Can the investigator modify the AI     Yes, with    Yes.          Yes.
 output?                               an edit
                                       log.
Must the investigator verify           Yes: at      Yes, every    Yes: any
 specific claims against specific      case open    quoted        identified
 source types?                         (claimant    passage       connection
                                       history,    against        verified
                                       prior       source         against
                                       claims,     document       primary
                                       internal    (Cat 2 per      source.
                                       intel).     mod-109/01).
Can the investigator reject the AI     Yes.         Yes.          Yes.
 output?
Must the investigator disregard the    Yes, when   Yes, when     Yes, when
 AI output?                            protected   the output    the output
                                       character-   references    includes
                                       istics       inadmissible connections
                                       correlation  evidence.    based on
                                       is surfaced                  prohibited
                                       (fairness                   source
                                       escalation).                 data.
Does the investigator sign the         Yes, under   Yes, under    Yes, under
 outcome?                              their own    their own     their own
                                       authority.   authority.    authority.
Is the AI output bound on the           No.         No.           No.
 investigator?

Protected-characteristic clause:
  The investigator is required to disregard any AI output whose
  pattern depends on a protected characteristic (direct or proxy)
  and to escalate the pattern to Fairness / Model-Risk / Compliance.
  This clause is non-negotiable and is the operational expression
  of the sector's anti-discrimination obligations.

4. Skill profile before and after
-------------------------------------------------------------------
Added for the redesigned role:
  S1 — Model literacy (as in Canvas 1 §4), at Competent level for
       Senior Investigator and Expert level for Fraud Model
       Steward side-stream.
  S2 — Graph analytics proficiency (Working to Competent) using
       A5 vendor tool.
  S3 — Oversight and false-positive analysis practice (new): the
       discipline of reviewing AI-driven fraud flags for pattern
       correctness, subgroup effect, and recoverability.
       Proficiency: Competent. Demonstration: monthly review
       portfolio with QA sign-off.
  S4 — Model-feedback practice: translating investigator
       observations into structured feedback for Data Science and
       Model-Risk.
       Proficiency: Competent.
  S5 — Fairness and anti-discrimination screening: recognising
       and escalating patterns that depend on protected
       characteristics.
       Proficiency: Competent — this is a hiring and reskilling
       bar.

Retained from today:
  S6 — Interviewing (claimant, third-party, witness).
  S7 — Evidence synthesis and case-file build.
  S8 — Fraud typology knowledge (motor staged collision, household
       inventory inflation, injury exaggeration, organised rings).
  S9 — Statutory reporting (SARs, law-enforcement liaison).
  S10 — Chain-of-custody discipline.
  S11 — Court / tribunal evidence standards.

Removed or materially de-emphasised:
  Manual rules tuning as a core skill (de-emphasised).
  Spreadsheet-only case prioritisation.

5. Supervision model
-------------------------------------------------------------------
Line supervision:
  SIU Team Leader supervises 4-6 Senior Investigators / 1-2 Fraud
  Model Stewards post-redesign (vs 6-8 Investigators pre-redesign).

Sample what, at what cadence:
  - 100% of AI-triage-sourced cases referred to law enforcement,
    reviewed by Team Leader.
  - 10% of AI-triage-sourced cases closed as "pursue" or
    "release" reviewed monthly by Team Leader.
  - 10% of A4 (evidence) summarisations verified against source
    by Team Leader.
  - 100% of investigator over-rides of AI triage (promotions or
    demotions of priority) reviewed quarterly for pattern.
  - Monthly joint review by SIU Team Leader + Fraud Model Steward
    + Data Science on triage-model performance (false-positive
    rate, false-negative rate, subgroup effect).
  - Annual independent review by Internal Audit.

Tripwires:
  - Triage model's false-positive rate rises >15% above baseline
    for two consecutive months → model-risk notification + Team
    Leader review of all affected cases.
  - Subgroup effect detected (differential false-positive rate
    by any protected or proxy characteristic) → immediate
    notification to Compliance + Model-Risk + Group DPO +
    Group D&I; model paused pending review.
  - Investigator over-ride rate on triage > 50% sustained →
    retraining investigator OR retraining model, depending on
    pattern.
  - Any Article 14 oversight failure → immediate suspension of
    affected flow, Compliance and model-risk engagement.
  - Reduction in actual fraud recovery > 20% vs sector benchmark
    → joint review with Claims and Finance (triage may be
    over-filtering).

6. Grading, pay band, career pathway
-------------------------------------------------------------------
Grading before:
  Grade C4 (Fraud Investigator / SIU Analyst).

Grading after:
  Grade C4 — Senior Investigator stream (majority of population).
  Grade C4 — Fraud Model Steward stream (new, data-literacy
  heavy; same grade, different competency profile).
  Grade C5 — Investigations Lead (existing grade, remit slightly
  broader).

Pay implications:
  C4 band is unchanged in grade; HR confirms the redesigned
  skill profile (S1-S5) justifies the C4 grade rather than an
  uplift. Fraud Model Steward may attract a market-premium
  retention element (data-literacy talent is scarce); the
  premium is approved by Group Reward on a case-by-case basis.

Career pathway in:
  - Claims Specialist (C3 Senior stream) with S5 proficiency
    (see Canvas 1).
  - Claims Technician (C5) lateral.
  - External hire from police / financial-crime function
    (common and encouraged for Senior Investigator).
  - External hire from data-analytics background with
    financial-services experience for Fraud Model Steward.

Career pathway out:
  - Investigations Lead (C5).
  - Head of SIU (C6).
  - Model-Risk Analyst (C5 lateral) — a noteworthy pathway for
    Fraud Model Stewards.
  - Compliance / Conduct Officer (lateral).
  - External move to law-enforcement financial-crime unit.

7. Hiring, reskilling, transition path
-------------------------------------------------------------------
Incumbent population:
  ~Y FTE (learner supplies Y from workforce-impact map §2.2).

Reskilling plan:
  All incumbents — S1 (model literacy at Competent), S3 (oversight
   practice), S4 (model-feedback practice), S5 (fairness screening)
   over 12 months.
  Side-stream selection — 1-2 incumbents per SIU team per
   country, chosen for data literacy, trained to Expert in S1
   and Working-to-Competent in S2 over 18 months to become
   Fraud Model Stewards.
  Investigations Lead stream — selected incumbents reskilled
   toward C5 remit (broader portfolio accountability, external
   stakeholder engagement, cross-division casework).

Hiring profile change:
  Senior Investigator: S5 as hiring bar; S1 hiring bar at
  Working, reskilled to Competent; prior
  investigative experience strongly preferred.
  Fraud Model Steward: S1 at Expert, S2 at Working, strong
  analytical skill, prior financial-services experience
  preferred; data-science or risk-analytics background is
  accepted.

Transition path for incumbents who do not reskill:
  Priority 1: internal redeployment to Claims Specialist Senior
   stream (C4), Compliance Officer (lateral), QA, apprentice-
   coaching.
  Priority 2: assisted-mobility across Group.
  Priorities 3-4: voluntary / compulsory severance per country-
   statutory process.
  Note: absolute population is small; transition pressure is
  lower than Claims Specialist population.

Country-specific statutory process owners: as in Canvas 1 §7.

8. AI-system governance obligations the role depends on
-------------------------------------------------------------------
AI assistant   Model-risk       Oversight evidence      Art 26(7)      Art 4 literacy    Escalation
               status           the role generates      status         requirement       path on
                                                                                         failure
------------  -------------    --------------------    -------------  ----------------  ---------------
A3 — Fraud     Annex III        Triage audit log;      Notification    S1 Competent      Team Leader →
 triage        candidate;       false-positive         complete to     (investigator);   SIU Head →
               TEVV before     review log;            affected        Expert (Fraud     Model-Risk →
               pilot; post-    disposition log;       workforce via   Model Steward).  Compliance →
               market          over-ride log;         works-council  Scenario-based    AI Council. For
               monitoring      subgroup-effect        consultation    assessment co-    protected-
               mandatory;      notification            prior to       designed with     characteristic
               fairness       trigger.                pilot and       Compliance.      effect: Group
               audit                                   go-live.                        DPO + Group D&I
               mandatory                                                                also notified.
               before
               go-live and
               annually
               thereafter.
A4 — Evidence  Not Annex III   Verification log       Engagement-     S1 Working;       Team Leader →
 summar-       candidate at     per summary;          wide notice     per-category      SIU Head.
 isation      current          edit log;             covers the      verification
               posture; firm-   source-citation log.   role.          certification.
               approved LLM;
               narrow-use
               governance
               under mod-108.
A5 — Network   Vendor model;   Connection-            Notification    S2 Working for   Team Leader →
 / graph       vendor DPA      verification log;      complete.       graph analytics;  SIU Head →
 analytics     per mod-108;                            Vendor change  S5 Competent     Model-Risk +
               DPA redline     suspicion-log on       requires        for fairness.    Procurement +
               must be         any prohibited-        notification                     Group CISO.
               complete        source dependency.      refresh.
               before use
               expands beyond
               pilot.

Art 14 operational requirement:
  As in Canvas 1 §8.

Model-risk partnership:
  Fraud Model Steward is the dedicated channel to Model-Risk and
  Data Science on triage-model performance. Senior Investigators
  feed observations through the steward rather than directly, to
  keep the feedback structured.
```

### 2.4 Side-by-side comparison

```
BOTH ROLES AT A GLANCE
                                      Claims Specialist          Senior Investigator /
                                      (Personal Lines)           Fraud Model Steward
------------------------------------  -------------------------  ---------------------------
Role-level FTE delta (36 mo)          −30% (role compresses)     +3% (role transforms,
                                                                   grows slightly)
Grade before → after                  C3 → C3 / C4 (new senior   C4 → C4 / C4 (new side-
                                       stream)                     stream) / C5 (existing)
Purpose delta                         From "do claims" to        From "investigate cases"
                                       "verify and explain        to "direct the pipeline +
                                       AI-assisted claims"        investigate complex cases"
Dominant new activity                 Review and sign-off of     Audit of AI-driven triage +
                                       AI-drafted output         model-feedback loop
Dominant new skill                    Model literacy +           Fairness/subgroup screening +
                                       per-category               model-feedback practice
                                       verification
Supervisor span of control            Narrows (10-12 → 6-8)      Narrows (6-8 → 4-6)
AI assistants depended on             A1 triage (Annex III?),    A3 triage (Annex III?),
                                       A2 drafting (LLM)         A4 evidence (LLM), A5
                                                                 graph (vendor)
Dominant oversight obligation         Art 14 + Art 50 trans-     Art 14 + fairness audit +
                                       parency + per-category     structured model-feedback
                                       verification
Dominant works-council trigger        FTE reduction + task        Role grading change for
                                       reassignment              side-stream + data use
Transition risk (ordinal 1-5)         4 — significant pop'n      2 — small pop'n, mostly
                                       affected, reskilling       reskills, side-stream is
                                       capacity is the            net additive
                                       bottleneck
```

### 2.5 Joint governance + obligations checklist

```
JOINT CHECKLIST — complete before either canvas moves to works-
council / employee-representation consultation.

□ Canvas validated by Group HR BP (grading reconciled against the
  Group's grading framework; pay-band changes signed off by
  Group Reward).
□ Canvas validated by country Legal in each of Ireland, Germany,
  France, Netherlands, Spain (statutory process tested).
□ Canvas validated by Group AI Transformation Lead (change
  roadmap consistency with [[client-ai-use-policy-exhibit]] and
  [[workforce-impact-map]]).
□ Canvas validated by Group Compliance (Art 4, Art 14, Art 26(7),
  Art 50 obligations reflected).
□ Canvas validated by Model-Risk (AI-assistant governance
  obligations reflected; TEVV scope aligned).
□ Canvas validated by Group DPO (GDPR obligations reflected; any
  Art 22 implications surfaced).
□ Canvas validated by Group D&I (anti-discrimination safeguards
  present; fairness tripwires present).
□ Canvas routed to Group Internal Audit for independent review.
□ Reskilling budget approved by Group HR + Group Finance.
□ Works-council / employee-representation briefing scheduled per
  jurisdiction.
□ Internal communication plan drafted by Group Comms.
□ Canvas version pinned, dated, signed by Group AI Council chair.
□ Next review date set; tripwires published to the AI Council
  dashboard.
```

---

## Implementation

The learner implements a role-redesign canvas for two specific roles drawn from the workforce-impact map ([[workforce-impact-map]]). Concretely:

1. **Fix the canvas structure (§2.1).** Eight-section template: role identity + purpose statement; task-mix before/after; decision rights against AI output; skill profile before/after; supervision model; grading, pay band, and career pathway; hiring, reskilling, and transition path; AI-system governance obligations. The same structure is used for both canvases so they can be read side by side.
2. **Write Canvas 1 — a compressing role (§2.2).** Claims Handler (personal lines) or an equivalent role whose FTE falls and whose redesign direction is verification / exception / explanation. Before/after purpose statement with a one-sentence delta. Task-mix table with hours/week baseline, hours/week after redesign, impact class (C/T/G/N/U), and a one-line reason per task. Totals reconcile across the before and after columns.
3. **Write Canvas 2 — a transforming role (§2.3).** Fraud Investigator / SIU Analyst or an equivalent role whose FTE holds and whose redesign direction is oversight and pattern discovery. Same eight sections. The two canvases must be materially different redesign patterns — two canvases that read as the same role in different words fail the submission.
4. **Populate the decision-rights catalogue in each canvas.** Accept, modify, verify, reject, disregard, and sign per named AI assistant. The catalogue is the Article 14 oversight implementation at role level; "the role-holder has human oversight" is not an implementation.
5. **Build the skill profile with proficiency levels and demonstrations.** Each added skill names a proficiency level and a way to demonstrate it. Each skill is tagged as a hiring bar, a reskilling target, or a continued-learning expectation.
6. **Specify the supervision model with cadences and tripwires.** Supervisor, sampling rule, cadence, measurable tripwires (defect rates, over-ride rates, complaint trends), and escalation route. Supervision is a function of the AI being supervised, not of the role — the AI assistants are named.
7. **Reconcile grading, pay, and career pathway.** Before/after grade and pay band against HR's framework; career-path in and career-path out both named. If pay changes, the HR basis for the change is stated; "Grading TBC" is a failed submission.
8. **Draft the reskilling and transition path within each canvas.** Time-bound structure (Months 0, 1-3, 4-6, 6-12, 12-18) with assessment points. Severance named per jurisdiction where incumbents cannot be absorbed, with statutory and collectively-agreed processes referenced.
9. **Fill the AI-system governance obligations table.** Per named AI assistant: model-risk status, oversight evidence the role generates, Article 26(7) notification record, Article 4 literacy requirement, and the escalation path when the AI assistant fails.
10. **Produce the side-by-side comparison (§2.4) and joint governance + obligations checklist (§2.5).** The side-by-side surfaces the compression vs transformation pattern; the checklist names HR, country Legal, Transformation Lead, Compliance, Model-Risk, DPO, D&I, and Internal Audit as validators, with roles (not individuals) as owners. A fairness clause is present where the role touches customer decisioning.

A learner implementation is ready to adopt when both canvases are present and materially distinct, all eight sections are populated (no "TBD by HR"), decision rights are explicit per named AI assistant, every added skill carries a proficiency level and a demonstration, supervision cadences and tripwires are measurable, grading is reconciled against HR's framework, severance is named per jurisdiction where applicable, the AI-system governance table is complete for every named AI assistant, the joint checklist lists role-level validators, and the fairness clause is present wherever the role touches customer decisioning.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **Two canvases are present and distinct.** The two roles have materially different redesign patterns (one compression, one transformation; or two different patterns). Two canvases that read as the same role in different words fail the submission.
2. **Each canvas carries all eight sections.** No section is empty; no section is "TBD by HR". A canvas with any section missing is incomplete.
3. **Purpose statements are explicit, before and after, with a one-sentence delta.** A canvas whose purpose statement is a slogan ("AI-powered claims specialist") has evaded the exercise.
4. **Task mix before and after sums to the same monthly hours.** The redesign re-weights hours; it does not add hours. If the after-total exceeds the before-total without an explicit commentary, the canvas has miscounted.
5. **Decision rights are specified against each named AI assistant.** The decision-rights table lists accept, modify, verify, reject, disregard, and sign at minimum. A canvas that says "the role-holder has human oversight" without specifying what oversight means has mis-read Article 14.
6. **Skill profile is before/after with proficiency levels and demonstrations.** Each added skill names a proficiency level and a way to demonstrate it. "Model literacy training" is not a skill; "Model literacy at Working proficiency demonstrated by a 90-minute scenario-based assessment" is.
7. **Supervision model names cadences and tripwires.** Both are present; tripwires are measurable (defect rates, over-ride rates, complaint trends), not aspirational ("if things go wrong").
8. **Grading and pay implications are stated.** Each canvas identifies the role's grade before and after, states whether pay changes, and (if so) the HR basis for the change. "Grading TBC" is a failed submission.
9. **Career-path in and career-path out are both present.** A redesigned role is a node in the Group's career graph; without in and out paths, the role is a dead end.
10. **Reskilling plan has a time-bound structure.** Months 0, 1-3, 4-6, 6-12, 12-18. The learner may compress or extend the band; what cannot be missing is a time structure and an assessment point.
11. **Severance process is named per jurisdiction where applicable.** Statutory thresholds and collectively-agreed processes per country are referenced (even if the specific language is supplied by local Legal).
12. **AI-system governance obligations table is complete.** Model-risk status, oversight evidence, Article 26(7) status, Article 4 literacy requirement, and escalation path are filled for every named AI assistant.
13. **Protected-characteristic / fairness clause is present where the role touches customer decisioning.** A canvas for a role that touches claims decisioning or SIU work without a fairness-escalation clause fails the submission.
14. **Joint checklist is included with named validators.** HR, Legal (each country), Transformation Lead, Compliance, Model-Risk, DPO, D&I, Internal Audit. Owners are roles, not individuals.
15. **No unresolved `<!-- research-pending: ... -->` markers remain in the submission.**

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 22+/30 with no zero in dimensions 1, 3, 5, 8, 12, or 13.

| # | Dimension | 0 = absent | 1 = shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Two distinct canvases** | One canvas or two canvases that duplicate | Two canvases with overlap | Two canvases with materially different redesign patterns |
| 2 | **All 8 sections populated per canvas** | Sections missing | Sections present but thin | All eight sections populated with non-generic content |
| 3 | **Purpose statement before/after/delta** | Absent | Slogan | Specific, differentiated, defensible |
| 4 | **Task-mix table reconciles** | Totals don't match | Minor discrepancy | Baseline and redesign sum consistently with labelled impact class and one-line reasons |
| 5 | **Decision-rights table against each AI** | Absent | Rights listed but not per AI | Accept/modify/verify/reject/disregard/sign for every named AI |
| 6 | **Skill profile with proficiency + demonstration** | Absent | Skills named without levels | Levels + demonstration + hiring vs reskilling flag |
| 7 | **Supervision model with cadence + tripwires** | Absent | Cadence only | Cadence + measurable tripwires + escalation path |
| 8 | **Grading and pay stated** | Absent or "TBC" | Grade stated, no pay rationale | Grade before/after + pay decision + HR basis |
| 9 | **Career path in + out** | Absent | One side only | Both sides with named feeder / destination roles |
| 10 | **Reskilling plan time-bound** | Absent | Module list only | Phased plan with time bands and assessment points |
| 11 | **Severance process by jurisdiction** | Absent | Mentioned | Named statutory and collectively-agreed processes per country |
| 12 | **AI-system governance obligations complete** | Absent | Partial (some AI only) | All named AI + model-risk + oversight + Art 26(7) + Art 4 + escalation |
| 13 | **Fairness / protected-characteristic clause** | Absent for a decisioning role | Mentioned | Operational clause with escalation |
| 14 | **Joint checklist with named validators** | Absent | Partial | All validators listed as roles |
| 15 | **No unresolved markers at submission** | Multiple | One | Zero |

Score template:

```
Two distinct canvases                         /2
All 8 sections populated                      /2
Purpose statement before/after/delta          /2
Task-mix table reconciles                     /2
Decision-rights table                         /2
Skill profile with proficiency + demonstration /2
Supervision model with cadence + tripwires    /2
Grading and pay stated                        /2
Career path in + out                          /2
Reskilling plan time-bound                    /2
Severance process by jurisdiction             /2
AI-system governance obligations complete     /2
Fairness / protected-characteristic clause    /2
Joint checklist with named validators         /2
No unresolved markers                         /2
                                             ────
Total                                        /30
```

---

## 5. Common mistakes

- **Writing a job description instead of a canvas.** A job description is the HR-system output; a canvas is the change-management upstream input. Learners who skip straight to responsibilities, qualifications, and KPIs have produced an HR document, not a redesign canvas. The canvas specifies the before/after, the obligations, and the governance; the JD distils it.
- **Leaving the purpose statement unchanged by default.** The redesigned role has a different purpose, not just different tasks. A canvas whose before and after purpose statements read as paraphrases of each other has not noticed that the role has changed.
- **Vague "human in the loop" decision rights.** Human oversight under Article 14 has an operational meaning: the role-holder can and does intervene, with time and information sufficient to do so. The canvas must specify what intervention looks like against each AI assistant.
- **Missing the "disregard" decision right.** Learners often include accept, modify, and reject; they omit the obligation to disregard AI output under certain conditions (prohibited use, protected-characteristic effect, inadmissible evidence). Without the disregard clause, the AI output effectively becomes binding.
- **Treating reskilling as e-learning.** A canvas that proposes "complete three e-learning modules in month one" to reskill a role whose purpose has shifted is not change management; it is a compliance stamp. The honest plan has instructor-led practice, supervised cases, assessment, and a period of supervised operation.
- **Hiding severance under "transition".** Where the workforce-impact map predicts material FTE reduction, the canvas names the severance process explicitly and per jurisdiction. Euphemisms do not satisfy BetrVG / code du travail / WOR / ET / ICE Act 2006, and they corrode the trust of the works-council.
- **Pay-compression by silent redesign.** The redesigned role has new skills (model literacy, verification, explainability) that may or may not justify a grading uplift. A canvas that silently expands the role without a grading conversation sets up a pay-compression dispute. The honest canvas states the grading call explicitly, with HR's basis, even when the call is "unchanged".
- **No tripwires in the supervision model.** The single biggest operational gap. Without tripwires the supervisor cannot know when to intervene; the AI assistants drift silently; the Article 14 oversight becomes a form, not a function.
- **Omitting fairness screening.** Any role that supervises AI-assisted customer decisioning needs a fairness-escalation clause. A canvas without it will fail the Group D&I review and the Group DPO review; the works-council will flag it; the AI Council will reject it.
- **Treating the canvas as a consultant document.** The canvas is a joint artifact. If it has not been through HR, country Legal, the Transformation Lead, Compliance, Model-Risk, DPO, and D&I before the works-council sees it, it is not ready. Learners who draft and submit without the joint review path have produced a half-finished canvas.
- **Hoarding the complete supervision burden on the first-line supervisor.** The redesigned supervision model spans multiple parties: Team Leader, QA, Internal Audit, Model-Risk, Compliance. Loading all of it on the Team Leader guarantees failure.
- **Ignoring the span-of-control shift.** When the role redesigns toward higher-cognitive work, the supervisor's span-of-control narrows. A canvas that keeps the span unchanged has mis-sized the supervision cost.
- **Overestimating reskilling take-up.** Learners often assume 95% take-up; realistic take-up is 70-80% over 12-18 months, with country variance. Over-estimating take-up under-counts the severance exposure and the transition cost.
- **Omitting Fraud Model Steward (or analogous side-stream).** The SIU canvas needs a named data-literacy side-stream to carry the model-feedback relationship. Without it the relationship is diffuse; model-risk never gets structured feedback; the AI-driven triage drifts.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework 1.0.** The canvases instantiate `MAP-3.4` (impact on the rights, opportunities, and access of individuals affected by AI documented), `GOVERN-2.1` (roles and responsibilities documented — the decision-rights section is the role-level operationalisation), `GOVERN-3.2` (human oversight at AI-assisted decision points — the supervision model), and `MANAGE-1.3` (risk responses prioritised by impact — the tripwires). <https://www.nist.gov/itl/ai-risk-management-framework>
- **EU Artificial Intelligence Act (Regulation (EU) 2024/1689).** The canvases implement Article 4 (AI literacy obligations for staff), Article 14 (human oversight requirements for high-risk AI systems — the decision-rights and supervision sections are the Article 14 operationalisation), Article 26(7) (deployers must inform workers and their representatives — reflected in the governance-obligations table of each canvas), and Article 50 (transparency toward natural persons — reflected in the explainability task in Canvas 1). Annex III §5 is the candidate high-risk classification path for A1 (claims triage) and A3 (fraud triage). <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>
- **OWASP Machine Learning Security Top 10.** The decision-rights catalogue and per-category verification tasks operationalise a role-level control against `ML09` (Output Integrity Attack). <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** ATLAS catalogues LLM failure modes (hallucinated content, over-confident synthesis, misattribution). The verification and oversight tasks are the role-level mitigations against those failure modes. <https://atlas.mitre.org/>

Standards and regulators referenced (learner verifies current wording against the applicable text):

- Solvency II (Directive 2009/138/EC) and EIOPA conduct supervision; Insurance Distribution Directive (Directive (EU) 2016/97); General Data Protection Regulation (Regulation (EU) 2016/679); Digital Operational Resilience Act (Regulation (EU) 2022/2554); national works-council / employee-representation statutes in each EEA market (BetrVG; code du travail; WOR; Estatuto de los Trabajadores; Employees (Provision of Information and Consultation) Act 2006).

Items the learner is expected to supply:

- The client's actual grading framework and pay bands per role.
- The client's actual AI-assistant inventory with model-risk status (TEVV, post-market monitoring, fairness audit), per the Group's current inventory.
- The client's actual reskilling budget, previous take-up history, and HR L&D capacity.
- The client's actual reporting lines and spans of control.
- The client's works-council / employee-representation contacts and consultation schedules per jurisdiction.

Chapter cross-references (from the learning repo):

- `mod-111/01` — [[workforce-impact-map]] — the task inventories and role-level FTE deltas these canvases are drawn from.
- `mod-111/03` — [[handoff-to-transformation-lead]] — includes these canvases as handoff artifacts with their validation status.
- `mod-111/04` — [[cross-functional-counterpart-map]] — turns the joint-checklist validators into named counterpart relationships.
- `mod-108/03` — [[client-ai-use-policy-exhibit]] — the policy exhibit these canvases operationalise at role level.
- `mod-108/04` — [[engagement-ai-inventory-artifact]] — the AI inventory each canvas's §8 depends on.
- `mod-109/01` — [[per-category-verification-policy]] — the verification policy the role's "verify" decision right implements.
- `mod-109/04` — [[sign-off-chain-and-provenance-ledger]] — the sign-off discipline the canvas's "sign the outcome" decision right ties into.
- `mod-110/01` — [[ai-adjusted-engagement-pyramid]] — the engagement-team parallel to the client-side role redesign.
