# Naming campaigns, ad sets and ads

Names explain what an object is for. IDs stay the reliable key for later changes, so always keep IDs next to names in anything you hand back.

## Fields by level

| Level | Useful fields | Example |
| --- | --- | --- |
| Campaign | Objective label, market, funnel role, initiative, cohort | `sales \| us \| prospecting \| evergreen \| 2026q4` |
| Ad set | Audience label, geography, optimization event, test cell | `broad \| us \| purchase \| hook_test01` |
| Ad | Concept ID, treatment, hook, format, version | `c017 \| product_demo \| hook02 \| video_9x16 \| v03` |

- Pick only fields the team filters or groups by in reports.
- Read a few existing names first. Keep a working local convention rather than replacing it.
- Labels in names do not set Meta targeting or objectives. Report the real settings in their own columns.

## Dictionary rules

- Separate fields with ` | ` (space, pipe, space). Use the pipe only between fields.
- Use lowercase tokens and underscores inside multiword values.
- Use one date format and one meaning for it (first launch or test cohort).
- Use `unknown` for missing history rather than guessing.
- Keep spend, CPA, budget and other changing values out of names.
- Keep customer names, emails and other personal data out of names.

## Ads Uploader name patterns

`adNamePattern` on `ads_create` and `ads_preview` builds ad names from file names:

| Token | Inserts |
| --- | --- |
| `{filename}` | File name without extension |
| `{clean:}` | File name with a trailing ratio suffix such as `_9x16` removed |
| `{split:_:2}` | The 2nd part of the file name split on `_` |
| `{index:01}` | Zero-padded position; `resetAdNameIndexPerAdSet: true` restarts it per ad set |
| `{campaign}`, `{adset}`, `{group}`, `{variation}` | Parent and grouping names |
| `{date}`, `{date:short}` | Today as YYYY-MM-DD or MMDD |

Transforms nest, for example `{titlecase:{split:_:2}}`. Patterns can be up to 200 characters.
`adSet.namePattern` names new ad sets in multi-ad-set modes, for example `"Hooks {index:01}"`.
Exact per-file names go in `adNames`, keyed by media name.

Tie names to files: if files are named `c017_product-demo_hook02_4x5.mp4`, then `"{split:_:1} | {split:_:2} | {split:_:3}"` gives `c017 | product-demo | hook02`.
Do not rename files blindly: size pairing depends on the base name and ratio token.

## Before a bulk launch

1. Draft names before creating anything.
2. Check every file maps to the intended ad and destination.
3. Flag duplicate names a reviewer could confuse. Add a cell or version suffix where needed.
4. Read the final generated names in `ads_preview`, including numbering.
5. After launch, keep created IDs beside the final names.

## Renaming live objects

Renames are edits. Use `ads_edit_preview` with `op: "rename"`, one operation per object, each with a `reason`. Produce a table of ID, parent ID, old name, new name and reason first, and apply only what the user approves.
