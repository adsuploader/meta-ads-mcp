---
description: Launch new Meta ads that copy the settings of your best-performing ad
argument-hint: "[media: Drive/Dropbox/Frame.io link or upload batch] [optional: winning ad ID, goal metric, date range]"
---
Launch new ads that copy a winning ad's settings. Treat anything the user typed after the command as their request.

Follow the `launch-like-my-best-ad` skill. In order:

1. Call `ads_whoami`, then confirm the ad account (`ads_list_accounts` if it is not clear). Read `ads_get_account` for currency, timezone and `permissions`.
2. If no ad ID was given, agree the goal metric and use the last 30 days unless told otherwise. Rank ads with `ads_query_insights` at `level: "ad"` with a spend floor, show the top three with spend, results and cost per result, and let the user pick.
3. Read the winner with `ads_get_ad` (check `canCopySettingsFrom`) and its ad set with `ads_get_adset`. Tell the user what will be copied.
4. Get the new media. For a folder or links, follow the `launch-from-folder` skill until you have a `batchId`. If no media was given, ask for it.
5. Call `ads_preview` with `uploadId`, `copyFromAd`, the destination and `options.status: "PAUSED"` unless the user says otherwise. Show ad sets, ads, names, budgets, identity, link, CTA, warnings and `launch.mode`.
6. Write the note: the evidence for the winner, what is launched, the expected effect and the review date.
7. If `launch.mode` is `approval`, call `ads_create` with the same body plus `reason` and `runTitle`, and share the returned link. If it is `allowed`, show `LAUNCH_GOES_LIVE` and the note, wait for a clear yes, then call `ads_create`.
8. Poll `ads_get_job { jobId, compact: true }` until complete. Report created ads and any failures. Never start a second launch after a timeout.
