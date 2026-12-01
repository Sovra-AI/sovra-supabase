---
name: check-on-my-supabase
description: Use when someone asks how their Supabase project is doing, whether anything is wrong, slow, insecure, paused, over its free limits or costing money, or when an app on Supabase shows an error and they want to know why.
metadata:
  sovra-title: Check on my Supabase project
  sovra-example: How is my Supabase project doing? Is anything wrong, slow or unsafe?
---

# Check on a Supabase project

Give the person a short, honest picture of their project: is it up, is it safe, is it
fast, is it near a limit, and what they should fix first.

If you have no Supabase tools, use the **Connect my Supabase account** skill first.
For an error they are seeing, the **Supabase know-how (from Supabase)** skill says which
documentation to read before diagnosing; follow it.

## 1. Gather, quietly

Run these and keep the results to yourself until you can explain them:

1. `get_project`: `status` (`ACTIVE_HEALTHY` is good; `INACTIVE` means paused;
   anything else, say what it is in words), region, when it was created, plan.
2. `get_issues` with type `all` (security, performance and health in one go), or
   `get_advisors` with type `security` then `performance` where that is the tool
   offered. Each item has a level and a link to the fix.
3. Logs for the last hour: `query_logs` (SQL over the logs; use the shape from
   `search_docs` "advanced log filtering" if a query is refused), or `get_logs` with a
   `service` (`postgres`, `auth`, `api`, `edge-function`, `storage`, `realtime`)
   where that is the tool offered. Start with `postgres` and `auth`; add the others
   when they use them. A window is at most 24 hours; pass both timestamps for a past
   range.
4. `list_tables` for a quick sense of size (row counts), and whether every table in
   `public` has Row Level Security on; a table without it is the most common serious
   finding.

## 2. Tell them, most important first

One short paragraph, then a list. For example:

> Your project *my-shop* is up and healthy. Two things need attention: the *orders*
> table can be read by anyone on the internet (I can fix that now), and sign-ups are
> failing for people using Gmail (your email sender isn't verified).

For each finding say what it means for them, not the technical name, and offer the fix
as a choice:

- **Security advisor items** (a table without RLS, a view that bypasses it, a function
  that runs as the owner): offer to fix with a migration through the **Set up tables for
  my app** skill. Do not fix silently; each fix is a change to their project.
- **Performance items** (missing indexes, slow queries): offer the index; it is safe
  and quick.
- **Paused project:** offer `restore_project`.
- **Free plan limits:** the free plan includes 500 MB of database, 1 GB of files,
  5 GB of traffic and 50,000 monthly active users, and a project pauses after a week
  unused. Say when they are close, and that the next plan is paid; do not change the
  plan yourself (that is only possible in the dashboard).
- **Errors in logs:** quote one example in plain words and say what usually causes it,
  after reading the documentation the know-how skill points to.

If everything is fine, say so in two sentences and stop; do not invent work.

## 3. Finish with what to do next

This is required, and it is your last message. End with one line per next step, the most
useful first, such as "Say 'fix the orders table' and I'll lock it down". Point to the
dashboard for the parts you cannot reach:
`https://supabase.com/dashboard/project/<ref>/reports` for usage and
`https://supabase.com/dashboard/project/<ref>/settings/billing` for the plan.

Never end the turn on a tool's output with no words.
