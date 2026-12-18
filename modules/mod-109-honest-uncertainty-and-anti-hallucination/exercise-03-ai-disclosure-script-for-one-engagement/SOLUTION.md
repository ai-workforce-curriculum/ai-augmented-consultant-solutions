# Exercise 03 — AI-Disclosure Script for One Engagement — Solution

> Reference solution for `mod-109-honest-uncertainty-and-anti-hallucination/exercise-03-ai-disclosure-script-for-one-engagement`.
>
> This is a **design exercise with a runnable artifact**. The learner's deliverable is a complete AI-disclosure script for one specific engagement: the paragraph the engagement opens with at kickoff, the standing reminder at interim milestones, the paragraph that lands in the final share-out and the deliverable's provenance footer, and the fallback script for the client who asks "are you using AI for this?" on day three in the hallway. Grade the script on whether any member of the engagement team, on any day of the engagement, can deliver the right paragraph in context without improvising.

---

## 1. Solution overview

Client AI disclosure is a workflow problem, not a comms problem. Most engagements fail the disclosure test not by concealing AI use but by having each team member describe the AI posture slightly differently across the ten-week window — the kickoff paragraph the partner delivered on Monday drifts by Wednesday's analyst stand-up, drifts again in the week-four interim read, and is a different sentence by the time the client asks in the elevator on week six. The script is the single source of truth that keeps the disclosure consistent across humans, moments, and channels.

The script has five elements that make it well-formed:

1. **A kickoff paragraph** that lands in the first client meeting, names the engagement's AI posture concretely (which tools at which tier, which data classes are in scope, which are out), ties the posture to the engagement's vendor read (Exercise mod-108/01) and client-facing policy exhibit (mod-108/03), and names what the client is being asked to acknowledge. Two to four sentences.
2. **A standing one-sentence reminder** that the engagement delivers at every interim milestone (status calls, interim reads, workshop opens, model walkthroughs). The reminder keeps the kickoff posture live without re-running the kickoff.
3. **A final-share-out paragraph** that lands in the recommendation deck and in the engagement's closing letter. This paragraph names the verification posture, the provenance ledger, and the named humans who signed off on the deliverable.
4. **A provenance-footer line** that lands in every deliverable (deck page, memo, model tab). One line, read in three seconds, that names "drafted with AI assistance, verified per engagement policy by [named reviewer] on [date]".
5. **A fallback script for ad-hoc disclosure moments** — the hallway question, the surprise board attendee, the junior client-team member who missed kickoff. Three scripts: the 15-second answer, the one-paragraph answer, and the "I'll share the policy exhibit" answer.

Five AI-specific failure modes the discipline targets:

- **Drift across humans.** The engagement principal delivers one paragraph at kickoff; the analyst delivers a materially different paragraph at the Week-2 stand-up. The script retires the drift by giving every team member the same paragraph for every occasion.
- **Vagueness.** "We use AI responsibly" is not a disclosure; it is a slogan. The script uses specific nouns (Claude Enterprise, ZDR on, EU region, the firm's verification policy) because specific nouns are what a client's privacy officer needs to raise or close concerns.
- **Over-caveating.** The opposite failure: a kickoff paragraph that runs to four minutes and includes every control the engagement has considered. Over-caveating signals the engagement is defensive about AI use and depletes the client's attention budget. Two to four sentences at kickoff.
- **Disclosure as a one-time event.** Kickoff disclosure without standing reminders turns into "I don't remember if you mentioned AI". The one-sentence reminder re-establishes the frame at each milestone without re-running kickoff.
- **No fallback for ad-hoc moments.** The hallway question, the surprise attendee, the regulator's observer who joins a meeting half-way through. Without a fallback script, the first team member asked improvises, and the improvisation becomes the client's new mental model.

This solution carries the technique on a worked example — a disclosure script for the **Meridian Mutual Holdings** 10-week Group Transformation strategy engagement. The script carries the engagement from Week 0 (kickoff) through Week 10 (ExCo recommendation), is delivered verbatim by five named team members across eight scheduled milestones, and has three fallback variants for ad-hoc moments.

The discipline instantiates **NIST AI RMF** `GOVERN-5.2` (processes to enable AI actors to prioritise and share information about risks and benefits) and `GOVERN-1.1` (legal and regulatory requirements involving AI are understood, managed, and documented) at the engagement scale. The script is the operational control that makes the client's acknowledgement of AI use documented and auditable. Where the engagement's client sits under the EU AI Act, the kickoff paragraph is also the artefact that records the client's informed acknowledgement of AI-assisted deliverables; the script's precision on "Claude Enterprise, ZDR on, EU region" is what lets the engagement's client principal confirm that acknowledgement was given.

---

## 2. Worked answer

### 2.1 `disclosure-script.md` — the full script, all five moments

```markdown
# AI-disclosure script — Meridian Mutual Holdings engagement
# Engagement window: 2026-01-05 → 2026-03-16
# Script owner: engagement principal A
# Day-to-day enforcement: engagement manager B
# Script version: v2 (revised 2026-01-19 after Week-2 CFO feedback)

Scope. This script is the single source of truth for how the
engagement team discloses AI use to the Meridian client. Every
scheduled client-facing moment opens with the paragraph specified
below; every ad-hoc moment uses one of the fallback scripts. Any
team member tempted to improvise a different version of the
disclosure is expected to return to this file and use the version
on record.

## 2.2 Kickoff paragraph — delivered 2026-01-05 at engagement kickoff

Audience. Group CFO, Group Head of Strategy, Group CRO, Group
Privacy Officer, Group General Counsel delegate.
Delivered by. Engagement principal A.
Duration. 60-90 seconds.

Script (verbatim):

> We want to open with how we'll be using AI on this engagement,
> because it affects the data posture and the pace we can hold.
> We use Claude Enterprise, on our firm's tenant, with
> Zero-Data-Retention on and EU-region data processing. The
> engagement will see three data classes with the copilot:
> public research; our own working notes and prompt libraries;
> and the engagement's shared workpapers, which include
> anonymised interview notes and the drafts of the deliverables.
> Customer PII and Solvency II QRT data are out of scope for AI
> processing on this engagement. Every quantitative figure, every
> direct quote, every regulatory citation, and every synthesis
> statement that lands in your deliverables is verified per our
> firm's per-category verification policy by a named human
> reviewer whose sign-off is on the provenance ledger we will
> share with you at mid-engagement. The AI-use policy exhibit
> attached to today's kickoff pack is the standing document on
> this; please route any concern to [Group Privacy Officer] as
> the designated client-side counterpart, and we'll resolve it
> within one business day.

Checklist for delivery:
- [ ] Attach the AI-use policy exhibit to the kickoff pack before
      the meeting
- [ ] Open with this paragraph; do not shorten or skip
- [ ] Pause after delivery for any client question; log any
      question in the engagement log
- [ ] Confirm in the kickoff minutes that the paragraph was
      delivered verbatim

## 2.3 Standing one-sentence reminder — delivered at every interim milestone

Occasions:
- Weekly status call (every Thursday)
- Mid-engagement interim read (Week 5, 2026-02-05)
- Workshop opens (any workshop module inside the engagement)
- Model walkthrough sessions
- Any demo where AI runs live (see Exercise 02 pre-flight)

Delivered by. The team member leading the moment.
Duration. 10-15 seconds.

Script (verbatim):

> As we covered at kickoff and have in the AI-use policy exhibit,
> the deliverables you're seeing are drafted with Claude
> Enterprise assistance and verified per our firm's per-category
> verification policy; the provenance ledger is current and
> available on request.

Checklist for delivery:
- [ ] Open the moment with the sentence; one sentence, not three
- [ ] If any client asks a follow-up, use fallback script §2.6
      for the paragraph response; do not improvise
- [ ] If the moment is a live demo, the demo's pre-flight disclosure
      posture (Exercise 02 §2.1) overrides this reminder for the
      duration of the demo

## 2.4 Final-share-out paragraph — delivered at Week-10 Group ExCo

Audience. Group ExCo (Group CEO, Group CFO, Group COO, Group
CRO, Group Head of Strategy, Group HR Director, Group General
Counsel, Group Privacy Officer).
Delivered by. Engagement principal A (opening of the recommendation
section of the deck).
Duration. 90-120 seconds.

Script (verbatim):

> Before we walk the recommendation, two sentences on how the
> deliverable was built. The analysis in this pack was produced
> with Claude Enterprise copilot assistance across the engagement
> window, on our firm's tenant with Zero-Data-Retention on and
> EU-region data processing; customer PII and Solvency II QRT
> data were out of scope for AI processing throughout. Every
> quantitative figure, every direct quote, every regulatory
> citation, and every synthesis statement in this pack has been
> verified against the engagement's per-category verification
> policy by a named human reviewer; the provenance ledger with
> per-claim reviewer sign-offs is linked from the back of the
> pack. The deliverable's provenance footer names, per page, who
> drafted and who signed off. Our firm's Quality Partner [name]
> has reviewed the pack and signed the firm-side quality letter
> that is attached as an annex; the engagement principal
> [name] has signed the engagement-side sign-off letter in the
> same annex.

Checklist for delivery:
- [ ] Confirm the provenance ledger link is live in the pack
- [ ] Confirm the Quality Partner's quality letter is in the annex
- [ ] Confirm the engagement principal's sign-off letter is in the
      annex
- [ ] Open the ExCo recommendation section with this paragraph;
      do not fold the disclosure into the recommendation itself

## 2.5 Provenance-footer line — lands on every deliverable artifact

Occasions. Every deck page footer; every memo cover; every model
worksheet title block; every workshop pre-read and post-read pack.

Delivered by. Visible on the artifact; no spoken delivery required.

Line (verbatim):

> Drafted with Claude Enterprise assistance (ZDR on, EU region) by
> [named author] on [date]; verified per firm per-category
> verification policy by [named reviewer] on [date]; engagement
> principal sign-off: [name] on [date]. Provenance ledger:
> [link to ledger entry].

Rules for the footer:
- Every placeholder in [square brackets] is resolved to a specific
  human and a specific date before the artifact ships. "The team"
  is not a named author.
- The link to the ledger entry points to the specific row for the
  artifact, not to the top of the ledger.
- Where the artifact is a single slide inside a larger deck, the
  footer lands at deck level and the per-slide provenance is in
  the ledger.

## 2.6 Ad-hoc fallback scripts — the hallway, the surprise, the missed kickoff

Three scripts. Pick by situation.

### Fallback A — the 15-second answer (hallway, elevator, coffee)

Trigger. A client-side human asks informally "are you using AI for
this?" outside a scheduled moment.
Delivered by. Any team member.

Script (verbatim):

> Yes — we use Claude Enterprise, on our firm's tenant with ZDR
> on and EU-region data processing. Every claim in your
> deliverables is verified by a named human against our firm's
> verification policy, and the provenance is in the ledger we
> shared at kickoff. Happy to walk through the policy exhibit if
> that would help — I can send it to you now.

### Fallback B — the one-paragraph answer (follow-up question, steering sub-committee)

Trigger. A client-side human (the Group Privacy Officer, a steering
member, a board observer) asks a substantive follow-up on the
engagement's AI posture.
Delivered by. Engagement principal A or engagement manager B.

Script (verbatim):

> The engagement uses Claude Enterprise for drafting, synthesis,
> and modelling support, on the firm's tenant with ZDR on and EU
> region pinned; the tier and the firm's data-processing
> commitments are in the AI-use policy exhibit we attached at
> kickoff. Customer PII and Solvency II QRT data are out of
> scope; the engagement team is responsible for keeping those
> out of any copilot conversation. Every quantitative figure,
> direct quote, regulatory citation, and synthesis statement in
> the deliverables is verified by a named human reviewer against
> the firm's per-category verification policy; the provenance
> ledger carries the per-claim reviewer sign-offs. If you have a
> specific concern about any claim, we can resolve it against
> the ledger within a business day.

### Fallback C — the policy-exhibit hand-off (board observer, regulator, late-joining stakeholder)

Trigger. A client-side human (the Group General Counsel, a
regulator-adjacent observer, a stakeholder who missed kickoff)
asks for the formal posture.
Delivered by. Engagement principal A.

Script (verbatim):

> The engagement's full AI-use posture is in the AI-use policy
> exhibit we attached to the kickoff pack and to the engagement
> letter. I'll resend it now and I'll ask [Group Privacy
> Officer] to confirm receipt on both sides; if you'd like a
> 20-minute walk-through with me and [Group Privacy Officer] on
> the exhibit, I can set that up this week.

Checklist for all fallbacks:
- [ ] Any fallback delivery is logged in the engagement log the
      same day (date, time, who asked, which fallback used)
- [ ] If Fallback C is used, the policy exhibit resend is
      confirmed in writing to the Group Privacy Officer
- [ ] If any fallback is used with a board observer or regulator-
      adjacent person, the engagement principal is informed the
      same day

## 2.7 Script review rule

The script is reviewed at Week 2 after the first interim read, and
at Week 7 before the final push. Any revision replaces the version
in this file and bumps the version number. All team members are
expected to work from the latest version only.

Version history:
- v1: 2026-01-02 (drafted by engagement principal A; reviewed by
  firm's Quality Partner E; approved for kickoff)
- v2: 2026-01-19 (revised after Week-2 CFO feedback that the
  kickoff paragraph was too technical; current)
```

Notes on the script:

- Five moments, each with a verbatim paragraph and a delivery checklist. "Deliver the kickoff" is not a disclosure; the verbatim paragraph above is.
- The kickoff paragraph names Claude Enterprise, ZDR, EU region, and the specific data classes in scope. A paragraph that says "we use AI responsibly" fails the specificity test.
- The standing reminder is one sentence. The engagement can carry the discipline across Thursdays for ten weeks only if the Thursday sentence is one sentence, not a re-run of kickoff.
- The final-share-out paragraph names the Quality Partner and the engagement principal sign-off letters. The provenance is not a claim; it is a document the client can open.
- Three fallbacks (15 seconds, one paragraph, policy-exhibit hand-off). The 15-second fallback is the one any team member can deliver in a hallway; the policy-exhibit hand-off is the one that goes to a regulator-adjacent observer.
- The version-history lines show the script is maintained. v1 at kickoff; v2 after Week-2 feedback. A disclosure script without a version history has either never been pressure-tested or is being rewritten ad-hoc every week.

### 2.8 `delivery-log.md` — who delivered what, when

```markdown
# Delivery log — AI-disclosure script, Meridian engagement

| # | Date | Moment | Script used | Delivered by | Audience | Notes |
|---|---|---|---|---|---|---|
| 1 | 2026-01-05 | Engagement kickoff | §2.2 Kickoff paragraph | Engagement principal A | Group CFO, CRO, Head of Strategy, Privacy Officer, GC delegate | Delivered verbatim; Privacy Officer requested a copy of the policy exhibit before end of day; delivered 2026-01-05 16:00. |
| 2 | 2026-01-12 | Week-1 Thursday status | §2.3 Standing reminder | Engagement manager B | Head of Strategy + working team | Delivered verbatim. |
| 3 | 2026-01-19 | Week-2 Thursday status | §2.3 Standing reminder | Analyst C | Head of Strategy + working team | Delivered verbatim; CFO joined half-way and asked a follow-up. Fallback B delivered by engagement manager B joining the call. v2 script revision triggered. |
| 4 | 2026-01-20 | Script revision | — | Engagement principal A | Internal team | v2 published; all team members confirmed read and understood by 2026-01-20 EOD. |
| 5 | 2026-01-26 | Week-3 Thursday status | §2.3 Standing reminder (v2) | Engagement manager B | Full steering sub-committee | Delivered verbatim. |
| 6 | 2026-02-02 | Week-4 Thursday status | §2.3 Standing reminder | Analyst D | Head of Strategy + working team | Delivered verbatim. |
| 7 | 2026-02-05 | Week-5 interim read | §2.3 Standing reminder + Exercise 02 §2.1 demo charter | Engagement principal A | Group CFO, CRO, Head of Strategy | Delivered verbatim; demo ran per pre-flight. |
| 8 | 2026-02-12 | Hallway question | Fallback A | Analyst C | Group COO (ad hoc) | Delivered verbatim; policy exhibit sent to COO 2026-02-12 15:30; engagement principal informed same day. |
| 9 | 2026-02-19 | Board observer joined steering | Fallback C | Engagement principal A | Group non-executive director joined steering mid-meeting | Delivered verbatim; 20-minute walk-through with Group Privacy Officer booked 2026-02-23. |
| 10 | 2026-03-16 | Group ExCo recommendation | §2.4 Final share-out | Engagement principal A | Group ExCo | Delivered verbatim; provenance ledger link verified live; Quality Partner's letter in annex; sign-off letter in annex. |
```

Notes on the delivery log:

- Ten rows across a 10-week engagement. The log carries proof that the script was used, not just written.
- The Week-2 fallback B delivery triggered a v2 revision. The script is revised when delivery feedback shows the kickoff paragraph did not land as intended; the revision is logged with a date.
- The hallway and board-observer entries show the fallbacks used in anger. A disclosure script that was never tripped by an ad-hoc moment over ten weeks has either had unusually quiet client-team behaviour or is not logging its ad-hoc moments.

---

## Implementation

The learner implements the disclosure script for one real engagement. Concretely:

1. **Name the engagement.** Specific client, specific window, specific scope. "An engagement in healthcare" fails; "Meridian Mutual 10-week Group Transformation engagement, 2026-01-05 → 2026-03-16" passes.
2. **Write the kickoff paragraph (§2.2).** Two to four sentences. Specific tools, specific tier, specific data classes, specific out-of-scope exclusions, specific client-side counterpart for concerns. Verbatim.
3. **Write the standing one-sentence reminder (§2.3).** One sentence. Delivered at every interim milestone. The sentence must reference the kickoff posture and the verification policy explicitly.
4. **Write the final-share-out paragraph (§2.4).** 90-120 seconds. Names the Quality Partner, the engagement principal, the provenance ledger, and the sign-off letters.
5. **Write the provenance-footer line (§2.5).** One line on every artifact. Every placeholder resolves to a specific human and a specific date.
6. **Write the three fallbacks (§2.6).** 15-second, one-paragraph, policy-exhibit hand-off. Each is verbatim; each has a specific trigger.
7. **Write the version-review rule (§2.7).** When the script is reviewed, by whom, and how revisions are propagated to the team.
8. **Maintain a delivery log (§2.8)** from the first day of the engagement. Every scheduled delivery, every ad-hoc delivery, every revision. The log is the proof the script was used.
9. **Confirm the script against the vendor read (mod-108/01) and the policy exhibit (mod-108/03).** The script's specific nouns (tool, tier, data classes) must match the engagement's signed documents; a script that diverges is the thing the client will catch at Week 6.

A learner implementation is ready when the kickoff paragraph is verbatim and specific, the standing reminder is one sentence, the final share-out carries the Quality Partner's letter reference, the provenance footer resolves every placeholder, three fallbacks cover hallway / substantive follow-up / regulator-adjacent moments, a version-review rule is in place, and the delivery log has at least the kickoff row filled.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **Engagement is named specifically.** Client name, window, scope. A generic "healthcare engagement" fails the specificity test and the downstream kickoff paragraph will not have the nouns to sit on.
2. **Kickoff paragraph is two to four sentences.** Longer than four sentences depletes the client's attention; shorter than two misses one of the required nouns.
3. **Kickoff names tool + tier + region + ZDR posture.** "An LLM" fails; "Claude Enterprise, firm tenant, ZDR on, EU region" passes.
4. **Kickoff names data classes in scope and out of scope.** A paragraph that does not say what AI will NOT see is incomplete; the "out of scope" nouns are the ones the client's privacy officer uses to raise or close concerns.
5. **Kickoff names a client-side counterpart for concerns.** "The client team" fails; "the Group Privacy Officer" passes.
6. **Standing reminder is one sentence.** More than one sentence turns the Thursday open into a re-kickoff; less than that misses the posture.
7. **Final share-out names the Quality Partner and the sign-off letter.** The provenance is a document the client can open, not a claim.
8. **Provenance footer resolves every placeholder.** "Drafted by the team" fails; "Drafted by analyst C on 2026-02-12" passes.
9. **Three fallbacks present.** 15-second, one-paragraph, policy-exhibit hand-off. A fallback deck with only one script leaves the engagement improvising on two of the three ad-hoc triggers.
10. **Each fallback has a specific trigger.** "Ad-hoc question" fails; "the Group Privacy Officer or a steering member asks a substantive follow-up" passes.
11. **Version-review rule names dates and reviewers.** A script without a review rule will drift; a rule that says "we'll review as needed" is not a rule.
12. **Delivery log is populated.** At least the kickoff row filled at submission; the log shape is in place for the remaining weeks.
13. **No unresolved `<!-- research-pending: ... -->` HTML-comment markers remain.** A marker in the script blocks delivery.

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 20+/28 with no zero in dimensions 2, 3, 4, 6, or 9.

| # | Dimension | 0 = absent | 1 = shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Engagement named specifically** | "An engagement" | Named without window/scope | Named with client, window, scope |
| 2 | **Kickoff paragraph length and specificity** | Vague slogan | 2-4 sentences but generic nouns | 2-4 sentences, names tool, tier, region, ZDR posture |
| 3 | **Kickoff names data classes in scope AND out of scope** | Neither | In-scope only | Both, with specific categories |
| 4 | **Kickoff names client-side counterpart** | "The client" | Role named | Specific role identifiable to a single human (Group Privacy Officer) |
| 5 | **Kickoff names verification posture** | No mention | Verification mentioned generically | Names the firm's per-category verification policy and provenance ledger |
| 6 | **Standing reminder is one sentence** | More than two sentences | Two sentences | One sentence that ties to kickoff + verification |
| 7 | **Final share-out names Quality Partner + sign-off letter** | Neither | One of two | Both; names the annex location |
| 8 | **Provenance footer resolves placeholders** | Footer absent | Footer with unresolved placeholders | Every placeholder resolved to specific human and date |
| 9 | **Three fallbacks present** | One or none | Two of three | All three (15-sec, one-para, policy-exhibit hand-off) |
| 10 | **Each fallback has a specific trigger** | No triggers | Generic triggers | Specific triggers mapping to specific stakeholder types |
| 11 | **Fallbacks are verbatim first-person** | Third-person description | First-person but not verbatim | Verbatim, delivered in 15/60/90 seconds |
| 12 | **Version-review rule present** | No rule | Rule but no dates/reviewers | Dates + reviewers + propagation rule |
| 13 | **Delivery log populated at submission** | Empty log | Kickoff row only | Kickoff row + at least one other row (reminder or fallback) |
| 14 | **No unresolved markers at submission** | Multiple | One marker | Zero markers |

Score template:

```
Engagement named specifically             /2
Kickoff length and specificity            /2
Kickoff names data classes in/out         /2
Kickoff names client-side counterpart     /2
Kickoff names verification posture        /2
Standing reminder is one sentence         /2
Final share-out names QP + sign-off       /2
Provenance footer resolves placeholders   /2
Three fallbacks present                   /2
Each fallback has specific trigger        /2
Fallbacks verbatim first-person           /2
Version-review rule present               /2
Delivery log populated at submission      /2
No unresolved markers at submission       /2
                                         ────
Total                                    /28
```

---

## 5. Common mistakes

- **Writing a disclosure essay instead of a script.** The deliverable is a verbatim paragraph to be delivered in context, not an essay about the engagement's AI philosophy. A paragraph that cannot be read aloud in 60 seconds is too long.
- **Vagueness as safety.** "We use AI responsibly" feels safe to write and lands with the client as nothing. The specific nouns (Claude Enterprise, ZDR on, EU region, Zero Data Retention) are what let the client's privacy officer close concerns. Vagueness is the opposite of safety; it leaves the client building their own picture of what you are doing.
- **Kickoff that runs four minutes.** The engagement wants the client to acknowledge the AI posture and move on. A four-minute kickoff on AI signals the engagement is defensive about AI use; two to four sentences is the right weight.
- **No standing reminder.** The one-sentence Thursday reminder is what keeps disclosure a live feature of the engagement. Without it, the Week-6 hallway question lands with a client who does not remember the kickoff paragraph, and the ad-hoc fallback carries the whole load.
- **Final share-out that re-runs kickoff.** The ExCo paragraph is not the kickoff paragraph again. The ExCo paragraph names the Quality Partner's letter, the engagement principal's sign-off letter, and the provenance ledger — documents the ExCo can open. The kickoff paragraph names the posture before anything was built; the ExCo paragraph names the trace of what was built.
- **Provenance footer with unresolved placeholders.** "Drafted by the team" is not a sign-off; it is a shrug. Every placeholder resolves to a specific human and a specific date before the artifact ships.
- **Only one fallback script.** The 15-second hallway script is not enough for a Group General Counsel asking about regulatory posture; the policy-exhibit hand-off is not appropriate for a casual question in the elevator. Three fallbacks map to three distinct stakeholder types.
- **Fallbacks written in third person.** "The team member would explain..." is a description; the script is the first-person paragraph the team member actually says. If the deliverable is written in third person, no team member will deliver it under pressure.
- **Script drafted at kickoff and never revised.** The v2 revision after the Week-2 CFO feedback is the discipline working. A script that was perfect in Week 0 and still perfect in Week 10 was probably not pressure-tested against real delivery.
- **Delivery log that is not maintained.** The log is the proof that the script was used. An empty log at Week 8 means the engagement either skipped disclosures (bad) or skipped logging them (also bad, because without the log there is no record that the client was informed).

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0).** The disclosure script instantiates `GOVERN-5.2` (processes to enable AI actors to prioritise and share information about risks and benefits) and `GOVERN-1.1` (legal and regulatory requirements involving AI are understood, managed, and documented) at the engagement scale. The kickoff paragraph is the engagement's GOVERN-1.1 artefact for client acknowledgement; the delivery log is the audit trail. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** The script's specificity on tool, tier, region, and data classes is the engagement-level documentation that supports downstream controls for `ML09` (Output Integrity Attack): a client who has been told specifically which claims are AI-assisted can direct their privacy officer to the provenance ledger for any output they wish to interrogate, which is the chain the policy depends on. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** The fallback scripts' posture of routing substantive follow-ups to the policy exhibit and the provenance ledger — rather than improvising — reflects the ATLAS patterns of defending against adversarial interrogation of AI systems; in the consulting context the "adversary" is friendly but the mechanism (unrehearsed response producing a confident-but-wrong answer) is the same failure mode. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- The specific client, window, and scope of the engagement.
- The firm's standing per-category verification policy from Exercise 01.
- The specific AI tool, tier, region, and ZDR posture in use.
- The named client-side counterpart (privacy officer, GC delegate, steering counterpart).
- The named Quality Partner and the named engagement principal signatures.
- The firm's standing AI-use policy exhibit from mod-108/03 that the kickoff paragraph attaches.

Chapter cross-references (from the learning repo):

- [`mod-109/03`](../../../../ai-augmented-consultant-learning/lessons/mod-109-honest-uncertainty-and-anti-hallucination/03-ai-disclosure-script-for-one-engagement.md) — the disclosure script discipline this exercise instantiates.
- [`mod-108/03`](../../../../ai-augmented-consultant-learning/lessons/mod-108-client-side-ai-policy-and-vendor-selection/03-client-facing-ai-use-policy-exhibit.md) — the standing policy exhibit the kickoff paragraph attaches and the fallbacks hand off to.
- [`mod-108/01`](../../../../ai-augmented-consultant-learning/lessons/mod-108-client-side-ai-policy-and-vendor-selection/01-vendor-contracts-and-the-dpa-read.md) — the vendor read that fixes the specific nouns (Claude Enterprise, ZDR, EU region) the kickoff paragraph must use consistently.
- [`mod-109/01`](../../../../ai-augmented-consultant-learning/lessons/mod-109-honest-uncertainty-and-anti-hallucination/01-per-category-verification-and-the-provenance-ledger.md) — the verification policy the disclosure paragraphs reference.
- [`mod-109/04`](../../../../ai-augmented-consultant-learning/lessons/mod-109-honest-uncertainty-and-anti-hallucination/04-sign-off-chain-and-provenance-ledger.md) — the sign-off chain and ledger the final-share-out paragraph relies on.
