---
description: Show what is waiting in your Agent Inbox and what your agent changed recently, with its notes
argument-hint: "[ad account] [days of history, e.g. 7]"
---
Summarize the Agent Inbox and recent agent activity. Treat anything the user typed after the command as their request.

Follow the `agent-inbox-approvals` skill. This is read-only: change nothing unless the user asks.

1. Call `ads_whoami` and confirm the ad account. Read `ads_get_account` for `permissions` (Launch and Edit: off, approval or allowed).
2. Waiting now: call `ads_list_edit_reviews { accountId }`, then `ads_get_edit_review { accountId, reviewId }` for each open run. List each run title, each waiting item (what changes, old and new value) and its note. Include waiting launches and copies.
3. Give the link to each run: `https://adsuploader.com/dashboard/inbox?account_id=<id>&review=<reviewId>`.
4. Recent history: call `ads_list_inbox_history { accountId, since }` for the requested days (7 if none given). Group by run. Show applied, failed, cancelled and skipped items with their notes and outcomes. Point out where the user edited a value or note (`userEdited`, `revisions`).
5. Add `ads_list_history { accountId, days: 7 }` for launches and changes from every source, including the web app.
6. End with what needs the user: items waiting, failures to look at, and copies that need a step retried. Offer to cancel (`ads_edit_cancel`), discard a launch (`ads_discard_launch`) or undo an applied edit (`ads_edit_undo`), each only on request.
