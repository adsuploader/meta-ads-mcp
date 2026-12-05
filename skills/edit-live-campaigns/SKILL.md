---
name: edit-live-campaigns
description: Use when the user says "pause these ads", "raise the budget on", "cut spend on", "change the bid", "add a country", "exclude this audience", "fix the headline on a live ad", "rename", "change the end date", "undo that change", or wants any change to existing Meta campaigns, ad sets or ads.
---

# Edit live campaigns: preview, apply, undo

Every edit starts as a preview of the current and proposed values. Depending on the account's Agent Edit permission, the preview either waits in the user's Agent Inbox (Approval) or returns a plan you apply after the user confirms (Allowed).

## 1. Read before you change

- Find the objects: `ads_list_campaigns`, `ads_list_adsets` or `ads_list_ads` with `accountId`, `search` and `status: "all"` to include paused items. Keep IDs.
- Read current settings: `ads_get_adset { accountId, adSetId }` for budget, bid and targeting; `ads_get_ad { accountId, adId }` for creative.
- Gather the evidence for the note: `ads_query_insights` for the period that justifies the change.
- Check recent changes so you don't fight them: `ads_list_change_history { accountId }` (Meta's log, including Ads Manager) and `ads_list_history { accountId, type: "changes" }` (Ads Uploader).
- Check what is already waiting: `ads_list_edit_reviews { accountId }`. Pending identical suggestions are reused, not queued twice.

## 2. Pick the operations

| Change | `op` | Levels | Inputs |
| --- | --- | --- | --- |
| Pause or turn on | `set_status` | campaign, adset, ad | `ids` (up to 50), `status`: `ACTIVE` or `PAUSED` |
| Budget | `set_budget` | owner of the budget | `id`, `daily` or `lifetime` (major units, e.g. `120`) |
| Bid strategy or cap | `set_bid` | campaign (CBO) or adset | `bid_strategy`, `bid_amount`, or `roas_floor` (2.5 = 250%) |
| Schedule | `set_schedule` | campaign `stop_time`; adset `start_time`, `end_time` | ISO time with timezone; `null` removes the end |
| Audience | `set_targeting` | adset | `add`, `remove`, `set`; IDs from `ads_search_targeting` |
| Ad set settings | `set_adset_settings` | adset | `optimization_goal`, `promoted_object`, `attribution_spec`, `dsa_beneficiary`, and more |
| Ad text and links | `set_creative` | ad | `primary_text`, `headline`, `description`, `call_to_action`, `link`, `display_link`, `url_tags`, or `texts`, `cards` |
| Spend limits | `set_spend_cap`, `set_adset_spend_limits` | campaign, adset | amounts; `null` or `0` clears |
| Name | `rename` | any | `id`, `name` |
| Archive or delete | `archive`, `delete` | any | `ids`; cannot be undone |

- Up to 100 objects per preview. Archive or delete must be the only change to that object.
- Budgets stay where they live. Daily to lifetime switches are refused.
- Changing an image or video is not an edit. Launch a new ad (launch-like-my-best-ad skill).
- `set_creative` makes a new creative on the same ad ID. Likes, comments and shares stay with the old post (`ENGAGEMENT_RESET`). Flexible, catalog and partnership creatives are refused with `CREATIVE_EDIT_UNSUPPORTED`.

## 3. Write a note for every operation

Put a `reason` on each operation (it overrides the top-level `reason`). It is shown next to the change in the Agent Inbox and kept in History. Say what the data shows, what changes and what you expect. See the agent-inbox-approvals skill for examples.

## 4. Preview

```json
ads_edit_preview {
  "accountId": "act_123",
  "runTitle": "Weekly budget moves",
  "idempotencyKey": "weekly-2026-12-05-a",
  "operations": [
    { "op": "set_budget", "level": "adset", "id": "120210000000000200", "daily": 90,
      "reason": "CPA $28 vs $35 target over Nov 24 to 30 on 20 purchases. +12.5% to buy more volume while under target. Check CPA Dec 8." },
    { "op": "set_status", "level": "ad", "ids": ["120210000000000301", "120210000000000302"], "status": "PAUSED",
      "reason": "Both spent over $150 with no purchase in 14 days while the ad set averaged a $31 CPA. Pausing moves spend to the 3 ads that convert." }
  ]
}
```

- Reuse the same `idempotencyKey` if the call times out. `PREVIEW_IN_PROGRESS` means wait a few seconds and repeat it.
- In the same conversation, pass the `reviewId` from the first preview so related changes form one run.
- `detail: "full"` shows full before and after values, for example the whole resulting audience.
- Read `skipped` for deleted or archived objects and `NO_CHANGE` for values that already match.

## 5a. Approval mode (`mode: "review"`)

The preview queued the changes. It returns `reviewId`, `reviewUrl` and proposal IDs. `nothingQueued: true` means every change already matched Meta.

- Share the `reviewUrl`. Do not call `ads_edit_apply`: it returns `EDITS_REVIEW_REQUIRED`.
- The user can adjust values and notes, run or discard each item in the Agent Inbox.
- Follow up with the agent-inbox-approvals skill.

## 5b. Allowed mode (`planId`)

1. Show every change with before and after values, and every warning.
2. Read `requiredConfirmations`. Ask the user to approve each one explicitly:
   - `spend`: turning on or raising spend. Flag `confirmSpend`.
   - `live_change`: a change to an active object. Flag `confirmLiveChange`.
   - `large_change`: a budget change over 50% either way. Flag `allowLargeChange`.
   - `irreversible`: archive or delete. Flag `confirmIrreversible`.
3. Within 15 minutes, call `ads_edit_apply { accountId, planId, ...flags }`. Set a flag only after the user approved that kind of change.
4. Each change returns `applied`, `failed`, `skipped` or `pending`. `still_running` means call again with the same `planId`. `DRIFTED` means the value changed since preview; that change was skipped.
5. Never retry a partial apply blindly. Read `ads_get_edit { accountId, editId }` and current values first.

## 6. Undo

1. Find the edit: `ads_list_history { accountId, type: "changes" }` or `ads_list_inbox_history { accountId, status: "applied" }`. Keep the `editId`.
2. `ads_edit_undo { accountId, editId, reason }` makes a preview that restores the before values. It applies nothing.
3. Then follow 5a or 5b as for any preview.

Archive and delete cannot be undone. The web app has no Undo button for Meta changes: undo goes through the agent.

## 7. Report back

List each object with old value, new value and outcome. Give the review link in Approval mode. Say when you will check the effect.
