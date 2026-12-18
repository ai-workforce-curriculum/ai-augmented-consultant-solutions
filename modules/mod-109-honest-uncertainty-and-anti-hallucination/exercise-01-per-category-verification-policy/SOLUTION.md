# Exercise 01 — Per-Category Verification Policy — Solution

> Reference solution for `mod-109-honest-uncertainty-and-anti-hallucination/exercise-01-per-category-verification-policy`.
>
> This is a **design exercise with a runnable artifact**. The learner's deliverable is a per-category verification policy that a working consultant can apply, in less than a minute per claim, as they review an AI-assisted draft. "Verify everything by hand" is not a policy; "every quantitative figure requires a primary source citation and one independent human reviewer whose initials land in the provenance ledger" is. Grade the policy on whether a peer on the engagement team could pick it up cold and apply it to today's draft without asking the author a question.

---

## 1. Solution overview

AI-assisted consulting drafts fail in predictable, category-specific ways. A single flat rule ("verify all claims") collapses under its own weight within a day and gets ignored; an open-ended "use judgement" rule leaves the engagement with a verification posture that only the author can defend. The per-category policy is the discipline that sits between those two failure modes. It names a small set of claim categories, states — for each category — the required source type, the number of independent reviewers, and what the reviewer logs in the provenance ledger, and sets the escalation rule for the cases the policy does not cover.

The policy has five elements that make it well-formed:

1. **A category taxonomy** covering the claim types that AI copilots are known to fabricate or distort. The reference taxonomy here uses eight categories (quantitative figures; direct quotes; named-entity attributions; regulatory and standard citations; methodology and benchmark comparisons; historical facts and timelines; forward-looking projections; and synthesis statements). Eight is a ceiling; a shorter taxonomy that collapses two categories is fine if the shorter taxonomy still covers how the engagement's AI copilot actually fails.
2. **A per-category verification rule** with four fixed fields: source-type requirement (primary / authoritative secondary / internal-only); minimum number of independent human verifiers; what gets logged in the provenance ledger; and the time-boxed verification step a reviewer runs.
3. **An escalation rule** for claims that cross categories, claims that cannot be verified within the time-box, and claims that reach the "share-out-with-client" boundary without a complete verification record.
4. **A worked example** showing the policy applied to a specific AI-assisted draft paragraph — ideally five to ten claims, with each claim classified, verified, and ledger-logged. Without a worked example, the policy is aspirational.
5. **A review checklist** that the reviewer-of-record uses before the artifact ships. The checklist is one page; it is not the policy restated, it is the two-minute before-send gate.

Five AI-specific failure modes the discipline targets:

- **Confident fabrication of numbers.** The copilot generates a benchmark figure or industry statistic that is plausible, specific, and wrong. The verification rule for quantitative figures treats "the copilot said it" as evidence of nothing; the ledger records the primary source or the figure is dropped.
- **Paraphrased quotes attributed to named humans.** The copilot paraphrases a sentiment from an interview or a published source and attributes it to a specific person, in quotes. The verification rule requires either the primary transcript line or the published source's URL with the quoted substring; if neither exists, the attribution is removed and the sentiment restated without quotation marks.
- **Half-right regulatory citations.** The copilot cites a regulation by name but misstates the article number, the article's effective date, or the obligation it imposes. The verification rule requires the primary regulatory source (EUR-Lex, Federal Register, the agency's own rule page), not a secondary explainer blog.
- **Benchmark apples-to-oranges.** The copilot produces a comparative statement ("twice the industry average") built on two numbers from two different definitional bases. The verification rule for comparisons requires that both numbers cite methodologically-compatible sources, or the comparison is reformulated as a bounded range.
- **Synthesis claims that cannot be traced.** The copilot writes "the three drivers of underperformance are ..." and no single source supports all three. The verification rule for synthesis claims requires either explicit source-per-driver citations or a note that the synthesis is the engagement team's own judgment (in which case the ledger records the human author of the judgment, not the copilot).

This solution carries the technique on a worked example — a per-category verification policy applied to the **Meridian Mutual Holdings** engagement (the same notional Dublin-headquartered European mutual insurance group used in the mod-108 track), a 10-week Group Transformation strategy engagement that produces interview synthesis decks, a quantitative sizing model, and a Group ExCo recommendation deck. The policy covers all three artifact types; the worked example applies the policy to one interview-synthesis paragraph and one sizing-model cell.

The discipline instantiates **NIST AI RMF** `MEASURE-2.3` (AI system performance and trustworthiness are evaluated), `MEASURE-2.5` (the AI system to be deployed is evaluated for validity and reliability), and `MANAGE-4.1` (post-deployment AI system monitoring plans are implemented) at the engagement scale. It also implements **OWASP ML Top 10** `ML09` (Output Integrity Attack) controls at the consulting-workflow layer: the policy treats model output as untrusted until a human and a primary source have independently confirmed it. Fabrication claims that reach a client deliverable are the consulting-workflow equivalent of an output-integrity failure; the per-category policy is the engagement-level compensating control.

---

## 2. Worked answer

### 2.1 `verification-policy.md` — the eight-category policy

```markdown
# Per-category verification policy — Meridian engagement
# Effective: 2026-01-05 through 2026-03-16 (engagement window)
# Policy owner: engagement principal [name]
# Day-to-day enforcement: engagement workstream leads
# Last reviewed: 2026-01-06 by engagement principal and firm's Quality Partner

Scope. This policy applies to every AI-assisted claim that lands in a
Meridian engagement artifact — interview synthesis decks, the sizing
model, the Group ExCo recommendation deck, and all internal working
papers that may be referenced in those artifacts. Internal drafts
circulated only within the engagement team and plainly marked
"UNVERIFIED DRAFT — not for external sharing" may be worked without
the full ledger, but no claim crosses into a client-visible artifact
without the per-category rule below having been applied.

Default posture. AI copilot output is treated as a draft hypothesis
until a named human has verified it against the required source type
for its category and logged the verification in the engagement
provenance ledger (`provenance-ledger.csv`). "The copilot said it" is
not evidence. A reviewer who cannot complete the per-category step
within the time-box escalates to the workstream lead rather than
shipping the claim unverified.

## Category 1 — Quantitative figures

Definition. Any number that a reader could independently check: market
sizes, growth rates, loss ratios, headcounts, revenues, percentages,
counts, ranks, benchmarks.

Source-type requirement. Primary source only. Acceptable primary
sources: regulatory filings, audited financial statements, official
statistical offices (Eurostat, CSO, Bundesbank, INE, INSEE, CBS),
regulator publications (EIOPA, Central Bank of Ireland), the client's
own data room. Authoritative secondary sources (named research houses
with published methodology; recognised industry bodies) are acceptable
only with the methodology page cited alongside the figure.

Verifiers. One author + one independent reviewer. The reviewer is not
the author's manager (independence is not satisfied by hierarchy); the
reviewer is a peer from a different workstream or the engagement's
quality reviewer.

Ledger fields logged. Claim text; category "quantitative"; primary
source URL and retrieval date; page or paragraph reference; author;
independent reviewer; verification timestamp.

Time-box. 5 minutes per figure. If the primary source cannot be
located in 5 minutes, the figure is either dropped, reformulated as
a bounded range with a secondary-source citation, or escalated for
15 additional minutes of research.

## Category 2 — Direct quotes

Definition. Any text enclosed in quotation marks and attributed to a
named individual, a named organisation, or a specific publication.

Source-type requirement. The primary transcript (for interview
quotes) or the published source URL with the exact quoted substring
confirmed to appear (for cited quotes). Paraphrases dressed as direct
quotes are not permitted.

Verifiers. One author + one independent reviewer, where the reviewer
has read the primary transcript or has opened the cited URL and
verified the substring. The attributed individual is given one
business day to review any direct quote of theirs before external
sharing (standard engagement interview protocol).

Ledger fields logged. Quote text; speaker or source; transcript line
number or URL + substring confirmation; author; reviewer; speaker's
sign-off state (requested / received / waived).

Time-box. 2 minutes per quote. If the quote cannot be located in the
transcript or source within 2 minutes, the quote is either rewritten
as a paraphrase (no quotation marks) with attribution to the source,
or removed.

## Category 3 — Named-entity attributions

Definition. Statements that attribute a specific action, position, or
capability to a named organisation, product, or person — short of a
direct quote. Example: "Allianz launched X in Q3 2025"; "Lemonade's
loss ratio improved in the most recent quarter".

Source-type requirement. Primary source from the named entity (press
release, annual report, SEC/EDGAR or ESMA filing, official corporate
blog) or authoritative secondary coverage from a recognised business
publication with the entity named in the headline.

Verifiers. One author + one independent reviewer for client-visible
artifacts. Internal working papers require only the author's own
primary-source citation.

Ledger fields logged. Attribution text; entity named; primary source
URL and retrieval date; author; reviewer (where required);
verification timestamp.

Time-box. 5 minutes per attribution. Escalation as for Category 1.

## Category 4 — Regulatory and standard citations

Definition. Any citation of a law, regulation, directive, standard, or
official guidance document — by name, number, article, section, or
clause.

Source-type requirement. Primary official source only. Acceptable
sources: EUR-Lex for EU instruments; the European Insurance and
Occupational Pensions Authority (EIOPA) for insurance supervisory
guidance; the Central Bank of Ireland for Irish prudential and
conduct rulings; the Data Protection Commission (Ireland) for GDPR
guidance; the national supervisory authorities' own pages for
jurisdiction-specific rules; the standard-setting body's own page for
ISO/IEC/NIST standards. Secondary explainer blogs, consultancy
memos, and vendor white papers are not acceptable as the cited
source — they may be read for context, but the citation that lands
in the artifact points to the primary document.

Verifiers. One author + one independent reviewer. The reviewer
confirms the citation points to the version of the instrument that
is in force on the engagement date (not a superseded version), and
that the article/section number quoted matches the primary source.

Ledger fields logged. Citation text; primary URL (EUR-Lex / agency
page); version or consolidated-text date; article or section
reference; author; reviewer; verification timestamp.

Time-box. 10 minutes per citation. Regulatory citations have a wider
time-box because consolidated texts, implementing regulations, and
delegated acts routinely take longer to disambiguate than a market
statistic. If the 10-minute box is exceeded, the citation is routed
to the firm's regulatory specialist on the engagement.

## Category 5 — Methodology and benchmark comparisons

Definition. Any comparative statement built on two or more numbers
or two or more methodologies — "X is twice the industry average",
"Meridian's combined ratio outperforms peer group by 4 pts", "the
sizing methodology aligns with EIOPA's stress-test approach".

Source-type requirement. Both sides of the comparison must cite
methodologically compatible primary sources. Peer-group comparisons
must name the peer group and the comparison period. Methodology
alignment claims must cite both methodologies at the section level.

Verifiers. One author + one independent reviewer with the
quantitative-workstream lead as the designated reviewer for the
sizing model and the recommendation deck. The reviewer explicitly
checks the comparability of the two underlying sources, not just
the existence of each source.

Ledger fields logged. Comparative claim text; source A (URL, page,
methodology note); source B (URL, page, methodology note); the
reviewer's one-line comparability note; author; reviewer;
verification timestamp.

Time-box. 15 minutes per comparison. Comparisons are the most
likely category to collapse on inspection; the longer time-box
reflects that the engagement would rather lose 15 minutes on a
comparison than lose a client's trust on a sloppy benchmark.

## Category 6 — Historical facts and timelines

Definition. Dated claims about what happened when — regulatory
timelines, market events, M&A history, product launches, incident
dates.

Source-type requirement. Primary source (announcement, filing,
official timeline page) where available; recognised reference source
(official encyclopaedia entry, authoritative historical database)
otherwise.

Verifiers. One author + one independent reviewer. The reviewer
confirms the date to the calendar quarter at minimum; day-precision
is required only where the artifact depends on it (for example,
"before/after a regulatory effective date").

Ledger fields logged. Claim text; date claimed; source URL;
precision (year / quarter / month / day); author; reviewer;
verification timestamp.

Time-box. 5 minutes per fact.

## Category 7 — Forward-looking projections

Definition. Any claim about future state — market forecasts,
projected outcomes of a pilot, projected regulatory timelines, "will
grow by X%".

Source-type requirement. Projections are either (a) cited to a
named published forecast with the forecast author and forecast date
included in the artifact, or (b) explicitly marked as the engagement
team's own estimate with the estimation methodology referenced in
the artifact's methodology appendix. Projections presented without
either anchor are not permitted.

Verifiers. One author + one independent reviewer. For engagement-
team estimates, the independent reviewer is the quantitative-
workstream lead and the methodology appendix is checked at the same
time as the projection.

Ledger fields logged. Projection text; type (cited forecast / team
estimate); source URL or methodology appendix section; horizon;
author; reviewer; verification timestamp.

Time-box. 10 minutes per projection.

## Category 8 — Synthesis statements

Definition. Claims of the form "the three drivers are ...", "the
pattern across interviews is ...", "the market's answer to X has
converged on Y". Synthesis statements aggregate multiple lower-level
facts into a higher-level finding.

Source-type requirement. Either per-driver citation to the underlying
lower-level facts (each of which is verified per its own category),
or explicit framing as engagement-team judgment with the judgment
author named in the artifact.

Verifiers. One author + one independent reviewer. For synthesis
statements in the Group ExCo deck, the reviewer is the engagement
principal.

Ledger fields logged. Synthesis text; underlying evidence (per-
driver citations or judgment-author name); author; reviewer;
verification timestamp.

Time-box. 15 minutes per synthesis. If the synthesis cannot be
decomposed into its underlying evidence within the time-box, the
synthesis is either reformulated at a less ambitious level
("interviews surfaced three recurring themes" rather than "the
three drivers are ...") or rewritten as a judgment call with the
engagement principal's name attached.

## Escalation rule

Any claim that the author cannot classify into one of the eight
categories above is treated as Category 8 (synthesis) by default and
routed to the workstream lead for a classification call before the
claim lands in a client-visible artifact. Any claim that cannot be
verified within its time-box — including after the one escalation
step the time-box permits — is either dropped from the artifact or
flagged in the artifact as "engagement team is unable to verify this
claim and does not advance it as a finding". No claim crosses into a
Group ExCo-presented artifact without a complete ledger row.

## Review-of-record

Before any artifact ships to the client, the artifact's named
reviewer-of-record confirms that every claim in the artifact has a
ledger row and that no row carries an open verification status. The
reviewer-of-record's initials and the review timestamp land in the
artifact's provenance footer per Exercise 04's sign-off chain.
```

Notes on the policy:

- Eight categories. The learner's taxonomy need not be identical; five to ten categories is a reasonable range. Categories 1 (quantitative), 2 (quotes), 4 (regulatory), and 8 (synthesis) are the categories most AI copilots fabricate in; a shorter taxonomy that still covers those four is acceptable.
- Fixed four-field rule per category. Source type, number of verifiers, ledger fields, time-box. A policy that only names "the source requirement" ships half the discipline and leaves the time-box and reviewer-count as implicit guesses.
- Time-boxes are visible. A time-box that is too short produces unverified claims; a time-box that is too long produces engagement-economics failures. 2-15 minutes per claim category is the range consistent with the engagement's week-10 budget.
- Escalation is explicit. "Cannot verify" has a stated disposition (drop, reformulate, flag) rather than silently shipping.

### 2.2 `worked-example.md` — policy applied to one draft paragraph

```markdown
# Worked example — policy applied to one sizing-model section

## Source paragraph (AI-assisted draft, pre-verification)

> European mutual insurers have grown gross written premium by 4.7%
> annually since 2019, outpacing joint-stock peers by 1.2 percentage
> points. The regulator's Solvency II review, effective 2026, raises
> capital requirements under Article 112 by an average of 11% across
> the segment. Meridian's current combined ratio of 93.4% is best in
> its peer group, which the Group CFO described as "a position we
> intend to defend". Three drivers of this outperformance are the
> group's underwriting discipline, its reinvestment in data
> capabilities, and its distribution mix. We project Meridian's
> combined ratio will improve a further 1.2 pts by FY28 under the
> recommended operating-model shape.

## Claim decomposition and verification

| # | Claim text (excerpt) | Category | Verification step | Disposition |
|---|---|---|---|---|
| 1 | "grown gross written premium by 4.7% annually since 2019" | Quantitative (Cat 1) | Primary source check against EIOPA insurance statistics; period explicit | **Rewritten.** EIOPA aggregate for mutual/co-op insurers is published quarterly; the 4.7% figure could not be reproduced from the primary source in the 5-minute box. The claim is rewritten as "grown in the mid-single-digit range annually since 2019 per EIOPA aggregate statistics" with the EIOPA statistics page cited. |
| 2 | "outpacing joint-stock peers by 1.2 percentage points" | Methodology comparison (Cat 5) | Both sides of the comparison must cite methodologically compatible primary sources | **Dropped.** EIOPA aggregates are not published with a mutual-vs-joint-stock split at the segment level the engagement needs. The comparison is removed from the deck and a note is added in the methodology appendix that the mutual-vs-joint-stock comparison would require a bespoke dataset not within the engagement's scope. |
| 3 | "the regulator's Solvency II review, effective 2026, raises capital requirements under Article 112 by an average of 11%" | Regulatory citation (Cat 4) + Quantitative (Cat 1) | Primary EUR-Lex check on the Solvency II Review (Directive (EU) 2025/2), the amended Article 112, and the 11% figure | **Rewritten.** EUR-Lex confirms the Solvency II Review was adopted and sets staged effective dates; the "Article 112" clause and the "11% average" figure as drafted do not match the consolidated text at the reading date. The claim is rewritten as "the Solvency II Review introduces changes to capital requirements with staged effective dates beginning in 2026, with sector-level impact estimates published by EIOPA in its 2025 impact assessment" and the EUR-Lex URL and EIOPA assessment URL are cited. |
| 4 | "Meridian's current combined ratio of 93.4%" | Quantitative (Cat 1) | Primary source: Meridian's own Q3 2025 reporting (client data room) | **Kept.** Ledger row: Meridian FY2025 Q3 pack, p. 14, combined ratio 93.4%. Author: analyst A. Reviewer: engagement manager B. Verified 2026-01-10. |
| 5 | "best in its peer group" | Methodology comparison (Cat 5) | Peer group named, comparison period named, both sides cite methodologically compatible sources | **Rewritten.** The peer group was not named in the draft and could not be reconstructed from the AI copilot's working trace. The claim is rewritten as "among the strongest in the self-defined peer group listed in Meridian's 2025 competitor benchmarking exercise" with the peer group and the benchmarking exercise cited in the methodology appendix. |
| 6 | 'the Group CFO described as "a position we intend to defend"' | Direct quote (Cat 2) | Primary transcript check; quote attributed to a specific CFO interview | **Kept.** Transcript: CFO interview 2025-12-18, line 42. The CFO has reviewed the quoted sentence and approved for external sharing 2026-01-08. Ledger logged. |
| 7 | "Three drivers of this outperformance are the group's underwriting discipline, its reinvestment in data capabilities, and its distribution mix." | Synthesis (Cat 8) | Per-driver citation or explicit framing as engagement-team judgment | **Reformulated.** The three drivers cannot each be traced to a single primary source; each is a composite of multiple interviews and desk research. The claim is reformulated as "The engagement team's synthesis of 18 interviews and the Q3 reporting pack identifies underwriting discipline, data-capability investment, and distribution mix as recurring themes behind recent outperformance" with the engagement principal named as the author of the synthesis. |
| 8 | "We project Meridian's combined ratio will improve a further 1.2 pts by FY28 under the recommended operating-model shape." | Forward-looking projection (Cat 7) | Projection is either a cited forecast or an engagement-team estimate with methodology | **Kept, with methodology.** The projection is an engagement-team estimate produced by the sizing model; the methodology appendix section 4.2 is cited and the projection horizon (FY28) and the assumption set (operating-model shape "C hybrid") are stated in the artifact. Ledger row: sizing model v2026-01-12, cell `OpModelImpact!H18`, methodology appendix §4.2. Author: analyst C. Reviewer: quant lead D. Verified 2026-01-12. |

## Paragraph after verification

> European mutual insurers have grown in the mid-single-digit range
> annually since 2019 per EIOPA aggregate statistics; a mutual-vs-
> joint-stock split at segment level is not available from the
> primary source and is not advanced as a finding. The Solvency II
> Review introduces changes to capital requirements with staged
> effective dates beginning in 2026; sector-level impact estimates
> are available from EIOPA's 2025 impact assessment. Meridian's
> current combined ratio of 93.4% (Q3 2025) is among the strongest
> in the self-defined peer group listed in its 2025 competitor
> benchmarking exercise — a position the Group CFO has described
> as "a position we intend to defend". The engagement team's
> synthesis of 18 interviews and the Q3 reporting pack identifies
> underwriting discipline, data-capability investment, and
> distribution mix as recurring themes behind recent outperformance.
> The sizing model projects a further 1.2 pts of combined-ratio
> improvement by FY28 under the recommended operating-model shape
> (methodology appendix §4.2; projection assumes shape C hybrid).

Two claims dropped, four rewritten, two kept. The after-verification
paragraph is less flashy than the before paragraph — and ships.
```

Notes on the worked example:

- The decomposition table shows the policy in operation. Every claim is classified; every classification maps to a time-boxed verification step; every verification step has a disposition (keep / rewrite / drop).
- Two claims are dropped. The engagement is more valuable because of the drops, not despite them. A deck that advances only the claims the engagement can defend is a deck a partner can sign.
- The reformulated synthesis statement names the engagement principal. Judgment calls are not laundered through "we project"; they are attributed to a named human whose reputation backs them.

### 2.3 `review-checklist.md` — the two-minute before-send gate

```markdown
# Before-send review checklist — Meridian engagement artifacts

The reviewer-of-record runs this checklist before any artifact crosses
to a client-visible status. The checklist is two minutes; the policy
itself is enforced during drafting. This is a gate, not a re-review.

## For every artifact

- [ ] Every claim in the artifact has a ledger row (spot-check 5
      claims; reject if any sampled claim is missing a row)
- [ ] No ledger row carries an open verification status; no row is
      past its time-box without disposition
- [ ] Every direct quote has a transcript line or URL + substring
      confirmation and a speaker sign-off status of "received" or
      "waived"
- [ ] Every regulatory citation points to EUR-Lex or the agency's
      own page; no citation points to a secondary explainer
- [ ] Every comparison (Category 5) has a reviewer-comparability
      note in the ledger
- [ ] Every synthesis statement (Category 8) either decomposes to
      verified lower-level facts or names an engagement-team
      judgment author
- [ ] The artifact's provenance footer carries drafted-by,
      reviewed-by, review date, and sources per the mod-109/04
      sign-off chain
- [ ] No unresolved `<!-- research-pending: ... -->` HTML-comment
      markers remain in the artifact
```

Notes on the checklist:

- Eight items. The checklist is not the policy restated; it is the subset of policy items that must be verified at the gate, not during drafting.
- Spot-check rather than re-verify. The reviewer-of-record samples five claims to confirm the policy was applied; the policy itself is the discipline, not the checklist.
- The `<!-- research-pending: ... -->` marker is the gating signal for any claim the engagement team could not verify. A marker in the artifact at gate time blocks send.

---

## Implementation

The learner implements the per-category verification policy for one real engagement. Concretely:

1. **Classify the engagement's artifact surface.** Name the artifact types the engagement produces (decks, models, interview synthesis documents, memos). The policy must cover all of them.
2. **Draft the category taxonomy (§2.1).** Five to ten categories. Each category covers a claim type the engagement's AI copilot actually produces; categories that never appear in the engagement's drafts are not worth defining.
3. **Write the per-category rule.** Four fixed fields per category: source-type requirement, number of independent reviewers, ledger fields, time-box. A rule that omits any of the four fields is incomplete.
4. **Write the escalation rule.** What happens when a claim cannot be classified, cannot be verified in the time-box, or reaches the client-visible boundary without a complete record.
5. **Work the policy on a real draft paragraph (§2.2).** Five to ten claims in one paragraph; each classified, each verified, each with a disposition (keep / rewrite / drop). Show the before and after.
6. **Write the review-of-record checklist (§2.3).** One page; a two-minute gate; items are gating subset of the policy, not the policy restated.
7. **Pilot the policy for one working session.** Run the policy through a full morning of drafting on the engagement. Record which categories took longer than the time-box, which categories never appeared, and which categories produced the most disposition work. Revise time-boxes accordingly before the policy is formally adopted.
8. **Publish and version.** The policy is owned by the engagement principal; the engagement's workstream leads enforce. Versioning follows the engagement's own change-control; material changes mid-engagement are notified to the quality reviewer and recorded in the engagement log.

A learner implementation is ready to adopt when the taxonomy covers the artifact surface, every category has a four-field rule with a time-box, the escalation rule is explicit, the worked example shows real dispositions (not all "kept"), the checklist fits in two minutes, and the policy has been piloted on at least one half-day of real drafting before being pushed to the full team.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **Category taxonomy has 5 to 10 categories.** Fewer than five collapses distinct failure modes into one rule; more than ten is unmaintainable in a 10-week engagement. Quantitative, direct quotes, regulatory citations, and synthesis statements must be among them.
2. **Every category has all four rule fields filled.** Source-type requirement, number of independent reviewers, ledger fields, time-box. A missing field fails the category.
3. **Source-type requirement names primary sources explicitly.** "Reliable source" fails; "EUR-Lex for EU instruments; EIOPA for insurance supervisory guidance; the client's own data room for client data" passes.
4. **Reviewer counts are specific.** "Double-check" fails; "one author + one independent reviewer, not the author's manager" passes.
5. **Time-boxes are given in minutes.** Numeric time-boxes are enforceable; qualitative ones ("quick check") are not.
6. **Ledger fields enumerate what gets logged.** The learner names the columns in the ledger, not just "log the verification".
7. **Escalation rule covers three cases.** Unclassifiable claims, time-box exceeded, claim reaches client-visible boundary without complete record. All three must have a stated disposition.
8. **Worked example has at least one keep, one rewrite, and one drop.** A worked example in which every claim is "kept" has not exercised the policy and does not show the learner can run the discipline through to its uncomfortable end.
9. **The worked-example paragraph shows the before and the after.** Before is the AI-assisted draft; after is the shipped paragraph. A decomposition table alone does not show the discipline.
10. **The review-checklist is one page.** More than one page signals the checklist has become a re-review rather than a gate.
11. **Regulatory citations in the worked example point to primary sources.** EUR-Lex, agency sites, standards bodies. Secondary coverage is not acceptable as the cited source even in the worked example.
12. **Synthesis statements in the worked example name a judgment author.** Either per-driver citations or a named human author of the judgment.
13. **No unresolved `<!-- research-pending: ... -->` HTML-comment markers remain in the submission.** The marker is a gate; if it is present at submission, the solution is not ready.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 18+/26 with no zero in dimensions 1, 2, 7, 8, or 11.

| # | Dimension | 0 = absent | 1 = shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Taxonomy covers failure modes** | Fewer than 5 categories | 5-10 categories but misses quantitative, quotes, regulatory, or synthesis | 5-10 categories including quantitative, direct quotes, regulatory, synthesis; each category tied to a known AI-copilot failure mode |
| 2 | **Rule completeness** | Missing one or more of the four rule fields on any category | All four fields filled but one is generic ("as needed") | Source-type, reviewer-count, ledger fields, and numeric time-box all specific per category |
| 3 | **Primary-source explicitness** | "Reliable source" | Primary-source class named | Specific primary source URLs or agency names per category |
| 4 | **Reviewer-independence specified** | Count only ("two reviewers") | Count + independence stated | Count, independence stated, and reviewer identity role defined per category |
| 5 | **Time-boxes numeric** | No time-boxes | Qualitative time-boxes | Minutes per claim per category |
| 6 | **Ledger fields enumerated** | "Log the verification" | Partial field list | Full column list per category including source URL and reviewer identity |
| 7 | **Escalation rule covers 3 cases** | No escalation rule | 1-2 cases covered | All three cases (unclassifiable, time-box exceeded, incomplete-at-boundary) with explicit disposition |
| 8 | **Worked example has keeps + rewrites + drops** | All kept | Mix but no drops | At least one keep, one rewrite, one drop; each with a stated reason tied to the policy |
| 9 | **Worked example shows before and after** | Decomposition only | After only | Both; the after paragraph is visibly shorter or more cautious than the before |
| 10 | **Regulatory citations primary** | Secondary blogs | Mixed | EUR-Lex / agency pages exclusively |
| 11 | **Synthesis names a judgment author** | Synthesis presented as passive truth | Partial attribution | Every synthesis either decomposes to verified facts or names the engagement team's judgment author |
| 12 | **Checklist is one-page** | Over two pages | ~1.5 pages | One page; two-minute read |
| 13 | **No unresolved markers at submission** | Multiple markers | One marker | Zero markers |

Score template:

```
Taxonomy covers failure modes        /2
Rule completeness                    /2
Primary-source explicitness          /2
Reviewer-independence specified      /2
Time-boxes numeric                   /2
Ledger fields enumerated             /2
Escalation rule covers 3 cases       /2
Worked example has keeps+rewrites+drops /2
Worked example shows before/after    /2
Regulatory citations primary         /2
Synthesis names judgment author      /2
Checklist is one-page                /2
No unresolved markers at submission  /2
                                    ────
Total                               /26
```

---

## 5. Common mistakes

- **Writing a policy that only names source types.** A policy that says "cite a primary source" without reviewer-count, ledger fields, and a time-box ships half the discipline. Reviewers do not know how many of them must have initialed the claim; the ledger does not know which columns to carry; the engagement does not know when to stop verifying and start shipping.
- **Treating "the copilot said it" as weak evidence.** The policy's default posture is that the copilot's output is zero evidence until a human has read a primary source. Any rule phrasing that treats model output as tentative-but-usable evidence will produce a policy that, in practice, ships model output with no primary source.
- **Omitting the synthesis category.** Synthesis statements are the category that most often reaches a Group ExCo deck unverified because each lower-level fact seems defensible individually and the synthesis-level claim is the one that actually carries the recommendation. A policy without an explicit synthesis category will miss this class.
- **Time-boxes that are too short or absent.** A 1-minute time-box on a regulatory citation produces unverified citations; a missing time-box produces either unverified citations or a verification pass that consumes the engagement's week-10 budget.
- **Over-defining the taxonomy.** More than ten categories is unmanageable in a 10-week engagement. The right ceiling is the smallest taxonomy that covers the engagement's actual AI-copilot failure modes.
- **Reviewer-independence by hierarchy.** The author's manager is not an independent reviewer; a peer from a different workstream is. Policies that specify "a senior reviewer" without ruling out hierarchy will collapse into rubber-stamping.
- **No worked example.** The policy without a worked example is aspirational. The worked example is where the time-boxes, the source types, and the escalation rule meet a real draft paragraph for the first time; without it, the policy has not been pressure-tested.
- **The review checklist is the policy restated.** The checklist is a gate, not a re-review. If the reviewer-of-record is expected to re-verify every claim at the gate, the policy has failed during drafting. The checklist's job is to confirm that the policy was applied, not to run it again.
- **Dropping claims is treated as a loss.** The two claims dropped in the worked example are the policy working. A deck that ships only defensible claims is more valuable to the client than a deck that includes two impressive-sounding but unverifiable ones. Learners who refuse to drop claims produce decks that collapse on the client's first question.
- **Policy is drafted in week one and never revisited.** The pilot step is non-optional. Run the policy on one morning of real drafting before pushing it to the full team, revise the time-boxes based on what was actually hit, and then publish.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0).** The per-category verification discipline instantiates `MEASURE-2.3` (AI system performance and trustworthiness are evaluated), `MEASURE-2.5` (the AI system to be deployed is evaluated for validity and reliability), and `MANAGE-4.1` (post-deployment AI system monitoring plans are implemented). The policy is the engagement-scale instantiation of these functions for a consulting workflow where the AI system is a copilot and the "deployment" is a draft reaching a client. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** The policy's default posture ("copilot output is draft hypothesis until a human + primary source confirm it") is the engagement-workflow compensating control for `ML09` Output Integrity Attack. Fabricated figures, misquoted humans, and half-right regulatory citations are the consulting-workflow equivalent of an output-integrity failure; the per-category policy is the engagement-level control that keeps those failures from reaching a client artifact. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** The quote and synthesis categories draw on ATLAS's documented LLM failure modes (hallucinated content, misattribution, and over-confident synthesis). The policy's time-boxed independent-reviewer discipline is one practitioner-level mitigation against those failure modes in a consulting context. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- The engagement's actual artifact surface — which decks, models, and memos are in scope for the policy.
- The engagement's actual AI-copilot failure modes — which categories to include, which to merge, which to drop.
- The engagement principal's name as policy owner and the workstream leads' names as day-to-day enforcers.
- The engagement's provenance-ledger format (the column names the policy references in each per-category rule).

Chapter cross-references (from the learning repo):

- [`mod-109/01`](../../../../ai-augmented-consultant-learning/lessons/mod-109-honest-uncertainty-and-anti-hallucination/01-per-category-verification-and-the-provenance-ledger.md) — the category taxonomy and ledger discipline this exercise instantiates.
- [`mod-106/05`](../../../../ai-augmented-consultant-learning/lessons/mod-106-ai-augmented-deliverable-craft/05-deliverable-provenance-and-the-reviewer-of-record.md) — the reviewer-of-record discipline the policy relies on at the shipping gate.
- [`mod-109/04`](../../../../ai-augmented-consultant-learning/lessons/mod-109-honest-uncertainty-and-anti-hallucination/04-sign-off-chain-and-provenance-ledger.md) — the sign-off chain and ledger that Exercise 04 instantiates and that this policy's reviewer-of-record writes into.
