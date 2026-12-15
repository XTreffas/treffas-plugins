---
name: treffas-integrations
description: List Treffas integrations or disconnect a connected one. Use when the user asks whether Zoom, Stripe, Google Calendar, or another integration is connected, or asks to disconnect it.
---

# Treffas integrations

Resolve `organization_slug` with `get_organizations` when the user has not named a workspace. Pass it on every call. Do not ask for an API token.

These tools list connections and can disconnect. Connecting, API keys, secrets, and bank accounts stay on the Treffas integrations page.

## Read first

- A list: `get_integrations`. Optional `status` `all` (default), `connected`, or `inactive`. Optional `category` `calendars`, `video`, `chat`, `payments`, `marketing`, or `other`.
- One integration: `get_integration` with `integration_id`.
- Do not invent an integration id. Responses never include secrets.

## Disconnect

`disconnect_integration` requires `integration_id` from the list. Fetch it first. Show the name, then wait for an explicit yes. Only a connected integration can be disconnected.

If the user asked to connect an integration or to see an API key, say that stays on the Treffas integrations page.
