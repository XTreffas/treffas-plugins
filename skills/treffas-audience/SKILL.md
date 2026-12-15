---
name: treffas-audience
description: List, add, update, unsubscribe, or delete Treffas audience subscribers. Use when the user mentions subscribers, audience, newsletter list, unsubscribe, or a free or paid subscriber in Treffas.
---

# Treffas audience

Resolve `organization_slug` with `get_organizations` when the user has not named a workspace. Pass it on every call. Do not ask for an API token.

These tools manage audience subscribers, not booking clients. Do not create paid subscribers, import a CSV, or convert free to paid.

## Read first

- A list: `get_subscribers`. Set `type` to `free` (default), `paid`, or `unsubscribed`. Use `email` only when the user asked to search.
- One subscriber: `get_subscriber` with `subscriber_id` from the list.
- Do not invent a subscriber id.

## Create and update

`create_subscriber` requires `firstname`, `lastname`, and `email`. Optional `phone`. This always creates a free subscriber. Confirm the user has permission to contact them.

`update_subscriber` requires `subscriber_id`. Send only the fields the user asked to change. Fetch the subscriber first.

## Unsubscribe and delete

- Stop email: `unsubscribe_subscriber` with `subscriber_id`. This keeps the person on the unsubscribed list.
- Remove from the audience: `delete_subscriber`. Show the name and email, then wait for an explicit yes.

If the user asked to add a paid subscriber or import a CSV, say that stays on the Treffas audience page.
