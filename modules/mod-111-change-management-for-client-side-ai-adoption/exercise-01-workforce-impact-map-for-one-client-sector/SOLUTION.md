# Exercise 01 — Workforce-Impact Map for One Client Sector — Solution

> Reference solution for `mod-111-change-management-for-client-side-ai-adoption/exercise-01-workforce-impact-map-for-one-client-sector`.
>
> This is a **design exercise with a runnable artifact**. The learner's deliverable is a workforce-impact map for one specific client sector (not one company) covering the roles the client employs, the tasks each role performs today, the AI-adjusted pattern over a defensible horizon, and the governance and change-management obligations that fall out of the impact. Grade on whether the map is sector-specific (not generic "knowledge work"), whether every impact line has an evidence line, whether the map names who on the client side owns each implication, and whether the HR/Risk/Works-Council obligations are surfaced rather than buried.

---

## 1. Solution overview

A workforce-impact map is not a list of "jobs AI will take". It is a sector-grounded picture of which *tasks* compress, which *tasks* transform, which *tasks* grow, and what the resulting re-shape does to roles, spans of control, skill profiles, and governance obligations over a stated horizon. The failure mode this exercise exists to kill is the "knowledge-work-in-general" map — a slide that lists research, writing, coding, and customer service as "high-impact" with no sector-specific tasks, no evidence, no owners, and no obligations. That slide is unusable as a change-management artifact; it cannot drive role redesign ([[role-redesign-canvas]]), counterpart alignment ([[cross-functional-counterpart-map]]), or a transformation-lead handoff ([[handoff-to-transformation-lead]]).

A well-formed workforce-impact map has seven elements:

1. **A sector frame.** One paragraph that names the sector, the sub-segments in scope, the regulatory spine the sector operates under, the workforce size shape, and the horizon the map is drawn over. The sector is picked so that tasks can be enumerated, not abstracted.
2. **A role inventory for the sector.** The specific roles that carry the sector's work — not a generic "operations team", but the actual role titles that appear in the sector's standard organisation (underwriter, claims handler, actuary, fraud investigator, call-centre agent, etc.) with approximate headcount shape.
3. **A task inventory per role.** For each role, the 6–10 tasks that make up the role's day-to-day work. The task is the unit of impact analysis; a role that lists "underwriting" as a task is unanalysable.
4. **A per-task impact classification.** For every task: a classification (compresses, transforms, grows, net-new, unchanged), the evidence source that supports the classification, the horizon over which the impact lands, and the confidence band.
5. **A role-level re-shape summary.** Per role: the aggregate task-level impact, the FTE delta implied over the horizon, whether the role survives, is redesigned, or is sunset, the skill additions required, and the career-path implications.
6. **A governance and change-management obligations panel.** For each impact pattern, the obligations that fall out — on HR (reskilling budgets, redundancy process), on Risk (model-risk and consumer-duty exposure), on Legal/Compliance (employment law, works-council notification, sectoral regulator notification), on IT (systems and access redesign), on Finance (compensation structure impact), and on Communications (internal narrative).
7. **An ownership and tripwire layer.** For every obligation, the named client-side owner (role, not individual, so the map survives personnel change), the decision right (RACI-style), the review cadence, and the tripwire that triggers a re-review.

Six AI-specific workforce realities the discipline targets:

- **Tasks compress, roles redesign, headcounts shift unevenly.** A role is a bundle of tasks; AI compresses some tasks heavily, leaves others untouched, and makes a few harder. The honest map is at task granularity and only rolls up to role-level FTE after the task picture is complete. A map that starts at the role level ("underwriters: −30%") has guessed.
- **Supervision and verification load rises where AI does the first-draft.** A task whose first draft is AI-generated requires more scrutiny by a human in the loop, not less — polished output carries the risk of fabricated figures, misattributed quotes, and plausible-but-wrong recommendations ([[per-category-verification-policy]]). The map must show the supervision tasks that *grow* alongside the ones that compress.
- **Not all workforce-impact is substitution.** The dominant pattern in regulated sectors is **task augmentation and role redesign**, not substitution. A role that has 30% of its task bundle compressed can absorb new tasks (quality review of AI-assisted peers, exception handling, customer explanation of AI-informed decisions) and remain whole. A map that defaults to substitution is projecting a scenario the sector's regulators will not approve.
- **Regulated sectors have workforce obligations that technology does not override.** In the EU, works-council consultation, collective-bargaining agreements, and sectoral employment protections apply to AI-driven role change the same way they apply to any other material organisational change. The map that ignores them is not deployable; it is a slide ([[client-ai-use-policy-exhibit]]).
- **Consumer-duty and supervisory expectations constrain the shape.** In financial services, DORA (operational resilience), EIOPA conduct guidance, and the EU AI Act's human-oversight requirement (Article 14) put floors under where AI can carry a decision without a human in the loop. A map that compresses a supervisory role below the regulator's floor has produced an un-implementable target state.
- **Horizons matter and decay fast.** A three-year map is defensible; a ten-year map is speculation. The map carries a horizon, a confidence band per line, and a tripwire condition that forces a re-review. Without the tripwire the map rots silently and the client builds a transformation plan against stale guesses.

This solution carries the technique on the sector covered by the Meridian Mutual Holdings engagement used across mod-108, mod-109, and mod-110: **EU mutual insurance, with a focus on the Property & Casualty (P&C) claims value chain and the underwriting and distribution adjacencies**. The sector frame is explicit in §2.1. The worked map covers eight roles across the P&C value chain, with task inventories, impact classifications, role-level re-shapes, obligations, and owners. The map is drawn over a three-year horizon (2026-2028) with tripwires.

The discipline instantiates **NIST AI RMF 1.0** `MAP-1` (context, scope, deployment setting and workforce documented), `MAP-3.4` (impact on the rights, opportunities, and access of individuals affected by AI documented — workforce is explicitly in scope under AI RMF's "affected individuals"), `GOVERN-5.1` (organizational practices for engagement with affected communities). It instantiates **EU AI Act Article 26(7)** (deployers of high-risk AI systems must inform workers and their representatives that they will be subject to the AI system before it is put into service) and **Article 4** (AI literacy obligations for staff involved in AI deployment). It routes to **OWASP ML Top 10** `ML09` (Output Integrity Attack) for the verification task uplift. **MITRE ATLAS** informs the AI-specific failure modes the supervisory task bundle guards against.

---

## 2. Worked answer

### 2.1 Sector frame

```
SECTOR FRAME — EU mutual P&C insurance, 2026-2028 horizon

Sector            Mutual and composite insurance in the European Union,
                  Property & Casualty line of business.

Sub-segments in   (a) Personal lines P&C (motor, household, travel,
scope                 accident) — high-volume, highly structured claims,
                      heavy use of distribution partners (brokers,
                      affinity channels, direct digital).
                  (b) SME commercial P&C (small-fleet motor, trade
                      liability, property) — moderate volume, moderate
                      complexity, broker-mediated.
                  Specialty and large commercial lines are OUT of scope
                  for this map (very different task mix and headcount
                  shape; would require a separate map).

Sub-segments out  Life, Health, large-commercial speciality, reinsurance.
of scope          Each is a separate sector map.

Regulatory spine  EU AI Act (Reg (EU) 2024/1689), notably Articles 4
                  (AI literacy), 9/10/14/15 (high-risk requirements),
                  26(7) (worker information duty), 50 (transparency);
                  Solvency II (Directive 2009/138/EC) and EIOPA's
                  conduct supervision; DORA (Reg (EU) 2022/2554) for
                  ICT operational resilience; IDD (Directive
                  (EU) 2016/97) for distribution conduct; GDPR
                  (Reg (EU) 2016/679); national works-council and
                  collective-bargaining statutes in each EEA market
                  (DE: Betriebsrat under BetrVG; FR: CSE under code du
                  travail; NL: OR under WOR; ES: comité de empresa
                  under ET; IE: ICE Act 2006).

Workforce size    Illustrative sector shape for a top-15 EU mutual P&C
shape (illust.)   group with ~6,000-10,000 FTE across claims, under-
                  writing, distribution, operations, and shared
                  services. Figures used below are structural
                  placeholders for the worked example, not a quoted
                  Meridian number. The learner substitutes the client's
                  actual headcount.

Horizon           36 months from 2026-01-01 to 2028-12-31.

AI posture        The sector is a deployer (Art 3(4)) of general-
                  purpose AI tools; selectively a provider (Art 3(3))
                  of narrow-purpose internal systems (e.g. claims
                  fraud triage, UW rules augmentation). Several
                  planned systems are candidate high-risk under
                  Annex III §5 (access to essential services including
                  insurance); final classification routes to counsel.

Why this sector   (a) EU-regulated → workforce obligations are
is instructive        enforceable, not aspirational; (b) heavy
                      structured-task mix → compression is real and
                      sizable in claims and policy administration;
                      (c) heavy regulated-advice mix → supervision
                      and verification duties grow where AI touches
                      the customer-facing decision.
```

The sector frame is the scope the map will be defended against role by role. Without it, the map is unmoored.

### 2.2 Role inventory

```
ROLE INVENTORY — EU mutual P&C, personal + SME commercial
                                       Illustrative headcount
Role group / role                            share (sector %)
-------------------------------------- ----------------------
Claims
  Claims handler (personal lines)                       16%
  Claims handler (SME commercial)                        5%
  Claims technician (complex)                            4%
  Fraud investigator / SIU analyst                       2%
  Claims team leader / supervisor                        2%
Underwriting
  Personal-lines underwriter                             4%
  SME commercial underwriter                             6%
  Underwriting assistant                                 3%
  Pricing / portfolio actuary                            2%
Distribution and customer service
  Customer-service agent (inbound)                      10%
  Customer-service agent (claims FNOL)                   6%
  Broker-support specialist                              4%
  Retention / renewals specialist                        3%
Operations
  Policy administration operator                         6%
  Document / mail-room operator                          2%
  Data-quality analyst                                   1%
Specialty
  Reserving / technical actuary                          1%
  Loss adjuster (external contract majority)             1%
Shared services and controls
  Compliance / conduct officer                           1%
  Model-risk / validation (Solvency II)                  0.5%
  Internal audit                                         1%
  HR business partner                                    1%
  Procurement / vendor manager                           0.5%
  Legal counsel                                          0.5%
Technology and change
  Data engineer / BI analyst                             2%
  Platform engineer / SRE                                1.5%
  Product owner / business analyst                       2%
  Architect                                              0.5%
                                                    ───────
                                                        ~88% of FTE
(Residual ~12% is executive, strategy, finance, facilities,
 and other functions not in scope for this map.)
```

The map below covers eight roles in depth: claims handler (personal lines), fraud investigator / SIU analyst, personal-lines underwriter, SME commercial underwriter, customer-service agent (FNOL), policy administration operator, compliance / conduct officer, and model-risk / validation. Together they are ~45% of sector FTE and span the four impact patterns (compression, transformation, growth, net-new).

### 2.3 Task inventories and per-task impact classifications

Legend for impact class:
- **C** = Compresses: AI absorbs the task in part or whole; human hours per unit of output fall.
- **T** = Transforms: Task persists but the method changes (e.g. human moves from do-the-task to verify-the-AI-draft); hours flat or rise.
- **G** = Grows: Task is heavier under AI, usually because verification or exception handling expanded.
- **N** = Net-new: Task did not exist pre-AI (e.g. AI-output auditing, prompt-library maintenance, customer explanation of AI-informed decisions).
- **U** = Unchanged.

Horizon bands:
- **S** = 0–12 months (2026)
- **M** = 12–24 months (2027)
- **L** = 24–36 months (2028)

Confidence band:
- **H** = High (demonstrated at similar sector peers at scale, with public disclosure or regulator commentary).
- **M** = Medium (plausible, isolated examples; sector conditions supportive).
- **L** = Low (plausible, unproven at sector scale; horizon could extend).

```
ROLE 1 — CLAIMS HANDLER (PERSONAL LINES)
Illustrative task bundle across 100 hrs/month at baseline (pre-AI 2024).

Task                                          Impact  Horiz  Conf  Evidence source
--------------------------------------------- ------  -----  ----  ------------------------------------
FNOL triage (first notification of loss),         C     S     H    Internal time-and-motion study on
 severity coding, line-of-business routing                           claims intake platform; sector peers'
                                                                     disclosure of chatbot-assisted FNOL.
Document intake and OCR-to-structured            C     S     H    Internal operations telemetry; vendor
 extraction (invoices, repair quotes,                                 benchmarks for IDP in claims.
 medical bills)
Low-complexity claims adjudication (motor         C     S/M   M    Internal rules-engine coverage report;
 own-damage < EUR 7,500, household                                   peer disclosures on straight-through
 contents < EUR 3,500)                                               processing rates.
Standard customer correspondence drafting        C     S     H    Internal correspondence template
 (acknowledgements, requests for                                     corpus; AI-assist evaluation under
 information, status updates)                                        mod-108 vendor-selection matrix.
Complex claims investigation and                  T     M     M    Sector regulator commentary (EIOPA
 settlement negotiation (bodily injury,                              conduct guidance); claims leader
 total-loss motor, disputed household)                               interviews; human-in-the-loop required
                                                                     under EU AI Act Art 14 for high-risk.
Review of AI-drafted correspondence and           G     S     H    Sector peer disclosures on review
 adjudication recommendations                                        workflows; mod-109 per-category policy.
Fraud-flag investigation (where flagged by        T     M     M    SIU peer disclosures; internal fraud
 AI triage; handler verifies)                                        detection pipeline design doc.
Customer explanation of AI-informed             N     M     M    EU AI Act Art 50 transparency
 decisions (why claim settlement amount                              obligations; consumer-duty exposure.
 was calculated as it was)
Policy coverage interpretation at claim           U     ─     H    Requires counsel-of-record judgement;
 edge-cases (reservations of rights, cover                           not delegable to AI at this horizon.
 disputes)
Supervision / coaching of junior handlers         G     M     M    Workforce-transition literature; peer
 (as AI absorbs junior tasks, remaining                              disclosures on claims apprentice
 junior work becomes higher-cognitive)                               model redesign.

Role-level net impact (approx., illustrative):   −25% to −35% FTE over 36 months, with the remaining
                                                 role 60% verification/exception/explanation and
                                                 40% complex adjudication. See §2.4 for the re-shape.
```

```
ROLE 2 — FRAUD INVESTIGATOR / SIU ANALYST
Illustrative task bundle across 100 hrs/month.

Task                                          Impact  Horiz  Conf  Evidence source
--------------------------------------------- ------  -----  ----  ------------------------------------
Rules-based fraud scoring of incoming             C     S     H    Internal SIU platform telemetry;
 claims (manual rules review, threshold                              AI-triage pilot read-outs.
 adjustment)
Case prioritisation from flagged pool             T     S     H    AI-assisted scoring already piloted in
 (which cases to work this week)                                     peers; human judgement remains on
                                                                     prioritisation quality.
Interview planning and claimant / third-         U     ─     H    Judgement-heavy; AI-assist drafts
 party conversation                                                  possible but does not replace the task.
Network / ring analysis (identifying               T     S     H    Graph-analytics tooling well-established;
 connections across claims)                                          investigator moves to analyst role.
Documentary evidence gathering and                T     M     M    AI-assist for document summarisation;
 synthesis                                                           investigator verifies against source.
Case-file build and referral package to           T     S     H    AI-assist for first-draft file-build;
 counsel / law enforcement                                           investigator reviews and signs.
Audit of AI-driven fraud triage decisions        N     S     H    EU AI Act Art 14 oversight requirement;
 (false-positive review; recoverability)                             conduct supervisor expectation.
Model-feedback loop to data science (which        N     S     H    MLOps good practice; NIST AI RMF
 features drive false flags)                                         MEASURE-2.6 (ongoing monitoring).
Proactive-fraud scheme detection (watching         G     M     M    Role time freed from rules review
 for new patterns)                                                   redirected to pattern discovery.
Regulatory reporting of material fraud            U     ─     H    Statutory obligation; unchanged.

Role-level net impact (approx., illustrative):   Flat to +5% FTE. The role transforms from
                                                 case-processing to case-direction and
                                                 model-feedback; headcount broadly steady,
                                                 skill profile shifts materially (graph analytics,
                                                 model literacy, oversight discipline).
```

```
ROLE 3 — PERSONAL-LINES UNDERWRITER
Illustrative task bundle across 100 hrs/month.

Task                                          Impact  Horiz  Conf  Evidence source
--------------------------------------------- ------  -----  ----  ------------------------------------
Standard-risk rating at point of quote           C     S     H    Already heavily automated in personal
 (motor, household bricks-and-mortar)                                lines; AI deepens coverage of edge
                                                                     cases.
Non-standard risk referral assessment             T     S     H    AI-assist drafts the referral decision;
 (e.g. modified vehicles, high-value                                 UW reviews, decides, documents.
 households, prior-claims)
Portfolio monitoring (claims ratio by             G     M     M    AI-assist widens the surface area the
 risk segment, pricing drift)                                        UW can monitor; role grows into
                                                                     portfolio-manager posture.
Rules and rating-model maintenance                T     M     M    UW works alongside pricing actuary and
 (change proposals, impact analysis)                                 model-risk team; cycle time compresses.
Broker and aggregator channel liaison             U     ─     H    Judgement-heavy relationship work;
 (negotiation, panel management)                                     unchanged.
Reinsurance and treaty inputs                     U     ─     H    Specialist judgement; unchanged at
                                                                     the personal-lines UW level.
Review and challenge of AI-proposed              N     S     H    EU AI Act Art 14 oversight;
 decline / high-premium decisions                                    consumer-duty exposure; UW signs.
Customer complaint handling (why                 G     M     M    Transparency and explainability duty
 declined, why priced as priced)                                     under Art 50; UW explains.
Fair-value product review contribution           T     M     M    EIOPA POG duty; AI-assist drafts
 (IDD product oversight and governance)                              analysis; UW reviews.

Role-level net impact:                            −15% to −25% FTE at the most-standard tier;
                                                  flat at the specialist tier. Role redesigns toward
                                                  portfolio stewardship, explainability, and
                                                  model-decision review.
```

```
ROLE 4 — SME COMMERCIAL UNDERWRITER
Illustrative task bundle across 100 hrs/month.

Task                                          Impact  Horiz  Conf  Evidence source
--------------------------------------------- ------  -----  ----  ------------------------------------
Standard SME quote-and-bind (micro                C     S/M   M    Peer disclosures on straight-through
 enterprise, low-complexity trades)                                  SME; realistic ceiling lower than
                                                                     personal lines.
Mid-market risk assessment (financials,           T     M     M    AI-assist for financials summarisation;
 trade activity, property survey)                                    UW retains the judgement call.
Broker negotiation, rate and cover               U     ─     H    Relationship-heavy; unchanged.
 structure
Survey ordering and review                        T     M     M    AI-assist on survey document summary;
                                                                     UW decides.
Portfolio and segment steering                     G     M     M    AI-assist broadens the UW's view.
Quote-to-bind cycle-time pressure                 C     S     H    Compresses with pre-filled AI drafts;
                                                                     risk is premature binding without
                                                                     verification.
Customer explanation of AI-informed               N     M     M    Transparency under Art 50.
 pricing / decline
Governance of AI-assisted quotations             N     S     H    Model-risk expectation; audit trail of
                                                                     the UW's acceptance of AI output.

Role-level net impact:                            −5% to −15% FTE, concentrated at micro-SME end.
                                                  Role redesigns toward mid-market judgement
                                                  and SME-portfolio stewardship.
```

```
ROLE 5 — CUSTOMER-SERVICE AGENT (CLAIMS FNOL)
Illustrative task bundle across 100 hrs/month.

Task                                          Impact  Horiz  Conf  Evidence source
--------------------------------------------- ------  -----  ----  ------------------------------------
Inbound FNOL call handling and claim             C     S     H    Chatbot / voice-bot FNOL at peer
 opening                                                             mutuals; strong signal in sector.
Status-update calls (where is my claim)          C     S     H    Self-service portal + chatbot absorbs;
                                                                     a portion of calls remain.
Escalation and empathy calls (vulnerable           G     S     H    Calls that escalate concentrate the
 customers, bereavement, complex loss)                               remaining agent's time on harder work;
                                                                     role shifts to higher-complexity.
Call quality assurance (sample listening,         T     M     M    AI-assist on call-sampling and
 coaching)                                                           deviation flagging; supervisor reviews.
Complaint intake and routing                      T     S     H    AI-assist drafts complaint record;
                                                                     agent reviews.
Verification of AI-drafted responses             N     S     H    Transparency and accuracy duty.
First-contact resolution of simple               C     S     H    Peer disclosures on first-contact
 queries                                                             resolution via self-service.

Role-level net impact:                            −35% to −45% FTE over 36 months, concentrated in
                                                  the simple-call tail. The remaining role is
                                                  harder on average and better paid per hour, with
                                                  heavier supervision and explainability duties.
```

```
ROLE 6 — POLICY ADMINISTRATION OPERATOR
Illustrative task bundle across 100 hrs/month.

Task                                          Impact  Horiz  Conf  Evidence source
--------------------------------------------- ------  -----  ----  ------------------------------------
Standard policy endorsements (address              C     S     H    Rules-based + self-service absorbs.
 change, add-driver, minor cover change)
Mid-term adjustment calculations and               C     S     H    Rating engines absorb; residual
 correspondence                                                      exceptions remain.
Document indexing and filing                      C     S     H    IDP absorbs.
Document-to-system data entry                      C     S     H    IDP + RPA absorbs.
Exception handling and reconciliation             T     M     M    AI-assist proposes resolution; operator
                                                                     decides.
System-of-record integrity reviews                G     M     M    AI-assisted anomaly detection widens
                                                                     the review surface; operator becomes
                                                                     data-quality steward.
Audit of AI / RPA outputs for data               N     S     H    Essential under model-risk and
 quality                                                             data-governance programmes.

Role-level net impact:                            −45% to −55% FTE over 36 months; the surviving
                                                  role is data-quality steward and exception
                                                  manager, with substantially different skill
                                                  profile (SQL, process discipline, control testing).
```

```
ROLE 7 — COMPLIANCE / CONDUCT OFFICER
Illustrative task bundle across 100 hrs/month.

Task                                          Impact  Horiz  Conf  Evidence source
--------------------------------------------- ------  -----  ----  ------------------------------------
Regulatory horizon-scanning                       T     S     H    AI-assist for horizon-scanning across
                                                                     EU and national regulators; officer
                                                                     reviews.
Policy drafting and committee papers              T     S     H    AI-assist for first-draft; officer
                                                                     revises and signs.
AI-system governance reviews (new use            N     S     H    EU AI Act applicability review; AI
 case triage, policy alignment, inventory)                           Council secretariat scope.
Fair-value assessments (IDD POG)                  T     S     H    AI-assist for quantitative inputs.
Complaint-trend analysis                          T     S     H    AI-assist for complaint clustering.
Supervisory-engagement preparation                U     ─     H    Officer-of-record work; unchanged.
Testing of control effectiveness over AI         N     S     H    First- and second-line controls
 systems                                                             testing; distinct from model validation.
Human-oversight evidence collection              N     S     H    Art 14 compliance: evidence that
 across in-scope AI systems                                          humans can and do intervene.

Role-level net impact:                            +10% to +25% FTE over 36 months. The role grows
                                                  because the AI-governance surface is net-new
                                                  and the regulator expects sustained attention.
```

```
ROLE 8 — MODEL-RISK / VALIDATION (SOLVENCY II + AI-SYSTEM VALIDATION)
Illustrative task bundle across 100 hrs/month.

Task                                          Impact  Horiz  Conf  Evidence source
--------------------------------------------- ------  -----  ----  ------------------------------------
Solvency II internal-model validation             U     ─     H    Statutory frame; unchanged.
Validation of AI / ML systems used in            N     S     H    EU AI Act Annex III §5 candidate
 regulated decisioning                                               systems require pre-deployment TEVV
                                                                     and post-market monitoring.
Monitoring of model drift and performance        N     S     H    NIST AI RMF MEASURE-2.6; AI 600-1
                                                                     generative-AI profile.
Model inventory maintenance across AI /          N     S     H    NIST AI RMF MAP-1; inventory spans
 ML / generative systems                                             Solvency II models and AI systems.
Model-risk policy updates                         T     S     M    AI-assist for policy drafting.
Third-party model and GPAI review                N     S     H    Procurement partnership; EU AI Act
                                                                     Art 25-28 obligations on deployers
                                                                     when foundation models are used.
Independent review of AI oversight               N     S     H    Three-lines-of-defence practice;
                                                                     essential for internal audit assurance.

Role-level net impact:                            +40% to +80% FTE over 36 months from a small
                                                  base. The capacity shortfall is the single
                                                  biggest workforce risk in the map — if the
                                                  sector cannot staff this role, AI deployments
                                                  are deferred or carry un-mitigated regulatory
                                                  risk.
```

### 2.4 Role-level re-shape summary

```
ROLE-LEVEL RE-SHAPE SUMMARY (illustrative, EU mutual P&C, 36-month horizon)

Role                                   FTE delta   Survives /    Primary redesign direction
                                        (36 mo)    Redesigned
                                                   / Sunset
------------------------------------  ----------   -----------   ------------------------------
Claims handler (personal lines)         −30%        Redesigned    From case-processing to
                                                                   verification / exception /
                                                                   explanation / complex-case
                                                                   adjudication.
Fraud investigator / SIU analyst        +3%         Redesigned    From rules-tuning + case-
                                                                   processing to case-direction,
                                                                   pattern discovery, and
                                                                   AI-decision oversight.
Personal-lines underwriter              −20%        Redesigned    From quote-and-bind to
                                                                   portfolio-stewardship,
                                                                   model-decision review, and
                                                                   explainability.
SME commercial underwriter              −10%        Redesigned    From quote-and-bind to
                                                                   mid-market judgement + micro-
                                                                   SME portfolio stewardship.
Customer-service agent (FNOL)           −40%        Redesigned    From call-handling to
                                                                   escalation / vulnerable-
                                                                   customer / verification.
Policy admin operator                   −50%        Redesigned    From data-entry to data-
                                                                   quality steward + exception
                                                                   manager; skill profile shifts
                                                                   substantially.
Compliance / conduct officer            +18%        Redesigned    From policy + supervisory
                                                                   engagement to AI-governance
                                                                   secretariat + Art 14
                                                                   evidence-collection + control
                                                                   testing over AI systems.
Model-risk / validation                 +60%        Redesigned    From Solvency II internal-
                                                                   model validation to combined
                                                                   Solvency II + AI/ML / GPAI
                                                                   validation + drift monitoring.

Net-across-eight-roles FTE delta:      ~−22% weighted by starting role share. Headline
                                       compression is concentrated in high-volume processing
                                       roles (policy admin, claims personal lines, FNOL agent).
                                       Governance and model-risk roles grow but from a small
                                       base; they do not absorb the released FTE in headcount
                                       terms. The redeployment path for released FTE is a
                                       workforce-transition question (§2.5), not a map-level
                                       output.
```

Notes on the re-shape summary:

- Every role above is **redesigned**, not **sunset**. In a regulated sector within the three-year horizon, no role in the top eight disappears outright. A map that predicts role elimination inside three years is projecting beyond what the sector's regulators will approve under Article 14 human-oversight requirements.
- The **net** FTE delta is illustrative and sits within a plausible band for sector peers that have disclosed workforce plans publicly. The specific number for a specific client depends on starting posture, division mix, union agreement, and target operating model. The learner's map is tied to the specific client.
- The compression is **uneven across tiers within a role**. A personal-lines UW doing micro-SME-style standard business compresses more than a personal-lines UW doing high-net-worth households. Role-level averages hide tier-level truth. The map's §2.3 task tables are what carry the truth; the §2.4 role summary is the executive view.

### 2.5 Governance and change-management obligations panel

```
OBLIGATIONS FALLING OUT OF THE IMPACT MAP

Obligation line         Why triggered                Primary          Timing /
                                                     client-side       dependency
                                                     owner
---------------------- ----------------------------  --------------   --------------------
EU AI Act Art 26(7):   Each in-scope AI system that  Group AI         Before go-live of
worker-information     affects workers in the sense  Transformation   each in-scope
duty for each deployed of the Article is inside its  Lead +           deployment; cadence
or planned high-risk   notification scope; workforce Group HR         maintained on
system                 reps must be informed.        (joint owner)    inventory changes.
EU AI Act Art 4: AI    Every function with staff     Group HR +       Rolling; initial
literacy obligation    using AI in their work needs  Group AI         wave by Q3 2026 for
                       proportionate literacy.       Transformation   high-volume roles.
                                                     Lead
National works-        Changes to work organisation  Division HR +    Statutory timing per
council / employee-    of the magnitude implied in   country Legal    jurisdiction; triggers
representation         §2.4 trigger consultation in  + Group ER       engage before any
consultation           DE, FR, NL, ES, IE.                            implementation.
Collective-bargaining  Role grading, compensation,   Group ER +       Pre-consultation.
engagement             training obligations under    division HR
                       CBAs where applicable.
Reskilling budget and  FTE compression in roles 1,   Group HR +       FY2026 budget cycle
plan                   3, 4, 5, 6 implies reskilling Group Finance    (completed), FY2027
                       for a material share of the                    (secured by Q2 2026),
                       affected workforce; the plan                   FY2028 (secured by
                       is a 36-month commitment.                      Q2 2027).
Redundancy / voluntary Where reskilling does not     Division HR +    Jurisdictional
severance process      absorb all released FTE, the  Group ER +       statutory timing;
                       statutory and collectively-   country Legal    post-consultation.
                       agreed processes apply.
Consumer-duty          Transparency over AI-         Group Chief      Pre-go-live of each
transparency disclo-   informed decisions to         Customer         AI-informed decision
sures (IDD + Art 50)   policyholders; complaint-     Officer +        system; rolling.
                       handling capacity build.      Compliance
Supervisory engage-    Prudential supervisor         Group Chief      Pre-go-live engagement
ment (Central Bank of  (Central Bank of Ireland;     Risk Officer +   with prudential
Ireland + national     national CBs) and conduct    Compliance        supervisor; ongoing
supervisors + EIOPA)   supervisors expect briefing                    with conduct
                       on AI-driven material role                     supervisors.
                       change.
DORA scope: ICT third- Deployment of AI tools       Group CIO +       Ongoing; DORA
party risk + resilience expands ICT third-party     Group CRO +       Register of
                       dependencies and resilience  Procurement       Information updates
                       scope.                                         with each new
                                                                     deployment.
GDPR obligations:      Role redesign that uses AI   Group DPO +       Pre-deployment for
DPIAs for high-risk    on personal data triggers    counsel           each in-scope system;
processing; Article    DPIAs under Art 35; Art 22                     rolling thereafter.
22 (automated          constrains fully-automated
decision-making)       decisions.
Anti-discrimination    Role eligibility changes      Group HR +       Pre-redesign for
and equal-opportunity  (new skill profiles) must     Group D&I +      each role covered in
review                 not have disparate impact     Group Legal      the map.
                       on protected characteristics.
Internal-audit         The map is itself subject to Group Internal   Annual at minimum;
assurance over the AI  independent assurance by     Audit             triggered by material
transformation         internal audit.                                map change.
Internal communication Change at this magnitude     Group             Pre-announcement and
plan                   requires a sustained,         Communications   sustained through
                       truthful narrative; silence   + Group HR       the 36-month horizon.
                       is a trust cost.
Vendor and procurement AI tools and services        Group             Pre-contract for each
                       underpinning the redesign    Procurement +    tool; aligned with the
                       require procurement          Group CIO         mod-108 inventory.
                       controls.
Union and employee     Communication cadence with   Group ER +        Pre-announcement;
representatives        unions / works councils       country ER       maintained through
briefing cadence       beyond statutory minimum.                      the horizon.
Model-risk policy      Scope of model-risk policy   Group CRO +       Policy update before
scope expansion        expands to AI/ML and GPAI.   Model-Risk        any Annex III
                                                                     candidate go-live.
```

Notes on the obligations panel:

- **Article 26(7) is the single most-overlooked obligation.** Learners frequently treat worker information as an HR-communications task; it is a statutory duty under the EU AI Act that attaches at the deployment of each high-risk AI system and fails open if it is not evidenced.
- **Article 4 literacy is not a compliance training module.** The regulator expects proportionate literacy: a claims handler who reviews AI-drafted correspondence needs different literacy than a model-risk reviewer. The literacy plan is a function-by-function plan, owned jointly by HR and the Transformation Lead.
- **Works-council consultation is a jurisdictional-pattern problem, not a Group-HR problem.** DE's Betriebsrat under BetrVG §§90-92, FR's CSE under code du travail, NL's OR under WOR, ES's comité under ET, and IE's ICE Act 2006 all give different standing and timing. The country-level HR and Legal owners carry the detail; the Group view is of the pattern across the five jurisdictions.
- **The redundancy line is deliberately listed after reskilling.** The order encodes a strategic choice: absorb released FTE through reskilling first, run statutory severance only where unavoidable. A map that lists redundancy first signals that the transformation has not planned for the people in it.
- **Supervisory engagement is pre-go-live, not post.** Material role change in a prudentially-regulated firm is a supervisory conversation. The Chief Risk Officer owns the conversation; the Transformation Lead owns the artefacts.

### 2.6 Ownership and tripwire layer

```
OWNERSHIP + TRIPWIRES — tied to the obligations panel above.

Owner is role (not individual) so the map survives personnel change.

Obligation                     R (Responsible)     A (Accountable)    Tripwire — re-review if:
                                                                      (any triggers an off-cycle
                                                                      review of the obligation)
----------------------------- ------------------- ------------------  ------------------------------
Art 26(7) worker-info         Group AI            Group CDO           New in-scope deployment;
                              Transformation      (chair AI Council)  change in Annex III class'n;
                              Lead                                    change in works-council view.
Art 4 literacy                Group HR L&D        Group HR Director   New AI tool rolled out;
                                                                      literacy survey score <75%;
                                                                      incident where lack of
                                                                      literacy is contributing cause.
Works-council consultation    Country HR BP       Group ER Director   Any role in §2.4 undergoes
                              in each                                 >10% FTE delta in a 12-mo
                              jurisdiction                            window; any new tool rollout
                                                                      that changes task mix; any
                                                                      works-council request for
                                                                      additional information.
Reskilling budget + plan      Group HR L&D        Group CFO + CPO     Budget variance >±10%;
                                                                      take-up rate <70% of plan;
                                                                      new high-impact role added to
                                                                      the map.
Redundancy process            Country HR BP       Group ER Director   Involuntary separations >
                              + country Legal                         1% of role headcount in any
                                                                      12-mo window; collective
                                                                      redundancy threshold under
                                                                      national law approached.
Transparency disclosures      Group Compliance    Group Chief         New AI-informed decision
                                                  Customer Officer    going live; material complaint
                                                                      trend tied to AI-informed
                                                                      decisions; consumer-protection
                                                                      regulator inquiry.
Supervisory engagement        Group Compliance    Group CRO           Regulator opens a thematic
                                                                      review; material change in
                                                                      map; deployment of an Annex
                                                                      III candidate system.
DORA + ICT third-party        Group CIO +         Group CRO + Board   New AI vendor; concentration
                              Procurement                             risk threshold breached; DORA
                                                                      Register update due.
GDPR / Art 22                 Group DPO           Group DPO           New processing; material
                                                                      change to purpose; subject
                                                                      complaint; DPC inquiry.
Anti-discrimination review    Group D&I           Group CHRO          Reskilling take-up skewed;
                                                                      complaint; hiring-profile
                                                                      shift >10%.
Internal-audit assurance      Group Internal      Group Audit         Annual plan; emergent risk
                              Audit               Committee           flagged by first- or second-
                                                                      line; incident in scope.
Internal communication        Group Comms         Group CHRO          Any map re-issue; employee
                                                                      survey sentiment on AI drops
                                                                      >5pp in a wave.
Model-risk scope expansion    Group Model-Risk    Group CRO           Each Annex III candidate
                              head                                    go-live; each GPAI procurement.
```

Notes on the ownership / tripwire layer:

- **Owner is a role, not an individual.** The map outlives the people in post. Personal names belong in the counterpart map ([[cross-functional-counterpart-map]]) which gets re-stated at each personnel change.
- **Tripwires turn a document into a live artifact.** Without a tripwire, the map ages silently; with a tripwire, the first-line owner escalates when conditions change. A map that goes 18 months without an off-cycle review has almost certainly rotted.
- **R and A are deliberately distinct.** The Responsible party does the work; the Accountable party answers for it to the board or regulator. In regulated sectors this split is enforceable and the map must reflect it.

### 2.7 One-page sector workforce-impact map (summary)

```
EU MUTUAL P&C — WORKFORCE-IMPACT MAP, 36-MONTH HORIZON — one-page

Sector frame
  EU mutual P&C (personal lines + SME commercial), 2026-01 to 2028-12.
  Regulatory spine: EU AI Act (Art 4, 14, 26(7), 50), Solvency II,
  DORA, GDPR, IDD, national works-council statutes.

Top 8 roles covered:                              Net FTE delta (36 mo)
  Claims handler (personal lines)                         −30%
  Fraud investigator / SIU analyst                         +3%
  Personal-lines underwriter                              −20%
  SME commercial underwriter                              −10%
  Customer-service agent (FNOL)                           −40%
  Policy admin operator                                   −50%
  Compliance / conduct officer                            +18%
  Model-risk / validation                                 +60%
  ──────────────────────────────                 ───────────
  Weighted net across 8 roles                             ≈ −22%

Pattern
  Compression is concentrated in high-volume processing (claims PL,
  FNOL agent, policy admin); governance and model-risk roles grow
  from a small base. Every role in scope is redesigned, not sunset.

Obligations in play
  EU AI Act Art 26(7) worker info; Art 4 literacy; works-council
  consultation per jurisdiction; reskilling budget; transparency
  disclosures (Art 50 + IDD); supervisory engagement (CBI + nat'l
  + EIOPA); DORA ICT third-party; GDPR / Art 22; anti-discrimination
  review; internal audit; communications; model-risk scope expansion.

Primary owners (role-level)
  Group AI Transformation Lead: policy exhibit, inventory, Art 26(7),
    Art 4 cadence, map maintenance.
  Group HR + Group ER: literacy, reskilling, works-council, severance.
  Group Compliance + Chief Customer Officer: transparency, conduct.
  Group CRO: supervisory engagement, model-risk scope, DORA.
  Group DPO: GDPR / Art 22.
  Group Internal Audit: independent assurance.

Confidence
  Headline numbers are illustrative within a plausible sector band
  on current evidence. Tripwires in §2.6 force an off-cycle review
  when conditions change. Map is re-stated annually at minimum.
```

This page is what the Group AI Council approves. The §2.1-§2.6 tables are the working papers behind it.

---

## Implementation

The learner implements the workforce-impact map for one specific client sector. Concretely:

1. **Fix the sector frame (§2.1).** Sector, sub-segments in scope, sub-segments out of scope, regulatory spine, workforce size shape, horizon (24-36 months), confidence posture. Without the frame the map is a slide about "knowledge work", not a sector artifact.
2. **Build the role inventory (§2.2).** 10-25 sector-specific role titles with headcount share. The inventory is the sector's standard organisation shape, not a generic operations roster.
3. **Write task inventories per role with per-task impact classifications (§2.3).** For each in-scope role, 6-10 tasks; per task a classification (C/T/G/N/U), a horizon band (S/M/L), a confidence band (H/M/L), and an evidence source. Supervision and verification tasks that *grow* appear in the inventory next to the tasks that compress.
4. **Roll up to role-level re-shape (§2.4).** Per role: FTE delta, survives / redesigned / sunset call, primary redesign direction, skill additions required, career-path implications. Role-level deltas aggregate the task-level deltas from §2.3 — they are not a separate guess.
5. **Draft the governance and change-management obligations panel (§2.5).** Enumerate HR, Risk, Legal/Compliance, IT, Finance, Communications, and sector-regulator obligations. EU AI Act Art 26(7) (worker information) and Art 4 (AI literacy), works-council consultation, DORA, GDPR, anti-discrimination review, internal audit, supervisory engagement.
6. **Add the ownership and tripwire layer (§2.6).** Per obligation: named client-side owner by role (R and A distinct), review cadence, and a measurable tripwire that forces an off-cycle re-review. Owners are roles, not individuals, so the map survives personnel change.
7. **Produce the one-page sector summary (§2.7).** Standalone-readable page: frame headline, role inventory shape, net FTE delta with confidence band, flagged obligations, owners by role, horizon and tripwire posture.
8. **Reconcile the numbers.** Task-level deltas in §2.3 are consistent with role-level deltas in §2.4; the weighted net in §2.7 reconciles with §2.4. Any discrepancy means a role has been double-counted or dropped.

A learner implementation is ready to adopt when the sector frame is specific (sub-segments + regulatory spine + horizon + workforce shape), every task carries an evidence source, supervisory and senior-oversight roles do not drop proportionally to junior roles, the obligations panel names Art 26(7) and Art 4 at minimum, every obligation has a role-level owner and a measurable tripwire, the one-page summary fits on one page and is AI-Council-ready, and all numbers reconcile across tables.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **A sector frame is present and specific.** The frame names the sector, the sub-segments in scope, the regulatory spine, the workforce size shape, and the horizon. "Financial services" is not a sector frame; "EU mutual P&C, personal and SME commercial, 2026-2028" is.
2. **A role inventory for the sector is present.** The inventory covers 10-25 roles with headcount share. A map with three roles has mistaken a function for a role.
3. **At least six roles have task inventories with per-task impact classification.** Each task carries an impact class (C/T/G/N/U), a horizon band (S/M/L), a confidence band (H/M/L), and an evidence source. A task without an evidence source is a guess.
4. **Role-level re-shape summary is present.** Per role: FTE delta, survives / redesigned / sunset call, primary redesign direction. No role in scope is sunset inside three years without a specific defence.
5. **Supervision and verification tasks appear in the "grows" column.** Every role whose first draft is AI-generated has a corresponding verification task classified G. A map without a G column has not acknowledged the review-burden shift.
6. **The obligations panel names at least the following lines:** EU AI Act Art 26(7) and Art 4; works-council consultation (in EU jurisdictions); reskilling budget; redundancy process; transparency disclosures; supervisory engagement; DORA; GDPR; anti-discrimination review; internal audit; communications. Omission of Art 26(7) is a failed submission.
7. **Primary client-side owner is named by role for every obligation line.** Owners are roles, not individuals. R and A are distinct.
8. **Tripwires are present for every obligation.** Each tripwire names a measurable condition that forces off-cycle re-review. "As needed" is not a tripwire.
9. **The horizon is bounded (24-36 months).** A ten-year map is speculation and fails the submission.
10. **Confidence bands are per-line, not blanket.** Every line carries H/M/L. A map with uniformly H confidence has not understood the evidence base.
11. **The one-page summary is standalone-readable.** The AI Council reads this page in a committee meeting; it must carry the frame, the headline delta, the obligations, the owners, and the confidence posture without flipping back.
12. **Numbers reconcile across tables.** Role-level deltas in §2.4 are consistent with task-level deltas in §2.3; the weighted net in §2.7 reconciles with §2.4.
13. **No unresolved `<!-- research-pending: ... -->` markers remain in the submission.**

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 22+/30 with no zero in dimensions 1, 3, 5, 6, 7, 8, or 11.

| # | Dimension | 0 = absent | 1 = shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Sector frame specific** | Generic "knowledge work" | Sector named without sub-segments or regulatory spine | Sector + sub-segments + regulatory spine + horizon + workforce size shape |
| 2 | **Role inventory** | <5 roles | 5-10 roles, no headcount share | 10-25 roles with headcount share |
| 3 | **Task inventories per role** | Absent | Task lists without impact class / horizon / evidence | Per task: impact class + horizon + confidence + evidence source |
| 4 | **Impact classification coverage** | Only one class used | 2-3 classes used | All of C/T/G/N/U used where appropriate |
| 5 | **Grows column populated** | No G tasks | G tasks without reason | G tasks with verification/explainability/supervision rationale and horizon |
| 6 | **Role-level re-shape** | Absent | FTE delta without direction | Delta + survives/redesigned/sunset + redesign direction + skill shift |
| 7 | **Obligations panel** | Absent | 3-4 obligations named | Full obligations panel including Art 26(7), Art 4, works-council, reskilling, transparency, supervisory, DORA, GDPR, anti-discrimination, audit, comms |
| 8 | **Ownership layer** | No owners | Owners named as individuals | Role-level R + A for each obligation |
| 9 | **Tripwires** | Absent | "As needed" placeholders | Measurable conditions that force off-cycle review |
| 10 | **Horizon discipline** | No horizon or >5 years | Horizon stated but no per-line timing | 24-36 months with per-task horizon band |
| 11 | **Confidence bands** | Absent or uniformly H | Blanket confidence | Per-line H/M/L with evidence source per line |
| 12 | **One-page summary** | Absent | Summary lacking key numbers | Standalone, carries frame + headline + obligations + owners |
| 13 | **Numbers reconcile across tables** | Multiple discrepancies | One discrepancy | All tables tie |
| 14 | **Consumer-duty / Article 14 exposure addressed** | Not surfaced | Mentioned | Explicit in the G column and in obligations |
| 15 | **No unresolved markers at submission** | Multiple | One | Zero |

Score template:

```
Sector frame specific                 /2
Role inventory                        /2
Task inventories per role             /2
Impact classification coverage        /2
Grows column populated                /2
Role-level re-shape                   /2
Obligations panel                     /2
Ownership layer                       /2
Tripwires                             /2
Horizon discipline                    /2
Confidence bands                      /2
One-page summary                      /2
Numbers reconcile                     /2
Consumer-duty / Article 14 addressed  /2
No unresolved markers                 /2
                                    ────
Total                               /30
```

---

## 5. Common mistakes

- **Starting at the role level instead of the task level.** A map that opens with "underwriters: −30%" has guessed. The task is the unit of impact analysis; the role-level delta is the aggregation of task-level truth. Learners who skip the task inventory produce numbers they cannot defend to an HR director or a works-council chair.
- **Treating the sector as "knowledge work" or "financial services".** Both are too broad to carry task inventories. The sector must be narrow enough to enumerate tasks (EU mutual P&C claims; UK retail bank KYC/AML; German-market SME tax advisory) and broad enough to generalise beyond a single firm.
- **Missing the "grows" column.** The dominant failure of workforce-impact maps written in 2024-2025 was presenting AI impact as uniformly compressive. The accurate picture has explicit growth in verification, explainability, supervision, and model-governance tasks. A map without a G column has not read Article 14 or Article 50 of the AI Act.
- **Treating AI impact as substitution rather than redesign.** The sector-wide pattern in regulated sectors on a three-year horizon is task augmentation and role redesign, not role elimination. Maps that predict mass sunsetting of roles inside three years are projecting past the regulators' tolerance for autonomous AI decisioning.
- **Omitting EU AI Act Article 26(7).** The worker-information duty is the most-overlooked obligation and the most-enforceable. A map that does not carry it in its obligations panel is not compliant and will have to be reworked before the client's AI Council approves it.
- **Confusing Article 4 literacy with a training module.** Literacy is proportionate and function-specific. "We will run a 60-minute AI literacy module for all staff" does not satisfy Article 4 for a role that routinely reviews AI-drafted customer correspondence.
- **Hiding works-council consultation under "communications".** Statutory consultation under BetrVG, code du travail, WOR, ET, and ICE Act 2006 is not a comms line. It has its own timing, its own obligations, and its own escalation path. A map that treats it as a bullet in a comms plan will stall on the day the Betriebsrat objects.
- **Owner as person, not role.** The map outlives the people in post. Ownership by role makes the map survive personnel change; ownership by name makes the map a snapshot.
- **Confidence bands as decoration.** A map that lists every line as high confidence has not understood the evidence base. The honest picture has a mix, with the H lines carrying public-disclosure evidence, the M lines carrying peer-pattern evidence, and the L lines flagged for tripwire-driven review.
- **No tripwires.** The single most-common silent failure. Without tripwires the map ages for 18 months while conditions shift; the client walks into the quarterly review with a plan built on last year's assumptions.
- **Ten-year horizons.** A map drawn over ten years is speculation. Three-year horizons are defensible; five-year horizons are stretch; anything longer is either a scenario exercise (which is a different artifact) or a signal the author has not understood the volatility of the AI capability base.
- **Over-compressing the top end of the role tier.** The specialist tier within a role (complex-case claims, high-net-worth underwriting, major-loss SIU) compresses much less than the volume tier. A map that applies a single per-role percentage across tiers has conflated the two and under-staffed the complex work.
- **Omitting model-risk growth.** The most-common under-compensation. If the client's current model-risk team is five FTE and the plan calls for Annex III candidate deployments, a 60% growth from a base of five is three FTE of net hires. Without that line the client has approved a transformation without the oversight capacity to run it.
- **Missing the net-new column.** Explainability conversations with policyholders, AI-output auditing, prompt-library maintenance, model-feedback loops, and Article 26(7) notification cycles are tasks that did not exist pre-AI. A map that classifies only against C/T/U misses them.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework 1.0.** The map instantiates `MAP-1` (context, scope, deployment setting and workforce documented), `MAP-3.4` (impact on the rights, opportunities, and access of individuals affected by AI documented — the task-level analysis and the role-level re-shape summary are how the workforce impact is "documented"), `GOVERN-5.1` (organizational practices for engagement with affected communities — the works-council and worker-information lines in the obligations panel), and `MEASURE-2.6` (the tripwires are the ongoing-monitoring operationalisation). <https://www.nist.gov/itl/ai-risk-management-framework>
- **EU Artificial Intelligence Act (Regulation (EU) 2024/1689).** The obligations panel is a translation of the deployer-facing requirements most relevant to a workforce-impact map: Article 4 (AI literacy obligations for staff involved in AI use), Article 14 (human oversight of high-risk AI systems — the floor under supervision tasks), Article 26(7) (deployers must inform workers and their representatives that they will be subject to an AI system before it is put into service), Article 50 (transparency obligations toward natural persons interacting with AI systems), and Annex III §5 (access to essential services including insurance as a candidate high-risk category). <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>
- **OWASP Machine Learning Security Top 10.** `ML09` (Output Integrity Attack) is the technical frame for why the "grows" column exists: polished AI output carries fabrication risk that requires sustained human verification; verification is work and the map budgets for it. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** ATLAS catalogues LLM failure modes (hallucinated content, misattribution, over-confident synthesis) as adversary-adjacent patterns. The map's supervision and verification tasks are the workforce-level mitigations against those failure modes. <https://atlas.mitre.org/>

Standards and regulators the obligations panel points at (the learner is expected to verify current wording against the applicable text, not copy from this reference):

- Solvency II (Directive 2009/138/EC) and EIOPA conduct guidance; Insurance Distribution Directive (Directive (EU) 2016/97); Digital Operational Resilience Act (Regulation (EU) 2022/2554); General Data Protection Regulation (Regulation (EU) 2016/679); national works-council statutes referenced in §2.1 (BetrVG; code du travail; WOR; ET; ICE Act 2006).

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- The specific client's actual headcount by role, by division, by jurisdiction.
- The specific client's reskilling budget, take-up history, and workforce-transition track record.
- The specific client's works-council and union agreements in each jurisdiction, with the actual consultation thresholds and timings that attach to them.
- The specific client's AI inventory and candidate high-risk classifications.
- The specific client's model-risk team size and current scope.
- The specific client's named officers in each R and A seat.

Chapter cross-references (from the learning repo):

- `mod-111/02` — [[role-redesign-canvas]] — redesigns the two highest-impact roles from this map in detail.
- `mod-111/03` — [[handoff-to-transformation-lead]] — includes this map as a handoff artifact with its tripwires.
- `mod-111/04` — [[cross-functional-counterpart-map]] — turns the role-level owners in §2.6 into named counterpart relationships for the engagement team.
- `mod-108/03` — [[client-ai-use-policy-exhibit]] — the policy exhibit this map's obligations panel is consistent with.
- `mod-109/01` — [[per-category-verification-policy]] — the engagement-side verification policy the sector-side supervision tasks parallel.
- `mod-110/01` — [[ai-adjusted-engagement-pyramid]] — the engagement-team-side pyramid whose worked example runs on the same Meridian engagement context.
