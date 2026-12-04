---
name: meta-ads-naming
description: Design or clean up Meta campaign, ad set and ad names when planning bulk launches, organizing creative variants or making reports easier to read.
---

# Meta ads naming

Create names that explain the job of an object without replacing its ID.
The deliverable is a naming dictionary, example names and an ID-to-name map.
Use this convention in a spreadsheet or any workflow that manages Meta ads.

## Gather the inputs

- Confirm the business, ad account, reporting currency and account timezone.
- List the markets, products, objectives and conversion events in use.
- Ask which fields the team actually filters or groups by in reports.
- Inspect several existing names before replacing a useful local convention.
- Identify who owns the dictionary and who can approve renames.
- Keep customer names, email addresses and other personal data out of names.

## Choose fields by object level

| Level | Suggested fields | Why they belong here |
| --- | --- | --- |
| Campaign | Objective, market, funnel role, initiative, launch cohort | Explain the campaign's business purpose |
| Ad set | Audience label, geography, optimization event, test cell | Explain the delivery setup being compared |
| Ad | Concept ID, treatment, hook, format, asset version | Trace performance back to the creative file |

Choose only the fields that help the team make a decision.
Use a short initiative code instead of repeating a long product description.
Include market again at ad set level if ad set reports are often exported alone.
Treat audience labels as descriptions; they do not set Meta targeting.

## Use one separator and a small dictionary

- Separate fields with ` | `, including one space on each side.
- Use lowercase tokens and underscores inside multiword values.
- Reserve the pipe character for field boundaries.
- Use `us`, `gb` and `ca` for country labels, with a documented market mapping.
- Use a specific token such as `multi_us_ca` for a combined market.
- Use `prospecting`, `retargeting` and `retention` only when they describe the setup.
- Use `unknown` for missing historical context instead of guessing it.
- Use a fixed format for dates, such as `2026q4` or `2026-12-03`.
- Decide whether a date means first launch or test cohort and keep that meaning.
- Keep mutable values such as current spend, CPA and daily budget out of names.

## Campaign examples

```text
sales | us | prospecting | evergreen | 2026q4
leads | gb | retargeting | consultation | 2026-12
sales | multi_us_ca | retention | refill | 2026q4
```

These are labels for the team's reporting, not Meta objective enum values.
Record the actual objective and optimization event in separate report columns.
Do not infer the real settings from a name that may be old or incomplete.

## Ad set examples

```text
broad | us | purchase | hook_test01
site_visitors | gb | lead | offer_test02
customers | multi_us_ca | purchase | evergreen
```

Define audience labels in a lookup sheet with the actual audience settings.
If a treatment changes targeting, record the new settings and test cell together.
Check category and country restrictions before applying an audience convention.

## Ad and file examples

```text
c017 | product_demo | hook02 | video_9x16 | v03
c017 | product_demo | hook03 | video_9x16 | v03
c024 | customer_story | hook01 | image_4x5 | v01
```

Keep `c017` as the creative concept ID across related treatments.
Change `hook02` only when the hook changes; change the version when the asset changes.
Keep placement variants linked to one concept without claiming they are identical.
Maintain a file manifest with filename, concept ID, version and planned ad name.
Do not rename files blindly when upload grouping depends on their filenames.

## Prepare a bulk launch

1. Draft the campaign, ad set and ad names before creating objects.
2. Check that each creative file maps to the intended ad and destination.
3. Flag duplicate names that would make a reviewer confuse two treatments.
4. Use a stable cell or version suffix where two legitimate objects would collide.
5. Preview the final generated names, including any automatic numbering.
6. Save the created object IDs beside the final names after the launch.

An object ID is the reliable key for later changes, even when names are unique today.
If the same ad name appears in two ad sets, retain both parent IDs in the manifest.

## Read the names back in reporting

- Export campaign, ad set and ad IDs alongside their names and performance.
- Split a name on ` | ` only when its field count matches the dictionary.
- Put unmatched historical names in an exception column instead of shifting fields.
- Group creative concepts by the concept ID while retaining treatment and version.
- Compare like markets, objectives, attribution settings and reporting periods.
- Calculate grouped cost per result from total spend divided by total results.
- Do not average row-level CPA or add ratios such as CTR and frequency.
- Keep the source export so a future rename does not rewrite the original evidence.

## Rename existing objects carefully

Produce a table with object ID, parent ID, old name, proposed name and reason.
Mark uncertain audience or creative mappings for a person to resolve.
Apply only the renames the owner approved; a naming exercise is not launch approval.
Read the objects again after a rename and update the mapping sheet.

## Final check

- Can a reviewer identify the initiative, audience or creative without opening a legend?
- Can an analyst join the report to source files by ID and version?
- Are abbreviations consistent, names readable and ambiguous duplicates explained?
- Did naming stay separate from budget, targeting and delivery changes?

With Ads Uploader, your agent can apply this convention while bulk launching and saving builds for web review.
