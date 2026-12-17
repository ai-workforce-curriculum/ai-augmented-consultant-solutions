# Exercise 04 — Engagement AI Inventory Artifact — Solution

> Reference solution for `mod-108-client-side-ai-policy-and-vendor-selection/exercise-04-engagement-ai-inventory-artifact`.
>
> This is a **design exercise with a runnable artifact**. The learner's deliverable is a one-to-three-page engagement-scoped AI inventory that ships with the engagement close report: a row per AI tool (ten fields each), a composition map tracing deliverable-sections to tools, a "what this inventory does not cover" paragraph, and a three-signature block. Grade on whether the client's AI Transformation Lead can trace any number in the final deliverable back to its primary tool, authority, and logging destination in under three minutes.

---

## 1. Solution overview

The inventory is the **hand-off artifact** of a mod-108 engagement. It synthesises the work of Exercises 01 (DPA packs), 02 (tool-selection matrix), and 03 (client-facing policy exhibit) into a single document the client's Transformation Lead (or named inheritor) owns at engagement close. An internal audit or regulator asks for this artifact first; a client's AI Council reviews it at the end of the engagement window; a regulator examining AI deployment practice reads it before the policy exhibit.

Five elements make a well-formed inventory:

1. **A one-paragraph engagement context** — client, charter, duration, team composition, period covered. The paragraph is brief because the policy exhibit (Exercise 03) carries the full context; here it is orientation.
2. **A row per AI tool used during the engagement** — every tool across every phase (scoping, research, analysis, synthesis, deliverable drafting, workshop, handover) by both firm-side and client-side teams. Approved-but-unused tools are included as separate rows.
3. **Ten fields per row** — tool name + version; stack + account owner + SSO tenant; engagement phase(s) used; data classes seen; volume and pattern (order-of-magnitude); logging (what, where, retention, access); authority (DPA + order form + redline disposition + exception approval with date and signatory each); published provider framework (per Chapter 6, with `n/a` reasons documented); review cadence during engagement; known limits + residual risks.
4. **A composition map** — a seven-column table (section → primary tools → secondary tools → named human reviewer → review artifact → data classes touched → audit-trail reference) or an equivalent diagram, so a reader can trace any deliverable artifact back to its tool chain.
5. **A "what this inventory does not cover" paragraph** naming the four routing lanes (engineered-risk depth to `ai-risk-engineer`; governance architecture to `senior-ai-governance-architect`; counsel; procurement) plus the point-in-time scope.
6. **A signatures block** — three named signatories (engagement principal, client sponsor, client's AI Transformation Lead or named inheritor) with roles and dates.

The AI-specific failure modes the discipline targets:

- **"Varies" entries.** The single most common failure. "Data classes seen: varies by session" is a decision the inventory refused to make; "data classes seen: public + firm-internal + client-general-under-NDA; client-confidential only in named-user sessions approved by engagement principal" is complete. "Varies" fails audit.
- **Silent tools.** Every tool used during the engagement has a row. An analyst's personal-tier tool used "just for drafting" during the engagement is a tool used; either it is on the inventory with a specific row, or it is explicitly excluded with a one-line reason. Silence is a false negative that will surface on forensic drill.
- **Overclaims without citations.** "ZDR on" without a DPA citation or an admin-console screenshot reference reads as a claim the engagement cannot support on audit. Every posture claim ties back to an authority citation.
- **Missing the composition map.** The row-per-tool table is necessary but not sufficient; the client's Transformation Lead needs to trace deliverable-to-tool (not just tool-exists). A table of rows without a composition map fails the forensic-drill test.
- **Approved-but-unused tools omitted.** If Anthropic Claude Enterprise was approved for the engagement but the team ultimately used only Claude.ai on a specific sub-workflow, both rows belong on the inventory. The approved-but-unused row documents the approval conversation; omitting it loses the record of due diligence.
- **Vague volume.** "Used throughout the engagement" is not a volume statement. "~50 interactive sessions over weeks 1-10; ~3 million input tokens; ~500K output tokens" is order-of-magnitude and sufficient.
- **Vague logging.** "Firm logs" is not a logging destination. "Firm SIEM (Splunk index `aicg-engagement-meridian`); 30-day retention post-engagement-close; access via firm security team only" is.
- **Signatures without authority.** A signature by an analyst or EM does not meet the Chapter 7 discipline; the signatures block has engagement-principal-level authority on the firm side and sponsor-level authority on the client side.

This solution carries the technique on the same engagement context used in Exercises 01-03 — the 10-week Group Transformation strategy engagement at **Meridian Mutual Holdings**. The inventory covers six tools (five in use, one approved-but-unused), fills ten fields per row, provides a composition map tracing six deliverable sections back to tools and reviewers, carries the "what this inventory does not cover" paragraph, and ends with a three-signature block.

The discipline instantiates **NIST AI RMF** `MAP-1.1` (context in which AI system will be used is established and understood), `MAP-1.2` (inter-disciplinary collaborators are included), `MAP-2.1` (AI system components and interactions documented), `GOVERN-1.6` (mechanisms to collaborate with AI operators), and `MANAGE-4.1` (post-deployment AI-system monitoring). The inventory is the first artifact a Chapter 7 forensic drill operates on.

---

## 2. Worked answer: `Engagement-AI-Inventory.md`

The inventory text follows, written as the artifact the engagement ships at close.

```markdown
# Engagement AI Inventory — Meridian Group Transformation (Exhibit D to engagement close report)

Engagement: Group Transformation strategy (2026-01-05 → 2026-03-16).
Engagement team (firm-side): Rory Walsh (Engagement Principal); Nisha
Kapoor (Engagement Manager); Tom Reilly (Senior Analyst); Lucas Pereira
(Associate); Amara Osei (Associate); Dr Marta Fuentes (Specialist
Advisor — Prudential Regulation). Client team members who participated
in engagement work and used engagement tooling are listed on their
respective tool rows below.

Period covered: 2026-01-05 → 2026-03-16 (10 weeks). This inventory is
a point-in-time record of engagement-period use; it is not a forward
commitment to continuing use of these tools beyond engagement close.

## Tool rows (ten fields each)

### Row 1 — Anthropic Claude Enterprise

- **Tool name + version.** Anthropic Claude Enterprise; models used:
  Claude Opus 4.7 (synthesis, drafting), Claude Sonnet 4.6 (research
  summarisation, routine drafting). Console accessed via claude.ai
  enterprise workspace; API accessed via firm's internal LLM gateway
  v2.3.
- **Stack / account owner / SSO tenant.** Consultant-side (firm
  infrastructure); account owner firm's AI operations team (named
  admin: Priya Shah); SSO tenant firm's Entra ID, workspace
  `aicg-meridian-2026q1`.
- **Engagement phase(s) used.** Scoping (week 1); interview synthesis
  (weeks 3-4); competitive scan (week 2); operating-model matrix
  drafting (weeks 5-6); deck drafting (weeks 7-9); workshop pre-read
  drafting (week 9); handover memo drafting (week 10).
- **Data classes seen.** public; firm-internal; client-general-under-
  NDA (anonymised at source during interview synthesis); client-
  confidential (operating-model matrix drafting, in six named-user
  sessions approved by Walsh).
- **Volume and pattern.** ~85 interactive sessions over 10 weeks;
  ~4.2M input tokens; ~720K output tokens; peak use week 6
  (operating-model matrix) and week 8 (deck drafting).
- **Logging.** Anthropic enterprise admin console audit log + firm
  SIEM (Splunk index `aicg-engagement-meridian`); retention: 90 days
  firm-side per firm policy; vendor-side ZDR on (transit only);
  access via firm security team and engagement principal.
- **Authority.** Firm ↔ Anthropic MSA signed 2025-09-14; order form
  for Meridian engagement signed 2026-01-15 by Rory Walsh (firm-
  authorised signatory); redline dispositions per Exhibit A (DPA pack
  for Anthropic Claude Enterprise) — redlines 1 (ZDR as order-form
  commitment) and 3 (feedback-button disable) accepted; redline 2
  (14-day sub-processor pre-notification) accepted in principle with
  vendor-draft counter-language signed 2026-01-15; redline 4 (output
  indemnity closed-list) negotiated, vendor accepted partial change
  signed 2026-01-15 — residual indemnity gap accepted by firm General
  Counsel (memo 2026-01-14). No Meridian-side policy exception
  required (Anthropic is on Meridian approved-vendor list for firm-
  side consulting engagements).
- **Published provider framework.** Anthropic Usage Policies and
  Responsible Scaling Policy (current at engagement start; reviewed
  by firm AI governance partner 2026-01-06); Anthropic SOC 2 Type 2
  report (period 2025-04-01 → 2025-09-30; scope confirmed to include
  the Claude API and Claude Enterprise consoles).
- **Review cadence during engagement.** Engagement principal weekly
  review of tool use; firm security weekly review of SIEM alerts
  (none triggered); escalation to firm's AI governance partner on
  any OWASP LLM01-10 category incident (none triggered).
- **Known limits + residual risks.** (1) Vendor-side feedback-button
  disable at tenant level could not be fully achieved on current
  Enterprise tier; mitigation is the engagement-team norm (feedback
  buttons not used) plus firm DLP rejection of feedback-event
  outbound traffic — residual risk accepted. (2) Model-weight
  security briefing from vendor was requested 2026-01-10, pending at
  engagement close; routed to firm's AI governance partner for
  follow-up. (3) Pre-deployment TEVV not applicable (engagement did
  not deploy an AI system); depth routes to `ai-risk-engineer` on
  the Q2 fraud-triage pilot that Meridian will scope separately.

### Row 2 — Microsoft 365 Copilot (Meridian tenant)

- **Tool name + version.** Microsoft 365 Copilot (current release at
  engagement start); accessed on Meridian M365 E5 tenant.
- **Stack / account owner / SSO tenant.** Client-side (Meridian's own
  M365 tenant); account owner Meridian Group IT (named admin:
  Fiona Mulvaney); SSO tenant Meridian Entra ID.
- **Engagement phase(s) used.** Weeks 3, 5, 7 — specific Meridian-
  side analysts used Copilot to produce input summaries for engagement
  working sessions (e.g., Meridian's Group Strategy produced a Copilot-
  assisted summary of their 2025 pilot portfolio for the engagement's
  week-3 working session).
- **Data classes seen.** Meridian-side content under Meridian's own
  classification; none of Copilot's processing was on firm-side data.
- **Volume and pattern.** Client-side use was not metered by the
  engagement team. Meridian's Group IT confirmed Copilot usage during
  the engagement period was within Meridian's standing M365 usage
  patterns; no incident reports.
- **Logging.** Meridian Microsoft Purview + Meridian SOC; retention
  per Meridian records schedule; access per Meridian policy.
- **Authority.** Meridian's existing M365 + Copilot licensing (signed
  2024-06-15 for M365 E5; Copilot add-on 2025-02-10); Meridian AI
  policy covers Copilot use (GRP-POL-005 and GRP-POL-002 extended via
  the policy exhibit at Exhibit C). No firm ↔ Meridian redline
  required; firm is not a processor for Copilot output.
- **Published provider framework.** Microsoft Responsible AI Standard
  v2 (current at engagement start); Microsoft SOC 2 Type 2 (covered
  by Meridian's existing third-party-risk review).
- **Review cadence during engagement.** Weekly check-in between
  Meridian Group IT and the engagement team on tool use on both sides;
  no AI-specific review unique to the engagement.
- **Known limits + residual risks.** Where the engagement consumes a
  Meridian-side Copilot-produced summary as an input, the engagement
  team records the fact of AI assistance in the corresponding workpaper
  provenance footer (per mod-106 Chapter 5); residual risk is that a
  Copilot-drafted summary contains an unflagged hallucination the
  engagement team then builds on — mitigated by engagement-team
  verification of any claim that is load-bearing for the deliverable.

### Row 3 — Otter.ai Enterprise

- **Tool name + version.** Otter.ai Enterprise (web and macOS/iOS
  clients).
- **Stack / account owner / SSO tenant.** Consultant-side (firm
  infrastructure); account owner firm's AI operations team; SSO
  tenant firm's Entra ID; workspace `aicg-meridian-2026q1`.
- **Engagement phase(s) used.** Weeks 2-4 (12 interviews); week 9
  (workshop recording).
- **Data classes seen.** public (industry-event recordings — none on
  this engagement); client-general-under-NDA with consent (interview
  recordings); personal data of employees — Meridian participants —
  with consent captured in writing at interview start.
- **Volume and pattern.** 13 recorded sessions over the engagement
  (12 one-hour interviews in weeks 2-4; one eight-hour workshop in
  week 9); ~20 hours of audio transcribed; ~250K words of transcript.
- **Logging.** Otter admin console audit log + firm SIEM; retention
  30 days post-engagement-close (auto-delete scheduled for
  2026-04-15); access via firm security team and engagement principal
  only post-engagement close.
- **Authority.** Firm ↔ Otter.ai enterprise agreement (signed
  2024-11-20; renewed 2025-11-15); order form covers engagement work
  under standing terms; no additional redlines on this engagement
  (prior firm-level review of Otter DPA satisfied Meridian's
  requirements). Meridian AI Council noted the use at engagement
  kickoff (meeting 2026-01-07); recorded in Meridian AI Council
  minutes.
- **Published provider framework.** Otter.ai's current enterprise
  privacy and security posture at engagement start; SOC 2 Type 2 per
  Otter trust centre at reading date 2025-11-15.
- **Review cadence during engagement.** Engagement manager weekly
  review of transcript access; any transcript access post-engagement-
  close requires named approval from engagement principal.
- **Known limits + residual risks.** (1) Transcription accuracy on
  Irish-English and French-English accented speech was noted as lower
  than vendor claim in two of 12 interviews; mitigation was analyst-
  side verification of interview-quote attributions before inclusion
  in the deck. (2) Workshop transcript includes one moment where a
  participant requested "off the record" — the engagement team
  honoured the request in transcript review; the moment is marked
  in the transcript and the surrounding minutes are retained.
  Residual risk accepted.

### Row 4 — Perplexity Enterprise

- **Tool name + version.** Perplexity Enterprise Pro (web client).
- **Stack / account owner / SSO tenant.** Consultant-side (firm
  infrastructure); account owner firm's AI operations team; SSO
  tenant firm's Entra ID.
- **Engagement phase(s) used.** Weeks 1-2 (competitive scan, market
  research); weeks 5-6 (operating-model matrix supporting research).
- **Data classes seen.** public only. Queries were phrased without
  identifying client or engagement; no NDA or confidential content
  entered Perplexity queries.
- **Volume and pattern.** ~120 queries over the engagement; ~45
  citations included in the final deck (each citation re-verified
  on primary source before inclusion per mod-109 provenance
  discipline).
- **Logging.** Perplexity admin console + firm SIEM; retention 90
  days firm-side; vendor retention per Perplexity enterprise terms.
- **Authority.** Firm ↔ Perplexity enterprise agreement (signed
  2025-03-05); order form covers engagement work under standing
  terms. Meridian approved-vendor list includes Perplexity Enterprise
  for research use.
- **Published provider framework.** Perplexity enterprise privacy and
  security posture at engagement start; SOC 2 Type 2 per Perplexity
  trust centre at reading date 2025-11-15.
- **Review cadence during engagement.** Engagement manager weekly
  review of query log (no confidential-content queries detected).
- **Known limits + residual risks.** (1) Perplexity's search results
  include third-party web content whose provenance Perplexity
  summarises but does not guarantee; mitigation is that every claim
  used in the deliverable traces to a primary source (mod-109
  provenance), not to a Perplexity summary. (2) One week-6 query
  returned a citation to a 2023 source that misattributed a
  competitor statistic; engagement analyst caught the error in
  primary-source verification; no impact on deliverable.

### Row 5 — Azure OpenAI Service (Meridian tenant; GPT-4o)

- **Tool name + version.** Azure OpenAI Service, GPT-4o deployment on
  Meridian's Azure subscription (EU North region).
- **Stack / account owner / SSO tenant.** Hyperscaler-on-client-tenant
  (Meridian Azure); account owner Meridian Group IT (service principal
  `sp-aicg-engagement-2026q1`); SSO tenant Meridian Entra ID.
- **Engagement phase(s) used.** Weeks 6-8 — Q1 pilot prototype build
  (claims-fraud-triage proof-of-concept on anonymised historical
  P&C-division claim summaries, for engagement-side demonstration of
  pilot feasibility to the Q1 Exco meeting).
- **Data classes seen.** client-confidential (anonymised historical
  claim summaries; pseudonymised policyholder IDs replaced by
  engagement-side tokens before API calls); no un-anonymised
  policyholder PII entered the service.
- **Volume and pattern.** ~400 API calls over 3 weeks; ~1.1M input
  tokens; ~250K output tokens; all calls from a single service
  principal within the Meridian Azure subscription.
- **Logging.** Azure Monitor + Meridian SOC; retention per Meridian
  records schedule; service principal scoped to one resource group
  and one deployment.
- **Authority.** Meridian's existing Azure enterprise agreement;
  Azure OpenAI service resource provisioned 2026-02-05 under
  engagement-scoped service principal; usage approved by Meridian
  CIO (memo 2026-02-03) and Meridian DPO (memo 2026-02-04); the
  anonymisation approach approved by Meridian DPO before any
  API call was made.
- **Published provider framework.** Microsoft Responsible AI
  Standard v2; Azure OpenAI Service's enterprise privacy and
  security posture (data processed in EU North region; not used
  for training); SOC 2 Type 2 per Azure trust centre.
- **Review cadence during engagement.** Weekly review by Meridian
  Group IT + engagement manager during pilot-prototype weeks;
  decommissioning plan documented for engagement close (service
  principal and resource group to be retained by Meridian post-
  engagement; engagement team access revoked on 2026-03-16).
- **Known limits + residual risks.** (1) The pilot prototype is a
  demonstration artifact, not a production system; it has NOT
  undergone the Article 10 data-governance, Article 14 human-
  oversight, or Article 15 accuracy-and-robustness assessment
  required for a high-risk system; Meridian will complete this
  assessment before any go-live decision. Routes depth to
  `ai-risk-engineer`. (2) Anonymisation approach is a heuristic
  tokenisation; residual re-identification risk accepted for the
  prototype scope; Meridian DPO will re-assess for any production
  use. (3) The prototype's output is advisory to the Q1 Exco
  discussion and is not used in any live claims decisions.

### Row 6 — OpenAI ChatGPT Enterprise (approved-but-unused)

- **Tool name + version.** OpenAI ChatGPT Enterprise.
- **Stack / account owner / SSO tenant.** Consultant-side; firm has a
  ChatGPT Enterprise workspace on the firm's identity provider.
- **Engagement phase(s) used.** NONE. OpenAI is NOT on Meridian's
  approved-vendor list for this engagement; the engagement team
  elected not to use ChatGPT Enterprise on any engagement data.
- **Data classes seen.** NONE (engagement use).
- **Volume and pattern.** NONE.
- **Logging.** NONE (engagement use).
- **Authority.** Firm ↔ OpenAI enterprise agreement in force but not
  invoked on this engagement. Meridian approved-vendor list excludes
  OpenAI at the engagement start date; exception path was discussed
  at engagement kickoff and the engagement team elected not to pursue
  an exception for the 10-week horizon.
- **Published provider framework.** OpenAI enterprise commitments
  at engagement start date; SOC 2 Type 2 per OpenAI trust centre.
- **Review cadence during engagement.** The row is reviewed at
  engagement close as part of inventory completeness; no engagement
  review of ChatGPT use (none occurred).
- **Known limits + residual risks.** (1) Shadow-IT risk: four members
  of the engagement team hold personal ChatGPT Plus/Pro subscriptions.
  Control: firm DLP rejects engagement-tagged content from any OpenAI
  endpoint not on firm infrastructure; engagement-team norm (signed
  engagement charter annex 2026-01-05) forbids use of personal-tier
  tools on engagement data. No incidents on the engagement. (2)
  Approved-but-unused status will be re-reviewed at any follow-on
  engagement with Meridian; the row is preserved as a record of the
  decision not to pursue an exception.

## Composition map

| Deliverable section | Primary tools | Secondary tools | Named human reviewer | Review artifact | Data classes touched | Audit-trail reference |
|---|---|---|---|---|---|---|
| Exco deck pp. 1-5 (SCQA, context, question) | Claude Enterprise (drafting) | Perplexity Enterprise (research) | Walsh (principal) + Kapoor (EM) | mod-106 Ch5 provenance footer; raw-runs under `runs/d1-claude-opus-4-7-2026-02-08.md` | public, firm-internal, client-general-under-NDA | engagement-folder `exhibits/deck/pp-1-5/`; firm SIEM Splunk search `index=aicg-engagement-meridian source=claude` |
| Exco deck pp. 6-15 (operating-model options A/B/C) | Claude Enterprise (synthesis) | Perplexity Enterprise (comparables); Otter Enterprise (interview synthesis) | Walsh + Fuentes (specialist advisor) | mod-106 Ch5 provenance footers per page; raw-runs under `runs/d1-d2-claude-opus-4-7-2026-02-14.md`, `runs/d1-d2-claude-opus-4-7-2026-02-16.md` | firm-internal, NDA, client-confidential (named-user sessions) | engagement-folder `exhibits/deck/pp-6-15/`; firm SIEM |
| Exco deck pp. 16-22 (pilot portfolio) | Claude Enterprise (synthesis); Azure OpenAI GPT-4o on Meridian tenant (one pilot prototype, pages 19-20) | Perplexity Enterprise (comparables) | Walsh + Kapoor; Meridian CIO reviewed pp. 19-20 pilot prototype content | provenance footers; pilot-prototype audit log in Meridian Azure Monitor | NDA, client-confidential (pilot) | engagement-folder `exhibits/deck/pp-16-22/`; Meridian Azure Monitor query `resourceId=/subscriptions/... /sp-aicg-engagement-2026q1` |
| Interview synthesis (appendix to deck) | Otter Enterprise (transcription); Claude Enterprise (synthesis under anonymisation) | — | Kapoor (EM) | mod-104 interview synthesis provenance per quote; consent-to-attribute per interviewee on record | NDA with consent; employee personal data with consent | engagement-folder `interviews/`; Otter workspace |
| Workshop pre-read (week 9) | Claude Enterprise (drafting) | — | Walsh + Kapoor + Reilly (facilitator) | mod-107 Ex-01 provenance; raw-runs under `runs/d1-d2-claude-opus-4-7-2026-03-02.md` | NDA, client-confidential | engagement-folder `workshop/pre-read/`; firm SIEM |
| Handover memo (week 10) | Claude Enterprise (drafting) | — | Walsh + Kapoor | mod-106 Ch5 provenance footer | NDA, client-confidential | engagement-folder `handover/`; firm SIEM |

The composition map is read: pick any deliverable section → identify the primary tool(s) → identify the named human reviewer → open the audit trail reference to see the specific session or query log. A forensic drill against any single number or paragraph on the deck follows this map.

## What this inventory does not cover

This inventory is point-in-time: it covers the engagement period
2026-01-05 → 2026-03-16 only and is not a forward commitment to
continuing use of any listed tool. Depth and interpretation routes
as follows: engineered-risk depth — pre-deployment TEVV, red-team
design, model cards — routes to `ai-risk-engineer` (Meridian's
planned Group AI Engineering Lead is the client-side counterpart
on appointment); governance architecture — control-library
architecture, ISO 27001-to-42001 mapping, enterprise AI inventory
extension beyond engagement scope — routes to
`senior-ai-governance-architect` (Meridian Group CRO and Group Chief
Compliance Officer are client-side counterparts); interpretation of
regulatory requirements — EU AI Act applicability calls, GDPR Article
35 DPIA calls, Article 73 reporting threshold calls — routes to
counsel (Meridian Group General Counsel's office and Meridian's
external EU regulatory counsel); procurement — vendor contract
negotiations, new-vendor onboarding — routes to Group Procurement
(Head of Group Procurement). The policy exhibit (Exhibit C to this
engagement close report) is the authoritative statement of ongoing
AI governance at Meridian; this inventory is one input to the AI
Council's quarterly inventory review under §5.1 of that exhibit.

## Signatures

| Signatory | Role | Signature | Date |
|---|---|---|---|
| Rory Walsh | Engagement Principal (firm-side) | [signed] | 2026-03-16 |
| Dr Sinéad Byrne | Group Chief Data Officer, Meridian Mutual Holdings (client sponsor) | [signed] | 2026-03-16 |
| Anneke de Vries | Group AI Transformation Lead, Meridian Mutual Holdings (named inheritor) | [signed] | 2026-03-16 |

## Footer provenance

Drafted by: Nisha Kapoor (EM) + Claude Opus 4.7 (drafting
assistant, firm-side enterprise tier) on 2026-03-14. Verified by:
Rory Walsh (Engagement Principal) 2026-03-15; cross-checked against
Exhibits A (DPA packs), B (tool matrix), and C (policy exhibit) by
Kapoor on 2026-03-15. Sources: engagement-folder tool logs; firm
SIEM; Anthropic enterprise admin console; Otter admin console;
Perplexity admin console; Meridian Azure Monitor; engagement charter
and AI Council kickoff minutes (2026-01-07).
```

Notes on the worked inventory:

- Six rows total. Five tools used; one approved-but-unused (ChatGPT Enterprise) with explicit reason. Omitting the ChatGPT row would be a silent exclusion.
- Every row has all ten fields filled. No "varies" entries; where a row is approved-but-unused (ChatGPT), the usage fields explicitly state NONE rather than being blank.
- Volume is order-of-magnitude (~85 sessions, ~4.2M input tokens) — not usage telemetry, not vague ("throughout the engagement").
- Logging destinations are specific: Anthropic enterprise admin console + firm SIEM Splunk index named; Azure Monitor + Meridian SOC; Otter admin console + firm SIEM. A reader can open each log destination on their own account.
- Authority citations tie back to Exhibit A (DPA packs). Each redline's disposition is recorded, not just "DPA signed".
- Known-limits fields are explicit. The pilot prototype row (Azure OpenAI) names three residual risks including the TEVV-not-complete gap routed to `ai-risk-engineer`. Silence here would read as "nothing to worry about" and would fail an audit.
- The composition map traces every deliverable section back to tools, reviewers, and audit-trail references. The forensic drill against any number on the deck follows this map.
- The "what this inventory does not cover" paragraph names the four routing lanes with Meridian-side counterparts where known. The paragraph makes explicit that the inventory is one input to the policy exhibit's quarterly inventory review.
- Signatures: engagement principal (firm), Group CDO (client sponsor at CxO level), AI Transformation Lead (named inheritor). Three authorities.
- Footer provenance follows the mod-106 Chapter 5 shape — drafted-by (human + AI with date), verified-by (named reviewer), sources enumerated.

---

## Implementation

The learner implements the engagement AI inventory as the hand-off artifact of a real engagement. Concretely:

1. **Write the engagement-context paragraph.** Client, charter, duration, team composition (firm-side and client-side participants who used engagement tooling), period covered. Three to four sentences — the policy exhibit (Exercise 03) carries the full context; here it is orientation.
2. **Enumerate every AI tool actually used during the engagement.** Walk every phase (scoping, research, analysis, synthesis, deliverable drafting, workshop, handover) and both teams (firm-side and client-side). Include approved-but-unused tools as separate rows. The red-team pass asks "what tool did any analyst use on engagement content that is not on this list?" — a missing tool fails even if everything else is clean.
3. **Fill the ten fields per row.** For each tool: (a) tool name + version; (b) stack + account owner + SSO tenant; (c) engagement phase(s) with specific weeks; (d) data classes seen against the Chapter 2 taxonomy; (e) order-of-magnitude volume (sessions, tokens, hours); (f) logging destination + retention + access; (g) authority (DPA + order form + redline dispositions + exception approvals with date and signatory each — cite Exercise 01's pack per vendor); (h) published provider framework with version and review date; (i) review cadence during engagement with escalation path; (j) known limits + residual risks with routing of any deferred items.
4. **Grep for "varies" and "N/A" without reason.** Every "varies" is a decision the inventory refused to make — rewrite to a specific list or split the row by condition. Every `n/a` carries a one-line reason.
5. **Draw the composition map.** Seven-column table: deliverable section → primary tools → secondary tools → named human reviewer → review artifact → data classes touched → audit-trail reference. Every deliverable section in the final report traces through this map to a specific session or query log a reader can open.
6. **Write the "what this inventory does not cover" paragraph.** Name the four routing lanes (engineered-risk depth to `ai-risk-engineer`; governance architecture to `senior-ai-governance-architect`; counsel; procurement) plus the point-in-time scope note, with client-side counterparts where known.
7. **Fill the signatures block.** Three named signatories with role and date: engagement principal (firm-side, principal-level authority), client sponsor (CxO level), and AI Transformation Lead or named inheritor (client-side). A signature by an analyst or EM does not meet the Chapter 7 discipline.
8. **Add the provenance footer.** drafted-by (named human + AI model + date); verified-by (engagement principal + cross-check against Exhibits A/B/C); sources (engagement-folder tool logs, firm SIEM, vendor admin consoles, AI Council kickoff minutes).
9. **Run the forensic drill.** Pick any number, chart, or paragraph from the final deliverable; using only the inventory, trace tool → reviewer → authority → logging destination in under three minutes. If any trace stalls, the composition map needs more rows or the audit-trail-reference field needs to be more specific.
10. **Ship the bundle.** `engagement-ai-inventory.md` as Exhibit D to the engagement close report, alongside Exhibit A (DPA packs per vendor), Exhibit B (tool-selection matrix), and Exhibit C (client-facing policy exhibit). Walk the four artifacts for drift on the final verification pass.

A learner implementation is ready to ship when every tool used on engagement content has a row, every row has all ten fields filled with no "varies", every authority cite ties back to a specific document and signatory, the composition map traces every deliverable section to a named reviewer and audit-trail reference, the three signatures carry principal/CxO/inheritor authority, the artifact fits in one-to-three pages, and the forensic drill completes in under three minutes on an unseen reader.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **Engagement context fits in 3-4 sentences** — client, charter, duration, team, period covered. The exhibit (Exercise 03) carries the full context; the inventory is orientation only.
2. **Every AI tool used during the engagement has a row.** Across all phases (scoping, research, analysis, synthesis, drafting, workshop, handover) and both teams (firm-side and client-side).
3. **Approved-but-unused tools are included as separate rows.** With the usage fields explicitly NONE and a one-line reason.
4. **Every row has all ten fields filled.** No blank fields; no "varies" entries.
5. **Tool-name field is vendor-and-tier-and-stack triple** per Exercise 02 discipline. "Claude" fails; "Anthropic Claude Enterprise; Claude Opus 4.7 and Sonnet 4.6; claude.ai console + API via firm LLM gateway" passes.
6. **Account owner, SSO tenant, and logging destination are named** per field.
7. **Engagement-phase field names specific phases and specific weeks** (not "throughout the engagement").
8. **Data-classes field lists specific classes used** against the Chapter 2 taxonomy; no "various" or "mixed".
9. **Volume field is order-of-magnitude** (sessions, token counts, hours). Not usage telemetry, not vague.
10. **Logging field names destination, retention, and access** concretely.
11. **Authority field cites DPA + order form + redline disposition + exception approval** with document, date, and signatory per cited item.
12. **Published-provider-framework field cites the current version** and a review date; `n/a` entries carry a one-line reason.
13. **Review-cadence field names who, how often, and escalation path.**
14. **Known-limits field is explicit about residual risks** and routes deferred items to named next steps or peer specialisations.
15. **Composition map is present** and traces deliverable sections → tools → human reviewer → audit-trail reference. A table of rows without a composition map fails.
16. **"What this inventory does not cover" paragraph names the four routing lanes** (engineered-risk, governance architecture, counsel, procurement) with client-side counterparts where known.
17. **Signatures block has three named humans** with roles (engagement principal; client sponsor at CxO level; AI Transformation Lead or named inheritor) and dates.
18. **Inventory fits in one-to-three pages** (one or two for the rows plus one for the composition map if diagrammed).
19. **Forensic drill passes.** Picking any number, chart, or paragraph from the final deliverable, a fresh reader can trace tool → reviewer → authority → logging destination in under three minutes using only the inventory.
20. **No tool used during engagement is missing.** The red-team pass asks "what tool did any analyst use on engagement content that is not on the inventory?"; a missing tool fails.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 24+/36 with no zero in dimensions 2, 4, 10, 11, 15, 17, or 19.

| # | Dimension | 0 = absent | 1 = shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Engagement-context brevity** | Missing or more than 6 sentences | One sentence | 3-4 sentences with client/charter/duration/team/period |
| 2 | **Completeness: every tool has a row** | Obvious tools missing | Primary tools listed, secondary missing | Every tool used; approved-but-unused rows included |
| 3 | **Vendor-and-tier-and-stack triples** | Vendor names only | Vendor + tier | Vendor + tier + stack + account owner + SSO tenant |
| 4 | **Ten-field completeness** | Multiple blank fields | A few blanks or "varies" | All ten fields filled per row, no "varies" |
| 5 | **Engagement-phase specificity** | "Throughout" | Phase named | Phase + specific weeks |
| 6 | **Data-classes explicit** | "Various" | Partial enumeration | Explicit list against Chapter 2 taxonomy |
| 7 | **Volume quantified** | None | "Used a lot" | Order-of-magnitude with sessions / tokens / hours |
| 8 | **Logging destinations concrete** | "Firm logs" | Named destination | Destination + retention + access per field |
| 9 | **Authority citations tied to documents** | "DPA signed" | DPA + date | DPA + order form + redline disposition + exception approval, each with date and signatory |
| 10 | **No overclaims without citation** | "ZDR on" without evidence | Some claims substantiated | Every posture claim cites a DPA clause or an admin-console setting with reference |
| 11 | **Published provider framework** | Missing | Named without review date | Named with version + review date; `n/a` entries carry one-line reason |
| 12 | **Review cadence** | Missing | Frequency only | Who + how often + escalation path |
| 13 | **Known limits explicit** | "None" or missing | Generic risk statement | Specific residual risks routed to named next steps |
| 14 | **Composition map present and complete** | Missing | Partial | Every deliverable section traces to tools → reviewer → audit trail |
| 15 | **"What this inventory does not cover" paragraph** | Missing | Partial | All four routing lanes named with client-side counterparts |
| 16 | **Signatures block** | <3 signatures | 3 signatures without role | 3 signatures with named role + date; sponsor at CxO level; inheritor named |
| 17 | **One-to-three page fit** | >4 pages | 4 pages | 1-3 pages |
| 18 | **Forensic drill test** | Reader cannot trace | Partial trace possible | Trace completes in under 3 minutes |

Score template:

```
Engagement-context brevity                 /2
Completeness: every tool has a row         /2
Vendor-and-tier-and-stack triples          /2
Ten-field completeness                     /2
Engagement-phase specificity               /2
Data-classes explicit                      /2
Volume quantified                          /2
Logging destinations concrete              /2
Authority citations tied to documents      /2
No overclaims without citation             /2
Published provider framework               /2
Review cadence                             /2
Known limits explicit                      /2
Composition map present and complete       /2
"What this inventory does not cover"       /2
Signatures block                           /2
One-to-three page fit                      /2
Forensic drill test                        /2
                                          ────
Total                                     /36
```

---

## 5. Common mistakes

- **"Varies" as a field value.** The single most common failure. "Data classes seen: varies by session" is a decision the inventory refused to make. Rewrite to the specific list; if the list changes across engagement phases, split the row or state the condition.
- **Silent tools.** An analyst's personal-tier tool used "just for drafting" during the engagement is a tool used. Either it is on the inventory with a specific row and a residual-risk field, or it is explicitly excluded with a one-line reason. Silence is a false negative that will surface on forensic drill.
- **Overclaims without citation.** "ZDR on" without a DPA clause reference or an admin-console setting citation is an overclaim. Every posture claim ties back to a specific authority (DPA + order form + admin-console evidence).
- **Vague volume.** "Used throughout the engagement" fails. "~85 interactive sessions across weeks 1-10; ~4.2M input tokens; ~720K output tokens; peak use week 6" passes. Order-of-magnitude is sufficient; precision is not required.
- **Vague logging.** "Firm logs" or "SIEM" fails. "Firm SIEM Splunk index `aicg-engagement-meridian`; 30-day post-engagement-close retention; access via firm security team only" passes. The point of logging is that a specific destination can be queried on audit.
- **Known-limits field with "None known".** On any meaningful engagement there are residual risks. "None known" is read as "we did not look". Honest limits include things like "the pilot prototype has not undergone the Article 10 TEVV required for high-risk classification; routed to `ai-risk-engineer`".
- **Missing the composition map.** The table of tool rows is necessary but not sufficient. The client's Transformation Lead needs to trace deliverable artifact → tool → reviewer → audit trail, not just know which tools exist. A row-list without a composition map fails the forensic drill test.
- **Omitting approved-but-unused tools.** The approved-but-unused row documents the approval conversation and the decision not to use (often with a one-line reason tied to the client's approved-vendor list). Omitting it loses the record of due diligence; if a follow-on engagement wants to use the tool, the approval conversation starts over.
- **Signatures without authority.** A signature by an analyst or EM does not meet the Chapter 7 discipline. The engagement principal signs firm-side; the client sponsor at CxO level signs client-side; the Transformation Lead (or named inheritor where no formal Transformation Lead exists) signs the inheritance.
- **Overrun to four or five pages.** The one-to-three page fit is binding. A longer inventory is either over-explaining (compress the rationale cells) or over-scoping (bringing enterprise-wide inventory content into an engagement-scoped artifact — that is `senior-ai-governance-architect` scope, not this exercise's scope).
- **Not naming specific humans.** "Engagement team reviewed" fails. "Walsh + Kapoor" passes. Named humans are the audit-trail entry points.
- **Inventory drift from policy exhibit and tool matrix.** The four artifacts (DPA packs, tool matrix, policy exhibit, AI inventory) ship together and must be consistent. A tool on the matrix but not on the inventory, a redline disposition recorded differently in two places, a logging destination inconsistent between the exhibit and the inventory — each is a drift the walk-through pass catches.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0).** The inventory instantiates `MAP-1.1` (context of AI-system use established), `MAP-1.2` (inter-disciplinary collaborators), `MAP-2.1` (AI-system components and interactions documented), `GOVERN-1.6` (mechanisms to collaborate with AI operators), and `MANAGE-4.1` (post-deployment monitoring). <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** The known-limits fields reference OWASP ML Top 10 threats (e.g., ML06 Output Manipulation, ML07 Transfer Learning Attack) where applicable to ML-based deployments; the pilot-prototype row references these threats as part of the TEVV gap routed to `ai-risk-engineer`. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** The inventory's known-limits fields and the policy exhibit's post-market monitoring (Exhibit C §7.2) reference ATLAS for AI-specific adversarial technique awareness. <https://atlas.mitre.org/>
- **EU AI Act** (Regulation (EU) 2024/1689). The known-limits field for the Azure OpenAI pilot-prototype row references Articles 10, 14, and 15 as the high-risk-system assessment Meridian will complete before any go-live decision; Article 72 post-market monitoring obligations feed the review cadence. <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>

Vendor documentation referenced in the worked example:

- **Anthropic** — Commercial Terms + DPA, Usage Policies, Responsible Scaling Policy, Trust Center. <https://www.anthropic.com/legal/commercial-terms>, <https://www.anthropic.com/legal/usage-policy>, <https://trust.anthropic.com/>
- **Microsoft** — Responsible AI Standard v2, M365 Copilot documentation, Azure OpenAI Service documentation. <https://www.microsoft.com/en-us/ai/responsible-ai>
- **Otter.ai** — enterprise privacy and security documentation. <https://otter.ai/>
- **Perplexity** — enterprise terms and trust centre. <https://www.perplexity.ai/enterprise>
- **OpenAI** — enterprise commitments and trust portal. <https://openai.com/enterprise-privacy>

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- The specific tools, tiers, versions, and account owners actually used on the engagement.
- The actual volume and pattern of use (token counts, session counts, hours).
- The actual logging destinations and retention schedules at the firm and client.
- The named engagement principal, client sponsor, and Transformation Lead (or inheritor) as actually constituted.
- The specific dates on DPA, order form, redline dispositions, and exception approvals.

Chapter cross-references (from the learning repo):

- [`mod-108/07`](../../../../ai-augmented-consultant-learning/lessons/mod-108-client-side-ai-policy-and-vendor-selection/07-the-engagement-ai-inventory.md) — the ten-field schema, the composition map, maintenance rhythm, signatures, and common failure modes this exercise instantiates.
- [`mod-108/01`](../../../../ai-augmented-consultant-learning/lessons/mod-108-client-side-ai-policy-and-vendor-selection/01-vendor-contracts-and-the-dpa-read.md) — the DPA/authority vocabulary the inventory's authority field cites per tool.
- [`mod-108/02`](../../../../ai-augmented-consultant-learning/lessons/mod-108-client-side-ai-policy-and-vendor-selection/02-engagement-time-tool-selection.md) — the tool-selection matrix the inventory extends with volume, logging, and known-limits fields.
- [`mod-108/03`-`06`](../../../../ai-augmented-consultant-learning/lessons/mod-108-client-side-ai-policy-and-vendor-selection/) — the NIST AI RMF, EU AI Act, OWASP LLM Top 10, and published-provider-framework vocabularies the inventory draws on.
- [`mod-106/05`](../../../../ai-augmented-consultant-learning/lessons/mod-106-ai-augmented-deliverable-craft/05-deliverable-provenance-and-the-reviewer-of-record.md) — the provenance-footer shape used in the inventory footer.
- [`mod-109`](../../../../ai-augmented-consultant-learning/lessons/mod-109-honest-uncertainty-and-anti-hallucination/) — the provenance discipline that the composition map's forensic-drill test instantiates.
