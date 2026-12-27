---
name: launch-like-my-best-ad
description: Use when the user says "launch new ads like my best ad", "copy the settings of my winning ad", "use my top ad as a template", "launch these creatives with the same setup as ad X", or wants new images or videos launched with an existing ad's targeting, placements, identity, link and copy.
---

# Launch new ads that copy your best ad

This is the core Ads Uploader flow. Pick a proven ad, then launch new media with its settings through `copyFromAd`.
The new ads inherit the template's ad set settings, targeting, Page and Instagram identity, link, CTA and copy unless you override them.

## 1. Pick the account and the goal

- Confirm `accountId` (`ads_list_accounts` if unknown).
- Agree what "best" means before you look: lowest cost per purchase, highest ROAS, lowest cost per lead, or most results at an acceptable cost.
- Agree the date range. Use the last 30 days unless the user says otherwise.

## 2. Find the winner (skip if the user gave an ad ID)

```json
ads_query_insights {
  "accountId": "act_123",
  "level": "ad",
  "datePreset": "last_30d",
  "fields": ["ad_id", "ad_name", "spend", "purchases", "cost_per_purchase", "roas"],
  "where": [{ "field": "spend", "operator": "gt", "value": 100 }],
  "sort": { "field": "spend", "direction": "desc" },
  "limit": 25,
  "include": ["status", "creative"]
}
```

- For lead accounts use `leads` and `cost_per_lead`. Use `results` and `cost_per_result` to judge against each ad set's own optimization goal. Check field IDs with `ads_list_insight_fields { accountId, search }` when unsure.
- Set the spend floor so tiny ads with one lucky conversion drop out.
- A `pending` response means poll `ads_get_insights_job { accountId, jobId, waitSeconds: 15 }`.
- Show the top three with spend, results, cost per result and the dates. Let the user choose. Keep the ad ID.

## 3. Check the template

1. `ads_get_ad { accountId, adId }`. Confirm `canCopySettingsFrom` is true. Note the status, Page and Instagram identity, link, CTA, and the ad's campaign and ad set IDs.
2. `ads_get_adset { accountId, adSetId }`. Read targeting, included and excluded custom audiences, budget and optimization goal.
3. Tell the user in two or three lines what will be copied, so there are no surprises.

## 4. Get the new media

- From a Google Drive, Dropbox or Frame.io folder or links: follow the launch-from-folder skill until you have a `batchId`.
- From an earlier upload: `ads_list_uploads { accountId }`, then `ads_get_upload { batchId }`.
- Size pairs such as `hook1_4x5.mp4` and `hook1_9x16.mp4` become one ad, with each size sent to the placements it suits.

## 5. Choose where the new ads go

| User wants | Request fields |
| --- | --- |
| Inside the winner's ad set | `campaign: { id }` and `adSet: { id }` from the template |
| New ad set in the winner's campaign | `campaign: { id }` and `adSet: { name }`, or `adSet: { mode: "perUpload" }` for one ad set per file |
| A new campaign | `campaign: { name }` |

- With `copyFromAd` and no `campaign` or `adSet`, a new campaign and ad set are made from the template's settings. The template's own campaign and ad set are used only when you pass their IDs.
- Launches held for approval (and saved builds) must go into the template's campaign or a new campaign, and into the template's own ad set or a new one. To land in another existing campaign or ad set, copy from an ad that lives there.
- `adSet.dailyBudget` sets ad set budgets. Do not set it under a campaign budget (CBO); use `campaign.dailyBudget` for a new CBO campaign.

## 6. Set text and names

- Omit `texts` to keep the winner's copy. Or set `texts.common` for all ads, or `texts.perAd` keyed by file name.
- To drop a copied field, send an empty list, for example `"descriptions": []`.
- Name ads with `adNamePattern`, for example `"{clean:} | {date:short}"`. See [references/naming.md](references/naming.md).

## 7. Preview

Build one body and send it to `ads_preview`:

```json
{
  "accountId": "act_123",
  "uploadId": "batch_abc",
  "copyFromAd": "120210000000000001",
  "campaign": { "id": "120210000000000100" },
  "adSet": { "name": "New hooks | Dec", "dailyBudget": 50 },
  "adNamePattern": "{clean:} | {date:short}",
  "options": { "status": "PAUSED" }
}
```

Show the user: number of ad sets and ads, names, budgets, targeting summary, identity, link and CTA, and every warning. Fix anything with `blocking: true`.
Run the checks in [references/prelaunch-qa.md](references/prelaunch-qa.md). Create paused unless the user says otherwise.

Read `launch.mode` in the preview:

- `allowed`: create goes straight to Meta. Show the `LAUNCH_GOES_LIVE` warning and wait for an explicit yes.
- `approval`: create holds the launch in the Agent Inbox.

## 8. Write the note, then create or queue

Write a note for this launch. It is the "why" the user reads next to it in the Agent Inbox and later in History. Up to 1,000 characters. Include the evidence, the change and the expected effect.

> Copies settings from ad "UGC Hook 3" (120210000000000001), the lowest cost per purchase over Nov 5 to Dec 4: $21.40 on 64 purchases against a $29 account average. Adds 3 new videos from the December Drive folder as a new $50/day ad set, paused. Expect cost per purchase near $25 in week one. Review on Dec 12.

- `approval`: call `ads_create` with the same body plus `reason` (the note) and `runTitle` (the user's words if they named the run). It returns `approval_required`, a `url` and a `buildId`. Share the link. Nothing exists in Meta until the user approves.
- `allowed`: `reason` and `runTitle` are ignored (`IGNORED_FIELD`), so give the user the same note in chat before they confirm. Then call `ads_create` with the same body.
- The user wants to check it in the web app first: `ads_save_build { accountId, name, notes, spec }` with the note in `notes`, and share the link.

## 9. Follow the job

- `ads_create` may return `still_running` with a `jobId`. Poll `ads_get_job { jobId, compact: true }` until `complete` is true.
- If a call times out, do not start a new launch. Within 10 minutes, repeat the exact same arguments, or poll the known `jobId`, or check `ads_list_history { accountId, type: "launches" }`.
- Report created ad IDs, names and statuses, and every failure with its message. Never retry a partial job blindly.

## Testing new creative against the winner

Keep the winner running as the control. Put the new ads in their own ad set when spend between them must be controlled. Agree the review date and the decision rule before launch. See [references/creative-testing.md](references/creative-testing.md).
