---
name: treffas-surveys
description: List, create, rename, pause, activate, or delete Treffas surveys. Use when the user mentions a survey, questionnaire, form, respondents, or pausing a survey in Treffas.
---

# Treffas surveys

Resolve `organization_slug` with `get_organizations` when the user has not named a workspace. Pass it on every call. Do not ask for an API token.

These tools do not generate questions with AI, share a survey, assign it to a package, or return individual answers.

## Read first

- A list: `get_surveys`. Each row includes `id`, `name`, `status` (`active` or `inactive`), `respondents_count`, and `linked_package_ids`.
- One survey: `get_survey` with `survey_id`. This includes question text, not answers.
- Do not invent a survey id.

## Create and update

`create_survey` requires `name`. Optional `description` and `status` (`active` or `inactive`, default `active`). Creating a survey does not add questions.

`update_survey` requires `survey_id`. Send only `name` and/or `description`. Fetch the survey first and keep the current name unless the user asked to rename it.

## Status and delete

- Pause: `change_survey_status` with `status` `inactive`.
- Activate: `change_survey_status` with `status` `active`.
- Permanent delete: `delete_survey`. Show the name and respondent count, then wait for an explicit yes.

If the user asked to share, assign, or read individual responses, say that stays in the Treffas survey page.
