---
name: start-a-supabase-project
description: Use when someone wants to start a new app with Supabase on their computer, give a second app its own Supabase, switch which app's Supabase is running, or run two apps' Supabases at the same time.
metadata:
  sovra-title: Start a new app with Supabase
  sovra-example: Start a new project for my book club app with its own Supabase on this computer
---

# Start a new app with its own Supabase

Each app gets its own folder with its own `supabase/` inside: its own database, users,
files and settings, all on this computer. Nothing is shared between apps unless the
person wants it.

If Docker or the Supabase tool is missing, use the **Set up Supabase on this computer**
skill first; it also explains how to work (approval cards, no pasted commands).

## 1. The folder

Ask for a name if they have not given one; suggest lowercase words with hyphens
(`book-club`). Make the folder (`mkdir -p ~/Projects/book-club`, or wherever they keep
projects) and open it in Sovra's Code workspace if they are going to build the app with
Sovra.

If they want the app itself scaffolded now (Next.js, Expo, plain web), do that first
with the framework's own starter command, then add Supabase to it.

## 2. One Supabase at a time, or several

`supabase init` in the folder writes `supabase/config.jsonc` (the same settings as the older `config.toml`, in JSON with comments; everything below is written the TOML way, which maps one to one).

By default every project uses the same local addresses, so only one runs at a time:
`supabase stop` in the other project's folder first (its data stays), then
`supabase start` here.

If they really want two running together, give the second project its own addresses
before starting it: in its `supabase/config.toml` set `[api] port`, `[db] port`,
`[db] shadow_port`, `[studio] port` and `[local_smtp] port` to free numbers (for
example 54331, 54332, 54330, 54333, 54334), and tell them the second Supabase then
answers at `http://127.0.0.1:54331` with its dashboard at `:54333`. Sovra's connection
for it is `http://127.0.0.1:54331/mcp`, added the same way as the first.

## 3. Start it and wire the app

`supabase start`, then write the address and publishable key into the app's `.env.local`
with `write_file` (never into chat), and `supabase gen types typescript --local >
src/types/supabase.ts` once there are tables.

## 4. Finish: say what exists and what to do next

This is required, and it is your last message. Say the project folder, that Supabase runs
on this computer with everything stored locally, and where the dashboard is
(`http://127.0.0.1:54323` unless they chose other addresses). Then one short line each:

- **Set up the information the app keeps:** say "set up tables for my book club"
- **Let people sign in:** say "add sign-in to my app"
- **Connect Sovra to it:** press **Connect Supabase** on the Plugins page (once per computer)

Never end the turn on a command's output with no words.
