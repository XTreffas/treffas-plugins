---
name: treffas-email-tags
description: List, create, rename, assign, unassign, or delete Treffas email tags. Use when the user mentions an email tag, tagging a client or subscriber, or the email tags page in Treffas.
---

# Treffas email tags

Resolve `organization_slug` with `get_organizations` when the user has not named a workspace. Pass it on every call. Do not ask for an API token.

## Read first

- A list: `get_email_tags`.
- One tag: `get_email_tag` with `tag_id`.
- Do not invent a tag id.

## Create and update

`create_email_tag` requires both `name` and `description`.

`update_email_tag` requires `tag_id`. Send only the fields the user asked to change. Fetch the tag first. Keep the current name and description unless the user asked to change them.

## Assign, unassign, and delete

A tag is assigned to a client or a subscriber, not to a booking.

- Assign: `assign_email_tag` with `tag_id` plus `client_id`, `subscriber_id`, or `email`. Resolve the person with `get_clients` or `get_subscribers` first.
- Remove from a person: `unassign_email_tag` with the same person fields.
- Permanent delete: `delete_email_tag`. Show the name, then wait for an explicit yes.
