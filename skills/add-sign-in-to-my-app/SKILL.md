---
name: add-sign-in-to-my-app
description: Use when someone wants people to be able to sign up, sign in, sign out, reset a password or have accounts and profiles in their app — with email and password, a magic link, a code by email, Google, Apple, GitHub or another provider — using the Supabase Auth running on their own computer as the app's whole sign-in system, or when sign-in in a Supabase app is broken.
metadata:
  sovra-title: Add sign-in to my app
  sovra-example: Add sign-in to my app with email, Google and Apple, and give each person a profile
---

# Add sign-in to an app with Supabase

Supabase Auth is a complete sign-in system: accounts, passwords, sign-in by email link
or code, Google and Apple and twenty other providers, two-step verification, and company
single sign-on. It runs on this computer with the rest of Supabase, so the list of users
and their passwords never leave the person's own machine. This skill adds it to the app
so that people can create an account, sign in, stay signed in and sign out, and so each
table in the app can tell who is asking.

If you have no Supabase tools, use the **Connect to my Supabase** skill first. Read the
**Supabase know-how (from Supabase)** skill's security checklist before you write any
policy or server code, and use `search_docs` for anything you are not sure of. Supabase
changes often: before writing framework code, fetch the current page (for Next.js,
`https://supabase.com/docs/guides/auth/server-side/nextjs.md`) and prefer it over
[nextjs-sign-in.md](nextjs-sign-in.md) where they differ.

## 1. Agree what sign-in should look like

Ask one question at a time, only what you do not already know:

1. **How should people sign in?** Offer the three everyday choices: *email and
   password*, *a link or code sent by email* (no password to forget), and *a Google or
   Apple button*. Most apps want email plus one or two buttons. Text-message codes need
   a paid messaging account; say so if asked.
2. **What is the app built with?** Look at the project folder first if it is open in
   Sovra's Code workspace. Next.js, Expo or React Native, plain web page, SvelteKit,
   Flutter, or none yet (then suggest Next.js and set it up).
3. **Should sign-in be required** to use the app, or only for some pages?
4. **What should a profile hold?** A display name and a photo are usual.

Say back the plan in three plain sentences and confirm.

## 2. Set up the Supabase side (all files in the project)

1. `get_project_url` and `get_publishable_keys` (or `supabase status`). Put them in the
   app's `.env.local` as `NEXT_PUBLIC_SUPABASE_URL` and
   `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` (or the framework's equivalent), using
   `write_file`. Never print a secret key, never ask for one.
2. **Profiles table:** apply [profiles.md](profiles.md) as a migration
   (`supabase migration new create_profiles`, write the SQL, `supabase migration up`),
   adjusted to the fields they chose. It creates a profile row automatically for every
   new account, with rules so people see and change only their own.
3. **Where people come back to.** Supabase only sends people back to addresses it has
   been told about. These live in `supabase/config.toml` under `[auth]`:
   `site_url = "http://localhost:3000"` (the app's address while building) and
   `additional_redirect_urls = ["http://localhost:3000/**"]`. Add the app's real
   address with `/**` when it has one.
4. **Email.** While building, nothing is sent anywhere: every email Supabase would send
   lands in Mailpit at `http://127.0.0.1:54324`, where the person reads it and clicks
   the link. Under `[auth.email]`, `enable_confirmations = true` makes new accounts
   confirm their address (off by default locally). For real users later, the app needs
   its own sender (`[auth.email.smtp]` with their own mail provider, or the server's
   settings in the **Run Supabase on my own server** skill). Say this once and move on.
5. **Google, Apple or another button:** follow [sign-in-providers.md](sign-in-providers.md).
   Each provider needs the person to create something on that company's site and paste
   two values: the client id goes in `supabase/config.toml` under
   `[auth.external.<provider>]`, the secret in the project's `.env` as
   `SUPABASE_AUTH_EXTERNAL_<PROVIDER>_SECRET`, never in chat. The callback address while
   building is `http://127.0.0.1:54321/auth/v1/callback`.
6. After any change to `config.toml`: `supabase stop` then `supabase start` (data stays).

## 3. Put sign-in in the app

Work in the Code workspace with `write_file` and `run_terminal_command` (every command
shows an approval card; never paste commands for them to copy).

- **Next.js:** follow [nextjs-sign-in.md](nextjs-sign-in.md). Install
  `@supabase/supabase-js` and `@supabase/ssr` with pinned versions, add the browser and
  server clients, the proxy (middleware) that keeps the session fresh, the sign-in and
  sign-up pages with server actions, the email-confirmation route, the provider
  callback route, a sign-out button, and a protected page that reads the signed-in
  person with `auth.getClaims()`. Never trust `getSession()` on the server.
- **Expo / React Native:** `@supabase/supabase-js` with `AsyncStorage` for the session,
  `signInWithPassword` / `signInWithOtp`, and the app's deep link as the redirect; use
  `search_docs` "expo react native auth" for the current setup. A phone on the same
  Wi-Fi reaches this computer's Supabase at `http://<this computer's address>:54321`;
  put that in the app's settings instead of `127.0.0.1`.
- **Plain web page:** `@supabase/supabase-js` from a pinned CDN build, `signUp`,
  `signInWithPassword`, `signInWithOAuth`, and `onAuthStateChange` to show the right
  buttons.
- **Something else:** `search_docs` for that framework's Supabase auth quick start and
  follow it.

Use the publishable key everywhere the app ships; the secret key belongs only on a
server the person controls and only when truly needed.

## 4. Try it

1. Start the app (`npm run dev` or the project's command) and open it.
2. Create a test account with a made-up address (`test@example.com` is fine: the email
   stays on this computer), open Mailpit at `http://127.0.0.1:54324`, click the
   confirmation link, sign in, open the protected page, sign out.
3. Check the profile row appeared: `execute_sql` `select id, created_at from
   public.profiles order by created_at desc limit 1`.
4. Run `get_advisors` (security) and fix what it reports.
5. If sign-in fails, read `docker logs --since 10m supabase_auth_<project>` before
   changing anything; the most common causes are a redirect address that was not added
   to `config.toml`, a confirmation email waiting in Mailpit, and a provider's client id
   pasted into the wrong place.

## 5. Finish: say what people can now do

This is required, and it is your last message. In plain words: how people can sign in
now, that their accounts live on this computer, what still needs the person's own hand
(a provider's keys, an email sender for real users), and what to do next, one short line
each:

- **Keep each person's data private:** say "make recipes private to their owner"
- **Add a second way in:** say "add Apple sign-in"
- **Two-step verification:** say "add two-step verification" (an authenticator app)
- **See your users:** `http://127.0.0.1:54323` → Authentication

Never end the turn on a tool's output with no words.
