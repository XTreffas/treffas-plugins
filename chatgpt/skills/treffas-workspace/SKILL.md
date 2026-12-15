---
name: treffas-workspace
description: Resolve the signed-in Treffas user and organization before other Treffas work. Use when the user mentions Treffas, a coaching workspace, which organization to use, or who is signed in.
---

# Treffas workspace

Use the Treffas connector. Do not ask for an API token, client secret, or password. Sign-in is the connector's OAuth flow.

## Resolve the organization

1. If the user named an organization, use that slug for the rest of the turn.
2. Otherwise call `get_organizations`.
3. One organization: use its slug without asking.
4. Several organizations: list the names and ask which one to use. Stop until they choose.
5. Pass `organization_slug` on every later organization-scoped tool call in the turn.

`get_organizations` takes no arguments. `get_user` takes the optional `organization_slug` and returns the signed-in user for that workspace.

## When to load another skill

- Clients: `treffas-clients`
- Bookings and appointments: `treffas-bookings`
- Packages and offers: `treffas-offers`
- Posts: `treffas-posts`
- Surveys: `treffas-surveys`
- Audience: `treffas-audience`
- Invoices: `treffas-invoices`
- Calendar events: `treffas-events`
- Email tags: `treffas-email-tags`
- Settings: `treffas-settings`
- Integrations: `treffas-integrations`
- Webhooks: `treffas-webhooks`

Read the current record before an update. State the record and wait for an explicit yes before any `delete_*` tool.
