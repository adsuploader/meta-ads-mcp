---
name: multi-media-ads
description: Use when the user says "put several images or videos in one ad", "multi media ad", "flexible ad", "one ad with all these assets", "different text for each asset in one ad", or Meta refused a flexible ad for their objective.
---

# Multi Media and flexible ads

Both put 2 to 10 images or videos into one ad. They differ in how text works.

| | Multi Media | Flexible |
| --- | --- | --- |
| Request field | `multimedia` | `flexible` |
| Assets per ad | 2 to 10 | 2 to 10 |
| Text and link per asset | Yes: headline, primary text, description, link, display link | No: one set of text for the whole ad |
| Swipe order | No | No |
| When to pick it | Different message per asset, or the objective refuses flexible format (for example website leads) | One message fits every asset and the objective supports it |

For a swipeable set of cards in a fixed order, use the carousel-ads skill.
Product Showcase cannot be turned on for Multi Media, flexible or carousel ads.

## 1. Get the media

- Import or upload first (launch-from-folder skill) and keep the `batchId`.
- Each group needs 2 to 10 different files. The same file can appear only once per group.
- Size pairs count as one visual. For Multi Media, each size is sent as its own entry and every placement gets the size the account's placement rules pick (for example 4x5 for Feeds, 9x16 for Stories and Reels).
- You cannot nest a carousel, flexible or Multi Media ad, or use media from another ad account.

## 2. Plan the groups with the user

List each planned ad: group name, its files, and for Multi Media the text for each asset.
Blank per-asset fields fall back to the ad's main text and link. Per-asset text never changes the main text.

## 3. Build the request

Copy settings from a proven ad with `copyFromAd` (or `adPresetId`), then add the groups.

Multi Media, with text per asset lined up by position:

```json
{
  "accountId": "act_123",
  "uploadId": "batch_abc",
  "copyFromAd": "120210000000000001",
  "campaign": { "id": "120210000000000100" },
  "adSet": { "name": "Multi Media | lead magnets" },
  "texts": { "common": { "headlines": ["Get the free guide"], "bodies": ["Three guides, pick yours."] } },
  "multimedia": [{
    "name": "Guides",
    "assets": ["guide-seo.jpg", "guide-ads.mp4", "guide-email.jpg"],
    "assetTexts": [
      { "headline": "Free SEO guide", "link": "https://example.com/seo" },
      { "headline": "Free ads guide", "primaryText": "Watch the 30 second walkthrough.", "link": "https://example.com/ads" },
      { "headline": "Free email guide", "link": "https://example.com/email" }
    ]
  }],
  "options": { "status": "PAUSED" }
}
```

Flexible, sharing one set of text:

```json
{
  "accountId": "act_123",
  "uploadId": "batch_abc",
  "copyFromAd": "120210000000000001",
  "texts": { "strategy": "flexible", "common": { "headlines": ["Headline A", "Headline B"], "bodies": ["Primary text"] } },
  "flexible": [{ "name": "Spring set", "assets": ["hero.jpg", "promo.mp4", "banner.jpg"] }],
  "options": { "status": "PAUSED" }
}
```

- `assetTexts[i]` applies to `assets[i]`. Each field is one value.
- Several ads go in one request as several entries in `multimedia` or `flexible`.
- With `texts.strategy: "flexible"`, Meta mixes several headlines and primary texts inside an ad. With `separate`, each text combination becomes its own ad.

## 4. Preview and check

1. `ads_preview` with the body. Create paused unless the user says otherwise.
2. Show each ad's assets, and for Multi Media each asset's headline, primary text and link, so a wrong line-up is caught now.
3. Read every warning. If Meta or the preview says the objective does not allow flexible format, rebuild the same groups as `multimedia`.

## 5. Note, then create or queue

Write a note with the evidence and the expected effect, for example:

> Combines the 3 lead magnets into one Multi Media ad, each asset linking to its own guide. Flexible format is refused for this website-leads objective. Settings copied from ad 120210000000000001 ($8.10 cost per lead, last 30 days). Review cost per lead by asset on Dec 14.

- `launch.mode: "approval"`: `ads_create` with the body plus `reason` and `runTitle`. Share the returned `url`.
- `launch.mode: "allowed"`: show `LAUNCH_GOES_LIVE` and the note, wait for a clear yes, then `ads_create`. Poll `ads_get_job { jobId, compact: true }` after `still_running`.
- To finish in the web app: `ads_save_build { accountId, name, notes, spec }` and share the link.

## 6. Read results by asset

Use an asset breakdown on `ads_query_insights` to see which asset or text is doing the work. Find the breakdown IDs with `ads_list_insight_fields { accountId, kind: "breakdown", search: "asset" }`. Asset, media and hourly breakdowns must each be used alone.

## 7. Change a live ad

- Multi Media text and links: `ads_edit_preview` with `set_creative`. Several text rows use `texts.bodies`, `texts.headlines` or `texts.descriptions`, with the same number of entries in order. Follow the edit-live-campaigns skill.
- Flexible creatives are refused with `CREATIVE_EDIT_UNSUPPORTED`. Launch a new ad with the same media instead.
- To swap an image or video, launch a new ad.

Prelaunch checks: see the launch-like-my-best-ad skill, `references/prelaunch-qa.md`.
