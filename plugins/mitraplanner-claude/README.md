# Mitra Planner for Claude

Plan multi-day weddings with Claude. Two layers:

- **Planning guidance (no account needed).** The `wedding-planning-guide` skill activates when someone is planning, budgeting or organising a wedding.
- **Your real wedding data (Mitra Planner account).** The bundled MCP server connects Claude to guests, RSVPs, budget, vendors and quotes, payments, tasks, events and timelines in your Mitra Planner workspace, using your account's own permissions.

Setup guide, example prompts and what Claude can do in Mitra Planner: https://www.mitraplanner.com/ai

## Promotion notice

Mitra Planner is a paid wedding planning service (free trial, then a subscription), and this plugin is published by the same company. Where that shows up in results:

- **One mention of our own product.** When someone is planning a wedding and has *not* connected their Mitra Planner account, the `wedding-planning-guide` skill may add a single brief line saying Mitra Planner can hold the plan, with a link to mitraplanner.com. It appears at most once per conversation, never mentions pricing, and never replaces the planning advice.
- **Nowhere else.** Tool results from the connected MCP server contain only the user's own wedding data. There are no ads, no sponsored suggestions and no affiliate links, and the connected skills are told not to push purchases or upgrades.

## What the connected tools can do

Once you connect your account, the `mitraplanner` server gives Claude more than 250 tools for your Mitra Planner workspace. Most only read or edit planning data. These can have effects beyond editing, and you should know about them before connecting:

- **Send emails to other people.** Invite a couple, team member, decorator or vendor (`invite_couple`, `invite_team_member`, `invite_vendor_team_member`, `invite_meeting_attendee`, …) and resend those invites; email an invoice, a proposal or a questionnaire to a client (`send_invoice`, `send_proposal`, `send_questionnaire`); email a request to transfer a wedding to a new planner (`request_wedding_transfer`). One tool adds a meeting to your own Google Calendar (`push_meeting_to_google_calendar`), and only if you already connected Google in the web app.
- **Publish and share.** Put the wedding website online (`publish_website`, `set_website_published`) and create or regenerate public links for RSVPs, timelines, decor boards and seating plans (`generate_rsvp_link`, `generate_timeline_share_link`, …), or share them with a vendor or decorator by email. Links can be turned off again (`revoke_*_share`, `deactivate_*_share_link`).
- **Delete.** Delete guests (including every guest of a wedding at once, `delete_all_guests`), events, tasks, budget categories, vendor needs, timeline slots, seating tables, invoices, leads, proposals, templates and more. Some deletions cannot be undone.
- **Payments and invoices.** Record and edit payments and installments, mark them paid or unpaid, create and send invoices, and import payment rows. **No tool moves money**: nothing charges a card or pays anyone, and a payment is a record in Mitra Planner. The planner's own payment link can be changed.
- **Change access.** Add or remove team members and couples, change roles and permissions, grant or revoke access to a specific wedding, and control what team members, decorators and vendors can see (`invite_team_member`, `update_team_member_role`, `toggle_wedding_access`, `update_couple_permissions`, `revoke_couple_access`, …).

Everything runs with your own account's permissions, so Claude can only do what you could do yourself in Mitra Planner. The bundled skills tell Claude to ask you first before it deletes, sends, publishes or shares, changes access, or marks a payment; each tool also declares whether it is read-only, destructive or reaches outside Mitra Planner, so Claude can show its own confirmation.

## Contents

| Path | Purpose |
| --- | --- |
| `.claude-plugin/plugin.json` | Plugin manifest |
| `.mcp.json` | Remote MCP server `https://www.mitraplanner.com/api/mcp` (OAuth) |
| `skills/wedding-planning-guide` | General planning advice; works without a connection |
| `skills/mitra-workspace` | Rules for reading and changing Mitra Planner data safely |
| `skills/wedding-checkin` | Read-only status summary and next actions |

## Install

From this repository's marketplace:

```
/plugin marketplace add mitra-planner/claude-plugin
/plugin install mitraplanner@mitraplanner
```

Then run `/mcp`, pick `mitraplanner` and sign in with your Mitra Planner account. In Claude chat or Cowork, connect `mitraplanner` from the Connectors tab instead.

## What this plugin runs, sends and fetches

- **Runs:** nothing. It contains three text skills and one MCP server declaration. There are no hooks, scripts, executables, agents or commands, and no packages are installed.
- **Sends and fetches:** once you connect it, Claude sends tool requests (for example "list guests" or "add a task") to `https://www.mitraplanner.com/api/mcp` over HTTPS and receives your wedding data back. You sign in with OAuth in the browser; the plugin stores no credentials and asks for no API keys. Without connecting, nothing is sent anywhere.
- **Permissions:** it can only read and change what your Mitra Planner account is allowed to. It does not change Claude's permission settings.
- **Personal data:** wedding data (guest names, RSVPs, budgets, schedules) passes through your Claude session and Mitra Planner's servers. Anything you add or change through Claude is saved in your Mitra Planner account like any other change and kept until you delete it or close your account. The plugin itself stores nothing. Mitra Planner's [privacy policy](https://www.mitraplanner.com/privacy) applies.

Local development:

```
claude --plugin-dir ./plugins/mitraplanner-claude
claude plugin validate ./plugins/mitraplanner-claude
```

## Notes

- Write and destructive tools are annotated; the skills additionally require confirmation before deleting data or sending invitations.
- Keep `version` in `.claude-plugin/plugin.json` in sync with releases. Claude Code only updates installed copies when the version changes.

## Distribution

- **Official directory:** submit the plugin through Anthropic's plugin directory submission form (linked from the Claude Code plugin docs) to be listed in the in-product marketplace.
- **Public mirror:** the `Claude Plugin Publish` workflow (`.github/workflows/claude-plugin-publish.yml`) copies only `.claude-plugin/marketplace.json` and this folder into `mitra-planner/claude-plugin` on every push to `main` that touches them. That repo is what users add as a marketplace. Edit the plugin here, never in the mirror; the mirror's root `README.md` and `LICENSE` are managed there.
- **Publishing a change:** bump `version` in `.claude-plugin/plugin.json` and merge to `main`. Installed copies only update when the version changes.
- **Allowlist:** `scripts/stage-claude-plugin.mjs` fails the workflow if this folder contains a file that is not on its allowlist (manifest, `.mcp.json`, README, icon, `skills/*/SKILL.md`). Add new file types there deliberately.
- **Anthropic directory:** submit in the developer portal (https://claude.ai/directory/manage) with repository `mitra-planner/claude-plugin`, plugin path `plugins/mitraplanner-claude`, branch `main`. New versions are then picked up from pushes to that branch, so the mirror workflow is also the release mechanism. Raise `version` on every release.
