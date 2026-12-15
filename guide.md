# Treffas Claude plugin

This folder is the Claude plugin bundle. It is separate from the Treffas MCP server in `treffas-mcp`. The plugin teaches Claude how to use the connector. The connector stays at `https://mcp.treffas.com/mcp`.

Submit the MCP server as an MCP connector and this folder as a plugin bundle. Anthropic lists them separately.

## What the directory checks

| Requirement | File |
| --- | --- |
| Manifest | `.claude-plugin/plugin.json` |
| Remote connector, HTTPS, no secrets | `.mcp.json` |
| Skills with `name` and `description` | `skills/*/SKILL.md` |
| Listing description, 40 or more words, outside code blocks | `README.md` |
| License | `LICENSE` and `license` in `plugin.json` |
| No macOS or Windows junk files | `.gitignore` |

`name` is `treffas`. It stays lowercase, uses the product name, and does not use a reserved word such as `claude`, `plugin`, or `mcp` as the whole name. Raise `version` on each release.

## Before you submit

1. Put this folder in a GitHub repository. The repository can be private during validation and must be public before the listing goes live.
2. From the parent folder, run `claude plugin validate ./treffas-plugin`.
3. Open [claude.ai/directory/manage](https://claude.ai/directory/manage), choose Submit new, then Plugin bundle.
4. Enter the repository. If this folder is not the repository root, set the plugin path to the folder that contains `.claude-plugin/plugin.json`.
5. Validate, fix every Blocking finding, and validate again.
6. On Data handling, say the plugin reads and writes Treffas account data through `mcp.treffas.com` only, stores nothing itself, and is not for people under 18.

Do not put API tokens, OAuth client secrets, or reviewer passwords in this folder.

## Phases

Ship Ask Treff areas onto MCP and this plugin in this order. Each phase needs a public `/api/v1/{org}/...` route, MCP tools, then a skill here and under `chatgpt/skills/`.

| Phase | Area | Status |
| --- | --- | --- |
| 1 | Surveys | Done |
| 2 | Audience | Done |
| 3 | Invoices | Done |
| 4 | Calendar events | Done |
| 5 | Email tags | Done |
| 6 | Settings | Done |
| 7 | Integrations (list and disconnect only) | Done |

Phase 1 MCP tools: `get_surveys`, `get_survey`, `create_survey`, `update_survey`, `change_survey_status`, `delete_survey`. Skill: `treffas-surveys`. Do not generate questions with AI, share, assign, or return individual answers.

Phase 2 MCP tools: `get_subscribers`, `get_subscriber`, `create_subscriber`, `update_subscriber`, `unsubscribe_subscriber`, `delete_subscriber`. Skill: `treffas-audience`. Free subscribers only for create. Do not import CSV or create paid subscribers.

Phase 3 MCP tools: `get_invoices`, `get_invoice`, `get_invoice_clients`, `create_invoice`, `send_invoice`, `remind_invoice`, `change_invoice_status`, `duplicate_invoice`, `delete_invoice`. Skill: `treffas-invoices`. Invoice clients are not booking clients. Do not set taxes, discounts, notes, PDFs, or subscriptions. Reminders and send email the client.

Phase 4 MCP tools: `get_events`, `get_event`, `create_event`, `update_event`, `delete_event`. Skill: `treffas-events`. Classic Treffas calendar events only. Not appointments, Google Calendar, or Outlook. Guest must be an existing Treffas client or `no_guest`. Video is Zoom or Google Meet when connected.

Phase 5 MCP tools: `get_email_tags`, `get_email_tag`, `create_email_tag`, `update_email_tag`, `assign_email_tag`, `unassign_email_tag`, `delete_email_tag`. Skill: `treffas-email-tags`. Name and description are both required. Assign to a client or subscriber.

Phase 6 MCP tools: `get_settings`, `update_setting`. Skill: `treffas-settings`. One field at a time. Password, 2FA setup, language, booking link, and account deletion stay on the settings page.

Phase 7 MCP tools: `get_integrations`, `get_integration`, `disconnect_integration`. Skill: `treffas-integrations`. List and disconnect only. Connecting, API keys, and secrets stay on the integrations page.
