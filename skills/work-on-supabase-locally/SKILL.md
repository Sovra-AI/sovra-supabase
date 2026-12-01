---
name: work-on-supabase-locally
description: Use when someone wants to run Supabase on their own computer while building, install the Supabase command-line tool, link a project folder to their online Supabase project, keep database changes in files in the project, push changes online, pull the online schema down, or generate types for their code.
metadata:
  sovra-title: Run Supabase on this computer
  sovra-example: Set up my project folder so I can try database changes on my computer before they go live
---

# Work on Supabase from this computer

Most people never need this: Sovra can set up tables, sign-in and functions directly in
the online project. Offer it when the person builds software seriously and wants
changes kept in files in their project folder, tried on their own computer first, and
pushed online when ready.

Do every step with the `run_terminal_command` tool; each command shows an approval card.
Never paste commands into chat for them to copy. The **Supabase know-how (from
Supabase)** skill has the command-line gotchas; `supabase <command> --help` is the truth
when in doubt.

## 1. Install the Supabase tool

Check first: `supabase --version`. If missing:

- macOS: `brew install supabase/tap/supabase` (needs Homebrew; if `brew` is missing,
  use the project-local way below).
- Windows: `scoop bucket add supabase https://github.com/supabase/scoop-bucket.git`
  then `scoop install supabase`.
- Linux: `brew install supabase/tap/supabase`, or the `.deb`/`.rpm` from
  <https://github.com/supabase/cli/releases>.
- Any computer with Node 20+, inside the project: `npm install supabase --save-dev`,
  then every command is `npx supabase …`.

## 2. Running a copy on this computer needs Docker

`supabase start` runs the whole of Supabase (database, sign-in, storage, functions) in
containers. It needs a container runtime: Docker Desktop, OrbStack (lighter on macOS),
Rancher Desktop, Podman or colima. Check with `docker info`. If none is installed,
say so plainly, say which one you suggest and that it is a separate install from its
own website, and offer to continue with the online project instead (steps 3 to 6 work
without Docker).

When it is there: `supabase init` in the project folder (makes `supabase/`), then
`supabase start`. It prints local addresses and keys; the local Studio is at
`http://127.0.0.1:54323`. Point the app's `.env.local` at the local address and
publishable key while developing, and keep the online values in `.env.production`.
`supabase stop` when done; `supabase stop --no-backup` also wipes local data.

## 3. Link the folder to the online project

`supabase login` opens the browser once, then `supabase link --project-ref <ref>` (from
`get_project_url`). It asks for the database password; Sovra's terminal cannot type a
password, so run it as `supabase link --project-ref <ref> -p "$SUPABASE_DB_PASSWORD"`
only if the person has set that variable themselves, or tell them to run that one
command in their own terminal. Never ask for the password in chat.

## 4. Keep database changes as files

- A new change: `supabase migration new <name>` creates
  `supabase/migrations/<timestamp>_<name>.sql`; write the SQL into it with
  `write_file`.
- Try it locally: `supabase db reset` rebuilds the local database from all migrations
  and `supabase/seed.sql`.
- Bring down changes made online (by Sovra's `apply_migration`, or in the dashboard):
  `supabase db pull`.
- Push to the online project: `supabase db push`. Say which migrations will run first
  (`supabase migration list`).
- Types for the code: `supabase gen types typescript --local > src/types/supabase.ts`
  (or `--linked` for the online project).

## 5. Functions on this computer

`supabase functions new <name>`, `supabase functions serve` to run them locally, and
`supabase functions deploy <name>` to put them online. Secrets for local runs go in
`supabase/functions/.env` (git-ignored); online secrets are set in the dashboard, never
in chat.

## 6. Finish: say what is set up and the everyday loop

This is required, and it is your last message. In plain words say what is installed,
whether the local copy runs, and the three-step loop they will use (change a migration
file, `db reset` to try it, `db push` to go live). Then list what they can do next, one
short line each. Never end the turn on a command's output with no words.
