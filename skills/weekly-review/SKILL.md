---
name: weekly-review
description: Use when the user says "weekly review", "how did my ads do last week", "what should I pause or scale", "review my Meta account", "find wasted spend", "which ads are tired", or wants a performance review that ends in concrete changes queued for approval.
---

# Weekly review

Explain what changed, why it matters and which action the evidence supports. Deliver a short review, then queue each proposed change for approval with a note.
A request for a review is not permission to change live campaigns. Proposals wait for the user.

## 1. Set the context

- `ads_get_account { accountId }`: currency, timezone and `permissions` (is Agent Edit on Approval or Allowed?).
- Use the last completed week in the account timezone, compared with the week before. Leave out today.
- Confirm the goal: cost per purchase or per qualified lead, ROAS, or volume at a target cost. Use the owner's targets and budget ceiling.
- Note promotions, stock changes, tracking problems and big edits in either week.
- Close the loop: `ads_list_inbox_history { accountId, since: <two weeks ago> }` shows last time's proposals, their notes and outcomes. Say whether the expected effects happened.

## 2. Pull the numbers, top down

Start with the account, then campaigns, ad sets and ads. Stop drilling when it no longer changes a decision.

```json
ads_query_insights {
  "accountId": "act_123",
  "level": "campaign",
  "timeRange": { "since": "2026-11-23", "until": "2026-11-29" },
  "compare": { "type": "previous_period" },
  "fields": ["campaign_name", "spend", "purchases", "cost_per_purchase", "roas", "results", "cost_per_result"],
  "include": ["status", "budget"],
  "limit": 25
}
```

- Repeat at `level: "adset"` and `level: "ad"`, adding `frequency` and `link_ctr` for fatigue checks. Use `leads` and `cost_per_lead` for lead accounts.
- Each metric gets `.previous`, `.change` and `.change_pct` columns.
- Keep IDs and parent IDs for every row you might act on.
- `ads_campaign_health { accountId, campaignId }` adds delivery issues, learning status and rejection reasons.
- Read recent changes: `ads_list_change_history { accountId }` (Meta, including Ads Manager) and `ads_list_history { accountId, days: 7 }` (Ads Uploader).
- Check what is already waiting: `ads_list_edit_reviews { accountId }`. Don't propose the same change twice.
- A `pending` response means poll `ads_get_insights_job`. On 429 or `READS_GUARD_LIMIT`, report the wait and stop.

## 3. Add up without misleading

- Combined CPA is total spend divided by total comparable results. Combined ROAS is total value divided by total spend.
- Never average row-level CPA or ROAS. Never add reach, frequency or CTR across rows.
- Keep missing values apart from measured zeros. A change from zero has no percentage; state the amounts.
- Do not invent ROAS where there is no value tracking. Attributed revenue is not profit.
- Say so if pages were truncated or entities were missing.

## 4. Read the trends

- Rising spend with flat results: check allocation, auction prices, tracking and creative changes.
- Rising frequency with falling CTR and worse CPA can point to fatigue. Frequency alone does not.
- Higher CTR with worse results can mean the ad promises something the page does not deliver.
- Learning status is context, not a reason to pause.
- Big edits can reset learning. Size budget moves to the evidence.

## 5. Choose an action per object

| Action | Evidence | Check first |
| --- | --- | --- |
| Pause | Agreed loss cap reached, poor economics that persist, broken destination | Conversion delay, tracking, effect on the rest of the campaign |
| Scale | Good economics with useful volume | Margin, stock, budget ceiling, current bid and budget level |
| Refresh | Weakening creative with supporting frequency and CTR signals | A specific new concept, and the offer still holds |
| Hold | Thin or delayed evidence, or stable results | The next review date and what evidence is needed |

- No fixed frequency, CPA multiple or percentage rule. Use the owner's limits.
- Keep a working control when testing a replacement.
- Don't combine budget, audience and creative changes on one object unless that is the point.

## 6. Write the review

1. Three-line summary: spend, results, cost per result and the change from the week before.
2. What moved and why, with the numbers.
3. A table of proposals: object and ID, current value, proposed value, the reason, the expected effect and when to check.
4. Open questions the owner must answer (targets, ceilings, tracking).

## 7. Queue the proposals, each with a note

Every proposal gets its own `reason`. See the agent-inbox-approvals skill for how to write it.

```json
ads_edit_preview {
  "accountId": "act_123",
  "runTitle": "Weekly review Nov 23 to 29",
  "operations": [
    { "op": "set_budget", "level": "adset", "id": "120210000000000200", "daily": 90,
      "reason": "CPA $28 vs $35 target on 20 purchases, Nov 23 to 29 (prior week $30). +12.5% within the $500/day ceiling. Check Dec 6; revert if CPA is over $35." },
    { "op": "set_status", "level": "ad", "ids": ["120210000000000301"], "status": "PAUSED",
      "reason": "$164 spend, 0 purchases in 14 days; frequency 4.1 and link CTR down 38% week on week. Spend moves to the 3 converting ads in this ad set." }
  ]
}
```

- **Approval mode**: the preview returns a `reviewUrl`. Share it with the review. The user adjusts, runs or discards each item.
- **Allowed mode**: the preview returns a `planId` and does not queue anything. Show the plan and apply only what the user explicitly approves (edit-live-campaigns skill).
- Refresh proposals: prepare new ads with the launch-like-my-best-ad skill. With Launch on Approval, pass the same `runTitle` or `reviewId` to `ads_create` so the launch sits in the same run.
- Edits that cannot be expressed as operations (new targeting ideas, offer changes) go in the written review as questions, not proposals.

## 8. Next week

Start from step 1 again. Compare each outcome with the note's expected effect. Carry open questions forward with an owner instead of repeating the same suggestion.
