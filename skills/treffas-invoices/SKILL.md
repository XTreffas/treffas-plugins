---
name: treffas-invoices
description: List, create, send, remind, mark, duplicate, or delete Treffas invoices. Use when the user mentions an invoice, unpaid bill, past due, payment reminder, or invoice share link in Treffas.
---

# Treffas invoices

Resolve `organization_slug` with `get_organizations` when the user has not named a workspace. Pass it on every call. Do not ask for an API token.

Invoices use the connected invoice service. If a call returns `invoices-not-connected`, say to connect invoices on the Treffas invoices page. Do not create taxes, discounts, notes, PDFs, or subscriptions from these tools.

Invoice clients are not booking clients. Do not pass a `get_clients` id to invoice tools.

## Read first

- A list: `get_invoices`. Set `status` to `all` (default), `draft`, `sent`, `paid`, `due`, `unpaid`, or `past_due`. Unpaid is sent plus due. Past due is a sent invoice whose due date is before today.
- Filter with `email` or invoice `client_id` only when the user named a person.
- One invoice: `get_invoice` with `invoice_id`. This includes line items and `share_url`.
- Billing people: `get_invoice_clients`.
- Do not invent an invoice id.

## Create

`create_invoice` needs `item`, `price`, and `due_date`, plus `invoice_client_id` or `email` from `get_invoice_clients`. Optional `qty` (default 1), `currency` (default USD), `name`, and `send`.

A new invoice is a draft unless `send` is true. Sending emails the client. Confirm before `send` is true.

## Change, send, and delete

Fetch the invoice first.

- Email it: `send_invoice`.
- Payment reminder: `remind_invoice` with `reminder_message`. Only a sent invoice can be reminded. This emails the client. Confirm first.
- Mark paid or return to draft: `change_invoice_status` with `status` `paid` or `draft`. Only a sent invoice can change.
- Copy: `duplicate_invoice`. This saves a draft named with `(Copy)`.
- Permanent delete: `delete_invoice`. Show the name, client, and amount, then wait for an explicit yes.

If the user asked for taxes, discounts, notes, a PDF, or subscriptions, say that stays on the Treffas invoice page.
