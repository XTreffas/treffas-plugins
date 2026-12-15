---
name: treffas-events
description: List, create, update, or delete classic Treffas calendar events. Use when the user mentions a calendar event, a personal event on the calendar, or inviting a guest to an event. Do not use for package bookings or appointments.
---

# Treffas calendar events

Resolve `organization_slug` with `get_organizations` when the user has not named a workspace. Pass it on every call. Do not ask for an API token.

These tools manage classic Treffas calendar events. They are not appointments. Do not create, edit, or delete Google Calendar or Outlook events. For a package booking, use `treffas-bookings`.

## Read first

- A list: `get_events`. Default range is the next 30 days (`upcoming`). Other ranges: `today`, `week`, `month`, `all`. Optional `from` and `to` as `YYYY-MM-DD`.
- One event: `get_event` with `event_id` from the list.
- Do not invent an event id. An appointment id is not an event id.

## Create

`create_event` requires `name`, `description`, `date` (`YYYY-MM-DD`), `time`, and `time_end` (`HH:mm` in the coach timezone). The end time must be after the start. Do not create an event in the past.

A guest is optional. If the user named a person, resolve them with `get_clients` and pass `client_id` or `email`. If they said no guest, set `no_guest` to true. Do not invent a guest.

Optional `conference_type`: `zoom` or `google meet`, only when that integration is connected.

## Update and delete

`update_event` requires `event_id`. Send only the fields the user asked to change. Fetch the event first.

`delete_event` removes the event. Show the name, date, and time, then wait for an explicit yes. This does not cancel an appointment.
