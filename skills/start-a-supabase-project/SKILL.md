---
name: start-a-supabase-project
description: Use when someone wants to create a new Supabase project, needs a database or backend for a new app, asks what a project costs, or wants to restore a paused project or pause one they no longer use.
metadata:
  sovra-title: Start a new Supabase project
  sovra-example: Start a new Supabase project for my book club app
---

# Start a new Supabase project

A project is one app's home in Supabase: its own database, sign-in, file storage and
cloud programs. One app, one project.

If you have no Supabase tools, use the **Connect my Supabase account** skill first.

## 1. Find out the little that matters

Ask one question at a time, and only what you do not already know:

1. **A name.** Suggest one from the app ("book-club"). Lowercase words with hyphens.
2. **Where most of its users are.** Pick the nearest region for them; you do not need
   to show them the list. Ireland `eu-west-1`, London `eu-west-2`, Paris `eu-west-3`,
   Frankfurt `eu-central-1`, Zurich `eu-central-2`, Stockholm `eu-north-1`; USA east
   `us-east-1` (Virginia) or `us-east-2` (Ohio), USA west `us-west-1` (California)
   or `us-west-2` (Oregon), Canada `ca-central-1`, Brazil `sa-east-1`; Mumbai
   `ap-south-1`, Singapore `ap-southeast-1`, Tokyo `ap-northeast-1`, Seoul
   `ap-northeast-2`, Sydney `ap-southeast-2`. Say which city you chose and why.
3. **Which organization**, only if `list_organizations` shows more than one.

Do not ask for a database password: Supabase sets a strong one. If they ever need it,
it can be reset in the dashboard under **Project Settings → Database**.

## 2. Say what it costs, then create it

Run `get_cost` with `type` `project` and the `organization_id`. It answers with an
`amount` in US dollars and a `recurrence` (`monthly` or `hourly`). On the free plan the
amount is 0 and you can create the project straight away. If it is not 0, say the amount
and how often it is charged in one plain sentence, and create the project only after
they say yes: `confirm_cost` with the same `type`, `recurrence` and `amount` gives a
`confirm_cost_id` to pass to `create_project` (with `name`, `region` and
`organization_id`). Free organizations
allow two active projects; if the limit is reached, say so and offer to pause an unused
one (`pause_project`) or to use an existing project instead.

Run `create_project`. Then check `get_project` every twenty seconds or so until `status`
is `ACTIVE_HEALTHY`. This usually takes one to two minutes; tell them it is being set
up rather than going quiet. If the status becomes `INIT_FAILED` or `REMOVED`, stop and
say so; do not try again on your own.

## 3. Note what the app will need

Run `get_project_url` and `get_publishable_keys`, and keep them for later steps in this
conversation. The **publishable key** is safe to put in an app that people download or
open in a browser; the **secret key** is not, and you should never ask for it or print it.
If the person is building the app with Sovra, write both the address and the publishable
key into the project's `.env` file when you get there, never into chat.

## 4. Finish: say what exists and what to do next

This is required, and it is your last message. In two or three plain sentences say the
project is ready, its name, and where it lives, and that it is on the free plan (or what
it costs). Then list what they can do next, one short line each:

- **Set up the information the app keeps:** say "set up tables for my book club"
- **Let people sign in:** say "add sign-in to my app"
- **See it in the browser:** `https://supabase.com/dashboard/project/<ref>`

## Paused and unwanted projects

- Free projects pause after about a week with no activity. `restore_project` brings one
  back in a minute or two with everything intact.
- To stop using a project, `pause_project` keeps its data and costs nothing on the free
  plan. Deleting a project is only possible in the dashboard, and it cannot be undone:
  say so if they ask, and do not suggest it as a first step.

Never end the turn on a tool's output with no words.
