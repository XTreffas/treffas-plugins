---
name: treffas-webhooks
description: List, create, update, or delete Treffas webhooks. Use when the user wants Treffas to notify another URL about clients, bookings, packages, or posts.
---

# Treffas webhooks

Resolve `organization_slug` with `get_organizations` when the user has not named a workspace. Pass it on every call. Do not ask for an API token.

## Read first

- List endpoints: `get_webhooks`.
- One endpoint: `get_webhook` with `webhook_id`.
- Do not invent a webhook id.

## Create and update

`create_webhook` needs an `https` `url` and a `type`. Ask for the destination URL. Use one of these event types, matching what the user asked to be notified about:

- `client.added`, `client.updated`, `client.deleted`
- `appointment.added`, `appointment.updated`, `appointment.deleted`
- `offer.added`, `offer.updated`, `offer.deleted`, `offer.list`
- `post.added`, `post.updated`, `post.deleted`

`update_webhook` needs `webhook_id`, `url`, and `type`. Fetch the webhook, change only the requested field, and send both `url` and `type`.

## Delete

`delete_webhook` needs `webhook_id`. Show the URL and event type, and wait for an explicit yes.
