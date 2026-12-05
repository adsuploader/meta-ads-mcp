---
name: get-started
description: Use when the user says "set up Ads Uploader", "connect my Meta ads", "is the connector working", "which ad accounts can you see", "what can you do with my ads", or is using the Ads Uploader MCP for the first time.
---

# Get started with Ads Uploader

Goal: confirm the connection, pick the ad account, read what the agent is allowed to do there, and give the user a useful first task.
Everything in this skill is read-only. Nothing here changes an ad.

## 1. Check the connection

1. Call `ads_whoami`. It returns the signed-in Ads Uploader user and the API host.
2. If the Ads Uploader tools are missing, tell the user how to connect:
   - Claude Code with this plugin: run `/mcp`, choose **ads-uploader** and finish the browser sign-in.
   - Claude Code without the plugin: `claude mcp add --transport http ads-uploader https://adsuploader.com/api/mcp`.
   - Claude.ai, ChatGPT or Cursor: add a custom connector with `https://adsuploader.com/api/mcp`, then sign in and approve.
   - Uploading files straight from the user's computer needs the Ads Uploader CLI, which the user installs themselves (https://adsuploader.com/docs/automation/cli). Never install software on the user's behalf.
3. Read errors plainly:
   - A `SUBSCRIPTION_REQUIRED` error means the trial or subscription has ended. Show the user the message and its subscribe link; don't retry.
   - `ads_whoami` returns `trialDaysLeft`; mention the days left when the user is on the free trial.
   - "Facebook connection expired" means reconnect Facebook under **Account > Integrations** (Dashboard > Integrations) in the web app.
   - `Run 'ads login' in your terminal first.` comes from the local package only.

## 2. Pick the ad account

1. Call `ads_list_accounts`.
2. If there is more than one account, show name, ID and currency, and ask which one. Never guess.
3. Call `ads_get_account { accountId }`. Note the currency, timezone, status, spend cap and `permissions`.

Use the account's currency and timezone in every number and date you report later.

## 3. Explain what the agent may do on this account

`ads_get_account` returns `permissions` with `visible`, `read`, `launch` and `edit`, each `off`, `approval` or `allowed`.

| Permission | Covers | Off | Approval | Allowed |
| --- | --- | --- | --- | --- |
| Agent Launch | New ads and copies | Refused | Held in the Agent Inbox (launches as saved builds) | Sent to Meta after preview |
| Agent Edit | Changes to existing campaigns, ad sets and ads | Refused | Queued in the Agent Inbox | Applied after preview, with confirmation flags |

- Agent Launch starts on **Allowed** and Agent Edit starts on **Approval** until the user saves a choice.
- The agent cannot change these settings. The user changes them at **Account > Permissions** (`/dashboard/permissions`), per account or as an account-wide default.
- If the user wants to see every launch and copy before it happens, suggest setting Agent Launch to **Approval** for this account.
- Errors that point to that page: `ACCOUNT_HIDDEN`, `AGENT_READ_DISABLED`, `AGENT_LAUNCH_DISABLED`, `EDITS_NOT_ENABLED_FOR_ACCOUNT`. `EDITS_REVIEW_REQUIRED` means the change must be approved in the Agent Inbox.

## 4. Explain the two ways to work

- **On its own, end to end.** The agent reads results, previews, and launches, copies or edits within the account's permissions.
- **Alongside the Ads Uploader web app.** The agent saves its work with `ads_save_build`. The returned link opens the build in the web uploader, where the user can check and finish it. The user can also give the agent a build reference (`build_...`) from the uploader to read or change.

Both ways share the same places:

- **Agent Inbox** (**Activity > Agent Inbox**, `/dashboard/inbox`): suggestions waiting for approval, each with the agent's note.
- **History** (**Activity > History**, `/dashboard/history`): launches, copies and edits made through Ads Uploader, from the web app, Duplicator, MCP, CLI and API, for up to 90 days.

## 5. Take a quick read of the account (optional)

Show the user something real before suggesting work:

```json
ads_query_insights {
  "accountId": "act_123",
  "level": "campaign",
  "datePreset": "last_7d",
  "fields": ["campaign_name", "spend", "results", "cost_per_result"],
  "sort": { "field": "spend", "direction": "desc" },
  "limit": 10
}
```

- If the response says `status: "pending"`, call `ads_get_insights_job { accountId, jobId, waitSeconds: 15 }`. Do not repeat the query.
- Never add reach, frequency or CTR across rows.
- On a 429 or `READS_GUARD_LIMIT`, tell the user the wait and stop. Do not retry in a loop.

## 6. Suggest a first task

Offer three or four of these, matched to what you saw:

- "Find my best ad from the last 30 days and launch these new videos with the same settings." (skill: launch-like-my-best-ad)
- "Import this Google Drive, Dropbox or Frame.io folder and launch it." (skill: launch-from-folder)
- "Build a carousel from these images with a headline on each card." (skill: carousel-ads)
- "Put these five assets into one ad." (skill: multi-media-ads)
- "Copy my top ad into the scaling campaign and keep its likes and comments." (skill: duplicate-keep-engagement)
- "Run partnership ads with this creator." (skill: partnership-ads)
- "Lower the budget on ad set X and pause the two worst ads." (skill: edit-live-campaigns)
- "Review last week and queue your recommendations in my Agent Inbox." (skill: weekly-review)
- "What's waiting in my Agent Inbox?" (skill: agent-inbox-approvals)

In Claude Code, the plugin also adds slash commands: `/ads-uploader:launch-like-winner`, `/ads-uploader:launch-from-folder`, `/ads-uploader:duplicate-post`, `/ads-uploader:weekly-review` and `/ads-uploader:inbox`.

## Rules that apply to every later task

- Preview before any launch, copy or edit, and show the user what will change.
- Create ads paused unless the user says otherwise.
- Every launch, copy or edit you propose carries a note: the reason, the data behind it and the expected effect. The user sees it in the Agent Inbox and History. See the agent-inbox-approvals skill.
- If a goal needs something the tools cannot do, offer `ads_request_feature`. For a tool that misbehaves, offer `ads_report_issue`. Show the user exactly what will be sent and call only after they agree. Include no names, emails, ad copy or tokens.
