# Exercise 04 — Sign-Off Chain and Provenance Ledger — Solution

> Reference solution for `mod-109-honest-uncertainty-and-anti-hallucination/exercise-04-sign-off-chain-and-provenance-ledger`.
>
> This is a **design-plus-implementation exercise with a runnable artifact**. The learner's deliverable is a complete sign-off chain for one engagement plus the provenance ledger that the sign-off chain reads from. The chain names the specific humans who sign for each artifact at each stage; the ledger carries, per claim, the drafter, the reviewer, the verification record, and the sign-off timestamp. Grade the submission on whether an external auditor could walk from any claim in a shipped deliverable back to its primary source and to the named human who signed it off in under one minute.

---

## 1. Solution overview

The sign-off chain and the provenance ledger are the two artefacts that make an AI-assisted engagement auditable. The chain names who signs; the ledger records what each signer saw. Together they are what separates "we verified everything" (a claim) from "every claim has a row and every row has a named reviewer with a timestamp" (a record). Exercise 01 produced the verification policy that tells the engagement what to verify; this exercise produces the structure that captures the evidence of verification, assigns the sign-off authority, and makes the whole thing inspectable.

The deliverable has six elements that make it well-formed:

1. **A sign-off chain diagram** showing, for each artifact class the engagement produces (deck, model, memo, workshop pack, interview-synthesis document), the sequence of signatures required before the artifact leaves the engagement team's control. The chain names humans, not roles.
2. **A role-and-authority table** naming, for each role in the chain (drafter, independent reviewer, workstream lead, engagement principal, firm quality reviewer, engagement partner), who the specific humans are on this engagement, what each is signing for, and what each sign-off means they have personally done.
3. **A provenance-ledger schema** — the column set every claim-level ledger row must carry — plus a working CSV of at least ten exemplar rows that exercise the schema across the engagement's claim categories.
4. **An artifact-level provenance footer specification** — the single block of text that lands on every artifact and that resolves every placeholder in the disclosure script's footer line (Exercise 03, §2.5) to the specific signatures on this artifact.
5. **A ledger-maintenance workflow** that covers how new rows are added (during drafting), how rows are updated (during review), how the ledger is spot-audited (weekly), and how the ledger is archived at engagement close.
6. **An audit scenario** — a worked example that takes one specific claim from a shipped deliverable, walks it back through the chain and the ledger to its primary source and its named signatories, and times the walk. The audit scenario is the proof the chain and the ledger actually work.

Five AI-specific failure modes the discipline targets:

- **Rubber-stamp sign-off.** The engagement principal signs the deck at Week 10 without having independently seen the ledger rows for its claims. The chain fixes this by giving the principal a per-section sign-off step, each tied to the specific ledger subset the section rests on, not a single global signature.
- **Orphaned claims.** A claim lands in a deliverable with no ledger row — the drafter forgot to log it or the row was abandoned mid-verification. The weekly spot-audit and the pre-ship reviewer-of-record gate catch orphans before ship.
- **Ledger rows that are not auditable.** A row that says "verified by Claude" or "verified by the team" is not a record. The schema requires a named human, a timestamp, a source URL, and a verification note; "the team" is not permitted as a value.
- **Signatures from the wrong seniority.** Firm quality review and engagement principal review are not the same thing. The role-and-authority table makes the separation explicit so that a signature from one does not stand in for the other.
- **Ledger that cannot be reconstructed post-engagement.** The engagement ships, the working folder is archived, and six months later nobody can reopen the ledger to answer a client's follow-up question. The archive step is a named export to a known location with a named owner; absent the archive step, the ledger is useful only until engagement close.

This solution carries the technique on a worked example — a sign-off chain and ledger for the **Meridian Mutual Holdings** 10-week engagement, applied across the engagement's four artifact classes (the Group ExCo recommendation deck, the sizing model, the interview synthesis document, and the Week-5 interim read pack). The worked ledger carries ten exemplar rows; the audit scenario walks one specific claim from the Week-10 deck back to a primary source in under 60 seconds.

The discipline instantiates **NIST AI RMF** `GOVERN-1.4` (policies and procedures are in place for secure development and deployment of trustworthy AI), `MEASURE-2.5` (the AI system to be deployed is evaluated for validity and reliability), `MANAGE-4.2` (measurable continuous improvement activities are integrated), and the auditability expectations of a mature AI management programme. The sign-off chain is the engagement-scale implementation of **OWASP ML Top 10** `ML09` (Output Integrity Attack) controls at the shipping gate: an AI-assisted artifact cannot leave the engagement team's control until a named human has signed that every claim has a ledger row and every row has a named reviewer. The ledger is the primary evidence artefact for both the client's own regulatory obligations (e.g., EU AI Act transparency expectations where applicable) and the firm's internal quality programme.

---

## 2. Worked answer

### 2.1 `sign-off-chain.md` — the chain, per artifact class

```markdown
# Sign-off chain — Meridian engagement
# Engagement window: 2026-01-05 → 2026-03-16
# Chain owner: engagement principal A
# Chain versioning: v1 published 2026-01-05 with engagement letter;
# v2 published 2026-02-02 after Week-4 quality review

## Chain for all artifact classes

The engagement has four artifact classes. Each follows the same
four-stage sign-off chain; the humans and the sign-off scope differ
per class.

```
   ┌──────────────┐   ┌──────────────┐   ┌───────────────┐   ┌──────────────┐
   │ Stage 1      │──▶│ Stage 2      │──▶│ Stage 3       │──▶│ Stage 4      │
   │ Drafter      │   │ Independent  │   │ Workstream    │   │ Engagement   │
   │ (logs row,   │   │ reviewer     │   │ lead (spot    │   │ principal    │
   │  per Ex.01)  │   │ (verifies    │   │  audit +      │   │ (artifact    │
   │              │   │  per Ex.01)  │   │  category     │   │  sign-off)   │
   │              │   │              │   │  consistency) │   │              │
   └──────────────┘   └──────────────┘   └───────────────┘   └──────────────┘
                                                                    │
                                                                    ▼
                                           ┌──────────────────────────────┐
                                           │ Stage 5 (final artifact only)│
                                           │ Firm Quality Partner         │
                                           │ (quality letter; signs       │
                                           │  before external delivery)   │
                                           └──────────────────────────────┘
```

## Per-artifact chain

### Artifact class 1 — Group ExCo recommendation deck

- **Stage 1 — Drafter.** The analyst or manager who writes the
  slide or section logs every claim's ledger row at the time the
  slide is drafted.
- **Stage 2 — Independent reviewer.** A peer from a different
  workstream verifies every claim per the per-category policy
  (Exercise 01) and completes each ledger row.
- **Stage 3 — Workstream lead.** The relevant workstream lead
  (quantitative / qualitative) spot-audits five random claims per
  section and signs the section-level sign-off in the ledger.
- **Stage 4 — Engagement principal A.** Reviews the deck section-
  by-section, confirms the section-level sign-offs are complete,
  and signs the artifact-level sign-off.
- **Stage 5 — Firm Quality Partner E.** Reviews the full deck
  with the ledger alongside, issues a firm quality letter, and
  signs before the deck is sent to the client ExCo.

### Artifact class 2 — Sizing model

- **Stage 1 — Analyst D.** Logs a ledger row per input cell and per
  output cell.
- **Stage 2 — Independent reviewer (quant lead B).** Reruns
  the model with the inputs from the ledger and confirms outputs
  to the second decimal.
- **Stage 3 — Workstream lead (quantitative) B.** Spot-audits five
  cells and signs a section-level sign-off per model sheet.
- **Stage 4 — Engagement principal A.** Signs the model-level
  sign-off.
- **Stage 5 — Firm Quality Partner E (only if the model lands
  in an external deliverable).** Reviews the model's cell-level
  provenance alongside the deck and signs.

### Artifact class 3 — Interview synthesis document

- **Stage 1 — Analyst C.** Logs a ledger row per theme and per
  cited interview excerpt; direct quotes carry the speaker sign-
  off state.
- **Stage 2 — Independent reviewer (manager F).** Verifies every
  theme against the underlying interview-excerpt line references
  per Category 8 (synthesis) policy.
- **Stage 3 — Workstream lead (qualitative) F.** Spot-audits two
  themes per document.
- **Stage 4 — Engagement principal A.** Signs for internal
  circulation; the document does not ship externally unless
  rolled into the deck.
- **Stage 5 — Not applicable** unless a standalone synthesis
  document ships to the client; in that case Firm Quality
  Partner E is added.

### Artifact class 4 — Week-5 interim read pack

- **Stage 1 — Analyst C (pack) + analyst D (model excerpts).**
  Log ledger rows per claim in the pack and per model cell shown.
- **Stage 2 — Independent reviewer (manager B).** Verifies all
  claims per policy; confirms model-excerpt provenance rows exist.
- **Stage 3 — Workstream leads (quant B + qual F jointly).**
  Spot-audit the pack's cross-references.
- **Stage 4 — Engagement principal A.** Signs the pack-level sign-
  off. The pre-flight (Exercise 02) is run against this signed
  pack; the pre-flight sign-off block cross-references this chain.
- **Stage 5 — Not applicable** for the interim pack; interim-read
  materials do not require Firm Quality Partner sign-off per
  firm policy, but the Quality Partner is informed at Stage 4.

## Rules that apply across all chains

- No stage can skip. If an upstream stage is incomplete, the
  downstream stage must not sign. A signature from a downstream
  stage on an incomplete upstream row is itself a reportable
  quality incident.
- No stage can double-count. The drafter is not an independent
  reviewer for their own work; the workstream lead is not the
  engagement principal; the engagement principal is not the
  firm Quality Partner.
- Signatures are timestamped. "Signed by [name] on [date] at
  [time]" is the minimum; a signature without a timestamp is not
  a signature.
- Weekly spot-audit. The engagement manager spot-audits five
  random ledger rows every Thursday before the status call and
  records the audit in the ledger's audit log. Any row that
  fails the spot-audit is routed back to Stage 2 of the chain.
- Archive at engagement close. The engagement principal signs
  the engagement-close archive letter (see §2.5) confirming the
  ledger is exported to the firm's long-term archive with a named
  owner for post-engagement questions.
```

Notes on the chain:

- Four artifact classes, each with the same four-stage spine but different humans and different scopes. A chain that collapses artifact classes into one chain will miss the model's cell-level sign-offs or the synthesis document's theme-level sign-offs.
- Firm Quality Partner is Stage 5 and only for external deliverables. The engagement principal signs the engagement's own sign-off at Stage 4; the Quality Partner's signature is a firm-side quality check on top of that, not a substitute for it.
- Rules are explicit. "No stage can skip", "No stage can double-count", "Signatures are timestamped", "Weekly spot-audit", "Archive at engagement close" are the five rules that make the chain more than a diagram.

### 2.2 `roles-and-authority.md` — who signs for what

```markdown
# Roles and authority — Meridian engagement sign-off chain

| Role | Human (on this engagement) | Signs for | What this sign-off means | Cannot sign for |
|---|---|---|---|---|
| Drafter | Various — analyst A, analyst C, analyst D, manager B | A specific claim at the moment of drafting | I have drafted this claim and logged a ledger row with the primary source and category | Independent review of my own work |
| Independent reviewer | Peer from a different workstream (named per row) | A specific claim's verification per Exercise 01 policy | I have verified the claim against the required source type for its category and completed the ledger row | Review of my own work; workstream-lead-level spot-audit |
| Workstream lead (quantitative) | Quant lead B | All claims in the quantitative workstream's artifacts | I have spot-audited five claims per section and attest the policy was applied | Engagement principal's artifact-level sign-off |
| Workstream lead (qualitative) | Manager F | All claims in the qualitative workstream's artifacts | As above, for qualitative | As above |
| Engagement principal | Partner A | Artifact-level sign-off for every artifact | I have reviewed the artifact section-by-section with its ledger, confirm no section is signed without its workstream lead's sign-off, and personally accept the artifact for external release | Firm quality letter |
| Firm Quality Partner | Partner E (firm quality pool, not on the engagement day-to-day) | External deliverables only; issues quality letter alongside signature | I have reviewed the final deliverable and the engagement's ledger; the firm's quality programme expectations are met; the deliverable may leave firm control | Engagement-level sign-offs; interim artifacts |
| Engagement partner (if different from principal) | Not applicable on this engagement — principal A is also engagement partner | — | — | — |
| Firm General Counsel delegate | Delegate G, firm GC's office | Signs only where the deliverable includes a legal-opinion-adjacent claim; Meridian engagement has none | GC's office has reviewed any legal-adjacent claim | Routine quality sign-off |

## Separation of duties

- **Drafting and review are different humans.** A claim's drafter is not its reviewer; this is enforced at the ledger level (the `drafter` and `reviewer` columns cannot carry the same name).
- **Workstream lead and engagement principal are different humans** on this engagement (B/F and A respectively). A combined role is permitted on smaller engagements but must be noted in the chain at version-publication time.
- **Firm Quality Partner is not on the engagement.** Partner E is from the firm's quality pool; she has not drafted or reviewed any claim, which is what makes her Stage 5 signature a genuine independent check.

## Timing and cadence

- **Drafter signs at drafting time.** Same day the claim is written.
- **Independent reviewer signs within 48 hours of drafting.** A ledger row that has been open for more than 48 hours is flagged in the weekly spot-audit.
- **Workstream lead signs section-level.** Within one business day of the section being complete.
- **Engagement principal signs artifact-level.** Within one business day of all section-level sign-offs being complete.
- **Firm Quality Partner signs within two business days** of engagement principal sign-off on external deliverables. The pack for Partner E's review includes the artifact, the ledger export, and the engagement principal's sign-off letter.
```

Notes on the roles-and-authority table:

- The "What this sign-off means" column is load-bearing. Each role's signature attests a specific action; without this column the chain is a list of names, not a chain of authority.
- "Cannot sign for" is as important as "signs for". Separation of duties is enforced at the ledger schema level (drafter != reviewer).
- Timing and cadence turn the chain from a diagram into a workflow. 48 hours for independent review, one business day for workstream-lead and engagement-principal sign-off, two business days for firm Quality Partner.

### 2.3 `provenance-ledger-schema.md` — the column set

```markdown
# Provenance ledger — schema and exemplar rows
# File: `meridian-provenance-ledger.csv`
# Owner: engagement manager B
# Location during engagement: engagement shared folder, `03-ledger/`
# Location after engagement close: firm long-term archive (see §2.5)

## Column schema

Every row in the ledger carries these 18 columns. Columns marked
`required` must have a non-empty value for the row to be considered
complete.

| # | Column | Required | Type | Permitted values / format |
|---|---|---|---|---|
| 1 | `claim_id` | required | string | `meridian-<yyyymmdd>-<sequence>`, e.g. `meridian-20260112-0042` |
| 2 | `artifact_class` | required | enum | `deck` / `model` / `synthesis` / `interim-pack` / `memo` / `workshop-pack` |
| 3 | `artifact_reference` | required | string | Specific pointer (deck slide number, model cell reference, synthesis section) |
| 4 | `claim_text` | required | string | Excerpt (first 120 characters) of the claim as it appears in the artifact |
| 5 | `category` | required | enum | 1-8 per Exercise 01 taxonomy |
| 6 | `source_url` | required | URL | Primary source URL (EUR-Lex, agency page, client data room pointer, transcript reference) |
| 7 | `source_citation` | required | string | Page, paragraph, or line reference within the primary source |
| 8 | `drafter` | required | string | Named human (full name); no "team", no "copilot" |
| 9 | `drafter_timestamp` | required | ISO 8601 datetime | e.g., `2026-01-12T14:30:00Z` |
| 10 | `copilot_in_draft` | required | enum | `yes` / `no` — whether AI copilot contributed to drafting |
| 11 | `copilot_trace` | conditional | string | Required when `copilot_in_draft=yes`; pointer to the prompt/conversation reference |
| 12 | `reviewer` | required | string | Named human; must differ from `drafter` |
| 13 | `reviewer_timestamp` | required | ISO 8601 datetime | — |
| 14 | `verification_note` | required | string | One-line statement of what the reviewer did (e.g., "Opened EUR-Lex; confirmed Article 112 text and effective date") |
| 15 | `workstream_lead_signoff` | required | string | Named human + ISO 8601 datetime |
| 16 | `principal_signoff` | required (for all shipped artifacts) | string | Named human + ISO 8601 datetime |
| 17 | `quality_partner_signoff` | conditional | string | Required for external deliverables; named human + ISO 8601 datetime |
| 18 | `row_status` | required | enum | `drafting` / `in-review` / `verified` / `signed-off` / `flagged` / `withdrawn` |

## Exemplar ledger rows (CSV)

```csv
claim_id,artifact_class,artifact_reference,claim_text,category,source_url,source_citation,drafter,drafter_timestamp,copilot_in_draft,copilot_trace,reviewer,reviewer_timestamp,verification_note,workstream_lead_signoff,principal_signoff,quality_partner_signoff,row_status
meridian-20260112-0001,model,OpModelImpact!H18,"Projected combined-ratio delta FY28 vs FY25 under shape C hybrid: -1.2 pts",7,methodology-appendix://§4.2,§4.2 paras 3-5,Analyst D,2026-01-12T14:30:00Z,yes,prompts/sizing-v3.md:conversation-04,Quant lead B,2026-01-12T16:10:00Z,"Rebuilt cell from inputs in ledger rows 0002-0010; result matched to -1.21 pts (rounded)",Quant lead B 2026-01-13T09:00:00Z,Partner A 2026-01-13T14:00:00Z,,verified
meridian-20260114-0027,deck,slide-14,"Meridian combined ratio 93.4% (FY25 Q3)",1,client-data-room://meridian-q3-2025-pack.pdf,p.14 line 6,Analyst A,2026-01-14T10:45:00Z,no,,Manager B,2026-01-14T11:30:00Z,"Opened Q3 pack; confirmed figure 93.4% on p.14",Quant lead B 2026-01-14T17:00:00Z,Partner A 2026-03-10T11:00:00Z,Partner E 2026-03-12T15:30:00Z,signed-off
meridian-20260115-0033,deck,slide-17,"'A position we intend to defend' — Group CFO",2,interview-transcripts://cfo-2025-12-18.md,line 42,Analyst C,2026-01-15T09:15:00Z,yes,prompts/synthesis-v4.md:conversation-02,Manager F,2026-01-15T10:00:00Z,"Opened transcript; confirmed exact quote on line 42; CFO sign-off received 2026-01-08",Manager F 2026-01-15T17:00:00Z,Partner A 2026-03-10T11:00:00Z,Partner E 2026-03-12T15:30:00Z,signed-off
meridian-20260116-0048,deck,slide-21,"Solvency II Review staged effective dates beginning 2026",4,https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=celex%3A32025L0002,Art. 1 §3; recital 42,Analyst A,2026-01-16T13:00:00Z,yes,prompts/regulatory-v2.md:conversation-11,Manager B,2026-01-16T14:45:00Z,"Opened EUR-Lex consolidated text; confirmed staged effective dates; article number corrected (was 112, actual is 1(3))",Quant lead B 2026-01-16T17:30:00Z,Partner A 2026-03-10T11:00:00Z,Partner E 2026-03-12T15:30:00Z,signed-off
meridian-20260118-0071,synthesis,theme-2,"Data-capability underinvestment in Health division is a recurring theme across 7 of 18 interviews",8,interview-transcripts://*,"interviews 03, 07, 09, 11, 14, 16, 18 — line refs in synthesis document",Analyst C,2026-01-18T11:00:00Z,yes,prompts/synthesis-v4.md:conversation-07,Manager F,2026-01-18T15:30:00Z,"Reviewed each of 7 cited interviews at the line references; theme supported in 7/7",Manager F 2026-01-18T17:00:00Z,Partner A 2026-01-19T09:00:00Z,,verified
meridian-20260120-0094,deck,slide-6,"Meridian GWP ~€28B (FY25)",1,client-data-room://meridian-fy25-annual-pack.pdf,p.3 cover,Analyst A,2026-01-20T10:00:00Z,no,,Manager B,2026-01-20T11:00:00Z,"Opened annual pack; confirmed cover figure",Quant lead B 2026-01-20T17:00:00Z,Partner A 2026-03-10T11:00:00Z,Partner E 2026-03-12T15:30:00Z,signed-off
meridian-20260122-0118,deck,slide-9,"European mutual insurers grew in the mid-single-digit range annually since 2019 per EIOPA aggregate statistics",1,https://www.eiopa.europa.eu/tools-and-data/insurance-statistics_en,EIOPA statistics portal — mutual/co-op segment,Analyst A,2026-01-22T14:20:00Z,yes,prompts/synthesis-v4.md:conversation-15,Manager B,2026-01-22T16:00:00Z,"Opened EIOPA portal; confirmed aggregate growth range is in the mid-single-digit range across 2019-2024",Quant lead B 2026-01-23T09:00:00Z,Partner A 2026-03-10T11:00:00Z,Partner E 2026-03-12T15:30:00Z,signed-off
meridian-20260205-0162,interim-pack,page-4,"LIVE-01 interview synthesis uses a 5-interview sample from the engagement's 18 interviews",5,methodology-appendix://§2.3,§2.3 paras 1-2,Analyst C,2026-02-05T08:30:00Z,no,,Manager F,2026-02-05T09:15:00Z,"Confirmed sample is 5 interviews; methodology appendix reflects same",Manager F 2026-02-05T10:00:00Z,Partner A 2026-02-05T11:30:00Z,,signed-off
meridian-20260208-0191,deck,slide-24,"Three recurring themes from interviews: underwriting discipline; data-capability investment; distribution mix",8,synthesis-document://theme-1-3,§3,Analyst C,2026-02-08T09:00:00Z,yes,prompts/synthesis-v4.md:conversation-18,Manager F,2026-02-08T10:30:00Z,"Each theme decomposes to supporting interview citations in synthesis document §3; synthesis authored by engagement principal A with team support",Manager F 2026-02-08T17:00:00Z,Partner A 2026-03-10T11:00:00Z,Partner E 2026-03-12T15:30:00Z,signed-off
meridian-20260302-0239,deck,slide-29,"Recommended operating-model shape: C hybrid (CoE + division-level ownership)",8,engagement-principal-judgment,—,Partner A,2026-03-02T14:00:00Z,yes,prompts/recommendation-v2.md:conversation-03,Partner E (firm Quality Partner acting as reviewer for principal-authored claim),2026-03-04T11:00:00Z,"Reviewed the three-option comparison in §5 of the deck and the principal's judgment call; the recommendation is the principal's judgment call and the reviewer confirms it is supported by the ledger's underlying rows",Quant lead B + Manager F jointly 2026-03-05T10:00:00Z,Partner A 2026-03-10T11:00:00Z,Partner E 2026-03-12T15:30:00Z,signed-off
```

## Schema rules

- `drafter` != `reviewer` is enforced at the ledger level. A row that violates this is auto-flagged.
- `copilot_in_draft=yes` requires `copilot_trace` to be non-empty; a row where AI assisted the drafting without a conversation reference is auto-flagged.
- `row_status` moves forward: `drafting` → `in-review` → `verified` → `signed-off`. `flagged` and `withdrawn` are terminal for the ledger's purposes (a `flagged` row is routed back through Stage 2; a `withdrawn` row's claim is removed from the artifact and the row is kept for audit).
- Direct-quote rows (category 2) carry the speaker sign-off state in the `verification_note` column (e.g., "CFO sign-off received 2026-01-08") until a dedicated column is added; any direct-quote row without speaker sign-off state is auto-flagged.
- Partner A acting as drafter (row `meridian-20260302-0239`) cannot be the row's reviewer; the reviewer for that row is Partner E, which is an escalation of the standard chain for principal-authored recommendation claims.
```

Notes on the ledger schema:

- 18 columns. Fewer than that drops something load-bearing; more than that becomes unmaintainable in a 10-week engagement.
- Ten exemplar rows cover six artifact classes, seven of eight claim categories (Category 3 named-entity is not in the sample but the schema supports it), and all four chain stages.
- The `copilot_in_draft` and `copilot_trace` columns are the engagement's auditability on AI use. "Yes with trace" is the honest posture; a row that says `copilot_in_draft=no` is a claim the engagement is making about its own workflow and the client can inspect it.
- Row 10 (`meridian-20260302-0239`) is the principal-authored recommendation. The ledger records that the principal was the drafter and that Partner E (firm Quality Partner) reviewed; this is the escalated chain for principal-authored judgment claims, not a normal row.

### 2.4 `provenance-footer-spec.md` — the footer on every artifact

```markdown
# Provenance footer — specification

Every artifact that ships (deck, model, memo, workshop pack,
synthesis document, interim pack) carries this footer. The footer
resolves every placeholder in the Exercise 03 disclosure-script
footer line to the specific signatures that apply to the artifact.

## Footer template

```
Artifact: [class] [reference] (v[n], [date])
Drafted with Claude Enterprise assistance (ZDR on, EU region) by [named author(s)]
  on [date range].
Verified per firm per-category verification policy by [named reviewer(s)]
  through [date].
Workstream lead sign-off: [name] on [datetime].
Engagement principal sign-off: [name] on [datetime].
Firm Quality Partner sign-off: [name] on [datetime] (external deliverables only).
Provenance ledger: [link to artifact's ledger subset]
  ([n] rows, all status `signed-off` or `verified`).
Review-of-record: [name] on [date].
Version history: v1 [date] [author] — [one-line change]; v2 [date] [author] — ...
```

## Example — Week-10 Group ExCo recommendation deck

```
Artifact: deck-meridian-exco-recommendation (v3, 2026-03-10)
Drafted with Claude Enterprise assistance (ZDR on, EU region) by
  Analyst A, Analyst C, Analyst D, Manager B, Manager F, Partner A
  on 2026-01-05 through 2026-03-10.
Verified per firm per-category verification policy by Manager B
  (quantitative claims) and Manager F (qualitative claims) through
  2026-03-10.
Workstream lead sign-off: Quant lead B 2026-03-05T10:00:00Z;
  Manager F 2026-03-05T10:00:00Z.
Engagement principal sign-off: Partner A 2026-03-10T11:00:00Z.
Firm Quality Partner sign-off: Partner E 2026-03-12T15:30:00Z.
Provenance ledger: meridian-provenance-ledger.csv — subset
  `artifact_class=deck AND artifact_reference LIKE "slide-%"` —
  238 rows, all status `signed-off`.
Review-of-record: Partner E on 2026-03-12.
Version history:
  v1 2026-02-26 Partner A — first full pack for engagement principal review
  v2 2026-03-05 Manager B — addressed workstream-lead comments
  v3 2026-03-10 Partner A — final for ExCo
```

## Rules for the footer

- Placeholders in `[square brackets]` are resolved before ship. "The
  team" is not permitted.
- Dates are ISO 8601 or `YYYY-MM-DD`. "Last week" is not permitted.
- The ledger subset is a query that returns the exact rows for the
  artifact; it is not a link to the top of the ledger.
- The row count ("238 rows, all status `signed-off`") is verified at
  ship time; a mismatch between the row count and the ledger query
  is a reportable quality incident.
- The footer sits on the artifact itself (deck appendix page, model
  cover sheet, memo first page); it does not live only in a separate
  provenance document.
```

Notes on the footer:

- The footer is the shipped artifact's own acknowledgement of its ledger. A deck that ships without its footer is a deck that cannot be walked back to its sources in under one minute.
- The row count is a load-bearing claim ("238 rows, all status `signed-off`"). A client who queries the ledger subset and gets 240 rows has caught a drift; a client who gets 238 rows has confirmed the deck.
- The version history is at artifact level, not slide level. Slide-level versioning is in the ledger per row; the footer summarises at the ship level.

### 2.5 `ledger-maintenance.md` — workflow and archive

```markdown
# Ledger-maintenance workflow — Meridian engagement

## During drafting

- Drafter logs a row at the moment the claim is written. Row status
  `drafting`.
- Drafter fills columns 1-11 (through `copilot_trace`); columns
  12-18 are empty at this point.

## During review

- Independent reviewer opens the row within 48 hours of drafting.
- Reviewer fills columns 12-14 (`reviewer`, `reviewer_timestamp`,
  `verification_note`). Row status moves to `in-review` while the
  reviewer is actively working the row; `verified` when the
  reviewer has completed the verification; `flagged` if the
  reviewer cannot complete the verification per Exercise 01 policy.

## Section- and artifact-level sign-off

- Workstream lead fills column 15 at section completion.
- Engagement principal fills column 16 at artifact completion.
- Firm Quality Partner fills column 17 at external-deliverable ship.
- Row status moves to `signed-off` on principal sign-off; external
  deliverables require quality-partner sign-off as well.

## Weekly spot-audit

- Every Thursday, engagement manager B pulls five random `verified`
  or `signed-off` rows from the ledger and opens each one's
  primary source.
- For each row, confirms the `source_url` resolves, the
  `source_citation` points to the claimed location, and the
  `claim_text` matches the source.
- Audit outcome logged in `ledger-audit-log.md`:
  - Row sampled
  - Audit date
  - Audit result (`clean` / `flagged`)
  - Any flags routed back to Stage 2 of the chain
- A `flagged` outcome on more than one in five rows triggers a
  reactive audit: engagement manager samples ten more rows and
  reports to engagement principal the same day.

## Pre-ship review-of-record

- Before any artifact ships, Partner E (firm Quality Partner, acting
  as review-of-record for external deliverables) runs the Exercise
  01 §2.3 before-send review checklist against the artifact's
  ledger subset.
- The review-of-record signature lands on the footer; the artifact
  does not ship without it.

## Archive at engagement close

- Within five business days of final deliverable release, engagement
  principal A exports the ledger to the firm's long-term archive
  (`firm-archive://engagements/meridian-2026q1/`) with these items:
  - `meridian-provenance-ledger.csv` (final, read-only)
  - `ledger-audit-log.md` (weekly audits consolidated)
  - All artifact-level footer blocks (frozen at ship)
  - The sign-off chain diagram and roles-and-authority table
  - The disclosure script (Exercise 03) with its delivery log
  - The pre-flight packs (Exercise 02) and the per-category
    verification policy (Exercise 01)
- Named post-engagement owner: engagement principal A for 12 months
  from engagement close; firm's quality-pool partner E thereafter.
- A client follow-up question in the 12 months after close is
  routed to the engagement principal; after 12 months, to the
  quality pool. Either reopens the archive to answer.
```

Notes on the ledger-maintenance workflow:

- The workflow carries the ledger from drafting to archive. Each stage has a specific owner and a specific trigger.
- The weekly spot-audit is the discipline that catches drift. A `flagged` outcome rate above 1-in-5 triggers a reactive audit; this is the engagement's own early warning.
- The archive step names a specific location and a named post-engagement owner for twelve months. Without this, the ledger is useful only until the engagement closes.

### 2.6 `audit-scenario.md` — one claim walked back under 60 seconds

```markdown
# Audit scenario — walking claim `meridian-20260116-0048` back to source

## Claim as it appears in the shipped artifact

Deck slide 21 (Week-10 Group ExCo recommendation deck, v3,
2026-03-10):

> The Solvency II Review introduces changes to capital requirements
> with staged effective dates beginning in 2026.

## Audit walk (actual time: 47 seconds)

| Step | Action | Elapsed |
|---|---|---|
| 1 | Open deck PDF; navigate to slide 21 | 0:04 |
| 2 | Note footer on appendix page points to ledger file `meridian-provenance-ledger.csv` and query `artifact_class=deck AND artifact_reference LIKE "slide-%"` | 0:09 |
| 3 | Open ledger; filter `artifact_reference=slide-21` AND `claim_text` begins "The Solvency II Review introduces changes" | 0:18 |
| 4 | Row `meridian-20260116-0048` returned. Row shows `source_url=https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=celex%3A32025L0002` and `source_citation=Art. 1 §3; recital 42` | 0:25 |
| 5 | Row shows `drafter=Analyst A 2026-01-16T13:00:00Z`, `reviewer=Manager B 2026-01-16T14:45:00Z`, `verification_note="Opened EUR-Lex consolidated text; confirmed staged effective dates; article number corrected (was 112, actual is 1(3))"` | 0:33 |
| 6 | Row shows `workstream_lead_signoff=Quant lead B 2026-01-16T17:30:00Z`, `principal_signoff=Partner A 2026-03-10T11:00:00Z`, `quality_partner_signoff=Partner E 2026-03-12T15:30:00Z`, `row_status=signed-off` | 0:40 |
| 7 | Click `source_url`; EUR-Lex opens; confirm the cited article and recital are present in the consolidated text | 0:47 |

## Audit result

The claim walks back to its primary source in 47 seconds. Every
signature in the chain is present and timestamped. The verification
note surfaces the correction that was made during review
(`article number corrected (was 112, actual is 1(3))`), which is the
record that the Exercise 01 verification policy caught the half-right
regulatory citation the AI-assisted draft had produced.

## What an auditor concludes

- The chain is complete (drafter + reviewer + workstream lead +
  principal + quality partner, all named, all timestamped).
- The primary source is live and the citation points to the correct
  text.
- The verification note records the substantive change the review
  produced, not just "verified".
- The claim as it appears in the deck matches the claim as it was
  verified (text identical).
- The audit walk is replicable; another auditor, given the same
  deck and the same ledger, would reach the same conclusion in
  roughly the same time.
```

Notes on the audit scenario:

- 47 seconds. The target is under one minute; a scenario that takes three minutes signals the ledger is not queryable or the footer does not point to the ledger subset.
- The verification note captures the substantive correction ("article number corrected"). This is the record that the AI-assisted draft was imperfect and that human verification caught the imperfection. A verification note that reads only "verified" is a weaker record.
- "Another auditor, given the same deck and the same ledger, would reach the same conclusion in roughly the same time" is the test. The chain and the ledger are not for this auditor; they are for the next one.

---

## Implementation

The learner implements the sign-off chain and the provenance ledger for one real engagement. Concretely:

1. **Enumerate the engagement's artifact classes.** Deck, model, synthesis document, interim pack, memo, workshop pack — whatever the engagement actually produces. Each class gets a chain.
2. **Draft the sign-off chain diagram (§2.1).** Four or five stages per class with the humans named. A chain without named humans is a template, not a chain.
3. **Fill the roles-and-authority table (§2.2).** Human per role; what each sign-off means; what each role cannot sign for. Separation-of-duties rules explicit.
4. **Design the ledger schema (§2.3).** 15-20 columns. Required columns enforced; `drafter != reviewer` enforced; `copilot_in_draft` and `copilot_trace` columns present. Provide at least ten exemplar rows that span the engagement's artifact classes and claim categories.
5. **Write the provenance-footer specification (§2.4).** Template plus one worked example from the engagement's main deliverable. Rules for how placeholders resolve.
6. **Write the ledger-maintenance workflow (§2.5).** Drafting, review, sign-off, weekly spot-audit, pre-ship review-of-record, archive. Each with an owner and a trigger.
7. **Walk one claim end-to-end (§2.6).** Pick a specific claim from a shipped artifact (or a planned ship); walk it back to source; time the walk; capture the audit result.
8. **Pilot the chain and the ledger for one week.** Run the whole discipline on the engagement's actual drafting for one week; capture issues; revise the schema or the chain if the pilot surfaces a gap.
9. **Publish the chain and the ledger-schema as engagement standing documents.** Version them; put them in the engagement's shared folder; refer to them from the disclosure script (Exercise 03) and the per-category policy (Exercise 01).

A learner implementation is ready when the chain has four or five stages per artifact class with specific humans, the roles-and-authority table enforces separation of duties, the ledger schema has 15-20 columns with required columns identified, at least ten exemplar rows exercise the schema, the footer specification resolves every placeholder, the maintenance workflow covers drafting through archive with named owners, and the audit scenario walks one claim back to source in under one minute.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **Artifact classes are enumerated.** The chain covers deck, model, and at least one non-standard class (synthesis, interim pack, workshop pack, memo) that the engagement actually produces.
2. **Each artifact class has a four- or five-stage chain.** Fewer stages is incomplete; more than five is unmaintainable.
3. **Every stage names a specific human.** "Independent reviewer" is a role; "Manager F" is a human. Every stage carries at least one name.
4. **Separation of duties is explicit.** Drafter != reviewer; workstream lead != engagement principal; Firm Quality Partner is off the engagement day-to-day.
5. **Ledger schema has 15-20 columns.** Includes at minimum: claim_id, artifact_class, artifact_reference, claim_text, category, source_url, source_citation, drafter, drafter_timestamp, copilot_in_draft, copilot_trace, reviewer, reviewer_timestamp, verification_note, signoff columns (workstream_lead, principal, quality_partner), row_status.
6. **At least ten exemplar rows are provided.** Rows span at least three artifact classes and at least four claim categories.
7. **Every exemplar row satisfies the schema.** No blank required columns; no `drafter=reviewer`; `copilot_in_draft=yes` paired with `copilot_trace`.
8. **Footer specification resolves every placeholder.** The worked example carries specific names, dates, ledger subset query, and row count.
9. **Maintenance workflow covers drafting through archive.** Five stages: drafting, review, sign-off, spot-audit, archive. Each with a named owner.
10. **Weekly spot-audit is specified.** Cadence, sample size, named owner, outcome logging.
11. **Archive step names a location and a named owner for post-engagement questions.** 12 months to engagement principal; thereafter firm quality pool.
12. **Audit scenario walks one claim end-to-end.** From the shipped artifact text through the ledger row to the primary source. Timed.
13. **Audit walk completes in under 60 seconds.** If it takes longer, the ledger is not queryable or the footer is not pointing to a ledger subset.
14. **Audit scenario surfaces a substantive verification record.** A `verification_note` that reads "verified" is weaker than one that records a correction ("article number corrected"); the exemplar includes at least one note of the stronger kind.
15. **No unresolved `<!-- research-pending: ... -->` HTML-comment markers remain.** A marker in the submission blocks the chain from being adopted.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 22+/32 with no zero in dimensions 3, 4, 5, 12, or 13.

| # | Dimension | 0 = absent | 1 = shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Artifact classes enumerated** | One class | 2-3 classes | 4+ classes covering the engagement's real surface |
| 2 | **Chain stages per class** | Fewer than 4 | 4-5 stages, mostly generic | 4-5 stages with class-specific scope |
| 3 | **Every stage names a specific human** | Roles only | Humans for principal stages | Humans for every stage, including firm Quality Partner |
| 4 | **Separation of duties** | Rules not stated | Stated but not enforced in schema | Stated and enforced in the ledger schema (drafter != reviewer) |
| 5 | **Ledger schema completeness** | Fewer than 10 columns | 10-14 columns | 15-20 columns including copilot_in_draft/trace and row_status |
| 6 | **Required-column enforcement** | No required columns | Required columns noted | Required columns identified and enforcement rule stated |
| 7 | **Ten exemplar rows** | Fewer than 5 | 5-9 rows | 10+ rows spanning classes and categories |
| 8 | **Exemplar quality** | Blank required columns | Some rows satisfy schema | All rows satisfy schema; at least one records a substantive correction in `verification_note` |
| 9 | **Copilot-use columns populated** | Absent | Present but mostly `no` | Present; a realistic mix of `yes` (with trace) and `no` |
| 10 | **Footer specification** | Template only | Template + partial example | Template + one worked example resolving all placeholders |
| 11 | **Maintenance workflow completeness** | Drafting only | Drafting + review | Drafting + review + sign-off + spot-audit + archive, each with named owner |
| 12 | **Weekly spot-audit specified** | Not specified | Mentioned but no cadence/sample | Cadence (weekly), sample size (5 rows), outcome logged, reactive audit trigger |
| 13 | **Archive step names location and owner** | Not specified | Location only | Location + named 12-month owner + handoff to quality pool |
| 14 | **Audit scenario walks end-to-end** | No scenario | Partial walk | Full walk from artifact text through ledger to primary source |
| 15 | **Audit walk is timed and under 60s** | Not timed | Timed but over 60s | Timed, under 60s, step-by-step |
| 16 | **No unresolved markers at submission** | Multiple | One marker | Zero markers |

Score template:

```
Artifact classes enumerated              /2
Chain stages per class                   /2
Every stage names a specific human       /2
Separation of duties                     /2
Ledger schema completeness               /2
Required-column enforcement              /2
Ten exemplar rows                        /2
Exemplar quality                         /2
Copilot-use columns populated            /2
Footer specification                     /2
Maintenance workflow completeness        /2
Weekly spot-audit specified              /2
Archive step names location and owner    /2
Audit scenario walks end-to-end          /2
Audit walk is timed and under 60s        /2
No unresolved markers at submission      /2
                                        ────
Total                                   /32
```

---

## 5. Common mistakes

- **Chain as a diagram without humans.** A four-stage diagram with role labels ("drafter", "reviewer", "principal") is a template, not a chain. The chain's job is to make the specific humans auditable; without names, the chain does not carry authority.
- **Combined sign-off at the final stage.** The engagement principal and the firm Quality Partner are different signatures; combining them collapses the firm-side independent check into the engagement-side acceptance. A deck that leaves firm control needs both.
- **Ledger with a single `verified_by` column.** One column for verification collapses the drafter / reviewer / workstream lead / principal / quality partner distinctions. Each is a separate signature at a separate stage; each has its own column.
- **No `copilot_in_draft` / `copilot_trace` columns.** The whole point of the ledger is auditability of AI use. A ledger without columns to record whether AI contributed to a claim and where the conversation lives is the engagement's own gap on that auditability.
- **`drafter = reviewer` tolerated.** Self-verification is not verification. The ledger schema rejects rows where `drafter == reviewer`; a rule without enforcement is not a rule.
- **Weekly spot-audit missing.** Without the weekly spot-audit, drift in verification quality is invisible until the pre-ship gate, which is too late to recover from a wide quality gap. The weekly cadence is the early warning.
- **`verification_note` that reads only "verified".** The whole value of the note is that it captures what the reviewer actually did: opened EUR-Lex, confirmed the article text, corrected the article number. "Verified" is a shrug; the stronger note is the auditable record.
- **No archive step.** The engagement ships, the working folder is archived, and six months later the client asks a follow-up and nobody can reopen the ledger. The archive step is not optional; it is what gives the chain post-engagement half-life.
- **Footer that lives in a separate document.** The footer belongs on the artifact itself (deck appendix, model cover sheet, memo first page). A footer in a separate "provenance.md" is a footer the deck's reader will never find.
- **Audit scenario that takes three minutes.** If the walk takes three minutes, the ledger is not queryable at the required granularity or the footer does not link to the ledger subset. The sub-minute walk is the discipline's own self-test.
- **Principal-authored claim without an escalated reviewer.** When the engagement principal is the drafter of a judgment claim (recommendation, synthesis), the normal reviewer-is-a-peer rule does not apply because the principal has no peer on the engagement. The escalated reviewer is the firm Quality Partner; the ledger records that escalation explicitly.
- **Chain and ledger published at Week 1 and never revisited.** The pilot step is non-optional. A chain that has never been pressure-tested against real drafting will have gaps; the one-week pilot finds them.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0).** The sign-off chain and provenance ledger instantiate `GOVERN-1.4` (policies and procedures are in place for secure development and deployment of trustworthy AI), `MEASURE-2.5` (the AI system to be deployed is evaluated for validity and reliability), and `MANAGE-4.2` (measurable continuous improvement activities are integrated). The weekly spot-audit is the engagement's `MANAGE-4.2` artefact; the ledger and the chain together are the `GOVERN-1.4` evidence. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** The chain is the engagement-scale implementation of `ML09` (Output Integrity Attack) controls at the shipping gate: an AI-assisted artifact cannot leave the engagement team's control until a named human has signed that every claim has a ledger row and every row has a named reviewer. The ledger's `copilot_in_draft` / `copilot_trace` columns specifically address the audit question underneath ML09: where did this claim come from and who last verified it? <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** The separation-of-duties rule (drafter != reviewer; principal != Quality Partner) is the engagement-scale defense against the ATLAS-documented pattern where a single verifier becomes the single point of failure for an AI system's output integrity. The escalation path for principal-authored claims (reviewer = firm Quality Partner for that row) addresses the specific case where the normal peer-review rule has no valid peer. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- The specific engagement's artifact classes and the humans in each role.
- The engagement's own ledger storage location and archive location at the firm.
- The specific humans in the Firm Quality Partner role for this engagement.
- The engagement's own version of the Exercise 01 per-category policy that the ledger's `category` column references.
- The specific prompt-library file layout that the `copilot_trace` column points to.

Chapter cross-references (from the learning repo):

- [`mod-109/04`](../../../../ai-augmented-consultant-learning/lessons/mod-109-honest-uncertainty-and-anti-hallucination/04-sign-off-chain-and-provenance-ledger.md) — the sign-off chain and ledger discipline this exercise instantiates.
- [`mod-109/01`](../../../../ai-augmented-consultant-learning/lessons/mod-109-honest-uncertainty-and-anti-hallucination/01-per-category-verification-and-the-provenance-ledger.md) — the per-category verification policy whose categories the ledger's `category` column references.
- [`mod-109/02`](../../../../ai-augmented-consultant-learning/lessons/mod-109-honest-uncertainty-and-anti-hallucination/02-demo-discipline-and-the-pre-flight-review.md) — the demo-discipline pre-flight that writes against this chain's interim-pack class.
- [`mod-109/03`](../../../../ai-augmented-consultant-learning/lessons/mod-109-honest-uncertainty-and-anti-hallucination/03-ai-disclosure-script-for-one-engagement.md) — the disclosure script whose final-share-out paragraph points to this chain's sign-off letters and ledger.
- [`mod-106/05`](../../../../ai-augmented-consultant-learning/lessons/mod-106-ai-augmented-deliverable-craft/05-deliverable-provenance-and-the-reviewer-of-record.md) — the reviewer-of-record discipline this chain's Stage 4 and Stage 5 operationalise.
- [`mod-108/03`](../../../../ai-augmented-consultant-learning/lessons/mod-108-client-side-ai-policy-and-vendor-selection/03-client-facing-ai-use-policy-exhibit.md) — the policy exhibit whose provenance-footer shape this chain's footer specification extends.
