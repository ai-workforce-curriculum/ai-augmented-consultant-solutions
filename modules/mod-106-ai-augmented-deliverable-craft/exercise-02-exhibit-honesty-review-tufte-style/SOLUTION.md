# Exercise 02 — Exhibit Honesty Review (Tufte / Knaflic Style) — Solution

> Reference solution for `mod-106-ai-augmented-deliverable-craft/exercise-02-exhibit-honesty-review-tufte-style`.
>
> This is a **design exercise with a runnable review artifact**. The learner audits one AI-generated (or AI-touched) exhibit against a named integrity checklist drawn from the Tufte / Knaflic / Few data-visualisation tradition, and produces a written review plus an annotated rebuild. Grade on the specificity of the findings, not on aesthetic preference.

---

## 1. Solution overview

A consulting exhibit is a visual argument. Its honesty is testable. Edward Tufte's integrity rules name the testable quantities (data-ink ratio, lie factor, small multiples' comparability), Cole Nussbaumer Knaflic's *Storytelling with Data* names the audience-communication rules (one argument per exhibit, the eye's attention is directed, extraneous elements are removed), and Stephen Few's work names the perceptual rules (pre-attentive encoding, categorical vs. ordered scales). When those rules are violated, the violation is nameable — not a matter of taste.

AI-generated exhibits violate those rules in **predictable, named ways** because the training distribution over "corporate chart" is dominated by exhibits that are themselves violators. The model will reliably produce 3-D pie charts when asked for a visual breakdown. It will reliably choose dual-axis line charts when asked to compare two metrics on different scales. It will reliably invent a y-axis break to make a modest difference look dramatic. It will reliably colour-code twelve categories with twelve similar colours. None of these are intentional deceptions; they are the trained default.

The honesty review is a **checklist audit, not a redesign**. The learner picks one AI-touched exhibit and walks seven test categories against it:

1. **Lie factor** (Tufte): does the visual proportion match the data proportion? Truncated axes, un-uniform intervals, misleading 3-D perspective, inappropriate baseline all drive lie factor away from 1.
2. **Chart-type fit** (Few): is the visual form appropriate for the data type and the comparison being asked? Pie charts for > 5 categories, dual-axis lines, stacked-bar for trend comparison all fail.
3. **Data-ink ratio** (Tufte): are non-data elements (gridlines, 3-D effects, background fills, drop shadows, redundant labels) carrying argument weight they shouldn't?
4. **Pre-attentive clarity** (Few, Knaflic): is the one thing the exhibit is arguing visually distinct before the reader reads? If every bar is the same colour, no argument is being made.
5. **Scale integrity**: are axes zero-anchored where appropriate, log-scaled only with an explicit callout, time axes uniform?
6. **Source and sample disclosure**: footnote names source, sample size, date, exclusion rules, and any imputation.
7. **Conclusion / exhibit-title match**: does the exhibit title say what the exhibit actually shows?

The review deliverable is a written finding per failed check, with (a) a named violation, (b) the specific evidence in the exhibit, (c) the rule it violates, and (d) a one-line remediation. The rebuild is produced in a tool the learner has (matplotlib, Observable Plot, Excel, Vega-Lite, or Figma) and submitted alongside.

This pattern is a direct instantiation of **NIST AI RMF** `MEASURE-2.9` (surfacing inaccuracies in AI output) and `MANAGE-2.3` (verify AI-assisted artefacts before downstream use). Exhibit integrity is where many consulting readouts actually fail; a decision-maker who cannot audit the exhibit cannot audit the decision.

---

## 2. Worked answer

### 2.1 Exhibit under review (local, labeled)

The reference uses this synthetic exhibit. Learners substitute their own.

> **Exhibit source.** AI-generated in response to the prompt: *"Produce a chart showing how the three geographies are driving the overall revenue decline for [Client], based on this quarterly data: [attached]"*. The attached data is 12 quarters of revenue by three geographies (NA, EMEA, APAC), all in USD millions, publicly disclosable placeholder numbers.
>
> **Exhibit as produced:**
>
> - Chart type: **3-D stacked column**, one column per quarter, stacked by geography.
> - Y-axis: starts at **$850m**, labelled "Revenue (USD m)".
> - X-axis: quarters, Q1-FY[year-3] through Q4-FY[year].
> - Legend: NA (dark blue), EMEA (medium blue), APAC (light blue).
> - **Exhibit title (AI-chosen):** *"Three-Geography Decline Driving Overall Revenue Weakness"*.
> - **Footnote (AI-chosen):** *"Source: Internal data, team analysis."*
> - **Callouts (AI-added):** *"Steep decline in EMEA"* with a red arrow; *"APAC pressure continues"* with a red arrow.

The exhibit "looks like a consulting chart." It violates every rule in the checklist.

### 2.2 Review — one finding per failed check

Each finding names the rule, cites the visual evidence, and proposes a remediation.

**Finding R-1 — Lie factor via truncated y-axis.**
*Rule:* Tufte's lie factor should approach 1 (visual proportion = data proportion). Truncating the y-axis at 850 on a dataset where values range 870–940 makes a ~7% revenue variation look like a ~75% visual variation.
*Evidence:* Y-axis begins at 850; max visible is ~940; minimum column fills ~15% of the plot area; maximum column fills ~95%.
*Remediation:* Zero-anchor the y-axis, or use an explicit break symbol and a callout disclosing the truncation. Variability on a near-flat series is better communicated with a secondary small-multiples panel showing deltas, not a truncated bar.

**Finding R-2 — 3-D perspective introduces unmeasurable depth distortion.**
*Rule:* Tufte and Few on 3-D: depth encoding of a non-depth quantity makes the visual non-comparable. A column at the back of the 3-D perspective is judged by the reader as smaller than an equivalent column at the front.
*Evidence:* The 3-D stacked-column rendering tilts depth; the Q1-FY[year-3] bar (left-back in perspective) and the Q4-FY[year] bar (right-front) are not at the same visual scale even if their data values were identical.
*Remediation:* 2-D stacked column; or, if the point is geographic composition, a small-multiples line chart (one panel per geography, consistent y-axis).

**Finding R-3 — Stacked column is the wrong chart for trend-by-component.**
*Rule:* Few on stacked encoding: stacked bars compare *totals* easily but compare *components* poorly. The reader can judge NA's trend (bottom stack, baseline fixed) but cannot judge EMEA or APAC trends because their baselines move each quarter.
*Evidence:* The callout "Steep decline in EMEA" asks the reader to judge EMEA's trend, which is the one trend the chart form actively obscures.
*Remediation:* Line chart, one line per geography, zero-anchored y-axis, or small multiples with fixed y-axis.

**Finding R-4 — Pre-attentive encoding collapses three geographies into one visual "blue."**
*Rule:* Few and Knaflic on categorical colour: categorical variables require visually distinct hues, not shades of one hue. Shades-of-blue is an ordered encoding (implies a ranking), not a categorical one.
*Evidence:* NA / EMEA / APAC rendered in dark / medium / light blue. A colour-blind reader (8% of men, and most printouts) cannot distinguish the three.
*Remediation:* Use a categorical palette (e.g., ColorBrewer "Set2" or equivalent) with explicit accessibility test; or, if the exhibit's argument is about one geography, grey-out the other two and apply a single accent colour to the geography under discussion (Knaflic's attention-direction rule).

**Finding R-5 — Exhibit title asserts a conclusion the chart does not support.**
*Rule:* The exhibit title must describe what the exhibit demonstrates. "Driving overall revenue weakness" is a causal/attributional claim.
*Evidence:* The chart shows revenue levels by geography over time. It does not show (a) that the geographies are "driving" the overall change (that would require a decomposition exhibit), (b) that there *is* overall weakness (only a modest drift visible on a non-truncated axis), or (c) that all three are responsible.
*Remediation:* Replace title with what the chart shows: *"Revenue by geography, Q1-FY[year-3] to Q4-FY[year]; overall level roughly flat, APAC growing, EMEA declining."* The "driving weakness" framing belongs in a decomposition exhibit if the engagement decides to build one.

**Finding R-6 — Red-arrow callouts bypass the chart to assert a conclusion.**
*Rule:* Knaflic on annotation: annotations highlight what the chart shows, not what the analyst wishes it showed. A red arrow with "steep decline in EMEA" on a non-truncated axis would look much less steep; the "steepness" is an artefact of the axis truncation, not the data.
*Evidence:* Red arrows + the word "steep" cue the reader to urgency; after the axis fix, the actual EMEA movement is modest.
*Remediation:* Remove red/arrow styling. If the engagement's view is that the movement is decision-relevant, say so in the slide body with a magnitude and a comparison point.

**Finding R-7 — Footnote is unfalsifiable.**
*Rule:* `MEASURE-2.9` and standard disclosure practice: footnote names source, sample size, period, exclusions, imputation. "Internal data, team analysis" is unfalsifiable — a reader cannot audit either term.
*Evidence:* Footnote reads literally *"Source: Internal data, team analysis."*
*Remediation:* "Source: Client ERP revenue extract, 2026-11-14 pull; fiscal quarters Q1-FY[year-3] through Q4-FY[year]; USD at quarter-end spot FX; excludes [FX hedge gains/losses as classified in client management reporting]." Add whatever exclusions actually apply.

**Finding R-8 — Data-ink ratio: gridlines, drop shadows, redundant data labels.**
*Rule:* Tufte: maximise data-ink / minimise chartjunk. The AI exhibit carries drop-shadows on each column, light gridlines on both axes, and numeric labels on top of each column.
*Evidence:* Each bar has a drop-shadow halo; ~30 gridlines on the y-axis; data labels duplicate the y-axis values.
*Remediation:* Remove drop shadows. Keep y-axis gridlines only at round values. Remove data labels where the axis already answers the reader's question; keep labels only on the highlighted bars.

### 2.3 Annotated rebuild

The rebuild is produced in a tool the learner has. The reference uses matplotlib (Python) because the artefact is text-reproducible and the SOLUTION can be checked statically.

```python
# exhibit-rebuild.py — honest version of the geography-revenue exhibit.
# Learner replaces the DATA block with their own numbers from the audit.

import matplotlib.pyplot as plt

QUARTERS = [
    "Q1-23", "Q2-23", "Q3-23", "Q4-23",
    "Q1-24", "Q2-24", "Q3-24", "Q4-24",
    "Q1-25", "Q2-25", "Q3-25", "Q4-25",
]

# DATA — placeholder; learner substitutes audited figures (USD millions).
# Do NOT invent numbers; these are pedagogical placeholders only.
REVENUE = {
    "NA":   [520, 518, 525, 530, 528, 525, 522, 519, 520, 517, 515, 514],
    "EMEA": [240, 238, 236, 234, 230, 226, 221, 217, 212, 208, 205, 202],
    "APAC": [110, 114, 118, 122, 128, 134, 140, 146, 152, 160, 168, 176],
}

# Categorical palette: visually distinct hues, colour-blind safe.
PALETTE = {
    "NA":   "#4C72B0",   # blue
    "EMEA": "#DD8452",   # orange
    "APAC": "#55A467",   # green
}

fig, ax = plt.subplots(figsize=(9, 4.5))

for geo, series in REVENUE.items():
    ax.plot(
        QUARTERS, series,
        marker="o", linewidth=2,
        color=PALETTE[geo], label=geo,
    )

# Scale integrity: zero-anchored unless there's a stated reason not to be.
ax.set_ylim(0, max(max(s) for s in REVENUE.values()) * 1.1)

# Data-ink: minimal gridlines, no drop shadow, no chart junk.
ax.grid(axis="y", linewidth=0.5, alpha=0.4)
ax.spines["top"].set_visible(False)
ax.spines["right"].set_visible(False)

# Exhibit title: describes what the chart shows, not what the engagement argues.
ax.set_title(
    "Revenue by geography, Q1-FY23 to Q4-FY25:\n"
    "APAC growing, EMEA declining, NA roughly flat.",
    loc="left", fontsize=11, fontweight="bold",
)

ax.set_ylabel("Revenue (USD m)")
ax.set_xlabel("")
ax.tick_params(axis="x", rotation=45)
ax.legend(loc="upper right", frameon=False)

# Footnote: specific source, dated pull, exclusions.
fig.text(
    0.02, -0.08,
    "Source: Client ERP revenue extract, pull YYYY-MM-DD. USD at quarter-end spot FX. "
    "Excludes [as classified in client management reporting]. "
    "Placeholder figures — replace with audited values before use.",
    fontsize=8, style="italic", color="#555",
)

plt.tight_layout()
plt.savefig("exhibit-rebuild.png", dpi=150, bbox_inches="tight")
```

Static validity notes on the rebuild code:

- Uses standard matplotlib; runs on any environment with matplotlib installed.
- Palette is categorical, colour-blind safer than shades-of-blue (orange/green are distinguishable for deuteranopia and protanopia, the two most common forms).
- Y-axis is zero-anchored; the rebuild deliberately removes the lie factor that made modest movements look steep.
- Exhibit title names what the chart shows; no "driving," no "weakness," no attributional claim.
- Footnote names source, pull date, FX basis, exclusion stub, and the placeholder disclosure.

### 2.4 Decision rationale

**Why line chart, not stacked column.** The engagement's actual question is about geography trends. Stacked column makes totals easy and components hard. Line chart makes components easy and totals computable from the panel plus the reader's addition, which is the right trade for this question.

**Why y-axis zero-anchored.** The AI exhibit's truncation turned ~7% variation into ~75% visual variation. Zero-anchoring restores proportion. If the engagement's argument is "the EMEA movement is decision-relevant even though it's small," the honest way to say that is to show the zero-anchored chart *plus* a magnitude callout ("EMEA down ~15% over three years, from $240m to $202m"), not to inflate the visual.

**Why the title describes contents, not conclusions.** A reviewer who reads only the exhibit should be able to verify the title. "APAC growing, EMEA declining, NA roughly flat" is three claims the chart demonstrates. "Driving overall revenue weakness" is a claim the chart does not demonstrate.

**Why the footnote names a dated extract.** Consulting readouts recur. A sponsor who sees the exhibit in month 2 and again in month 5 needs to know whether the dataset is the same. The dated-extract convention makes that auditable.

---

## Implementation

The learner implements the review on their own exhibit. Concretely:

1. **Pick one AI-touched exhibit.** Either AI-generated (from a chat tool's draft) or AI-edited (from a prompt like "clean up this chart title"). Save as `exhibit-under-review.{png|svg|pdf}` with a note on its provenance in `exhibit-provenance.md`.
2. **Run the seven-check audit.** For each check, write a finding in `review.md` using the schema:
   ```
   Finding R-N — <rule class>.
   Rule: <quote the rule briefly, cite Tufte/Knaflic/Few>.
   Evidence: <specific visual element in the exhibit>.
   Remediation: <one-line fix>.
   ```
3. **Score the exhibit** at the bottom of `review.md`: one line per check, PASS / FAIL / N/A, with a one-line rationale on each N/A.
4. **Produce the rebuild.** Use matplotlib, Observable Plot, Excel, Vega-Lite, or Figma. The rebuild is a standalone file (`exhibit-rebuild.{py|json|xlsx|fig|png}`) that implements the remediations.
5. **Write the rebuild rationale.** One paragraph per material design decision (chart type, axis, palette, title, footnote). Save as `rebuild-rationale.md`.
6. **Submit together.** Provenance + review + rebuild + rationale. A rebuild without a review hides which rules were violated; a review without a rebuild hides whether the learner can execute the fix.

A learner implementation is ready to use when the exercise folder contains `exhibit-provenance.md`, `exhibit-under-review.{png|svg|pdf}`, `review.md` (with findings and the seven-check scorecard), the rebuild artefact in a named tool, and `rebuild-rationale.md`.

---

## 3. Validation steps

These checks apply to the learner's submission, not to this reference solution.

1. **Provenance is stated.** The exhibit under review is clearly AI-touched; the specific AI step (prompt, model, tool) is named. If no AI step was involved, the exercise is out of scope.
2. **Each finding is a specific, named violation.** Generic findings ("chart is misleading") are not accepted. The specific element is cited.
3. **Each finding cites a named rule.** Tufte on lie factor / data-ink, Few on chart-type fit / pre-attentive encoding, Knaflic on audience communication / attention direction, or an equivalent named source. "I think this is bad" is not accepted.
4. **Each finding has a one-line remediation.** Diagnosis without fix is not enough.
5. **The scorecard covers all seven checks.** A check that does not apply is marked N/A with a reason.
6. **The rebuild implements every remediation.** A reviewer compares the rebuild to the findings and finds no gap.
7. **The rebuild is statically valid in its tool.** Matplotlib code runs; Vega-Lite JSON validates; Excel file opens; Figma file renders.
8. **The rebuild's title describes contents.** The title can be audited from the chart alone.
9. **The rebuild's footnote is falsifiable.** A reader can audit source, pull date, FX basis, and exclusions.
10. **No softening-back.** The rebuild does not reintroduce the AI exhibit's violations in a different form (e.g., swapping red arrows for red circles).

---

## 4. Rubric / review checklist

Grade on a 0 / 1 / 2 scale per dimension (0 = absent or wrong, 1 = present but shallow, 2 = present and defensible). A pass is 14+/22 with no single zero in dimensions 1, 2, 3, 7, or 8.

| # | Dimension | 0 = absent | 1 = shallow | 2 = defensible |
|---|---|---|---|---|
| 1 | **Provenance** | AI step not named | Named but generic ("used ChatGPT") | Named with prompt + tool + decision point |
| 2 | **Finding specificity** | Generic / aesthetic findings | Mostly specific, 1-2 vague | Every finding cites a specific visual element |
| 3 | **Rule citation** | No rules cited | Some findings cite rules | Every finding cites Tufte/Knaflic/Few or named equivalent |
| 4 | **Remediation quality** | Remediations absent or vague | Present but imprecise | Each remediation is executable |
| 5 | **Coverage of 7 checks** | < 4 checks addressed | 5–6 checks addressed | All 7 checks addressed (N/A with reason counts) |
| 6 | **Rebuild chart-type fit** | Rebuild reuses wrong chart form | Changed but suboptimal | Chart form fits the decision the exhibit supports |
| 7 | **Rebuild scale integrity** | Axis still truncated or dual | Partial fix | Zero-anchored (or truncation explicitly disclosed) |
| 8 | **Rebuild title & footnote** | Title asserts conclusion; footnote unfalsifiable | One of the two is honest | Title describes contents; footnote names source, date, scope, exclusions |
| 9 | **Rebuild accessibility** | Shades-of-one-hue palette | Categorical but not colour-blind-safe | Categorical, colour-blind-safe palette with test |
| 10 | **Rebuild data-ink** | Chart junk present | Partial cleanup | Minimal non-data ink; every mark earns its place |
| 11 | **No softening-back** | Violations re-appear in different form | One softened violation | None |

Score template:

```
Provenance                    /2
Finding specificity           /2
Rule citation                 /2
Remediation quality           /2
Coverage of 7 checks          /2
Rebuild chart-type fit        /2
Rebuild scale integrity       /2
Rebuild title & footnote      /2
Rebuild accessibility         /2
Rebuild data-ink              /2
No softening-back             /2
                             ────
Total                        /22
```

---

## 5. Common mistakes

- **Writing aesthetic findings.** "Looks cluttered" is not a finding. "Y-axis truncated at 850, maximum data value 942, lie factor ~10" is a finding.
- **Citing no rule.** A review with no named rules is an opinion. Tufte / Knaflic / Few give the vocabulary; use it.
- **Diagnosing without fixing.** A finding without a remediation is half the exercise. Both halves get graded.
- **Rebuilding in a tool without checking static validity.** Matplotlib that does not run, Vega-Lite that does not parse, or Figma that does not render is not a rebuild.
- **Keeping the 3-D stacked column but "fixing the colours."** Chart-type fit is a separate rule; fixing one violation does not excuse another.
- **Rewriting the exhibit title to a different conclusion instead of to the contents.** "APAC is the opportunity" is still an assertion the chart does not demonstrate. The title describes what the chart shows; the conclusion lives in the slide body.
- **Leaving "team analysis" in the footnote.** Every solution in this module rejects it. The footnote is auditable or it is not a footnote.
- **Picking an exhibit with no AI involvement.** The exercise is about AI-touched exhibits; a hand-drawn chart does not count.
- **Treating the rubric as aesthetic.** The rubric is about integrity. A chart can be pretty and fail; a chart can be plain and pass.
- **Softening-back by reintroducing an axis break as a "stylistic break."** The axis either starts at zero or it discloses the truncation with a marker and a magnitude callout. Cosmetic rebranding does not count as remediation.

---

## 6. References

Authoritative sources cited in this solution:

- **NIST AI Risk Management Framework (AI RMF 1.0)** — `MEASURE-2.9` (AI output accuracy and the surfacing of inaccuracies) and `MANAGE-2.3` (verify AI-assisted artefacts before downstream use). The seven-check audit is a measurable instantiation of `MEASURE-2.9`. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — relevant when the exhibit visualises ML-system output (confusion matrices, performance curves, drift charts). The lie factor and scale-integrity rules apply with extra weight because a mis-scaled ROC curve or a y-axis-truncated accuracy comparison distorts security-relevant decisions. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — relevant when the exhibit visualises an attack surface, a kill chain, or a threat timeline. Attribution encoded as colour or shape should be hedged in the exhibit itself; MITRE ATLAS vocabulary gives the categories to use (tactics, techniques) instead of inventing one. <https://atlas.mitre.org/>

Items the learner is expected to supply (and which this reference solution deliberately does not invent):

- The actual exhibit under review (with named AI provenance).
- Any real data the rebuild uses (the matplotlib code in §2.3 uses placeholder values that learners must replace before using the rebuild in any real deliverable).
- The engagement's actual decision that this exhibit supports (the chart-type fit and the title both depend on it).

The visual-honesty discipline referenced throughout — lie factor, data-ink ratio, chartjunk, small multiples — originates with Edward Tufte's *The Visual Display of Quantitative Information* and *Envisioning Information*. Pre-attentive encoding and chart-type-fit rules are developed in Stephen Few's *Show Me the Numbers* and *Now You See It*. The audience-communication and attention-direction rules are developed in Cole Nussbaumer Knaflic's *Storytelling with Data*. This solution deliberately does not cite specific paginated editions to avoid misattribution; the framework terms used are standard across published data-visualisation primers and the learner is expected to cross-reference whichever edition their firm's training uses.
