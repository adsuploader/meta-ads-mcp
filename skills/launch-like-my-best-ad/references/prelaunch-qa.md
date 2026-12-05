# Prelaunch checks

Run these against the `ads_preview` response, not the brief. Mark each area Pass, Blocked or Needs owner decision, and keep account, campaign, ad set and ad IDs in the record.

## What the preview tells you

| Area | Where to look | Check |
| --- | --- | --- |
| Structure | `newAdSets`, ad counts per ad set | Matches what the user asked for |
| Names | Planned campaign, ad set and ad names | No placeholder text, no confusing duplicates |
| Budget | Campaign or ad set budgets, `lifetimeBudget` | Right level (CBO or ABO), right currency, daily vs lifetime as intended |
| Schedule | `options.schedule` | Read in the account timezone; lifetime budgets need an end at least 24 hours after start |
| Status | `options.status`, `launch.mode` | Paused unless the user said otherwise; `LAUNCH_GOES_LIVE` shown when mode is `allowed` |
| Audience | `newAdSets[].targeting`, `settings.customerLifecycle` | Locations, ages, included and excluded audiences match the intent |
| Identity | Page, Instagram, Threads, partnership | Right Page by name and ID, right Instagram account |
| Copy and links | Headlines, primary text, descriptions, CTA, link, `urlTags` | No leftover template copy, CTA fits the page |
| Enhancements | `creativeEnhancements`, `websiteHighlights`, `multiAdvertiserAds` | Copied settings will not undermine the message or a test |
| Warnings | `warnings[]` | Every `blocking: true` warning fixed; every other warning explained to the user |

## Destination and tracking

- Open the final URL with its query string. Check it on mobile.
- Follow redirects. The page, offer, price, stock and language must survive them.
- UTMs follow the team's convention. No duplicate `?` or repeated parameters.
- The optimization event matches the goal. Confirm the pixel or dataset with `ads_list_conversions { accountId }` if in doubt.
- Purchase value and currency must be tracked when ROAS will guide decisions.

## Creative files

- Each placement gets a suitable size. Size pairs (`_4x5` with `_9x16`) are matched by base name; a file that did not pair shows as its own ad.
- Check crops, captions, safe areas and the first frame of each video.
- Carousels: card order, per-card headlines and links.
- Multi Media: per-asset text lines up with the right asset.

## Identity and policy

- Partnership ads: the partner is set on every ad, or explicitly "No Partner". `PARTNERSHIP_APPROVAL_PENDING` means delivery may wait for the creator.
- Special ad categories, regulated claims and required disclosures are checked with the owner.
- Meta error 3858634 (Advertiser is missing): find a donor ad set with `ads_list_adsets { accountId, status: "all", fields: ["regionalRegulationIdentities", "regionalRegulatedCategories"] }` and pass `adSet.advertiser.verified.fromAdSetId`. Ad sets that target Singapore or Taiwan always need a verified advertiser.

## Sign-off

| Area | Example finding | Outcome |
| --- | --- | --- |
| Destination | Mobile page correct, UTMs kept after redirect | Pass |
| Identity | Instagram account belongs to another brand | Blocked |
| Budget | $80/day in preview, $50/day in the brief | Needs owner decision |

Approval of one preview does not cover a changed one. Preview again after any material change.
