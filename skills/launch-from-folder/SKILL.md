---
name: launch-from-folder
description: Use when the user says "launch the ads in this Google Drive folder", "import this Dropbox folder", "upload from Frame.io", "here are the links to my videos", "launch these files", or pastes a Drive, Dropbox, Frame.io or HTTPS media link to turn into Meta ads.
---

# Launch ads from a Google Drive, Dropbox or Frame.io folder

Ads Uploader imports the files server-side in a background job. The file data never passes through the chat.
Size pairs such as `_4x5` and `_9x16` are matched into one ad, and each size goes to the placements it suits.

## 1. Check the source before importing

| Source | `ads_upload` field | Requirements |
| --- | --- | --- |
| Google Drive folder | `driveFolderUrl` | Shared as **Anyone with the link (Viewer)**. Private Drive files only work through the web uploader's picker |
| Dropbox folder | `dropboxFolderUrl` | Public link, copied in full including `rlkey`. No password, downloads on. No Dropbox connection needed |
| Frame.io share, project or folder | `frameioFolderUrl` | Frame.io connected in the web uploader or at **Account > Integrations**, and the user belongs to that Frame.io account |
| Single files from any of these, or any public HTTPS host | `files: [{ "url": "..." }]` | Up to 50 per call. Do not send `name` with a URL |
| Files on the user's computer | `presigned: true`, then PUT each file | Needs an agent that can read the user's files (Claude Code, Codex, Grok Build). PUT each file with an HTTP PUT request, then `ads_upload_finalize`. Folder `paths` only work in the Ads Uploader CLI |

- A folder field goes on its own. Do not mix it with `files`, `paths` or another folder field.
- A folder can hold up to 5,000 files and 64 GB, including subfolders.
- Frame.io imports the original file, newest version of each stack. Preview-only files fail on their own.

## 2. Check the file names

Names decide how files pair and how ads are named. Ask for a listing or the user's naming if you can't see the files.

- Size tokens: `1x1`, `4x5`, `9x16`, `16x9`, `1.91x1`. Files pair when the base name and media type match: `hook1_4x5.mp4` + `hook1_9x16.mp4` become one ad.
- The separator before the token is set per account (`_`, `-`, both, or custom). A space does not pair by default.
- A file with no token takes the square slot.
- `name_thumbnail.jpg` attaches as the custom thumbnail of the video `name`.
- Images and videos never pair with each other.

## 3. Start the import

```json
ads_upload { "accountId": "act_123", "driveFolderUrl": "https://drive.google.com/drive/folders/..." }
```

Use `dropboxFolderUrl` or `frameioFolderUrl` the same way. URL and folder imports return a `jobId`.

## 4. Poll the job

- Call `ads_get_upload { jobId, compact: true }` until `complete` is true. Space the polls out.
- If `status` is `queued`, keep polling the same `jobId`. Do not submit again.
- When complete, call `ads_get_upload { jobId }` once without `compact` and keep the `batchId` from `result`.
- Report completed, failed and skipped counts. Each failed file has its own `error` and `code`.
- `result.thumbnailsAttached` explains why `total` can be lower than the number of files. It is not a lost file.
- `result.blocked` means Drive, Dropbox or Frame.io paused downloads. Report the counts and suggest retrying later.
- Relay refusal messages as they are, for example "We can't read that Dropbox folder. Check the link is complete and still active, that link sharing and downloads are on, and that it has no password." or "Frame.io is not connected. Connect Frame.io in the uploader first, then try again."
- `CLOUD_AUTH_REVOKED` means reconnect Frame.io or Dropbox in the web uploader.
- To stop an unwanted import, call `ads_cancel_job { jobId }`. Finished files stay usable.

## 5. Check the pairs

Call `ads_get_upload { batchId }` and list what will become ads: one line per ad with its linked sizes.
Flag files that did not pair as expected before going further. Fixing a file name and re-importing is cheaper than fixing live ads.

## 6. Decide the format

- One ad per file (or per size pair): the default. Continue below.
- Several cards people swipe: carousel-ads skill.
- Several assets in one ad: multi-media-ads skill.
- Creator or brand partnership: partnership-ads skill.

## 7. Choose the settings source

- Best: copy a proven ad with `copyFromAd`. Follow the launch-like-my-best-ad skill from step 3.
- A saved preset: `ads_list_presets { accountId }`, then `adPresetId`. Without a destination it reuses the preset's campaign and ad set and returns `PRESET_DESTINATION_USED`.
- Spread files across ad sets with `adSet.mode`: `single`, `perUpload` (one per file), `autoGroup` with `adsPerAdSet`, or `custom` with `groups`.
- Per-file copy goes in `texts.perAd`, keyed by file name (not path).

## 8. Preview, note, then create or queue

1. `ads_preview` with `uploadId` set to the `batchId`, plus the settings. Add `"options": { "status": "PAUSED" }` unless the user says otherwise.
2. Show ad set and ad counts, names, the size pairs per ad, budgets, link, CTA, identity and every warning. Fix `blocking: true` warnings.
3. Write the note: where the media came from, which settings it copies and why, budget, and when to review. Example:

   > 12 videos from the Frame.io "December UGC" share, paired into 6 ads (4x5 feed, 9x16 Stories and Reels). Copies ad 120210000000000001, best cost per lead last 30 days ($8.10 on 212 leads). One $30/day ad set per hook. Review cost per lead on Dec 14.

4. If `launch.mode` is `approval`: `ads_create` with the same body plus `reason` and `runTitle`. Share the returned `url`.
5. If `launch.mode` is `allowed`: show `LAUNCH_GOES_LIVE` and the note in chat, wait for a clear yes, then `ads_create`.
6. To let the user finish in the web app instead, `ads_save_build { accountId, name, notes, spec }` and share the link.
7. Poll `ads_get_job { jobId, compact: true }` after `still_running`. On a timeout, repeat the exact same call within 10 minutes or check `ads_list_history`; never start a second launch.

Prelaunch checks: see the launch-like-my-best-ad skill, `references/prelaunch-qa.md`.
