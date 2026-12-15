---
name: treffas-bookings
description: List, create, update, or cancel Treffas bookings and appointments. Use when the user mentions a session, appointment, or booking a client into a package. For classic calendar events that are not package bookings, use treffas-events.
---

# Treffas bookings

Resolve `organization_slug` with `get_organizations` when the user has not named a workspace. Pass it on every call. Do not ask for an API token.

## Read first

- Schedule or "what is on the calendar": `get_appointments`.
- One session: `get_appointment` with `appointment_id`.
- The package to book: `get_offers`, then `get_offer` with `offer_id` when you need one package. Do not invent an offer id.

## Create

Call `create_booking` only when the user asked to book a session. Required fields:

- `offer_id`
- `utc_bookingdate` and `coach_bookingdate`, both `YYYY-MM-DD HH:mm:ss`
- `firstname`, `lastname`, `email`
- `timezone_utc`, an IANA timezone such as `America/New_York`

Ask for a missing name, email, package, date, time, or timezone. Convert the user's local time into the UTC and coach-local values instead of guessing a timezone. Optional fields are `mobile`, `notes`, `address`, `other_infos`, `date`, `time`, `color`, `offer_fields`, `number_of_sessions`, and `booking_status`. Omit optional fields the user did not mention.

## Update and cancel

`update_appointment` requires `appointment_id` plus the same required booking fields. Fetch the appointment, change only what the user asked to change, and send the full required set.

`delete_appointment` removes the appointment. Show the client, package, and time, and wait for an explicit yes.
