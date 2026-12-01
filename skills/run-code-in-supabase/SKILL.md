---
name: run-code-in-supabase
description: Use when someone wants a small program to run in the cloud for their app — send a welcome email, take a payment, talk to another service, run something every night or every hour, or do work in the background — using Supabase Edge Functions, scheduled jobs (pg_cron) or queues.
metadata:
  sovra-title: Run code in the cloud
  sovra-example: Send a welcome email when someone signs up to my app
---

# Run code in the cloud

Some things an app needs cannot run in a person's browser or phone: sending email, taking
a payment, talking to another service with a secret key, or doing something every night.
Supabase runs these for the app:

- **Edge Functions**: small programs (TypeScript, on Deno) that run when called or when
  something happens. Use for emails, payments, webhooks, talking to other services.
- **Scheduled jobs** (`pg_cron`): SQL that runs on a timetable ("every night at 2 am").
- **Queues** (`pgmq`): a list of jobs to work through in the background.

If you have no Supabase tools, use the **Connect my Supabase account** skill first.
Before writing a function, run `search_docs` for the current Edge Functions quick start
and the exact shape of `Deno.serve`; Supabase changes often and your memory may be stale.
The **Supabase know-how (from Supabase)** skill lists what else to check.

## 1. Agree what should happen, in one sentence

"When someone signs up, send them a welcome email from Resend." Ask what service they
want to use for email or payments, if any; name a common one as a suggestion but do not
sign them up to anything.

## 2. Write and deploy the function

1. Look first: `list_edge_functions`, and `get_edge_function` for one you will change.
2. Write the function as one `index.ts` file (and `deno.json` if it imports packages),
   with `Deno.serve`. Read settings and secrets from `Deno.env.get(...)`; never write a
   secret into the code or into chat.
3. Check who may call it. A function called from the app should verify the caller's
   Supabase session (read the `Authorization` header and call `auth.getUser`); a
   webhook from another service should check that service's signature. Only a function
   called by a database trigger or a schedule may use the secret key, and only inside
   the function.
4. Deploy with `deploy_edge_function`: `name`, `files` (each with `name` and
   `content`, including `index.ts` and `deno.json` when there is one),
   `entrypoint_path` (`index.ts`) and `verify_jwt` (true unless it is a webhook from
   outside, which checks a signature instead). Say what address it now answers at:
   `https://<ref>.supabase.co/functions/v1/<name>`.

## 3. Secrets, without ever seeing them

A function that talks to another service needs that service's key. Never ask for the key
in chat. Tell the person to add it themselves in the dashboard:
`https://supabase.com/dashboard/project/<ref>/functions/secrets`, under the name the
function expects (say the exact name, for example `RESEND_API_KEY`). If the
`create_edge_function_secret` tool is available it can open that page for them. Then
test again.

## 4. Running it when something happens, or on a timetable

- **When a row is added** (a sign-up, an order): a database webhook. Create it with a
  migration: `create trigger … after insert on … for each row execute function
  supabase_functions.http_request(...)`, with the function's address; use `search_docs`
  "database webhooks" for the exact call. For sign-ups, trigger on `auth.users`.
- **On a timetable:** enable `pg_cron` (`create extension if not exists pg_cron`) and
  `cron.schedule('nightly-cleanup', '0 2 * * *', $$ … $$)` in a migration. Say the
  timetable in words ("every night at 2 am, in the project's time zone, UTC").
- **Background jobs:** `pgmq` for a queue the function works through; offer this only
  when the work is slow or must survive retries.

## 5. Test it and look at what it printed

Call the function once with a test request (`run_terminal_command` with `curl`, sending
the publishable key as `apikey` and a test session or a fake webhook body), then read
its logs (`query_logs`, or `get_logs` with service `edge-function` where that is the
tool offered) to show what it printed. If it fails, read the error from the
logs before changing anything, and change one thing at a time.

## 6. Finish: say what now runs, when, and where to look

This is required, and it is your last message. In plain words say what the function does,
what makes it run, where its logs are
(`https://supabase.com/dashboard/project/<ref>/functions/<name>/logs`), and anything
the person still has to do themselves (add a secret, verify a sending domain). Then list
what they can do next, one short line each.

Never end the turn on a tool's output with no words.
