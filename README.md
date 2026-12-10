# Treffas

Manage clients, bookings, packages, posts, and webhooks in a Treffas coaching workspace from a conversation with Claude.

## Use it

Install the plugin, then connect the Treffas connector and sign in with your Treffas account. Ask Claude to look up today's schedule, add a client, book a session, update a package, publish or draft a post, or register a webhook. Claude reads the matching record before it changes anything, and it asks you to confirm before it deletes a client, booking, package, post, or webhook.

If you belong to more than one organization, name the workspace you want, or pick one when Claude lists them.

## Data

This plugin does not store data and does not include an API token. Tool calls go to your Treffas account through the connector at `https://mcp.treffas.com/mcp`. Those calls can send and receive client names, email addresses, phone numbers, addresses, notes, timezones, offer and appointment details, post content, webhook URLs, and organization identifiers. Retention and sharing follow the Treffas privacy policy at https://treffas.com/privacy-policy. Connector documentation is at https://mcp.treffas.com/docs/mcp.
