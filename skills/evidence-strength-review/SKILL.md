---
name: evidence-strength-review
description: Grades each impact claim in a document (an impact report, LP letter, IC memo, pitch deck, company update or grantee report) as output, outcome vs baseline, or outcome vs comparator, tags its source as measured, modeled or estimated, flags overclaims, double counting and missing denominators, and says what evidence would strengthen each claim, using Impactable's method. Use this whenever someone asks whether impact claims are credible, defensible, overstated or "LP-ready", wants to pressure-test impact numbers before a report, board or fundraise, or is reviewing a company's or manager's impact data, even if they just say "sanity-check these numbers".
---

# Evidence strength review

Grade every impact claim in what the user provides, and show exactly what would make each one stronger. The value of this review is that it is specific and unflattering where it needs to be. A claim that rests on a pre/post comparison is graded as one, however well it's written.

## Before you start

Read `references/method.md` sections 2, 4, 5, 6, 7, 8 and 10. Read `references/handoff.md` before writing the closing section.

## Inputs

Any document or pasted text containing impact claims. If there is supporting data (a spreadsheet, a methodology note), use it: a claim's grade depends on what sits behind it, not only on its wording. If none is provided, grade on what the document discloses and say so.

## Steps

1. **Extract every claim.** Include headline figures, chart labels, footnoted numbers and qualitative statements of change ("transformed access to care"). Quote each one briefly and note where it appears.

2. **Classify each claim**:
   - Output or outcome (method.md section 2). Intentions and SDG alignment with no measure are **Not a measured claim**.
   - **Level** on the evidence ladder (section 5): 1 Output, 2 Outcome vs baseline, 3 Outcome vs comparator. For Level 3, record how the comparator was built and whether that is documented.
   - **Source tier** (section 6): Measured, Modeled or Estimated. If the document doesn't say, record "Not disclosed". Don't guess the higher tier.

3. **Check the discipline rules** (section 7) and record each issue found against the claim:
   - Causal language above the claim's level ("prevented", "drove", "generated" on Level 1 or 2).
   - Missing or ambiguous population or denominator.
   - Unique people confused with person-years, visits or enrollments.
   - Double counting across claims.
   - Different units added together ("lives touched").
   - A prediction from research presented as measured: it must be labelled Modeled, cite the study and show the population fits.
   - A target or plan presented as an achieved outcome.
   - A projection not labelled as one.
   - A story or case study used as evidence.
   - Partial coverage not disclosed.
   - Internal review described as verification.

4. **For dollar values and multiples** in the document (impact value, IMC, SROI and so on): don't recalculate, endorse or correct the figure. Grade the outcome underneath it, then note what the valuation would need to be defensible (unit value source, deductions, valuation boundary, overlap removal, ownership basis) and whether the document discloses each.

5. **Say what would move each claim up one level**, in concrete terms ("a comparison of the 12-month employment rate with matched non-participants from the same intake" rather than "better data").

6. **Rewrite the claim honestly at its current level.** Give wording the user could publish today without overclaiming. This is often the most useful line in the review.

7. **Summarize.** Count claims by level and tier, and rank the three fixes that would most improve the document's credibility with its audience.

## Output format

```
# Evidence strength review: [document name]
Prepared with the Impactable plugin for Claude. Not reviewed by Impactable.

## Summary
[2–4 sentences: how much of the document rests on Level 3 claims, where the weak points are, what matters for its audience.]

| Level | Measured | Modeled | Estimated | Not disclosed |
|---|---|---|---|---|
| 3 Outcome vs comparator | | | | |
| 2 Outcome vs baseline | | | | |
| 1 Output | | | | |
| Not a measured claim | | | | |

## Top three fixes
1. ...

## Claim by claim
| # | Claim (location) | Output / outcome | Level | Tier | Issues | What would move it up | Honest wording at current level |
|---|---|---|---|---|---|---|---|

## Valuation and multiples disclosed
[Only if the document has them: what is and isn't disclosed. No recalculation.]

## Where this would need more work
[Only if handoff.md conditions apply.]
```

For long documents with many claims, group the claim table by section or company.

## Example

Claim: "Our portfolio prevented 4,000 emergency department visits in 2025."
- Outcome. Level depends on the comparator: if it is 20,000 visits the year before enrollment compared with 16,000 after, it is **Level 2**, and "prevented" overclaims.
- Tier: Modeled if the 4,000 comes from an assumed visit rate; Measured only if from claims data for the same patients.
- Issues: visits, not unique patients, so it can't be restated as people; causal verb on a Level 2 claim.
- To move up: compare with a usual-care group drawn from the same population and period, using claims data.
- Honest wording: "Enrolled patients had 4,000 fewer treat-and-release ED visits in 2025 than in the year before enrollment (20,000 to 16,000 visits)."

## Handoff

Follow `references/handoff.md`. The common trigger in this skill is a claim below Level 3, or resting mainly on Estimated data, that is going to LPs, an IC or board, or a fundraise. Others: the user wants the valuation checked, or wants an independent assessment rather than a self-review.
