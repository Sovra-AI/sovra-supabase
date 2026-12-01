---
name: run-code-in-supabase
description: Use when someone wants a small program to run behind their app — send a welcome email, take a payment, talk to another service, run something every night or every hour, or do work in the background — using Supabase Edge Functions, scheduled jobs (pg_cron) or queues, on the Supabase running on their computer.
metadata:
  sovra-title: Run code in the background
  sovra-example: Send a welcome email when someone signs up to my app
---

# Run code in the background

Some things an app needs cannot run in a person's browser or phone: sending email, taking
a payment, talking to another service with a secret key, or doing something every night.
Supabase runs these behind the app, on this computer:

- **Edge Functions**: small programs (TypeScript, on Deno) that run when called or when
  something happens. Use for emails, payments, webhooks, talking to other services.
- **Scheduled jobs** (`pg_cron`): SQL that runs on a timetable ("every night at 2 am").
- **Queues** (`pgmq`): a list of jobs to work through in the background.

If you have no Supabase tools, use the **Connect to my Supabase** skill first. Before
writing a function, run `search_docs` for the current Edge Functions quick start and the
exact shape of `Deno.serve`; Supabase changes often and your memory may be stale. The
**Supabase know-how (from Supabase)** skill lists what else to check.

## 1. Agree what should happen, in one sentence

"When someone signs up, send them a welcome email from Resend." Ask what service they
want to use for email or payments, if any; name a common one as a suggestion but do not
sign them up to anything. While building, emails can go to the local Mailpit
(`http://127.0.0.1:54324`), where they can read them without any outside service.

## 2. Write the function

1. Look first: `ls supabase/functions`.
2. `supabase functions new <name>` makes `supabase/functions/<name>/index.ts`; write the
   program into it with `write_file` (one file, `Deno.serve`, plus `deno.json` if it
   imports packages). Read settings and secrets from `Deno.env.get(...)`; never write a
   secret into the code or into chat.
3. Check who may call it. A function called from the app should verify the caller's
   Supabase session (read the `Authorization` header and call `auth.getUser`); a
   webhook from another service should check that service's signature. Only a function
   called by a database trigger or a schedule may use the secret key, and only inside
   the function. In `supabase/config.toml`, `[functions.<name>] verify_jwt = false`
   only for webhooks from outside.

## 3. Secrets, without ever seeing them

A function that talks to another service needs that service's key. Never ask for the key
in chat. Tell the person to put it in `supabase/functions/.env` themselves (one line,
`RESEND_API_KEY=…`), a file that is listed in `.gitignore` and stays on this computer.
Say the exact name the function expects.

## 4. Run it

`supabase functions serve` runs every function locally and reloads when a file changes;
start it with `run_terminal_command` and leave it running. The function answers at
`http://127.0.0.1:54321/functions/v1/<name>`. Call it once with a test request (`curl`,
sending the publishable key as `apikey` and a test session or a fake webhook body), and
read what it printed in the serve output.

## 5. Running it when something happens, or on a timetable

- **When a row is added** (a sign-up, an order): a database webhook, as a migration:
  `create trigger … after insert on … for each row execute function
  supabase_functions.http_request(...)`, with the function's address as Docker sees it:
  `http://host.docker.internal:54321/functions/v1/<name>` on macOS and Windows,
  `http://172.17.0.1:54321/functions/v1/<name>` on Linux. Use `search_docs` "database
  webhooks" for the exact call. For sign-ups, trigger on `auth.users`.
- **On a timetable:** `create extension if not exists pg_cron` and
  `cron.schedule('nightly-cleanup', '0 2 * * *', $$ … $$)` in a migration. Say the
  timetable in words ("every night at 2 am, in the database's time zone, UTC").
- **Background jobs:** `pgmq` for a queue the function works through; offer this only
  when the work is slow or must survive retries.

## 6. Finish: say what now runs, when, and where to look

This is required, and it is your last message. In plain words say what the function does,
what makes it run, how to see what it prints (the `functions serve` window, or
`http://127.0.0.1:54323` → Edge Functions), and anything the person still has to do
themselves (put a key in `supabase/functions/.env`, verify a sending domain). Then list
what they can do next, one short line each.

Never end the turn on a tool's output with no words.
