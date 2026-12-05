---
name: partnership-ads
description: Use when the user says "run partnership ads", "creator ads", "branded content ads", "whitelist this creator", "boost this creator's Instagram post", "run ads with a partner's handle", or gives an Instagram post URL or ad code from a creator.
---

# Partnership ads

Partnership ads show two identities in the ad header: yours (First Identity) and a partner's (Second Identity), such as a creator or another brand. There are two ways in:

| Way | Media | Key fields |
| --- | --- | --- |
| Your own media with a partner | Images or videos you upload, as single, carousel, flexible, Multi Media or size-pair ads | `profile.partnership.enabled: true` with the partner's IDs |
| A creator's existing Instagram post | The post itself, with its organic caption | `mediaItems[].kind: "partnershipPost"` and `profile.partnership.uploaderMode: true` |

Not supported: importing Facebook posts, mixing imported posts and uploaded media in one launch, carousel, flexible or Multi Media built from imported posts, size-pair grouping of imported posts, Threads identities on imported posts, and Product Showcase on partnership ads.

## 1. Gather the identities

- Your Page and Instagram account: `ads_list_pages { accountId }`. Confirm by name and ID.
- The partner's Facebook Page ID and Instagram account ID come from the user. Do not guess them.
- The partner must have approved partnership advertising for your identity in Meta. A pending approval does not block the launch: preview and create return `PARTNERSHIP_APPROVAL_PENDING` naming the partner, and Meta may hold delivery until they approve. Tell the user.
- Settings come from a source ad (`copyFromAd`) or preset (`adPresetId`), as in the launch-like-my-best-ad skill.

## 2a. Your own media with a partner

Upload or import the media first (launch-from-folder skill), then:

```json
{
  "accountId": "act_123",
  "uploadId": "batch_abc",
  "copyFromAd": "120210000000000001",
  "adSet": { "name": "Partnership | creator A" },
  "profile": {
    "pageId": "111",
    "instagramId": "222",
    "partnership": { "enabled": true, "sponsorPageId": "333", "sponsorInstagramId": "444", "displayMode": "both" }
  },
  "options": { "status": "PAUSED" }
}
```

- Leave `uploaderMode` out (or `false`) for uploaded media.
- `displayMode` applies to the whole launch: `both`, `first` or `dynamic`.
- A different partner per ad: `texts.mode: "perAd"` and `texts.perAd["file.jpg"]: { "sponsorPageId": "555", "sponsorInstagramId": "666" }`. Set both to `null` for an explicit "No Partner" row. Per ad set uses `texts.perAdset`; per campaign uses `profile.campaigns`.
- Instagram-only partner: `sponsorPageId: null`, `sponsorInstagramId`, `sponsorPageUseInstagramAccount: true`.
- When you change only the partner Page on a row, also set the Instagram ID; it does not clear by itself.
- Every row needs a partner or an explicit No Partner. Enabling partnerships with no partner at all is refused. The partner must differ from your own identity.

## 2b. A creator's Instagram post

```json
{
  "accountId": "act_123",
  "copyFromAd": "120210000000000001",
  "adSet": { "mode": "single", "id": "120210000000000200" },
  "mediaItems": [{ "kind": "partnershipPost", "mediaName": "creator-a-post-1", "platform": "instagram", "import": { "postUrl": "https://www.instagram.com/p/POST_SHORTCODE/" } }],
  "profile": { "partnership": { "enabled": true, "uploaderMode": true, "sponsorPageId": "111", "sponsorInstagramId": "222", "displayMode": "both" } },
  "texts": { "mode": "common", "common": { "headline": "Shop the look", "callToAction": "SHOP_NOW", "link": "https://example.com/look", "multiAdvertiserAds": false } },
  "options": { "status": "PAUSED", "pauseAt": "ad" }
}
```

- Locate each post with exactly one of `import.postUrl`, `import.instagramShortcode` or `sourceInstagramMediaId`. A creator's ad code can go in `import.adCode`, with or without a locator.
- Ad codes are secrets. Keep them in the request body only, never in files, URLs, notes or chat summaries. Codes are not saved, so supply them again at create.
- Here `sponsorPageId` is your brand Page and must be a real Facebook Page. The creator identity comes from the post.
- 1 to 250 posts per request, each with a unique `mediaName` (up to 200 characters).
- The organic caption cannot be edited. Text supports one headline, CTA, link, URL tags, testimonial, AI disclosure and the multi-advertiser choice. A CTA needs an `http(s)` link and must be an enum such as `SHOP_NOW`.
- `multiAdvertiserAds` is on for imported posts unless you set it to `false`.
- `displayMode: "first"` here means the creator-only header.

## 3. Preview

`ads_preview` with the body. Create paused unless the user says otherwise.
Preview checks content and permissions with Meta read and validate-only calls. It shows each ad's effective partner, approval state and header mode, grouped by ad set.
Show that table to the user. Call out every `PARTNERSHIP_APPROVAL_PENDING` and any warning about music or ad eligibility on a post.

## 4. Note, then create or queue

Write a note with the evidence and the expected effect:

> Runs creator A's Reel (412k views, 3.1% engagement organically) as a partnership ad with our brand Page, copying settings from ad 120210000000000001. One $40/day ad set, paused. Creator approval is pending, so delivery may wait. Expect a lower cost per purchase than our brand-only UGC ($24); review on Dec 15.

- `launch.mode: "approval"`: `ads_create` with the body plus `reason` and `runTitle`. Share the returned `url`. Ad codes are left out of saved builds, so for launches held for approval, locate posts by URL, shortcode or media ID where you can.
- `launch.mode: "allowed"`: show `LAUNCH_GOES_LIVE` and the note, wait for a clear yes, then `ads_create`. Poll `ads_get_job { jobId, compact: true }` after `still_running`.

## 5. After launch

- Read results by creator with `ads_query_insights` and `breakdowns: ["pa_creator_ig_handle"]`.
- Live partnership creatives cannot be edited with `set_creative` (`CREATIVE_EDIT_UNSUPPORTED`). Launch a new ad instead. Status, budget and targeting edits work as usual (edit-live-campaigns skill).
- Regular duplication warns that partnership ads may not copy exactly. Review copies before turning them on.

Prelaunch checks: see the launch-like-my-best-ad skill, `references/prelaunch-qa.md`.
