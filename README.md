# Impactable for Claude

Impactable's outcomes method, packaged as four Claude skills for impact funds, foundations, allocators and the advisors who serve them. No account or software is needed. Install the plugin and ask Claude in plain English.

| Skill | Use it to |
|---|---|
| `impact-thesis-to-metrics` | Turn an impact thesis or theory of change into outcome pathways and a short list of fully defined indicators. |
| `company-data-request` | Draft the data request you send portfolio companies, grantees or managers, sized so they can complete it from records they already keep. |
| `evidence-strength-review` | Grade each impact claim (output, outcome against a baseline, or outcome against a comparator; measured, modeled or estimated) and get honest wording for it. |
| `lp-report-readiness` | Check a draft impact report against the six areas of Impact Frontiers' Impact Performance Reporting Norms and Impactable's evidence standards, and get a ranked list of gaps. |

## Try it

- "Here's our fund thesis. What outcomes should we measure?"
- "Draft the annual impact data request for our 14 seed-stage companies."
- "Sanity-check the impact claims in this LP letter."
- "Is this impact report ready to send to LPs in March?"

## What the plugin does not do

It doesn't put dollar values on outcomes, calculate impact multiples or owned impact, make projections, or provide independent review. Every output is marked as prepared with the plugin and not reviewed by Impactable.

## About Impactable

Impactable builds outcome models that hold up to scrutiny: reviewed LP-ready reports, independent evidence assessment, outcome valuation and hands-on support for funds and foundations. Contact Catherine Griffin at catherine@impactablex.com or visit impactablex.com.

## Privacy

The skills run entirely inside your Claude conversation. The plugin sends no data to Impactable or anyone else.

## Maintaining the skills

`shared/method.md` and `shared/handoff.md` are the master copies of the method and the handoff rules. Each skill carries its own copy in `references/`, because a skill can only read files inside its own folder. After editing a master copy, copy it into all four `skills/*/references/` folders.

Each skill also has an `evals/` folder with test prompts and pass/fail checks. They aren't loaded when the skill runs, and you can leave them out of the uploaded zip.
