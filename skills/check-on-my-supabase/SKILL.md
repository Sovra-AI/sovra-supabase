---
name: check-on-my-supabase
description: Use when someone asks how the Supabase on their computer or server is doing, whether anything is wrong, slow, insecure, out of space or not running, wants a backup, or when an app on it shows an error and they want to know why.
metadata:
  sovra-title: Check on my Supabase
  sovra-example: How is my Supabase doing? Is anything wrong, slow or unsafe?
---

# Check on a Supabase that runs on this computer

Give the person a short, honest picture: is it running, is it safe, is it fast, is the
disk filling up, is there a recent backup, and what to fix first.

If you have no Supabase tools, use the **Connect to my Supabase** skill first; it also
covers "it isn't running". For an error they are seeing, the **Supabase know-how (from
Supabase)** skill says which documentation to read before diagnosing; follow it. Run
commands with `run_terminal_command` in the project folder.

## 1. Gather, quietly

Run these and keep the results to yourself until you can explain them:

1. `supabase status`: running, and on which addresses.
2. `docker ps --filter name=supabase --format '{{.Names}} {{.Status}}'`: every part
   should say `Up … (healthy)`. `docker stats --no-stream` for memory if the computer
   feels slow.
3. `df -h ~` and `docker system df`: room on the disk, and how much Docker uses.
4. `get_advisors` with type `security`, then `performance` (or `supabase db lint`).
   Each item has a level and a link to the fix.
5. Recent errors: `docker logs --since 1h supabase_auth_<project> 2>&1 | tail -50` and
   the same for `supabase_db_<project>`, `supabase_storage_<project>` and
   `supabase_edge_runtime_<project>` as they use them (names from `docker ps`).
6. `list_tables` for a quick sense of size (row counts), and whether every table in
   `public` has Row Level Security on; a table without it is the most common serious
   finding.
7. The newest file matching `supabase-backup-*` or `*.sql` dumps they keep, if any.

## 2. Tell them, most important first

One short paragraph, then a list. For example:

> Your Supabase is running and healthy. Two things need attention: the *orders* table
> can be read by anyone who can reach your app (I can fix that now), and there is no
> backup newer than last month.

For each finding say what it means for them, not the technical name, and offer the fix
as a choice:

- **Security advisor items** (a table without RLS, a view that bypasses it, a function
  that runs as the owner): offer to fix with a migration through the **Set up tables for
  my app** skill. Do not fix silently; each fix is a change to their project.
- **Performance items** (missing indexes, slow queries): offer the index; it is safe
  and quick.
- **A part that is not healthy or keeps restarting:** `supabase stop` then
  `supabase start` fixes most of it; read its `docker logs` first and say what it said.
- **Disk nearly full:** say how much Supabase uses; `docker system prune` removes only
  unused leftovers (say what it removes); old images from other programs are theirs to
  decide on.
- **No recent backup:** offer `supabase db dump -f ~/supabase-backup-<app>-$(date +%F).sql
  --local` now, and a Sovra schedule for a weekly one.
- **Errors in logs:** quote one example in plain words and say what usually causes it,
  after reading the documentation the know-how skill points to.

If everything is fine, say so in two sentences and stop; do not invent work.

## 3. Finish with what to do next

This is required, and it is your last message. End with one line per next step, the most
useful first, such as "Say 'fix the orders table' and I'll lock it down". Point to the
dashboard for a closer look: `http://127.0.0.1:54323` (Reports, Logs, Advisors).

For a Supabase on their own server, run the same commands over `ssh` in its
`supabase-project` folder, with `docker compose ps` and `docker compose logs <service>`
in place of the `supabase` tool, and the dashboard at `http://<server>:8000`.

Never end the turn on a tool's output with no words.
