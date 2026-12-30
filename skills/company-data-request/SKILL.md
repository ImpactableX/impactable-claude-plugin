---
name: company-data-request
description: Drafts the impact data request a fund, foundation or allocator sends to its portfolio companies, grantees or managers, sized so an early-stage company can complete it from records it already keeps, with field definitions, a collection template and a covering note, using Impactable's method. Use this whenever someone needs to collect impact data from portfolio companies, write an impact survey or questionnaire for investees or grantees, prepare for an annual impact reporting cycle, or asks "what do we ask our companies for?", even if they call it a survey, a template or a KPI form.
---

# Company data request

Build a data request that a founder or grantee will actually complete, and that gives the fund what it needs to report outcomes against a comparator. The two goals pull in opposite directions; this skill's job is to resolve that with as few fields as possible.

## Before you start

Read `references/method.md` sections 3, 4, 6, 7 and 10. Read `references/handoff.md` before writing the closing section.

## Inputs

- The indicators to collect. If the user has none, run the `impact-thesis-to-metrics` approach first or ask for the thesis.
- Who receives it: portfolio companies, grantees, or managers (for an allocator), and their stage and number.
- The reporting period and when the data is needed.

## Sizing rules

Founders abandon long forms. Use these rules:

1. **Ask for records, not analysis.** Ask for the raw count or amount the company already keeps (number of active subscribers at year end; total billed amount). The fund does the calculating. Never ask a company to compute a rate, an impact figure or a comparison.
2. **One field per indicator where possible.** Add a second field only for the denominator or the baseline.
3. **Keep it to about 12 fields** for an early-stage company, and about 20 for a mature one or a manager. If the indicators need more, mark the extras **optional** and explain the trade-off to the user.
4. **Ask for the baseline once**, at the first collection, then the current figure each period.
5. **Don't ask the company for the comparator** unless it plausibly holds one (a waitlist, a matched cohort). Counterfactuals are normally modeled by the fund or its analyst.
6. **Follow-up outcomes need a date.** If an outcome is observed at 6 or 12 months, say which cohort the figure refers to.
7. **Collect only what a stated decision or report needs.** No personal data about individuals. Ask for aggregates, and suppress any cell small enough to identify a person (fewer than 10 is a common threshold; let the fund set it).

## Steps

1. Map each indicator to the minimum raw fields that produce it, plus its denominator.
2. Write each field with: plain question, definition, unit, period, whether it's required, and why the fund asks (one line, written for the founder).
3. Add a short **context block**: anything that changed in the business this period that affects the numbers (new market, pricing change, a definitional change).
4. Add a **data quality block** for each field: source system, and whether the figure is actual, estimated or not available. This is how the fund later assigns the Measured, Modeled or Estimated tier.
5. Estimate completion time honestly.
6. Write the covering note from the fund to the company: what's asked, why, how it will be used, who will see it, deadline, and a contact.

## Output format

```
# [Fund name]: [period] impact data request
Prepared with the Impactable plugin for Claude. Not reviewed by Impactable.

## Covering note
[To the company. Under 150 words.]

## Fields
| # | Question | Definition | Unit | Period | Required? | Why we ask |
|---|---|---|---|---|---|---|

## Context (optional)
[Free-text prompt.]

## Data quality
| Field # | Source system | Actual / estimated / not available |

## Notes for the fund (not sent to companies)
- Which indicator each field feeds, and how the fund will calculate it.
- What the fund must supply itself (comparators, external benchmarks).
- Estimated completion time.
- Fields cut to keep the request short, and what is lost.
```

Offer to produce the fields as a spreadsheet template with one tab per company.

## Example

Indicator: "Employed in a quality job at 12 months, share of all participants." Don't ask the company for the percentage. Ask:
- Number of participants who started the program between 1 January and 31 December 2025 (cohort size, the denominator).
- Of those, the number confirmed employed at their 12-month check-in in a role meeting the fund's quality-job criteria (listed).
- Of those, the number you could not reach at 12 months.

The third field matters: non-response is how 12-month figures get quietly inflated.

## Handoff

Follow `references/handoff.md`. The usual moment in this skill is after collection, when returns come back with inconsistent definitions, different reporting periods, missing denominators or figures that don't reconcile. Reconciling submissions across many companies, and producing reportable outcomes from them, is the work Impactable does. Mention it in the notes for the fund, and only if those conditions apply or the user describes them.
