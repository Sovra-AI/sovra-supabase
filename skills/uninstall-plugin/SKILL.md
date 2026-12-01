---
name: uninstall-plugin
description: Use when someone wants to remove Supabase from their computer, stop it for good, free the space it uses, remove its connection from Sovra, or clean up after removing the Supabase plugin, while keeping what they want to keep.
metadata:
  sovra-title: Remove Supabase from this computer
  sovra-example: Remove Supabase from my computer but keep a copy of my app's data first
---

# Remove Supabase from this computer

Everything Supabase made is on this computer: the project folder's `supabase/` files and
Docker's storage. Nothing is anywhere else, so removing it is entirely in the person's
hands, and so is keeping what matters. Say that first, then find out what they want:
stop it for now, remove it but keep the data, or remove everything.

Run every step with `run_terminal_command` (approval cards), one at a time, only after
they agree. Before deleting anything, say what it is and whether it can be got back.

## 1. Keep a copy (offer this first)

In the project folder: `supabase db dump -f ~/supabase-backup-<app>-$(date +%F).sql --local`
for the data, and `supabase db dump --data-only -f … --local` if they want data separate
from structure. The `supabase/` folder itself (settings, migrations, functions) is
plain files; it goes wherever the project goes. Files and photos in buckets:
`docker cp supabase_storage_<project>:/mnt ~/supabase-files-<app>` (the exact
container name is in `docker ps`).

## 2. Stop or remove

- **Stop for now:** `supabase stop`. Data stays; `supabase start` brings it back.
- **Remove Supabase's data for this app:** `supabase stop --no-backup`. This deletes
  the local database and files for this project and cannot be undone: ask twice, and
  only after step 1 or a clear "no backup".
- **Free the downloaded parts** (several GB, shared by every project):
  `docker image prune -a` removes every Docker image not in use, including ones from
  other programs; say so, or remove only Supabase's with
  `docker images --format '{{.Repository}}:{{.Tag}}' | grep supabase | xargs docker rmi`.

## 3. In Sovra

1. **Connections** in the menu on the left: remove the **Supabase** connection.
2. **Plugins**: find **Supabase** under **Your plugins** and choose **Turn off** or
   **Remove**.

## 4. The programs

Only if they want them gone and nothing else uses them:

- The Supabase tool: `brew uninstall supabase` (macOS/Linux), `scoop uninstall supabase`
  (Windows) or `npm uninstall supabase` in the project.
- Docker: OrbStack with `brew uninstall orbstack`; Docker Desktop through its own
  uninstaller in its menu; Docker on Linux with the package manager. Say plainly that
  removing Docker removes every other program running in it too.

The project folder and the app are theirs; leave them unless asked.

## A server

If they set up Supabase on their own server with the **Run Supabase on my own server**
skill: back up there first (`docker compose exec db pg_dump …` and `volumes/`), then
`sh run.sh stop` keeps the data, and `sh reset.sh` deletes it (ask twice).

## Always finish with a plain message

Your last message must be words to the person, never a tool call. Say what was removed,
what was deliberately kept and where the backup is, and anything still to do by hand.
