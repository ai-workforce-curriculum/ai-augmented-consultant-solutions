# Exercise 03 — Handoff to the In-House Transformation Lead — Solution

> Reference solution for `mod-111-change-management-for-client-side-ai-adoption/exercise-03-handoff-to-in-house-transformation-lead`.
>
> This is a **design exercise with a runnable artifact**. The learner's deliverable is the handoff pack and briefing programme that transfers ownership of the client's AI change programme from the consulting engagement team to the client's in-house AI Transformation Lead. Grade on whether the pack contains the artefacts the Transformation Lead needs to *continue the work from day one* (not to re-run the engagement), whether the acceptance criteria are explicit, whether residual risks and open decisions are enumerated rather than smoothed over, whether the follow-through cadence is bounded and funded, and whether the pack respects the client's governance — AI Council, CRO, Group HR, works-council — rather than installing a parallel one.

---

## 1. Solution overview

A handoff to a client-side transformation lead is not a closing-meeting slide and not a filing of deliverables. It is the operation that transfers **decision authority, artefact ownership, and governance continuity** from an engagement team that is leaving to an in-house role that is staying. The failure mode this exercise exists to kill is the "throw it over the wall" handoff — a shared drive, a 90-minute wrap-up, and a consulting team that disappears the day the statement of work expires. The in-house lead inherits ambiguity, residual risks surface six weeks later as surprises, and the client's AI Council re-opens decisions the engagement thought were closed. The remedy is a deliberate handoff pack with acceptance criteria, a bounded transition cadence, and a named post-handoff support window — all of it designed around the Transformation Lead's first 90 days, not the engagement team's last 90 days.

A well-formed handoff has nine elements:

1. **Handoff charter.** One page that names what is being transferred, from whom to whom, on what date, with what residual engagement support, against what acceptance criteria, and under whose governance. The charter is signed before any artefact moves; without it the handoff is informal and the accountability gap opens immediately.
2. **Artefact inventory with acceptance state.** A table of every artefact produced across the engagement — policy exhibit, workforce-impact map, role-redesign canvases, AI inventory, verification policy, pricing and leverage model, risk registers, decision logs — each with its version, its sign-off state, its location in the client's own systems (not a consulting-side drive), the named client-side owner, and whether it is accepted, accepted-with-remediation, or disputed.
3. **Decision log and open-decisions list.** The chronological record of material decisions made during the engagement (what, who decided, on what basis, under what authority) plus the explicit list of decisions that remain open at handoff with each one's owner, decision authority, and target date.
4. **Residual risk register.** The risks the engagement surfaced that are not yet closed — regulatory, workforce, model-risk, vendor, data, reputational — each with likelihood, impact, mitigation plan, owner, and the tripwire that forces an escalation.
5. **Operating cadence inheritance.** The meetings, reviews, and reporting lines the engagement ran that the Transformation Lead will take over (AI Council secretariat, works-council briefings, supervisor-sample reviews, model-risk partnership cadence, procurement-tool review cadence), with proposed attendees, agenda, and the first three dates post-handoff.
6. **90-day transition plan for the Transformation Lead.** A phased plan for the Lead's first 90 days: what to inherit in weeks 1-2, what to run in weeks 3-6, what to sign in weeks 7-12. The plan is not a project plan for the client's transformation; it is an orientation and ownership-transfer plan for the role.
7. **Residual engagement support.** The named consulting-side support available after handoff: scope, hours, response SLA, triggers for engagement re-activation, and the hard end date. Open-ended "we're here if you need us" is not support; a bounded, funded tail is.
8. **Governance interfaces.** The map of client-side governance bodies the Transformation Lead chairs, is a member of, is a secretariat for, or reports to (AI Council, Risk Committee, Executive Committee, works-council interfaces, supervisory-engagement line). Reporting lines, authorities, and recusal rules are stated.
9. **Acceptance ceremony.** The structured sign-off event — attendees, agenda, artefacts reviewed, decisions recorded — at which the Transformation Lead formally accepts the pack and the engagement team's primary accountability ends. The ceremony produces a signed acceptance memo filed in the client's records.

Six AI-specific handoff realities the discipline targets:

- **The Transformation Lead is not a shadow consultant.** The role sits inside the client's accountability, reports to the client's executive, and is bound by the client's governance. A handoff that treats the Lead as a continuation of the engagement team installs a parallel structure and corrodes the authority the role needs. The pack's language, formats, and governance references are the client's, not the engagement's.
- **AI programmes have continuous obligations, not a close date.** EU AI Act Article 4 literacy, Article 14 oversight evidence, Article 26(7) worker-information notifications, Article 72 post-market monitoring (for high-risk systems), NIST AI RMF `MEASURE-2.6` ongoing-monitoring, and Solvency II model-risk cycles all run beyond the engagement. The pack hands over *the running operation of those obligations*, not just the artefacts that describe them.
- **The decision log is load-bearing.** Six weeks after handoff someone asks "why did we classify system X as not-Annex-III?" The answer sits in the decision log or it doesn't. A log that records only outcomes and not rationale, authority, or dissent fails under regulator scrutiny ([[per-category-verification-policy]]-adjacent discipline — evidence of reasoning, not just evidence of outcome).
- **Residual risks grow during handoff if they are ignored.** The handoff period is exactly when organisations lose risk ownership — the engagement thinks the client has it, the client thinks the engagement still does. The pack names each residual risk and its owner by role, and the acceptance ceremony is the moment the ownership transfers in writing.
- **The post-handoff support window is a product of the engagement economics.** It is bounded, funded, and tied back to the SOW. An engagement that promises unbounded free support is subsidising the client with its next engagement's margin ([[independent-practice-rate-utilisation-model]]). The pack states the scope, hours, and hard end date explicitly, with the commercial basis.
- **The works-council and supervisory-engagement relationships are inherited, not restarted.** The Transformation Lead takes on the briefing cadence the engagement built, not a fresh set of first-meetings. The pack documents who has been engaged, what was said, what was committed, and what is the next scheduled touch — so the Lead walks into the next meeting with context, not from cold.

This solution carries the technique on the engagement that has been used across mod-108, mod-109, mod-110, and mod-111 so far: **Meridian Mutual Holdings** (EU mutual P&C group), with the handoff scheduled at month 9 of a 12-month engagement to **Siobhán McCarthy**, who holds the newly-created Group AI Transformation Lead role reporting to the Group COO with a dotted line to the Group CRO. The pack covers the artefacts produced in mod-108 (policy exhibit, vendor-selection matrix, inventory), mod-109 (per-category verification policy, sign-off chain), mod-110 (engagement pyramid, WBS, pricing defence — client-side relevance limited to the AI-adjusted operating-model mirror), and mod-111 (workforce-impact map, role-redesign canvases, this handoff). The §2.5 residual engagement support is three months of defined support, at a named fee, with a hard end of month 12.

The discipline instantiates **NIST AI RMF 1.0** `GOVERN-1` (policies, processes, procedures and practices to govern AI are in place), `GOVERN-2` (accountability structures are in place), `GOVERN-5` (processes to engage with relevant AI actors are in place), `MANAGE-2.1` (resources required to manage AI risks are allocated — the post-handoff support window is an allocation), and `MEASURE-2.6` (the inherited monitoring cadences). It instantiates **EU AI Act** Article 4 (AI literacy continues under the client), Article 14 (human-oversight evidence-collection continues under the client), Article 17 (quality management system for high-risk systems — the inherited policy exhibit is part of the QMS), Article 26(7) (worker-information cadence continues under the client), and Article 72 (post-market monitoring — the inherited tripwires).

---

## 2. Worked answer

### 2.1 Handoff charter

```
HANDOFF CHARTER — MERIDIAN MUTUAL HOLDINGS AI TRANSFORMATION PROGRAMME

Document ID:         MMH-HOC-2026-11-v1.0
Programme:           Meridian AI Transformation Programme (MAP-26-28)
Engagement scope:    mod-108 through mod-111 artefact stream + supporting
                     operating-model advice, under SOW MMH-SOW-25-04.

Handoff FROM:        Engagement Partner (named), Delivery Lead (named),
                     engagement team at [consulting firm].
Handoff TO:          Siobhán McCarthy, Group AI Transformation Lead,
                     Meridian Mutual Holdings. Role reports to Group COO
                     with dotted-line reporting to Group CRO. Post appointed
                     2026-07; handoff on 2026-11-30.
Handoff date:        2026-11-30 (effective 2026-12-01 00:00 CET).
Residual support:    Three months defined support from 2026-12-01 to
                     2027-02-28, scope and fee per §2.5.
Hard end of          2027-02-28. Any support beyond that date requires a
engagement:          new statement of work.

Governance at        The Group AI Council (chaired by Group CDO) retains
handoff:             authority over the programme. The Transformation Lead
                     takes secretariat and execution ownership; the engage-
                     ment team's seat on the Council becomes an advisory
                     seat for the three-month tail and lapses on 2027-02-28.

Acceptance criteria: §2.2 artefact-by-artefact and §2.3 decisions-by-
                     decision. Signed in the acceptance ceremony (§2.9).

Residual risks       §2.4. Ownership of every residual risk transfers at
transferred:         handoff; engagement retains advisory role on three
                     named risks for the three-month tail.

Signing parties      Group AI Council chair (Group CDO), Group CRO,
at handoff:          Group COO, Group CHRO, Group CIO, Group Head of
                     Internal Audit (observer), Group Legal (observer),
                     Group Chief Compliance Officer, Group DPO, Engagement
                     Partner, Siobhán McCarthy as Transformation Lead.
```

The charter is one page. It names what moves, when, under whose authority, and under what support. It is signed before any artefact moves; the acceptance ceremony (§2.9) is the signature event.

### 2.2 Artefact inventory with acceptance state

```
ARTEFACT INVENTORY — MMH AI PROGRAMME HANDOFF

Legend:
  Acceptance state:
    A  = Accepted (in client's systems, signed by named owner).
    AR = Accepted with Remediation (named open items, bounded by date).
    D  = Disputed (open issue; resolution in §2.3 open-decisions list).
  Location:
    CS = Client system (named: SharePoint site / records system).
    GRC = Group GRC platform (client's).

Artefact                      Version   Date       State  Client-side owner        Location
---------------------------  --------- ---------- -----  ----------------------  -------------------------
mod-108 outputs
  Client AI-use policy        3.2       2026-09    A      Group Chief Compliance   CS: GOVERN/AI/POLICY
   exhibit                                                Officer
  Vendor-selection matrix     1.4       2026-09    A      Group CIO + Procurement  CS: TECH/VENDOR/AI
  AI inventory (initial 12    2.1       2026-10    AR     Group CRO (model-risk    GRC: AI-INV
   systems; four Annex III                                 primary owner);
   candidates)                                            Group AI Transforma-
                                                          tion Lead secretariat
   Remediation items on AI inventory:
     i.  Classification of claims-triage model under Annex III §5 pending
         counsel opinion, target 2026-12-15.
     ii. Vendor-DPA redline on network/graph tool not yet executed; target
         2027-01-31 (procurement-led).
mod-109 outputs
  Per-category verification   2.0       2026-10    A      Group Compliance +       CS: GOVERN/AI/VER-POL
   policy (claims/UW                                     Head of Claims
   adaptation)
  Sign-off chain and          1.1       2026-10    A      Group CRO + Group        GRC: AI-SIGN
   provenance ledger                                     Compliance
   (role-level evidence
   discipline)
  Honest-uncertainty          1.0       2026-09    A      Group CRO                CS: GOVERN/AI/UNCERT
   register for in-flight
   AI pilots
mod-110 outputs
  AI-adjusted engagement      1.3       2026-10    AR     [consulting firm] retains Engagement side only
   pyramid (client-side                                   this; client-side
   operating-model                                         adaptation is an
   mirror)                                                 informal internal
                                                          capability note.
   Remediation items:
     i.  Client-side operating-model note needs re-badging as a Group HR
         artefact and separating from the engagement-economics source.
     ii. Group Internal Audit requested a note on why the pyramid is a
         consulting-economics artefact and not a client-side organisation
         design.
mod-111 outputs
  Workforce-impact map        2.0       2026-11    A      Group AI Transforma-     GRC: WF-IMP-MAP
   (EU P&C, 36-mo horizon)                               tion Lead + Group HR
   Note: tripwires are live in the Group AI Council dashboard from
   2026-12-01; owner-by-role is per the map §2.6.
  Role-redesign canvas —      2.0       2026-11    AR     Group HR BP (Claims)      CS: HR/ROLE/CS-PL-C3
   Claims Specialist                                     + Group AI Transforma-
                                                          tion Lead + country
                                                          HR (five EEA markets)
   Remediation items:
     i.  Country-specific statutory process confirmations outstanding
         in FR and ES; targets 2026-12-20 (FR), 2027-01-15 (ES).
     ii. Grade C4 senior-stream pay band confirmed by Group Reward;
         internal circulation pending 2027-01-15.
  Role-redesign canvas —      2.0       2026-11    AR     Head of SIU + Group       CS: HR/ROLE/SIU-C4
   Senior Investigator /                                 CRO + Group HR BP
   Fraud Model Steward
   Remediation items:
     i.  Fraud Model Steward reward-premium framework pending Group
         Reward decision; target 2027-01-31.
  Cross-functional client     1.1       2026-11    A      Group AI Transforma-     CS: GOVERN/AI/CP-MAP
   counterpart map (per                                   tion Lead
   ex-04)
  This handoff pack           1.0       2026-11    —     (This document)           CS: GOVERN/AI/HOC

Cross-cutting
  Decision log                3.0       2026-11    A      Group AI Transforma-     GRC: DEC-LOG
   (consolidated across                                   tion Lead (secretariat)
   mod-108 to mod-111)
  Residual risk register      2.0       2026-11    A      Group CRO + Group AI     GRC: RISK-AI
   (§2.4)                                                 Transformation Lead
  Operating-cadence           1.0       2026-11    A      Group AI Transforma-     CS: GOVERN/AI/CAD
   inheritance pack                                       tion Lead
   (§2.5)
  Governance-interfaces       1.0       2026-11    A      Group AI Transforma-     CS: GOVERN/AI/INT
   map (§2.7)                                              tion Lead
  Acceptance memo             (to be signed at the ceremony §2.9)
```

Three principles make the inventory usable:

- **Every artefact lives in a client system at handoff.** A pack whose artefacts remain on the consulting-side drive is not transferred. The location column names the client's SharePoint site, GRC module, or records system where the artefact now lives, in the format the client uses.
- **Every artefact has a named role-level owner on the client side.** "Group HR" is not an owner; "Group HR BP (Claims)" is. Names (like Siobhán McCarthy) are for the counterpart map; the inventory names the role so that owner identity survives personnel change.
- **"Accepted with remediation" is a real state with bounded items.** Learners frequently collapse AR into A. The honest inventory distinguishes them, lists the specific remediation items, names a target date, and names the owner of the remediation. An AR without a target date is a hidden D.

### 2.3 Decision log and open-decisions list

```
DECISION LOG — CONSOLIDATED FOR HANDOFF (exemplars; the actual log carries
every material decision made across the engagement)

ID         Date       Decision                                       Who decided            Basis / source               Dissents or
                                                                                                                         conditions
--------  ---------- ---------------------------------------------- --------------------- ---------------------------- -----------------
D-2026-14 2026-05-12  Classify claims-triage pilot as Annex III     Group CRO + Group     EU AI Act Annex III §5;      Compliance noted
                      candidate, subject to counsel opinion.         Compliance            AI Council paper            that final
                                                                                           MAP-26-05-A.                classification
                                                                                                                       pending counsel.
D-2026-21 2026-06-08  Approve firm-approved LLM (tenant-isolated)   AI Council            Vendor-selection            Procurement
                      for drafting-assistance pilots in Claims,                             matrix v1.3;               raised DPA
                      Underwriting, Compliance; defer broader                               security review             redline on
                      enterprise rollout to post-handoff.                                   SR-2026-04.                network tool.
D-2026-33 2026-07-30  Scope workforce-impact map at EU mutual       Group AI Council +    Business materiality         Divisional CEOs
                      P&C (personal + SME commercial); exclude      Group Executive       (~88% FTE in                 noted interest in
                      Life/Health/Specialty for separate maps.      Committee             scope).                      Life map, deferred
                                                                                                                        to 2027 plan.
D-2026-41 2026-08-22  Approve 36-month horizon for workforce-       Group AI Council      Horizon-discipline           CRO requested
                      impact map and role-redesign canvases                                 argument per               tripwire cadence
                      (reject 10-year scenario).                                            ref §2.3 of map.           (added to §2.6).
D-2026-47 2026-09-18  Approve per-category verification policy     Group Compliance +     Honest-uncertainty           Head of Claims
                      v2.0 (claims/UW adaptation of mod-109).      Head of Claims         discipline per               requested tooling
                                                                                           mod-109/01 ref.             support — tracked
                                                                                                                       under D-2026-51.
D-2026-55 2026-10-14  Approve Claims Specialist role canvas v2.0    Group HR + Group AI   Role-redesign                FR works-council
                      with C4 senior stream progression path.      Council                canvas v2.0.                 engagement
                                                                                                                       pending 12/20.
D-2026-58 2026-10-30  Approve SIU canvas v2.0 with Fraud Model     Group CRO + Head of    Role-redesign                Group Reward
                      Steward side-stream.                          SIU + Group AI         canvas v2.0.                flagged
                                                                    Council.                                           retention-
                                                                                                                       premium design
                                                                                                                        under D-2026-62.
D-2026-63 2026-11-14  Approve three-month post-handoff support     Group CFO + Group AI   Engagement economics         CFO limited to
                      with [consulting firm] at defined fee and    Council + [firm]      model (mod-110               three months and
                      scope.                                        Partner.               ref); independent-          flat fee; no T&M
                                                                                           practice rate model.         extension
                                                                                                                       without new SOW.

OPEN DECISIONS AT HANDOFF — these decisions remain OPEN as of 2026-11-30.
The Transformation Lead inherits the secretariat; decision authority stays
where noted below.

ID         Decision outstanding                                   Decision authority    Target date      Open since
--------  ------------------------------------------------------ -------------------- ---------------- -------------
OD-01     Final Annex III classification of claims-triage model   Group CRO + Legal   2026-12-15       2026-05-12
           (pending counsel opinion).
OD-02     Vendor-DPA redline resolution on network / graph        Group CIO +          2027-01-31       2026-09-18
           analytics tool (A5).                                    Procurement +
                                                                   Group DPO.
OD-03     France works-council consultation outcome on Claims     Country HR (FR) +    2026-12-20       2026-10-28
           Specialist role redesign.                                CSE engagement.
OD-04     Spain works-council consultation outcome on Claims      Country HR (ES) +    2027-01-15       2026-11-04
           Specialist role redesign.                                comité engagement.
OD-05     Group Reward decision on Fraud Model Steward             Group Reward +       2027-01-31       2026-10-30
           retention-premium framework.                            Group CHRO.
OD-06     Group HR decision on Grade C4 senior-stream pay          Group Reward +       2027-01-15       2026-11-14
           band publication timing.                                 Group CHRO.
OD-07     Group Internal Audit note on engagement-economics        Group Internal       2027-02-15       2026-10-25
           pyramid vs client-side operating-model note.             Audit.
OD-08     Second-wave AI inventory additions (expected six          Group CRO + Group   2027-02-28       2026-11-14
           systems entering pilot in Q1-2027).                      AI Transforma-
                                                                    tion Lead.
OD-09     Ireland supervisory engagement scheduling (CBI            Group CRO +         2027-01-15       2026-11-14
           briefing cadence on Annex III candidates).               Group Compliance.
OD-10     Reskilling budget confirmation for FY2027 and             Group CFO +          2026-12-15       2026-11-14
           FY2028 (currently indicative).                           Group CHRO.
```

The log and open-decisions list are the core continuity artefact. Three disciplines carry them:

- **Every open decision has a target date.** Without a date the decision drifts for 18 months. A target date forces the secretariat to escalate when the date slips.
- **Decision authority is stated separately from secretariat.** The Transformation Lead runs the secretariat; the decision authority stays with the executive function that owns it (CRO, COO, HR, Procurement, Legal). Blurring the two concentrates authority inappropriately in the Lead.
- **Dissents are recorded.** A decision log that records only outcomes is a reconstruction; one that records conditions and dissents is a record. Under regulator scrutiny, the difference is material.

### 2.4 Residual risk register

```
RESIDUAL RISK REGISTER — MMH AI PROGRAMME AT HANDOFF

Legend:
  L  = Likelihood (1-5).
  I  = Impact (1-5).
  Tier = L x I band (Low ≤ 6, Medium 7-12, High 13-20, Critical 21-25).

ID        Risk                                                   L   I   Tier     Primary owner (role)    Mitigation / treatment    Tripwire
--------  -----------------------------------------------------  --- --- -------  ----------------------- ------------------------- ---------------
R-AI-01   Final Annex III classification differs from current    2   5   Med      Group CRO + Legal       Counsel opinion by        If classified
           pilot posture, requiring retro-fit of TEVV, post-                                                 2026-12-15; TEVV         Annex III and
           market monitoring, or Art 26(7) notification.                                                     contingency plan         TEVV not in
                                                                                                             sized by Model-Risk;     place within
                                                                                                             pre-approved procure-   30 days,
                                                                                                             ment spend ring-fenced   suspend pilot.
                                                                                                             for Annex III uplift.
R-AI-02   DE / FR / NL / ES / IE works-council objections to     3   4   High     Division HR BP + Group  Pre-consultation           Any council
           Claims Specialist role redesign (national statutory                    ER + country Legal       briefings; tri-partite    objection filed;
           processes under BetrVG / code du travail / WOR /                                                 cadence with unions in   pause divisional
           ET / ICE Act 2006).                                                                              IE and NL; reskilling-   implementation.
                                                                                                             first narrative; CSE
                                                                                                             engagement in FR by
                                                                                                             2026-12-20.
R-AI-03   Reskilling take-up below 70% target in one or more     3   3   Med      Group HR L&D +          Monthly take-up report;   Take-up below 50%
           markets, driving severance exposure above plan.                        Group CHRO              country-level corrective  in any country for
                                                                                                           action triggers at 60%    two consecutive
                                                                                                           / 65% / 70% bands.         months.
R-AI-04   Vendor concentration risk in LLM provision (firm-     2   4   Med      Group CIO + Procure-     Dual-source assessment     DORA Register
           approved LLM is tenant-isolated with a single                          ment + Group CRO        in Q1-2027; DORA           material
           vendor); DORA concentration-threshold breach risk                                                Register updated on       concentration
           if additional AI use cases converge on the same                                                  each new deployment.      threshold
           vendor.                                                                                                                    approached.
R-AI-05   Model-risk / validation team capacity shortfall as    4   4   High     Group CRO + Model-      Hiring plan approved        Model-risk FTE
           Annex III candidates enter TEVV queue.                                 Risk Head               (+3 FTE by Q2-2027);       <80% of plan at
                                                                                                           use of external           Q1-2027 review.
                                                                                                           independent validators
                                                                                                           authorised for peak.
R-AI-06   Protected-characteristic effects surface in fraud     2   5   Med      Group CRO + Group D&I   Fairness audit pre-        Any subgroup
           triage (A3) when deployed at scale.                                   + Model-Risk +           deployment + annual;      effect detected
                                                                                 Compliance + DPO        protected-characteristic   in production.
                                                                                                           tripwire in canvas
                                                                                                           supervision model.
R-AI-07   Policy-exhibit drift (client-AI-use policy diverges   3   3   Med      Group Compliance +       Quarterly policy review   Any unreconciled
           from reality as new tools rolled out).                                 Group AI Transforma-    cadence; new-tool          tool in produc-
                                                                                 tion Lead                onboarding gate requires   tion >30 days.
                                                                                                           policy-alignment check.
R-AI-08   EIOPA / CBI supervisory intervention on AI-driven     1   5   Med      Group CRO + Group       Pre-engagement cadence     Regulator opens
           claims decisioning.                                                   Compliance               with CBI and EIOPA;       thematic review;
                                                                                                           quarterly briefing on     material change
                                                                                                           map and inventory.         in map.
R-AI-09   Supplier / GPAI provider change of terms disrupts     3   3   Med      Group Procurement +      Contract clauses on        Vendor material
           deployed use cases.                                                   Group CIO + Legal       change-of-terms              term change
                                                                                                           reviewed; alternate        notified.
                                                                                                           provider identified for
                                                                                                           each tool.
R-AI-10   Data-quality drift in claims corpus degrades model    3   3   Med      Group Model-Risk +      Monthly data-quality        Drift metric
           performance.                                                           Data Engineering        monitoring; alerting on    exceeds policy
                                                                                                           drift thresholds.          threshold.
R-AI-11   Internal-communication failure: employee sentiment   2   3   Low      Group Comms + Group      Quarterly pulse survey;    Sentiment drop
           on AI deteriorates faster than reskilling can                          CHRO                     targeted re-engagement    >5pp in a wave.
           absorb.                                                                                         where sentiment drops.
R-AI-12   Engagement team unavailability during three-month    2   3   Low      Engagement Partner +     Named backup responder     Response SLA
           tail compromises residual support.                                    Group Procurement        for each support line;    missed on named
                                                                                                           escalation line to        line.
                                                                                                           Engagement Partner.

Ownership transfer:
  Primary ownership of every R-AI risk transfers from engagement to client
  at handoff. The engagement team retains advisory roles on R-AI-01, R-AI-
  05, and R-AI-06 for the three-month tail (consistent with §2.5).
```

Three principles make the register useful:

- **The register is a living artefact.** The tripwire column is what keeps it alive; without tripwires the register ages into a static document that the AI Council stops looking at.
- **"High" is reserved for genuinely high risks.** Learners inflate ratings for emphasis. A register with every risk rated High is unactionable; the Transformation Lead cannot prioritise.
- **Ownership is role-level.** As with the artefact inventory, the personal-name list lives in the counterpart map; the register names the role so the risk survives personnel change.

### 2.5 Operating-cadence inheritance and residual support

```
OPERATING-CADENCE INHERITANCE — the running operation the Transformation
Lead takes over from the engagement at handoff.

Cadence                    Frequency    Attendees (role-level)             Chaired by         Secretariat        First post-
                                                                           (post-handoff)     (post-handoff)     handoff date
-------------------------  -----------  ---------------------------------  -----------------  -----------------  -----------
Group AI Council            Monthly      Group CDO (chair), Group CRO,     Group CDO           Transformation      2026-12-10
                                         Group COO, Group CHRO, Group                          Lead
                                         CIO, Group Compliance, Group
                                         DPO, Group Internal Audit (obs),
                                         Group Legal (obs), Transforma-
                                         tion Lead.
Works-council / employee-   Quarterly    Country HR BP, country Legal,     Country HR BP       Country HR BP +     DE: 2026-12-16
representation briefings     per market  works-council / employee rep                          Transformation      FR: 2027-01-21
 (DE / FR / NL / ES / IE)                chair, Transformation Lead +                           Lead (joint)       NL: 2027-01-14
                                         relevant business head.                                                  ES: 2027-02-04
                                                                                                                  IE: 2026-12-18
Model-Risk partnership      Monthly      Group Model-Risk Head, Data       Group Model-Risk    Transformation     2026-12-05
 (AI inventory + TEVV                    Science Head, relevant business   Head                Lead
 progress)                               owners, Transformation Lead.
Supervisor-sample reviews   Monthly      Division QA, business owners,     Group Compliance    Transformation     2026-12-12
 (per-category                           Transformation Lead.                                   Lead
 verification policy)
Supervisory engagement      Semi-annual  Group CRO, Group Compliance,     Group CRO           Group Compliance    Next CBI
 cadence (CBI + national                 Transformation Lead.                                                     check-in:
 CBs + EIOPA where                                                                                                 2027-01-22.
 scheduled)
Procurement + vendor        Quarterly    Group CIO, Procurement, Group    Group CIO            Transformation     2027-01-22
 review (AI tool slate)                  CRO, Group Legal, Transforma-                         Lead
                                         tion Lead.
Reskilling steering          Monthly      Group HR L&D, Group CHRO,       Group CHRO          Transformation      2026-12-18
                                         division HR BPs, country HR                           Lead
                                         BPs, Transformation Lead.
Internal communications     Quarterly    Group Comms, Group CHRO,         Group Comms          Transformation     2027-01-07
 steering                                Transformation Lead.                                                     (post-NY)

Dependencies the Lead manages into existing client governance:
  - Weekly Executive Committee: Transformation Lead attends standing AI
    slot (10 minutes), monthly deep-dive on fourth Tuesday.
  - Quarterly Board Risk Committee: Group CRO owns, Transformation Lead
    attends and prepares AI programme pack.
  - Annual AGM reporting: Group CHRO + Transformation Lead + Group Comms
    draft AI-workforce disclosure.
```

```
RESIDUAL ENGAGEMENT SUPPORT — three-month tail

Support type                         Hours per month   Response SLA    Covered by
------------------------------------ ----------------  --------------  --------------------------
On-call advisory (CRO + Transforma-   up to 20          2 business      Engagement Partner +
 tion Lead)                                              days            Delivery Lead (named).
Annex III classification opinion       up to 12          3 business      Risk & Regulatory SME
 review (R-AI-01)                                        days            team (named).
Works-council engagement review         up to 10          3 business      Change & Workforce SME
 (R-AI-02 tail)                                          days            team (named).
Model-risk partnership continuity        up to 12          3 business      Model-Risk SME team
 (R-AI-05)                                                day             (named).
Tooling / vendor diligence follow-up    up to 8           5 business      Tech SME team (named).
 (R-AI-04, R-AI-09)
Monthly check-in (joint call)           2                  Scheduled       Engagement Partner +
                                                                           Transformation Lead.

Fee basis:                        Fixed fee EUR X per month for three months, with up to 64 hours/
                                   month covered inside the fee. Hours above the cap are agreed in
                                   advance at the standard rate-card and must be approved by Group
                                   Procurement before work starts. (Reference: engagement economics
                                   model per mod-110/04 [[independent-practice-rate-utilisation-
                                   model]] — not an open-ended advisory arrangement.)

Hard end:                         2027-02-28. Any support beyond requires a new SOW. The
                                   engagement team's Council seat lapses on the same date.

Triggers for re-activation       Material change in Annex III classification (R-AI-01); works-
 before 2027-02-28:               council deadlock (R-AI-02); Model-Risk capacity failure (R-AI-05);
                                   material regulator enquiry (R-AI-08). Any of these triggers
                                   ad-hoc engagement at the fixed-fee level; above-cap hours
                                   require Procurement approval.

Record-keeping:                   All support-tail work logged in client GRC under MMH-HOC-2026-
                                   11; monthly invoice reconciles to hours and support lines.
```

The cadence table is the running operation; the support table bounds what help remains available. Together they answer the question "what, exactly, is the Transformation Lead taking on as of 2026-12-01?"

### 2.6 90-day transition plan for the Transformation Lead

```
TRANSFORMATION LEAD — FIRST 90 DAYS POST-HANDOFF

Week 1-2 (2026-12-01 to 2026-12-14): INHERIT
  - Shadow Group AI Council session (2026-12-10) with full agenda walk-
    through pre-meeting.
  - Read-ins with each role-level owner in the artefact inventory (§2.2);
    one 60-minute session each.
  - First Model-Risk partnership meeting (2026-12-05) — introduce as
    chair's secretariat.
  - First Reskilling steering (2026-12-18) — lead for the first time.
  - Verify artefact locations and access rights to all client systems
    (GRC, SharePoint).
  - Review full decision log and open-decisions list; confirm target
    dates with each decision authority.
  - Begin logbook of first-month observations (pattern of asks, gaps,
    unspoken concerns) for the 30-day review.

Week 3-6 (2026-12-15 to 2027-01-11): RUN
  - Chair first supervisor-sample review (2026-12-12).
  - Chair first procurement + vendor review (2027-01-22).
  - Lead the FR works-council briefing (joint with country HR, 2027-01-
    21); engagement advisory on call.
  - Lead the Ireland CBI preparation for the 2027-01-22 check-in; engage-
    ment advisory on call.
  - Chair Group AI Council January session.
  - 30-day review with Group COO (reporting line) and Group CRO (dotted
    line): what's running, what's slipping, what support is needed.
  - Close out any open decisions that reach target date in-window (OD-
    04 target 2027-01-15; OD-06 target 2027-01-15).

Week 7-12 (2027-01-12 to 2027-02-28): SIGN
  - Lead the Annex III classification close-out (OD-01, R-AI-01) with
    engagement advisory.
  - Lead the Group Reward decision on Fraud Model Steward retention
    premium (OD-05).
  - Lead second-wave AI inventory additions (OD-08).
  - Chair Group AI Council February session.
  - 60-day review with Group COO + CRO + CDO + CHRO: decision on any
    change to cadence, any escalation of risk, any adjustment to
    reskilling targets.
  - Prepare Board Risk Committee pack (quarterly).
  - 90-day review: formal reset of priorities for Q2-2027; review of
    reskilling programme Q1 actuals vs plan; decision on whether to
    extend / replace / terminate engagement support arrangement.

What 'done' looks like at day 90:
  - Every running cadence in §2.5 has a stable chair, secretariat, and
    minutes track.
  - Every open decision in §2.3 has either closed or had its target date
    deliberately moved (not drifted).
  - The residual risk register has had at least one full refresh; each
    risk has been reviewed by its role-level owner.
  - The Board Risk Committee has received one AI-programme pack with
    Transformation Lead as author.
  - The Transformation Lead has established their own working rhythm
    with HR, CRO, CIO, Compliance, Procurement, and D&I.
```

This plan is for the Transformation Lead's first 90 days. It is distinct from any transformation programme plan the client runs; the Lead's job in the first 90 days is to *own* the operation, not to re-plan it.

### 2.7 Governance interfaces

```
GOVERNANCE INTERFACES — where the Transformation Lead sits in the Group's
governance.

Body                                      Transformation Lead role     Reporting into         Recusal / conflict-of-
                                                                                                interest notes
---------------------------------------  --------------------------  -------------------- --------------------------
Group Executive Committee                Member (standing AI slot)    Group CEO            None material; lead's
                                                                                            interests align with the
                                                                                            Group's AI programme.
Group AI Council                          Secretariat; non-voting;    Group CDO (chair)    Lead may not chair; chair
                                          proposes agenda                                   accountability rests with
                                                                                            Group CDO.
Group Risk Committee (Board)              Attendee for AI items       Group CRO            Lead attends under CRO's
                                                                                            invitation; does not report
                                                                                            independently.
Group Executive Risk Committee            Member                      Group CRO (chair)     None material.
Group HR Committee                        Member (standing AI-        Group CHRO (chair)    None material.
                                          workforce slot)
Group Reward Committee                    Advisory                    Group CHRO             Lead recuses on Trans-
                                                                                            formation Lead role's own
                                                                                            grade / reward.
Country works-council / employee-        Joint lead with country HR  Country HR BP +        Lead's role is advisor to
 representation briefings (DE/FR/        BP                            Group ER              country HR BP; statutory
 NL/ES/IE)                                                                                   consultation lead stays
                                                                                            with country HR.
Group Internal Audit                      Audit subject; not member   Group Audit             Lead cooperates with audit;
                                                                      Committee              does not direct scope or
                                                                                            method.

Reporting lines:
  Line manager:       Group COO.
  Dotted-line:        Group CRO (for AI-risk matters).
  Consulted by:       Group CEO, Group CDO, Group CHRO, Group CIO,
                      Group Chief Compliance Officer, Group DPO.
  Reports periodically to: Group Executive Committee (monthly AI slot),
                      Group Board (quarterly via CRO).
Authority:
  Lead is the executive sponsor of the AI Transformation Programme
  (MAP-26-28). Lead has delegated authority on policy-coherence
  decisions (routine), Art 26(7) scheduling, Art 4 literacy
  curriculum approval, and secretariat agenda-setting for the AI
  Council. Lead does NOT have delegated authority on: AI Act Annex
  III classification (stays with CRO + Legal), model-risk
  determinations (stays with CRO + Model-Risk Head), procurement
  decisions above the threshold (stays with CIO + Procurement +
  CRO), or works-council statutory consultation decisions (stays
  with country HR + Legal).
```

The governance-interfaces map is where the Transformation Lead's authority is bounded. Learners who leave this map implicit install the Lead as a power centre they should not be; learners who draw it explicitly let the Lead do the role with confidence.

### 2.8 Change-of-personnel continuity

```
WHAT HAPPENS IF THE TRANSFORMATION LEAD CHANGES

Trigger                                  Immediate action                            Named interim owner           Target replacement window
---------------------------------------  ------------------------------------------  --------------------------  --------------------------
Lead resigns or leaves                   Group COO notifies Group AI Council;        Group CDO (as AI Council    8 weeks for permanent hire;
                                          interim secretariat appointed within        chair) + Group HR BP         3 weeks for interim coverage.
                                          one business week.                          (programme).
Lead on extended leave (>6 weeks)        Interim secretariat appointed within        Nominated deputy within       Scope-limited to secretariat
                                          five business days.                          Programme Office (role        duties and routine policy
                                                                                      maintained outside this        coherence; no new strategy
                                                                                      pack).                         decisions.
Lead role reorganised                     Group COO + Group CDO + Group CHRO          Role spec updated via         Normal reorganisation timeline.
                                          jointly re-scope the role before hire.      Group HR.

Artefact continuity:
  All artefacts in §2.2 are stored in client systems with role-level
  ownership. Nothing in the pack is dependent on a specific individual
  (including Siobhán McCarthy) remaining in the Transformation Lead
  role. The counterpart map ([[cross-functional-counterpart-map]])
  carries personal-name continuity separately and is re-issued on
  every personnel change.

Supervisory continuity:
  Supervisor cadence (§2.5) continues with the interim secretariat.
  Group CRO retains supervisory-engagement leadership irrespective of
  Transformation Lead continuity.
```

### 2.9 Acceptance ceremony

```
ACCEPTANCE CEREMONY — 2026-11-30

Session:    Group AI Council Extraordinary Session, 09:30-12:00 CET.
Venue:      Group HQ, boardroom 2 (physical) + Teams (secondary).
Chair:      Group CDO (Group AI Council chair).
Attendees:  Signing parties per §2.1 charter; observers as agreed.

Agenda:
  09:30  Charter confirmation + statement of intent (Chair).
  09:40  Artefact inventory review: each A / AR / D state confirmed by
          the named client-side owner; AR remediation items confirmed
          with target dates and owners.
  10:40  Decision log confirmation + open-decisions list acceptance;
          each decision authority confirms ownership of their open
          decisions.
  11:10  Residual risk register acceptance; each R-AI primary owner
          confirms transfer-in.
  11:30  Operating-cadence inheritance confirmation; §2.6 90-day plan
          accepted by Transformation Lead and reporting line.
  11:40  Residual support confirmation; Procurement signs the three-
          month fixed-fee arrangement.
  11:50  Formal acceptance memo signed by all signing parties.
  11:55  Public-facing communication authorised (to employees + works-
          councils + supervisors + relevant external parties).
  12:00  Close.

Outputs:
  (i)   Signed acceptance memo (template in §2.10).
  (ii)  Updated artefact inventory with every A / AR / D state con-
         firmed and remediation items dated.
  (iii) Updated decision log with the acceptance decision recorded.
  (iv)  Updated residual risk register with transfer-in notations
         on each R-AI item.
  (v)   Scheduled dates for the first post-handoff instance of every
         cadence in §2.5.
  (vi)  Internal communication (employee-wide) drafted by Group Comms
         and published by the following business day.
```

### 2.10 Signed acceptance memo (template)

```
MEMORANDUM OF ACCEPTANCE — MMH AI TRANSFORMATION PROGRAMME HANDOFF

From:  Siobhán McCarthy, Group AI Transformation Lead
To:    Group AI Council
Date:  2026-11-30
Ref:   MMH-HOC-2026-11-v1.0

I accept the handoff of the Meridian AI Transformation Programme
(MAP-26-28) from [consulting firm] as of 2026-12-01 00:00 CET,
on the basis of:

  (a) the artefact inventory at §2.2 of the handoff pack, with the
      acceptance states (A / AR / D) and remediation items as
      recorded;
  (b) the consolidated decision log and open-decisions list at
      §2.3, with each open decision owned by the named decision
      authority;
  (c) the residual risk register at §2.4, with each risk's primary
      ownership transferring to the named client-side role on this
      date;
  (d) the operating-cadence inheritance at §2.5 and the governance-
      interfaces map at §2.7;
  (e) the three-month residual engagement support arrangement at
      §2.5, ending 2027-02-28;
  (f) the 90-day transition plan for my role at §2.6.

I confirm that:
  - All artefacts above are lodged in Group systems under the IDs
    recorded in §2.2.
  - The cadence in §2.5 resumes on the dates listed, with the
    chairs and secretariats as named.
  - The residual risks in §2.4 are on the Group AI Council agenda
    at monthly cadence.

Co-signatories confirm acceptance of their obligations as named
in the pack:

  Signed:  Group CDO (AI Council chair) — __________________
          Group CRO — __________________
          Group COO — __________________
          Group CHRO — __________________
          Group CIO — __________________
          Group Chief Compliance Officer — __________________
          Group DPO — __________________
          Group Head of Internal Audit (observer) — ________
          Group Legal (observer) — __________________
          Engagement Partner, [consulting firm] — __________

Filed:  MMH records system, record ID MMH-HOC-2026-11-ACPT-01.
```

---

## Implementation

The learner implements the handoff pack that transfers ownership of the AI change programme to a named in-house Transformation Lead. Concretely:

1. **Draft the handoff charter (§2.1).** One signed page: from (engagement team), to (named Transformation Lead), effective date, residual engagement support, acceptance criteria, governance. The charter is signed before any artefact moves; without the charter the handoff is informal and the accountability gap opens immediately.
2. **Build the artefact inventory with acceptance state (§2.2).** A table of every material artefact produced across mod-108 (policy exhibit, vendor-selection matrix, inventory), mod-109 (per-category verification policy, sign-off chain), mod-110 (client-side relevance of leverage model), and mod-111 (workforce-impact map, role-redesign canvases). Per artefact: version, date, acceptance state (A / AR / D), client-side owner by role, and location in *client* systems (not a consulting drive). AR items carry target dates and owners.
3. **Compile the decision log and open-decisions list (§2.3).** ID, date, decision, who decided, basis, and dissents or conditions per material decision. The open-decisions list carries every pending decision with target date and decision authority (distinct from secretariat). A log that records only outcomes fails under regulator scrutiny.
4. **Populate the residual risk register (§2.4).** Defined, discriminating scale; mitigation, owner, and measurable tripwire per risk. A register with every risk marked High is a scoring failure.
5. **Map operating-cadence inheritance and bounded residual support (§2.5).** Each inherited meeting: frequency, chair, secretariat, first post-handoff date. Residual engagement support: hours, response SLA, triggers for re-activation, hard end date, fee basis. Open-ended support is an unfunded liability.
6. **Draft the 90-day transition plan for the Lead (§2.6).** Inherit → Run → Sign cadence across weeks 1-2, 3-6, 7-12. The plan is an orientation and ownership-transfer plan for the *role's* first 90 days, not a project plan for the client's transformation.
7. **Specify governance interfaces (§2.7).** The Lead's delegated authority is explicit; the "does NOT have delegated authority" list is equally explicit. Chairships, memberships, secretariats, and recusal rules are stated against the AI Council, Risk Committee, Executive Committee, works-council interfaces, and the supervisory-engagement line.
8. **Address change-of-personnel continuity (§2.8).** Interim ownership, target replacement window, and artefact continuity when the Lead role itself turns over. The pack survives the Lead changing.
9. **Schedule the acceptance ceremony (§2.9).** Attendees, agenda, artefacts reviewed, decisions recorded. The ceremony is the moment ownership transfers in writing; without it the handoff is a drive-share.
10. **Prepare the signed acceptance memo template (§2.10).** Co-signatories by role, ready for signature at the ceremony and filing in the client's records system.

A learner implementation is ready to adopt when the charter is one signed page naming all parties and acceptance criteria, every material artefact has an acceptance state and a client-side owner by role, A / AR / D classifications are used correctly, the decision log carries basis and dissents (not just outcomes), the risk register uses a discriminating scale with measurable tripwires, cadence inheritance lists first post-handoff dates, residual support is bounded in hours and date with a fee basis, the 90-day plan is scoped to the role, governance interfaces bound the Lead's authority explicitly, personnel continuity is addressed, the ceremony has agenda and outputs, the acceptance memo template is ready for signature, and every owner (except the Lead themselves at the ceremony) is role-level.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **Handoff charter is present, one page, signed.** The charter names from, to, when, under what support, under whose governance, and against what acceptance criteria. Missing charter → failed submission.
2. **Artefact inventory names every material artefact.** The inventory covers every artefact produced across mod-108, mod-109, mod-110 (client-side relevance), and mod-111, each with version, date, acceptance state, client-side owner by role, and location in client systems. An artefact listed without a location is still on the consulting-side drive.
3. **Acceptance state has explicit A / AR / D classifications.** "Accepted with Remediation" is a real state; A is reserved for artefacts with no open items. AR items have target dates and owners; without them the state is a hidden D.
4. **Decision log covers the material decisions of the engagement.** Each entry has an ID, date, decision, who decided, basis, and dissents or conditions. A log with only outcomes is incomplete.
5. **Open-decisions list names every pending decision with target date and decision authority.** "TBC" is not a target date. The decision authority is distinct from the secretariat.
6. **Residual risk register uses a defined scale and the ratings are discriminating.** A register with every risk marked High is a scoring failure. The register names a mitigation, owner, and tripwire for every risk.
7. **Operating-cadence inheritance names each inherited meeting with frequency, chair, secretariat, and first post-handoff date.** Cadences without first-post-handoff dates slip silently.
8. **Residual engagement support is bounded.** Hours, response SLA, triggers, hard end date, fee basis. "We're here if you need us" is an unfunded liability, not a support arrangement.
9. **90-day transition plan is for the Lead's first 90 days, not the programme.** Inherit → Run → Sign cadence. A 90-day plan that describes the programme's next 90 days has mistaken the subject.
10. **Governance-interfaces map names the Lead's authority and bounds it.** The Lead's delegated authority list is explicit; the "does NOT have delegated authority" list is equally explicit.
11. **Change-of-personnel continuity is addressed.** The pack survives the Lead changing; interim ownership, target replacement window, and artefact continuity are stated.
12. **Acceptance ceremony is scheduled with agenda, outputs, and signing parties.** A handoff without a ceremony is a drive-share.
13. **Acceptance memo template is present and ready for signature.** Co-signatories are named by role.
14. **Every owner is role-level, not individual-level.** Personal names (except the Transformation Lead themselves at the ceremony) belong in the counterpart map.
15. **No unresolved `<!-- research-pending: ... -->` markers remain in the submission.**

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 22+/30 with no zero in dimensions 1, 2, 3, 4, 6, 7, 9, 10, or 12.

| # | Dimension | 0 = absent | 1 = shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Handoff charter** | Absent | Present but unsigned / missing acceptance criteria | One page, signed, names all parties + support + acceptance criteria |
| 2 | **Artefact inventory with A/AR/D** | Absent or partial | Inventory present without A/AR/D state | Full inventory with state, owner, location in client systems, AR items dated |
| 3 | **Decision log** | Absent | Outcomes only | ID + date + decision + authority + basis + dissents/conditions |
| 4 | **Open-decisions list** | Absent | Named without target dates | Target date + decision authority (distinct from secretariat) for each |
| 5 | **Residual risk register** | Absent or everything High | Register present, ratings undiscriminating | Scale defined, discriminating ratings, mitigation + owner + tripwire |
| 6 | **Operating-cadence inheritance** | Absent | Cadences named without first post-handoff date | Cadence, frequency, attendees, chair, secretariat, first date |
| 7 | **Residual support bounded** | Open-ended | Hours or end-date only | Hours + SLA + triggers + fee basis + hard end date |
| 8 | **90-day transition plan** | Absent | Programme plan not role plan | Inherit → Run → Sign with named milestones for the Lead |
| 9 | **Governance-interfaces map** | Absent | Reporting line only | Authority bounded; "does NOT have" list present |
| 10 | **Change-of-personnel continuity** | Absent | Mentioned | Interim owner + replacement window + artefact-continuity principle |
| 11 | **Acceptance ceremony** | Absent | Meeting mentioned | Agenda + outputs + signing parties + ceremony-date |
| 12 | **Acceptance memo template** | Absent | Draft memo only | Full template with every co-signatory named |
| 13 | **Role-level ownership discipline** | Owners as individuals | Mixed | All owners named by role (except Lead's own identity) |
| 14 | **Consistency with upstream artefacts** | Not referenced | Referenced without state | Explicit cross-reference to policy exhibit, workforce-impact map, canvases |
| 15 | **No unresolved markers at submission** | Multiple | One | Zero |

Score template:

```
Handoff charter                            /2
Artefact inventory with A/AR/D             /2
Decision log                               /2
Open-decisions list                        /2
Residual risk register                     /2
Operating-cadence inheritance              /2
Residual support bounded                   /2
90-day transition plan                     /2
Governance-interfaces map                  /2
Change-of-personnel continuity             /2
Acceptance ceremony                        /2
Acceptance memo template                   /2
Role-level ownership discipline            /2
Consistency with upstream artefacts        /2
No unresolved markers                      /2
                                          ────
Total                                     /30
```

---

## 5. Common mistakes

- **Throw-it-over-the-wall handoff.** A shared drive, a 90-minute wrap-up, and the engagement team disappears. The Transformation Lead inherits ambiguity, residual risks surface as surprises, and the client re-opens decisions the engagement thought were closed. The remedy is a deliberate pack with named acceptance states and a signed ceremony.
- **Open-ended "we're here if you need us" support.** An unbounded, unfunded tail is not support; it is a liability that neither the engagement economics ([[independent-practice-rate-utilisation-model]]) nor the client's procurement can tolerate. The honest arrangement names hours, SLA, triggers, fee, and hard end date.
- **Confusing A with AR.** Learners collapse Accepted-with-Remediation into Accepted to make the pack look tidier. The result is that the remediation items go unowned and un-dated. Honest AR is more valuable than cosmetic A.
- **Treating the Transformation Lead as a continuation of the engagement team.** The Lead sits inside the client's governance and reports to the client's executive. A pack whose language, formats, and governance references are the engagement's (not the client's) installs a parallel structure. Reformat for the client's own systems; use the client's governance language.
- **Decision log without rationale or authority.** A log that records only outcomes fails under regulator scrutiny. Every entry needs who decided, under what authority, on what basis, and what dissent or condition applied.
- **Open-decisions without target dates.** Decisions without dates drift for 18 months. A target date is the minimum operational discipline; it can be moved deliberately, but it cannot be absent.
- **Residual risk register with everything rated High.** A register in which every risk is High is unactionable. Discriminating ratings produce a prioritised list the Lead can work from.
- **Ownership as named individuals.** The pack is a role-level artefact; personal names belong in the counterpart map. Named individuals in the pack make it a snapshot; role-level ownership makes it survive personnel change.
- **Cadence table without first post-handoff dates.** Cadences without first dates slip. First-date discipline is what makes the inheritance real on day one.
- **90-day plan for the programme, not the Lead.** The 90-day plan is for the Lead's first 90 days in post, not the programme's next 90 days. Mixing the two pushes the programme plan into the Lead's orientation window.
- **Governance-interfaces map without authority bounds.** Without the "does NOT have delegated authority" list, the Lead becomes a power centre that the CRO, CIO, and country HR do not intend. The explicit bound protects the Lead.
- **No change-of-personnel continuity.** A pack written only around Siobhán McCarthy's day-one is fragile. The pack has to survive her departure, maternity leave, or secondment.
- **Acceptance ceremony as formality.** Learners mock up the ceremony and omit the agenda-item-by-agenda-item walkthrough. The ceremony is where every owner says "yes, I own this" in front of the Chair; shortcutting it loses the accountability transfer.
- **Pack lodged on consulting-side drive.** The pack has to live in the client's systems at handoff. Learners who leave the artefact URLs pointing to the consulting SharePoint have not completed the handoff.
- **Missing cross-references to upstream work.** A handoff pack that does not explicitly tie each artefact to the policy exhibit, workforce-impact map, canvases, verification policy, and inventory produces a pack the Lead cannot defend when the AI Council asks "why this?"

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework 1.0.** The handoff instantiates `GOVERN-1` (policies, processes, procedures and practices for AI governance are in place), `GOVERN-2` (accountability structures are in place — the acceptance ceremony is where accountability transfers), `GOVERN-5.1` (processes for engagement with affected communities — the works-council cadence inherits here), `MANAGE-2.1` (resources required to manage AI risks allocated — the post-handoff support window is an allocation), and `MEASURE-2.6` (the inherited monitoring cadences are the ongoing-monitoring operationalisation). <https://www.nist.gov/itl/ai-risk-management-framework>
- **EU Artificial Intelligence Act (Regulation (EU) 2024/1689).** The inherited cadences implement Article 4 (AI literacy continues under the client), Article 14 (human-oversight evidence collection continues), Article 17 (quality-management-system obligation for high-risk systems — the policy exhibit and inventory are QMS components), Article 26(7) (worker-information cadence continues under the client), and Article 72 (post-market monitoring — the tripwires in the residual risk register). <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>
- **OWASP Machine Learning Security Top 10.** `ML09` (Output Integrity Attack) is the technical frame for the residual risks that touch model-drift and verification-practice continuity (R-AI-05, R-AI-10). <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** ATLAS catalogues failure modes (hallucination, misattribution, over-confident synthesis) that make the inherited verification cadences load-bearing. <https://atlas.mitre.org/>

Standards and regulators the pack points at (learner verifies current wording against the applicable text):

- Solvency II (Directive 2009/138/EC) and EIOPA conduct supervision; Digital Operational Resilience Act (Regulation (EU) 2022/2554); General Data Protection Regulation (Regulation (EU) 2016/679); Insurance Distribution Directive (Directive (EU) 2016/97); national works-council statutes referenced in §2.4 (BetrVG; code du travail; WOR; Estatuto de los Trabajadores; Employees (Provision of Information and Consultation) Act 2006).

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- The client's actual artefact store IDs, records-management conventions, and system of record naming.
- The client's actual governance-body membership and chairing conventions.
- The client's actual Executive Committee and Board cadences.
- The engagement's actual SOW references, rate card, and three-month-tail fee.
- The actual names of the Transformation Lead and co-signatories (this solution uses an illustrative name solely to make the worked ceremony concrete).

Chapter cross-references (from the learning repo):

- `mod-111/01` — [[workforce-impact-map]] — the map handed over at §2.2.
- `mod-111/02` — [[role-redesign-canvas]] — the two canvases handed over at §2.2.
- `mod-111/04` — [[cross-functional-counterpart-map]] — the personal-name continuity artefact the Lead maintains alongside this pack.
- `mod-108/03` — [[client-ai-use-policy-exhibit]] — the policy exhibit handed over at §2.2.
- `mod-108/02` — [[vendor-selection-matrix]] — the vendor matrix handed over at §2.2.
- `mod-108/04` — [[engagement-ai-inventory-artifact]] — the AI inventory handed over at §2.2.
- `mod-109/01` — [[per-category-verification-policy]] — the verification policy handed over at §2.2.
- `mod-109/04` — [[sign-off-chain-and-provenance-ledger]] — the sign-off ledger handed over at §2.2.
- `mod-110/04` — [[independent-practice-rate-utilisation-model]] — the engagement economics basis for the bounded support tail.
