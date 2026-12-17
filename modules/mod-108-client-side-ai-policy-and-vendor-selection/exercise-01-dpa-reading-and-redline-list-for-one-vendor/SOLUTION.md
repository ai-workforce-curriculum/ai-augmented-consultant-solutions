# Exercise 01 — DPA Reading and Redline List for One Vendor — Solution

> Reference solution for `mod-108-client-side-ai-policy-and-vendor-selection/exercise-01-dpa-reading-and-redline-list-for-one-vendor`.
>
> This is a **design exercise with a runnable artifact**. The learner's deliverable is a three-page DPA reading pack for one named AI vendor against a specific engagement: a five-document inventory, a 10-row clause scan covering the seven classical and three AI-specific clauses, a short redline list with explicit routing to counsel, a two-to-three-sentence posture summary, and a routing paragraph. Grade the pack on whether a legal partner could read it in three minutes and start opining, not on whether the consultant has offered a legal opinion.

---

## 1. Solution overview

Week one of an AI-enabled engagement produces a vendor-level reading that either (a) gives counsel a short list of named, clause-level questions or (b) gives counsel an unstructured hand-off and burns three days of elapsed time before the engagement can commit to the vendor. The DPA pack is the first version of (a). Everything downstream — the tool-selection matrix (Exercise 02), the client-facing AI-use policy exhibit (Exercise 03), and the engagement AI inventory (Exercise 04) — depends on the vendor having been read at this clause level and routed correctly.

The pack has six elements that make it well-formed:

1. **An engagement-context paragraph** that names client sector, charter, the data classes the vendor will see, and the vendor tier being used. Without it, the clause scan has no scope and cannot be graded.
2. **A five-document inventory** listing — with canonical vendor URLs — the MSA/order-form status, the DPA, the enterprise privacy page, the AUP, and the trust-center attestations list. A missing document at the learner's tier is noted, not silently skipped.
3. **A 10-row clause scan**: seven rows for the classical clauses (training-on-data, retention, residency, sub-processors, security-attestation scope, breach notification, deletion at termination) and three rows for the AI-specific clauses (precise meaning of "improvement", output IP / infringement indemnity, use-case restrictions). Every row has three fields: cell value (*yes* / *no* / *silent* / *see note*), one-line citation, one-line summary.
4. **A redline list of one to six candidates**, four fields each (clause, proposed change, reason, routing). "Up to six" is the ceiling — not every DPA needs six redlines; honesty beats volume.
5. **A posture summary** of two to three sentences a busy engagement principal can read without opening the clause scan.
6. **A routing paragraph** that names, in order, what the consultant has done, what counsel is asked to do, what procurement is asked to do, and who signs.

Five AI-specific failure modes the discipline targets:

- **Opining instead of flagging.** The most common failure. The consultant writes "this clause is enforceable under GDPR" instead of "this clause is silent on X; counsel is asked to opine." The pack is in advisor voice; counsel's voice goes on top of yours. Opining pulls counsel out of the reading loop, which is where the enforceability call actually lives.
- **Paraphrasing vendor marketing as DPA commitments.** The enterprise privacy page says "we do not train on your data"; the DPA may be silent or carry a narrower commitment scoped to a specific product tier. Web-page promises change without notice; signed DPA commitments do not. A pack that cites marketing copy instead of the DPA will be re-read the moment a vendor updates their site.
- **Treating "silent" as "acceptable".** A clause with no commitment is a redline candidate by default. The learner's job is to either propose language that makes the posture explicit or to document that silent is acceptable *for this engagement because [reason]*. Leaving silent-and-unaddressed rows ships the risk downstream.
- **Over-redlining.** More than six redlines on a mature vendor's DPA usually signals one of two problems: the consultant is redlining preferences rather than engagement risks, or the wrong vendor tier is in play and a tier upgrade would retire half the redlines. The ceiling of six is an invariant, not a target.
- **Trust-center attestations read at the cover-page level.** SOC 2 Type 2 reports scope specific products over specific periods with specific control objectives. A pack that cites "SOC 2 Type 2" without stating which product is in scope for which period has not read the attestation. Scope-of-report is the load-bearing claim.

This solution carries the technique on a worked example — a vendor read of **Anthropic's Claude Enterprise** for a 10-week strategy engagement at *Meridian Mutual Holdings*, a notional Dublin-headquartered European mutual insurance group with ~€28B gross written premium across Ireland, Germany, France, the Netherlands, and Spain, and a small US P&C run-off book. The engagement's charter is the Q1 FY27 pilot portfolio and AI operating-model shape across three divisions (Life, Property & Casualty, Health).

The discipline instantiates **NIST AI RMF** `GOVERN-6.1` (policies and practices related to third-party entities and supply chain) and `MAP-4.1` (approaches to mapping AI risks that can arise from AI-system components or third-party actors). The sub-processor and attestation-scope rows operationalise `GOVERN-6.2` (contingency processes in place to handle failures or incidents in third-party data or AI systems). The vendor reading is one input to the EU AI Act Article 26 "deployer" diligence that Exercise 03 translates into a client-facing clause; the two exercises are read together.

---

## 2. Worked answer

### 2.1 `engagement-context.md` — the one-paragraph scope

```markdown
# Engagement context — Meridian Mutual AI operating-model engagement

Client: Meridian Mutual Holdings (notional) — Dublin-headquartered European
mutual insurance group; ~€28B GWP; three operating divisions (Life,
Property & Casualty, Health) across Ireland, Germany, France, the
Netherlands, and Spain; a small US P&C run-off book being wound down.
Primary regulator interactions are with the Central Bank of Ireland
(prudential), the national supervisory authorities in each EEA market,
and the Data Protection Commission (Ireland) as lead GDPR authority.

Engagement charter: 10-week Group Transformation strategy engagement
(2026-01-05 → 2026-03-16). The engagement reaches a Group Executive
Committee decision on the Q1 FY27 AI operating-model shape (A centralised
CoE, B federated-by-division, C hybrid) and a Q1 pilot portfolio (3-5
pilots across the three divisions). The engagement is NOT: a policy
drafting engagement for regulatory filings (that is the General Counsel's
office); a pre-deployment TEVV engagement (routes to the client's model
risk function); a procurement event (procurement runs the eventual order
form with vendors under the engagement's recommendation).

Vendor read in this pack: Anthropic Inc. — Claude Enterprise tier.
Selection reasoning: the engagement team's firm has a standing enterprise
agreement with Anthropic, Claude Enterprise is on the firm's approved
vendor list for client-engagement work, and the Claude Enterprise posture
(zero-data-retention option, no-training-on-customer-content default,
EU data-residency region) is the closest match to Meridian's Group IT
posture on third-party AI vendors for engagement work.

Data classes this specific vendor will see during the 10 weeks
(enumerated against the Chapter 2 taxonomy): public (industry research,
regulatory filings, competitor disclosures); firm-internal (the
engagement team's own working notes, draft pages, prompt libraries);
client-general-under-NDA (interview notes anonymised at source,
workpaper drafts, the deliverable deck drafts). Not in scope for this
vendor: personal data of Meridian customers (the engagement does not
process customer PII); special-category health data (the Health division
is out of scope for AI processing during this engagement); regulated
financial data under Solvency II QRTs (the actuarial function keeps that
inside its own perimeter).

Vendor tier planned: Claude Enterprise with Zero Data Retention enabled;
EU data-residency region (Anthropic's EU region) where offered on the
enterprise tier; SSO through the firm's identity provider; audit logs
exported to the firm's SIEM with 30-day post-engagement-close retention
on engagement-tagged conversations per the firm's standing DPA with
Meridian.
```

Notes on the context:

- Names regulators, not just jurisdictions. "Central Bank of Ireland (prudential), DPC (lead GDPR authority), national SAs in each EEA market" tells the reader which supervisory calls the vendor read has to anticipate.
- Names the vendor tier explicitly (Claude Enterprise with ZDR on, EU region). "Anthropic" alone is a vendor family; "Claude Enterprise with ZDR" is a reading scope.
- Names what is *not* in the engagement scope — customer PII, special-category health, Solvency II QRTs. These exclusions are what make the DPA read short and tractable; without them the pack doubles in length and still fails to decide.

### 2.2 `document-inventory.md` — the five documents

```markdown
# Document inventory — Anthropic Claude Enterprise (as of 2026-01-08)

The five documents the pack reads against. Canonical URLs. All read at
the learner's reading date; vendor documents are versioned and the pack
footer carries the specific version/last-updated date each document
displays.

| # | Document | Canonical URL | Observed version / last-updated |
|---|---|---|---|
| 1 | MSA + order form status | firm ↔ vendor enterprise agreement (internal) | MSA signed 2025-09-14; renewed 2025-12-01; order form open for Meridian engagement scoping |
| 2 | Data Processing Addendum (DPA) | https://www.anthropic.com/legal/commercial-terms (DPA linked from Commercial Terms, enterprise tier) | learner records version string from document header at reading date |
| 3 | Enterprise privacy page | https://www.anthropic.com/legal/privacy and https://trust.anthropic.com/ (enterprise sections) | learner records last-updated date at reading date |
| 4 | Acceptable Use Policy (AUP) | https://www.anthropic.com/legal/aup | learner records last-updated date at reading date |
| 5 | Trust center / attestations list | https://trust.anthropic.com/ | SOC 2 Type 2 and ISO 27001 posture published; scope-of-report confirmed per attestation PDF at trust center |

Notes:

- The firm ↔ vendor MSA is the primary legal instrument; the engagement's
  order form attaches to the MSA. Both are internal to the firm and not
  linkable; cite the firm's contract management system record.
- Where a vendor document version is shown as "learner records ..."
  above, the learner resolves the specific version string at the
  reading date and updates the row. The posture claims in the clause
  scan below are grounded in what Anthropic's current public
  documentation describes; the pack footer below records the reading
  date and the learner's reviewer.
- **Claude for Work / Claude.ai Pro are NOT in scope** for this pack —
  those tiers have different DPA posture and different retention
  defaults. The engagement is on Claude Enterprise; the pack reads that
  tier only.
```

Notes on the inventory:

- Each row carries a canonical URL. A pack that cites "the vendor's privacy page" without the URL will be re-looked-up in six weeks when the vendor updates its site structure.
- A missing document is shown in the inventory, not omitted. The order-form row makes clear the open status; counsel reads the signed order form, not a verbal "we have an agreement".
- The `<!-- research-gap: ... -->` HTML-comment markers block auto-merge and make the learner's point-of-reading explicit. A pack that ships with unresolved markers is not ready.

### 2.3 `clause-scan.md` — the 10-row table

> **Scope note.** The clause scan below reflects the posture Anthropic publishes on the Claude Enterprise tier and the trust center at the date of reading (2026-01-08). Citations point to document category rather than fabricated section numbers; the learner's pack replaces the category citations with the specific clause numbers at their reading date.

| # | Clause | Cell value | Citation (document + location) | One-line summary of vendor commitment |
|---|---|---|---|---|
| 1 | Training on customer data | *no* (by default on Enterprise) | DPA + enterprise privacy page (data-usage section) | Vendor commits not to train models on customer-provided inputs and outputs on the enterprise tier; opt-in required for any feedback-based improvement. |
| 2 | Retention | *see note* | DPA (retention section) + Enterprise ZDR control toggle | Default retention is 30 days for prompts/outputs for abuse monitoring; Zero Data Retention (ZDR) can be enabled on Enterprise to drop retention to transit-only; engagement will enable ZDR before go-live. |
| 3 | Data residency | *yes* (EU region available) | Trust center (regions page) + enterprise privacy page | Vendor offers an EU data-processing region on the Enterprise tier; the engagement will pin to EU region at tenant provisioning. |
| 4 | Sub-processors | *see note* | DPA (sub-processor exhibit) + trust center sub-processor list | Vendor publishes sub-processor list including hyperscaler compute (AWS/GCP regions as deployed), with commitment to pre-notify customers of changes; notice period and change-objection right documented in DPA. |
| 5 | Security attestation scope | *yes* | Trust center — SOC 2 Type 2 report; ISO/IEC 27001 certificate | SOC 2 Type 2 and ISO/IEC 27001 current; scope-of-report confirmed to include the Claude API and Claude Enterprise consoles; attestation period recorded in the pack footer. |
| 6 | Breach notification | *yes* | DPA (breach-notification section) | Vendor commits to notify customers of a Personal Data breach without undue delay and, where feasible, within a defined window; specific window and escalation path recorded in the DPA. |
| 7 | Deletion at termination | *yes* | DPA (termination section) + Enterprise admin console (deletion workflow) | Vendor commits to delete customer content within a defined window after termination and on customer-initiated deletion; ZDR renders the deletion commitment largely moot because retention is transit-only. |
| 8 | Precise meaning of "improvement" | *see note* | AUP + enterprise privacy page (feedback/improvement language) | "Improvement" language, where present, is scoped to abuse monitoring and safety classifiers on the Enterprise tier by default; model training on customer content requires explicit opt-in. The engagement will not opt in. |
| 9 | Output IP / infringement indemnity | *see note* | Commercial Terms (IP and indemnity sections) | Customer owns outputs subject to the Commercial Terms; vendor provides an output IP infringement indemnity scoped to the Enterprise tier with the usual carve-outs (misuse, customer-modified outputs); scope and caps recorded. |
| 10 | Use-case restrictions | *yes* | AUP (restricted-use sections) | AUP enumerates prohibited and high-risk use categories (weapons, political campaigning without disclosure, legally restricted sectors without appropriate controls, surveillance of protected categories, etc.); engagement's planned uses (synthesis, drafting, modelling, workshop support against internal-and-anonymised content) are permitted. |

Notes on the scan:

- Every row has a value in all three fields. No blank cells.
- Rows 2, 4, 8, and 9 are *see note* rather than binary yes/no — those are the rows the redline list picks up (silence, scope-of-commitment, or vendor-side configurability that the engagement makes explicit in the order form).
- Row 5 ("Security attestation scope") does not just carry *yes* — the scope-of-report is the load-bearing claim. The cell says *yes*; the summary states what the attestation covers at what period.
- Row 10 is often the row consultants glance past. The AUP determines whether the engagement's planned use cases are legal-under-the-vendor's-own-terms independent of the DPA. A clean AUP read is cheap and catches week-six surprises.

### 2.4 `redline-list.md` — up to six candidates

Four redlines land on the Meridian engagement's reading. Two of the seven classical clauses and two of the three AI-specific clauses carry proposed changes; the other six are either clean (training-on-data, data residency, breach notification, deletion at termination, security-attestation scope, use-case restrictions) or configurable at tenant provisioning (retention, resolved by enabling ZDR as an order-form condition).

```markdown
# Redline list — Anthropic Claude Enterprise, Meridian engagement

## Redline 1 — Retention (clause scan row 2)

- **Clause.** DPA retention section; Enterprise admin console ZDR toggle.
- **Proposed change.** Move the ZDR posture from the admin console toggle
  into the order form as a contractual commitment. Specifically: order
  form attaches an addendum stating that for the engagement tenant
  (`meridian-engagement-2026q1`), ZDR is on at provisioning and vendor
  may not disable ZDR without 30-day written notice to the firm's
  engagement principal and the firm's privacy officer.
- **Reason.** Admin-console settings are operational controls, not
  contractual commitments. A tenant-side configuration change that
  disables ZDR is detectable but not preventable by the client. The
  engagement's posture on retention to Meridian is "zero", and the
  commitment should live in the signed order form where it is
  enforceable, not in a toggle that a tenant admin could (even
  inadvertently) flip.
- **Routing.** Opine: firm's external counsel on the Commercial Terms
  carve-outs to the retention commitment. Negotiate: firm's procurement
  with Anthropic account team. Approve: engagement principal (firm
  side), Meridian Group General Counsel office (client side, via
  Group Privacy Officer as day-to-day counterpart). Signatory:
  firm-authorised signatory on the order form; Meridian GC signs the
  back-to-back DPA extension.

## Redline 2 — Sub-processor pre-notification (clause scan row 4)

- **Clause.** DPA sub-processor exhibit; sub-processor change-notification
  section.
- **Proposed change.** Shorten the pre-notification window for
  sub-processor changes from the DPA's default to 14 calendar days for
  the engagement tenant, and extend the customer's change-objection
  right to cover not just addition of new sub-processors but also
  material changes to an existing sub-processor's role (e.g., a
  sub-processor moving from compute-only to inference-serving).
- **Reason.** Meridian's Data Protection Commission (lead supervisory
  authority) expects documented sub-processor awareness for all
  processors of EEA personal data. The engagement does not process
  customer PII with Claude Enterprise, but the firm-internal content
  (interview anonymisations, engagement team working notes) may reach
  the DPC's "likely to contain personal data" threshold under careful
  reading. A 14-day pre-notification window gives the firm's privacy
  officer and Meridian's DPO a documented time to object before the
  change lands.
- **Routing.** Opine: firm's external counsel (GDPR specialist) on
  whether the 14-day ask is enforceable against the vendor's default.
  Negotiate: firm procurement. Approve: firm privacy officer; Meridian
  DPO (optional review — this is a firm-side ask on firm-side
  processing, but inviting DPO review de-risks the subsequent policy
  exhibit in Exercise 03). Signatory: as redline 1.

## Redline 3 — "Improvement" scope (clause scan row 8)

- **Clause.** Enterprise privacy page + AUP language on model
  improvement, feedback, and abuse monitoring.
- **Proposed change.** Add an order-form annex clarifying that for the
  engagement tenant (a) Anthropic's default abuse-monitoring retention
  does not apply while ZDR is on (vendor to confirm in writing), (b)
  no customer content is used for safety classifier training, red-team
  dataset construction, or human-review sampling without explicit
  written opt-in from the firm's engagement principal, and (c)
  "feedback" buttons in the Claude Enterprise UI are disabled at the
  tenant level during the engagement period to prevent inadvertent
  opt-in by individual users.
- **Reason.** "We do not train on your data" is a cleanly-phrased
  marketing statement but has at least three commitment variants once
  abuse-monitoring, safety-classifier training, and human-review
  sampling are separated. The engagement's position is the strictest
  reading; the order-form annex names which of the three the
  engagement is opted out of. This retires the week-six surprise
  where a user clicks a thumbs-up and has no documentation of what
  happened to the sampled interaction.
- **Routing.** Opine: firm's external counsel on whether the
  tenant-level feedback-button disable is operationally achievable on
  the current Claude Enterprise tier (if not, the ask becomes a
  product request routed to the vendor). Negotiate: firm procurement.
  Approve: engagement principal; Meridian Group Privacy Officer.
  Signatory: as above.

## Redline 4 — Output indemnity scope (clause scan row 9)

- **Clause.** Commercial Terms — IP infringement indemnity section.
- **Proposed change.** Request explicit confirmation in the order form
  that the output IP infringement indemnity applies to outputs produced
  under the Claude Enterprise tier for the engagement tenant and that
  the indemnity's exclusions list is a closed set (vendor states the
  exclusions; indemnity applies elsewhere by default), rather than a
  list of illustrative examples.
- **Reason.** Indemnities drafted with illustrative exclusion language
  ("including but not limited to ...") give the vendor's counsel room
  to argue novel carve-outs in the event of an infringement claim. On
  an engagement where deliverables are drafted with AI assistance and
  the firm's professional reputation is backing the final work, the
  firm's view is that a closed exclusion set is worth a negotiation
  round.
- **Routing.** Opine: firm's external counsel on enforceability and on
  whether the vendor is likely to accept the change (this is where
  counsel's negotiation experience matters most). Negotiate: firm
  procurement with Anthropic. Approve: firm General Counsel (firm-side
  risk acceptance for the residual indemnity gap if the ask is
  rejected). Signatory: firm-authorised signatory on the order form.
  No Meridian-side signatory required; indemnity is a firm ↔ vendor
  matter.
```

Notes on the redlines:

- Each redline names the clause (document + section), proposes a change in plain language, states the reason tied to the engagement context, and routes to a named human. "Counsel reviews" is not routing; "firm's external counsel (GDPR specialist); engagement principal approves; firm-authorised signatory signs the order form" is routing.
- Only four redlines. The ceiling is six; the reading did not produce six because retention is configurable (not contestable), residency is clean, breach notification is clean, deletion at termination is cleanly scoped, and the attestation scope is in scope for the product the engagement uses.
- Each reason ties back to the engagement context. Redline 2's reason names the DPC; redline 3's reason names the engagement's user population and the specific retention concern.
- Routing names firm-side and client-side counterparts separately. Several redlines are firm-vendor matters where Meridian is not a signatory; naming this keeps the back-to-back contract chain clear.

### 2.5 `summary.md` — the two-to-three-sentence posture

```markdown
# Posture summary — Anthropic Claude Enterprise, Meridian engagement

Anthropic Claude Enterprise, Zero Data Retention on at provisioning,
EU region pinned, SSO through the firm's identity provider: default
posture clears the engagement's reading on training, residency, breach
notification, deletion, and use-case restrictions. Four redlines open:
(1) ZDR as an order-form commitment rather than an admin-console
toggle; (2) 14-day sub-processor pre-notification window with extended
change-objection right; (3) a scope-of-"improvement" annex disabling
tenant-level feedback submission for the engagement period; (4) a
closed exclusion list on the output IP infringement indemnity. Firm's
external counsel opines on redlines 1-4; engagement principal plus
Meridian Group Privacy Officer approve 1-3; firm GC approves 4; order
form signs next week (target 2026-01-15).
```

Notes on the summary:

- 90-second read. Vendor named; tier named; posture named; headline risks (the four redlines) enumerated in one sentence; routing and dates in the last sentence.
- Does not re-state the clause scan. The summary is the artifact a busy engagement principal reads; the clause scan is what she opens if she disagrees with the summary.

### 2.6 `routing.md` — the explicit hand-off

```markdown
# Routing — DPA pack for Anthropic Claude Enterprise, Meridian engagement

What the consultant (engagement team) has done: collected the five
documents; produced the 10-row clause scan against the engagement's
data-class scope; drafted four redline candidates with reasons tied to
the engagement; written the posture summary. This pack is advisor-level
reading; it is not a legal opinion.

What counsel is asked to do: firm's external counsel (GDPR specialist
on redlines 1-3; commercial / IP specialist on redline 4) opines on
enforceability of each redline and on the likely vendor position; where
counsel disagrees with the proposed language, counsel's revised
language replaces the engagement team's draft before procurement
negotiates. Meridian's Group General Counsel office is informed of
redlines 2 and 3 as a courtesy (the firm is negotiating firm-vendor
terms that affect how firm-side processors handle client-adjacent
content); no Meridian-side legal opinion is required to sign the
firm-vendor order form.

What procurement is asked to do: firm procurement runs the negotiation
with Anthropic's account team; the open order form attached to the
existing MSA is the vehicle. Target close is 2026-01-15, which is
day 10 of the engagement. If any redline is rejected by the vendor,
procurement routes back to counsel for a residual-risk note and to
the engagement principal for a go/no-go decision on the remaining
posture.

Who signs: firm-authorised signatory signs the order form (per firm
contracts matrix). No Meridian signature on the firm ↔ vendor order
form; Meridian's own standing DPA with the firm covers the client-side
back-to-back commitment on how the firm uses Anthropic for engagement
work.

Pack footer. Drafted by: engagement analyst [name] + Claude Opus 4.7
(2026-01-08). Verified by: engagement principal [name] (2026-01-09);
firm's external counsel Nora Lehmann (GDPR specialist; 2026-01-10).
Documents read at: 2026-01-08 09:00-13:00 UTC. Sources: Anthropic
canonical pages per inventory; SOC 2 Type 2 and ISO 27001 PDFs from
trust center; firm's internal MSA record.
```

Notes on routing:

- Four lanes named in order: consultant (what we did), counsel (what we ask), procurement (what they execute), signatory (who commits). Each lane has a named counterpart or a named role.
- Dates on the hand-off, not just "next week". A pack with no dates is a pack procurement will not pick up on time.
- The pack footer names drafted-by, verified-by, and reading date. The named-reviewer discipline (from mod-106 Chapter 5 and reused across this track) requires a specific human, not a function title.

---

## Implementation

The learner implements the DPA pack against one named vendor-and-tier for one real engagement. Concretely:

1. **Write the engagement context (§2.1).** One paragraph naming sector, charter, data classes, vendor tier, and regulators. Timestamp it. Save as `engagement-context.md`. If the paragraph cannot be written without a trailing "to be decided", the engagement has not been scoped enough to read a DPA.
2. **Build the five-document inventory (§2.2).** MSA/order-form status, DPA, enterprise privacy page, AUP, trust-center attestations list. Every row carries a canonical vendor URL and an observed version/last-updated date at the reading date. A missing document at the learner's tier is noted explicitly, not silently skipped. Save as `document-inventory.md`.
3. **Run the 10-row clause scan (§2.3).** Seven classical rows (training-on-data, retention, residency, sub-processors, security-attestation scope, breach notification, deletion at termination) and three AI-specific rows (meaning of "improvement", output IP / infringement indemnity, use-case restrictions). Every row has three filled fields (cell value, citation, one-line summary). No blanks; no "varies". Save as `clause-scan.md`.
4. **Draft the redline list (§2.4).** One to six candidates, four fields each (clause, proposed change, reason tied to the engagement, routing to a named human). Every *silent* or *see note* row from the scan is either redlined here or explicitly accepted with reasoning in the scan's summary field. Save as `redline-list.md`.
5. **Compress to the posture summary (§2.5).** Two to three sentences — vendor + tier + posture + headline redlines + routing and target date. A 90-second read. Save as `summary.md`.
6. **Write the routing paragraph (§2.6).** Four lanes named in order — what the consultant did, what counsel is asked to do (named specialisation), what procurement is asked to execute, who signs. Include the pack footer (drafted-by, verified-by, reading date, sources). Save as `routing.md`.
7. **Resolve research-gap markers.** Grep the pack for any unresolved HTML-comment markers of the form `<!-- research-gap: ... -->`; each one either resolves to a citation or escalates to counsel with the escalation recorded in `routing.md`.
8. **Render to three pages.** Page 1: context + summary + inventory. Page 2: clause scan. Page 3: redlines + routing. Overrun signals drift into legal-opinion voice; rewrite to flags-not-opinions and compress.
9. **Submit the bundle.** `engagement-context.md`, `document-inventory.md`, `clause-scan.md`, `redline-list.md`, `summary.md`, `routing.md`, and the three-page rendered PDF.

A learner implementation is ready to send to counsel when the clause scan has no blank cells and no "varies", every silent row is either redlined or explicitly accepted, the redline list has 1-6 candidates each with four fields and engagement-tied reasoning, the routing paragraph names specialised counsel and a target signing date, the three-page fit holds, and no unresolved research-gap markers remain.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **Engagement context is one paragraph with four named elements.** Sector, charter, data classes, vendor tier. If the paragraph is three generic sentences about the client, the scan below has no scope and cannot be graded.
2. **Vendor is named at tier level.** "Anthropic" fails; "Anthropic Claude Enterprise with ZDR on, EU region" passes. The tier determines what documents are in scope; without it the five-document inventory is guessing.
3. **All five documents inventoried.** MSA/order form status, DPA, enterprise privacy page, AUP, trust-center attestations list. Where a tier does not offer a document (e.g., Claude Pro does not have an enterprise DPA), the absence is explicitly noted.
4. **Each document carries a canonical URL** at the vendor's domain (not a third-party summary blog). A pack that cites paraphrases will not survive the vendor updating their site.
5. **The clause scan is 10 rows.** Seven classical plus three AI-specific. Fewer than 10 rows is a scan that skipped clauses and will fail at week six.
6. **Every clause-scan row has three filled fields.** Cell value, citation, one-line summary. Blank cells fail; "see note" without a note fails.
7. **Every "silent" or "see note" row is either redlined or explicitly accepted.** "Acceptable silent for this engagement because [reason]" passes; silent with no disposition fails.
8. **Trust-center attestation row names scope-of-report.** "SOC 2 Type 2" fails; "SOC 2 Type 2 covering Product X, period Y-Z, control objectives include ..." passes.
9. **AUP is read against the engagement's planned uses.** The AUP row is not a cover-page restatement; the row names whether the engagement's specific use cases are permitted under the AUP's restricted-use clauses.
10. **Redline list has one to six candidates.** Zero is possible on a mature vendor-and-tier combination; the pack must state so. More than six signals wrong tier or preference-redlining.
11. **Every redline has four fields.** Clause, proposed change, reason, routing. "We should negotiate retention" fails; "DPA retention section; move ZDR from admin console to order form; reason X; counsel Y opines; approver Z signs" passes.
12. **Every redline reason ties back to the engagement context.** "Standard GDPR concern" fails; "DPC is lead supervisory authority; firm's processor posture for the engagement's EEA data" passes.
13. **Routing names a specific human per lane** (consultant, counsel, procurement, signatory). Named role is acceptable where the human has not yet been assigned, but blank fails.
14. **Posture summary reads in 90 seconds.** Vendor + tier + posture + headline risk + routing + date. A summary that opens with "This document summarises our review of..." has wasted the first 20 seconds.
15. **Pack fits on three pages.** Page one: context + summary + document inventory. Page two: the 10-row clause scan. Page three: the redline list + routing paragraph. Overrun to four pages signals the pack has drifted into legal-opinion voice and needs a trim.
16. **No unresolved `<!-- research-gap: ... -->` HTML-comment markers.** Any marker in the pack blocks the pack from being sent to counsel.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 20+/30 with no zero in dimensions 1, 4, 7, 9, or 13.

| # | Dimension | 0 = absent | 1 = shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Engagement context specificity** | "A client in insurance" | Sector + charter named | Sector, charter, data classes, vendor tier all named; regulatory interactions named |
| 2 | **Vendor named at tier level** | "Anthropic" / "ChatGPT" | Vendor + tier | Vendor + tier + residency + SSO + logging target all named |
| 3 | **Document inventory completeness** | Fewer than three documents | Five documents but no URLs | All five with canonical URLs and version/last-updated |
| 4 | **Clause-scan completeness** | Fewer than 10 rows | 10 rows but blank or "varies" cells | 10 rows, every cell filled, no "varies" |
| 5 | **Citation quality** | Marketing copy paraphrased | DPA cited by document only | DPA cited by document + section, enterprise privacy citing specific commitment, AUP citing specific restricted-use section |
| 6 | **"Silent" rows disposed** | Silent-and-ignored | Silent-and-noted-but-not-redlined | Every silent row is redlined or explicitly accepted with a reason |
| 7 | **Attestation scope read** | "SOC 2 Type 2" bullet | Attestation listed with report dates | Attestation listed with report dates AND scope-of-report confirmed for the specific product/tier in use |
| 8 | **AUP read against use cases** | AUP mentioned but not applied | AUP flagged but no engagement-use matching | AUP clauses matched to the engagement's specific planned uses; any conflicts flagged |
| 9 | **Redline list within ceiling** | More than six redlines or no redlines without justification | Six redlines but mix of engagement risks and preferences | 1-6 redlines, each tied to an engagement risk; or zero with explicit justification |
| 10 | **Redline four-field completeness** | Clause only | Clause + reason | Clause + proposed change + reason + routing all filled |
| 11 | **Routing names humans** | Function titles only | Roles named | Specific named humans per lane (firm counsel, firm procurement, firm principal, client privacy officer, signatory) |
| 12 | **Posture summary 90-second read** | More than four sentences | Three sentences but opens with "This document..." | Two-to-three sentences; vendor + tier + posture + headline redlines + dates |
| 13 | **Advisor voice held** | Legal-opinion statements ("this is enforceable") | Mixed voice | Flags-not-opinions throughout; counsel's role made explicit |
| 14 | **Three-page fit** | Over five pages | Four pages | Three pages |
| 15 | **No unresolved research markers** | Multiple markers | One marker | Zero markers at submission |

Score template:

```
Engagement context specificity       /2
Vendor named at tier level           /2
Document inventory completeness      /2
Clause-scan completeness             /2
Citation quality                     /2
"Silent" rows disposed               /2
Attestation scope read               /2
AUP read against use cases           /2
Redline list within ceiling          /2
Redline four-field completeness      /2
Routing names humans                 /2
Posture summary 90-second read       /2
Advisor voice held                   /2
Three-page fit                       /2
No unresolved research markers       /2
                                    ────
Total                               /30
```

---

## 5. Common mistakes

- **Opining in advisor voice.** The pack is a flag list, not a legal opinion. "The clause is enforceable under GDPR" fails; "the clause is silent on retention; counsel is asked to opine on whether the silence is acceptable" passes. The learner is not qualified to opine on enforceability and the pack is cheaper and more useful when it does not try to.
- **Citing marketing copy as if it were a DPA commitment.** The enterprise privacy page is an orientation layer and will cite what the vendor *does*; the DPA is the signed commitment. A pack whose rows cite only the privacy page will be re-read when the vendor updates the page. Every commitment lands in the DPA (or the order-form annex); the pack cites accordingly.
- **Treating "silent" as "fine".** A silent clause is a redline candidate by default. If the learner has read the clause and genuinely believes silent is acceptable for this engagement, the pack documents the reasoning; it does not leave the row unaddressed.
- **Over-redlining.** More than six redlines signals either preference-redlining (the consultant wants a lower retention window because he prefers the posture, not because the engagement risk requires it) or wrong-tier selection (Claude Pro has no DPA; redlining the absence is a tier change, not a line-by-line edit). The ceiling catches both pathologies.
- **"SOC 2 Type 2" as a one-word cell value.** Trust-center attestations are scoped. A SOC 2 Type 2 report covers specific products for specific periods against specific control objectives. The row records the scope-of-report in the one-line summary, not just the fact of the attestation.
- **Skipping the AUP.** AUPs carry restricted-use clauses that can prevent an intended engagement use (for example, the engagement wants to use the vendor on political-campaign analysis and the AUP excludes campaigning without disclosure). Reading the AUP against the engagement's planned uses catches these conflicts in week one, not week six.
- **Routing to "counsel" without naming a specialisation.** GDPR, commercial, IP, and sector-specific counsel are different humans. The pack names the specialisation so procurement can route the right redline to the right specialist.
- **Pack sized at five or six pages.** The three-page constraint is binding. A five-page pack has drifted into legal-opinion voice or is re-explaining the DPA to a reader who already has it. The rewrite step cuts to three.
- **Pack ships with unresolved `<!-- research-gap: ... -->` HTML-comment markers.** The marker is a gate, not a label. A pack sent to counsel with unresolved markers forces counsel to re-do the diligence the consultant was asked to do. Resolve or escalate before sending.
- **Reusing the pack across tiers.** Claude Enterprise, Claude for Work, and Claude.ai Pro have materially different DPA postures. A pack read against Claude Enterprise does not transfer to Claude Pro by implication; the learner re-reads for each tier actually in play.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0).** The vendor-reading discipline instantiates `GOVERN-6.1` (policies and practices related to third-party entities and supply chain), `GOVERN-6.2` (contingency processes for failures in third-party systems), and `MAP-4.1` (approaches to mapping AI risks arising from third-party actors). <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** The clause-scan's AI-specific rows (training-on-data, output IP, use-case restrictions) map to OWASP ML Top 10 threats around training-data integrity and model-output trustworthiness; the DPA read is one of the earliest places those threats are made contractual. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Vendor posture on abuse monitoring and safety classifiers (clause-scan row 8) reads against the ATLAS tactic and technique taxonomy for how adversaries exploit AI-system components; redline 3's scope-of-"improvement" annex is tightened by reading the AUP against ATLAS's documented techniques. <https://atlas.mitre.org/>

Vendor documentation referenced in the worked example (Anthropic Claude Enterprise):

- Anthropic Commercial Terms (DPA attached): <https://www.anthropic.com/legal/commercial-terms>
- Anthropic Privacy Policy and enterprise privacy information: <https://www.anthropic.com/legal/privacy>
- Anthropic Acceptable Use Policy: <https://www.anthropic.com/legal/aup>
- Anthropic Trust Center (SOC 2 Type 2, ISO/IEC 27001, sub-processor list): <https://trust.anthropic.com/>

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- A specific engagement with a named sector, named charter, and explicitly scoped data classes.
- The specific vendor and tier the engagement is planning to use, with the firm's MSA status.
- The current version strings and last-updated dates on the five documents at the learner's reading date.
- The named counsel, procurement counterpart, and signatory at the firm and (where applicable) at the client.

Chapter cross-references (from the learning repo):

- [`mod-108/01`](../../../../ai-augmented-consultant-learning/lessons/mod-108-client-side-ai-policy-and-vendor-selection/01-vendor-contracts-and-the-dpa-read.md) — the five-document inventory, the seven classical and three AI-specific clauses, and the redline-and-routing discipline this exercise instantiates.
- [`mod-108/02`](../../../../ai-augmented-consultant-learning/lessons/mod-108-client-side-ai-policy-and-vendor-selection/02-engagement-time-tool-selection.md) — the tier taxonomy this pack's tier-naming draws on; the downstream Exercise 02 consumes this pack's posture summary.
- [`mod-106/05`](../../../../ai-augmented-consultant-learning/lessons/mod-106-ai-augmented-deliverable-craft/05-deliverable-provenance-and-the-reviewer-of-record.md) — the provenance-footer shape used in the pack footer.
