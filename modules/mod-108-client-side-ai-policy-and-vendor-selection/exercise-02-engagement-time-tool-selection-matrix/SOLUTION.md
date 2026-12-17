# Exercise 02 — Engagement-Time Tool Selection Matrix — Solution

> Reference solution for `mod-108-client-side-ai-policy-and-vendor-selection/exercise-02-engagement-time-tool-selection-matrix`.
>
> This is a **design exercise with runnable artifacts**. The learner's deliverable is a two-page tool-selection artifact: a data-class × tool-tier-stack matrix with rationale cells, a named composition pattern, a composition map, and a five-sentence policy summary. Grade on whether the engagement team can open the artifact and answer any tool question in under 60 seconds, and on whether an outside reviewer who has never seen the engagement can read it in five minutes.

---

## 1. Solution overview

The matrix is the artifact that turns "which AI tool do we use for this?" from a recurring debate into a lookup. A well-made matrix is posted in the engagement's shared space in week one and consulted every time a new sub-task touches a new data class or a new tool — approximately weekly on a 10-week engagement. A missing matrix shows up as a stream of Slack messages ("quick q — can I use ChatGPT to clean these interview notes?") each of which costs ten minutes and resolves the same question with slightly different answers.

Six elements make a well-formed matrix:

1. **A single-paragraph engagement context** carrying sector, charter, duration, team composition, regulatory regimes, and the client's existing data-handling posture. This paragraph is the scope-of-selection for everything below.
2. **An enumerated data-class list** against the Chapter 2 taxonomy, with the three or four representative deliverable artifacts classified by data class. "The board deck draft is client-confidential; the interview notes are client-general-under-NDA; the competitive scan is public" — three sentences that tie the matrix columns to the actual deliverables.
3. **A candidate-tool list of five to seven**, each as a vendor-and-tier-and-stack triple (not just a vendor name), with account owner and SSO tenant. "Claude" is a vendor; "Anthropic Claude Enterprise, consultant-side, firm SSO tenant, firm-admin-owned account" is a tool entry.
4. **A fully-populated matrix** — rows are data classes, columns are tools. Every cell is *allowed* / *allowed-with-anonymisation* / *allowed-only-with-[condition]* / *not-allowed*, with a one-line rationale. No blank cells.
5. **A named composition pattern** (one of four from Chapter 2: client-only / consultant-only-anonymised / split / API-orchestrated) and a composition map showing tool → stack → account owner → SSO tenant → data classes touched → logging destination.
6. **A five-sentence policy summary** at the top of the artifact: engagement name, composition pattern, number of tools approved, highest data class in play, and the one most-contested choice.

The AI-specific failure modes the discipline targets:

- **Capability-first reasoning.** "Claude is better than ChatGPT at long-context synthesis" is true and irrelevant if Claude Enterprise clears the client's approved-vendor list and ChatGPT does not. The matrix enforces that the tier-and-stack question is answered before the capability question is live. Capability preferences come inside the set of tools that clear the policy bar, not the other way around.
- **"Varies" as a cell value.** A cell marked "varies" is a decision the matrix did not make. Rewrites to either a specific condition (*allowed-with-anonymisation-by-X*) or to *not-allowed*. "Varies" is where week-four surprises live.
- **Omitting a tool the team already uses.** The analyst who subscribes to a consumer-tier tool "just for drafting" is a leak surface; the matrix either includes the tool with explicit conditions or explicitly prohibits its use on engagement data. Silence is permission by default.
- **Marketing-tier mismatches.** A tool's enterprise tier may be approved; the same tool's Pro tier is a different product with a different DPA and a different attestation scope. "Perplexity Enterprise is approved" is a complete sentence; "Perplexity is approved" is not.
- **No shadow-IT loop.** Engagement teams routinely use their personal subscriptions (Pro tier) for "quick drafts" on engagement data. A matrix without an explicit shadow-IT disposition (either a control that prevents the use or a documented acceptance of the risk) fails the Chapter 2 operational test.
- **Logging destination unclear.** The matrix names what tools can be used; a complete matrix also names where each tool's logs land. "Firm SSO audit log" / "client CloudTrail" / "vendor admin console with retention X" — this is where the audit trail starts.

This solution carries the technique on the same engagement context used in Exercise 01 — a 10-week strategy engagement at **Meridian Mutual Holdings** (notional Dublin-headquartered European mutual insurance group; ~€28B GWP; three divisions; EU operations; small US run-off book). The composition pattern is **split** (consultant-side tools for research, synthesis, and drafting; one hyperscaler-on-client-tenant tool for a specific prototype pilot). Six tools are enumerated.

The discipline instantiates **NIST AI RMF** `GOVERN-3.1` (decision-making processes and accountability structures for AI acquisition and deployment), `MAP-3.4` (approaches for mapping AI risks that can arise from specific components), and `MANAGE-3.1` (plans for prioritising risks). The matrix is the concrete artifact a NIST AI RMF `MANAGE-3.2` tabletop audit would open first.

---

## 2. Worked answer

### 2.1 `engagement-context.md` — the one-paragraph scope

```markdown
# Engagement context — Meridian Mutual tool-selection matrix

Client: Meridian Mutual Holdings — Dublin-headquartered European mutual
insurance group; ~€28B GWP; three operating divisions (Life, Property
& Casualty, Health); EU footprint (Ireland, Germany, France, the
Netherlands, Spain) plus a US P&C run-off book. Regulatory read:
Solvency II (prudential), GDPR (DPC lead), DORA (for ICT third-party
risk, in-scope 2025+), NIS2 (as an essential entity under Irish
transposition), sector-specific EIOPA guidance; AI Act applicability
is live for EU deployments (Exercise 03 does the classification).
Client-side data-handling posture: ISO 27001 ISMS in place (certified
by BSI, scope covers Group IT and the three divisions); DPIA practice
is mature; approved-vendor list exists at Group IT with a documented
exception path (14-day turnaround); DLP via Microsoft Purview on the
M365 tenant with "Confidential" and "Restricted" classification
labels; incident reporting to the DPC and to the Central Bank of
Ireland under their respective frameworks.

Engagement charter: 10-week Group Transformation strategy engagement
(2026-01-05 → 2026-03-16); Group Executive Committee decision on
Q1 FY27 AI operating-model shape plus a 3-5 pilot Q1 portfolio.

Team composition: firm-side six (one engagement principal, one EM,
one senior analyst, two associates, one specialist advisor on
prudential regulation); client-side eight (Group CFO sponsor, Group
CDO, Group DPO, three Divisional COO representatives, two Group
Strategy analysts).

This matrix governs tool use for the engagement period only. Enterprise
AI inventory extension is a different artifact (Exercise 04 and the
`senior-ai-governance-architect` scope beyond).
```

Notes on the context:

- Names the specific regulatory regimes (Solvency II, GDPR with DPC lead, DORA, NIS2, EIOPA, EU AI Act). Not "EU financial services" — the specific regulators determine which attestations the matrix will require (DORA for ICT third-party risk means the matrix cells for client-side tools reference the DORA sub-processor regime, not a generic third-party clause).
- Names the client's existing posture — ISO 27001 ISMS, DPIA practice, approved-vendor list with exception path, DLP via Purview with specific label names. "The client has governance" is a different claim from "the client's Purview tenant uses the labels 'Confidential' and 'Restricted' and DLP rules reject content tagged Restricted from Copilot" — the matrix is only useful at the second level of specificity.
- Firm and client team sizes separated. A tool approved only for firm-side use (Claude Enterprise on firm SSO) is a different matrix cell from a tool approved only on the client's tenant (M365 Copilot on Meridian's Entra ID).

### 2.2 `data-classes.md` — the enumeration

```markdown
# Data classes in play — Meridian engagement

Against the Chapter 2 taxonomy, the engagement sees these data classes:

- **Public.** Industry research, EIOPA/EBA/EIOPA/ESMA regulatory
  filings, published competitor disclosures (10-Ks for US-listed
  insurers; SFCR for EU insurers), news and analyst notes.
- **Firm-internal.** Engagement team working notes, prompt libraries,
  draft slide pages, meeting agendas, the engagement's internal
  Slack channel.
- **Client-general-under-NDA.** Interview notes (anonymised at source
  with pseudonyms during note-taking; de-anonymisation keys on the
  firm's secure notes file, not shared with vendors); workpaper
  drafts; the deck draft; the engagement's working memos; Meridian
  org charts and headcount summaries.
- **Client-confidential.** The three divisions' internal financial
  summaries (Solvency II QRT cuts shared for the engagement's
  strategy discussion, not the filing itself); the Group's Q1 FY27
  pilot portfolio proposals before Exco approval; specific
  compensation and headcount numbers; M&A-adjacent discussion of
  the US run-off wind-down.
- **Personal data of employees (Meridian).** Named interview
  participants' quotes attributed with names (where consent captured);
  workshop participant lists; identified feedback.
- **Personal data of customers (Meridian policyholders).** NOT in
  scope for this engagement. The engagement does not access
  policyholder records; any pilot that would touch policyholder data
  moves to a separate pre-deployment scope (TEVV, DPIA, AI Act
  classification) and does not use this matrix.
- **Special-category data.** NOT in scope for this engagement. The
  Health division is in scope for strategy but no health data is
  processed by the engagement.
- **Regulated (Solvency II reporting content, DORA ICT third-party
  risk evidence).** Mentioned at strategy level in the deck; the
  underlying regulated artefacts (QRT submissions, DORA registers)
  are not processed by AI tools on the engagement.

Representative deliverable artifacts and their classification:

- *Group AI operating-model recommendation deck (30 pages, Exco read)*:
  **client-confidential** until Exco approval; **client-general-under-NDA**
  after Exco approval and before external publication.
- *Interview synthesis (12 interviews across the three divisions)*:
  **client-general-under-NDA**; specific named quotes are
  **personal-data-of-employees** until consent-to-attribute is captured.
- *Competitive scan (15-firm analysis from public SFCR + 10-K)*:
  **public**.
- *Vendor-pilot prototype prompt pack (for the one hyperscaler-on-client-tenant
  pilot)*: **client-confidential** (the prompts encode the business
  logic the pilot evaluates); runs on client tenant exclusively.
```

### 2.3 `tool-inventory.md` — vendor-and-tier-and-stack triples

```markdown
# Candidate tool inventory — Meridian engagement

Six tools expected in use during the 10 weeks. Each is named as a
vendor-and-tier-and-stack triple with account owner and SSO tenant.

| # | Vendor + product | Tier | Stack | Account owner | SSO tenant |
|---|---|---|---|---|---|
| 1 | Anthropic Claude Enterprise (Claude.ai console + API) | Enterprise + ZDR on | consultant-side | Firm's AI operations team | Firm's Entra ID (Workspace SSO) |
| 2 | Microsoft 365 Copilot | M365 E5 + Copilot for M365 | client-side (Meridian M365 tenant) | Meridian Group IT | Meridian Entra ID |
| 3 | Otter.ai Enterprise | Enterprise | consultant-side | Firm's AI operations team | Firm's Entra ID |
| 4 | Perplexity Enterprise | Enterprise Pro | consultant-side | Firm's AI operations team | Firm's Entra ID |
| 5 | Azure OpenAI Service (GPT-4o) | Standard, EU North region, Meridian Azure tenant | hyperscaler-on-client-tenant | Meridian Group IT (service-principal-per-engagement scoped to one subscription) | Meridian Entra ID |
| 6 | OpenAI ChatGPT Enterprise | Enterprise | *approved-but-not-in-use* (shadow-IT disposition — see §2.5) | — | — |

Account notes:

- Tool 1 (Claude Enterprise) runs on a per-engagement workspace scoped to the engagement team's named users; audit logs export to the firm's SIEM.
- Tool 2 (M365 Copilot) runs on Meridian's M365 tenant; engagement team members do NOT have accounts on Meridian's tenant and cannot invoke M365 Copilot. Where the engagement needs to reference content generated by M365 Copilot on the Meridian side (e.g., a Meridian analyst's Copilot-assisted summary), the Meridian user shares the output through the engagement's standing file-exchange channel.
- Tool 3 (Otter.ai) runs on the firm's Otter workspace; transcription auto-deletes 30 days after engagement close.
- Tool 5 (Azure OpenAI) is the one hyperscaler-on-client-tenant deployment. It serves the Q1 pilot prototype (one specific pilot, scoped in the Exco deck). The engagement team builds the prototype against this deployment under a time-bound engagement tenant. No engagement data leaves Meridian's EU tenant.
- Tool 6 (ChatGPT Enterprise) is on the firm's approved list but NOT on Meridian's approved-vendor list. The tool is listed here because the engagement team is aware some members have personal access; the matrix's row for ChatGPT in §2.4 is *not-allowed* across all data classes for engagement work.
```

### 2.4 `matrix.md` — the data-class × tool matrix

Cells use the Chapter 2 vocabulary: *allowed* / *allowed-with-anonymisation* / *allowed-only-with-[condition]* / *not-allowed*. Every cell carries a one-line rationale. The four data classes NOT in scope on this engagement (policyholder PII, special-category, regulated-reporting, employee personal data without consent) are shown as rows with every cell *not-applicable (not in scope)* so the matrix is complete rather than selectively populated.

| Data class \ Tool | Claude Ent. (firm) | M365 Copilot (client) | Otter Ent. (firm) | Perplexity Ent. (firm) | Azure OpenAI (client) | ChatGPT Ent. (firm, not Meridian-approved) |
|---|---|---|---|---|---|---|
| **Public** (industry research, filings) | *allowed* — ZDR on, EU region, firm AUP clears research use | *allowed* — Meridian AUP permits Copilot for public content | *allowed* — public-event recordings only; interviews are a separate class | *allowed* — enterprise tier clears firm's AUP; no customer PII in query | *allowed* — API clears firm AUP; data residency in Meridian EU region | *not-allowed* — Meridian approved-vendor list excludes OpenAI; firm cannot ship engagement data to an unapproved vendor on a Meridian engagement |
| **Firm-internal** (notes, prompts, drafts) | *allowed* — firm internal under firm's own DPA with vendor | *not-applicable* — engagement team has no Meridian M365 accounts; cannot invoke Copilot | *allowed* — team meeting transcripts with named consent of attendees | *allowed* — firm internal research queries | *not-allowed* — firm-internal content does not land on client tenant | *not-allowed* — per above |
| **Client-general-under-NDA** (interview notes, workpaper drafts) | *allowed-with-anonymisation* — pseudonyms applied at source; de-anonymisation key kept on firm secure notes, not sent to vendor; ZDR on | *not-allowed* — engagement team not on Meridian tenant; Meridian-side use of Copilot on the same content is covered by Meridian's own policy, not this matrix | *allowed-only-with-[consent]* — interview recording requires explicit consent of the interviewee captured in writing or on-record at session open; otherwise notes-only | *allowed-with-anonymisation* — same discipline as Claude; queries phrased without identifiers | *not-allowed* — client tenant is scoped to the pilot prototype only; the engagement's working NDA content stays firm-side | *not-allowed* — per above |
| **Client-confidential** (QRT cuts, pilot portfolio pre-Exco) | *allowed-only-with-[need-to-know team + ZDR + no third-party sharing + firm principal approval]* — the strictest cell on the Claude column; ZDR + EU residency are necessary but not sufficient; engagement principal approves addition of each named user to the client-confidential channel | *not-allowed* — engagement team not on Meridian tenant | *not-allowed* — client-confidential conversations transcribed by Otter would be a data-perimeter breach; those conversations are notes-only | *not-allowed* — research-queries flow could inadvertently leak confidential framing into a query | *allowed-only-with-[tenant-scoped + pilot-scope]* — the pilot prototype runs on Meridian's EU Azure tenant under tenant isolation; permitted ONLY within the pilot's scope, not for general drafting | *not-allowed* — per above |
| **Personal data — employees, named** (named interview quotes) | *allowed-only-with-[explicit-consent-to-attribute + anonymisation-pass]* — quote-attribution requires the interviewee's recorded consent-to-attribute; otherwise pseudonymised | *not-allowed* — engagement team not on tenant | *allowed-only-with-[explicit-consent + 30-day-auto-delete]* — consent captured at session open; auto-delete at engagement close + 30 days | *not-allowed* — research queries do not need named personal data | *not-allowed* — not required by the pilot prototype scope | *not-allowed* — per above |
| **Personal data — customers (policyholders)** | *not-applicable (not in scope for engagement)* | *not-applicable* | *not-applicable* | *not-applicable* | *not-applicable* | *not-applicable* |
| **Special-category data (health, biometric, political, union, etc.)** | *not-applicable (not in scope)* | *not-applicable* | *not-applicable* | *not-applicable* | *not-applicable* | *not-applicable* |
| **Regulated (Solvency II QRT filings, DORA registers)** | *not-applicable (not in scope — engagement references regulated content at strategy level only; filings processed in actuarial / ICT functions outside the engagement)* | *not-applicable* | *not-applicable* | *not-applicable* | *not-applicable* | *not-applicable* |

Notes on the matrix:

- Every cell carries a value and a one-line rationale. The *not-applicable* cells for out-of-scope data classes are explicit — the row exists so a reader can see the matrix contemplated the class and classified it out of scope.
- The strictest cell on the client-confidential row for Claude is *allowed-only-with-[need-to-know team + ZDR + no third-party sharing + firm principal approval]*. The stacking of four conditions signals that this cell is the one the engagement principal is accountable for weekly.
- M365 Copilot's row is mostly *not-applicable* from the engagement team's side because the team is not on Meridian's tenant. The client-side use of Copilot by Meridian employees is governed by Meridian's own AI-use policy (which Exercise 03 translates against).
- The ChatGPT column is entirely *not-allowed*. The row exists in the matrix precisely so the shadow-IT question is settled explicitly, not by omission.

### 2.5 `composition.md` — pattern, map, shadow-IT, policy summary

```markdown
# Composition — Meridian engagement

## Composition pattern (one of four per Chapter 2)

**Split.** Reasoning: five of the six tools are consultant-side on
firm infrastructure (Claude Enterprise, Otter, Perplexity, and the
firm's view of Copilot and ChatGPT); the one hyperscaler-on-
client-tenant tool (Azure OpenAI in Meridian's EU Azure subscription)
is scoped to a specific Q1 pilot prototype and runs under tenant
isolation from the firm-side tools. The two sides compose through
the engagement's shared file-exchange channel, not through direct
tool-to-tool integration.

This is NOT a client-only pattern — the engagement team's own
synthesis, drafting, and research lives firm-side. It is NOT a
consultant-only-anonymised pattern — the pilot prototype
deliberately runs on Meridian's tenant so Meridian's security and
DPIA controls apply during the pilot. It is NOT an API-orchestrated
pattern — there is no shared orchestration layer calling across
both sides.

## Composition map (compact table — diagram optional)

| Tool | Stack | Account owner | SSO tenant | Data classes it touches | Logging destination | Retention |
|---|---|---|---|---|---|---|
| Claude Enterprise | consultant-side | Firm AI ops | Firm Entra ID | public, firm-internal, NDA (anonymised), client-confidential (with engagement-principal approval) | Firm SIEM (export from Anthropic enterprise admin console) | 90 days firm-side; ZDR on vendor-side (transit only) |
| M365 Copilot | client-side (Meridian) | Meridian Group IT | Meridian Entra ID | Meridian-side content under Meridian's own classification | Meridian Microsoft Purview + Meridian SOC | Meridian retention schedule (external to this matrix) |
| Otter Enterprise | consultant-side | Firm AI ops | Firm Entra ID | public + NDA with consent + employee personal data with consent | Firm Otter workspace admin audit log + firm SIEM | 30 days post-engagement-close |
| Perplexity Enterprise | consultant-side | Firm AI ops | Firm Entra ID | public + NDA (anonymised) | Firm SIEM | 90 days firm-side; vendor retention per Perplexity DPA |
| Azure OpenAI GPT-4o | hyperscaler-on-client-tenant | Meridian Group IT (SP-per-engagement) | Meridian Entra ID | pilot-scope only: public + client-confidential (pilot) | Meridian CloudTrail-equivalent (Azure Monitor + Meridian SOC) | Meridian retention schedule; tenant-scoped |
| ChatGPT Enterprise | n/a (not in use) | n/a | n/a | n/a | n/a | n/a |

## Shadow-IT scan

The following personal-tier subscriptions are known to be held by
engagement team members and are NOT on this matrix:

- Claude.ai Pro (consumer tier) — held by three team members. Control:
  firm DLP policy rejects engagement-tagged content from non-firm
  Claude workspaces; engagement team norm (signed in engagement
  charter annex) forbids use of consumer tier for engagement data.
- ChatGPT Plus / Pro (consumer tier) — held by four team members.
  Control: same DLP policy; same engagement charter norm.
- GitHub Copilot (personal) — held by two team members. Control:
  the Meridian engagement does not involve code commits to Meridian
  repositories, so the control surface is firm-side only; firm DLP
  rejects engagement-tagged content from any code-assistant tool
  not on the firm's approved list.
- Various transcription apps (Fireflies, Granola, Fathom) — held by
  three team members on personal accounts. Control: engagement-team
  norm forbids any transcription tool other than Otter Enterprise
  during engagement meetings; interviewees are told which tool is
  recording at session open.

Residual risk: all four controls are preventive-at-the-DLP-layer and
norm-based. There is no detective control that would catch a user who
paraphrases engagement content into a personal-tier tool. This risk
is accepted by the engagement principal; a 15-minute all-hands at
engagement kickoff reinforces the norm.

## Policy summary (five sentences)

Meridian engagement AI tooling: six tools approved (Claude Enterprise
+ Otter Enterprise + Perplexity Enterprise consultant-side; M365
Copilot + Azure OpenAI GPT-4o client-side; ChatGPT Enterprise
approved-but-not-in-use). Composition pattern: split — consultant-side
and client-side perimeter separated; pilot prototype runs on Meridian's
EU Azure tenant under tenant isolation. Highest data class in play:
client-confidential (the Q1 pilot portfolio and the pre-Exco deck). Most
contested choice: ChatGPT Enterprise is on the firm's approved list but
Meridian's approved-vendor list does not include OpenAI — the matrix
resolves this as *not-allowed on this engagement* and routes the
exception process to the next matrix refresh if the vendor landscape
changes. Shadow-IT scan complete; four personal-tier subscription
families identified with preventive-and-norm controls.
```

---

## Implementation

The learner implements the tool-selection matrix against one real engagement. Concretely:

1. **Write the engagement-context paragraph (§2.1).** Sector, charter, duration, team composition (firm-side and client-side sizes separately), regulatory regimes by name, and the client's existing data-handling posture (ISMS, DPIA practice, DLP label scheme, approved-vendor-list status). Save as `engagement-context.md`. If any of the six elements is generic, the matrix below will have no scope-of-selection.
2. **Enumerate the data classes (§2.2).** Walk the Chapter 2 taxonomy and classify each class **in-scope** or **not-in-scope** for this engagement. Out-of-scope classes still appear as matrix rows with explicit *not-applicable (not in scope)* cells. Classify three or four representative deliverable artifacts (deck, interview synthesis, competitive scan, pilot prototype) by data class with reasoning. Save as `data-classes.md`.
3. **Build the candidate tool inventory (§2.3).** Five to seven tools, each as a vendor-and-tier-and-stack triple with account owner and SSO tenant. Include tools the firm has approved but which this engagement will not use (e.g., a vendor excluded by the client's approved-vendor list) as rows with explicit shadow-IT disposition. Save as `tool-inventory.md`.
4. **Populate the matrix (§2.4).** Rows = data classes; columns = tools. Every cell is *allowed* / *allowed-with-anonymisation* / *allowed-only-with-[condition]* / *not-allowed* / *not-applicable (not in scope)*. Every cell carries a one-line rationale citing the DPA clause, attestation scope, client policy, or approved-vendor-list entry that makes it so. No blank cells. No "varies" or "varies by use case" — rewrite each to a specific condition or to *not-allowed*. Save as `matrix.md`.
5. **Name the composition pattern and draw the composition map (§2.5).** Pick one of the four Chapter 2 patterns (client-only / consultant-only-anonymised / split / API-orchestrated) and argue against the other three in one short paragraph. Draw the map as a seven-column table (tool → stack → account owner → SSO tenant → data classes it touches → logging destination → retention). Every tool traces to a specific logging destination (not "firm logs" or "SIEM").
6. **Complete the shadow-IT scan (§2.5 continued).** Enumerate the personal-tier subscription families the engagement team holds (Pro-tier LLM accounts, personal transcription apps, personal code assistants). Specify the preventive control (DLP rule), the detective control (if any), and the residual risk; route residual-risk acceptance to the engagement principal. A matrix without this scan has not completed the exercise.
7. **Write the five-sentence policy summary.** Engagement name, composition pattern, number of tools approved, highest data class in play, and the one most-contested choice. Leads the artifact (page 1, top).
8. **Render to two pages (plus an optional third for the composition map).** Over-run into three pages signals drift into policy-exhibit territory (Exercise 03's job); compress rationale cells. Post the matrix in the engagement's shared space in week one; set a refresh cadence (fortnightly or on any new tool/data-class exposure).
9. **Submit the bundle.** `engagement-context.md`, `data-classes.md`, `tool-inventory.md`, `matrix.md`, `composition.md`.

A learner implementation is ready to use when every matrix cell carries a value and a one-line rationale, every *allowed* cell cites a DPA clause or attestation, every *allowed-with-anonymisation* cell names the method + artefact + responsible person + de-anonymisation-key location, the composition pattern is reasoned against the other three, the shadow-IT scan carries controls and a residual-risk acceptance, the policy summary hits all five required elements in five sentences, and the artifact fits on two pages.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **Engagement context names sector, charter, duration, team sizes, regulatory regimes, and client's data-handling posture.** A context paragraph that names only the sector is a context paragraph with no scope-of-selection.
2. **Data-class enumeration covers every class in the taxonomy** with an explicit in-scope / not-in-scope call for each. Not-in-scope rows still appear in the matrix as *not-applicable*.
3. **Three or four representative deliverable artifacts are classified by data class** with reasoning. "The deck is confidential" fails; "the deck is client-confidential until Exco approval, then client-general-under-NDA" passes.
4. **Candidate tools are vendor-and-tier-and-stack triples.** "ChatGPT" fails; "OpenAI ChatGPT Enterprise, firm-side, firm Entra ID SSO" passes.
5. **Candidate tool list is five to seven tools.** Fewer than five signals under-scoping; more than seven signals the matrix is attempting to catalogue every possible tool rather than the engagement's actual stack.
6. **Account owner and SSO tenant named for every tool.** The audit-trail question starts here; missing fields fail.
7. **Matrix is fully populated.** No blank cells. "Varies" is not an allowed cell value.
8. **Every *allowed* cell carries a one-line rationale** that references the DPA clause, attestation, or client policy that makes it allowed. Reasoning like "the vendor is reputable" fails.
9. **Every *not-allowed* cell carries a one-line reason.** "Not allowed" alone fails; "client approved-vendor list excludes vendor X" passes.
10. **Every *allowed-with-anonymisation* cell names a concrete anonymisation step and the person responsible.** "Anonymise the data" fails; "pseudonymise at source during note-taking; de-anonymisation key on firm secure notes; analyst applies the pseudonymisation during intake" passes.
11. **Composition pattern is named and reasoned.** One of four from Chapter 2. "Hybrid" fails if the pattern is split.
12. **Composition map traces every tool to its logging destination.** "Firm SSO audit log" / "Meridian Purview" / "Azure Monitor" — a map that stops at "firm" or "client" without naming the destination fails.
13. **Shadow-IT scan is present.** The Chapter 2 requirement is explicit. A matrix without a shadow-IT disposition has not completed the exercise even if every other element is present.
14. **Five-sentence policy summary opens with engagement name, composition pattern, number of tools approved, highest data class, and one contested choice.** A summary that leads with "The engagement selected..." has wasted the first sentence.
15. **Artifact fits on two pages (plus a third page for the composition map if diagrammed heavily).** Overrun signals drift into policy-exhibit territory (Exercise 03's job).
16. **No tool the engagement team actually uses is missing from the matrix.** The red-team pass asks "what tool did our analyst use last Tuesday that is not on the matrix?" A missing tool fails even if everything else is clean.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 20+/30 with no zero in dimensions 1, 4, 7, 11, or 13.

| # | Dimension | 0 = absent | 1 = shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Engagement context completeness** | Sector only | Sector + charter | Sector + charter + duration + team + regulators + client posture |
| 2 | **Data-class enumeration** | Topics named | Enumerated but not scoped in/out | Every taxonomy class classified in-scope or not-in-scope with reason |
| 3 | **Deliverable artifact classification** | None | One artifact classified | Three or four artifacts classified with reasoning |
| 4 | **Tool triples** | Vendor names only | Vendor + tier for most | Every tool has vendor + tier + stack + account owner + SSO tenant |
| 5 | **Tool count in range (5-7)** | <5 or >7 | 5-7 but with obvious omissions | 5-7 and covers every tool in actual use |
| 6 | **Matrix completeness** | Blank cells | No blank cells, some "varies" | All cells filled, no "varies" |
| 7 | **"Allowed" cell rationales** | None | Generic "reputable vendor" language | Every allowed cell cites DPA clause / attestation / client policy |
| 8 | **"Not-allowed" cell reasons** | None | Not-allowed without reason | Every not-allowed cell carries one-line reason |
| 9 | **"Allowed-with-anonymisation" concreteness** | Vague | Named a step | Named step + responsible person + where key/metadata lives |
| 10 | **Composition pattern** | Not named | Named without reasoning | Named with explicit reasoning against the other three patterns |
| 11 | **Composition map** | Missing | Partial | Every tool traced to stack + owner + SSO + classes + logging + retention |
| 12 | **Shadow-IT scan** | Missing | Listed without controls | Personal-tier families listed with specific preventive/detective controls and residual risk acceptance |
| 13 | **Policy summary** | More than five sentences or missing | Five sentences but generic | Five sentences hitting all five required elements |
| 14 | **Two-page fit** | Over three pages | Three pages | Two pages (plus optional map page) |
| 15 | **Tool coverage** | Analyst tools missing | Most tools listed | No tool the engagement team actually uses is missing |

Score template:

```
Engagement context completeness             /2
Data-class enumeration                      /2
Deliverable artifact classification         /2
Tool triples                                /2
Tool count in range                         /2
Matrix completeness                         /2
"Allowed" cell rationales                   /2
"Not-allowed" cell reasons                  /2
"Allowed-with-anonymisation" concreteness   /2
Composition pattern                         /2
Composition map                             /2
Shadow-IT scan                              /2
Policy summary                              /2
Two-page fit                                /2
Tool coverage                               /2
                                           ────
Total                                      /30
```

---

## 5. Common mistakes

- **Capability-first reasoning.** The matrix is a policy artifact, not a capability-comparison. "Claude is better than ChatGPT at long-context synthesis" is true and irrelevant if ChatGPT fails the client's approved-vendor list. Capability preferences come inside the set of tools that clear the policy bar.
- **"Varies" as a cell value.** A cell marked "varies" is a decision the matrix did not make. On re-read, the learner either specifies the condition (*allowed-with-anonymisation-by-analyst-X*) or moves the cell to *not-allowed*.
- **Vague anonymisation.** "Anonymise the data before sending to Claude" is a non-control. A real anonymisation cell names (a) the method (pseudonymisation vs redaction vs tokenisation), (b) the artefact (interview notes at source; the deck draft; the workpaper), (c) the person responsible, and (d) where the de-anonymisation key lives if one exists.
- **Not naming the SSO tenant.** A tool approved on the firm's SSO tenant is a different cell from the same tool approved on the client's tenant. Without the SSO-tenant field the matrix cannot tell the two apart and the composition map cannot be drawn correctly.
- **Missing the shadow-IT scan.** The engagement team members have personal subscriptions; the exercise is incomplete without an explicit disposition. Either a preventive-at-DLP control, a norm captured in the engagement charter annex, or a documented accepted-risk — but not silence.
- **Omitting the "approved-but-not-in-use" tools.** Tools the firm has approved but which the engagement will not use on this specific client (e.g., ChatGPT Enterprise when the client's approved-vendor list excludes OpenAI) belong on the matrix as a row with every cell *not-allowed*. Omitting them creates ambiguity and leaves the shadow-IT question open.
- **The matrix is three pages long.** Three pages is drift into policy-exhibit territory. The matrix is two pages; the policy exhibit is Exercise 03.
- **Over-permissive on client-confidential.** The matrix cells for client-confidential data are the strictest cells. If the matrix has *allowed* on client-confidential for any firm-side tool without a stacked set of conditions (need-to-know team + ZDR + no third-party sharing + explicit approval), the matrix is wrong.
- **Matrix refresh cadence not stated.** The matrix is a point-in-time artifact. A one-sentence note on when it will be refreshed (every two weeks, or on any new tool addition, or on any new data-class exposure) belongs in the policy summary. Without it the artifact ages silently.
- **"Varies by use case".** Same shape as "varies" — the cell is a decision the matrix refused to make. Rewrite.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0).** The matrix instantiates `GOVERN-3.1` (decision-making processes and accountability structures for AI acquisition and deployment), `MAP-3.4` (approaches for mapping AI risks that can arise from specific components), and `MANAGE-3.1` (plans for prioritising risks). <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** The data-class × tool matrix is the first place where OWASP ML Top 10 risks (ML04 Membership Inference, ML06 Output Manipulation, ML07 Transfer Learning Attack) become operational for an engagement; the *allowed-with-anonymisation* cells are where controls land. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** The matrix's data-class discipline (what data is in scope, what is not) and shadow-IT scan reference the ATLAS tactic / technique vocabulary when the engagement team reasons about adversarial exfiltration via personal-tier tools. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- The client's current approved-vendor list.
- The client's DLP label scheme and specific label names (Confidential, Restricted, etc.).
- The firm's and client's actual SSO tenant names and identity providers.
- The firm's incident-response runbook destination (firm SIEM / firm Slack channel / firm security ops queue).
- The specific vendor-tier DPA clauses that make each *allowed* cell allowed (these come from Exercise 01-style packs per vendor).

Chapter cross-references (from the learning repo):

- [`mod-108/02`](../../../../ai-augmented-consultant-learning/lessons/mod-108-client-side-ai-policy-and-vendor-selection/02-engagement-time-tool-selection.md) — the four variables, the tier taxonomy, the four composition patterns, the "when in doubt, up a tier" rule this matrix operationalises.
- [`mod-108/01`](../../../../ai-augmented-consultant-learning/lessons/mod-108-client-side-ai-policy-and-vendor-selection/01-vendor-contracts-and-the-dpa-read.md) — the vendor-DPA reading this matrix cites per vendor.
- [`mod-108/07`](../../../../ai-augmented-consultant-learning/lessons/mod-108-client-side-ai-policy-and-vendor-selection/07-the-engagement-ai-inventory.md) — the AI-inventory shape (Exercise 04) that extends the matrix with volume, logging, authority, and known-limits fields at closeout.
