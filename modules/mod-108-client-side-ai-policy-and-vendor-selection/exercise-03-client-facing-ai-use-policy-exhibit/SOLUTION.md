# Exercise 03 — Client-Facing AI-Use-Policy Exhibit — Solution

> Reference solution for `mod-108-client-side-ai-policy-and-vendor-selection/exercise-03-client-facing-ai-use-policy-exhibit`.
>
> This is a **design exercise with a runnable artifact**. The learner's deliverable is a three-to-six-page client-facing AI-use-policy exhibit that translates the NIST AI RMF spine, applicable EU AI Act articles, OWASP LLM Top 10 categories, and the client's existing policy context into clauses the client's AI Transformation Lead (or equivalent inheritor) can execute against. Grade on whether every clause is cited, every clause has an evidence line, every clause is in the client's voice, and the inheritor can tell on first reading what they own.

---

## 1. Solution overview

The exhibit is a **translation** artifact, not a drafting-from-scratch artifact. Inputs: NIST AI RMF 1.0 (and AI 600-1 generative-AI profile), the applicable EU AI Act articles for the client's deployment posture, OWASP LLM Top 10, any voluntary principles the client has signed (Microsoft RAI, Google AI Principles), and the client's own existing policy stack (information classification, acceptable use, privacy, incident response, ISMS). Output: a compact exhibit that cites the sources, names ownership, and states evidence requirements. The exhibit is in the client's voice because the client's AI Transformation Lead inherits it; it is not in the consultant's voice because the consultant leaves the engagement.

Seven elements make a well-formed exhibit:

1. **An executive summary** — one paragraph of three sentences at the top that names what the exhibit is, which standards it cites, and what the Transformation Lead inherits.
2. **A one-page context section** — client, sector, footprint, deliverable, the specific AI-use question the exhibit answers, and an explicit *out of scope* paragraph that routes depth to the peer specialisations (`senior-ai-governance-architect` for control-library architecture; `ai-risk-engineer` for engineered risk; counsel for interpretation).
3. **A deployment-posture classification** — three postures (tool use, embedded AI in products, internal AI systems) classified as present, planned, or out-of-scope for the exhibit's horizon.
4. **An EU AI Act applicability scope** — three sentences on provider/deployer status, EU market, Annex III high-risk candidacy, with the final classification call explicitly routed to counsel.
5. **The Govern/Map/Measure/Manage sections** per NIST AI RMF 1.0. Each column has three-to-five short paragraphs, each tagged to a NIST category and (where applicable) an ISO 42001 clause, EU AI Act article, or OWASP LLM ID, each closing with an *Evidence:* line.
6. **An "out of scope / routes to" section** naming the engineered-risk, governance-architecture, counsel, procurement, SecOps, privacy office, and internal-audit routing with specific client-side counterparts where known.
7. **A footer provenance row** carrying drafted-by, source documents, verified-by (named human reviewer), verified-on, effective-from date, and review cadence.

The AI-specific failure modes the discipline targets:

- **Consultant voice bleeding into client voice.** "We recommend the AI Council review vendor contracts" is consultant voice; the exhibit says "The AI Council reviews vendor contracts" — the client is speaking in their own policy. Consultant voice in the exhibit is the single tell that a learner has not translated.
- **Clauses without citations.** A clause that does not name a NIST function/category, an EU AI Act article, an OWASP LLM ID, an ISO 42001 clause, or a client policy ID will not survive a GRC review. The citation discipline is non-negotiable; it is the only way a reader can trace a clause back to its source.
- **Clauses without evidence.** Every clause closes with *Evidence:* naming what an auditor would look for — a policy document, an inventory entry, a meeting minute, a training record, an incident log, a review cadence. Without the evidence line the clause is aspirational.
- **Tutorial writing in the Measure column.** The exhibit does not specify the test battery for LLM01 (Prompt Injection); it states the policy requirement that a pre-deployment TEVV plan exists and is maintained, cites OWASP LLM01 as one of the categories the plan must cover, and routes the specifics to `ai-eval-engineer` / `ai-risk-engineer`. Engineering depth is routed by name, not written into the exhibit.
- **Blanket-applying the EU AI Act.** The exhibit scopes AI Act applicability explicitly. A client with mixed deployments (some EU, some US, some high-risk, most not) gets a scoped exhibit where the high-risk clauses say "applies if the classification changes". Blanket applicability is a tell that the learner has not scoped.
- **Over-reaching into interpretation.** The high-risk classification call under Annex III, the output-copyright question, the deployer-vs-provider call — all route to counsel. The exhibit's job is to name the question, state the client's current posture, and route the final call. The exhibit's job is NOT to decide.
- **Length drift.** The exhibit is three-to-six pages. A seven-page exhibit is a governance-architecture document (`senior-ai-governance-architect`'s scope); a two-page exhibit is a slide (not an exhibit).

This solution carries the technique on the same engagement context used in Exercises 01 and 02 — the 10-week strategy engagement at **Meridian Mutual Holdings**. Meridian is EU-headquartered, is a deployer of AI systems in the sense of the EU AI Act, has one planned internal use case (claims fraud triage in the Property & Casualty division — a candidate for Annex III high-risk classification pending counsel's call), and is building its AI Transformation function during Q1 2026. The exhibit the Transformation Lead will inherit at engagement close is drafted below.

The discipline instantiates **NIST AI RMF 1.0** across all four functions. The EU AI Act articles cited are the deployer-facing subset most consulting engagements encounter (4, 9, 10, 14, 15, 26, 50, 72, 73). OWASP LLM Top 10 informs the Measure column.

---

## 2. Worked answer: `AI-Use-Policy-Exhibit.md`

The exhibit text follows, written in Meridian voice.

```markdown
# Meridian Mutual Holdings — AI-Use Policy (Exhibit to Group Governance Policy)

Exhibit version: 0.9 (draft for Group Executive Committee review).
Effective from: on Exco approval (target 2026-03-10).
Review cadence: annually at minimum; after any material change in
scope, in applicable regulation, or in the Group's AI inventory.
Owner (policy custodian): Group AI Council (Chair: Group CDO).
Inheritor at engagement close: Group AI Transformation Lead (reporting
to Group CDO), appointed on or before 2026-03-10.

## Executive summary

This exhibit extends the Group Governance Policy and the Group
Information Classification Policy with the Group's position on
the development, acquisition, deployment, and ongoing operation of
artificial-intelligence systems. The exhibit draws on the NIST AI
Risk Management Framework 1.0 (and the Generative AI Profile
AI 600-1), the applicable articles of the EU AI Act (Regulation
(EU) 2024/1689), OWASP LLM Top 10, and the Group's existing ISO/IEC
27001 ISMS controls; the Group's intent is to pursue ISO/IEC 42001
certification during 2027 and this exhibit is drafted to be
compatible with that direction. The Group AI Transformation Lead
inherits this exhibit at effective date and executes a twelve-month
rollout plan against it (foundational governance and inventory in
Q1-Q2; TEVV runbooks and post-market monitoring in Q3; incident
playbooks and ISO 42001 pre-audit in Q4).

## 1. Context and scope

Group Meridian Mutual Holdings is a Dublin-headquartered European
mutual insurance group with three operating divisions (Life,
Property & Casualty, Health) across Ireland, Germany, France, the
Netherlands, and Spain, and a US P&C run-off book. The Group is a
deployer (and in one planned case a provider) of AI systems in the
sense of the EU AI Act. The Group's primary regulators for AI
matters are the Central Bank of Ireland (prudential, DORA), the
Data Protection Commission (lead GDPR authority), the national
supervisory authorities in each EEA market, EIOPA (sector-specific
guidance), and the European AI Office (AI Act, in due course).

This exhibit answers one question: what governance applies to AI
systems the Group develops, acquires, deploys, or operates during
the twelve-month horizon of the Group AI Transformation Lead's
first-year plan? It does NOT: (a) interpret the EU AI Act for the
Group (that routes to counsel); (b) specify the control-library
architecture for the Group's AI systems (that routes to the
`senior-ai-governance-architect` role and sits outside this
engagement); (c) specify engineered-risk controls for individual AI
deployments (that routes to `ai-risk-engineer` on a per-deployment
basis); (d) replace the Group's Information Classification Policy,
Acceptable Use Policy, Privacy Policy, Incident Response Policy,
or Third-Party Risk Policy (this exhibit extends each of those).

## 2. Deployment-posture classification

The Group has or plans deployments in three NIST AI RMF deployment
postures:

- **Tool use (AI tooling consumed by Group employees for Group work).**
  **Present today.** M365 Copilot on the Group M365 tenant (active
  pilot in Group Strategy and selected divisional functions); the
  current Group Transformation engagement has introduced third-party
  AI tools under a scoped tool-selection matrix (the matrix is
  Exhibit B to the engagement close report and will be re-reviewed
  before continuing use beyond engagement close).

- **Embedded AI in client-facing products.** **Not present today;
  one planned use case under Life division evaluation for 2026-Q3
  earliest (an AI-assisted retirement planning tool for digital
  self-service customers), classification pending.**

- **Internal AI systems (built by the Group for internal operational
  use).** **One planned case:** AI-assisted claims fraud triage in
  the Property & Casualty division (planned proof-of-concept 2026-Q2;
  go-live decision 2026-Q4 pending TEVV and AI Act classification).

Clauses in §§4-7 below are tagged `[tool-use]`, `[embedded]`, and/or
`[internal]` where their applicability differs by posture.

## 3. EU AI Act applicability (summary; classification routes to counsel)

The Group is a **deployer** of AI systems in the EU market (Article
3(4)); the planned embedded-AI retirement tool would make the Group
a **provider** for that specific system (Article 3(3)). Two Group
deployments are candidate high-risk systems under Annex III: (a)
the planned claims fraud triage system (Annex III §5 — access to
essential services including insurance), and (b) the planned
retirement-planning tool (Annex III §5 if it meets the
"essential-services" threshold; Annex III is not prejudged). The
final classification for each system routes to Group General
Counsel's office and external EU regulatory counsel; the exhibit
records the Group's current working position and the decision
owner (Group General Counsel). Prohibited practices under Article
5 are reviewed as part of the AI Council's standing agenda; none
of the Group's planned or in-use systems fall within Article 5
prohibitions at this exhibit's effective date.

## 4. Govern

### 4.1 AI accountability and ownership

The **Group AI Council** (Chair: Group Chief Data Officer; standing
members: Group General Counsel, Group DPO, Group Chief Risk Officer,
Group CISO, divisional COO representatives; secretariat: Group AI
Transformation Lead) is the senior accountable body for all AI
matters at the Group. The AI Council reports to the Group Executive
Committee quarterly and to the Group Risk Committee on each incident
or material change. Ownership at the deployment level sits with the
relevant divisional COO (for business-owned deployments) or Group CIO
(for Group-shared systems); ownership at the policy level sits with
the AI Council.

`NIST AI RMF: GOVERN-1.1, GOVERN-1.3, GOVERN-2.1, GOVERN-2.3`
`ISO/IEC 42001: Clause 5 (Leadership)`
*Evidence:* AI Council terms of reference (Group Governance Policy
Appendix H); AI Council minutes (retained 7 years per Group records
schedule); quarterly Exco report on AI matters; RACI matrix for each
in-scope deployment attached to the AI inventory (§5.1).

### 4.2 Policy inheritance

This exhibit extends the Group Information Classification Policy
(reference GRP-POL-003), the Group Acceptable Use Policy (GRP-POL-005),
the Group Privacy Policy (GRP-POL-002), the Group Third-Party Risk
Management Policy (GRP-POL-011), and the Group Incident Response
Policy (GRP-POL-007). Where a clause in this exhibit conflicts with a
clause in one of those policies, the stricter clause applies pending
the AI Council's written reconciliation.

`NIST AI RMF: GOVERN-1.2`
`ISO/IEC 42001: Clause 4 (Context), Clause 6 (Planning)`
*Evidence:* explicit cross-reference list maintained by the Group
Policy Office; reconciliation notes from the AI Council where
conflicts have been resolved.

### 4.3 AI literacy programme

The Group commits to an AI literacy programme covering all staff
whose role brings them into contact with Group AI systems or with
third-party AI tools used for Group work. The programme has three
tiers: (a) all-staff baseline (annual, 45-minute e-learning covering
the AI policy exhibit, data classification in an AI context, incident
reporting, and the shadow-IT prohibition); (b) deployer-tier training
for staff whose role involves procuring, configuring, or operating an
AI system (quarterly case-based training including OWASP LLM Top 10
categories, EU AI Act Article 26 deployer obligations, and the
Group's own incident playbook); (c) provider-tier training for staff
developing a Group-built AI system (role-specific curriculum
developed per system, including TEVV discipline, Article 15 robustness
requirements, and model-card standards). The Group CDO maintains the
curriculum; completion is recorded in the Group Learning Management
System.

`EU AI Act: Article 4 (AI literacy)`
`NIST AI RMF: GOVERN-3.2`
`ISO/IEC 42001: Clause 7.2 (Competence), Clause 7.3 (Awareness)`
*Evidence:* LMS completion records per employee; curriculum version
control in the Group Policy Office; evidence of baseline completion
within 90 days of a new hire's start date; deployer-tier evidence of
quarterly cadence.

### 4.4 Vendor and tool approval governance

AI vendors and tools reach the Group's AI-approved-vendor list by
passing the Group's Third-Party Risk Management review (GRP-POL-011)
with AI-specific annexes covering: (a) the vendor's DPA posture on
training-on-data, retention, residency, and sub-processors; (b) the
vendor's published AI governance posture (Microsoft RAI / Google AI
Principles / Anthropic Usage Policies / OpenAI Enterprise commitments
or equivalent); (c) the vendor's attestation scope for the specific
tool and tier the Group procures. The AI Council owns additions to
and removals from the list. Engagement-scoped tool matrices (such as
the one produced by the Group Transformation engagement at Exhibit B
to the close report) are time-bound and do not amend the approved-
vendor list without AI Council review.

`NIST AI RMF: GOVERN-6.1, GOVERN-6.2`
`EU AI Act: Article 26(1) (deployer obligations on use per instructions),
Article 26(5) (deployer responsibilities for post-market monitoring
cooperation)`
`ISO/IEC 42001: Clause 8 (Operation), Annex A controls on third-party
AI`
*Evidence:* approved-vendor list; per-vendor DPA review packs (such as
Exhibit A to the Group Transformation engagement close report for
Anthropic); AI Council minutes recording additions and removals.

### 4.5 Risk tolerance

The AI Council maintains a Group AI risk-tolerance statement aligned
with the Group's enterprise risk appetite. The statement names, at
minimum: (a) categories of AI use the Group will not engage in
(prohibited practices under EU AI Act Article 5; use cases that would
reduce the Group's prudential or conduct posture; use cases that
would conflict with mutual-ownership values); (b) the Group's posture
on human-in-the-loop requirements by deployment posture; (c) the
Group's data-handling constraints for AI vendors (no training on
Group content; retention windows; residency).

`NIST AI RMF: GOVERN-1.3, MANAGE-1.3`
`ISO/IEC 42001: Clause 6.1 (Actions to address risks and
opportunities)`
*Evidence:* Group AI risk-tolerance statement (Appendix I to the
Group Governance Policy); annual re-affirmation by the Exco; review
log of changes.

## 5. Map

### 5.1 AI inventory (engagement scope and enterprise scope)

The Group maintains an AI inventory covering every AI system the
Group procures, builds, or operates. The inventory covers tool use
(third-party tools including M365 Copilot, engagement tools during
engagement periods), embedded AI in products, and internal AI
systems. Each inventory entry carries the ten fields specified in
the Group AI Inventory Standard (vendor + version; stack; phase of
use; data classes seen; volume pattern; logging destination and
retention; authority — DPA + order form + redline + exception; the
vendor's published AI-governance framework and its last review date;
Group-side review cadence; known limits and residual risks).
Engagement-scoped inventories (such as Exhibit D to the Group
Transformation engagement close report) are time-bound and feed into
the enterprise inventory on engagement close via AI Council review.

`NIST AI RMF: MAP-1.1, MAP-1.2, MAP-2.1`
`EU AI Act: Article 26(5) (post-market monitoring), Article 72 (post-
market monitoring system)`
`ISO/IEC 42001: Clause 6.1.3 (AI system impact assessment)`
*Evidence:* Group AI inventory (maintained in the Group GRC tool);
quarterly AI Council review minutes confirming the inventory is
current; engagement inventories archived on engagement close.

### 5.2 Use-case classification

Every AI system in the inventory carries a classification covering
(a) deployment posture per §2; (b) data classes processed per the
Group Information Classification Policy; (c) EU AI Act candidate
classification (prohibited / high-risk / limited-risk / minimal-risk
/ general-purpose); (d) expected impact on affected natural persons
(customers, employees, applicants, third parties); (e) the
divisional business owner and the Group-side policy owner. The AI
Council reviews classifications quarterly; any change triggers
re-review of the system's controls under §6 and §7.

`NIST AI RMF: MAP-1.3, MAP-2.3, MAP-3.1`
`EU AI Act: Article 6 (classification rules for high-risk), Annex III`
`ISO/IEC 42001: Clause 6.1.4 (AI risk treatment)`
*Evidence:* classification record per inventory entry; AI Council
review minutes; routing memo to counsel where classification is
pending.

### 5.3 Stakeholder mapping

For each in-scope deployment, the system owner maintains a stakeholder
map covering: affected customers (which customer segments, how
notified, what rights); affected employees (which roles, what
retraining or mitigation); affected third parties (brokers,
regulators, consumer protection bodies); and the Group functions
accountable at each stage of the AI system's lifecycle.

`NIST AI RMF: MAP-1.6, MAP-3.4, MAP-5.1`
`EU AI Act: Article 26(7) (deployer-side information to affected
natural persons), Article 50 (transparency obligations)`
`ISO/IEC 42001: Clause 6.1.4 (interested parties)`
*Evidence:* stakeholder map per in-scope deployment; evidence of
notification to affected persons where Article 50 requires.

## 6. Measure

### 6.1 Pre-deployment TEVV (test, evaluation, validation, verification)

Before any Group-built AI system is deployed to production, the
system owner commissions a pre-deployment TEVV plan addressing, at
minimum: (a) training-data quality and bias under EU AI Act Article
10 (for high-risk systems); (b) accuracy, robustness, and
cybersecurity under Article 15 (for high-risk systems); (c) OWASP
LLM Top 10 categories LLM01 (Prompt Injection), LLM02 (Insecure
Output Handling), LLM03 (Training Data Poisoning), LLM04 (Model
Denial of Service), LLM06 (Sensitive Information Disclosure), LLM07
(Insecure Plugin Design), LLM08 (Excessive Agency), LLM09
(Overreliance), LLM10 (Model Theft) — with explicit statement of
which categories are in scope for the specific system; (d) alignment
to the Group's risk-tolerance statement; (e) human-oversight
provisions under Article 14 (for high-risk systems). The plan,
test results, and go/no-go decision are approved by the AI Council.
`[internal][embedded]`

Engineered-depth TEVV routes to `ai-risk-engineer` and `ai-eval-
engineer` per the Group's AI delivery operating model; this exhibit
sets the requirement that a TEVV plan exists and is approved, not
the specific test battery.

`NIST AI RMF: MEASURE-1.1, MEASURE-2.5, MEASURE-2.6, MEASURE-2.7,
MEASURE-2.9, MEASURE-2.11`
`EU AI Act: Articles 10, 15; Article 43 (conformity assessment,
where provider)`
`OWASP LLM Top 10: LLM01-LLM10 as applicable`
`ISO/IEC 42001: Clause 8.3 (AI system development)`
*Evidence:* TEVV plan per system; TEVV results report; AI Council
approval record; model card maintained per MAP-4.1.

### 6.2 Ongoing monitoring

Each deployed AI system is monitored for drift, incident, and
performance deviation. The Group's existing monitoring infrastructure
(SIEM, SOC, divisional operational-risk functions) extends to AI
systems; AI-specific monitoring additions (output distribution
tracking; prompt and output logging where privacy and proportionality
allow; user-feedback intake) are specified per system by the system
owner and approved by the AI Council. `[internal][embedded][tool-use]`

`NIST AI RMF: MEASURE-2.1, MEASURE-2.3, MEASURE-2.6, MEASURE-3.1`
`EU AI Act: Article 72 (post-market monitoring), Article 26(5)`
`OWASP LLM Top 10: LLM05 (Supply Chain Vulnerabilities),
LLM09 (Overreliance)`
`ISO/IEC 42001: Clause 9.1 (Monitoring)`
*Evidence:* per-system monitoring specification; monitoring run
output in the Group's SIEM; incidents logged per §7.1 traced to
monitoring outputs.

### 6.3 Evaluation criteria specific to deployment postures

- `[tool-use]` Third-party AI tools are evaluated at vendor-selection
  time (§4.4) and reviewed quarterly by the AI Council for continued
  fit to the approved-vendor list; each tool's inventory entry (§5.1)
  carries review-cadence evidence.
- `[internal]` Internal AI systems are evaluated at the TEVV stage
  (§6.1) and continuously under §6.2; a formal re-evaluation runs
  before any material model, data, or vendor change.
- `[embedded]` Embedded-AI systems in products are evaluated under
  the same stages plus customer-facing user-testing per the Group's
  Product Governance Policy.

`NIST AI RMF: MEASURE-1.1, MEASURE-2.1, MEASURE-2.6`
`ISO/IEC 42001: Clause 9.3 (Management review)`
*Evidence:* evaluation records per system; management review minutes;
customer-facing testing results for embedded-AI products.

## 7. Manage

### 7.1 Incident categorisation and response

AI incidents are categorised against the Group's existing incident
categorisation taxonomy (GRP-POL-007) with AI-specific additions:
(a) sensitive-information disclosure via an AI system (OWASP LLM06);
(b) prompt injection leading to unauthorised action (LLM01, LLM08);
(c) output manipulation leading to customer harm (LLM02, LLM09);
(d) model-stealing or training-data extraction (LLM10, LLM03);
(e) supply-chain vulnerability affecting an AI vendor (LLM05). The
Group Incident Response Team invokes the Group incident playbook;
AI-specific escalation includes the AI Council and, for high-risk
systems under Article 73 of the EU AI Act, the relevant national
supervisory authority within the statutory timeframe. `[internal]
[embedded][tool-use]`

`NIST AI RMF: MANAGE-4.1, MANAGE-4.2, MANAGE-4.3`
`EU AI Act: Article 73 (serious incident reporting, high-risk
systems), Article 26(5)`
`OWASP LLM Top 10: LLM01, LLM02, LLM03, LLM05, LLM06, LLM08, LLM09,
LLM10 as applicable`
`ISO/IEC 42001: Clause 10 (Improvement)`
*Evidence:* incident log in the Group GRC tool; incident post-mortem
records; Article 73 reporting records where applicable; AI Council
review minutes.

### 7.2 Post-market monitoring

For each in-scope deployed AI system, the system owner maintains a
post-market monitoring plan covering: continuous performance tracking;
user-feedback intake; drift and distribution-shift detection; vendor-
side updates and their impact on the deployment; emergent-risk
scanning (including cross-reference to the Group's threat-intelligence
feed for AI-specific adversarial techniques). `[internal][embedded]`

`NIST AI RMF: MEASURE-3.1, MANAGE-2.1, MANAGE-3.1`
`EU AI Act: Article 72 (post-market monitoring system)`
`ISO/IEC 42001: Clause 9.1, Clause 10.1`
*Evidence:* post-market monitoring plan per system; monitoring run
output; vendor-update log; threat-intelligence cross-reference log.

### 7.3 Transparency and user disclosure

For AI systems that interact with natural persons (customers,
employees, applicants), the Group discloses that the interaction
involves AI, consistent with Article 50 of the EU AI Act and
Group-side disclosure norms. For tool-use deployments, disclosure
sits at the function or process level (e.g., the Group website
discloses that certain customer-service responses may be AI-assisted
with a human review step); for embedded-AI systems, disclosure sits
at point-of-interaction; for internal AI systems that affect employees,
disclosure sits in the HR and operational-change communications
accompanying deployment. `[tool-use][embedded][internal]`

`EU AI Act: Article 50 (transparency obligations for certain AI
systems)`
`NIST AI RMF: GOVERN-4.1, MANAGE-4.1`
`ISO/IEC 42001: Clause 8.3 (Communication)`
*Evidence:* disclosure text per deployment; evidence of disclosure
having been delivered to affected natural persons; AI Council review
of disclosure adequacy.

### 7.4 Human oversight

For AI systems classified as high-risk under the EU AI Act, human
oversight meets the requirements of Article 14: natural persons with
the necessary competence, authority, and support are able to monitor
the system's operation, detect anomalies, interpret the system's
output, override or disregard the system's output, and intervene or
stop the system. The system owner documents how human oversight is
implemented per system; the AI Council reviews. `[internal][embedded]`

For AI systems not classified as high-risk, the Group applies
proportionate human oversight based on the system's risk tolerance
posture (§4.5) and the specific use case.

`EU AI Act: Article 14 (human oversight)`
`NIST AI RMF: MANAGE-2.1, MANAGE-4.1`
`OWASP LLM Top 10: LLM08 (Excessive Agency), LLM09 (Overreliance)`
`ISO/IEC 42001: Clause 8.4 (AI system use)`
*Evidence:* per-system human-oversight design; evidence of oversight
being exercised (logs of human review, intervention records);
training records for persons performing oversight duties.

### 7.5 Change management

Material changes to an AI system (model update, training-data change,
vendor change, scope extension, change in classification under the
AI Act) trigger re-review under this exhibit: TEVV refresh (§6.1),
monitoring plan refresh (§6.2), classification refresh (§5.2),
inventory update (§5.1), risk-tolerance alignment (§4.5), and (for
high-risk deployments) re-notification to the national supervisory
authority where required by Article 72 post-market monitoring
obligations.

`NIST AI RMF: MANAGE-2.1, MANAGE-3.1`
`EU AI Act: Article 72`
`ISO/IEC 42001: Clause 6.3 (Planning of changes)`
*Evidence:* change-management record per AI system; re-review
records across §§4.5, 5.1-5.2, 6.1-6.2.

## 8. Out of scope / routes to

This exhibit is advisor-level. Depth and interpretation routes as
follows:

- **Engineered-risk depth** — pre-deployment test batteries, red-team
  design, evaluation harnesses, model cards, system cards — routes to
  `ai-risk-engineer` and `ai-eval-engineer`. Client-side counterpart
  on appointment: Group AI Engineering Lead (planned 2026-Q3).
- **Governance-architecture depth** — control-library architecture,
  mapping across ISO 42001 clauses 4-10, mapping to ISO 27001 ISMS
  controls, enterprise-wide AI inventory extension beyond the
  Transformation Lead's first-year horizon — routes to
  `senior-ai-governance-architect`. Client-side counterpart: Group
  Chief Risk Officer, Group Chief Compliance Officer.
- **Interpretation of regulatory requirements** — EU AI Act
  applicability calls (Article 6, Annex III classifications), Article
  10 training-data governance interpretation, Article 50 disclosure
  adequacy, Article 73 reporting threshold calls, GDPR Article 22
  automated decision-making calls — routes to counsel. Client-side
  counterpart: Group General Counsel's office and the Group's EU
  regulatory counsel.
- **Procurement** — vendor negotiations, contract redlines, order-form
  commitments — routes to Group Procurement per the Third-Party Risk
  Management Policy. Client-side counterpart: Head of Group
  Procurement.
- **SecOps** — incident response execution, SIEM configuration, AI-
  specific threat detection — routes to the Group SOC. Client-side
  counterpart: Group CISO and Head of SOC.
- **Privacy office** — DPIA execution, Article 35 GDPR assessments,
  data-subject rights handling in an AI context — routes to the Group
  DPO's office. Client-side counterpart: Group DPO.
- **Internal audit** — assurance over the AI governance programme —
  routes to Group Internal Audit under the three-lines-of-defence
  model. Client-side counterpart: Group Chief Audit Executive.

## Footer provenance

| drafted_by | source | verified_by | verified_on | effective_from | review cadence |
|---|---|---|---|---|---|
| Engagement team (Group Transformation engagement 2026-01-05 → 2026-03-16) + Claude Opus 4.7 (drafting assistant, firm-side enterprise tier) | NIST AI RMF 1.0 and AI 600-1; EU AI Act (Regulation (EU) 2024/1689) Articles 3, 4, 5, 6, 10, 14, 15, 26, 50, 72, 73, Annex III; OWASP LLM Top 10 (current); ISO/IEC 42001:2023; Group policies GRP-POL-002, 003, 005, 007, 011; engagement DPA pack for Anthropic Claude Enterprise (Exhibit A); engagement tool-selection matrix (Exhibit B) | Group General Counsel's office (regulatory sections); Group DPO (Articles 10, 50, 72 cross-reference with GDPR); Group CDO (AI Council composition and operations); Group CRO (risk-tolerance section); external EU regulatory counsel (Annex III candidate-high-risk classification) | 2026-03-08 | 2026-03-10 (on Exco approval) | Annual; after any material change in scope, regulation, or Group AI inventory |
```

End of exhibit text.

Notes on the worked exhibit:

- The exhibit is in Meridian voice throughout — "The AI Council reviews", "The Group commits to" — not "we recommend".
- Every clause carries citations and an *Evidence:* line.
- Deployment-posture tags (`[tool-use]`, `[embedded]`, `[internal]`) are applied where the clause's applicability differs by posture; clauses that apply across all three carry all three tags or no tags.
- Engineered-risk clauses (TEVV test batteries, red-team specifics) are *not* in the exhibit; the exhibit states the policy requirement that a TEVV plan exists and routes depth to `ai-risk-engineer`.
- EU AI Act applicability is scoped explicitly (§3). The classification call routes to counsel; the exhibit records the current working position. If Meridian had zero high-risk candidates, the Article 9/10/14/15 clauses in §§6-7 would still appear but would be scoped to "applies if the classification changes".
- The provenance footer records five named reviewers across four roles — the named-reviewer discipline.
- Length: ~4.5 pages rendered (the executive summary + §1 + §2 + §3 fit on one page in a standard template; §4 Govern on one page; §§5-6 Map/Measure on one page; §7 Manage on one page; §8 and the footer on half a page).

---

## Implementation

The learner implements the client-facing AI-use-policy exhibit for one real engagement where the client has, or will shortly have, an AI Transformation Lead (or equivalent inheritor). Concretely:

1. **Gather the inputs.** NIST AI RMF 1.0 (and AI 600-1 generative-AI profile), the applicable EU AI Act articles for the client's deployment posture, OWASP LLM Top 10, any voluntary principles the client has signed (Microsoft RAI, Google AI Principles, Anthropic Usage Policies), and the client's own existing policy stack (information classification, acceptable use, privacy, incident response, third-party risk, ISMS). Capture each policy's canonical ID.
2. **Write the executive summary.** One paragraph, three sentences — what the exhibit is, which standards it cites, what the Transformation Lead inherits. Sits at the top of the artifact.
3. **Write §1 Context and scope.** Client, sector, footprint, deliverable, the specific AI-use question this exhibit answers, and an explicit *out of scope* paragraph routing depth to the peer specialisations (`senior-ai-governance-architect`, `ai-risk-engineer`, counsel) and naming the client policies this exhibit extends.
4. **Classify the deployment posture (§2).** Mark each of the three postures (tool use, embedded AI in products, internal AI systems) as **present**, **planned**, or **out-of-scope** for the Transformation Lead's first-year horizon, with a one-line reason each.
5. **Write §3 EU AI Act applicability.** Three sentences on provider/deployer status, EU market, Annex III high-risk candidacy; route the final classification call to counsel. A seven-paragraph Article walk-through signals the learner is interpreting the Act (counsel's job) rather than scoping it.
6. **Draft the Govern, Map, Measure, Manage sections (§§4-7).** Target paragraph counts per the lesson (Govern 3-5; Map 2-4; Measure 3-5; Manage 3-5). Each paragraph: (a) a clause in client voice, (b) at least one citation (NIST function/category, EU AI Act article, OWASP LLM ID, ISO 42001 clause, or client policy ID), (c) deployment-posture tags where applicability differs (`[tool-use]`, `[embedded]`, `[internal]`), (d) a closing *Evidence:* line naming what an auditor would look for.
7. **Write the "out of scope / routes to" section (§8).** Seven lanes — engineered-risk depth, governance-architecture depth, counsel, procurement, SecOps, privacy office, internal audit — each with client-side counterpart where known. This is where responsibility is passed to the right counterparts, not held by the Transformation Lead.
8. **Draft the provenance footer.** drafted-by (consultant + model + date); source documents (regulations cited with article numbers, standards, client policy IDs, this engagement's Exhibits A/B); verified-by (named human reviewer per specialisation area — GC's office for regulatory, DPO for privacy, CDO for operations, CRO for risk, external regulatory counsel for Annex III); verified-on; effective-from; review cadence.
9. **Run the voice-and-length pass.** Grep for "we recommend", "the engagement team suggests", "our view is" — any match is a voice failure. Grep every clause for citation syntax and the *Evidence:* line. Confirm length is 3-6 pages at consistent density; a seven-page exhibit is drifting into `senior-ai-governance-architect` scope.
10. **Submit the artifact.** `ai-use-policy-exhibit.md` (plus its rendered 3-6 page PDF).

A learner implementation is ready to hand to the Transformation Lead when every clause has a citation, every clause closes with an *Evidence:* line, every clause that differs by posture is tagged, no clause opines on EU AI Act interpretation, the seven routing lanes are named with client-side counterparts, the voice is client voice throughout, and the provenance footer carries at least four named reviewers across the relevant specialisations.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **Executive summary is one paragraph of three sentences.** A four-paragraph summary has already lost the busy-sponsor read; a one-sentence summary is a title.
2. **Context section fits on one page** and names client, sector, footprint, deliverable, the specific question the exhibit answers, and an explicit *out of scope* paragraph.
3. **Deployment-posture classification is present** with each of the three postures (tool use, embedded, internal) marked present / planned / out-of-scope.
4. **EU AI Act applicability is three sentences** that name deployer-or-provider status, EU market, Annex III candidates, and route the classification call to counsel. A seven-paragraph EU AI Act section signals the learner is interpreting the Act (routes to counsel) rather than scoping it.
5. **Govern, Map, Measure, and Manage sections are each present** with the paragraph counts the lesson specifies (Govern 3-5; Map 2-4; Measure 3-5; Manage 3-5).
6. **Every clause carries at least one citation** — NIST function/category, EU AI Act article, OWASP LLM ID, ISO 42001 clause, or client policy ID. "Governance over AI" fails; "`NIST AI RMF: GOVERN-1.1`" passes.
7. **Every clause closes with an *Evidence:* line** naming what an auditor would look for. A clause without evidence is aspirational.
8. **Every clause that applies to only some postures is tagged** `[tool-use]` / `[embedded]` / `[internal]`. Untagged clauses are read as applying across all three.
9. **The "out of scope / routes to" section names the four routing lanes** (engineered-risk depth, governance architecture, counsel, procurement) plus SecOps, privacy office, and internal audit, with client-side counterparts.
10. **Voice is client voice.** Grep for "we recommend", "the engagement team suggests", "our view is". Any occurrence is a voice failure.
11. **Length is three to six pages.** Seven or more pages signals the exhibit has drifted into governance-architecture depth; two pages signals the exhibit is not a policy artifact.
12. **No clause opines on EU AI Act interpretation.** Statements like "this is clearly an Annex III system" fail; "classification pending; call routes to Group General Counsel" passes.
13. **Provenance footer is complete** — drafted-by, sources (including specific regulation references with article numbers), named reviewers for each specialisation area, effective-from, review cadence.
14. **A reader who has never seen the engagement can orient in five minutes.** The orientation path: executive summary (30 seconds), §1 context (one minute), §2 posture (30 seconds), §3 AI Act (30 seconds), skim §§4-7 citations (two minutes), §8 routing (30 seconds).

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 22+/34 with no zero in dimensions 1, 3, 6, 7, 10, or 12.

| # | Dimension | 0 = absent | 1 = shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Executive summary completeness** | Missing or >1 paragraph | 1 paragraph but misses one element | 3 sentences hitting what/standards/inheritance |
| 2 | **Context section** | Generic | Client + sector | Client + sector + footprint + deliverable + question + out-of-scope paragraph |
| 3 | **Deployment-posture classification** | Missing | Postures listed without present/planned call | All three postures classified present / planned / out-of-scope |
| 4 | **EU AI Act applicability scope** | Missing or long interpretation | Mentioned without classification call routing | Three sentences; classification call routed to counsel |
| 5 | **Govern section** | Missing or 1 paragraph | 2 paragraphs | 3-5 paragraphs covering ownership, inheritance, risk tolerance, literacy, vendor approval |
| 6 | **Map section** | Missing | 1 paragraph | 2-4 paragraphs covering inventory, classification, stakeholders |
| 7 | **Measure section** | Missing | Over-specifies test battery | 3-5 paragraphs covering TEVV, monitoring, posture-specific evaluation; engineering depth routed |
| 8 | **Manage section** | Missing | <3 paragraphs | 3-5 paragraphs covering incidents, post-market monitoring, transparency, oversight, change management |
| 9 | **Citation discipline** | Clauses without citations | Some clauses cited | Every clause carries at least one citation from the required set |
| 10 | **Evidence line discipline** | Clauses without evidence | Some evidence lines | Every clause closes with *Evidence:* naming artifact |
| 11 | **Posture tagging** | No tags | Inconsistent tags | Every clause that differs by posture is tagged correctly |
| 12 | **Out-of-scope / routing paragraph** | Missing | 2-3 lanes named | All seven lanes named with client-side counterparts where known |
| 13 | **Client voice held** | Consultant voice | Mixed | Client voice throughout |
| 14 | **Length 3-6 pages** | >6 or <3 | 6 with density issues | 3-6 pages at consistent density |
| 15 | **No AI Act interpretation** | Interpretive statements | Mixed | All interpretive calls routed to counsel |
| 16 | **Provenance footer complete** | Missing fields | Partial | All seven columns filled with named reviewers |
| 17 | **Five-minute read test** | Reader needs 10+ minutes | 5-10 minutes | ≤ 5 minutes |

Score template:

```
Executive summary completeness             /2
Context section                            /2
Deployment-posture classification          /2
EU AI Act applicability scope              /2
Govern section                             /2
Map section                                /2
Measure section                            /2
Manage section                             /2
Citation discipline                        /2
Evidence line discipline                   /2
Posture tagging                            /2
Out-of-scope / routing paragraph           /2
Client voice held                          /2
Length 3-6 pages                           /2
No AI Act interpretation                   /2
Provenance footer complete                 /2
Five-minute read test                      /2
                                          ────
Total                                     /34
```

---

## 5. Common mistakes

- **Writing in consultant voice.** "We recommend that the AI Council..." fails; "The AI Council reviews..." passes. The exhibit is translated into client voice so the client's AI Transformation Lead can execute against it without re-authoring.
- **Clauses without citations.** A clause that does not cite NIST function/category, EU AI Act article, OWASP LLM ID, ISO 42001 clause, or client policy ID cannot survive a GRC review and cannot be re-verified when the standards update. Grep every clause for citation syntax before shipping.
- **Clauses without evidence lines.** A clause that states "The Group maintains an AI literacy programme" is aspirational; the same clause followed by "*Evidence:* LMS completion records per employee; curriculum version control in the Group Policy Office" is operational. The evidence line is the load-bearing one.
- **Over-specifying the Measure column.** Learners with engineering backgrounds routinely drift into test-battery specifics (prompt-injection suites, red-team playbooks, evaluation harnesses). The exhibit states the policy requirement; engineering depth routes to `ai-risk-engineer` / `ai-eval-engineer`. The exhibit's Measure column should fit on one page.
- **Blanket-applying the EU AI Act.** A client with no in-scope high-risk systems gets short Article 9/10/14/15 clauses that say "applies if the classification changes". Blanket applicability where the Group has no in-scope high-risk systems is a false-positive governance load.
- **Over-reaching into interpretation.** The high-risk classification under Annex III, the output-copyright question, the Article 50 disclosure-threshold call all route to counsel. The exhibit names the question, states the current posture, and routes the final call. A clause that reads "This clearly falls under Annex III" has done counsel's job (badly) and will be re-written on legal review.
- **Length drift past six pages.** A seven-page exhibit is drifting into governance-architecture depth; a one-pager is a slide. Three-to-six is the operational range. The compression pass is non-negotiable.
- **Missing the "out of scope / routes to" paragraph.** A policy exhibit without an explicit routing paragraph leaves the Transformation Lead holding every open question; the exhibit's seven-lane routing is the moment responsibility is passed to the right counterparts.
- **Treating ISO 42001 as mandatory.** The client may be pursuing ISO 42001; the exhibit is *drafted to be compatible with* that direction. A clause that mandates ISO 42001 certification pre-emptively fails if the client's own roadmap is longer. Reference ISO 42001 clauses for alignment, not as commitments the Group has not made.
- **Clauses tagged inconsistently.** A clause that applies to tool use, embedded AI, and internal AI should be either untagged (reads as applying universally) or tagged with all three. Half-tagged clauses confuse readers.
- **Provenance footer with "verified by: TBD".** The named-reviewer discipline requires specific humans by specialisation (GC's office for regulatory; DPO for privacy; CDO for operational; CRO for risk; external regulatory counsel for Annex III). A footer with fewer than four named reviewers fails on a regulated-sector engagement.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0)** and the Generative AI Profile (AI 600-1). The Govern/Map/Measure/Manage spine, the specific category citations (GOVERN-1.1 through MANAGE-4.3), and the deployment-posture vocabulary draw directly from this source. <https://www.nist.gov/itl/ai-risk-management-framework>
- **EU AI Act** (Regulation (EU) 2024/1689). Articles 3, 4, 5, 6, 10, 14, 15, 26, 50, 72, 73, and Annex III are cited directly in the exhibit. <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>
- **OWASP LLM Top 10.** The Measure and Manage columns cite LLM01 through LLM10 as the Group's working threat taxonomy for LLM-based deployments. <https://owasp.org/www-project-top-10-for-large-language-model-applications/>
- **OWASP Machine Learning Security Top 10.** Applies where Group deployments are ML-based rather than LLM-based (the planned claims fraud triage system in P&C is such a case); the exhibit's Measure column accommodates both OWASP projects as the Group's threat taxonomy. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Referenced in §7.2 post-market monitoring as the Group's threat-intelligence cross-reference for AI-specific adversarial techniques. <https://atlas.mitre.org/>
- **ISO/IEC 42001:2023 (AI Management System)** and **ISO/IEC 27001:2022 (ISMS).** Clauses from both are cited as alignment references. The ISO standards are cited by clause number without reproducing clause text (which is the ISO publisher's copyright).
- **Microsoft Responsible AI Standard** and **Google AI Principles.** Referenced in the Govern column as examples of vendor-published AI-governance frameworks the Group reviews under §4.4.

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- The client's own policy IDs and titles (e.g., `GRP-POL-003 Group Information Classification Policy`).
- The client's AI Council membership and chair as actually constituted (if an AI Council does not yet exist, the exhibit names it as a gap and flags to the Transformation Lead).
- The specific divisional business owners for each in-scope deployment.
- The named counsel, DPO, CISO, CRO, and CDO at the client.
- The specific effective-from date and review cadence approved by the Group Executive Committee.

Chapter cross-references (from the learning repo):

- [`mod-108/03`](../../../../ai-augmented-consultant-learning/lessons/mod-108-client-side-ai-policy-and-vendor-selection/03-nist-ai-rmf-and-the-gov-map-measure-manage-spine.md) — the NIST AI RMF spine this exhibit instantiates clause-by-clause.
- [`mod-108/04`](../../../../ai-augmented-consultant-learning/lessons/mod-108-client-side-ai-policy-and-vendor-selection/04-eu-ai-act-applicability-and-article-reading.md) — the EU AI Act article reading this exhibit's §3 and §§6-7 draw on.
- [`mod-108/05`](../../../../ai-augmented-consultant-learning/lessons/mod-108-client-side-ai-policy-and-vendor-selection/05-owasp-llm-top-10-and-the-measure-column.md) — the OWASP LLM Top 10 the Measure column cites.
- [`mod-108/01`](../../../../ai-augmented-consultant-learning/lessons/mod-108-client-side-ai-policy-and-vendor-selection/01-vendor-contracts-and-the-dpa-read.md) and [`mod-108/02`](../../../../ai-augmented-consultant-learning/lessons/mod-108-client-side-ai-policy-and-vendor-selection/02-engagement-time-tool-selection.md) — the DPA pack (Exhibit A) and tool matrix (Exhibit B) this exhibit cites.
- [`mod-108/07`](../../../../ai-augmented-consultant-learning/lessons/mod-108-client-side-ai-policy-and-vendor-selection/07-the-engagement-ai-inventory.md) — the engagement AI inventory (Exhibit D of the engagement close report) this exhibit's §5.1 references.
