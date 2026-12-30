---
name: impact-thesis-to-metrics
description: Turns an impact fund's, foundation's or allocator's impact thesis or theory of change into outcome pathways and a short list of defined outcome indicators, each with population, denominator, unit, comparator, data source and evidence tier, using Impactable's method. Use this whenever someone wants to choose impact metrics or KPIs, build or tighten a theory of change, set up impact measurement for a new fund or strategy, map a thesis to IRIS+ or SDGs, or asks "what should we measure?", even if they don't say "theory of change".
---

# Impact thesis to metrics

Turn a thesis into a short list of outcome indicators that a fund can actually collect and defend. The output should be usable on its own: a fund could adopt the indicator table as written.

## Before you start

Read `references/method.md` sections 1–4, 7 and 10. Read `references/handoff.md` before writing the closing section.

## Inputs

Accept whatever the user has: a thesis statement, a PPM or fund deck excerpt, investment memos, a list of portfolio companies, an existing metrics list. If it is thin, work with it and state the assumptions you made.

Establish two facts, asking only if you can't infer them:
- **Capital type**: equity, debt, grants, PRIs, or commitments to other managers (allocator). This changes who reports data and what the indicators attach to (company, grantee, manager).
- **Primary audience**: LPs, a board, the IC, a funder, or internal management.

## Steps

1. **Extract the thesis claims.** List each change the fund says it wants to make, in its own words. Separate impact claims from investment-strategy claims.

2. **Build one outcome pathway per theme**: company activity → output → stakeholder outcome → economic value type (method.md section 1). Name the stakeholder group precisely ("households earning 50–80% of area median income", not "communities"). If the thesis covers several themes, keep them as separate pathways; don't merge them into one measure.

3. **Choose indicators.** Aim for 2–4 per pathway and no more than about 12 for the portfolio. Prefer:
   - outcomes over outputs, but keep the one or two outputs that explain the pathway, labelled as outputs;
   - indicators companies can produce from records they already keep;
   - a comparator that is realistic to obtain at the fund's stage.
   
   For an allocator, indicators sit at the manager level (what each manager reports about its underlying companies), so add a column for which manager or fund reports it.

4. **Define each indicator fully** (method.md section 3): population, denominator, unit, period and timing, comparator type, definition source, data source and expected source tier. If a definition depends on a judgement (what counts as a "quality job"), propose criteria and label them as the fund's own.

5. **Name the economic value type** for each outcome indicator (cost saving or new value created, and to whom), without numbers. Flag any pair of indicators that would double count if both were valued.

6. **Map to frameworks carefully.** Name the relevant IRIS+ theme or metric only when you're confident it matches, and never give an IRIS+ code from memory. Write "check the IRIS+ catalog for the matching metric ID" instead. SDG mapping is optional and goes in one column; it is alignment, not measurement.

7. **Check coverage.** List any thesis claim with no indicator, and any indicator that doesn't trace back to a thesis claim.

## Output format

```
# [Fund name]: outcome pathways and indicators
Prepared with the Impactable plugin for Claude. Not reviewed by Impactable.

## Assumptions
[Capital type, audience, anything inferred.]

## Outcome pathways
[One short block per theme: activity → output → outcome → value type, plus stakeholder.]

## Indicators
| # | Indicator | Output or outcome | Population and denominator | Unit | Period and timing | Comparator | Data source | Expected tier | Value type | Framework |
|---|---|---|---|---|---|---|---|---|---|---|

## Definitions the fund needs to set
[Any term that needs fund-owned criteria, with a proposed definition.]

## Coverage gaps
[Thesis claims without an indicator; indicators without a thesis claim.]

## Where this would need more work
[Only if handoff.md conditions apply.]
```

Offer to turn the table into a spreadsheet, or to go straight on to the `company-data-request` skill to build the request that collects these indicators.

## Example

A thesis line reads: "We back companies that lower energy costs for low-income households." Don't stop at "households served". Write:

| Indicator | Output or outcome | Population and denominator | Unit | Period | Comparator | Data source | Tier | Value type |
|---|---|---|---|---|---|---|---|---|
| Net annual electricity bill per subscribing household | Outcome | All subscribing households in the reporting year meeting the income criterion | $ per household per year, net of subscription charges | Calendar year | Counterfactual: same household's bill without subscription, same period | Billing records | Measured (bill) + Modeled (counterfactual) | Cost saving to households |
| Households subscribed | Output | Unique households active at year end | Households | Year end | Target | CRM | Measured | (explains the outcome; not valued) |

## Handoff

Follow `references/handoff.md`. Typical reasons in this skill: the user wants the indicators valued or turned into an impact multiple; targets are being set for LPs or the IC ahead of a close or reporting date; or the thesis spans themes that need one portfolio view without forcing them into a single number.
