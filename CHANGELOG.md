# Changelog

All notable changes to this plugin are written here.

## [Unreleased]

## [0.2.0]

- Everything local: Supabase runs on the person's own computer in Docker through the
  Supabase tool, and Sovra connects to its local tool server at
  `http://127.0.0.1:54321/mcp`. The cloud connection is gone; no Supabase account is
  needed.
- New skills: set up Supabase on this computer (Docker, the tool, start, connect), run
  Supabase on your own server (Supabase's self-hosting setup, padlock, backups,
  updates), and start a new app with its own Supabase.
- Tables, sign-in, files, background code, data questions, health checks and removal
  rewritten for the local stack: changes are migration files in the project, emails
  land in Mailpit, providers are set in `config.toml` with secrets in `.env`.

## [0.1.0]

- First release, connected to Supabase's hosted service.
