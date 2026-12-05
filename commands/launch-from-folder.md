---
description: Import a Google Drive, Dropbox or Frame.io folder (or media links) and launch it as Meta ads
argument-hint: "<folder or file links> [optional: ad ID to copy settings from, campaign, budget]"
---
Import media and launch it as Meta ads. Request: $ARGUMENTS

Follow the `launch-from-folder` skill. In order:

1. Call `ads_whoami` and confirm the ad account. Read `ads_get_account` for currency, timezone and `permissions`.
2. Identify the source: `driveFolderUrl` (shared as Anyone with the link), `dropboxFolderUrl` (full public link with `rlkey`), `frameioFolderUrl` (Frame.io connected in the web uploader), or `files: [{ "url": ... }]`. A folder link goes alone.
3. Call `ads_upload` and poll `ads_get_upload { jobId, compact: true }` until `complete`. Report completed, failed and skipped files, `result.blocked`, and refusal messages as they are. Keep the `batchId`.
4. Read `ads_get_upload { batchId }` and list each planned ad with its paired sizes (for example `_4x5` with `_9x16`). Flag files that did not pair.
5. Ask for the settings source if none was given: a proven ad (`copyFromAd`, see the `launch-like-my-best-ad` skill) or a preset (`adPresetId`). Ask whether the user wants single ads, a carousel or a Multi Media ad.
6. Call `ads_preview` with `options.status: "PAUSED"` unless the user says otherwise. Show counts, names, pairs, budgets, link, CTA, identity, warnings and `launch.mode`.
7. Write the note: where the media came from, which settings it copies and why, budget and review date.
8. If `launch.mode` is `approval`, call `ads_create` with the same body plus `reason` and `runTitle`, and share the link. If `allowed`, show `LAUNCH_GOES_LIVE` and the note, wait for a clear yes, then call `ads_create` and poll `ads_get_job`.
