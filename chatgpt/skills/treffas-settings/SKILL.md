---
name: treffas-settings
description: Read or update Treffas account settings such as timezone, booking notices, calendar hours, notifications, pledges, and social links. Use when the user mentions settings, timezone, cancellation notice, or calendar hours in Treffas.
---

# Treffas settings

Resolve `organization_slug` with `get_organizations` when the user has not named a workspace. Pass it on every call. Do not ask for an API token.

Password, two-factor setup, language, booking link, and account deletion stay on the Treffas settings page. Do not try to change those here.

## Read first

Call `get_settings` before changing anything.

## Update

`update_setting` requires `field` and `value`. Change one field at a time. Fetch settings first.

Allowed fields include:

- `timezone` — IANA timezone such as `America/New_York`
- `date_format` — `dd/MM/yyyy` or `MM/dd/yyyy`
- `time_format` — `hh:mm a` or `HH:mm`
- `week_start` — `monday` or `sunday`
- `data_center` — `Asia`, `Europe`, `Australia/New Zealand`, or `USA/Canada`
- `coaching_type` — one of the coaching types already stored in Treffas
- `allow_cancellation` — `yes` or `no`
- `cancellation_notice`, `reschedulable_notice`, `minimum_booking_notice` — hours as a number string
- `advance_booking_notice` — `1`, `2`, or `3`
- `calendar_start`, `calendar_end` — `HH:mm`
- `calendar_hours` — `HH:mm-HH:mm`
- `slot_minutes` — minutes from 5 to 240
- `show_weekends`, `show_cancelled`, `notify_new`, `notify_change` — `on` or `off`
- `auto_logout` — `0`, `24`, `48`, or `64`
- `pledge_allow` — `on` or `off` (Stripe must be connected)
- `pledge_monthly`, `pledge_yearly` — `amount|CURRENCY`, for example `25|USD`
- `social_facebook`, `social_twitter`, `social_linkedin`, `social_instagram` — an `https://` URL, or `off`
