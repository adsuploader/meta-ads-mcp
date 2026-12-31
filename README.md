<p align="center">
  <img src="https://raw.githubusercontent.com/adsuploader/.github/main/assets/meta-ads-mcp.png" alt="Meta Ads MCP by Ads Uploader" width="100%">
</p>

# Ads Uploader: Meta Ads MCP

The deepest Meta Ads connector for AI agents. Works on its own or with the Ads Uploader web app.

Report on, edit and bulk launch Meta ads from Claude, ChatGPT, Grok Build (formerly Cursor), Codex, Antigravity or an always-on agent such as Grok Bot, OpenClaw or Hermes Agent. Launch new ads that copy the settings of an ad you already run, straight from your computer or a Google Drive, Dropbox or Frame.io folder. Build carousels and Multi Media ads, run partnership ads, duplicate ads by post ID while keeping their likes, comments and shares, and edit live campaigns with a preview and undo.

**You set the rules.** Teach your agent your business, how you buy media and your SOPs, and it decides within them. Ads Uploader carries out its changes and adds no AI optimisation or suggestions of its own. Every change your agent proposes carries its note on why, and per ad account you choose whether launches and edits wait in your Agent Inbox, run on their own or stay off.

**Needs an Ads Uploader account and a connected Meta account with the permissions for the work you request. The 7-day free trial (no card) includes full MCP, CLI and API access.**

[How it works](https://adsuploader.com/meta-ads-mcp) · [Pick your app](https://adsuploader.com/meta-ads-mcp#apps) · [MCP setup and docs](https://adsuploader.com/docs/automation/mcp) · [Plans and pricing](https://adsuploader.com/pricing)

## Install

This bundle includes the hosted MCP connection, ten task skills, the full tool reference skill and five slash commands. The hosted server uses streamable HTTP and OAuth sign-in in your browser.

### Claude Code plugin

Run these commands inside Claude Code:

```text
/plugin marketplace add adsuploader/meta-ads-mcp
/plugin install ads-uploader@ads-uploader
```

The plugin loads the server from the root `.mcp.json`, the skills from `skills/` and the slash commands from `commands/`. Open `/mcp` and complete Ads Uploader sign-in when authentication is requested.

### Claude, ChatGPT, Grok Build (formerly Cursor), Codex or Antigravity

Add a custom MCP connector using this URL, then complete sign-in and consent in your browser:

```text
https://adsuploader.com/api/mcp
```

Each app has its own page with the exact steps and what to ask first:

| App | Setup page |
| --- | --- |
| Claude (claude.ai, Claude Desktop and Claude Code) | [adsuploader.com/meta-ads-mcp/claude](https://adsuploader.com/meta-ads-mcp/claude) |
| ChatGPT (the Ads Uploader app) | [adsuploader.com/meta-ads-mcp/chatgpt](https://adsuploader.com/meta-ads-mcp/chatgpt) |
| Grok Build (formerly Cursor) | [adsuploader.com/meta-ads-mcp/grok-build](https://adsuploader.com/meta-ads-mcp/grok-build) |
| Codex | [adsuploader.com/meta-ads-mcp/codex](https://adsuploader.com/meta-ads-mcp/codex) |
| Google Antigravity | [adsuploader.com/meta-ads-mcp/antigravity](https://adsuploader.com/meta-ads-mcp/antigravity) |
| VS Code, Gemini CLI or any other MCP app | [adsuploader.com/meta-ads-mcp/any-client](https://adsuploader.com/meta-ads-mcp/any-client) |

In Grok Build you can also use [Add Ads Uploader to Grok Build](https://cursor.com/install-mcp?name=ads-uploader&config=eyJ1cmwiOiJodHRwczovL2Fkc3VwbG9hZGVyLmNvbS9hcGkvbWNwIn0%3D), or add this to `~/.cursor/mcp.json` or a project `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "ads-uploader": {
      "url": "https://adsuploader.com/api/mcp"
    }
  }
}
```

The bundle includes `.cursor-plugin/plugin.json`, plus the root Agent Plugins `plugin.json` and `mcp.json` for compatible plugin hosts and directories. Adding only the connector URL connects the tools; it does not install the local skills or commands.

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

### Launching from files on your computer

Agents that can read your files (Claude Code, Codex, Grok Build) launch ads from files on your computer through the hosted connection: they request upload links and send each file up. Chat apps without file access can use Google Drive, Dropbox or Frame.io links instead. If you'd rather point at a folder from your terminal, use the [Ads Uploader CLI](https://adsuploader.com/docs/automation/cli). The hosted connection uses browser OAuth with no token copying. Ask your agent to **list my Meta ad accounts** to check the connection.

### Always-on agents: Grok Bot, OpenClaw, Hermes Agent and OpenAI dots

Agents that work on their own, from a server or their own cloud computer, sign in with an Ads Uploader API key instead of a browser. Create a key under **Account > MCP, CLI & API** and send it to `https://adsuploader.com/api/mcp` as an `Authorization: Bearer adk_...` header. OpenAI dots connect through the Ads Uploader plugin in ChatGPT instead. Each page shows where the key goes:

- [Grok Bot](https://adsuploader.com/meta-ads-mcp/grok-bot)
- [OpenClaw](https://adsuploader.com/meta-ads-mcp/openclaw)
- [Hermes Agent](https://adsuploader.com/meta-ads-mcp/hermes-agent)
- [OpenAI dots](https://adsuploader.com/meta-ads-mcp/chatgpt-dots)
- [Any agent on your own server](https://adsuploader.com/meta-ads-mcp/remote-agents)

Keep the key out of chats and repositories. [API keys](https://adsuploader.com/docs/automation/api-keys) explains how to revoke one.

## Included skills

Each skill is a step-by-step guide with YAML metadata for skill directories and compatible agents. Each one names the exact tools and parameters to use, the checks to run and what to tell you. You can copy a skill folder into your host's supported skills location.

| Skill | When to use it |
| --- | --- |
| [get-started](skills/get-started/SKILL.md) | Connect, check the signed-in user, choose an ad account, read its agent permissions and pick a first task |
| [launch-like-my-best-ad](skills/launch-like-my-best-ad/SKILL.md) | Find your best ad from results, then launch new media with its settings (`copyFromAd`). Includes naming, prelaunch QA and creative testing references |
| [launch-from-folder](skills/launch-from-folder/SKILL.md) | Import a Google Drive, Dropbox or Frame.io folder or media links, pair sizes such as 4x5 and 9x16, and launch |
| [carousel-ads](skills/carousel-ads/SKILL.md) | Build carousels with per-card headlines, descriptions and links, including size-pair cards, and edit live card text |
| [multi-media-ads](skills/multi-media-ads/SKILL.md) | Put 2 to 10 images or videos in one ad: Multi Media with text per asset, or flexible with shared text |
| [duplicate-keep-engagement](skills/duplicate-keep-engagement/SKILL.md) | Duplicate ads by post ID so the copies keep their likes, comments and shares |
| [partnership-ads](skills/partnership-ads/SKILL.md) | Run partnership ads with your own media and a partner identity, or from a creator's Instagram post |
| [edit-live-campaigns](skills/edit-live-campaigns/SKILL.md) | Preview, apply and undo changes to budgets, bids, status, schedules, targeting, ad set settings and ad text |
| [agent-inbox-approvals](skills/agent-inbox-approvals/SKILL.md) | Write the note behind every proposed change, check what is waiting, read outcomes, cancel or discard |
| [weekly-review](skills/weekly-review/SKILL.md) | Review the week's results and queue pause, scale or refresh proposals for approval, each with a note |
| [ads-mcp](skills/ads-mcp/SKILL.md) | Full tool reference: every tool, parameter, limit and error |

## Slash commands

In Claude Code the plugin adds these commands, namespaced as `/ads-uploader:<name>`. Skills run the same way, so `launch-from-folder` and `weekly-review` are skills you can call directly:

| Command | What it does |
| --- | --- |
| [launch-like-winner](commands/launch-like-winner.md) | Launch new media copying your best ad's settings |
| launch-from-folder (skill) | Import a Drive, Dropbox or Frame.io folder or links and launch it |
| [duplicate-post](commands/duplicate-post.md) | Duplicate ads by post ID, keeping engagement |
| weekly-review (skill) | Review last week and queue proposals with notes |
| [inbox](commands/inbox.md) | Show what is waiting in your Agent Inbox and recent agent activity |

## Your rules, your sign-off

Ads Uploader is the hands, not the brain. Your agent reads Meta's data and decides by the rules you give it, in its instructions, memory or skills. Ads Uploader makes no recommendations of its own, and creative enhancements start as your source ad has them, so off stays off.

Each ad account has its own agent settings in the Ads Uploader web app:

| Setting | Options |
| --- | --- |
| Visible | Show or hide the account from agents |
| Agent Read | Let agents read the account's data |
| Agent Launch | Off, Approval or Allowed |
| Agent Edit | Off, Approval or Allowed |

With **Approval**, launches, duplications and edit proposals wait in the [Agent Inbox](https://adsuploader.com/agent-inbox) until a person approves them. With **Allowed**, they run without an Inbox decision. Agent Edit starts on Approval and Agent Launch starts on Allowed; set Launch to Approval if you want launches to wait too. The agent cannot change these settings through MCP.

## What your agent can do

| Workflow | Tools and behavior |
| --- | --- |
| Read results and diagnose delivery | Query Insights with `ads_query_insights`, follow async reports with `ads_get_insights_job`, inspect campaign health, audiences, conversions, library media and Meta change history |
| Browse accounts and settings | List accounts, campaigns, ad sets, ads and Pages; inspect an ad's creative, post links and rejection reasons |
| Edit live campaigns | Use `ads_edit_preview` for budgets, bids, status, targeting, ad set settings and supported creative text and link edits; apply a direct plan with `ads_edit_apply` |
| Undo reversible edits | `ads_edit_undo` prepares a restoration preview; review and apply it through the usual edit flow. Archive and delete cannot be undone |
| Launch in bulk | Import images and videos from Google Drive, Dropbox or Frame.io folders, public HTTPS links, or files on your computer; pair sizes such as 4x5 and 9x16 by file name; copy an existing ad's settings and create new ads across campaigns and ad sets |
| Use supported formats | Single image and video, carousels, flexible ads, Multi Media ads, partnership ads and Product Showcase, subject to the selected source and Meta permissions |
| Review builds in the web app | Save, read, update or fork builds with `ads_save_build`, `ads_get_build`, `ads_update_build` and `ads_fork_build`; open the returned link in the Ads Uploader uploader |
| Duplicate | Preview and copy campaigns, ad sets or ads with `ads_duplicate_preview` and `ads_duplicate`. Duplicate by post ID with `ads_duplicate_by_post_preview` and `ads_duplicate_by_post` to keep the source post's likes, comments and shares |
| Review approvals and History | Every proposed launch, copy and edit carries the agent's note (`reason`), shown in the Agent Inbox Notes column where you can edit it, and kept in History. Read proposals and outcomes with `ads_list_edit_reviews`, `ads_get_edit_review` and `ads_list_inbox_history` |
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

- "Find my best ad from the last 30 days and launch the videos in this Google Drive folder with the same settings, paused."
- "Import this Frame.io share, pair the 4x5 and 9x16 versions, and queue the launch in my Agent Inbox."
- "Build a carousel from these five product images with a headline and link on each card."
- "Put these four videos into one Multi Media ad with a different headline for each."
- "Duplicate my top ad into the scaling campaign as a new ad set and keep its likes and comments."
- "Run this creator's Instagram post as a partnership ad with our brand Page."
- "Check last week against the rules in my AGENTS.md and send any changes to my Agent Inbox with a note for each."
- "What's waiting in my Agent Inbox, and what did you change last week and why?"
- "Undo yesterday's budget change on the prospecting ad set."

## Privacy and security

The hosted connector authenticates with OAuth and PKCE, or with an Ads Uploader API key for agents that run on their own. It never asks you to paste Meta access tokens. It works through the Ads Uploader account and connected Meta permissions you authorize.

Media you supply is staged and processed for your ad account. Disconnect or revoke the connection when you no longer want it to have access. Read [PRIVACY.md](PRIVACY.md) for data handling and [SECURITY.md](SECURITY.md) for private vulnerability reporting.

This repository contains public documentation, skills and connector configuration. The hosted Ads Uploader product and its server implementation are not included here.

## Learn more

- [Meta Ads MCP](https://adsuploader.com/meta-ads-mcp) and [Meta Ads CLI](https://adsuploader.com/meta-ads-cli)
- [Agent Inbox](https://adsuploader.com/agent-inbox) · [Reporting](https://adsuploader.com/facebook-ads-reporting) · [Editing live ads](https://adsuploader.com/edit-facebook-ads) · [Duplicating ads](https://adsuploader.com/duplicate-facebook-ads)
- [Google Drive, Dropbox and Frame.io imports](https://adsuploader.com/integrations)
- [MCP setup and documentation](https://adsuploader.com/docs/automation/mcp) · [API keys](https://adsuploader.com/docs/automation/api-keys) · [Edits and the Agent Inbox](https://adsuploader.com/docs/automation/edits) · [Insights](https://adsuploader.com/docs/automation/insights)
- [Plans and pricing](https://adsuploader.com/pricing)
- Support: **support@adsuploader.com**

## License

The documentation, examples, skills and connector configuration explicitly listed in [LICENSE-SCOPE.md](LICENSE-SCOPE.md) are available under the [MIT License](LICENSE). Retain the license and copyright notice when reusing those files. The manifest's `license` field refers to this public connector package.

Ads Uploader's hosted service, application, backend, MCP server implementation, API and CLI implementation, and separately distributed npm packages are outside this license. Service use remains subject to your subscription, permissions and [Terms of Service](https://adsuploader.com/terms-of-service).

The `assets/` directory, logos, brand artwork and trademarks are excluded. No right to imply affiliation or endorsement is granted.

The MIT licence covers only the files listed in LICENSE-SCOPE.md. Logos, brand artwork and the Ads Uploader service are excluded.
