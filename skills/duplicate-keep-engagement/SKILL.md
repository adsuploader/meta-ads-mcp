---
name: duplicate-keep-engagement
description: Use when the user says "duplicate this ad and keep the likes and comments", "copy by post ID", "move my winner to a new ad set without losing social proof", "scale this ad keeping its engagement", or gives a Page post ID to copy.
---

# Duplicate ads and keep their engagement

A post-ID copy points the new ad at the same Page post as the original. Every copy shows the same likes, comments and shares, and new engagement on any copy shows on all of them.
Use this only when the user wants to keep engagement. For an ordinary copy of a campaign, ad set or ad, use `ads_duplicate_preview` and `ads_duplicate` instead.

## 1. Find the source ads

- The user gave post IDs (`<pageId>_<postId>`): use them as `postIds`.
- The user named an ad or "my best ad": find it with `ads_list_ads { accountId, search }` or rank ads with `ads_query_insights` at `level: "ad"`. Social proof fields such as `post_reactions`, `post_comments` and `post_shares` help show why it is worth keeping.
- `ads_get_ad { accountId, adId }` returns `effectiveObjectStoryId` and the post links, so you can show the user the post being reused.
- Source and destination must be in the same ad account.

## 2. Choose the destination

The destination is always an existing campaign (`campaignId`).

| User wants | Fields |
| --- | --- |
| Into an existing ad set | `adSetId` |
| One new ad set for all copies | `adSetId` (template ad set in the destination campaign) + `newAdSet: { name }` |
| One new ad set per copied ad | `adSetId` (template) + `newAdSetPerAd: { name: "Scale {AdName}" }` |

- New ad sets copy targeting, budget, schedule and bid from the template ad set, not from the source ad's ad set.
- For a brand-new empty campaign: first put one ad set in it with no ads (for example `ads_duplicate` of an ad set with `deepCopy: false`), then use that ad set as the template with `newAdSet` or `newAdSetPerAd`. Do not copy the ads into the template itself.
- Before copying into a new ad set, read the template with `ads_get_adset { accountId, adSetId }` and confirm its audience and budget with the user.
- An ad set holds up to 50 ads, paused ones included. Choose another ad set or `newAdSetPerAd` if it is full.
- Name copies with `adNamePattern`, for example `"{AdName} | scale"`.

## 3. Preview

```json
ads_duplicate_by_post_preview {
  "accountId": "act_123",
  "postIds": ["111222333_444555666"],
  "campaignId": "120210000000000100",
  "adSetId": "120210000000000200",
  "newAdSetPerAd": { "name": "Scale {AdName}" },
  "adNamePattern": "{AdName} | scale",
  "paused": true
}
```

- Set `paused: true` unless the user says otherwise.
- If a post matches more than one ad, the preview returns `sourceCandidates` with `requiresSourceSelection: true` and no `resolvedRequest`. Show the candidates, let the user pick, and preview again with `adIds` instead of `postIds`. Never send both.
- Show the source-to-destination plan: each source ad, its destination ad set and the new name.
- Dynamic or flexible creative ads cannot keep shared engagement. They are copied by creative ID: the copy starts with the engagement so far and then grows its own. The preview lists them as warnings. Explain this and get the user's choice.

## 4. Write the note

Every copy carries a note the user sees in the Agent Inbox and History. Include why this ad, the evidence, and what the copy should do:

> Ad "Before and after v2" has 1,240 reactions and 186 comments and the best cost per purchase in the account over Nov 5 to Dec 4 ($19.80 on 71 purchases). Copies it by post ID into Scaling US, one new $100/day ad set, paused, so the new ad set starts with that social proof. Review cost per purchase on Dec 12.

## 5. Submit

```json
ads_duplicate_by_post {
  "accountId": "act_123",
  "adIds": ["120210000000000001"],
  "campaignId": "120210000000000100",
  "adSetId": "120210000000000200",
  "newAdSetPerAd": { "name": "Scale {AdName}" },
  "adNamePattern": "{AdName} | scale",
  "paused": true,
  "acknowledgeWarnings": true,
  "reason": "<the note>",
  "runTitle": "Scale winners keeping engagement"
}
```

- Send the fields from the preview's `resolvedRequest` (it pins the exact `adIds`) plus `accountId`, so the reviewed selection is kept.
- Set `acknowledgeWarnings: true` only after the user accepted the listed warnings, or `useCreativeId: true` if they chose creative-ID copies.
- Post-ID copies never need `confirmSpend`.
- Running it again creates the copies again. Do not resubmit to check progress.

What happens next depends on the account's Agent Launch permission:

- **Approval**: returns `status: "pending_approval"` and a `reviewUrl`. Nothing is copied yet. Share the link. Do not retry or poll. Each copied ad has its own row in the Agent Inbox and can be approved or rejected alone.
- **Allowed**: the job starts. If it returns `still_running`, poll `ads_get_duplication { jobId }` until `complete` is true.
- **Off**: refused with `AGENT_LAUNCH_DISABLED`. Point the user to **Account > Permissions**.

## 6. Check the result

- Report every `created`, `failed` and `skipped` entry with IDs and names.
- A `partial` result means some copies exist. Report each `newId`, its current name, the failed step and the error. Never run the copy again: it would make a second copy. If `retryable` is true, the user can retry that step from the Agent Inbox.
- For approved runs, `ads_get_edit_review { accountId, reviewId }` shows `copies[].status`: `pending`, `approved`, `made`, `partial`, `failed` or `rejected`.
- Confirm a copy kept the post: `ads_get_ad { accountId, adId: <copy> }` should show the same `effectiveObjectStoryId` as the source.
- History lists these copies as Duplicate rows with `duplicate: "post"`, under the agent's source (such as MCP): `ads_list_history { accountId, source: "mcp" }`.
