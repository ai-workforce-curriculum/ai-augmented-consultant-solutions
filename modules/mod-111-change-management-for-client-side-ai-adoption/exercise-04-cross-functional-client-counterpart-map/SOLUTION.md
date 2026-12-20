# Exercise 04 — Cross-Functional Client Counterpart Map — Solution

> Reference solution for `mod-111-change-management-for-client-side-ai-adoption/exercise-04-cross-functional-client-counterpart-map`.
>
> This is a **design exercise with a runnable artifact**. The learner's deliverable is a cross-functional counterpart map that pairs every member of the engagement team with named client-side counterparts across the functions the engagement touches — Executive, Risk, Compliance, HR, IT, Procurement, DPO, D&I, Internal Audit, country Legal and country HR, works-council interfaces, and the newly-created AI Transformation Lead role. Grade on whether the map pairs *people, not functions*, whether each pairing has an explicit purpose and information-right, whether escalation and recusal paths are named, whether the map respects the client's own authority structure (rather than installing the consultancy as the senior partner), and whether it is maintained across personnel change on either side.

---

## 1. Solution overview

A cross-functional counterpart map is not an org chart and not a stakeholder list. It is a working artifact that names the person on the engagement team who is the primary counterpart to each named person on the client side, with the purpose of the relationship, the cadence it is run at, the information that passes through it, the decisions that are taken through it, the escalation path when the pairing stalls or breaks, and the maintenance rules that keep it current when either side's post holder changes. The failure mode this exercise exists to kill is the "everyone talks to everyone" counterpart map — a shapeless matrix where every consultant can call any client stakeholder, there is no principled information discipline, the client's own authorities are routinely bypassed, and the engagement team's partner-in-charge is frozen out of the relationships the engagement depends on. A deliberate counterpart map produces disciplined access, clean information flow, and a client that trusts the engagement because the engagement respects the client's own authority structure.

A well-formed counterpart map has nine elements:

1. **Map purpose and principles.** One paragraph that names what the map is for, who it is for, how it relates to the handoff pack ([[handoff-to-transformation-lead]]) and the workforce-impact map ([[workforce-impact-map]]), and the five or six operating principles that govern it (single primary counterpart, information rights, escalation discipline, recusal and conflict of interest, maintenance on personnel change, client-first authority).
2. **Engagement team roster with named people, roles, and seniority.** The engagement side listed by name, grade or practice seniority, role in the engagement, time commitment, and location. Grades on the engagement side are the practice's own (Associate, Consultant, Manager, Senior Manager, Director, Partner) — not translations of the client's grades.
3. **Client-side roster with named people, roles, and reporting lines.** The client side listed by name, title, grade in the client's framework, reporting line, country / location, decision authority (what they can sign off), and recusal notes.
4. **Primary counterpart pairings matrix.** For every client-side role in the map, the primary counterpart on the engagement side and the back-up. Primary is the one person on the engagement side authorised to initiate contact; back-up is the named deputy for continuity.
5. **Purpose, cadence, and information right per pairing.** For every pairing: what the relationship is for, how often it is run, what information is routinely shared through it, what decisions are routinely taken through it, and what is explicitly *not* shared through it.
6. **Escalation paths, including dissent and stall paths.** If the pairing produces a disagreement, how does the pairing escalate? If the pairing stalls (no response, no engagement), who intervenes on each side? If the pairing is bypassed by either side, how is the breach reset?
7. **Recusal and conflict-of-interest register.** Specific recusals the engagement team has from specific client-side relationships (prior employment, family relationships, named audits or litigation, shareholdings, prior consulting roles at competitors). Each recusal names the alternate counterpart.
8. **Works-council / employee-representation interface rules.** The counterpart relationships into country works-councils and employee representation are special: statutory, country-specific, and never directly consultant-to-worker-representative without country HR involvement. The map codifies the discipline.
9. **Maintenance rules.** When the map is re-stated (on every material personnel change), who approves updates, where the authoritative version lives, and how out-of-date entries are flagged. Personal-name maps rot fast; without maintenance rules the map is a snapshot of a particular Tuesday.

Seven cross-functional-counterpart realities the discipline targets:

- **The map pairs people, not functions.** "Group HR" is not a counterpart; "Priya Shah, Group HR Director" is. Function-level pairings hide who actually takes the call, who signs off, who is on leave. The working map is personal; the obligations panel of the workforce-impact map stays role-level to survive personnel change.
- **One primary per client-side role.** A client-side stakeholder with three engagement-side primary counterparts receives three asks, three answers, and three briefings per topic. The engagement loses coherence; the client loses patience. The map names one primary and one back-up per client-side role.
- **The information right is a bounded permission, not a general licence.** Access to the Group CRO is to discuss AI-risk programme matters, not to advise on cyber-risk unless the engagement scope extends. A counterpart map that fails to bound information rights invites scope creep and governance breaches.
- **Decisions do not flow through the map; signals and drafts flow through the map.** Decisions are taken in the client's own governance (AI Council, Executive Committee, Risk Committee, country consultation). The counterpart map is the channel for drafts to be prepared, signals to be exchanged, and briefings to be given; it does not replace the client's decision bodies.
- **Works-council relationships are statutory and country-specific.** An engagement team member who speaks directly to a Betriebsrat or CSE chair without country HR present has bypassed the statute. The map encodes "never direct" discipline.
- **Recusals are declared up-front, not when challenged.** A consulting manager who worked at the client ten years ago, or at a competing insurer three years ago, or whose spouse works in the client's HR function, has a recusal. Declaring it up-front builds trust; declaring it when challenged builds suspicion. The register is where the engagement makes recusals visible.
- **The map ages fast and must be maintained.** On the client side, people move: promotions, maternity leave, secondments, internal reorganisations, departures. On the engagement side, people roll onto new engagements, take leave, or leave the firm. The map must have a maintenance rule that forces re-statement; without it, callers follow a stale list and the relationship model degrades.

This solution carries the technique on the engagement used across mod-108, mod-109, mod-110, and mod-111: **Meridian Mutual Holdings** (EU mutual P&C group). The map is drawn at month 9 of the 12-month engagement, immediately before the handoff pack ([[handoff-to-transformation-lead]]) is finalised — so that the Transformation Lead inherits a current counterpart map that she can maintain. Names in §2.2 and §2.3 are illustrative placeholders chosen to make the worked example concrete; the learner substitutes real names when adapting the artifact.

The discipline instantiates **NIST AI RMF 1.0** `GOVERN-2.1` (roles and responsibilities documented), `GOVERN-5.1` (processes for engagement with affected AI actors), `GOVERN-5.2` (mechanisms for input from relevant AI actors), and `GOVERN-3.1` (decisions on AI risk management are documented). It instantiates **EU AI Act** Article 14 (human oversight — the Lead's governance interfaces depend on clean counterpart access), Article 26(7) (worker-information cadence — the works-council interface rules operationalise it), Article 4 (AI literacy proportionality — the information rights column bounds what each counterpart needs to know). It supports the **ICAEW / IESBA Code of Ethics for Professional Accountants** principles on independence, objectivity, and confidentiality that apply to the engagement side.

---

## 2. Worked answer

### 2.1 Map purpose and operating principles

```
COUNTERPART MAP — PURPOSE AND OPERATING PRINCIPLES

Map purpose:
  Name the single primary engagement-side counterpart and the back-up
  for every client-side stakeholder role that matters to the AI
  Transformation Programme (MAP-26-28). Bound what passes through each
  pairing. Codify escalation when pairings stall. Keep the map current
  across personnel change on either side.

For whom:
  Primary audience: engagement partner-in-charge, engagement manager,
  engagement team members, Group AI Transformation Lead.
  Secondary audience: client COO (reporting line of the Lead), Group
  CRO, Group CHRO, Group CDO, Group Internal Audit (sees recusal
  register on request), Group Chief Procurement Officer.

Relation to other artefacts:
  Workforce-impact map ([[workforce-impact-map]]) names owners by role
  (role-level, personnel-neutral); this map names owners by person
  (current post-holders). When a post-holder changes, this map is
  re-issued; the workforce-impact map does not.
  Handoff pack ([[handoff-to-transformation-lead]]) references this
  map as the personal-name continuity artefact.

Operating principles:
  P1. Single primary and single back-up per pairing. A client-side
      stakeholder has one primary engagement counterpart at a time;
      the back-up is the named deputy for continuity.
  P2. Information rights are bounded. Each pairing names the specific
      information set that is routinely shared; everything else is
      out-of-scope unless explicitly extended by the Partner-in-
      Charge.
  P3. Decisions do not flow through the map. Decisions are taken in
      the client's own governance (AI Council, Executive Committee,
      Risk Committee, country consultation). Pairings prepare drafts
      and exchange signals that feed decisions, not take them.
  P4. Works-council and employee-representation relationships are
      statutory and routed through country HR. No direct engagement-
      side contact with works-council / CSE / Betriebsrat / OR /
      comité without country HR present.
  P5. Recusals are declared up-front. The register at §2.7 is
      maintained from the kick-off of the engagement.
  P6. Client-first authority. Where the map pairs a junior engagement-
      side consultant with a senior client-side officer, the pairing
      is anchored by a senior-engagement-side back-up. Seniority
      asymmetries are visible and bounded.
  P7. Map is re-issued on material personnel change. Change triggers
      and maintenance cadence per §2.9.
  P8. The map is a confidential working artefact. It is shared with
      the named audience, not published; names on the map are
      considered Confidential-Internal under the client's data
      classification.
```

### 2.2 Engagement team roster (illustrative)

```
ENGAGEMENT TEAM ROSTER — MMH AI Transformation engagement
Firm: [consulting firm]
SOW: MMH-SOW-25-04. Period: 2026-03-01 to 2027-02-28 (incl. tail).

Name                       Grade        Role on engagement        Time commitment   Location     Dial-in to client
-------------------------  -----------  ------------------------  ----------------  -----------  -------------------
Alex Novak                 Partner       Partner-in-Charge;       20% FTE           Dublin IE    Monthly AI Council,
                                         senior client liaison.                                   quarterly ExCo, as
                                                                                                  needed.
Priya Shah*                Director      Risk & Regulatory SME    40% FTE           London UK    AI Council (SME
                                         Lead; Model-Risk and                                      alternate),
                                         Annex III specialist.                                     Model-Risk
                                                                                                  partnership.
                                                                                                  [* note to avoid
                                                                                                    name confusion
                                                                                                    with Group HR
                                                                                                    Director; see
                                                                                                    recusal §2.7.]
Jonas Weber                Senior Mgr    Change & Workforce SME   75% FTE           Munich DE    Reskilling steering,
                                         Lead; country-HR                                          country HR BPs,
                                         liaison; works-council                                    ER briefings (with
                                         interface SME.                                            country HR).
Léa Bernard                Senior Mgr    Engagement Delivery      100% FTE          Paris FR     Programme Office,
                                         Lead (PMO) + policy                                       weekly PMO,
                                         and inventory SME.                                        Transformation
                                                                                                  Lead daily.
Ciara Doyle                Manager       Policy and Compliance    100% FTE          Dublin IE    Group Compliance,
                                         Co-ordinator; AI Act                                      Chief Compliance
                                         specialist.                                               Officer,
                                                                                                  secretariat for
                                                                                                  verification
                                                                                                  policy.
Mohammed Karim             Manager       Model-Risk and TEVV      75% FTE           London UK    Group Model-Risk,
                                         Co-ordinator.                                             Data Science,
                                                                                                  Internal Audit on
                                                                                                  model governance.
Isabela Rocha              Manager       Procurement and Vendor   50% FTE           Lisbon PT    Group Procurement,
                                         Diligence Co-ordinator.                                   Group CIO's
                                                                                                  Office, vendor
                                                                                                  counsel.
Hannah Kelly               Consultant    Change & Workforce       100% FTE          Dublin IE    Group HR BPs,
                                         (role-redesign canvases,                                  reskilling L&D,
                                         supervisor samples).                                      country HR (with
                                                                                                  Jonas as back-up).
Tomás Ferreira             Consultant    Policy and Inventory     100% FTE          Lisbon PT    Divisional
                                         (mod-108 execution).                                      Compliance,
                                                                                                  Compliance
                                                                                                  secretariat
                                                                                                  (with Ciara as
                                                                                                  back-up).
Emilia Novakova            Associate     Delivery analyst;        100% FTE          Prague CZ    PMO under Léa;
                                         research and                                              analysis, decks,
                                         artefact production.                                      records.
Marcus Lindström           Associate     Risk Analyst                100% FTE        Stockholm SE  Model-Risk
                                         (under Mohammed).                                        secretariat.
```

Notes on the engagement roster:

- **Grade column is the practice's own.** Mapping grades to the client's framework is tempting but misleading; the client's grading is in §2.3, and the two should not be collapsed into a single scale.
- **Time commitment is a management-of-expectation column.** The client knows at kick-off who is full-time and who is part-time; the counterpart map carries the signal so that expectations on availability are set honestly.
- **The "dial-in to client" column pre-emptively catalogues the standing cadences each engagement-side consultant participates in.** It is not a schedule; it is a scope statement.

### 2.3 Client-side roster (illustrative)

```
CLIENT-SIDE ROSTER — Meridian Mutual Holdings, as of 2026-11-30

Executive (Group)
Name                      Title                               Grade  Reporting line      Country    Decision authority
------------------------  ---------------------------------   -----  -----------------   ---------  --------------------------
Aidan Burke                Group CEO                           E1     Board              IE         Full executive
                                                                                                   authority.
Group Executive Committee (members)
Rohan Mehta                Group CDO                            E2     CEO                IE         AI Council chair;
                                                                                                   data authority.
Isabelle Fournier          Group CRO                            E2     CEO                IE         Enterprise risk;
                                                                                                   AI model-risk;
                                                                                                   DORA; co-signs
                                                                                                   Annex III.
Markus Bauer                Group COO                           E2     CEO                IE         Operations; Trans-
                                                                                                   formation Lead
                                                                                                   reporting line.
Priya Shah-Patel*          Group CHRO                           E2     CEO                IE         HR authority;
                                                                                                   reward sign-off;
                                                                                                   ER final say.
                                                                                                   [* note: see
                                                                                                    recusal §2.7
                                                                                                    for name conflict
                                                                                                    with engagement-
                                                                                                    side Priya Shah.]
Eoin O'Neill                Group CIO                            E2     CEO                IE         IT authority;
                                                                                                   vendor authority
                                                                                                   above threshold
                                                                                                   (with CRO).
Caterina Rossi              Group CFO                            E2     CEO                IE         Financial auth-
                                                                                                   ority; approves
                                                                                                   support arrange-
                                                                                                   ments.
Ferdinand Vogt              Group Chief Compliance Officer      E3     CRO                DE         Compliance auth-
                                                                                                   ority; AI Act
                                                                                                   co-sign.
Louis Girard                Group DPO                             E3     CRO                FR         GDPR authority;
                                                                                                   Art 22 sign-off.
Siobhán McCarthy             Group AI Transformation Lead (new)  E3     COO (dotted CRO)   IE         Programme exec'n;
                                                                                                   secretariat.

Second tier — functional leadership
Niamh Donnelly              Head of Claims (Personal Lines)      E4     Division COO       IE          Personal lines
                                                                                                   claims authority.
Aslak Bergstrom             Head of Claims (SME Commercial)      E4     Division COO       IE         SME claims.
Henrik Jansen                Head of SIU (Group)                 E4     Group CRO           NL         Fraud.
Emilia Varga                Head of Underwriting (Personal)       E4     Division COO       IE         UW.
Ricardo Diaz                 Head of Underwriting (SME)           E4     Division COO       ES         UW.
Philomena Ryan                Head of Model-Risk & Validation    E4     Group CRO           IE         Validation.
Ana Lopes                    Head of Internal Audit               E4     Board              PT          Independent
                                                                                                   assurance.
Fatima Khan                  Group Head of ER (industrial         E4     CHRO                IE          ER authority.
                             relations)
Maeve Costigan                Group Head of Reward                 E4     CHRO                IE         Grading, pay.
Richard Warner                Group Head of L&D                    E4     CHRO                IE          Reskilling L&D.
Diego Moreno                  Group Head of Procurement           E4     CFO                 ES          Procurement.
Sanjay Iyer                   Group Head of D&I                    E4     CHRO                IE         D&I.
Katja Lindqvist               Group Head of Comms                 E4     CEO                 SE          Comms.

Country HR BPs (programme-relevant)
Clara Schneider                DE Country HR BP (Claims +         F1     CHRO                DE          DE statutory.
                              Underwriting)
Thomas Lefèvre                 FR Country HR BP (Claims +         F1     CHRO                FR          FR statutory.
                              Underwriting)
Marieke Jansen                 NL Country HR BP                    F1     CHRO                NL          NL statutory.
Sara Delgado                    ES Country HR BP                    F1     CHRO                ES          ES statutory.
Sinéad Flynn                    IE Country HR BP                    F1     CHRO                IE          IE statutory.

Country Legal (programme-relevant)
Werner Hoffmann                 DE Legal Counsel                     F1     Group Legal        DE          DE process.
Chantal Moreau                   FR Legal Counsel                      F1     Group Legal        FR          FR process.
Pieter de Vries                   NL Legal Counsel                     F1     Group Legal        NL          NL process.
Lucia Martínez                   ES Legal Counsel                      F1     Group Legal        ES          ES process.
Aoife O'Brien                     IE Legal Counsel                     F1     Group Legal        IE          IE process; also
                                                                                                   co-signs engage-
                                                                                                   ment contracts.

Works-council / employee representation interfaces (NOT direct contacts)
Betriebsrat chair (Group,        —                                   —      Statutory under   DE          Routed through
DE)                                                                        BetrVG.                      Clara Schneider.
CSE Group chair (FR)             —                                   —      Statutory under   FR          Routed through
                                                                           code du travail.             Thomas Lefèvre.
Ondernemingsraad chair (NL)      —                                   —      Statutory under   NL          Routed through
                                                                           WOR.                         Marieke Jansen.
Comité de empresa chair (ES)    —                                   —      Statutory under    ES          Routed through
                                                                           Estatuto de los              Sara Delgado.
                                                                           Trabajadores.
Information & Consultation       —                                   —      Statutory under    IE          Routed through
Forum chair (IE)                                                           ICE Act 2006.               Sinéad Flynn.
```

Three principles make the client-side roster usable:

- **Grade column is the client's own.** The grades listed are placeholders in the illustrative map (E1 Group CEO, E2 ExCo, E3 Chief-level, E4 functional heads, F1 country) — the learner substitutes the client's actual grading framework. Using the client's framework rather than the practice's is a basic sign of respect for the client's structure.
- **The "decision authority" column names what each person can sign off.** This column prevents engagement-side counterparts from asking the wrong person for a decision that belongs elsewhere. It also exposes the signing-authority chain for the handoff pack ([[handoff-to-transformation-lead]]) acceptance ceremony.
- **Works-council chairs appear only as contexts for routing, not as direct contacts.** The map explicitly marks them "NOT direct contacts" to carry Principle 4.

### 2.4 Primary counterpart pairings matrix

```
PRIMARY COUNTERPART PAIRINGS — client-side role → engagement-side primary + back-up.

Client-side person (title)                    Primary (engagement)   Back-up (engagement)
---------------------------------------------  --------------------- -----------------------
Aidan Burke (Group CEO)                        Alex Novak             Priya Shah
Rohan Mehta (Group CDO; AI Council chair)       Alex Novak             Priya Shah
Isabelle Fournier (Group CRO)                   Priya Shah             Mohammed Karim
Markus Bauer (Group COO)                        Alex Novak             Léa Bernard
Priya Shah-Patel (Group CHRO)                   Jonas Weber            Alex Novak
                                                [NB: Priya Shah on engagement is NOT the primary for
                                                 the Group CHRO; see recusal §2.7 for the name-conflict
                                                 handling. Jonas Weber covers.]
Eoin O'Neill (Group CIO)                        Isabela Rocha          Mohammed Karim
Caterina Rossi (Group CFO)                      Alex Novak             Léa Bernard
Ferdinand Vogt (Group CCO)                      Ciara Doyle            Priya Shah
Louis Girard (Group DPO)                        Ciara Doyle            Priya Shah
Siobhán McCarthy (Transformation Lead)          Léa Bernard            Alex Novak
                                                [daily working relationship during final 3 months;
                                                 shifts to Alex at handoff tail.]
Niamh Donnelly (Head of Claims PL)              Jonas Weber            Hannah Kelly
Aslak Bergstrom (Head of Claims SME)            Jonas Weber            Hannah Kelly
Henrik Jansen (Head of SIU)                     Mohammed Karim         Jonas Weber
Emilia Varga (Head of UW PL)                    Jonas Weber            Hannah Kelly
Ricardo Diaz (Head of UW SME)                   Jonas Weber            Hannah Kelly
Philomena Ryan (Head of Model-Risk)             Mohammed Karim         Priya Shah
Ana Lopes (Head of Internal Audit)              Alex Novak             Priya Shah
                                                [limited to scope: IA scope-setting conversations
                                                 and status briefings only; audit evidence
                                                 provided through standard IA channels.]
Fatima Khan (Group Head of ER)                  Jonas Weber            Alex Novak
Maeve Costigan (Group Head of Reward)           Jonas Weber            Alex Novak
Richard Warner (Group Head of L&D)              Hannah Kelly           Jonas Weber
Diego Moreno (Group Head of Procurement)        Isabela Rocha          Alex Novak
Sanjay Iyer (Group Head of D&I)                 Jonas Weber            Ciara Doyle
                                                [fairness clause route-in for SIU canvas (per
                                                 mod-111/02 §2.3); joint with Mohammed as needed.]
Katja Lindqvist (Group Head of Comms)           Léa Bernard            Alex Novak
Clara Schneider (DE Country HR BP)              Jonas Weber            Hannah Kelly
Thomas Lefèvre (FR Country HR BP)               Jonas Weber            Léa Bernard
                                                [Léa is a native French speaker; back-up with
                                                 language appropriate to the FR context.]
Marieke Jansen (NL Country HR BP)               Jonas Weber            Hannah Kelly
Sara Delgado (ES Country HR BP)                 Jonas Weber            Isabela Rocha
                                                [Isabela is a native Iberian-language speaker.]
Sinéad Flynn (IE Country HR BP)                 Jonas Weber            Ciara Doyle
Werner Hoffmann (DE Legal Counsel)              Ciara Doyle            Alex Novak
Chantal Moreau (FR Legal Counsel)               Ciara Doyle            Léa Bernard
Pieter de Vries (NL Legal Counsel)              Ciara Doyle            Alex Novak
Lucia Martínez (ES Legal Counsel)               Ciara Doyle            Isabela Rocha
Aoife O'Brien (IE Legal Counsel)                Alex Novak             Ciara Doyle
                                                [IE Legal also co-signs engagement contract
                                                 matters; Partner-in-Charge is the primary.]

Works-council / employee-rep chairs
Betriebsrat (DE) chair                          NOT direct — route     Jonas Weber as engage-
                                                via Clara Schneider    ment SME present only
                                                (DE Country HR BP).    at Clara's invitation.
CSE (FR) chair                                   NOT direct — route     Jonas Weber as engage-
                                                via Thomas Lefèvre     ment SME present only
                                                (FR Country HR BP).    at Thomas's invitation.
OR (NL) chair                                    NOT direct — route     Jonas Weber by invitation.
                                                via Marieke Jansen.
Comité (ES) chair                                NOT direct — route     Jonas Weber by invitation.
                                                via Sara Delgado.
ICE Forum (IE) chair                             NOT direct — route     Jonas Weber by invitation.
                                                via Sinéad Flynn.
```

Principles made concrete:

- **Alex Novak holds the Partner-level relationships (CEO, CDO, COO, CFO, Head of Internal Audit, IE Legal).** The seniority match is deliberate; a client-side ExCo member should not be routinely paired with a manager-level primary, however capable.
- **Priya Shah is the engagement-side Risk & Regulatory Director.** She holds the CRO pairing; she is the back-up for CEO, CDO, CCO, DPO, Head of Model-Risk, and Head of Internal Audit. The back-up load is heavy by design; the Risk SME lead is where second-opinion depth concentrates.
- **Jonas Weber carries the HR and workforce axis.** CHRO, Heads of Claims and UW, Head of Reward, Head of ER, Head of D&I, every country HR BP. Jonas is where the AI Act Article 26(7) and workforce-impact map ([[workforce-impact-map]]) conversations converge on the engagement side.
- **Ciara Doyle carries the Compliance / Legal axis.** Group CCO, DPO, every country Legal counsel. Ciara's secondary at the AI Council gives the policy-coherence conversation a steady engagement-side voice.
- **The name-conflict handling is explicit.** Priya Shah on the engagement side and Priya Shah-Patel on the client side are different people in different roles; the pairing ensures they are never collapsed in meeting notes, and the engagement-side Priya is explicitly NOT the primary for the client-side CHRO.

### 2.5 Purpose, cadence, and information right per pairing

```
PAIRING DETAIL — purpose, cadence, information right

Client-side person        Primary + Back-up      Purpose                          Cadence              Information shared       Decisions through pairing   Explicitly NOT shared
--------------------      --------------------   -------------------------------  -------------------  ---------------------    --------------------------  ----------------------
Aidan Burke (CEO)          Alex / Priya           Quarterly strategic read-out;    Quarterly (90 min)   Programme-level          None directly; signals     Firm-internal debate;
                                                  incident briefings.             + ad-hoc on           status, risk posture,    that feed AI Council and   other-engagement
                                                                                   material event.      material incidents.     ExCo decisions.             information.
Rohan Mehta (CDO; AI       Alex / Priya           Monthly AI Council prep and     Monthly (90 min)     AI Council agenda,       Council agenda sign-off;   Other-engagement info;
Council chair)                                    de-brief; inter-session         agenda prep +         decisions pack, risk     advisory inputs to         firm-internal budget.
                                                  advice.                         30 min after.        register, policy         Council decisions.
                                                                                                       drafts.
Isabelle Fournier (CRO)    Priya / Mohammed       Model-Risk programme            Fortnightly (60      TEVV plans, model        Mitigation plan inputs      Cyber-risk unless
                                                  partnership; residual risk     min) + ad-hoc on      inventory, residual      to CRO decisions.           scope extends.
                                                  register; supervisory          R-AI-01/05/08.         risk register, DORA
                                                  engagement support.                                   register scope.
Markus Bauer (COO)         Alex / Léa             Transformation Lead support;    Monthly (60 min)     Programme status,        Pacing signals; no         Other-engagement
                                                  pacing and resourcing.         + ad-hoc on           resourcing signals.      decisions directly.         info.
                                                                                   escalation.
Priya Shah-Patel (CHRO)    Jonas / Alex           Workforce strategy; reskilling  Fortnightly (60      Workforce-impact map     Reskilling budget           CRO-owned items.
                                                  budget; grading and ER         min) + ad-hoc on      status, reskilling       approval inputs; ER
                                                  posture.                        ER breach.           take-up, ER signals.     posture inputs.
Eoin O'Neill (CIO)         Isabela / Mohammed     Tooling slate; vendor          Monthly (60 min) +   AI tool slate, vendor    Procurement sign-off        Other-engagement
                                                  diligence; DORA alignment.    joint Procurement    diligence, DORA          inputs; CIO + CRO            tech info; firm
                                                                                  review quarterly.    Register updates.        joint decisions.            cyber posture.
Caterina Rossi (CFO)       Alex / Léa             Engagement economics;          Monthly (60 min).    Engagement burn,         Three-month tail            Firm P&L; other-
                                                  reskilling budget; three-                             reskilling budget        approval; SOW change        engagement fees.
                                                  month tail commercials.                              exposure, tail fee.      requests.
Ferdinand Vogt (CCO)       Ciara / Priya          Policy exhibit; verification    Fortnightly (60      Policy drafts, Art 14    Policy sign-off inputs.      Other-engagement
                                                  policy; AI Act applicability.  min) + ad-hoc on      evidence, Art 26(7)                                 compliance work.
                                                                                   enforcement event.    schedule.
Louis Girard (DPO)         Ciara / Priya          GDPR / Art 22 fit; DPIAs.        Monthly (60 min).    DPIA drafts, Art 22      DPIA sign-off inputs.       Other-engagement DPO
                                                                                                        analyses, data flows.                              work.
Siobhán McCarthy (TL)      Léa / Alex             Operational delivery;          Daily stand-up (15   PMO pack, artefact        PMO decisions (within       Firm-internal
                                                  secretariat support;           min) + weekly deep-   drafts, open-decisions   TL authority); escalations  management decisions.
                                                  handoff preparation.          dive (60 min).        list.                    to Alex above.
Niamh Donnelly (Head PL     Jonas / Hannah         Claims Specialist canvas       Fortnightly (60      Canvas drafts, supervi-   Supervisor-model inputs;   Other-division info.
Claims)                                           operational fit.               min).                 sor model.               HR sign-off inputs.
Henrik Jansen (Head SIU)   Mohammed / Jonas       SIU canvas; fraud-triage       Monthly (60 min) +   Canvas, fraud-triage     Oversight inputs.           Investigation details
                                                  oversight.                     joint Model-Risk      performance, fairness                                outside AI scope.
                                                                                  review.              audit.
Emilia Varga (Head UW PL)  Jonas / Hannah         Underwriter operating model.    Monthly (60 min).    UW task mix, governance  Governance inputs.          Other-division info.
                                                                                                       of AI-assisted quotes.
Philomena Ryan (Head MR)   Mohammed / Priya       TEVV; validation of AI          Fortnightly (60      TEVV plan, validation    Validation sign-off         Firm-internal MR
                                                  systems.                        min).                 reports.                 inputs.                    work.
Ana Lopes (Head IA)         Alex / Priya           Scope-setting and status       Quarterly (60 min)   Programme-level scope     IA scope-setting inputs    Confidential IA
                                                  conversations.                 + ad-hoc on event.    discussion only.         only.                      findings.
Fatima Khan (Head ER)      Jonas / Alex           Works-council / ER posture.    Monthly (60 min) +   ER map, consultation     Posture inputs.             Other-engagement ER
                                                                                  on consultation      schedule, country                                   data.
                                                                                  events.              signals.
Maeve Costigan (Head        Jonas / Alex           Grading of redesigned roles;   Monthly (60 min) +   Role canvases §6,         Grading inputs.             Other-engagement
Reward)                                           retention premium for FMS.     ad-hoc on reward      reward proposals.                                   reward data.
                                                                                 decision.
Richard Warner (Head        Hannah / Jonas         Reskilling programme design    Fortnightly (60      Reskilling curriculum,   Curriculum inputs.           Other-engagement L&D
L&D)                                              and take-up tracking.          min).                 take-up data.                                       work.
Diego Moreno (Head Proc)   Isabela / Alex         Vendor diligence; DORA         Monthly (60 min) +   Vendor dossiers, DPA     Procurement inputs.         Firm vendor
                                                  Register; DPA redlines.        joint CIO.            redlines, DORA Reg.                                 relationships;
                                                                                                                                                           other-engagement
                                                                                                                                                           procurement.
Sanjay Iyer (Head D&I)     Jonas / Ciara           Fairness audit; protected-    Monthly (60 min) +   Fairness audit plan,     Fairness tripwire inputs.   Other-engagement D&I
                                                  characteristic exposure.      ad-hoc on             protected-characteristic                              data.
                                                                                  tripwire.            tripwire events.
Katja Lindqvist (Head       Léa / Alex             Internal communication plan.  Monthly (60 min).    Comms drafts, sentiment   Comms sign-off inputs.      Firm-side comms;
Comms)                                                                                                 survey outputs.                                     other-engagement
                                                                                                                                                           comms.
Country HR BPs (×5)         Jonas /                Country-level implementation    Monthly (60 min)    Country canvas, country   Country-level inputs      Country-level data
                            Hannah/Léa/           of canvases; works-council    + ad-hoc on           works-council status.    (within country HR         beyond canvas scope.
                            Isabela/Ciara          routing; statutory process.  consultation event.                            authority).
                           (by language fit)
Country Legal (×5)          Ciara /                Statutory process; redline    Monthly (60 min) +   Redlines; opinions on    Statutory process inputs.   Country matters outside
                            back-ups by           of consultation documents.    ad-hoc on statutory   country-specific                                     canvas scope.
                            language fit                                         deadline.             obligations.
```

The three disciplines:

- **Cadence is bounded but has an "ad-hoc on event" trigger.** Pairings cannot run on calendar alone; events (incidents, enforcement news, ER breach, regulator inquiry) have to pull a pairing into an ad-hoc meeting. The ad-hoc trigger is listed so both sides know when to call.
- **"Explicitly NOT shared" is where engagement ethics lives.** The engagement team owes the client confidentiality about other engagements and firm-internal matters. Listing what is out-of-scope helps the engagement team hold the line under pressure.
- **"Decisions through pairing" is deliberately restrictive.** The map carries *inputs to decisions*; the decisions are taken in the client's own governance. A cell that reads "approve X" is a scope breach the map has to catch.

### 2.6 Escalation paths

```
ESCALATION DISCIPLINE — when a pairing stalls or breaks

Scenario                                        First escalation                 Second escalation             Third escalation
-----------------------------------------------  -------------------------------  ----------------------------  --------------------------
Pairing unresponsive on client side              Back-up on client side (named    Alex Novak raises with         Group AI Council chair
(no reply within pairing-SLA)                    on org chart beside primary).    client-side line manager.      (Rohan Mehta) reviews.
Pairing unresponsive on engagement side          Engagement-side back-up          Alex Novak as Partner-in-      Firm leadership (named at
                                                 (named in §2.4).                 Charge.                        engagement-escalation).
Pairing disagrees on advice                      Within pairing, named                                           AI Council chair receives
                                                 "second-opinion seat" (Priya                                   the disagreement if not
                                                 for risk/reg; Jonas for                                        resolved.
                                                 workforce; Ciara for Compliance/
                                                 Legal).
                                                                                   Alex + relevant client-side
                                                                                   second-tier head.
Scope breach (either direction)                  Immediate stop; Alex Novak +    Group COO + Group General       AI Council chair + firm
                                                 Léa Bernard notified same day.   Counsel.                       General Counsel.
Confidentiality breach                           Immediate stop; Alex Novak +    Firm GC + Group DPO +           AI Council chair.
                                                 firm risk management notified   Group Legal.
                                                 same day.
Works-council breach (direct contact             Immediate stop; country HR      Country Legal + Group ER.       Group CHRO + Group COO.
without country HR)                              BP notified.
Named-person conflict re-emerges                 Immediate flag to Alex +        Recusal register updated; map  Partner-in-Charge decides.
(prior employment, family, etc)                  firm risk management.          re-issued.
Siobhán McCarthy (Lead) raises a block           Léa Bernard first; Alex if      Alex + Markus Bauer (COO) if    AI Council chair.
on the engagement team                           material.                        unresolved.
Fairness tripwire fires on fraud triage          Jonas + Sanjay Iyer + Mohammed  CRO + DPO + CCO.                 AI Council + Group Board
(R-AI-06 realised)                               notified same day.                                              Risk Committee.
```

### 2.7 Recusal and conflict-of-interest register

```
RECUSAL REGISTER — declared recusals and conflict-of-interest handling

Declared by (engagement        Recusal from (client-side)      Reason                             Alternate counterpart
side)
----------------------------  -----------------------------    -------------------------------    --------------------------
Priya Shah (Director)          Priya Shah-Patel (CHRO)          Name conflict — not a substantive  Jonas Weber takes
                                                                COI, but working with two          CHRO pairing as primary.
                                                                "Priya Shah" in the same
                                                                programme creates record-keeping
                                                                risk. Rectification by
                                                                re-allocating pairing.
Isabela Rocha (Manager)        Lisboa divisional CFO (not       Prior employment at Group         Alex Novak takes the one
                               in programme scope at             (2019-2021). Declared on          pairing; otherwise Isabela
                               kick-off)                         kick-off.                         is unaffected.
Hannah Kelly (Consultant)       Clara Schneider (DE Country     Family connection (cousin).       Jonas Weber is primary for
                               HR BP)                            Declared on kick-off.             DE Country HR; Hannah is
                                                                                                   not back-up for DE.
Mohammed Karim (Manager)        Philomena Ryan (Head of         No COI. Noted here only to        None needed.
                               Model-Risk)                       affirm the pairing is clean
                                                                after inquiry at kick-off.
Alex Novak (Partner)            Aoife O'Brien (IE Legal)         Firm-wide professional             Alex remains primary for
                                                                relationship: Aoife's firm is     Aoife; Ciara Doyle is back-
                                                                engaged by [consulting firm]       up with conflict-check
                                                                for unrelated matters. Not a       monitoring.
                                                                conflict for this engagement
                                                                per firm counsel 2026-02-22;
                                                                monitored.
Tomás Ferreira (Consultant)    Diego Moreno (Head of            Prior consulting engagement at    Isabela Rocha takes the
                               Procurement)                      competitor insurer (2023-2024).    Head of Procurement
                                                                Firm risk-management               pairing primary.
                                                                cleared for Meridian scope;
                                                                recused from counterpart role
                                                                as added caution.

Firm-side conflict checks completed on:
  2026-02-05   Kick-off clearance by firm risk-management + firm GC.
  2026-05-30   Mid-engagement refresh.
  2026-10-14   Pre-handoff refresh (added Aoife O'Brien note above).

Client-side conflict checks:
  2026-02-05   Group Legal (Aoife O'Brien) accepted firm's conflict
                clearance on kick-off, with condition of annual refresh.
  2026-10-14   Annual refresh accepted without further condition.
```

The register is deliberately non-exhaustive in terms of "no COI" lines; the discipline is to declare COIs that exist, not to catalogue every clean relationship. The Mohammed Karim / Philomena Ryan line is the single affirmative "clean" line — included because the question was raised at kick-off — and is the model for how to record a post-inquiry clearance.

### 2.8 Works-council / employee-representation interface rules

```
WORKS-COUNCIL / EMPLOYEE-REPRESENTATION INTERFACE RULES — codified

R1. Engagement-side consultants NEVER contact a works-council /
    CSE / Betriebsrat / OR / comité / ICE Forum chair or representa-
    tive directly. All communication is routed through the country
    HR BP and country Legal, with documentation.

R2. Engagement-side consultants may attend works-council / CSE /
    Betriebsrat / OR / comité / ICE Forum meetings ONLY on the
    invitation of the country HR BP, and ONLY as subject-matter
    expert (not as spokesperson for the client). The country HR BP
    retains the speaking role on the client's behalf.

R3. Pre-meeting briefings are mandatory. Jonas Weber (or Hannah
    Kelly as back-up) is pre-briefed by the country HR BP on the
    meeting agenda, expected questions, non-disclosure boundaries,
    and the engagement-side role. The engagement-side consultant
    does not freelance.

R4. Post-meeting notes are produced within one business day and
    are shared with country HR BP, country Legal, Jonas Weber,
    Siobhán McCarthy, and (on filing) Group ER. The notes are
    NOT shared with the works-council / rep body — that is the
    country HR's own channel.

R5. Any request from a works-council / rep for direct consultant
    access is referred to the country HR BP, who takes a reasoned
    decision on whether (and how) to accommodate. The default is
    not to accommodate; the exception is in-meeting SME attendance
    per R2.

R6. Statutory consultation timings are non-negotiable. Engagement-
    side pacing accommodates them; they do not accommodate
    engagement-side pacing.

R7. Document-sharing with works-council / rep bodies is always via
    country HR. Engagement-side consultants do not share drafts,
    decks, or canvases with the body directly. The country HR BP
    decides what to share, when, and in what form (translated,
    redacted, summarised).

R8. Any breach of R1-R7 is a scope breach (§2.6) and is logged in
    the engagement risk register.
```

### 2.9 Maintenance rules

```
MAINTENANCE — keeping the map current

M1. The map is re-issued on any of the following triggers:
    - Engagement-side rotation (consultant on / off the engagement).
    - Client-side ExCo / direct-report change.
    - Country HR BP change in any in-scope market.
    - Country Legal counsel change in any in-scope market.
    - Group CRO or CHRO change (either triggers full re-issue).
    - Transformation Lead change (triggers full re-issue).
    - Any recusal register update.
    - Quarterly scheduled refresh, regardless of triggers.

M2. The authoritative version lives in the engagement's project
    space with a mirror in the Group AI Transformation Lead's
    SharePoint; from handoff forward, the authoritative version
    is the Transformation Lead's mirror and the engagement-side
    is read-only.

M3. The map's version is tied to a date and is signed by the
    Partner-in-Charge (engagement-side) and the Transformation
    Lead (client-side) on each re-issue.

M4. Out-of-date entries are flagged within three business days of
    the triggering event; a re-issued map is published within ten
    business days.

M5. The engagement team's internal onboarding checklist for any
    new team member includes: (i) read the current map; (ii)
    confirm no COIs in §2.7; (iii) receive the pairings relevant
    to the new role from Léa Bernard (PMO lead) in a handover
    session; (iv) sign the engagement's confidentiality supple-
    ment affirming the "explicitly NOT shared" constraints in
    §2.5.

M6. The Transformation Lead inherits M1-M5 at handoff; the
    engagement's maintenance obligations lapse on 2027-02-28
    (hard end of residual-support tail per [[handoff-to-
    transformation-lead]] §2.5).

M7. If the engagement team disputes a client-side maintenance
    update (for example, a primary pairing re-allocation it
    disagrees with), the dispute is escalated via §2.6 to the
    Transformation Lead → Group COO → AI Council chair. The
    client-side call is final.
```

### 2.10 One-page summary of the counterpart map

```
COUNTERPART MAP — ONE-PAGE SUMMARY (as of 2026-11-30)

Programme:        MMH AI Transformation Programme (MAP-26-28).
Engagement:       [consulting firm], Partner-in-Charge Alex Novak.
Client-side lead: Siobhán McCarthy (Group AI Transformation Lead).

Primary engagement-side carriers of the relationship axes:
  Executive / Board axis (CEO, CDO, COO, CFO, IE Legal, IA)      Alex Novak
  Risk & regulatory axis (CRO, CCO, DPO, Head MR, Head IA)      Priya Shah
  Workforce axis (CHRO, Heads of Claims/UW, ER, Reward, L&D,    Jonas Weber
   D&I, all country HR BPs)
  Operational delivery axis (TL, PMO, Comms)                     Léa Bernard
  Compliance / Legal / country Legal axis                         Ciara Doyle
  Model-Risk / SIU axis                                           Mohammed Karim
  Procurement / vendor axis                                       Isabela Rocha

Operating principles:
  P1 single primary + single back-up    P5 recusals declared up-front
  P2 bounded information rights          P6 client-first authority
  P3 no decisions through the map       P7 re-issued on personnel change
  P4 statutory works-council routing    P8 confidential working artefact

Standing cadences (full detail in §2.5):
  Alex ↔ CDO (monthly AI Council prep + de-brief).
  Priya ↔ CRO (fortnightly).
  Jonas ↔ CHRO (fortnightly); ↔ country HR BPs (monthly).
  Léa ↔ Transformation Lead (daily stand-up + weekly deep-dive).
  Ciara ↔ CCO + DPO (fortnightly / monthly).

Escalation summary (full detail in §2.6):
  Unresponsive / disagreement / scope breach / confidentiality /
  works-council breach / name-conflict / Lead block / fairness
  tripwire — each with first / second / third escalation named.

Live recusals (full detail in §2.7):
  Priya Shah / CHRO (name conflict) → Jonas primary.
  Isabela Rocha / Lisboa (prior employment) → Alex primary.
  Hannah Kelly / DE Country HR (family) → Jonas primary.
  Tomás Ferreira / Procurement (prior competitor engagement) → Isabela primary.

Maintenance:
  Quarterly scheduled refresh + event-triggered re-issues.
  Authoritative version hosted in Group AI Transformation Lead's
  SharePoint from handoff forward.

Confidentiality:
  The map is Confidential-Internal. It is shared with the named
  audience in §2.1 only and is not distributed further.
```

---

## Implementation

The learner implements the cross-functional counterpart map pairing every engagement-side member with a named client-side counterpart. Concretely:

1. **State map purpose and operating principles (§2.1).** One paragraph of purpose plus five-to-eight operating principles (single primary counterpart, bounded information rights, escalation discipline, recusal and conflict-of-interest declaration, maintenance on personnel change, client-first authority, works-council "never direct" discipline). Without principles the map has no shape.
2. **Build the engagement-team roster (§2.2).** Named people with grade (the practice's own levelling), engagement role, time commitment, and location. Anonymous rosters fail the artifact's basic purpose.
3. **Build the client-side roster (§2.3).** Named people with title, grade in the client's framework, reporting line, country / location, decision authority (what they can sign), and recusal notes. The decision-authority column is mandatory — it prevents mis-routed asks.
4. **Populate the primary counterpart pairings matrix (§2.4).** For every client-side role in scope: one primary and one back-up on the engagement side. Primary roles of senior client-side officers are held by senior engagement-side roles.
5. **Fill purpose, cadence, and information right per pairing (§2.5).** Five populated columns per pairing — purpose, cadence, information routinely shared, decisions-through-pairing (populated with inputs-to-decisions, not decisions), and the explicit "NOT shared" column. The "NOT shared" column is where the submission most often falls down.
6. **Codify escalation paths (§2.6).** Three-tier escalation (first / second / third) for: unresponsive pairing, disagreement, scope breach, confidentiality breach, works-council breach, name-conflict, Lead block, and fairness tripwire.
7. **Compile the recusal and conflict-of-interest register (§2.7).** Declared recusals with reason and the alternate counterpart named. Recusals are declared up-front, not when challenged — the register is where the engagement makes recusals visible.
8. **Encode the works-council / employee-representation interface rules (§2.8).** Rules R1-R8 (or equivalent) that codify "never direct" discipline. Country HR is always the gate; direct engagement-to-worker-representative contact is a statutory breach.
9. **State the maintenance rules (§2.9).** Triggers that force re-statement (any material personnel change), authoritative-version location, version-sign discipline, quarterly refresh plus event-triggered re-issues.
10. **Produce the one-page summary of the counterpart map (§2.10).** Standalone-readable: axes (engagement side × client side), cadences, escalation posture, recusal posture, maintenance rule, confidentiality classification. Consistency against the workforce-impact map ([[workforce-impact-map]]) §2.6 role-level owners and the handoff pack ([[handoff-to-transformation-lead]]) acceptance signatories.

A learner implementation is ready to adopt when operating principles are explicit, both rosters name people with grade/title/decision authority, every client-side role has one primary and one back-up, all five information-right columns are populated per pairing (including "NOT shared"), escalation tiers cover the eight breach and stall categories, recusals are declared with alternates, works-council rules codify "never direct" discipline, maintenance triggers and authoritative-version location are stated, the one-page summary is standalone-readable with confidentiality classification, decisions do not flow through the map, and consistency with the workforce-impact map and handoff pack holds.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **Map purpose and operating principles are present and explicit.** A set of five-to-eight principles that govern the map. Missing principles → the map has no shape.
2. **Engagement team roster lists named people with grade, role, time commitment, and location.** Anonymous rosters fail the artifact's basic purpose.
3. **Client-side roster lists named people with grade, title, reporting line, country, decision authority, and recusal notes.** The decision-authority column is mandatory; it prevents mis-routed asks.
4. **Primary counterpart pairings are explicit for every client-side role in scope.** One primary and one back-up per pairing. Primary roles of senior client-side officers are held by senior engagement-side roles.
5. **Purpose, cadence, information shared, decisions-through-pairing, and "explicitly NOT shared" are stated per pairing.** All five columns populated. The "NOT shared" column is where the submission often falls down.
6. **Escalation paths cover unresponsive, disagreement, scope breach, confidentiality breach, works-council breach, name-conflict, Lead block, and fairness tripwire.** Three-tier escalation (first / second / third) for each.
7. **Recusal register is present and names alternate counterparts.** Declared recusals carry a reason and an alternate pairing.
8. **Works-council interface rules codify "never direct" discipline.** Rules R1-R8 (or equivalent) are explicit. A map that leaves the works-council rules implicit will produce a statutory breach.
9. **Maintenance rules are present with triggers, authoritative version location, and version-sign discipline.** Quarterly refresh plus event triggers.
10. **One-page summary is standalone-readable.** Axes, cadences, escalations, recusals, maintenance, confidentiality classification.
11. **Confidentiality classification is stated.** The map is Confidential-Internal; audience is named in §2.1.
12. **No decisions flow through the map.** The "decisions through pairing" column is populated with inputs-to-decisions, not decisions.
13. **Country-specific language / cultural fit is reflected in back-up selections where material.** Not required for all pairings, but where a language asymmetry would materially harm the pairing, a back-up with language fit is named.
14. **Consistency with workforce-impact map and handoff pack.** Role-level owners in the workforce-impact map ([[workforce-impact-map]]) §2.6 are the structural anchors for pairings; the handoff pack ([[handoff-to-transformation-lead]]) acceptance ceremony signatories are present on the map.
15. **No unresolved `<!-- research-pending: ... -->` markers remain in the submission.**

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 22+/30 with no zero in dimensions 1, 4, 5, 6, 8, 9, or 12.

| # | Dimension | 0 = absent | 1 = shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Map purpose and operating principles** | Absent | Principles implicit | 5-8 explicit principles governing the map |
| 2 | **Engagement team roster** | Names-only or generic | Names + role | Names + grade + role + time commitment + location |
| 3 | **Client-side roster with decision authority** | Absent | Names + title | Names + grade + title + reporting line + country + decision authority |
| 4 | **Primary + back-up per pairing** | Multiple primaries or none | Primary without back-up | One primary + one back-up per client-side role in scope |
| 5 | **Purpose/cadence/information/decisions/NOT-shared per pairing** | Absent | Purpose + cadence only | All five columns populated |
| 6 | **Escalation paths (3 tiers across 8+ scenarios)** | Absent | One tier | Three tiers across scope-breach, confidentiality, works-council, name-conflict, Lead-block, fairness, disagreement, unresponsive |
| 7 | **Recusal register with alternate counterparts** | Absent | Recusal declared, alternate missing | Recusal + reason + alternate + refresh cadence |
| 8 | **Works-council interface rules** | Absent | Mentioned | R1-R8 (or equivalent) explicit "never direct" discipline |
| 9 | **Maintenance rules with triggers + authoritative version** | Absent | Quarterly refresh only | Triggers + authoritative version + version-sign + onboarding checklist |
| 10 | **One-page summary** | Absent | Summary missing key sections | Axes + cadences + escalations + recusals + maintenance + confidentiality |
| 11 | **Confidentiality classification** | Absent | Mentioned | Classification + audience + distribution rules |
| 12 | **Decisions do not flow through the map** | Pairings sign decisions | Mixed | Only inputs-to-decisions in pairings |
| 13 | **Seniority match for senior client officers** | Senior officers paired with associates | Mixed | Partner-level primaries for senior client officers |
| 14 | **Consistency with workforce-impact map and handoff pack** | Not referenced | Referenced | Explicit cross-reference + consistent owners |
| 15 | **No unresolved markers at submission** | Multiple | One | Zero |

Score template:

```
Map purpose and operating principles           /2
Engagement team roster                         /2
Client-side roster with decision authority     /2
Primary + back-up per pairing                  /2
Purpose/cadence/information/decisions/NOT      /2
Escalation paths (3 tiers across scenarios)    /2
Recusal register                               /2
Works-council interface rules                  /2
Maintenance rules                              /2
One-page summary                               /2
Confidentiality classification                 /2
Decisions do not flow through map              /2
Seniority match                                /2
Consistency with upstream artefacts            /2
No unresolved markers                          /2
                                              ────
Total                                         /30
```

---

## 5. Common mistakes

- **"Everyone talks to everyone" map.** A shapeless matrix with multiple engagement primaries per client officer. The result is three asks for every one decision, confusion on the client side, and a collapsed partner-in-charge relationship. The remedy is Principle 1: single primary, single back-up.
- **Pairing a manager with an ExCo officer.** Associates and managers can be primaries for operational roles; ExCo officers (CEO, CRO, CHRO, CIO, CFO, CDO, COO) need Partner or Director primaries. Mis-matched seniority produces either a client who feels under-served or a consultant who is overstretched; neither is survivable at scale.
- **Treating functions as counterparts.** "Group HR" is not a counterpart; a person is. Function-level pairings hide who is on leave, who is actually the signing authority, and who moved to a different post last month. Personal-name maps must be maintained; function-level maps rot silently.
- **Direct works-council contact without country HR.** The single biggest statutory risk of a consulting engagement into a regulated European workforce. The map must codify "never direct" with written rules, not a vague principle.
- **No "explicitly NOT shared" column.** Scope creep's natural home. Without a column that names what is out-of-scope for each pairing, the engagement-side consultant will over-share and the client-side officer will over-ask.
- **Decisions flowing through the map.** Pairings prepare drafts and exchange signals; decisions are taken in the client's governance (AI Council, Executive Committee, Risk Committee, country consultation). A map that shows pairings "approving" items has installed the engagement in the client's decision structure.
- **No recusal register, or a sparse one.** The absence of a register signals either nothing has been checked or the engagement is pretending. The honest register has declared recusals (even trivial ones like the name-conflict case) and the alternate pairings.
- **Role-level ownership in the map instead of personal-name.** The map's whole purpose is to name people. Role-level owners live in the workforce-impact map ([[workforce-impact-map]]) §2.6 and the handoff pack ([[handoff-to-transformation-lead]]) §2.2. The counterpart map is the *personal-name* continuity artefact — it duplicates the role-level with personal-name assignments, and it has a maintenance rule that re-states on personnel change.
- **No maintenance rules.** A snapshot map goes stale in weeks. Without triggers (people move, people leave) and a schedule (quarterly refresh), the map is a static document.
- **No one-page summary.** The map is often consulted mid-meeting ("who should I call about X?"). Without a one-page summary, the reader has to flip through the full matrix. The summary is what makes the map useful under time pressure.
- **Confidentiality treated casually.** The map lists names, decision authorities, and recusals. Distributed widely, it becomes an attack surface and a data-protection risk. The classification, audience, and distribution rules must be explicit.
- **Name-conflict handling implicit.** When an engagement-side person shares a first name or surname with a client-side person, the record-keeping risk is immediate. The map calls it out, assigns the pairing to a different engagement member, and flags it for audit of meeting notes.
- **Missing escalation for the Transformation Lead blocking the engagement team.** The Lead is a client-side authority; when the Lead says "stop", the engagement team stops and routes through Léa / Alex / COO. A map that assumes the Lead cannot block the engagement team has got the authority gradient wrong.
- **No fairness-tripwire escalation.** When the fraud triage (R-AI-06 in the handoff pack) detects a protected-characteristic effect, the counterparts on D&I, DPO, CRO, and Compliance need to be live. The map's escalation path makes that happen on day one.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework 1.0.** The counterpart map instantiates `GOVERN-2.1` (roles and responsibilities documented — the map is the personal-name operationalisation), `GOVERN-5.1` (processes to engage with AI actors — the pairings are the engagement channels), `GOVERN-5.2` (mechanisms for input from relevant AI actors), and `GOVERN-3.1` (decisions on AI risk management are documented — the "decisions through pairing" column enforces it). <https://www.nist.gov/itl/ai-risk-management-framework>
- **EU Artificial Intelligence Act (Regulation (EU) 2024/1689).** Article 14 (human oversight) depends on the Lead's governance interfaces being clear; Article 26(7) (worker information) is operationalised through the works-council interface rules; Article 4 (AI literacy) implies proportionality in information rights per counterpart. <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>
- **OWASP Machine Learning Security Top 10.** The decision discipline that keeps AI outputs from binding counterparts is the organisational mirror of `ML09` (Output Integrity Attack) controls. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Catalogues the kinds of AI failures (hallucinated content, misattributed sources) that make clean decision authority at the human level load-bearing. <https://atlas.mitre.org/>

Standards and regulators the map's rules encode (learner verifies current wording against the applicable text):

- National works-council / employee-representation statutes referenced in §2.3 and §2.8 (BetrVG; code du travail; WOR; Estatuto de los Trabajadores; Employees (Provision of Information and Consultation) Act 2006).
- General Data Protection Regulation (Regulation (EU) 2016/679) — the map is personal data; classification and distribution rules reflect GDPR expectations on processing.
- Insurance Distribution Directive (Directive (EU) 2016/97); Solvency II (Directive 2009/138/EC); Digital Operational Resilience Act (Regulation (EU) 2022/2554) — collectively the regulatory spine the pairings operate within.

Professional-ethics frames the engagement side operates under (learner applies the firm's own code of conduct):

- **IESBA International Code of Ethics for Professional Accountants** — independence, objectivity, professional competence, confidentiality, and professional behaviour principles are the backing for the recusal register and the "explicitly NOT shared" discipline.
- **ICAEW / equivalent national professional-body codes** — firm-level application of the IESBA principles.

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- The actual names, grades, and reporting lines of the client's officers.
- The actual names, grades, and roles of the engagement team members.
- The firm's actual conflict-check register and the engagement-specific COI clearances.
- The client's actual data-classification standard.
- The client's actual SharePoint / records-management locations.

Chapter cross-references (from the learning repo):

- `mod-111/01` — [[workforce-impact-map]] — the role-level ownership that this map's personal-name pairings sit under.
- `mod-111/02` — [[role-redesign-canvas]] — the joint-checklist validators that this map operationalises into pairings.
- `mod-111/03` — [[handoff-to-transformation-lead]] — the acceptance ceremony, signing parties, and support-tail arrangement that this map's pairings carry into the client's post-handoff operation.
- `mod-108/03` — [[client-ai-use-policy-exhibit]] — the policy exhibit each pairing's information right is bounded against.
- `mod-108/04` — [[engagement-ai-inventory-artifact]] — the AI inventory each technical pairing (Mohammed / Head of MR, Isabela / Procurement, Jonas / HR) is anchored to.
- `mod-109/01` — [[per-category-verification-policy]] — the verification discipline Ciara's Compliance pairing secretariats.
- `mod-110/01` — [[ai-adjusted-engagement-pyramid]] — the engagement-side pyramid whose Partner / Director / Manager / Consultant / Associate grades this map's §2.2 roster reflects.
- `mod-110/04` — [[independent-practice-rate-utilisation-model]] — the engagement economics basis that bounds residual support, which in turn bounds the post-handoff life of the map on the engagement side.
