---
name: treffas-posts
description: List, draft, publish, update, duplicate, trash, or delete Treffas posts. Use when the user mentions a post, article, newsletter, or content in Treffas.
---

# Treffas posts

Resolve `organization_slug` with `get_organizations` when the user has not named a workspace. Pass it on every call. `get_post_counts` also needs the numeric `organization_id` from `get_organizations`. Do not ask for an API token.

## Read first

- A list: `get_posts`. Use `page`, `per_page`, `sort`, `sort_type`, `filter`, `q`, or `include` only when the user asked to filter, search, or page.
- Counts: `get_post_counts`.
- One post: `get_post` with `post_id`.
- Do not invent a post id.

## Create and update

`create_post` requires `title`, `post` (the body as a string or object), and `extras` (a JSON object; use `{}` when the user gave no extras). Creating a post publishes it unless you set `status` to `draft`. Ask before publishing. Set `send_as_news_letter` only when the user asked to email it.

`update_post` requires `post_id`, `title`, `post`, and `extras`. Fetch the post, change only the requested fields, and send the full required set. Do not drop the existing body.

## Other actions

- Copy as a draft: `duplicate_post` with `post_id`.
- Move to or out of trash: `trash_post` with `is_trashed` `1` or `0`.
- Change status: `change_post_status` with `status` and `is_trashed`. Known statuses are `published` and `draft`. Fetch the post first.
- Publish again: `republish_post`.
- Permanent delete: `delete_post`. Show the title and wait for an explicit yes. Trashing is the step to offer when the user said "remove" without saying delete.
