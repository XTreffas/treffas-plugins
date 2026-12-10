---
name: treffas-offers
description: List, create, update, or delete Treffas offers and packages. Use when the user mentions a package, offer, session price, duration, or what clients can book.
---

# Treffas offers

Resolve `organization_slug` with `get_organizations` when the user has not named a workspace. Pass it on every call. Do not ask for an API token.

## Read first

- List packages: `get_offers`.
- One package: `get_offer` with `offer_id`.
- Do not invent an offer id, price, duration, or visibility.

## Create

Call `create_offer` only when the user asked for a new package. Required fields are `name`, `description`, `price` (integer in the unit the API already uses), `duration` (minutes), `interval`, `status`, and `visibility`.

When another package exists, read it and reuse its `interval`, `status`, `visibility`, and currency pattern unless the user set different values. When none exist, ask for price, duration, and whether the package is public, private, or draft. Do not invent a price.

Optional fields, sent only when the user supplied them: `slots`, `participants`, `session`, `currency`, `number_of_sessions`, `meeting_type`, `blocked`, `special`, `fields`, `enable_payments`, `available`, `paypal_config`, `payment_flow`, `payment_option_type`, `landing_page`.

## Update and delete

`update_offer` requires `offer_id` and the same required fields. Fetch the offer, change only the requested fields, and send the full required set.

`delete_offer` needs `offer_id`. Show the package name and price, and wait for an explicit yes.
