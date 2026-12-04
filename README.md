<p align="center">
  <img src="assets/meta-ads-mcp.png" alt="Meta Ads MCP by Ads Uploader" width="100%">
</p>

<h1 align="center">Ads Uploader: Meta Ads MCP</h1>

Read results, edit live campaigns with preview and reversible undo, and bulk launch Meta ads from images, videos or Google Drive. Duplicate campaigns, ad sets and ads, set Agent Inbox approvals per ad account, open agent-created builds in the Ads Uploader web app, and review History with the agent's notes.

**Requires a paid Ads Uploader plan and a connected Meta account with the permissions for the work you request. MCP access is not included in trials.**

[See the workflow](https://adsuploader.com/mcp-meta-ads) · [MCP setup and docs](https://adsuploader.com/docs/automation/mcp) · [Plans and pricing](https://adsuploader.com/pricing)

## Install

This bundle includes the hosted MCP connection and four reusable Meta ads skills. The hosted server uses streamable HTTP and OAuth sign-in in your browser.

### Claude Code plugin

Run these commands inside Claude Code:

```text
/plugin marketplace add adsuploader/meta-ads-mcp
/plugin install ads-uploader@ads-uploader
```

The plugin loads the server from the root `.mcp.json` and the four guides from `skills/`. Open `/mcp` and complete Ads Uploader sign-in when authentication is requested.

### Claude.ai, ChatGPT or Cursor custom connector

Add a custom MCP connector using this URL, then complete sign-in and consent in your browser:

```text
https://adsuploader.com/api/mcp
```

In Claude.ai, open **Settings > Connectors > Add custom connector**. In ChatGPT, use its custom connector setup if your plan and workspace allow it. In Cursor, add a remote MCP server in settings or use [Add Ads Uploader to Cursor](https://cursor.com/install-mcp?name=ads-uploader&config=eyJ1cmwiOiJodHRwczovL2Fkc3VwbG9hZGVyLmNvbS9hcGkvbWNwIn0%3D).

For Cursor, you can also add this to `~/.cursor/mcp.json` or a project `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "ads-uploader": {
      "url": "https://adsuploader.com/api/mcp"
    }
  }
}
```

The bundle includes `.cursor-plugin/plugin.json`, plus the root Agent Plugins `plugin.json` and `mcp.json` for compatible plugin hosts and directories. Adding only the connector URL connects the tools; it does not install the four local skills.

### Gemini CLI extension

```bash
gemini extensions install https://github.com/adsuploader/meta-ads-mcp
```

The extension loads `gemini-extension.json`, its hosted MCP server and the guidance in `GEMINI.md`. Complete OAuth sign-in when Gemini CLI requests authentication.

### Claude Code CLI connection

For the hosted tools without the plugin bundle:

```bash
claude mcp add --transport http ads-uploader https://adsuploader.com/api/mcp
```

Use either the plugin connection or this direct connection to avoid duplicate tool listings.

### Local stdio package

Use the local package when your agent needs to upload files directly from disk. It requires Node.js 18 or later.

```bash
npm install -g @adsuploader/cli @adsuploader/mcp
ads login
```

Configure your MCP host with:

```json
{
  "mcpServers": {
    "ads-uploader": {
      "command": "ads-mcp"
    }
  }
}
```

The local package reads the credentials saved by `ads login`. The hosted connection uses browser OAuth with no token copying. Ask your agent to **list my Meta ad accounts** to check either connection.

### Grok

See [Connect Ads Uploader to Grok](docs/connect-grok.md) for the custom connector URL, prerequisites and example prompts. That connection is awaiting an end-to-end test.

## Included skills

Each skill is a standalone guide with YAML metadata for skill directories and compatible agents. You can use its checklist without an Ads Uploader connection, or copy the skill folder into your host's supported skills location.

| Skill | When to use it |
| --- | --- |
| [meta-ads-naming](skills/meta-ads-naming/SKILL.md) | Set campaign, ad set and ad names that stay readable in bulk launches and reports |
| [meta-creative-testing](skills/meta-creative-testing/SKILL.md) | Plan a creative test with one variable, a budget, a review window and clear decision criteria |
| [meta-prelaunch-qa](skills/meta-prelaunch-qa/SKILL.md) | Check destinations, tracking, media, identity, budget, schedule and status before launch |
| [meta-weekly-review](skills/meta-weekly-review/SKILL.md) | Review results and propose pause, scale or refresh decisions with reasons and approval steps |

## Agent permissions and the Agent Inbox

Each ad account has its own agent settings in the Ads Uploader web app:

| Setting | Options |
| --- | --- |
| Visible | Show or hide the account from agents |
| Agent Read | Let agents read the account's data |
| Agent Launch | Off, Approval or Allowed |
| Agent Edit | Off, Approval or Allowed |

With **Approval**, launches, duplications and edit proposals wait in the Agent Inbox until a person approves them. With **Allowed**, launches and direct edits can run without an Inbox decision. Launch and Edit are separate permissions. The agent cannot change these settings through MCP.

## What your agent can do

| Workflow | Tools and behavior |
| --- | --- |
| Read results and diagnose delivery | Query Insights with `ads_query_insights`, follow async reports with `ads_get_insights_job`, inspect campaign health, audiences, conversions, library media and Meta change history |
| Browse accounts and settings | List accounts, campaigns, ad sets, ads and Pages; inspect an ad's creative, post links and rejection reasons |
| Edit live campaigns | Use `ads_edit_preview` for budgets, bids, status, targeting, ad set settings and supported creative text and link edits; apply a direct plan with `ads_edit_apply` |
| Undo reversible edits | `ads_edit_undo` prepares a restoration preview; review and apply it through the usual edit flow. Archive and delete cannot be undone |
| Launch in bulk | Upload images and videos from public HTTPS URLs, a public Google Drive folder or local files through stdio; copy an existing ad's settings and create new ads across campaigns and ad sets |
| Use supported formats | Single image and video, carousels, flexible ads, Multi Media ads, partnership ads and Product Showcase, subject to the selected source and Meta permissions |
| Review builds in the web app | Save, read, update or fork builds with `ads_save_build`, `ads_get_build`, `ads_update_build` and `ads_fork_build`; open the returned link in the Ads Uploader uploader |
| Duplicate | Preview and copy campaigns, ad sets or ads with `ads_duplicate_preview` and `ads_duplicate`. Post ID duplication can preserve the source post's engagement when requested |
| Review approvals and History | Read Inbox proposals and outcomes, launches and changes, including the agent's reasons and run notes |
| Manage supporting data | Browse and save presets, manage upload batches, inspect jobs, cancel remaining job work, and send issue reports or feature requests |

See [skills/ads-mcp/SKILL.md](skills/ads-mcp/SKILL.md) for the full tool reference, exact parameters, supported edit types, paging and availability requirements. Tool availability follows the account's access and permissions.

## A complete workflow

1. Confirm the signed-in user and the destination Meta ad account.
2. Read performance and current settings, then explain the proposed change with its reason.
3. Upload media or reuse an existing source ad, prepare the launch and save a build when useful.
4. Preview before creating, duplicating or editing. Inspect budgets, status, identities, destinations and warnings.
5. Respect the account's Launch and Edit modes. Share the Agent Inbox review link when approval is required; otherwise act within the user's approved scope.
6. Poll the returned job ID until complete and inspect partial failures before retrying.
7. Share the resulting build or review links and record the reason so the next review can use History.

Previews do not launch ads or apply live edits. They can prepare missing media, and an edit preview in Approval mode queues Inbox proposals. A live launch can start spending when its requested status and parent settings allow delivery. Request paused status when you want objects created without starting delivery.

## Partnership ads

Use uploaded media for Facebook or Instagram partnerships, or import a supported existing Instagram creator post. Set the partner and sponsor as shared choices or per ad or ad set where supported. Previews report the effective sponsors and check authorization.

Facebook post imports for this partnership flow, mixed post and upload batches, and Threads on imported posts are not supported. See the full reference before choosing the source and identity fields.

## Example prompts

- "Review last week's spend, purchases, cost per purchase and ROAS. Compare the previous week and propose changes with reasons."
- "Preview a budget change for these ad sets and show me the current and proposed values before applying it."
- "Upload this Google Drive folder, copy settings from this ad, and prepare a paused launch with a headline for each creative."
- "Save the agent's campaign build and give me the web app link so I can finish reviewing it."
- "Queue these campaign edits in the Agent Inbox for this account and include my weekly review notes."
- "Preview a copy of this campaign with a new name and budget, keeping the copy paused."
- "Show me what this agent changed last week, the reasons it gave and the approval outcomes."

## Privacy and security

The hosted connector authenticates with OAuth and PKCE. It does not ask you to paste Meta access tokens. It works through the Ads Uploader account and connected Meta permissions you authorize. The local stdio package uses credentials saved on your machine by `ads login`.

Media you supply is staged and processed for your ad account. Disconnect or revoke the connection when you no longer want it to have access. Read [PRIVACY.md](PRIVACY.md) for data handling and [SECURITY.md](SECURITY.md) for private vulnerability reporting.

This repository contains public documentation, skills and connector configuration. The hosted Ads Uploader product and its server implementation are not included here.

## Learn more

- [MCP workflow](https://adsuploader.com/mcp-meta-ads)
- [MCP setup and documentation](https://adsuploader.com/docs/automation/mcp)
- [Edits and the Agent Inbox](https://adsuploader.com/docs/automation/edits)
- [Insights](https://adsuploader.com/docs/automation/insights)
- [Plans and pricing](https://adsuploader.com/pricing)
- Support: **support@adsuploader.com**

## License

The documentation, examples, skills and connector configuration explicitly listed in [LICENSE-SCOPE.md](LICENSE-SCOPE.md) are available under the [MIT License](LICENSE). Retain the license and copyright notice when reusing those files. The manifest's `license` field refers to this public connector package.

Ads Uploader's hosted service, application, backend, MCP server implementation, API and CLI implementation, and separately distributed npm packages are outside this license. Service use remains subject to your subscription, permissions and [Terms of Service](https://adsuploader.com/terms-of-service).

The `assets/` directory, logos, brand artwork and trademarks are excluded. No right to imply affiliation or endorsement is granted.

The MIT licence covers only the files listed in LICENSE-SCOPE.md. Logos, brand artwork and the Ads Uploader service are excluded.
