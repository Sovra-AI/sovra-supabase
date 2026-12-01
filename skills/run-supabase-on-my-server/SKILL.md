---
name: run-supabase-on-my-server
description: Use when someone wants their app's Supabase to run for real users on a computer they own — a home server, a mini PC, a rented Linux machine — with Docker, instead of on their laptop or in the cloud; or wants to move their local Supabase there, back it up, update it, or put it behind a web address with a padlock.
metadata:
  sovra-title: Run Supabase on my own server
  sovra-example: Put my app's Supabase on the Linux box in my cupboard so my friends can use the app
---

# Run Supabase on a server you own

The Supabase on the person's laptop is for building. When other people should use the
app, Supabase moves to a computer that stays on: a home server, a mini PC, or a rented
Linux machine. It still runs in Docker, still belongs entirely to them, and still keeps
every byte on their hardware. This is Supabase's own self-hosting setup
(<https://supabase.com/docs/guides/self-hosting/docker>); fetch that page before
starting, because the files and script change between versions.

Use plain words: "your server", "the padlock" (HTTPS), "a web address". Run commands
with `run_terminal_command` (approval cards); for a remote server, run them through
`ssh -o BatchMode=yes <server> '…'` once sign-in without a password is set up, and
never put a password in a command or in chat.

## 1. The server

- A Linux machine (Debian, Ubuntu, Fedora or similar) with at least 2 processors, 4 GB
  of memory and 20 GB free; more for files and photos.
- Reachable from this computer by name or address, with sign-in without a password
  (`ssh-copy-id` once, from a key made with `ssh-keygen -t ed25519`).
- Docker installed there (step 2 of the **Set up Supabase on this computer** skill
  works the same over `ssh`).

## 2. Get Supabase's self-hosting files

Supabase ships a setup script. Download it first so they can see it, then run it:

```sh
curl -fsSL https://supabase.link/setup.sh -o ~/supabase-setup.sh
```

Show what it does in two sentences (it makes a `supabase-project` folder, writes the
settings file with fresh random secrets, and asks for the server's address), then
`sh ~/supabase-setup.sh`. Without the script: clone the `docker` folder of
<https://github.com/supabase/supabase> at its newest `self-hosted/v*` tag, copy it to
`supabase-project`, copy `.env.example` to `.env`, and run `sh utils/generate-keys.sh`
and `sh utils/add-new-auth-keys.sh` in it. Fresh secrets are not optional: the example
file's values are public.

In `.env`, set the addresses the app and its users will use: `SUPABASE_PUBLIC_URL`,
`API_EXTERNAL_URL` and `SITE_URL`. Leave every secret as generated. The dashboard's
username and password are in `.env` too (`DASHBOARD_USERNAME`, `DASHBOARD_PASSWORD`);
`sh run.sh secrets` prints them, and the person should save them in their password
manager, not in chat.

## 3. Start it and check

In `supabase-project`: `sh run.sh start` (it pulls everything the first time, a few
minutes), then `docker compose ps` until every line says `healthy`. The dashboard is
at `http://<server>:8000` (it asks for the dashboard username and password); the app
talks to `http://<server>:8000` as well. Keys for the app are in `.env`
(`SUPABASE_PUBLISHABLE_KEY` for the app, `SUPABASE_SECRET_KEY` only for a server the
person controls).

## 4. Put the app's database on it

The local project's `supabase/migrations` folder is the complete history. Apply it to
the server from the project folder on this computer:

```sh
supabase db push --db-url "postgresql://postgres:<POSTGRES_PASSWORD>@<server>:5432/postgres"
```

Take the password from the server's `.env` through a variable the person sets
themselves, never typed into chat. Functions go into `volumes/functions/<name>/index.ts`
on the server, then `sh run.sh restart functions`. Storage buckets are made in the
dashboard or with the same SQL migrations as locally.

## 5. A web address with a padlock

For real users, and before any Google or Apple sign-in, put a reverse proxy with a
certificate in front of port 8000. Caddy is the least work: a `Caddyfile` with
`app.example.com { reverse_proxy localhost:8000 }` and `docker run` of `caddy` with
ports 80 and 443, or Supabase's own guide
(<https://supabase.com/docs/guides/self-hosting/self-hosted-proxy-https>). Then set the
`.env` addresses to `https://app.example.com` and `sh run.sh recreate`. The person's
domain and its DNS record are theirs to make; say exactly which record (an `A` record to
the server's address).

Never expose port 5432 (the database) or 8000 without the proxy to the internet; keep
them to the local network or the proxy only.

## 6. Keeping it healthy

- **Backups:** `docker compose exec db pg_dump -U postgres postgres > backup-$(date +%F).sql`
  on the server, copied off it (`scp`), on a schedule they choose; files live in
  `volumes/storage`. Offer to set this up as a Sovra schedule.
- **Updates:** Supabase publishes snapshots about monthly. `sh update.sh` updates the
  files in place; then `sh run.sh pull` and `sh run.sh recreate`. Back up first.
- **Looking after it:** the **Check on my Supabase** skill works for a server too, with
  its commands sent over `ssh`.

## 7. Finish: say what runs where and what is still theirs to do

This is required, and it is your last message. Say in plain words where Supabase now
runs, its dashboard address, that all data is on their server, and what still needs their
own hand (a domain name, the dashboard password in their password manager, a backup
schedule). Then list what they can do next, one short line each.

Never end the turn on a command's output with no words.
