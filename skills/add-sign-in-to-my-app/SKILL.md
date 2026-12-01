---
name: add-sign-in-to-my-app
description: Use when someone wants people to be able to sign up, sign in, sign out, reset a password or have accounts and profiles in their app — with email and password, a magic link, a code by email or text, Google, Apple, GitHub or another provider — using Supabase Auth as the app's whole sign-in system, or when sign-in in a Supabase app is broken.
metadata:
  sovra-title: Add sign-in to my app
  sovra-example: Add sign-in to my app with email, Google and Apple, and give each person a profile
---

# Add sign-in to an app with Supabase

Supabase Auth is a complete sign-in system: accounts, passwords, sign-in by email link
or code, Google and Apple and twenty other providers, text-message codes, two-step
verification, and company single sign-on. This skill adds it to the person's app so
that people can create an account, sign in, stay signed in and sign out, and so each
table in the app can tell who is asking.

If you have no Supabase tools, use the **Connect my Supabase account** skill first.
Read the **Supabase know-how (from Supabase)** skill's security checklist before you
write any policy or server code, and use `search_docs` for anything you are not sure of.
Supabase changes often: before writing framework code, fetch the current page (for
Next.js, `https://supabase.com/docs/guides/auth/server-side/nextjs.md`) and prefer it
over [nextjs-sign-in.md](nextjs-sign-in.md) where they differ.

## 1. Agree what sign-in should look like

Ask one question at a time, only what you do not already know:

1. **How should people sign in?** Offer the three everyday choices: *email and
   password*, *a link or code sent by email* (no password to forget), and *a Google or
   Apple button*. Most apps want email plus one or two buttons. Text-message codes cost
   money (a Twilio or similar account); say so if asked.
2. **What is the app built with?** Look at the project folder first if it is open in
   Sovra's Code workspace. Next.js, Expo or React Native, plain web page, SvelteKit,
   Flutter, or none yet (then suggest Next.js and set it up).
3. **Should sign-in be required** to use the app, or only for some pages?
4. **What should a profile hold?** A display name and a photo are usual.

Say back the plan in three plain sentences and confirm.

## 2. Set up the project side

1. `get_project_url` and `get_publishable_keys` for the chosen project. Put them in the
   app's `.env.local` as `NEXT_PUBLIC_SUPABASE_URL` and
   `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` (or the framework's equivalent), using
   `write_file`. Never print a secret key, never ask for one.
2. **Profiles table:** apply [profiles.md](profiles.md) with `apply_migration`
   (`create_profiles`), adjusted to the fields they chose. It creates a profile row
   automatically for every new account, with rules so people see and change only their
   own.
3. **Where people come back to.** Supabase only sends people back to addresses it has
   been told about. The person sets these themselves in the dashboard at
   `https://supabase.com/dashboard/project/<ref>/auth/url-configuration`: **Site URL**
   (the app's real address, or `http://localhost:3000` while building) and **Redirect
   URLs** (add `http://localhost:3000/**` and the app's address with `/**`). Give them
   those exact values to paste.
4. **Email.** Supabase's built-in email works for trying things out but sends at most a
   few emails an hour and may land in spam. Before real users arrive they need their
   own sender (Resend, Postmark, SendGrid or similar) under **Authentication → SMTP
   settings**. Say this once, plainly, and move on.
5. **Google, Apple or another button:** follow [sign-in-providers.md](sign-in-providers.md).
   Each provider needs the person to create something on that company's site and paste
   two values into the Supabase dashboard; walk them through it one provider at a time,
   with the exact callback address `https://<ref>.supabase.co/auth/v1/callback`.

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
  `search_docs` "expo react native auth" for the current setup.
- **Plain web page:** `@supabase/supabase-js` from a pinned CDN build, `signUp`,
  `signInWithPassword`, `signInWithOAuth`, and `onAuthStateChange` to show the right
  buttons.
- **Something else:** `search_docs` for that framework's Supabase auth quick start and
  follow it.

Use the publishable key everywhere the app ships; the secret key belongs only on a
server the person controls and only when truly needed.

## 4. Try it

1. Start the app (`npm run dev` or the project's command) and open it.
2. Create a test account with an address the person can read (ask for one; never use a
   real customer's), confirm the email, sign in, open the protected page, sign out.
3. Check the profile row appeared: `execute_sql` `select id, created_at from
   public.profiles order by created_at desc limit 1`.
4. Run `get_advisors` (security) and fix what it reports.
5. If sign-in fails, read `query_logs` for `auth` before changing anything; the most
   common causes are a redirect address that was not added, email confirmation waiting
   in spam, and a provider's client id pasted into the wrong box.

## 5. Finish: say what people can now do

This is required, and it is your last message. In plain words: how people can sign in
now, what still needs the person's own hand (a provider's keys, an email sender), and
what to do next, one short line each:

- **Keep each person's data private:** say "make recipes private to their owner"
- **Add a second way in:** say "add Apple sign-in"
- **Two-step verification:** say "add two-step verification" (an authenticator app)
- **See your users:** `https://supabase.com/dashboard/project/<ref>/auth/users`

Never end the turn on a tool's output with no words.
