---
name: agent-inbox-approvals
description: Use when the user says "what's waiting in my Agent Inbox", "what did you queue", "did my approvals go through", "cancel those suggestions", "discard that launch", "show me what changed last week and why", or when you are about to propose any launch, copy or edit for approval and need to write its note.
---

# Agent Inbox approvals and notes

The Agent Inbox (**Activity > Agent Inbox**, `/dashboard/inbox`) is where the agent's suggestions wait for the user. Each row has an Action, Item, Change (old value struck through, new value below), **Notes**, and Status.
The Notes column is the "why" column. You write it. The user reads it before approving, can edit it, and it stays with the change in Review and History.

## What lands in the Inbox

| Permission on the account | Setting | Goes to the Inbox |
| --- | --- | --- |
| Agent Edit | Approval | Every `ads_edit_preview` and `ads_edit_undo` |
| Agent Launch | Approval | `ads_create` launches (saved as builds), `ads_duplicate` and `ads_duplicate_by_post` copies |
| Either | Allowed | Nothing waits. Direct edits still appear as Done with their notes |

Read the account's settings with `ads_get_account { accountId }` (`permissions`). Only the user can change them, at **Account > Permissions**.

## Always write a note

Every launch, copy or edit you propose carries a note. No exceptions.

- Where it goes: `reason` on `ads_edit_preview` (top level, or per operation, which overrides the top level), `ads_edit_undo`, `ads_duplicate`, `ads_duplicate_by_post`, and `ads_create` when Launch is Approval. With Launch Allowed, `ads_create` ignores `reason` (`IGNORED_FIELD`), so give the same note to the user in chat.
- Name the run with `runTitle`. If the user named it, use their exact words. Reuse the same `runTitle` and `reviewId` so related edits, copies and launches are approved together.
- Length: up to 1,000 characters. Aim for two or three sentences.

A good note has four parts:

1. **Evidence**: the metric, the numbers, the comparison and the dates.
2. **Change**: what moves, from what to what.
3. **Expected effect**: what should happen and roughly how much.
4. **Check**: when you will look again, and what would make you reverse it.

| Weak | Strong |
| --- | --- |
| "Scaling winner." | "CPA $28 vs $35 target, Nov 24 to 30, 20 purchases. Daily budget 80 to 90 (+12.5%) to add volume while under target. Expect 2 to 3 more purchases a week. Check Dec 8; revert if CPA is over $35." |
| "Pausing bad ads." | "Spent $164 and $151 with no purchase in 14 days; ad set CPA is $31. Pausing moves spend to the 3 ads that convert. Reversible." |
| "New creative." | "New hooks for the top ad (cost per lead $8.10, 30 days). Same audience and budget, paused. Review cost per lead Dec 14 against $8.10." |

Rules for notes:

- Use real numbers from tool results. Never invent or round away a weak result.
- Use the account currency and dates in the account timezone.
- Say when evidence is thin ("only 4 conversions").
- No personal data, tokens or ad codes in notes.
- One note per distinct reason. If two changes have different reasons, give each its own `reason`.

## What's waiting now

1. `ads_list_edit_reviews { accountId }` lists runs with status counts. Add `include: "proposals"` for the items.
2. `ads_get_edit_review { accountId, reviewId }` shows one run: each suggestion, its status, its note, and `copies[].status` for duplications.
3. Waiting launches show as Launch rows. `ads_list_builds { accountId }` lists the builds behind them.
4. Summarize for the user: run title, what each item changes, its note, and the link `/dashboard/inbox?account_id=<id>&review=<reviewId>`.

Statuses: Waiting, Running (agents see `applying`), Done, Needs Attention (part of a copy finished), Failed, Not Sent Yet (still waiting), Skipped, No Longer Exists, Undone.

## What happened (recent history)

- `ads_list_inbox_history { accountId, since, until }` returns the last 90 days of suggestions and direct edits with `reason`, `runTitle`, before and after, and the outcome. Filter by `status` (`waiting`, `applied`, `failed`, `cancelled`, `skipped`, `stale`), `kind` (`edit`, `duplicate`), `action` or `reviewId`.
- `userEdited` and `revisions[]` show where the user changed your value or note before approving. Learn from it: if the user keeps trimming your budget increases, propose smaller ones.
- `ads_list_history { accountId, days: 7 }` lists launches and changes made through Ads Uploader from every source, including the web app. `ads_get_launch { accountId, launchId }` gives one launch's ads and outcomes.
- `ads_list_change_history { accountId }` is Meta's own log, including changes made in Ads Manager.

## Cancel, discard or fix

| User wants | Tool |
| --- | --- |
| Drop some or all edit suggestions in a run | `ads_edit_cancel { accountId, reviewId, proposalIds? }`. Omit IDs to cancel every pending item. Nothing changes in Meta |
| Clean up duplicate suggestions across runs | `ads_edit_cancel { accountId, reviewId: <older run>, duplicatesOnly: true }` |
| Drop a waiting launch | `ads_discard_launch { accountId, buildId }`. The build stays; `ads_delete_build` removes it |
| Reverse an applied edit | `ads_edit_undo { accountId, editId, reason }`, then approve it like any edit |
| Retry a failed copy step | The Agent Inbox offers a retry when `retryable` is true. Never re-run the whole copy |

- Applied suggestions cannot be cancelled. The refusal includes the `editId` to undo.
- Launches that already started cannot be discarded.
- Reviews hold up to 200 suggestions. Waiting suggestions stay up to 90 days after the run's last change; finished runs leave the Inbox after seven days.

## After the user approves

- Do not re-submit or poll for a job that does not exist yet. Read `ads_get_edit_review` or `ads_list_inbox_history` when the user says they approved.
- Report applied, failed and skipped items with their reasons. "Not Sent Yet" items can be run again from the Inbox without a new suggestion.
- At the next review, compare the outcome with the note's expected effect and say whether it held.
