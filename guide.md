# Treffas Claude plugin

This folder is the Claude plugin bundle. It teaches Claude how to use the Treffas connector at `https://mcp.treffas.com/mcp`. The MCP server lives in `treffas-mcp`. Submit that server as a connector and this folder as a plugin. Anthropic lists them separately.

Do not add a ChatGPT pack, OAuth config, scripts, or a `network` field here. Those fail directory validation unless the organization is Verified.

## Layout

| Requirement | File |
| --- | --- |
| Manifest | `.claude-plugin/plugin.json` |
| Remote connector, HTTPS, no secrets | `.mcp.json` |
| Skills with `name` and `description` | `skills/*/SKILL.md` |
| Listing description, 40 or more words, outside code blocks | `README.md` |
| License | `LICENSE` and `license` in `plugin.json` |
| Square PNG icon, 512–2048 px | `.claude-plugin/icon.png` |

`name` is `treffas`. Keep it lowercase. Do not use a reserved word such as `claude`, `plugin`, or `mcp` as the whole name. Raise `version` on each release.

The listing icon is taken the first time the plugin is saved or submitted. Changing `icon.png` later does not update the listing.

## Before you submit

1. Push this folder to GitHub. The repository can stay private during validation. It must be public before the listing goes live.
2. Open [claude.ai/directory/manage](https://claude.ai/directory/manage), choose Submit new, then Plugin bundle.
3. Enter `XTreffas/treffas-plugins`. If `.claude-plugin/plugin.json` is not at the repository root, set the plugin path to this folder.
4. Validate, fix every Blocking finding, and validate again.
5. On Data handling, say the plugin reads and writes Treffas account data through `mcp.treffas.com` only, stores nothing itself, and is not for people under 18.

Do not put API tokens, OAuth client secrets, or reviewer passwords in this folder.

## What the skills cover

Clients, bookings, packages, posts, surveys, audience, invoices, classic calendar events, email tags, settings, integrations (list and disconnect), and webhooks. Resolve the organization first with `treffas-workspace`.
