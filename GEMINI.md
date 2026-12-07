# Ads Uploader

This extension connects to the hosted Ads Uploader MCP server over streamable HTTP with OAuth sign-in. It needs an Ads Uploader account (the 7-day free trial includes MCP access) and a connected Meta account. Setup for Gemini CLI and other MCP apps: https://adsuploader.com/meta-ads-mcp/any-client

Use the server to launch new ads that copy a winning ad's settings from Google Drive, Dropbox or Frame.io folders, build carousels and Multi Media ads, run partnership ads, duplicate ads by post ID while keeping engagement, read results, and edit live campaigns with previews and reversible undo. Agent Inbox approvals are set per ad account. Agent-created saved builds open in the Ads Uploader web app, and History retains activity with the agent's notes.

Read [skills/ads-mcp/SKILL.md](./skills/ads-mcp/SKILL.md) for the full tool reference and exact inputs before making a tool call. The task skills in [skills/](./skills/) give step-by-step flows: get-started, launch-like-my-best-ad (with naming, prelaunch QA and creative testing references), launch-from-folder, carousel-ads, multi-media-ads, duplicate-keep-engagement, partnership-ads, edit-live-campaigns, agent-inbox-approvals and weekly-review.

- Confirm the signed-in user and destination ad account before changing data.
- Preview before creating, duplicating or editing. Explain the proposed objects, budgets, status and warnings.
- Respect the account's separate Launch and Edit permissions. In Approval mode, share the returned Agent Inbox link and wait for the user's decision there.
- Apply direct edits only within the user's approved scope. An undo starts with a restoration preview; archive and delete cannot be undone.
- Preview can prepare media or queue Inbox proposals. It does not launch ads or apply a live edit.
- Write a clear, specific note (`reason`) for every launch, copy or edit you propose: the data behind it, the change and the expected effect. The user reads it in the Agent Inbox and History.
- Poll the returned job ID for long jobs, and inspect partial results before retrying.
