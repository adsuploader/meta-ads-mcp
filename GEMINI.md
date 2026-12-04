# Ads Uploader

This extension connects to the hosted Ads Uploader MCP server over streamable HTTP with OAuth sign-in. It requires a paid Ads Uploader plan and a connected Meta account.

Use the server to read results, edit live campaigns with previews and reversible undo, bulk launch ads from images, videos or Google Drive, and duplicate campaigns, ad sets or ads. Agent Inbox approvals are set per ad account. Agent-created saved builds open in the Ads Uploader web app, and History retains activity with the agent's notes.

Read [skills/ads-mcp/SKILL.md](./skills/ads-mcp/SKILL.md) for the full tool reference and exact inputs before making a tool call. The four guides in [skills/](./skills/) cover naming, creative testing, prelaunch QA and weekly reviews.

- Confirm the signed-in user and destination ad account before changing data.
- Preview before creating, duplicating or editing. Explain the proposed objects, budgets, status and warnings.
- Respect the account's separate Launch and Edit permissions. In Approval mode, share the returned Agent Inbox link and wait for the user's decision there.
- Apply direct edits only within the user's approved scope. An undo starts with a restoration preview; archive and delete cannot be undone.
- Preview can prepare media or queue Inbox proposals. It does not launch ads or apply a live edit.
- Poll the returned job ID for long jobs, and inspect partial results before retrying.
