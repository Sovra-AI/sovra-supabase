---
name: uninstall-plugin
description: Use when someone wants to disconnect Supabase from Sovra, take back the access they gave Sovra to their Supabase account, stop a local Supabase copy, or clean up after removing the Supabase plugin.
metadata:
  sovra-title: Disconnect Supabase
  sovra-example: Disconnect Supabase from Sovra but keep my projects and data as they are
---

# Disconnect Supabase

Nothing in the person's Supabase account is removed by removing this plugin: their
projects, tables, users and files stay exactly as they are. Disconnecting only takes back
the permission Sovra was given. Say that first.

## 1. In Sovra

1. Open **Connections** in the menu on the left and remove the **Supabase** connection.
   This forgets the sign-in on this computer.
2. Open **Plugins**, find **Supabase** under **Your plugins**, and choose **Turn off**
   or **Remove**.

## 2. In their Supabase account (optional, but complete)

Sovra's sign-in also appears in their Supabase account as an authorized app. To revoke it
there, which signs out every computer at once: open
`https://supabase.com/dashboard/org/_/apps` (**Organization settings → OAuth Apps →
Authorized Apps**) and remove the entry for Sovra (it may be named after this computer
or "Sovra"). If they also made a personal access token for Sovra by hand (rare), remove it
at `https://supabase.com/dashboard/account/tokens`.

## 3. On this computer (only if the local tools were set up)

Run these with `run_terminal_command` only after they agree, one at a time:

- A running local copy: `supabase stop` in the project folder (`supabase stop
  --no-backup` also deletes the local test data; say so and ask twice).
- The command-line tool, if they want it gone: `brew uninstall supabase` (macOS),
  `scoop uninstall supabase` (Windows) or `npm uninstall supabase` in the project.
- Project files (`supabase/` folder, `.env.local`) are theirs; leave them unless asked.

## 4. Projects they no longer want

Pausing or deleting a project is a choice about their account, not about Sovra. If they
ask: `pause_project` keeps everything and costs nothing; deleting is only possible in the
dashboard (**Project Settings → General → Delete project**) and cannot be undone. Offer
to back up first (`supabase db dump` or the dashboard's backups) before they delete.

## Always finish with a plain message

Your last message must be words to the person, never a tool call. Say what was
disconnected, what was deliberately kept, and anything still to do by hand (removing
the authorized app in the Supabase dashboard).
