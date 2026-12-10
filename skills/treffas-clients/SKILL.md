---
name: treffas-clients
description: Look up, create, update, or delete Treffas clients. Use when the user mentions a client, contact, email address, phone number, or client notes in Treffas.
---

# Treffas clients

Resolve `organization_slug` with `get_organizations` when the user has not named a workspace. Pass it on every call. Do not ask for an API token.

## Read first

- Known id: `get_client` with `client_id`.
- Known email, or a list: `get_clients`. Pass `email` only when filtering by email.
- Do not invent a client id.

## Create

Call `create_client` only after you have every required field: `firstname`, `lastname`, `email`, `mobile`, `address`, `address_2`, `country`, `city`, `state`, `zipcode`, `notes`, and `timezone` (an IANA name such as `Asia/Manila`). Ask for anything the user did not provide. Do not fill gaps with placeholders.

## Update

`update_client` and `update_client_by_email` send the full client record. Fetch the client, change only the fields the user asked to change, and send every required field back. Use `update_client` with `client_id` when you have an id. Use `update_client_by_email` when the user identified the client by email and you do not have an id.

## Delete

`delete_client` needs `client_id`. `delete_client_by_email` needs `email`. Show the client's name and email and wait for an explicit yes before either call.
