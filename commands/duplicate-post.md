---
description: Duplicate Meta ads by post ID so the copies keep their likes, comments and shares
argument-hint: "<post ID, ad ID or ad name> <destination campaign> [existing ad set | new ad set | new ad set per ad]"
---
Duplicate ads keeping their engagement. Treat anything the user typed after the command as their request.

Follow the `duplicate-keep-engagement` skill. In order:

1. Call `ads_whoami` and confirm the ad account. Read `ads_get_account` for `permissions.launch`.
2. Resolve the source: post IDs as `postIds`, or find the ad with `ads_list_ads { accountId, search }` and use `adIds`. Show the post being reused (`ads_get_ad` gives `effectiveObjectStoryId` and post links).
3. Resolve the destination: an existing `campaignId` and an `adSetId`. For new ad sets, the `adSetId` is the template in the destination campaign; add `newAdSet` or `newAdSetPerAd`. Read the template with `ads_get_adset` and confirm its audience and budget.
4. Call `ads_duplicate_by_post_preview` with `paused: true` unless the user says otherwise. If it returns `requiresSourceSelection`, show the candidates, let the user pick and preview again with `adIds`.
5. Show the source-to-destination plan, new names and every warning. Explain that dynamic or flexible creative ads cannot share engagement and get the user's choice.
6. Write the note: why this ad (engagement and results with dates), where it goes and what it should achieve.
7. Call `ads_duplicate_by_post` with the preview's `resolvedRequest`, `accountId`, `reason`, `runTitle`, and `acknowledgeWarnings: true` only if the user accepted the warnings.
8. `pending_approval`: share the `reviewUrl` and stop; do not retry or poll. `still_running`: poll `ads_get_duplication { jobId }`. Report every created, failed and skipped copy. Never re-run a partial copy.
