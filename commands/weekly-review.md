---
description: Review last week's Meta ad performance and queue pause, scale or refresh proposals for approval, each with a note
argument-hint: "[ad account] [period, e.g. \"last week\" or \"Nov 23 to 29\"]"
---
Run a weekly Meta ads review. Request: $ARGUMENTS

Follow the `weekly-review` skill. In order:

1. Call `ads_whoami` and confirm the ad account. Read `ads_get_account` for currency, timezone and `permissions.edit`.
2. Use the last completed week in the account timezone unless a period was given, compared with the period before.
3. Read last time's proposals and outcomes with `ads_list_inbox_history` and say whether the expected effects happened.
4. Pull account, campaign, ad set and ad results with `ads_query_insights` and `compare: { "type": "previous_period" }`. Add `ads_campaign_health`, `ads_list_change_history` and `ads_list_edit_reviews` for delivery issues, recent changes and what is already waiting.
5. Add up correctly: total spend over total results, never averaged ratios, never summed reach, frequency or CTR.
6. Write the review: a three-line summary, what moved and why, a proposals table (object, ID, current, proposed, reason, expected effect, check date) and open questions.
7. Queue the proposals with one `ads_edit_preview` call, a `runTitle` such as "Weekly review <dates>", and a specific `reason` on every operation. Share the `reviewUrl`. If the account applies edits directly, show the plan and apply nothing until the user approves each change.
