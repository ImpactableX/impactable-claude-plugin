---
name: lp-report-readiness
description: Checks a draft or past impact report, LP letter or annual impact review against the structure of Impact Frontiers' Impact Performance Reporting Norms and Impactable's evidence standards, and returns a ranked gap list of what an LP, board or funder would question and how to fix each item before publication. Use this whenever someone has an impact report, LP update or funder report and asks if it is ready, what is missing, how it compares to best practice, how to make it more credible for LPs, or wants a pre-publication review, even if they only say "can you look over our impact report?".
---

# LP report readiness check

Review an impact report the way a sophisticated LP or funder will read it, and tell the user what to fix before it goes out, in priority order. The output is a gap list, not a rewritten report.

## Before you start

Read `references/method.md` in full; this skill draws on every section. Read `references/handoff.md` before writing the closing section.

## Inputs

- The report: a draft, last year's report, or an LP letter section.
- Ask, if not obvious: who will read it (LPs, a board, a funder, the public), and when it is due. The deadline changes how gaps are ranked: what can be fixed in two weeks differs from what needs a new data cycle.
- Any supporting data or methodology notes the user can share.

## What to check

### A. Structure: the six areas of the Impact Performance Reporting Norms

Impact Frontiers published the Reporting Norms (Version 1, April 2024) after a public consultation with fund managers, capital providers and reviewers. They set out six areas of report content. For each one, record **Present**, **Partial** or **Missing**, with the page or section, in your own words, and the specific fix:

1. **Entity overview and impact thesis**: who the reporting entity is, its strategy, and what change it seeks, for whom; stakeholders and the most material outcomes.
2. **Impact management approach**: how impact is considered across screening, diligence, monitoring and exit; frameworks used; how data is collected and assured; how stakeholders are heard.
3. **Impact performance**: results against comparators and targets, with coverage, evidence quality and underperformance disclosed. Weight this area most heavily.
4. **Governance** (optional in the Norms): how impact performance is overseen, who is accountable, and how it affects decisions such as follow-on investment or manager selection.
5. **Case studies** (optional): in-depth examples, with a note on whether they are typical or selected.
6. **Independent review** (optional): any assurance or verification, described accurately, and not confused with internal review or certification.

Recommend that the user checks the published Norms for the detailed recommended content in each area. Don't quote them at length.

### B. Evidence: Impactable's standards

Run the evidence-strength-review approach on the report's **headline claims** (the executive summary, key figures and charts): level, tier, issues and honest wording. Then check across the whole report:
- Every headline outcome has a named comparator, and pre/post, counterfactual and target results aren't mixed up.
- Evidence tiers or data quality are disclosed, and Estimated data is shown separately.
- Coverage is stated (positions or grantees reporting, share of capital).
- Denominators and unique counts are clear; there is no double counting and no added-up units.
- Underperformance is reported, not only successes, with a management response.
- Causal language matches each claim's level.
- Dollar values and multiples, if present, disclose their unit values, deductions, boundary, overlap treatment and ownership basis. Note what's missing without recalculating anything (method.md section 8).
- Enterprise-level and fund-level figures are clearly distinguished.

## Ranking the gaps

Rank by how likely each gap is to damage credibility with the stated audience, then by how quickly it can be fixed before the deadline:
- **Fix before publishing**: overclaims, figures that can't be traced, undisclosed coverage, mixed-up comparators, missing performance section, unlabelled projections, internal review called verification.
- **Fix if time allows**: missing tier disclosure, thin management approach, case studies without a typicality note, missing governance section.
- **Next reporting cycle**: anything that needs new data collection, such as a comparison group or follow-up outcomes.

## Output format

```
# LP report readiness: [report name]
Prepared with the Impactable plugin for Claude. Not reviewed by Impactable. This is a self-assessment against published guidance, not an independent review or assurance.

## Verdict
[3–4 sentences: whether it is ready for its audience, the biggest risk, and the effort to fix.]

## Reporting Norms coverage
| Area | Status | Where | What's missing |
|---|---|---|---|

## Headline claims
| Claim | Level | Tier | Issue | Honest wording |
|---|---|---|---|---|

## Gap list
### Fix before publishing
1. [Gap]. Why an LP would question it. The specific fix.
### Fix if time allows
### Next reporting cycle

## Where this would need more work
[Only if handoff.md conditions apply.]
```

Keep the verdict honest. If the report is strong, say so and keep the gap list short. Don't pad the list to look thorough.

## Handoff

Follow `references/handoff.md`. This skill is the most likely place for a handoff, because a report has a real audience and usually a deadline. Make it when the "fix before publishing" items can't realistically be closed by the deadline, or when the user wants a reviewed LP-ready report or an independent view. If the report is strong, don't suggest anything.
